# Month 5 — Chapter 7: `ResourceQuota`, `LimitRange` & `Node.Status.Allocatable`

- **Parent Volume:** [Month 5 Handbook Index](../month-05.md)
- **Mandatory Deliverable:** [Runbook 005: Kubernetes Incident Post-Mortems](../../docs/runbooks/005-k8s-incident-post-mortems.md)

---

## 1. Learning Objectives

1. **Size `ResourceQuota` for HPA Headroom:** Ensure `ResourceQuota` never silently blocks `HPA maxReplicas` scale-outs (`ReplicaSet FailedCreate`).
2. **Protect Node Daemons via `kubeReserved` & `systemReserved`:** Calculate `Node.Status.Allocatable = Capacity - kubeReserved - systemReserved - evictionHard`.

---

## 2. Best Practices, Allocatable Math & Anti-Patterns

Every worker node reserves explicit CPU, memory, and ephemeral storage for OS daemons (`sshd`, `systemd`, `journald`) and Kubernetes node daemons (`kubelet`, `containerd`) before advertising schedulable capacity:

$$\text{Node.Status.Allocatable} = \text{Node.Status.Capacity} - \text{kubeReserved} - \text{systemReserved} - \text{evictionHard}$$

- **Why `ResourceQuota` + `LimitRange` Must Work Together:** Once a `ResourceQuota` defines `requests.cpu` or `limits.memory` in a namespace, `kube-apiserver` **rejects every new Pod** that omits explicit `requests` or `limits`! Pairing `ResourceQuota` with a `LimitRange` injects safe `defaultRequest`/`default` bounds automatically (eliminating accidental `BestEffort` Pods), while sizing `ResourceQuota` cleanly above `HPA.maxReplicas * pod.requests` prevents silent `ReplicaSet FailedCreate` scale-out failures.
- **Anti-Pattern:** Allowing Pods to schedule against 100% of raw EC2/VM RAM without `kubeReserved` / `systemReserved`—under peak load `kubelet` and `containerd` starve, flipping the node `NotReady` and triggering cluster-wide Pod rescheduling storms.
