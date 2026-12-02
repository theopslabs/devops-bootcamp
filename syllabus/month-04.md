# Month 4 Engineering Handbook: Storage Internals, Gateway API v1 & Zero-Trust CNI

- **Target Stack:** Kubernetes `v1.36+`, CSI Storage Drivers, `Gateway API v1` (`gateway.networking.k8s.io/v1`), Envoy xDS Control Plane, Cilium `v1.16+` (eBPF) / Calico `v3.29+`, RBAC, Pod Security Admission (`restricted`)
- **Mandatory Deliverable:** [Architecture 004: Zero-Trust Networking, Gateway API v1, CSI Storage & RBAC](../docs/architecture/004-zero-trust-networking-and-storage.md)
- **Version Matrix:** [Technology Stack & Version-Lock Specifications](../docs/reference/tech-stack-specs.md)

---

## Volume 4 Chapter Map (12-Chapter Deep-Dive Sub-Book)

| Chapter | Title | Focus Area | Status |
| :--- | :--- | :--- | :--- |
| **01** | [CSI gRPC Architecture & Block Mount Lifecycle](month-04/chapter-01-csi-grpc-and-block-mount-lifecycle.md) | `CreateVolume`, `ControllerPublish`, `NodeStage`, `NodePublish` | Available |
| **02** | [`WaitForFirstConsumer`, `fsGroup` & Online Resize](month-04/chapter-02-waitforfirstconsumer-fsgroup-and-resize.md) | `OnRootMismatch`, `resize2fs`/`xfs_growfs`, `VolumeSnapshot`, `noatime` | Available |
| **03** | [`StatefulSet` Identity, Headless DNS & Split-Brain](month-04/chapter-03-statefulset-identity-and-split-brain.md) | Ordinal DNS, `RWO` vs `RWX`, `Multi-Attach` safety | Available |
| **04** | [Gateway API `v1` & Envoy xDS Control Plane](month-04/chapter-04-gateway-api-v1-and-envoy-xds.md) | `GatewayClass`, `Gateway`, `HTTPRoute`, `ReferenceGrant`, `LDS`/`RDS`/`CDS`/`EDS` | Available |
| **05** | [Cilium eBPF Identity Security vs. `iptables` CNI](month-04/chapter-05-cilium-ebpf-vs-iptables-cni.md) | `tc`/`sockops`, `O(1)` Security IDs, L7 `cilium-envoy`, Hubble | Available |
| **06** | [Zero-Trust `NetworkPolicy` & CoreDNS Egress](month-04/chapter-06-zero-trust-networkpolicy-and-dns.md) | Default-deny `Ingress`/`Egress`, explicit `UDP/TCP 53`, negative tests | Available |
| **07** | [Least-Privilege RBAC & Escalation Vectors](month-04/chapter-07-least-privilege-rbac-and-escalation.md) | Additive allow model, `pods/exec`, `secrets: list`, `resourceNames` | Available |
| **08** | [Pod Security Admission (`restricted`) Enforcement](month-04/chapter-08-pod-security-admission-restricted.md) | `enforce`/`audit`/`warn`, `seccompProfile`, non-root invariants | Available |
| **09** | [Annotated Production YAML & Low-Level Inspection](month-04/chapter-09-annotated-manifests-and-inspection.md) | `StorageClass`, `StatefulSet`, `Gateway`/`HTTPRoute`, `NetworkPolicy`, `Role` | Available |
| **10** | [Production Failure Modes & Storage/CNI Forensics](month-04/chapter-10-production-failure-modes-and-forensics.md) | `Multi-Attach` deadlock, `Immediate` AZ conflict, `kindnet` silent bypass | Available |
| **11** | [Hands-On Labs & Week 4 Storage/Policy Capstone](month-04/chapter-11-hands-on-labs-and-capstone.md) | 4 Progressive Labs + Broken Storage/RBAC/NetPol Triage | Available |
| **12** | [System Design Interview Bank, Rubric & References](month-04/chapter-12-interview-bank-rubric-and-references.md) | 5 System Design Interview Questions, Architecture 004 Rubric & Docs | Available |
