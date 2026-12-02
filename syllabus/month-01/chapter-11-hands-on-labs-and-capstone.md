# Month 1 — Chapter 11: Hands-On Labs & Week 4 Capstone

- **Parent Volume:** [Month 1 Handbook Index](../month-01.md)
- **Mandatory Deliverable:** [ADR-001: Container Runtime & Base Image Selection](../../docs/adr/001-container-runtime-and-base-image.md)

> **Zero-Spoilers Rule:** Complete [ADR-001](../../docs/adr/001-container-runtime-and-base-image.md) **before** authoring any `Dockerfile` or `compose.yaml`. Build every artifact independently using the verification criteria below.

---

## Lab 1: Kernel Namespaces, Cgroups v2 & PSI Contention
1. Run `strace -f -e trace=clone,unshare,execve` on `unshare --pid --fork --mount-proc --uts bash` and verify `PID 1` + hostname isolation.
2. Create `/sys/fs/cgroup/lab-psi` (`cpu.max = 20000 100000`, `memory.max = 33554432`), apply synthetic CPU/RAM load, and record `nr_throttled`, `memory.pressure` (`some`/`full`), and `memory.events` (`oom_kill`). Clean up the cgroup afterward.

## Lab 2: OverlayFS Copy-Up, Whiteouts & `containerd-shim` Inspection
1. Inspect `.GraphDriver.Data` (`LowerDir`, `UpperDir`, `WorkDir`, `MergedDir`) on a pinned `alpine:3.20.3` container.
2. Delete an inherited file and observe `.wh.<filename>` via `docker diff`.
3. Re-run with `--read-only --tmpfs /tmp:rw,noexec,nosuid,size=16m` and confirm writes outside `/tmp` fail (`EROFS`) and scripts in `/tmp` fail (`noexec`).
4. Verify `ps -ef --forest` shows `containerd-shim-runc-v2` without `runc`.

## Lab 3: BuildKit Multi-Stage Distroless Microservice
1. Author `.dockerignore` and a 2-stage BuildKit `Dockerfile` compiling a static (`CGO_ENABLED=0`) Go/Rust `/healthz` service on port `8080` into `gcr.io/distroless/static-debian12:nonroot` under `USER 65532:65532`.
2. Verify `readelf -d` shows zero shared libs, image size `< 25 MB`, `hadolint` exits `0`, and `trivy image --severity HIGH,CRITICAL --exit-code 1` exits `0`.

## Lab 4 (Week 4 Capstone): Hardened Compose Stack & Capability Forensics
1. Author `compose.yaml` pairing your Lab 3 image with `redis:7.4.1-alpine` enforcing `read_only: true`, `cap_drop: [ALL]`, `no-new-privileges:true`, `tmpfs`, resource limits, `healthcheck`, and `internal: true` backend network.
2. Inspect `/proc/<pid>/status` (`CapEff == 0000000000000000`, `NoNewPrivs == 1`, `Seccomp == 2`) and use `nsenter --net` to confirm `redis` has zero internet route.
3. Audit an insecure specimen (`:latest`, `ENV` secret, `privileged: true`, `docker.sock`) with `hadolint` and `trivy config`.
