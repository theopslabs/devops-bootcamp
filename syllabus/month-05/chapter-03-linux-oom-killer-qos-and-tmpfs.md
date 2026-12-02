# Month 5 — Chapter 3: Linux OOM-Killer `oom_score_adj`, QoS & `tmpfs` Accounting

- **Parent Volume:** [Month 5 Handbook Index](../month-05.md)
- **Mandatory Deliverable:** [Runbook 005: Kubernetes Incident Post-Mortems](../../docs/runbooks/005-k8s-incident-post-mortems.md)

---

## 1. Learning Objectives

1. **Derive Exact `oom_score_adj` Values:** Calculate Linux OOM-killer priority across `Guaranteed`, `Burstable`, and `BestEffort` QoS classes.
2. **Account for `tmpfs` & Page Cache in `memory.current`:** Explain why RAM-backed `emptyDir` triggers `Exit 137` even when application heap is tiny.

---

## 2. QoS Math & Node-Pressure Eviction

$$\text{Effective OOM Score} = \text{oom\_score} \left( \frac{\text{RSS}}{\text{Total RAM}} \times 1000 \right) + \text{oom\_score\_adj}$$

| QoS Class | Exact Manifest Condition | `oom_score_adj` Assigned by `kubelet` | OOM Survival Priority |
| :--- | :--- | :--- | :--- |
| **`Guaranteed`** | Every container sets identical `requests == limits` for **both** CPU & Memory | **`-997`** (near-immune; killed only if node daemons `-999` threatened) | **Highest protection** |
| **`Burstable`** | At least one container sets CPU or Memory `request`, and `requests != limits` | **`min(max(2, 1000 - (1000 * memoryRequestBytes / nodeAllocatableBytes)), 999)`** | **Middle** (larger requests = lower score) |
| **`BestEffort`** | **Zero** containers specify CPU or Memory `requests` or `limits` | **`1000`** (maximum kill bias!) | **First victim killed** |

- **`tmpfs` & Page-Cache Trap:** Cgroup `memory.current` charges anonymous heap (`anon`), `tmpfs`/`emptyDir: { medium: Memory }` (`shmem`), and file page cache (`file`) against `memory.max`. Writing 50 MiB to RAM-backed `emptyDir` in a 64 MiB container triggers instant `OOMKilled` (`Exit 137`) even when `pprof` reports `< 10 MiB` heap!
- **`kubelet` `evictionHard`:** Every `10s`, `kubelet` checks `memory.available<100Mi`, `nodefs.available<10%`, and `pid.available<5%`, evicting `BestEffort` -> `Burstable` exceeding requests -> `Guaranteed` before the kernel OOM-killer fires indiscriminately.

- **Reference:** Pod QoS & Node-Pressure Eviction: <https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/>
