# Month 4 — Chapter 3: `StatefulSet` Identity, Headless DNS & Split-Brain

- **Parent Volume:** [Month 4 Handbook Index](../month-04.md)
- **Mandatory Deliverable:** [Architecture 004: Zero-Trust Networking, Gateway API v1, CSI & RBAC](../../docs/architecture/004-zero-trust-networking-and-storage.md)

---

## 1. Learning Objectives

1. **Contrast `StatefulSet` vs. `Deployment`:** Explain deterministic ordinal identity (`db-0`, `db-1`), Headless Service (`clusterIP: None`) DNS A-records, and per-ordinal `volumeClaimTemplates`.
2. **Understand `RWO` Split-Brain Protection & Update Strategies:** Explain why Kubernetes refuses to auto-force-delete a `Terminating` `StatefulSet` Pod when a node disappears abruptly, and tune `podManagementPolicy` (`OrderedReady` vs. `Parallel`) + `RollingUpdate.partition`.

---

## 2. Core Concepts & Guarantees

Unlike a `Deployment` (where replicas share random hashes and *cannot* safely share a single `ReadWriteOnce` block disk), a `StatefulSet` provides strict identity and storage guarantees:
- **Deterministic Ordinals & Dedicated PVCs:** Assigns predictable names (`orders-cache-0`, `orders-cache-1`) and provisions one dedicated `PVC` per ordinal via `volumeClaimTemplates`. Note that scaling *down* a `StatefulSet` from `3` to `1` does **not** automatically delete `data-orders-cache-2` or `data-orders-cache-1` PVCs (`persistentVolumeClaimRetentionPolicy: Retain` default), preventing accidental data loss.
- **Headless Service (`clusterIP: None`) DNS:** CoreDNS skips virtual `ClusterIP` allocation and publishes individual Pod A-records (`orders-cache-0.orders-cache-headless.app-prod.svc.cluster.local`), allowing Raft, etcd, Redis, and Kafka clusters to address exact peer ordinals.
- **At-Most-One Pod Per Ordinal (Split-Brain Safety):** If Worker Node A drops off the network abruptly, `StatefulSet` never force-deletes `orders-cache-0` while it remains `Terminating`—because if Node A is merely network-partitioned, attaching the same `RWO` block disk to a second `orders-cache-0` on Node B would cause irreversible filesystem corruption!
- **`OrderedReady` vs. `Parallel` & `partition` Canaries:** `OrderedReady` (default) starts `0 -> 1 -> 2` sequentially and terminates `2 -> 1 -> 0` in reverse; `Parallel` launches/terminates all ordinals simultaneously for clusters managing their own quorum. Setting `updateStrategy.rollingUpdate.partition: 2` updates only ordinals `>= 2` (`orders-cache-2`) as a safe stateful canary before rolling `1` and `0`.

- **Reference:** Kubernetes `StatefulSet` Concepts: <https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/>
