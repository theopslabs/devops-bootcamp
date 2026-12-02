# Month 4 — Chapter 2: `WaitForFirstConsumer`, `fsGroup` & Online Resize

- **Parent Volume:** [Month 4 Handbook Index](../month-04.md)
- **Mandatory Deliverable:** [Architecture 004: Zero-Trust Networking, Gateway API v1, CSI & RBAC](../../docs/architecture/004-zero-trust-networking-and-storage.md)

---

## 1. Learning Objectives

1. **Prevent Cross-AZ Volume Deadlocks:** Contrast `volumeBindingMode: WaitForFirstConsumer` against `Immediate` and `reclaimPolicy: Retain` against `Delete`.
2. **Eliminate Multi-Minute `fsGroup` Startups:** Configure `fsGroupChangePolicy: OnRootMismatch` and `mountOptions: ["noatime"]` alongside online PVC expansion and `VolumeSnapshot` cloning.

---

## 2. Core Concepts & Design Trade-Offs

| Dimension | Option A | Option B | Engineering Trade-Off & Recommendation |
| :--- | :--- | :--- | :--- |
| **Volume Binding** | `Immediate` | `WaitForFirstConsumer` | `Immediate` risks cross-AZ scheduling deadlocks (`volume node affinity conflict`). Always use `WaitForFirstConsumer` for zonal block storage. |
| **Reclaim Policy** | `Delete` | `Retain` | `Delete` destroys cloud disks on `kubectl delete pvc`. Use `Retain` for stateful databases (`PostgreSQL`, `etcd`, `Kafka`). |
| **Access Mode** | `ReadWriteOnce` (`RWO`) | `ReadWriteMany` (`RWX`) | Block CSI (`EBS gp3`) supports `RWO` (single node attach, high IOPS); `RWX` (`EFS`/`NFS`) adds network latency. |
| **`fsGroupChangePolicy`** | `Always` (Default) | `OnRootMismatch` | `Always` recursively `chown`s every file on every Pod start—causing 15m timeouts on millions of files. Always set `OnRootMismatch`. |

- **Online Filesystem Expansion (`allowVolumeExpansion: true`):** Bumping `PVC` storage triggers `external-resizer` -> `ControllerExpandVolume`, followed by `kubelet` calling `NodeExpandVolume` (`resize2fs` / `xfs_growfs`) live while the Pod keeps serving traffic.
- **`VolumeSnapshot` Cloning:** `external-snapshotter` translates `VolumeSnapshot` CRDs into CSI `CreateSnapshot` RPCs, enabling crash-consistent point-in-time clones (`dataSource` in new `PVC`).
- **`mountOptions: ["noatime"]`:** Disables access-time metadata writes on every file read, cutting SSD IOPS overhead on read-heavy databases.
