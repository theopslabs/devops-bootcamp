# Month 3 — Chapter 4: Pod Sandbox (`pause`), CRI & `kubelet` PLEG/GC

- **Parent Volume:** [Month 3 Handbook Index](../month-03.md)
- **Mandatory Deliverable:** [Architecture 003: K8s Control Plane & Networking](../../docs/architecture/003-k8s-control-plane-and-networking.md)

---

## 1. Learning Objectives

1. **Trace CRI `RunPodSandbox`:** Explain how `registry.k8s.io/pause:3.10` owns the Pod's `CLONE_NEWNET` and `CLONE_NEWIPC` namespaces across container restarts.
2. **Diagnose `PLEG is not healthy` & Image GC:** Understand `kubelet`'s `1s` PLEG relist loop (`3m` timeout) and `imageGCHighThresholdPercent` (`85%`) / `evictionHard` (`nodefs.available<10%`).

---

## 2. Core Concepts & Runtime Internals

When `kubelet` receives a Pod bound to its node, it invokes `containerd` via CRI `RunPodSandbox`:
1. `containerd` starts `registry.k8s.io/pause:3.10` (a tiny static C binary calling `pause(2)` to sleep forever while reaping zombies).
2. `kubelet` invokes the **CNI plugin**, which creates a `veth` pair, attaches one end inside `pause`'s `CLONE_NEWNET` namespace (`eth0`), and assigns the Pod IP.
3. Every `initContainer` (run sequentially) and main `container` (run in parallel) passes `{"type": "network", "path": "/proc/<pause_pid>/ns/net"}` and `ipc` in its OCI `config.json` (`setns(2)`), joining `pause`'s exact network and IPC namespaces. Even if your app crashes 20 times, the Pod IP stays identical because `pause` stays alive!

### `kubelet` PLEG & Image Garbage Collection
Internally, `kubelet`'s **PLEG (Pod Lifecycle Event Generator)** runs every `1s` calling CRI `ListPodSandbox` / `ContainerStatus` against `containerd`. If node disk I/O stalls so relisting exceeds `3 minutes`, `kubelet` marks the node `Ready=False` (`PLEG is not healthy`). Meanwhile, `kubelet`'s ImageManager tracks OverlayFS `imagefs`/`nodefs` usage and triggers garbage collection at `imageGCHighThresholdPercent` (`85%`), pruning least-recently-used images down to `80%`; breaching `evictionHard` (`nodefs.available<10%`) sets `DiskPressure=True` and evicts Pods regardless of `PDB`.

| Pod / Container State | Failing Component | Root Meaning |
| :--- | :--- | :--- |
| `Pending` | `kube-scheduler` | `Filter` rejected all nodes (requests, taints, unbound PVC) |
| `ImagePullBackOff` | `kubelet` -> `containerd` | Invalid tag/digest, missing `imagePullSecrets`, or registry `429` |
| `CreateContainerConfigError` | `kubelet` (pre-CRI) | Missing referenced `ConfigMap` or `Secret` key |
| `CrashLoopBackOff` (`Exit 137`) | Kernel OOM / `SIGKILL` | `128 + 9`: Cgroup `memory.max` OOM or `livenessProbe` kill timeout |

```bash
crictl pods
PID=$(crictl inspect --output go-template --template '{{.info.pid}}' <container-id>)
nsenter --target "${PID}" --net ss -tulpen
```

- **Reference:** CRI & Pod Lifecycle: <https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/>
