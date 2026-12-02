# Architecture 004: Zero-Trust Networking, Gateway API v1, CSI Storage & RBAC

- **Corresponding Handbook:** [Month 4 — Storage Internals, Gateway API & Zero-Trust CNI](../../syllabus/month-04.md)
- **Author:** `<!-- TODO: Student Name / GitHub Handle -->`
- **Date:** `<!-- TODO: YYYY-MM-DD -->`
- **Cluster Target:** `Kubernetes v1.36+` (Cilium `v1.16+` / Calico `v3.29+`, Gateway API `v1`, CSI)

> **Docs-First Gate:** Complete every `<!-- TODO -->` section in this architecture specification **before** writing `StorageClass`, `StatefulSet`, `Gateway`, `HTTPRoute`, `NetworkPolicy`, or `Role` manifests.

---

## 1. CSI Storage & Stateful Workload Architecture

```mermaid
sequenceDiagram
  participant STS as StatefulSet (db-0)
  participant PVC as PersistentVolumeClaim
  participant PROV as CSI external-provisioner
  participant CTRL as CSI Controller (Attach)
  participant NODE as CSI Node DaemonSet (Stage + Publish)

  STS->>PVC: Request 10Gi (WaitForFirstConsumer)
  PVC->>CTRL: Schedule Pod -> Create & Attach Block Volume in Same AZ
  CTRL-->>NODE: Block Device Attached (/dev/nvme1n1)
  NODE->>NODE: NodeStageVolume (mkfs.ext4) + NodePublishVolume (fsGroup chown)
```

- **StorageClass & Binding Mode:** `<!-- TODO: Justify WaitForFirstConsumer over Immediate, allowVolumeExpansion: true, and reclaimPolicy: Retain for stateful databases. -->`
- **Non-Root Volume Permissions (`fsGroup`):** `<!-- TODO: Document runAsUser, fsGroup, and fsGroupChangePolicy: OnRootMismatch rationale. -->`

## 2. Gateway API `v1` & Envoy xDS Traffic Topology

- **`GatewayClass`:** `<!-- TODO: e.g., io.cilium/gateway-controller or gateway.envoyproxy.io/gatewayclass-controller -->`
- **`Gateway` Listener & `allowedRoutes`:** `<!-- TODO: Document namespace selector restricting which teams can attach routes to shared TLS listeners. -->`
- **`HTTPRoute` & `ReferenceGrant`:** `<!-- TODO: Document path/header rules, weighted canary split, and cross-namespace ReferenceGrant boundaries. -->`

## 3. Zero-Trust Micro-Segmentation (`NetworkPolicy` & Cilium eBPF)

- **Default-Deny Baseline:** `<!-- TODO: Confirm empty podSelector {} blocking Ingress and Egress in application namespaces. -->`
- **Explicit Allow Matrix:**

| Source | Destination | Protocol / Port | L7 / DNS Constraint |
| :--- | :--- | :--- | :--- |
| App Pods (`app-prod`) | `kube-system` (`k8s-app=kube-dns`) | `UDP/TCP 53` | Mandatory CoreDNS egress under default-deny |
| `Gateway` (`gateway-infra`) | `orders-api` (`app-prod`) | `TCP 8080` | Ingress only from Gateway namespace/labels |
| `orders-api` (`app-prod`) | `orders-cache` (`app-prod`) | `TCP 6379` | Least-privilege east-west cache access |

## 4. Least-Privilege RBAC & Pod Security Admission (`restricted`)

- **Namespace PSA Enforcement:** `pod-security.kubernetes.io/enforce: restricted`
- **RBAC Scoping Matrix:**

| ServiceAccount | Role / ClusterRole | Exact API Groups & Resources | Allowed Verbs (No `"*"`) | `resourceNames` Scope |
| :--- | :--- | :--- | :--- | :--- |
| `<!-- TODO -->` | `Role` (Namespace-scoped) | `configmaps` | `get`, `watch` | `<!-- TODO: exact name -->` |

## 5. Verification Evidence

| Check | Command | Pass Criteria | Observed Output |
| :--- | :--- | :--- | :--- |
| CSI Persistence & Resize | Delete `db-0` & resize PVC | Same PV rebound; filesystem expanded online | `<!-- TODO -->` |
| Gateway API xDS Sync | `kubectl describe httproute` | `Accepted=True`, `ResolvedRefs=True` | `<!-- TODO -->` |
| CNI Negative Isolation Test | Denied cross-pod `curl` vs allowed path | Denied path times out (`DROPPED`); allowed `200` | `<!-- TODO -->` |
| RBAC Audit | `kubectl auth can-i --list --as=system:serviceaccount:<ns>:<sa>` | Zero `"*"` wildcards; unauthorized verbs `no` | `<!-- TODO -->` |

## 6. Acceptance Rubric Checklist

- [ ] `StatefulSet` enforces `WaitForFirstConsumer`, `Retain`, `fsGroup` + `OnRootMismatch`, and non-root `SecurityContext`.
- [ ] `Gateway` + `HTTPRoute` enforce namespace `allowedRoutes` boundaries without legacy `Ingress` annotations.
- [ ] Default-deny `NetworkPolicy` isolates namespaces with explicit CoreDNS `53` egress and proven negative isolation.
- [ ] Zero `"*"` verbs/resources/apiGroups in any `Role` or `ClusterRole`; PSA `restricted` active.
