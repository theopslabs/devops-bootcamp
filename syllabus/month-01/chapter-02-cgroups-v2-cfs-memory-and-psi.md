# Month 1 — Chapter 2: Cgroups v2: CFS Quota, Memory & PSI

- **Parent Volume:** [Month 1 Handbook Index](../month-01.md)
- **Mandatory Deliverable:** [ADR-001: Container Runtime & Base Image Selection](../../docs/adr/001-container-runtime-and-base-image.md)

---

## 1. Learning Objectives

By the end of this chapter, you will be able to:

1. **Explain Cgroups v2 Unified Hierarchy:** Contrast cgroups v2 (`/sys/fs/cgroup`) against legacy split-controller cgroups v1 and explain why page-cache writeback accounting failed in v1.
2. **Calculate CFS CPU Bandwidth Throttling:** Derive how `cpu.max` (`quota / period`) triggers multi-millisecond `p99` latency spikes on multi-threaded Go/JVM runtimes even at low average CPU.
3. **Predict Memory Reclaim vs. OOM-Killer Behavior:** Differentiate `memory.high` throttling from `memory.max` hard `SIGKILL` (`Exit 137`) and `memory.oom.group = 1`.
4. **Read Pressure Stall Information (PSI):** Use `cpu.pressure`, `memory.pressure`, and `io.pressure` (`some`/`full` `avg10/60/300`) to detect resource saturation before outages occur.

---

## 2. Core Concepts & Mathematical Mechanics

### 2.1 Unified Cgroups v2 Architecture

Cgroups v1 maintained separate independent trees per controller (`/sys/fs/cgroup/cpu`, `/sys/fs/cgroup/memory`, `/sys/fs/cgroup/blkio`), making it impossible for the kernel's `blkio` controller to coordinate buffered disk writeback with the `memory` controller charging that page cache. **Cgroups v2** enforces a single unified hierarchy at `/sys/fs/cgroup` where every process belongs to exactly one leaf cgroup:

```mermaid
flowchart TB
  ROOT["/sys/fs/cgroup (cgroup2fs)"] --> SLICE["system.slice / kubepods.slice"]
  SLICE --> POD["pod<uid>.slice (Shared Pod Cgroup)"]
  POD --> C1["container-<id>.scope (cpu.max, memory.high, memory.max, pids.max)"]
  C1 --> PSI["Telemetry: cpu.stat, memory.events, memory.pressure (PSI)"]
```

### 2.2 CFS CPU Bandwidth Control (`cpu.max`) & Multi-Thread Burst Math

The Linux Completely Fair Scheduler (CFS / EEVDF on newer 6.x kernels) enforces CPU limits via `/sys/fs/cgroup/.../cpu.max` formatted as `$MAX $PERIOD` in microseconds (default period `100000` us = `100 ms`):

- Setting `cpu.max = 50000 100000` grants **50 ms of total CPU execution time across all threads** every `100 ms` (`0.5` vCPU).
- **The Multi-Thread Burst Trap:** Suppose a Go or Java service runs on a 32-core host with `8` active worker threads. During a burst of 8 concurrent HTTP requests, all 8 threads run simultaneously on 8 physical cores:

$$\text{Time to Exhaust 50 ms Quota} = \frac{50\text{ ms}}{8\text{ threads}} = 6.25\text{ ms}$$

After just **`6.25 ms`** of wall-clock time, the cgroup's quota hits `0`, and the kernel **throttles the entire container for the remaining `93.75 ms`** until the next `100 ms` period refills! An API request normally taking `4 ms` suddenly suffers a `98 ms` `p99` latency spike while `top` shows host CPU mostly idle.

- **`cpu.max.burst`:** Allows a cgroup to accumulate unused CPU quota from quiet periods (up to `burst` microseconds) to absorb short multi-thread spikes without throttling.
- **`cpu.weight` (`1..10000`, default `100`):** Governs proportional CPU sharing *only* when the host CPU is 100% contended (maps directly to Kubernetes `requests.cpu`).

### 2.3 Memory Accounting (`memory.high`, `memory.max`, `memory.oom.group`)

`memory.current` tracks **anonymous RSS** (heap/stack) + **page cache** (`file` pages faulted in by that cgroup) + **`shmem`/`tmpfs`**.
1. **`memory.high` (Soft Throttle):** Crossing `memory.high` does not kill the process; instead, the kernel forces the allocating thread into synchronous direct memory reclaim, slowing allocations cleanly as backpressure.
2. **`memory.max` (Hard Ceiling):** Hitting `memory.max` when reclaim fails triggers the cgroup **OOM-killer**, sending `SIGKILL` (exit code `137`) to the highest-scoring process inside that cgroup (`memory.events` increments `oom_kill`).
3. **`memory.oom.group = 1`:** Instructs the kernel to kill *all* processes in the cgroup atomically on OOM, preventing multi-process containers from limping along in a corrupted half-dead state.

### 2.4 Pressure Stall Information (PSI)

