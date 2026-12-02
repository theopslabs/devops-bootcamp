# Month 1 — Chapter 12: System Design Interview Bank, ADR-001 Rubric & References

- **Parent Volume:** [Month 1 Handbook Index](../month-01.md)
- **Mandatory Deliverable:** [ADR-001: Container Runtime & Base Image Selection](../../docs/adr/001-container-runtime-and-base-image.md)

---

## 1. System Design Interview Questions

1. **Container Isolation vs. VMs:** *Explain why a container is not a lightweight VM, which kernel structs isolate it, and when you would introduce Firecracker/Kata microVMs.*
   - **Key Points:** Shared host kernel (`task_struct->nsproxy`, `cgroups v2`, `OverlayFS`, `seccomp-bpf`); microVMs add hardware VT-x guest kernel boundaries for untrusted multi-tenant workloads.
2. **CFS CPU Throttling:** *Why can a Go/JVM container hit 90ms `p99` latency spikes at 15% average CPU?*
   - **Key Points:** `cpu.max` (`quota / period`) is shared across all runnable threads; `N` threads burn `quota` in `quota / N` ms and stall for the rest of the `100 ms` period (`nr_throttled` in `cpu.stat`).
3. **PID 1 Signal & Zombie Semantics:** *What breaks when using shell-form `CMD` instead of exec-form `ENTRYPOINT`?*
   - **Key Points:** `/bin/sh -c` becomes `PID 1`, ignores `SIGTERM` (`SIG_IGN`), delays shutdown until `SIGKILL`, and may leak `Z` zombies exhausting `pids.max`.
4. **OverlayFS Copy-Up & Whiteouts:** *Why does `RUN rm -rf /tmp/huge.tar.gz` in a second layer not shrink image pulls, and why do mutable DBs inside images stall disk I/O?*
   - **Key Points:** Prior `lowerdir` layer still ships; second layer adds `.wh.*` whiteouts; mutating `lowerdir` files triggers `ovl_copy_up()` full-file duplication into `upperdir`.
5. **`containerd-shim-runc-v2`:** *Why does `runc` exit immediately after container launch, and how does `live-restore` survive daemon restarts?*
   - **Key Points:** `runc` configures namespaces/cgroups/`execve` and exits; the shim stays resident as subreaper holding `stdio` FIFOs and `waitpid()`.
6. **BuildKit Secrets & Distroless:** *How do you pass private registry tokens during build without leaking them in `docker history`, and why can a Go binary fail with `no such file or directory` on `distroless/static`?*
   - **Key Points:** Use `--mount=type=secret` (never `ARG`/`ENV`); `CGO_ENABLED=1` dynamically links `ld-linux-x86-64.so.2` which is absent in `distroless/static`.
7. **Capabilities & Rootless:** *What does `cap_drop: [ALL]` + `no-new-privileges:true` + `USER 65532` prevent, and why use port `8080`?*
   - **Key Points:** Zeroes `CapEff`/`CapBnd` (removing `CAP_NET_RAW`, etc.), blocks `setuid` elevation, and avoids `CAP_NET_BIND_SERVICE` on ports `< 1024`.
8. **`internal: true` Compose Networks:** *Why isolate datastore containers on an `internal: true` bridge?*
   - **Key Points:** Removes the default gateway/NAT route so compromised datastore containers cannot open outbound reverse shells.

---

## 2. ADR-001 Engineering Review Rubric

| Review Dimension | Passing Criteria (100% Required) | Automatic Rejection Trigger |
| :--- | :--- | :--- |
| **Kernel & Runtime Reasoning** | Justifies static distroless vs. `musl` Alpine vs. `glibc` Debian + syscall/shim trade-offs. | Generic prose without libc/debugging/syscall trade-offs. |
| **BuildKit & Caching Design** | Mermaid diagram + `.dockerignore` explain LLB DAG vertex caching and secret mounts. | `COPY . .` before dependency download or `ARG`/`ENV` secrets. |
| **Zero-Trust Runtime Posture** | Numeric non-root `USER`, `read_only: true`, `cap_drop: [ALL]`, `no-new-privileges`, `internal: true`. | Any `:latest` tag, `UID 0`, `privileged: true`, or `docker.sock` bind. |
| **Empirical Verification** | Records passing `hadolint`, `trivy image`, `trivy config`, and `/proc/<pid>/status` proof. | Unverified claims or missing scanner outputs. |

---

## 3. Official References & Further Reading

- Linux Namespaces & Cgroups v2: <https://docs.kernel.org/admin-guide/cgroup-v2.html>
- Linux OverlayFS & PSI: <https://docs.kernel.org/filesystems/overlayfs.html> | <https://docs.kernel.org/accounting/psi.html>
- OCI Runtime Specification: <https://github.com/opencontainers/runtime-spec/blob/main/config.md>
- Docker BuildKit & Hardening: <https://docs.docker.com/build/building/secrets/>
- Distroless, Hadolint & Trivy: <https://github.com/GoogleContainerTools/distroless> | <https://trivy.dev/latest/docs/>
