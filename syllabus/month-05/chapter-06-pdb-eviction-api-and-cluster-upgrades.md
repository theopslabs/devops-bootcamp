# Month 5 — Chapter 6: `PodDisruptionBudget`, `kubectl drain` & Cluster Upgrades

- **Parent Volume:** [Month 5 Handbook Index](../month-05.md)
- **Mandatory Deliverable:** [Runbook 005: Kubernetes Incident Post-Mortems](../../docs/runbooks/005-k8s-incident-post-mortems.md)

---

## 1. Learning Objectives

1. **Trace the Kubernetes Eviction API:** Explain how `kubectl drain` cordons nodes (`node.kubernetes.io/unschedulable:NoSchedule`) and issues `POST /pods/<name>/eviction` against `PodDisruptionBudget` (`429` rejections).
2. **Execute Zero-Downtime Minor Upgrades:** Sequence `etcd` backups, `kubent`/`pluto` API deprecation scans, control-plane-first upgrades, and version-skew compliance (`kubelet <= kube-apiserver`, max 3 minor versions behind).

---

## 2. Core Concepts & Safe Drain Mechanics

Executing `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data` performs two distinct operations:
1. **Cordon (`spec.unschedulable: true`):** Automatically attaches the `node.kubernetes.io/unschedulable:NoSchedule` taint so `kube-scheduler` stops placing new Pods onto the node.
2. **Eviction API (`POST /pods/<name>/eviction`):** Rather than calling `DELETE /pods/<name>` directly, `drain` (along with Karpenter consolidation and VPA Updater) calls the Eviction subresource. `kube-apiserver` checks matching `PodDisruptionBudget` objects: if `currentHealthy - 1 < minAvailable` (`disruptionsAllowed == 0`), the API server rejects the eviction with `429 Too Many Requests` and `drain` retries with backoff until replacement Pods pass `readinessProbe` on healthy nodes. Never configure `minAvailable: 100%`, `minAvailable >= replicas`, or `maxUnavailable: 0` on production workloads!

### Minor-Version Upgrade Sequence (`v1.35 -> v1.36`)
1. Back up `etcd` (`etcdctl snapshot save`) and verify snapshot integrity.
2. Scan live cluster manifests for removed API versions using **`kubent`** or **`pluto`**.
3. Verify all `PDB`s have `disruptionsAllowed >= 1`.
4. Upgrade control-plane nodes first (`kube-apiserver` -> `kube-controller-manager` -> `kube-scheduler`), then surge-drain and upgrade worker nodes one AZ at a time (respecting version skew: `kubelet` may be up to 3 minor versions behind `kube-apiserver`, never newer).

- **Reference:** Configuring `PodDisruptionBudget`: <https://kubernetes.io/docs/tasks/run-application/configure-pdb/>
