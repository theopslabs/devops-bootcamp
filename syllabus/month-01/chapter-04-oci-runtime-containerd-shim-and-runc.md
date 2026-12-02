# Month 1 — Chapter 4: OCI Runtime (`containerd`, `shim` & `runc`)

- **Parent Volume:** [Month 1 Handbook Index](../month-01.md)
- **Mandatory Deliverable:** [ADR-001: Container Runtime & Base Image Selection](../../docs/adr/001-container-runtime-and-base-image.md)

---

## 1. Learning Objectives

By the end of this chapter, you will be able to:

1. **Trace the Decoupled OCI Execution Stack:** Follow a container launch across `dockerd` -> `containerd` -> `containerd-shim-runc-v2` -> `runc` -> Linux kernel.
2. **Explain Why `runc` Exits Immediately:** Understand the `containerd-shim-runc-v2` subreaper pattern that allows `dockerd` and `containerd` upgrades (`live-restore`) without killing running containers.
3. **Read an OCI Runtime Bundle (`config.json`):** Map `process.args`, `process.user`, `process.capabilities`, `root.readonly`, and `linux.namespaces` to exact kernel syscalls.
4. **Inspect Containers Below Docker:** Use `ctr` and `crictl` directly against `containerd` when `dockerd` or `kube-apiserver` is unresponsive.

---

## 2. Core Concepts & Runtime Architecture

### 2.1 Four Decoupled Layers of Docker Engine `v29+`

Docker Engine `v29+` separates developer UX, image/snapshot management, per-container supervision, and low-level kernel setup into four distinct processes:

```mermaid
sequenceDiagram
  participant CLI as Docker CLI
  participant DOCKERD as dockerd (REST API, Bridge Net, Volumes)
  participant CD as containerd (OCI Image Pull & OverlayFS Snapshotter)
  participant SHIM as containerd-shim-runc-v2 (Subreaper)
  participant RUNC as runc (OCI Runtime CLI)
  participant KERNEL as Linux Kernel

  CLI->>DOCKERD: docker run ...
  DOCKERD->>CD: gRPC CreateContainer + StartTask
  CD->>SHIM: Spawn shim (PR_SET_CHILD_SUBREAPER)
  SHIM->>RUNC: runc create / start (reads OCI config.json)
  RUNC->>KERNEL: clone(CLONE_NEW*) + cgroup.procs + pivot_root + seccomp + execve("/app")
  Note over RUNC: runc EXITS!
  SHIM-->>KERNEL: Holds stdio FIFOs & waitpid() exit status
```

1. **`dockerd`:** Exposes the Docker REST API (`/var/run/docker.sock`), manages bridge networks and Compose stacks, and delegates container execution to `containerd` over gRPC.
2. **`containerd`:** Pulls OCI manifests/layers, unpacks snapshots into OverlayFS, and manages container lifecycle state.
3. **`containerd-shim-runc-v2`:** A tiny per-container (or per-Pod) supervisor daemon. Because `runc` exits right after `execve(2)`, the shim stays alive holding open `stdin`/`stdout`/`stderr` FIFO pipes and collecting the container's exit status via `waitpid(2)`. This allows restarting `dockerd` or `containerd` during host patching without terminating live workloads.
4. **`runc`:** The reference OCI runtime binary that reads `config.json` + `rootfs/`, invokes namespace/cgroup/seccomp/capability syscalls, executes the container binary, and exits.

### 2.2 Inside the OCI Runtime Specification (`config.json`)

| `config.json` Section | Kernel Syscall / Mechanism | Security Significance |
| :--- | :--- | :--- |
| `process.user` (`uid`, `gid`) | `setresuid(2)`, `setresgid(2)` | Must be non-zero (`65532`) for non-root execution |
| `process.noNewPrivileges` | `prctl(PR_SET_NO_NEW_PRIVS, 1)` | Blocks `setuid`/`setgid` escalation after `execve` |
| `process.capabilities` | `capset(2)` / `prctl(PR_CAPBSET_DROP)` | Drops all Linux capabilities (`bounding`, `effective`, `permitted`) |
| `root.readonly` | `mount(..., MS_RDONLY)` | Locks OverlayFS rootfs read-only |
| `linux.namespaces` | `clone(2)` / `setns(2)` | Specifies new namespaces or existing `/proc/<pause>/ns/net` path |
| `linux.seccomp` | `seccomp(SECCOMP_SET_MODE_FILTER)` | Attaches BPF syscall allowlist filter |

