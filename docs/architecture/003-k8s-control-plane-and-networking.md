# Architecture 003: Kubernetes Control Plane & Packet-Level Networking (v1.36+)

- **Corresponding Handbook:** [Month 3 — Kubernetes Control Plane & Packet-Level Networking](../../syllabus/month-03.md)
- **Author:** `<!-- TODO: Student Name / GitHub Handle -->`
- **Date:** `<!-- TODO: YYYY-MM-DD -->`
- **Cluster Target:** `Kubernetes v1.36+` (`kind` / multi-node control plane)

> **Docs-First Gate:** Complete every `<!-- TODO -->` section in this architecture specification **before** submitting Kubernetes `Deployment`, `Service`, or `ConfigMap` manifests.

---

## 1. Control Plane, `etcd` Raft & Informer Architecture

```mermaid
flowchart TB
  USER["kubectl / GitOps Controller"] -->|"HTTPS + AuthN/AuthZ/Admission"| API["kube-apiserver"]
  API -->|"Raft Quorum Write"| ETCD["etcd v3.5+ (bbolt MVCC B+tree + WAL)"]
  API -->|"List-Watch (resourceVersion)"| INF["Controller Informer Cache -> DeltaFIFO -> Workqueue"]
  INF -->|"Level-Triggered Reconcile"| API
  API -->|"Pod Watch"| KUBELET["kubelet -> containerd CRI -> pause + App Container"]
```

- **`etcd` Quorum & Disk Latency Budget:** `<!-- TODO: Specify etcd member count (3 or 5), floor(N/2)+1 quorum math, NVMe fsync latency budget (< 10ms), and compaction/defrag schedule. -->`
- **Level-Triggered Reconciliation Rationale:** `<!-- TODO: Explain why Informer + DeltaFIFO + Workqueue survives missed watch events without drifting from etcd. -->`

## 2. Pod Sandbox, SecurityContext & Graceful Termination

- **Pause Sandbox & Namespace Sharing:** `<!-- TODO: Document how pause holds CLONE_NEWNET and CLONE_NEWIPC across containers in a Pod. -->`
- **Zero-Trust SecurityContext & QoS:** `<!-- TODO: Document runAsNonRoot: true, numeric runAsUser, allowPrivilegeEscalation: false, readOnlyRootFilesystem: true, drop: [ALL], seccompProfile: RuntimeDefault, automountServiceAccountToken: false, requests/limits, and probes. -->`
- **Termination Race Mitigation:** `<!-- TODO: Explain concurrent EndpointSlice removal vs SIGTERM delivery and preStop + maxUnavailable: 0 alignment. -->`

## 3. Packet-Level Service Networking, `conntrack` & CoreDNS

- **Data Plane Choice (`iptables` vs. `IPVS` vs. Cilium eBPF):** `<!-- TODO: Contrast O(N) iptables chains vs O(1) IPVS/eBPF hash tables and nf_conntrack table sizing. -->`
- **CoreDNS `ndots:5` Amplification Mitigation:** `<!-- TODO: Document search-path amplification math for external domains and trailing-dot / dnsConfig ndots tuning. -->`
- **Immutable ConfigMaps & Secrets:** `<!-- TODO: Explain why immutable: true eliminates silent live drift and reduces kube-apiserver watch pressure. -->`

## 4. Low-Level Verification Evidence

| Check | Command | Expected Result | Observed Output |
| :--- | :--- | :--- | :--- |
| API & `etcd` Health | `kubectl get --raw='/readyz?verbose'` & `etcdctl endpoint status` | `readyz check passed`, healthy Raft leader | `<!-- TODO -->` |
| IaC Security Gate | `checkov -f <manifest>.yaml --framework kubernetes` | Exit `0`, zero failures | `<!-- TODO -->` |
| Trivy Config Scan | `trivy config --severity HIGH,CRITICAL --exit-code 1 .` | Exit `0`, zero findings | `<!-- TODO -->` |
| Packet & DNS Trace | `kubectl get endpointslices` & `dig`/`nsenter` | Populated endpoints; expected DNS QPS | `<!-- TODO -->` |

## 5. Acceptance Rubric Checklist

- [ ] Pinned semantic image tags (zero `:latest`) on every container.
- [ ] Non-root `SecurityContext` (`runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `drop: [ALL]`, `seccompProfile: RuntimeDefault`).
- [ ] Explicit CPU/memory `requests` and `limits` plus `livenessProbe` and `readinessProbe`.
- [ ] `Service` selector matches Pod labels, `EndpointSlices` are verified healthy, and `ConfigMap` is `immutable: true`.
