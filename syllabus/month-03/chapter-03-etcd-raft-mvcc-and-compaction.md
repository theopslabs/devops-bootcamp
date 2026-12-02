# Month 3 — Chapter 3: `etcd` Raft Consensus, `bbolt` MVCC & Compaction

- **Parent Volume:** [Month 3 Handbook Index](../month-03.md)
- **Mandatory Deliverable:** [Architecture 003: K8s Control Plane & Networking](../../docs/architecture/003-k8s-control-plane-and-networking.md)

---

## 1. Learning Objectives

1. **Compute Raft Quorum Math (`floor(N/2) + 1`):** Explain why 3-node and 5-node `etcd` clusters tolerate 1 and 2 failures respectively, while a 2-node cluster has **worse** availability than 1 node.
2. **Diagnose WAL `fsync` Storms & `NOSPACE` Alarms:** Monitor `etcd_disk_wal_fsync_duration_seconds` (`< 10 ms` NVMe budget) and MVCC compaction/defragmentation against the `2 GiB` default backend quota.

---

## 2. Core Concepts & `etcdctl` Forensics

`etcd` persists every cluster object inside an on-disk **`bbolt` B+tree** key-value engine replicated across members using the **Raft consensus algorithm**:

| Members (`N`) | Quorum Required | Tolerated Failures | Architectural Verdict |
| :--- | :--- | :--- | :--- |
| `1` | `1` | `0` | Dev/Lab only (`kind`) |
| `2` | `2` | `0` | **Catastrophic Anti-Pattern** — 2 failure points, 0 fault tolerance |
| `3` | `2` | `1` | Multi-AZ production baseline (`us-east-1a/b/c`) |
| `5` | `3` | `2` | High-scale production (1 AZ loss + 1 simultaneous upgrade) |

- **WAL `fsync` Latency Sensitivity:** The Raft Leader appends every write to its Write-Ahead Log (`wal/*.wal`) and waits for `fdatasync(2)` on local disk **and** quorum followers before acknowledging `kube-apiserver`. Default `heartbeat-interval` is `100 ms` and `election-timeout` is `1000 ms`. If `fsync` p99 exceeds `25 ms` (common on shared spinning disks or burst-depleted `gp2` EBS), followers miss heartbeats, triggering **Raft leader election storms** that stall all `kubectl` and controller writes cluster-wide.
- **MVCC Revisions, Compaction & `NOSPACE`:** `etcd` never overwrites keys in place; every mutation writes a new revision (`revision++`), enabling historical `?watch=true&resourceVersion=...` streams. Without periodic auto-compaction (`--auto-compaction-retention=1h`) and `etcdctl defrag`, `bbolt` pages bloat until hitting `--quota-backend-bytes` (`2 GiB` default, `8 GiB` hard ceiling), raising `ALARM: NOSPACE` and locking the entire cluster into read-only maintenance mode.

```bash
kubectl exec -n kube-system etcd-bootcamp-k8s-control-plane -- \
  etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key endpoint status -w table
```

- **Reference:** Operating `etcd` Clusters for Kubernetes: <https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/>
