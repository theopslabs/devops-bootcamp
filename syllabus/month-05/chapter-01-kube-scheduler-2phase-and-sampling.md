# Month 5 — Chapter 1: `kube-scheduler` 2-Phase Cycle & Scale Sampling

- **Parent Volume:** [Month 5 Handbook Index](../month-05.md)
- **Mandatory Deliverable:** [Runbook 005: Kubernetes Incident Post-Mortems](../../docs/runbooks/005-k8s-incident-post-mortems.md)

---

## 1. Learning Objectives

1. **Trace the Scheduling Framework Cycle:** Follow `activeQ` -> `PreFilter`/`Filter` -> `PreScore`/`Score` -> `Reserve` -> asynchronous `Bind`.
2. **Understand Scale Optimization:** Explain `percentageOfNodesToScore` (`50% -> 10%`) and why `Filter` evaluates **`requests` only** while ignoring `limits`.

---

## 2. Core Concepts & Scheduling Architecture

Every unscheduled Pod (`spec.nodeName == ""`) enters `kube-scheduler`'s `PriorityQueue` (`activeQ` -> `backoffQ` -> `unschedulableQ`) and traverses a serial in-memory Scheduling Cycle followed by an asynchronous Binding Cycle:

```mermaid
flowchart TB
  Q["activeQ (Sorted by PriorityClass)"] -->|"Pop Pod"| PRE["PreFilter + Filter Phase (Parallel across Nodes)"]
  PRE -->|"0 Feasible Nodes"| UN["unschedulableQ + FailedScheduling Event (Pending)"]
  PRE -->|"Feasible Nodes Remain"| SCORE["PreScore + Score Phase (0-100 Normalized Sum)"]
  SCORE -->|"Highest Score Node"| RES["Reserve (Optimistic In-Memory Cache Claim)"]
  RES -->|"Async Binding Goroutine"| BIND["POST /pods/<name>/binding -> etcd nodeName=<node>"]
```

### Phase 1: Filtering (`Predicates`)
`Filter` plugins run in parallel across nodes and eliminate any node incapable of hosting the Pod:
- **`NodeResourcesFit`:** Sums `spec.containers[].resources.requests` (plus `max(initContainer requests)`) against `Node.Status.Allocatable` minus already-bound Pods. **`limits` are completely ignored during scheduling**—which is why memory overcommit happens if `limits >> requests`!
- **`TaintToleration`:** Rejects nodes carrying `NoSchedule` or `NoExecute` taints unless the Pod declares a matching `toleration`.
- **`NodeAffinity` & `VolumeBinding`:** Enforces hard `requiredDuringSchedulingIgnoredDuringExecution` rules and `WaitForFirstConsumer` CSI AZ topology.
- **`PodTopologySpread`:** Rejects nodes that would violate `whenUnsatisfiable: DoNotSchedule` `maxSkew` across `topology.kubernetes.io/zone` or `kubernetes.io/hostname`.

### Phase 2: Scoring, Sampling & Preemption
Surviving feasible nodes are scored `0–100` across weighted plugins (`NodeResourcesBalancedAllocation`, `ImageLocality`, `InterPodAffinity`, `PodTopologySpread` `ScheduleAnyway`), selecting the highest total score. To avoid bottlenecking 5,000-node clusters, `kube-scheduler` stops scoring once it evaluates **`percentageOfNodesToScore`** (auto-tuned from `50%` at 100 nodes down to `10%` at 5,000 nodes, rotated round-robin across zones). If `activeQ` finds 0 feasible nodes for a high-`PriorityClass` Pod, `kube-scheduler` simulates evicting lower-priority Pods, sets `status.nominatedNodeName`, and triggers graceful deletion.

- **Reference:** Kubernetes Scheduling Framework: <https://kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/>
