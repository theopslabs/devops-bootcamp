# Month 4 — Chapter 1: CSI gRPC Architecture & Block Mount Lifecycle

- **Parent Volume:** [Month 4 Handbook Index](../month-04.md)
- **Mandatory Deliverable:** [Architecture 004: Zero-Trust Networking, Gateway API v1, CSI & RBAC](../../docs/architecture/004-zero-trust-networking-and-storage.md)

---

## 1. Learning Objectives

1. **Trace Out-of-Tree CSI gRPC Execution:** Follow `CreateVolume` -> `ControllerPublishVolume` -> `NodeStageVolume` -> `NodePublishVolume`.
2. **Understand Two-Stage Node Mounting & `CSINode` Topology:** Explain why CSI formats and mounts block devices once globally (`NodeStageVolume`) before bind-mounting per Pod (`NodePublishVolume`), and how `CSINode` advertises AZ topology keys (`topology.ebs.csi.aws.com/zone`) to `kube-scheduler`.

---

## 2. Core Concepts & CSI Sequence

Prior to Kubernetes v1.13, cloud storage drivers lived inside `kube-controller-manager` and `kubelet`. The **Container Storage Interface (CSI)** decouples storage plugins into out-of-tree gRPC microservices split between a cluster-scoped Controller (`Deployment`) and a per-node DaemonSet:

```mermaid
sequenceDiagram
  participant STS as StatefulSet Controller
  participant K8S as kube-apiserver
  participant PROV as CSI external-provisioner
  participant ATT as CSI external-attacher
  participant CTRL as CSI Controller Plugin
  participant KUB as Worker kubelet
  participant NODE as CSI Node Plugin (DaemonSet)

  STS->>K8S: Create Pod db-0 + PVC data-db-0
  K8S-->>PROV: Pod scheduled to worker-az1 -> Watch PVC
  PROV->>CTRL: gRPC CreateVolume(topology=az1, 10Gi)
  CTRL-->>PROV: VolumeID vol-0abc123
  PROV->>K8S: Bind PV <-> PVC
  K8S-->>ATT: Watch VolumeAttachment(vol-0abc123, worker-az1)
  ATT->>CTRL: gRPC ControllerPublishVolume(Attach block device)
  CTRL-->>ATT: Device Path (/dev/nvme1n1)
  KUB->>NODE: gRPC NodeStageVolume(staging_target_path)
  NODE->>NODE: blkid -> mkfs.ext4 -> mount global staging dir
  KUB->>NODE: gRPC NodePublishVolume(target_path, staging_target_path)
  NODE->>NODE: mount --bind staging -> /var/lib/kubelet/pods/.../mounts/data
```

- **`NodeStageVolume` vs. `NodePublishVolume`:** Formatting and mounting `/dev/nvme1n1` once globally during `NodeStageVolume` allows `NodePublishVolume` to execute a cheap Linux `mount --bind` into each Pod's private `/var/lib/kubelet/pods/<uid>/volumes/kubernetes.io~csi/.../mount` directory, which `containerd` then projects into the container's `CLONE_NEWNS` namespace.
- **`CSINode` Topology & `VolumeAttachment` Objects:** On startup, the CSI Node DaemonSet registers a `CSINode` object recording the node's storage zone (`topology.ebs.csi.aws.com/zone: us-east-1a`) and `maxVolumesPerNode` (e.g., `25` EBS attachments per EC2 instance). When `external-attacher` calls `ControllerPublishVolume`, it persists a cluster-scoped `VolumeAttachment` object—giving operators a direct audit trail (`kubectl get volumeattachments`) of which node currently owns each block volume.

- **Reference:** Kubernetes CSI & Volumes: <https://kubernetes.io/docs/concepts/storage/volumes/>
