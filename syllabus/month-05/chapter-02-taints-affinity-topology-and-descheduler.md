# Month 5 — Chapter 2: Taints, Affinity, `topologySpreadConstraints` & Descheduler

- **Parent Volume:** [Month 5 Handbook Index](../month-05.md)
- **Mandatory Deliverable:** [Runbook 005: Kubernetes Incident Post-Mortems](../../docs/runbooks/005-k8s-incident-post-mortems.md)

---

## 1. Learning Objectives

1. **Select the Right Placement Primitive:** Contrast `Taints`/`Tolerations`, `nodeAffinity`, `podAntiAffinity`, and `topologySpreadConstraints`.
2. **Avoid `podAntiAffinity` `O(N^2)` Bottlenecks:** Replace heavy anti-affinity rules with `O(1)` `topologySpreadConstraints` + `Descheduler`.
3. **Understand Node-Loss `NoExecute` Eviction Timings:** Explain default `node.kubernetes.io/not-ready` (`300s`) and `unreachable` (`300s`) tolerations and when to shorten `tolerationSeconds`.

---

## 2. Placement Comparison Matrix

| Mechanism | Evaluation Direction | Hard vs. Soft | Ideal Production Use Case |
| :--- | :--- | :--- | :--- |
| **`Taints` + `Tolerations`** | Node *repels* Pods unless tolerated | `NoSchedule`, `PreferNoSchedule`, `NoExecute` (`tolerationSeconds`) | Dedicating GPU/Spot/high-mem nodes |
| **`nodeAffinity`** | Pod *attracts* to labeled nodes | `requiredDuring...` (hard), `preferredDuring...` (soft) | Pinning to NVMe or `arm64` Graviton pools |
| **`podAntiAffinity`** | Pod *repels* sibling Pods | `required...` / `preferred...` | Small clusters only (`O(N^2)` label matching at scale!) |
| **`topologySpreadConstraints`** | Balances Pod counts evenly across topology domains | `DoNotSchedule` (hard `maxSkew`), `ScheduleAnyway` (soft) | Multi-AZ resilience (`maxSkew: 1` across `zone`); pair with Kubernetes `Descheduler` to rebalance existing Pods after new nodes join |

- **Default `tolerationSeconds: 300` Trap:** Kubernetes automatically injects `not-ready:NoExecute` and `unreachable:NoExecute` tolerations with `tolerationSeconds: 300` into every Pod. When a worker node suffers a hardware failure, stateless Pods wait **5 full minutes** before `node-lifecycle-controller` evicts them unless you explicitly tighten `tolerationSeconds: 30` for fast-failover services.
- **Why `Descheduler` Complements `topologySpreadConstraints`:** `kube-scheduler` evaluates `topologySpreadConstraints` *only at Pod creation time*. When a new empty node joins during scale-out, existing Pods never move onto it automatically unless `Descheduler` (`RemovePodsViolatingTopologySpreadConstraint` / `LowNodeUtilization`) safely evicts excess Pods via the `/eviction` PDB API.
