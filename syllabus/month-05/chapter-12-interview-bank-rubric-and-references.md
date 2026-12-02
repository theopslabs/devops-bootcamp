# Month 5 — Chapter 12: System Design Interview Bank, Rubric & References

- **Parent Volume:** [Month 5 Handbook Index](../month-05.md)
- **Mandatory Deliverable:** [Runbook 005: Kubernetes Incident Post-Mortems](../../docs/runbooks/005-k8s-incident-post-mortems.md)

---

## 1. System Design Interview Questions

1. **`kube-scheduler` Capacity vs. `limits`:** *A cluster has 4 nodes with 16 GiB RAM each. Every Pod requests `1 GiB` and sets a `4 GiB` limit. Why will `kube-scheduler` happily schedule 15 Pods onto a single node, and what happens when 6 spike to `3 GiB`?* (`NodeResourcesFit` evaluates `requests` only; overcommit triggers `evictionHard` and OOM-killer sorted by `oom_score_adj`.)
2. **Linux `oom_score_adj` Order:** *Pod A (`Guaranteed` `4 GiB`), Pod B (`Burstable` req `2 GiB`, lim `16 GiB`, using `12 GiB`), and Pod C (`BestEffort`, using `512 MiB`) compete on a 64 GiB node. What is the kill order?* (Pod C `1000` first, Pod B ~`968` + high RSS next, Pod A `-997` last.)
3. **Probe Cascading Failure:** *During a 3-second Redis blip, 40 API Pods restart simultaneously and crash-loop for 20 minutes. Diagnose and fix.* (Move Redis check from `livenessProbe` to `readinessProbe`; keep `/healthz` in-process + `startupProbe`.)
4. **`HPA` + `VPA` Oscillation:** *What feedback loop occurs when CPU `HPA` and CPU `VPA (Auto)` target the same Deployment?* (Load rises -> HPA adds replicas & VPA raises `requests`/restarts Pods -> CPU % drops -> HPA scales in -> VPA shrinks `requests` -> endless oscillation.)
5. **Zero-Downtime Upgrade Design:** *Design a `v1.35 -> v1.36` upgrade for a 100-node cluster with zero `502`s and zero drain deadlocks.* (`kubent`/`pluto` API audit, verify `PDB` `disruptionsAllowed >= 1`, `etcd` snapshot, control-plane-first upgrade, surge-drain workers with `maxUnavailable: 0` + `preStop`.)

---

## 2. Runbook 005 Engineering Review Rubric

| Review Dimension | Passing Criteria (100% Required) | Automatic Rejection Trigger |
| :--- | :--- | :--- |
| **Human-Authored RCAs** | All 5 incidents include real read-only diagnostic logs and student-authored kernel/API RCAs. | AI-generated generic RCAs or missing `kubectl`/`dmesg`/`crictl` evidence. |
| **QoS & Probes** | Tier-1 services use `Guaranteed` QoS (`-997`), separated `startup`/`readiness`/`liveness` probes, and `preStop` drains. | `BestEffort` prod Pods or `livenessProbe` checking external DBs. |
| **Autoscaling & Upgrades** | `HPA v2` has explicit `requests`, `ResourceQuota` headroom, and `PDB` `disruptionsAllowed >= 1`. | `PDB` `minAvailable >= replicas` or `maxUnavailable: 0`. |

---

## 3. Official References & Further Reading

- Kubernetes Scheduling Framework (`percentageOfNodesToScore`): <https://kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/>
- Pod Quality of Service (QoS) & Node-Pressure Eviction: <https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/>
- Liveness, Readiness & Startup Probes: <https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/>
- HPA (`autoscaling/v2`) & `PodDisruptionBudget`: <https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/> | <https://kubernetes.io/docs/tasks/run-application/configure-pdb/>
