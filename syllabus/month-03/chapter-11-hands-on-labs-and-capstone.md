# Month 3 — Chapter 11: Hands-On Labs & Week 4 Two-Fault Capstone

- **Parent Volume:** [Month 3 Handbook Index](../month-03.md)
- **Mandatory Deliverable:** [Architecture 003: K8s Control Plane & Networking](../../docs/architecture/003-k8s-control-plane-and-networking.md)

> **Zero-Spoilers Rule:** Complete [Architecture 003](../../docs/architecture/003-k8s-control-plane-and-networking.md) **before** authoring any Kubernetes manifests.

---

## Lab 1: Control Plane Admission, `etcd` Raft & `List-Watch`
Query `/readyz?verbose` and `/metrics` via `kubectl get --raw`, run `etcdctl endpoint status -w table` inside the `etcd` Pod, apply a `ConfigMap` to observe revision increment, and trace `-v=8` `List-Watch` events on an unschedulable Pod.

## Lab 2: Hardened `Deployment` & `crictl`/`nsenter` Sandbox Inspection
Author a Zero-Trust `Deployment` (`replicas: 3`, `maxUnavailable: 0`, `automountServiceAccountToken: false`, `runAsNonRoot: true`, `seccompProfile: RuntimeDefault`, `readOnlyRootFilesystem: true`, `drop: [ALL]`, `requests`/`limits`, probes). Exec into a `kind` worker node and prove with `crictl` + `ls -l /proc/<pid>/ns/net` that `pause` and the app container share the exact same network namespace inode.

## Lab 3: `kube-proxy` NAT, `nf_conntrack` & CoreDNS `ndots:5` Packet Trace
Create an `immutable: true` `ConfigMap` + `ClusterIP` `Service`, inspect `iptables-save -t nat` (`KUBE-SVC-*`) and `nf_conntrack_count` on a worker node, and capture `tcpdump -nn port 53` inside `netshoot` comparing `example.com` vs. `example.com.` vs. `ndots: "2"`.

## Lab 4 (Week 4 Capstone): Zero-Downtime Rollout & Two-Fault Cluster Triage
Poll `/healthz` continuously during `kubectl set image` (`0` non-`200` responses), then diagnose a broken namespace containing (a) `ImagePullBackOff` + entrypoint `CrashLoopBackOff` and (b) `CreateContainerConfigError` + mismatched `Service` `selector`/`targetPort` using only read-only `kubectl` commands before writing the hardened fix.
