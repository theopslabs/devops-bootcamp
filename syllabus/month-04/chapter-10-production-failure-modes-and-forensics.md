# Month 4 — Chapter 10: Production Failure Modes & Storage/CNI Forensics

- **Parent Volume:** [Month 4 Handbook Index](../month-04.md)
- **Mandatory Deliverable:** [Architecture 004: Zero-Trust Networking, Gateway API v1, CSI & RBAC](../../docs/architecture/004-zero-trust-networking-and-storage.md)

---

## 1. Three Catastrophic Storage, Routing & CNI Failure Modes

### Failure Mode 1: `StatefulSet` `Multi-Attach` Deadlock After Abrupt Node Loss
- **Mechanics:** Worker Node A experiences a sudden kernel panic or network partition while running `orders-db-0` with an `RWO` EBS volume attached. `node-lifecycle-controller` marks Node A `Ready=Unknown` after `40s` and triggers eviction after `5m`. However, the `StatefulSet` controller **refuses to force-delete `orders-db-0`** while it remains `Terminating`, because if Node A is merely network-partitioned rather than dead, spawning a second `orders-db-0` on Node B and force-attaching the same block volume would cause catastrophic **split-brain filesystem corruption**! The replacement Pod stays stuck in `ContainerCreating` with `Multi-Attach error`.
- **Forensics & Recovery:** `kubectl describe pod orders-db-0`, `kubectl get volumeattachments`; verify Node A's VM is truly terminated (`aws ec2 describe-instances`) before draining/deleting the stale `Node` object.

### Failure Mode 2: `Immediate` Cross-AZ Volume Conflict & `fsGroup` Startup Timeout
- **Mechanics:** A `StorageClass` uses `volumeBindingMode: Immediate` in a 3-AZ cluster; CSI allocates a disk in `us-east-1a` while `kube-scheduler` picks a node in `us-east-1b`, locking the Pod permanently in `Pending` (`volume node affinity conflict`). Separately, default `fsGroupChangePolicy: Always` recursively `chown`s millions of files on every Pod restart, tripping startup/liveness probes for 15+ minutes.
- **Prevention:** Always set `volumeBindingMode: WaitForFirstConsumer` and `fsGroupChangePolicy: OnRootMismatch`.

### Failure Mode 3: Silent `kindnet` Policy Bypass & `Gateway` `RefNotPermitted` Outage
- **Mechanics:** A team tests `default-deny-all` locally on default `kind` (`kindnet`, which silently ignores `NetworkPolicy`), then deploys to Cilium/Calico staging where CoreDNS `UDP 53` egress is immediately dropped—breaking all Service discovery cluster-wide. Meanwhile, cross-namespace `HTTPRoute` backends fail with `ResolvedRefs=False (RefNotPermitted)` without a `ReferenceGrant`.
- **Prevention:** Run Cilium or Calico in `kind` (`disableDefaultCNI: true`), always run a negative isolation test (`nc -zv` must time out), and author `ReferenceGrant`s explicitly.
