# Month 1 — Chapter 1: Linux Process & Namespace Internals

- **Parent Volume:** [Month 1 Handbook Index](../month-01.md)
- **Mandatory Deliverable:** [ADR-001: Container Runtime & Base Image Selection](../../docs/adr/001-container-runtime-and-base-image.md)

---

## 1. Learning Objectives

By the end of this chapter, you will be able to:

1. **Dispel the "Lightweight VM" Myth:** Explain why a Linux container is a standard host `task_struct` process sharing the host kernel syscall table, constrained via `nsproxy` namespaces rather than hardware virtualization.
2. **Trace Kernel Namespace Syscalls:** Differentiate `clone(2)`, `unshare(2)`, and `setns(2)`—and explain why `unshare(CLONE_NEWPID)` requires a `fork(2)` before `PID 1` takes effect.
3. **Inspect & Enter Live Namespaces Without `docker exec`:** Use `/proc/<pid>/ns/*` inode links, `lsns`, `strace`, and `nsenter` to debug shell-less distroless containers directly from the host.
4. **Prevent Host-Escape & PID 1 Traps:** Design containers that handle `SIGTERM` cleanly, reap zombie children, and never expose host `CLONE_NEWNET` or `CLONE_NEWPID` boundaries.

---

## 2. Core Concepts & Kernel Architecture

### 2.1 How the Linux Kernel Represents a Container (`task_struct` -> `nsproxy`)

Inside the Linux kernel (`include/linux/sched.h`), there is no `struct container`. Every running process—whether `systemd` on the host or an API server inside Docker—is represented by a `task_struct`. Each `task_struct` holds a pointer named `nsproxy` (`include/linux/nsproxy.h`) pointing to seven namespace objects:

```mermaid
flowchart LR
  TASK["task_struct (Host PID 41820)"] --> NSP["struct nsproxy"]
  NSP --> UTS["uts_namespace (Hostname)"]
  NSP --> IPC["ipc_namespace (SysV / POSIX MQ)"]
  NSP --> MNT["mnt_namespace (VFS Mount Tree)"]
  NSP --> PIDNS["pid_namespace (PID 1 Tree)"]
  NSP --> NET["net_namespace (eth0, Routing, iptables)"]
  NSP --> CGRP["cgroup_namespace (/proc/self/cgroup)"]
  TASK --> CRED["struct cred -> user_namespace (UID/GID Map)"]
```

Notice that `user_namespace` hangs off `struct cred` rather than `nsproxy`, because user namespaces govern **security credentials and capability checks** (`capable()` vs `ns_capable()`) across every other namespace owned by that user namespace.

### 2.2 The Three Namespace Syscalls: `clone(2)`, `unshare(2)`, `setns(2)`

| Syscall | Signature Purpose | Exact Kernel Behavior & Edge Case |
| :--- | :--- | :--- |
| **`clone(flags, ...)`** | Create a **new child process** inside new namespaces | Accepts bitmask `CLONE_NEWPID \| CLONE_NEWNET \| CLONE_NEWNS \| CLONE_NEWUTS \| CLONE_NEWIPC \| CLONE_NEWUSER \| CLONE_NEWCGROUP`. Used by `runc` when starting a container entrypoint. |
| **`unshare(flags)`** | Detach the **calling process** from shared namespaces | Moves the caller immediately into new `MNT`/`UTS`/`NET`/`IPC`/`USER` namespaces, **except `CLONE_NEWPID`**, which sets `pid_for_children` so only newly forked children enter the new PID namespace (why `unshare --pid --fork` is mandatory!). |
| **`setns(fd, nstype)`** | Join an **existing** namespace via `/proc/<pid>/ns/<type>` | Opens a file descriptor to a running container's namespace inode and attaches the caller. Powers `docker exec`, `nsenter`, and `kubectl debug --target`. |

### 2.3 All 7 Linux Namespaces & Their Production Consequences

1. **PID (`CLONE_NEWPID`):** Isolates process ID numbering so the container entrypoint becomes **PID 1**. Nested PID namespaces are hierarchical: the host root namespace sees *every* container process (`PID 41820`), while the container sees only `PID 1..N`.
2. **Network (`CLONE_NEWNET`):** Gives the container an independent TCP/IP stack (`lo`, `eth0` `veth` pair, routing tables, `iptables`/`nftables`, `ss` sockets). Sharing `network_mode: host` disables `CLONE_NEWNET`, exposing host loopback sockets (`127.0.0.1:10250` kubelet, metadata services) directly to container processes.
3. **Mount (`CLONE_NEWNS` — historically the first namespace):** Isolates `/proc/mounts` and the VFS tree. Requires `MS_PRIVATE` or `MS_SLAVE` propagation flags so mounts created inside a container do not leak back onto the host mount table.
4. **UTS (`CLONE_NEWUTS`):** Isolates `hostname` and `domainname` (`uname -n`), allowing each Pod/container to identify itself cleanly in logs and TLS certs.
5. **IPC (`CLONE_NEWIPC`):** Isolates System V shared memory (`shmget`) and POSIX message queues so sibling containers cannot eavesdrop on shared memory segments.
6. **User (`CLONE_NEWUSER`):** Maps unprivileged host UIDs (`100000..165535`) to container UIDs (`0..65535`) via `/proc/<pid>/uid_map`, granting capabilities *only* over resources owned by that user namespace.
7. **Cgroup (`CLONE_NEWCGROUP`):** Virtualizes `/proc/self/cgroup` so a container sees `/` instead of leaking host systemd slice paths.