---

## 3. Technology Comparisons & Alternative OCI Runtimes

| OCI Runtime | Isolation Mechanism | Overhead | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **`runc`** (Default) | Linux Namespaces + cgroups v2 + seccomp | Near-zero native | Standard production microservices |
| **`crun`** | Same as `runc` (written in C vs. Go) | Ultra-low memory & faster startup | High-density edge / rootless Podman |
| **`gVisor` (`runsc`)** | Userspace Go kernel intercepting syscalls | Moderate syscall overhead | Untrusted multi-tenant code sandboxing |
| **`Kata Containers`** | Hardware microVM (Cloud Hypervisor/Firecracker) | `~15–30 MB` per Pod | Strict compliance / hostile tenant workloads |

---

## 4. Best Practices & Anti-Patterns

- **Best Practice:** Enable `live-restore: true` in `/etc/docker/daemon.json` when running standalone Docker Engine hosts so `dockerd` package restarts never drop running containers.
- **Anti-Pattern:** Never bind-mount `/var/run/docker.sock` inside application containers ("Docker-in-Docker via socket"). Any process able to speak to `docker.sock` can spawn a `--privileged -v /:/host` container and gain instant root over the host node!

---

## 5. Hands-On Inspection & Runtime Lab

```bash
# 1. Observe containerd-shim-runc-v2 parent-child relationship (notice runc is NOT running!)
ps -ef --forest | grep -E 'containerd-shim|runc'

# 2. Query containerd directly via ctr (bypassing dockerd)
ctr -n moby containers ls
ctr -n moby tasks ls

# 3. Inspect the generated OCI runtime spec (config.json) for a container
ctr -n moby containers info <container-id> | head -n 80
```

---

## 6. Real-World Engineering Scenario: `dockerd` Restart Without Workload Downtime

A host security update patches `dockerd` on a node running 18 production containers. Because `live-restore: true` is configured and `containerd-shim-runc-v2` owns the container `stdio` pipes and `PID 1` process trees, `systemctl restart docker` completes in 2 seconds with zero dropped TCP connections or container restarts. Conversely, on a misconfigured host missing `live-restore`, restarting `dockerd` sends `SIGTERM` to every shim and takes down all 18 services simultaneously.

---

## 7. Practical Exercise

1. Start a detached pinned container (`alpine:3.20.3` sleeping 300s), run `ps -ef --forest`, and confirm `containerd-shim-runc-v2` is the direct parent of `sleep` while `runc` has already exited.
2. Run `ctr -n moby containers info <id>` (or `crictl inspect`) and map `Spec.Process.User`, `Spec.Root.Readonly`, and `Spec.Linux.Namespaces` to Chapter 1–3 kernel primitives.

---

## 8. Interview Questions & Official References

1. *Why does `runc` exit immediately after starting a container, and what component keeps the container alive and captures its exit code?*
   - **Answer:** `runc` sets up namespaces/cgroups/seccomp, calls `execve(2)` into the entrypoint, and exits. `containerd-shim-runc-v2` remains alive as subreaper holding `stdio` FIFOs and `waitpid()` exit status, decoupling daemon restarts from live containers.
2. *Why is mounting `/var/run/docker.sock` inside a container equivalent to granting full host `root`?*
   - **Answer:** The Docker socket is an unauthenticated root-level control plane; any process inside the container can `POST /containers/create` with `Binds: ["/:/host"]` and `Privileged: true` to read/modify the entire host OS.

- OCI Runtime Specification (`config.json`): <https://github.com/opencontainers/runtime-spec/blob/main/config.md>
- `containerd` Architecture Documentation: <https://containerd.io/docs/>
