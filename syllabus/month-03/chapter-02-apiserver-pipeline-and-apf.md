# Month 3 — Chapter 2: `kube-apiserver` Pipeline & API Priority/Fairness

- **Parent Volume:** [Month 3 Handbook Index](../month-03.md)
- **Mandatory Deliverable:** [Architecture 003: K8s Control Plane & Networking](../../docs/architecture/003-k8s-control-plane-and-networking.md)

---

## 1. Learning Objectives

1. **Trace the 4 Synchronous Admission Gates:** Follow AuthN -> RBAC AuthZ -> Sequential Mutating Admission -> Parallel Validating Admission (`ValidatingAdmissionPolicy` CEL & Webhooks) -> Protobuf `etcd` write.
2. **Protect Control-Plane Liveness via APF:** Explain how `FlowSchema` and `PriorityLevelConfiguration` isolate `kubelet` heartbeats from noisy `LIST` storms.

---

## 2. Core Concepts & Request Lifecycle

Every mutating request (`POST`, `PUT`, `PATCH`, `DELETE`) traverses four strict synchronous gates inside `kube-apiserver` before reaching `etcd`:

1. **Authentication:** Validates X.509 client certificates, OIDC bearer JWTs, or projected `ServiceAccount` tokens (`/var/run/secrets/kubernetes.io/serviceaccount/token`). Unauthenticated callers receive `401 Unauthorized`.
2. **Authorization (RBAC):** Evaluates additive `Role`/`ClusterRole` rules against `(Subject, Verb, APIGroup, Resource, Namespace, ResourceName)`. Missing permissions immediately abort with `403 Forbidden`.
3. **Mutating Admission Webhooks & Built-In Mutators:** Executes sequentially (`LimitRanger`, `PodSecurity`, sidecar injectors), modifying the object via JSONPatch.
4. **Object Schema Validation + Validating Admission (`ValidatingAdmissionPolicy` CEL / Webhooks):** Executes **in parallel** after all mutations settle, enforcing Pod Security Admission (`restricted`) and organizational CEL policies. Only after passing every validator does `kube-apiserver` serialize the object to **Protobuf** (halving CPU/memory allocation compared to JSON for internal watches) and write to `etcd`.

### API Priority & Fairness (`flowcontrol.apiserver.k8s.io/v1`)
Because `kube-apiserver` is the single funnel for both critical `kubelet` node heartbeats (`Lease` renewals) and noisy client `LIST` queries, an uncontrolled controller issuing hundreds of unindexed `LIST /pods` calls could exhaust API server goroutines and cause healthy nodes to flip `NotReady`. **APF** classifies incoming requests via `FlowSchema` rules into isolated `PriorityLevelConfiguration` queues (`system`, `node-high`, `leader-election`, `workload-low`), applying shuffle-sharding fair-queuing so noisy tenants receive `429 Too Many Requests` without starving `kubelet` heartbeats or `etcd` leader elections.

```bash
# Inspect live readiness checks and APF / request latency metrics directly from kube-apiserver
kubectl get --raw='/readyz?verbose'
kubectl get --raw='/metrics' | grep -E 'apiserver_request_duration_seconds|flowcontrol' | head -n 20
```

- **Reference:** API Priority & Fairness: <https://kubernetes.io/docs/concepts/cluster-administration/flow-control/>
