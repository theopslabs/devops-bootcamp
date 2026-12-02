# Month 5 Engineering Handbook: K8s Scheduler Internals, Linux OOM & Chaos Debugging

- **Target Stack:** Kubernetes `v1.36+`, `kube-scheduler` Scheduling Framework, Linux Kernel OOM-Killer (`oom_score_adj`), `autoscaling/v2` HPA, VPA / KEDA, `policy/v1` PDB, `ResourceQuota`, `LimitRange`, `crictl`, `dmesg`, `ss`, `dig`, `journalctl`
- **Mandatory Deliverable:** [Runbook 005: Kubernetes Incident Post-Mortems & Chaos Diagnostics](../docs/runbooks/005-k8s-incident-post-mortems.md)
- **Version Matrix:** [Technology Stack & Version-Lock Specifications](../docs/reference/tech-stack-specs.md)

---

## Volume 5 Chapter Map (12-Chapter Deep-Dive Sub-Book)

| Chapter | Title | Focus Area | Status |
| :--- | :--- | :--- | :--- |
| **01** | [`kube-scheduler` 2-Phase Cycle & Scale Sampling](month-05/chapter-01-kube-scheduler-2phase-and-sampling.md) | `activeQ`, `Filter` predicates, `Score`, `percentageOfNodesToScore` | Available |
| **02** | [Taints, Affinity, `topologySpreadConstraints` & Descheduler](month-05/chapter-02-taints-affinity-topology-and-descheduler.md) | `NoExecute`, `podAntiAffinity` `O(N^2)`, `maxSkew`, `Descheduler` | Available |
| **03** | [Linux OOM-Killer `oom_score_adj`, QoS & `tmpfs` Accounting](month-05/chapter-03-linux-oom-killer-qos-and-tmpfs.md) | `Guaranteed` (`-997`), `Burstable` (`2..999`), `BestEffort` (`1000`), `evictionHard` | Available |
| **04** | [Health Probes (`startup`/`readiness`/`liveness`) & Drain Loops](month-05/chapter-04-health-probes-and-graceful-drains.md) | Probe state machine, `preStop`, avoiding cascading DB restart loops | Available |
| **05** | [`HPA v2` Calculus, `ContainerResource`, VPA & KEDA](month-05/chapter-05-hpa-calculus-vpa-and-keda.md) | `10%` deadband, stabilization windows, sidecar metric dilution | Available |
| **06** | [`PodDisruptionBudget`, `kubectl drain` & Cluster Upgrades](month-05/chapter-06-pdb-eviction-api-and-cluster-upgrades.md) | `/eviction` `429` rejections, `kubeReserved`, version-skew upgrades | Available |
| **07** | [`ResourceQuota`, `LimitRange` & `Node.Status.Allocatable`](month-05/chapter-07-resourcequota-limitrange-and-allocatable.md) | Quota headroom math, `kubeReserved`/`systemReserved` protection | Available |
| **08** | [Annotated Production Resilience & Scaling Suite](month-05/chapter-08-annotated-resilience-and-scaling-suite.md) | Production `ResourceQuota`, `LimitRange`, `Guaranteed` QoS, `PDB`, `HPA` | Available |
| **09** | [Read-Only Node & Kernel Diagnostic Forensics](month-05/chapter-09-read-only-node-and-kernel-forensics.md) | `oom_score_adj`, `dmesg`, `journalctl`, `crictl`, `ss`, `dig` | Available |
| **10** | [Production Failure Modes & Cascading Outages](month-05/chapter-10-production-failure-modes-and-outages.md) | Probe death spiral, OOM domino, PDB drain lock, preemption cascade | Available |
| **11** | [Hands-On Labs & 5-Scenario Chaos Challenge](month-05/chapter-11-hands-on-labs-and-5-chaos-scenarios.md) | Labs 1–3 + 5 Diagnostic-Only Chaos Scenarios (Rule 4) | Available |
| **12** | [System Design Interview Bank, Rubric & References](month-05/chapter-12-interview-bank-rubric-and-references.md) | 5 System Design Interview Questions, Runbook 005 Rubric & Docs | Available |
