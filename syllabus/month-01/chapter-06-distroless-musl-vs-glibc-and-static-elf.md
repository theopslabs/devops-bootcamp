# Month 1 — Chapter 6: Distroless, `musl` vs. `glibc` & Static ELF Binaries

- **Parent Volume:** [Month 1 Handbook Index](../month-01.md)
- **Mandatory Deliverable:** [ADR-001: Container Runtime & Base Image Selection](../../docs/adr/001-container-runtime-and-base-image.md)

---

## 1. Learning Objectives

By the end of this chapter, you will be able to:

1. **Minimize Runtime Attack Surface:** Strip shells (`sh`/`bash`), package managers (`apt`/`apk`), and compilers from production images via multi-stage Distroless builds.
2. **Compare `glibc` vs. `musl` vs. Static ELF Binaries:** Predict real-world `musl` DNS (`resolv.conf`) and allocator/thread-stack edge cases on Alpine.
3. **Verify Static Linkage:** Use `readelf -d` / `ldd` to avoid `exec /service: no such file or directory` crashes on `distroless/static`.

---

## 2. Core Concepts & Binary Linking Internals

```mermaid
flowchart LR
  S1["Builder Stage (golang:1.23.4-bookworm)"] -->|"CGO_ENABLED=0 Static ELF"| S2["gcr.io/distroless/static-debian12:nonroot (~2MB base)"]
  S1 -.->|"Discarded: Go toolchain, gcc, git, bash"| X["Zero Living-off-the-Land Binaries in Prod"]
```

- **Dynamic vs. Static ELF Binaries:** By default (`CGO_ENABLED=1`), Go binaries dynamically link `/lib/x86_64-linux-gnu/libc.so.6` via the dynamic loader `/lib64/ld-linux-x86-64.so.2`. If you copy a dynamically linked binary into `distroless/static` (which intentionally omits `ld-linux`), `execve(2)` fails with `ENOENT` (`no such file or directory`) even though `/service` exists! Compiling with `CGO_ENABLED=0` produces a self-contained static ELF binary requiring zero shared libraries.

---

## 3. Technology Comparisons & Design Trade-Offs

| Attribute | `debian:bookworm-slim` | `alpine:3.20.3` | `gcr.io/distroless/static-debian12:nonroot` |
| :--- | :--- | :--- | :--- |
| **Base Size** | `~28 MB` | `~3.5 MB` | `~2 MB` |
| **C Library** | `glibc` | `musl` | None (`static`) / `glibc` (`cc`) |
| **Shell / Pkg Mgr** | `bash` + `apt` | `ash` + `apk` | **None** |
| **Runtime Gotchas** | Larger CVE surface | `musl` `128 KB` default thread stack, slower multi-thread `malloc`, DNS search differences | Needs `kubectl debug` ephemeral containers for live shell triage |

---

## 4. Best Practices & Anti-Patterns

- **Best Practice:** Use `gcr.io/distroless/static-debian12:nonroot` with numeric `USER 65532:65532` and `--chown=65532:65532` on `COPY --from=builder`.
- **Anti-Pattern:** Shipping `ubuntu:latest` or `golang:1.23` directly into production, leaving `curl`, `bash`, `gcc`, and 150+ CVEs inside every Pod.

---

## 5. Hands-On Example & Inspection

```dockerfile
# Stage 2: Minimal distroless nonroot runtime
FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder --chown=65532:65532 /out/orders-api /orders-api
EXPOSE 8080
USER 65532:65532
ENTRYPOINT ["/orders-api"]
```

```bash
# Verify zero dynamic shared library dependencies on compiled binary
readelf -d ./orders-api | grep NEEDED || echo "Static ELF confirmed"
```

---

## 6. Real-World Engineering Scenario: `exec /app: no such file or directory` on Distroless

A team migrates a Go service importing a C-backed SQLite/TLS library to `distroless/static` without checking `CGO_ENABLED=0`. Every Pod crashes immediately on start with `standard_init_linux.go: exec user process caused: no such file or directory`. **Fix:** Either compile with `CGO_ENABLED=0` (pure Go drivers) or switch the runtime base to `gcr.io/distroless/cc-debian12:nonroot` (which includes `glibc` and `libgcc`).

---

## 7. Practical Exercise & Interview Questions

- **Exercise:** Compile a Go `/healthz` binary with `CGO_ENABLED=0`, package it in `gcr.io/distroless/static-debian12:nonroot`, verify image size `< 25 MB`, and confirm `docker run --rm --entrypoint sh ...` fails because no shell exists.
- **Interview Question:** *How do you debug a live production Pod running a shell-less Distroless image when `kubectl exec ... -- sh` fails?* (Answer: `kubectl debug -it <pod> --image=nicolaka/netshoot:v0.13 --target=<container>` attaches an ephemeral container sharing the target's `PID`/`NET` namespaces via `setns(2)`.)

- GoogleContainerTools Distroless Documentation: <https://github.com/GoogleContainerTools/distroless>
