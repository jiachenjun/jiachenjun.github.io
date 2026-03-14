---
title: "RDMA vs. TCP: Latency Benchmarks on ConnectX-6 (2025)"
date: 2025-01-15
description: "Head-to-head latency and throughput comparison between RDMA/RoCEv2 and TCP on Mellanox ConnectX-6, with methodology and raw data."
tags: ["rdma", "networking", "benchmarks", "kernel"]
showToc: true
TocOpen: true
draft: false
---

# RDMA vs TCP: Real Numbers from Real Hardware

Everyone building AI training clusters knows to use RDMA. But how much faster is it, really? Most articles stay at the conceptual level. Here's what the actual numbers look like.

## Test Setup

Two environments:

**Bare metal**
- Intel Xeon Gold 6338N (64 threads)
- Mellanox ConnectX-6 Lx (MT2894), 25G port, 10G DAC direct connect
- Rocky Linux 9.7

**VM**
- Same CPU, host-side CPU isolate, vCPUs pinned to last 5 physical cores
- ConnectX-6 Dx (MT2892) passthrough, 100G
- RoCE over switch

Tools: `ib_write_bw`, `ib_write_lat`, `iperf`, `qperf`.

---

## Bandwidth: 1 RDMA queue pair vs 8 TCP streams

On the 100G VM link:

| | Config | Bandwidth |
|---|---|---|
| RDMA Write | 1 QP | 11026 MiB/s (~92 Gbps) |
| TCP | 8 parallel streams | 64.1 Gbps |

A single RDMA queue pair hits 92% line rate. Eight TCP streams combined reach only 64%. TCP struggles to saturate high-speed links because every packet goes through the kernel — congestion control, window management, context switches all add up.

On bare metal with 10G DAC, both protocols hit near line rate (~9.7G vs ~9.9G). When the bottleneck is the physical link, protocol overhead disappears.

---

## Latency: This Is Where It Gets Interesting

**Bare metal:**

| | Latency |
|---|---|
| RDMA Write | 1.37 µs typical, stdev ≈ 0 |
| TCP (qperf) | 9.47 µs |
| ICMP ping | 140 µs |

1000 iterations, 99th percentile at 1.39 µs. Remarkably stable. TCP is 7× slower on the same hardware.

**VM:**

| | Latency |
|---|---|
| RDMA Write | 9.21 µs typical, stdev 7.11 µs |
| TCP (qperf) | 295 µs |

With CPU isolate and vCPU pinning on the host, RDMA latency jumps from 1.37 µs to 9.21 µs — that's the irreducible cost of virtualization. TCP goes from 9.47 µs to 295 µs, a 31× increase. Virtualization hurts TCP far more than RDMA because every TCP packet touches the kernel scheduler, and scheduler jitter stacks directly onto latency.

---

## Why the Gap Exists

TCP path:
```
App → socket API → kernel TCP stack → NIC driver → NIC
```

RDMA path:
```
App → verbs API → Work Queue → NIC DMA
```

The CPU posts a send descriptor and gets out of the way. The NIC handles data movement directly. No kernel involvement, no memory copies, no context switches. This is what "kernel bypass" and "zero copy" actually mean in practice.

Shorter path = lower latency. CPU out of the critical path = higher sustainable bandwidth.

---

## Summary

| | Bare metal RDMA | Bare metal TCP | Delta |
|---|---|---|---|
| Latency | 1.37 µs | 9.47 µs | 7× |
| Stability | stdev ≈ 0 | — | — |

| | VM RDMA | VM TCP | Delta |
|---|---|---|---|
| Latency | 9.21 µs | 295 µs | 32× |
| Bandwidth (100G) | 92 Gbps (1 QP) | 64 Gbps (8 streams) | 1.4× |

The case for RDMA in AI training isn't just bandwidth — it's latency stability. Gradient synchronization is sensitive to stragglers: one slow node stalls the collective. At 1.37 µs with near-zero variance, RDMA gives you predictability that TCP on any substrate can't match.

---

*Next: CPU utilization comparison, and what eBPF can actually observe on the RDMA control path.*
