# Month 3 — Chapter 8: `EndpointSlices`, Termination Race & `Lease` HA

- **Parent Volume:** [Month 3 Handbook Index](../month-03.md)
- **Mandatory Deliverable:** [Architecture 003: K8s Control Plane & Networking](../../docs/architecture/003-k8s-control-plane-and-networking.md)

---

## 1. Learning Objectives

1. **Eliminate Rollout `502` Termination Races:** Explain why concurrent `EndpointSlice` removal and `kubelet` `SIGTERM` delivery drop in-flight connections unless `preStop` / graceful drain delays are enforced.
2. **Understand `coordination.k8s.io/v1` `Lease` Leader Election:** Trace how 3-replica `kube-controller-manager` and `kube-scheduler` elect one active leader via `etcd` CAS renewals.

---

## 2. Core Concepts & Verification

- **The Rollout `502` Termination Race:** When a Deployment scales down or rolls out, two independent asynchronous loops fire simultaneously: (1) `kubelet` sends `SIGTERM` to the Pod container, and (2) `EndpointSlice` controller marks `conditions.ready: false` -> `kube-apiserver` notifies `kube-proxy` across all nodes -> `kube-proxy` deletes the Pod IP from `iptables`/`IPVS`. Because kernel rule propagation across 50 worker nodes takes `1–3 seconds`, remote nodes continue forwarding brand-new TCP `SYN` packets to the terminating Pod *after* `SIGTERM` closed its listener—causing intermittent `502 Bad Gateway` errors! Fix by combining `maxUnavailable: 0` with a `>= 5s` graceful drain delay before closing the HTTP listener inside `terminationGracePeriodSeconds: 30`.
- **Distributed Leader Election via `Lease`:** High-availability control planes run 3 replicas of `kube-controller-manager` and `kube-scheduler`, yet only one active leader may mutate `ReplicaSets` or bind Pods. Active leaders atomically update `Lease` (`spec.holderIdentity`, `spec.renewTime`) in `kube-system` every `2s` (`retryPeriod`). If `renewTime + leaseDurationSeconds` (`15s`) expires, standbys race via optimistic concurrency (`resourceVersion` CAS) to acquire leadership cleanly.

```bash
kubectl get endpointslices -n production -l kubernetes.io/service-name=orders-api-svc -o yaml
kubectl get leases -n kube-system
```