Every cgroup v2 directory exposes `cpu.pressure`, `memory.pressure`, and `io.pressure` in the format:
```text
some avg10=12.40 avg60=4.15 avg300=1.02 total=4821900
full avg10=3.10 avg60=0.80 avg300=0.15 total=1120400
```
- **`some`:** Percentage of wall-clock time *at least one* runnable task in the cgroup was stalled waiting for CPU, memory reclaim, or disk I/O.
- **`full`:** Percentage of wall-clock time **all** non-idle tasks were stalled simultaneously (zero forward progress!). Watching `memory.pressure` `full avg10 > 5%` predicts an OOM kill well before `memory.max` is breached.

---

## 3. Technology Comparisons & Design Trade-Offs

| Control | Mechanism | Behavior When Exceeded | Production Trade-Off |
| :--- | :--- | :--- | :--- |
| **`cpu.weight`** (K8s `requests`) | Proportional share under contention | Zero throttling when host has idle CPU | Best for latency-sensitive APIs; allows safe bursting |
| **`cpu.max`** (K8s `limits`) | Hard CFS bandwidth cap per `100ms` | **Hard thread stall (`nr_throttled++`)** | Prevents noisy neighbors, but tight caps cause `p99` tail spikes |
| **`memory.max`** (K8s `limits`) | Hard RAM + page-cache cap | **Instant `SIGKILL` (`Exit 137`)** | Mandatory to protect host node stability |
| **`pids.max`** | Max forkable tasks/threads | `fork()` fails with `EAGAIN` | Defeats fork bombs without crashing host PID table |

---

## 4. Best Practices & Anti-Patterns

- **Best Practice:** Tune runtime thread pools (`GOMAXPROCS` via `uber-go/automaxprocs`, JVM `-XX:ActiveProcessorCount`) to match the container's cgroup CPU quota so runtimes do not spawn 32 threads inside a `0.5` vCPU cgroup.
- **Anti-Pattern:** Setting tiny `cpu` limits (`100m`) on multi-threaded web servers expecting "it only uses 10% on average"—this guarantees severe CFS throttling on every concurrent request burst.

---

## 5. Hands-On Inspection & Cgroup v2 Lab

```bash
# 1. Verify cgroups v2 unified mount
stat -fc %T /sys/fs/cgroup

# 2. Locate a running container's exact cgroup v2 directory
PID=$(docker inspect --format '{{.State.Pid}}' <container>)
CGRP=$(awk -F: '{print $3}' "/proc/${PID}/cgroup")

# 3. Inspect live CPU throttling, memory breakdown, and PSI pressure
cat "/sys/fs/cgroup${CGRP}/cpu.max"
cat "/sys/fs/cgroup${CGRP}/cpu.stat"
cat "/sys/fs/cgroup${CGRP}/memory.pressure"
cat "/sys/fs/cgroup${CGRP}/memory.events"
```

---

## 6. Real-World Engineering Scenario: The `GOMAXPROCS` CFS Throttling Outage

A Go microservice is deployed with `limits.cpu: 500m` (`cpu.max = 50000 100000`) on a 64-core EC2 node. Average CPU sits at a harmless `12%`, yet `p99` API latency jumps from `8 ms` to `190 ms` and readiness probes intermittently fail. Inspecting `/sys/fs/cgroup/.../cpu.stat` reveals `nr_throttled: 48210` and `throttled_usec` climbing rapidly. Because Go defaulted `GOMAXPROCS=64`, 64 OS threads woke up during a brief GC + request burst, burned `50 ms` of quota in `< 1 ms`, and froze the entire service for `99 ms`! **Fix:** Enable `automaxprocs` (or `GOMAXPROCS=1`) and raise/remove tight CPU limits on latency-critical paths.

---

## 7. Practical Exercise

1. Create `/sys/fs/cgroup/lab-cfs` (on Linux/WSL2 root), set `cpu.max` to `20000 100000` (20%) and `memory.max` to `33554432` (32 MiB), attach a 4-thread CPU burn script, and record `nr_throttled` + `cpu.pressure` `some avg10`.
2. Allocate > 40 MiB of RAM inside the cgroup and capture `oom_kill` incrementing in `memory.events`. Remove `/sys/fs/cgroup/lab-cfs` afterward.

---

## 8. Interview Questions & Official References

1. *How can a container suffer 90 ms latency stalls from CPU throttling when `docker stats` reports only 25% CPU utilization?*
   - **Answer:** `docker stats` averages CPU over 1-second intervals, hiding `100 ms` CFS quota exhaustion bursts where `N` parallel threads burn the `100 ms` quota in `quota / N` ms and stall for the remainder of the `100 ms` period.
2. *Why does `memory.current` exceed application heap size (`pprof` / `jstat`) and trigger `OOMKilled`?*
   - **Answer:** Cgroup v2 `memory.current` charges **both** anonymous heap (`anon`) and kernel page cache (`file`) + `tmpfs` (`shmem`) inside `memory.max`.

- Linux Kernel Control Group v2 Documentation: <https://docs.kernel.org/admin-guide/cgroup-v2.html>
- Linux Pressure Stall Information (PSI) Specification: <https://docs.kernel.org/accounting/psi.html>