---

## 3. Technology Comparisons & Design Trade-Offs

| Isolation Boundary | Containers (`nsproxy` + `cgroups`) | MicroVMs (`Firecracker` / `Kata`) | Full Hypervisor VMs (`KVM`) |
| :--- | :--- | :--- | :--- |
| **Kernel Boundary** | **Shared Host Kernel** | Dedicated Guest Kernel per Pod/VM | Dedicated Guest Kernel |
| **Boot Latency** | `10–50 ms` | `~125 ms` | `5–30 seconds` |
| **Memory Overhead** | `< 5 MB` (shim) | `~15–30 MB` | `128+ MB` |
| **Syscall Attack Surface** | High unless clamped (`seccomp` + `cap_drop`) | Hardware VT-x boundary | Hardware VT-x boundary |

**Design Trade-Off:** Standard Linux containers offer unmatched density and sub-50ms startup, making them ideal for trusted internal microservices hardened with `seccomp-bpf`, `cap_drop: [ALL]`, and `USER 65532`. Multi-tenant SaaS platforms executing *arbitrary untrusted customer code* (CI runners, serverless sandboxes) pair containers with Kata/Firecracker microVMs for hardware-enforced kernel isolation.

---

## 4. Best Practices & Anti-Patterns

- **Best Practice:** Always use **exec-form** `ENTRYPOINT ["/service"]` so your binary runs directly as `PID 1` and handles `SIGTERM` gracefully (or wrap multi-process containers with `--init` / `tini` to reap zombies).
- **Anti-Pattern:** Running `network_mode: host` or `--pid=host` to "fix port conflicts or debug easier." Both strip namespace isolation and expose host sockets/processes (`kill -9` on host daemons) to container code.

---

## 5. Hands-On Inspection & Kernel Lab

```bash
# 1. Trace exact clone/unshare/setns syscalls executed by unshare(1)
strace -f -e trace=clone,clone3,unshare,setns,execve \
  unshare --pid --fork --mount-proc --uts hostname

# 2. List all active namespaces across the host
lsns -o NS,TYPE,NPROCS,PID,USER,COMMAND | head -n 25

# 3. Inspect a running container's namespace inode numbers directly in /proc
PID=$(docker inspect --format '{{.State.Pid}}' <container>)
ls -l "/proc/${PID}/ns"

# 4. Enter a shell-less distroless container's network namespace from the host
nsenter --target "${PID}" --net ss -tulpen
```

---

## 6. Real-World Engineering Scenario: The `PID 1` Signal Swallowing & Zombie Outage

A Python API container built with shell-form `CMD python3 server.py` runs `/bin/sh -c "python3 server.py"` as `PID 1`. Because the Linux kernel sets `SIG_IGN` (ignore) for unhandled `SIGTERM` on `PID 1`, every `docker stop` or Kubernetes rolling update hangs for the full `30s` `terminationGracePeriodSeconds` before `kubelet` sends uncatchable `SIGKILL` (`Exit 137`), dropping active client connections during every deployment. Worse, helper subprocesses orphaned by request workers become zombies (`Z` state) until hitting `pids.max`. **Fix:** Switch to exec-form `ENTRYPOINT ["python3", "server.py"]` with an explicit `SIGTERM` handler (or `--init`).

---

## 7. Practical Exercise

1. Run `unshare --pid --fork --mount-proc --uts bash`, set `hostname lab-ns-01`, and verify `ps -ef` shows `PID 1` while a second host terminal still sees the real host hostname.
2. From the second terminal, locate the child PID via `lsns`, compare `/proc/<pid>/ns/pid` vs. `/proc/1/ns/pid`, and attach via `nsenter --target <pid> --pid --uts --mount ps -ef`.

---

## 8. Interview Questions & Official References

1. *Why does `unshare --pid bash` without `--fork` fail with `Cannot allocate memory` or fail to isolate `PID 1`?*
   - **Answer:** A process cannot change its own PID mid-execution; `unshare(CLONE_NEWPID)` applies only to **future child processes** (`pid_for_children`). Without `--fork`, `bash` stays in the parent PID namespace while its first child gets `PID 1`—and if `bash` exits or forks twice, sub-processes see unexpected errors.
2. *How does `kubectl debug` or `nsenter` inspect a distroless container that has no `/bin/sh`?*
   - **Answer:** It opens `/proc/<target_pid>/ns/{net,pid,ipc}` and calls `setns(2)` from a separate debug binary/container, attaching to the target's kernel namespaces without needing a shell inside the target image.

- Linux `namespaces(7)` & `clone(2)` Manual Pages: <https://man7.org/linux/man-pages/man7/namespaces.7.html>
