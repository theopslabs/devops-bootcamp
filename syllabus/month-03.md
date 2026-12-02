# Month 3 Engineering Handbook: Kubernetes Control Plane & Packet-Level Networking

- **Target Stack:** Kubernetes `v1.36+`, `etcd` `v3.5+` (`bbolt` MVCC), `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, `kubelet` + `containerd` CRI, `kube-proxy` (`iptables` / `IPVS` / Cilium eBPF), CoreDNS, `kind`, `checkov`, `trivy`
- **Mandatory Deliverable:** [Architecture 003: Kubernetes Control Plane & Packet-Level Networking](../docs/architecture/003-k8s-control-plane-and-networking.md)
- **Version Matrix:** [Technology Stack & Version-Lock Specifications](../docs/reference/tech-stack-specs.md)

---

## Volume 3 Chapter Map (12-Chapter Deep-Dive Sub-Book)

| Chapter | Title | Focus Area | Status |
| :--- | :--- | :--- | :--- |
| **01** | [Level-Triggered Reconciliation & Informer Loops](month-03/chapter-01-reconciliation-and-informer-loops.md) | `List-Watch`, Reflector, `DeltaFIFO`, Workqueue, `allowWatchBookmarks` | Available |
| **02** | [`kube-apiserver` Pipeline & API Priority/Fairness](month-03/chapter-02-apiserver-pipeline-and-apf.md) | AuthN, RBAC, Mutating/Validating Admission, Protobuf, APF `FlowSchema` | Available |
| **03** | [`etcd` Raft Consensus, `bbolt` MVCC & Compaction](month-03/chapter-03-etcd-raft-mvcc-and-compaction.md) | Quorum `floor(N/2)+1`, WAL `fsync`, MVCC revisions, `2 GiB` quota | Available |
| **04** | [Pod Sandbox (`pause`), CRI & `kubelet` PLEG/GC](month-03/chapter-04-pod-sandbox-cri-pleg-and-gc.md) | `RunPodSandbox`, shared `CLONE_NEWNET`, exit codes, PLEG & image GC | Available |
| **05** | [Zero-Trust `Deployment` & SecurityContext Hardening](month-03/chapter-05-zero-trust-deployment-and-security-context.md) | `runAsNonRoot`, `seccompProfile`, `readOnlyRootFilesystem`, probes | Available |
| **06** | [`kube-proxy` (`iptables`/`IPVS`/eBPF) & `nf_conntrack`](month-03/chapter-06-kube-proxy-conntrack-and-ebpf.md) | `KUBE-SVC-*` DNAT, `IPVS` O(1), Cilium `sockops`, `KUBE-MARK-MASQ` | Available |
| **07** | [CoreDNS Resolution & `ndots:5` Amplification](month-03/chapter-07-coredns-and-ndots-amplification.md) | `search` path amplification math, NodeLocal DNSCache `NOTRACK` | Available |
| **08** | [`EndpointSlices`, Rollout Drain Race & `Lease` HA](month-03/chapter-08-endpointslices-termination-race-and-leases.md) | `502` `SIGTERM` race, `preStop`, `coordination.k8s.io/v1` `Lease` | Available |
| **09** | [Immutable `ConfigMaps` & Ephemeral `kubectl debug`](month-03/chapter-09-immutable-configmaps-and-ephemeral-debug.md) | `immutable: true`, `crictl`, `nsenter`, `tcpdump`, `dig` | Available |
| **10** | [Production Failure Modes & Packet Forensics](month-03/chapter-10-production-failure-modes-and-forensics.md) | `conntrack` full, `ndots:5` outage, `etcd` `NOSPACE`, rollout `502`s | Available |
| **11** | [Hands-On Labs & Week 4 Two-Fault Capstone](month-03/chapter-11-hands-on-labs-and-capstone.md) | 4 Progressive Labs + Two-Fault Broken-Cluster Triage | Available |
| **12** | [System Design Interview Bank, Rubric & References](month-03/chapter-12-interview-bank-rubric-and-references.md) | 6 System Design Interview Questions, Architecture 003 Rubric & Docs | Available |
