# Month 1 Engineering Handbook: Linux Kernel & Container Internals

- **Target Stack:** Docker Engine `v29+`, `containerd` `v2.x`, `containerd-shim-runc-v2`, `runc`, BuildKit, `gcr.io/distroless/static-debian12:nonroot`, `hadolint` `v2.12+`, `trivy` `v0.58+`
- **Mandatory Deliverable:** [ADR-001: Container Runtime, Base Image Selection & Security Baseline](../docs/adr/001-container-runtime-and-base-image.md)
- **Version Matrix:** [Technology Stack & Version-Lock Specifications](../docs/reference/tech-stack-specs.md)

---

## Volume 1 Chapter Map (12-Chapter Deep-Dive Sub-Book)

| Chapter | Title | Focus Area | Status |
| :--- | :--- | :--- | :--- |
| **01** | [Linux Process & Namespace Internals](month-01/chapter-01-linux-process-and-namespace-internals.md) | `clone`/`unshare`/`setns`, all 7 `CLONE_NEW*`, `strace`/`nsenter` | Available |
| **02** | [Cgroups v2: CFS Quota, Memory & PSI](month-01/chapter-02-cgroups-v2-cfs-memory-and-psi.md) | Unified hierarchy, `cpu.max` burst throttling, `memory.high`/`max`, PSI | Available |
| **03** | [OverlayFS, Whiteouts & `pivot_root`](month-01/chapter-03-overlayfs-whiteouts-and-pivot-root.md) | `lowerdir`/`upperdir`/`merged`, `ovl_copy_up`, `.wh.*` whiteouts | Available |
| **04** | [OCI Runtime: `containerd`, `shim` & `runc`](month-01/chapter-04-oci-runtime-containerd-shim-and-runc.md) | `dockerd` -> `containerd` -> `shim` -> `runc` `config.json` & `live-restore` | Available |
| **05** | [BuildKit LLB DAG & Deterministic Caching](month-01/chapter-05-buildkit-llb-dag-and-caching.md) | BuildKit LLB DAG, lockfile caching, `--mount=type=cache`/`secret` | Available |
| **06** | [Distroless, `musl` vs. `glibc` & Static ELF](month-01/chapter-06-distroless-musl-vs-glibc-and-static-elf.md) | `debian-slim` vs. `alpine` `musl` vs. `distroless`, `CGO_ENABLED=0` | Available |
| **07** | [Capabilities, `seccomp-bpf` & Rootless Execution](month-01/chapter-07-capabilities-seccomp-bpf-and-rootless.md) | `CapEff`/`CapBnd`, `no-new-privileges`, `seccomp-bpf`, `newuidmap` | Available |
| **08** | [Compose Hardening & Network Isolation](month-01/chapter-08-compose-hardening-and-network-isolation.md) | Compose `internal: true` bridges, `read_only`, `tmpfs` `noexec` | Available |
| **09** | [Hadolint AST & Trivy Scanning](month-01/chapter-09-hadolint-ast-and-trivy-scanning.md) | Hadolint `DL*` AST + ShellCheck, `trivy image` vs. `trivy config` | Available |
| **10** | [Production Failure Modes & Forensics](month-01/chapter-10-production-failure-modes-and-forensics.md) | CFS throttling, PID 1 `SIGTERM`/zombies, copy-up, `subuid` traps | Available |
| **11** | [Hands-On Labs & Week 4 Capstone](month-01/chapter-11-hands-on-labs-and-capstone.md) | 4 Progressive Labs + Week 4 Hardened Stack & Audit Capstone | Available |
| **12** | [System Design Interview Bank, Rubric & References](month-01/chapter-12-interview-bank-rubric-and-references.md) | 8 System Design Interview Questions, ADR-001 Rubric & References | Available |
