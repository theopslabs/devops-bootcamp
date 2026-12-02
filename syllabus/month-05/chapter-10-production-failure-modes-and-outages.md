# Month 5 — Chapter 10: Production Failure Modes & Cascading Outages

- **Parent Volume:** [Month 5 Handbook Index](../month-05.md)
- **Mandatory Deliverable:** [Runbook 005: Kubernetes Incident Post-Mortems](../../docs/runbooks/005-k8s-incident-post-mortems.md)

---

## 1. Four Catastrophic Production Failure Modes

### Failure Mode 1: `livenessProbe` Cascading Death Spiral Under GC / CFS Throttling
A service configures `livenessProbe: { initialDelaySeconds: 5, periodSeconds: 2, failureThreshold: 1 }` checking PostgreSQL inside `/healthz`. During a 2-second DB failover or CFS CPU throttling stall (`nr_throttled` spiking in `cpu.stat`), all 10 API Pods fail one probe simultaneously. `kubelet` restarts all 10 Pods concurrently, cold-start traffic floods the DB pool, and every Pod loops in `CrashLoopBackOff` long after PostgreSQL recovers.
- **Detection & Prevention:** `kubectl describe pod` shows `Liveness probe failed` + rising restarts; decouple `livenessProbe` from external dependencies, add `startupProbe`, and set `failureThreshold >= 3`.

### Failure Mode 2: `BestEffort` / `Burstable` OOM-Kill Domino & `NodePressure` Eviction
A leaky batch Job without memory `limits` triggers `kubelet` `evictionHard` (`memory.available<100Mi`). `BestEffort` Pods evict (`kubectl get events`: `Evicted: The node was low on resource: memory`) and reschedule onto healthy nodes, spreading the memory leak cluster-wide while killing un-Guaranteed APIs (`Exit 137`, `dmesg -T` `Out of memory`).
- **Prevention:** Enforce `LimitRange` + `ResourceQuota` and `Guaranteed` QoS (`oom_score_adj: -997`) on tier-1 workloads.

### Failure Mode 3: `PDB` `maxUnavailable: 0` Permanently Deadlocking Cluster Upgrades
A Deployment sets `minAvailable: 3` on `replicas: 3` (`disruptionsAllowed: 0`). During minor-version node upgrades, `POST /pods/<name>/eviction` returns `429 Too Many Requests` indefinitely (`kubectl get pdb -A` shows `ALLOWED DISRUPTIONS = 0`), blocking security patching.
- **Prevention:** Reject `PDB`s with `minAvailable >= replicas` or `maxUnavailable: 0` in CI policy gates.

### Failure Mode 4: `PriorityClass` Preemption Cascade & Sidecar `HPA` Dilution
High-`PriorityClass` system Pods preempt `Burstable` API Pods during a spike (`kubectl get events`: `Preempted by...`), while Pod-level `type: Resource` HPA averages CPU across an idle `500m` sidecar, hiding `api` saturation below target (`kubectl describe hpa` shows low % despite `cpu.stat` throttling).
- **Prevention:** Isolate preemption `PriorityClasses` and target `type: ContainerResource` in HPA specs.
