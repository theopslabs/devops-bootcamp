# ADR-001: Container Runtime, Base Image Selection & Security Baseline

- **Corresponding Handbook:** [Month 1 — Containers & Linux Runtime Foundations](../../syllabus/month-01.md)
- **Author:** `<!-- TODO: Student Name / GitHub Handle -->`
- **Date:** `<!-- TODO: YYYY-MM-DD -->`
- **Status:** `Proposed` | `Accepted` | `Superseded`
- **Target Workload:** `<!-- TODO: Service Name & Language Runtime -->`

> **Docs-First Gate:** Complete every `<!-- TODO -->` section in this ADR **before** writing or modifying any `Dockerfile` or `compose.yaml`. Pull requests touching container files without a completed ADR will fail CI.

---

## 1. Context & Workload Requirements

<!-- TODO: Describe the application runtime (Go, Rust, Python, Node.js, JVM), target deployment environment (Docker v29 -> Kubernetes v1.36+), latency/startup budget, binary dependencies (glibc vs static), and compliance constraints. -->

## 2. Decision Drivers

1. **Minimal Attack Surface:** Strip compilers, shells (`/bin/sh`, `bash`), and package managers (`apt`, `apk`) from the final runtime layer.
2. **Deterministic Reproducibility:** Pin builder and runtime images by exact version + immutable `@sha256:` digest (zero `:latest` tags).
3. **BuildKit Layer Efficiency:** Separate dependency resolution from application compilation to maximize cache hit rates without leaking build secrets.
4. **Least-Privilege Runtime Execution:** Enforce non-root UID/GID (`65532:65532` or `1001:1001`), `read_only` root filesystem, `no-new-privileges`, and `cap_drop: [ALL]`.

## 3. Options Considered: Base Image Evaluation

| Criterion | Option A: `debian:bookworm-slim` | Option B: `alpine:3.20` | Option C: `gcr.io/distroless/static-debian12:nonroot` |
| :--- | :--- | :--- | :--- |
| Compressed Image Size | `~28 MB` base | `~3.5 MB` base | `~2 MB` base |
| C Standard Library | `glibc` | `musl` | None (static) or `glibc` (`cc`/`base`) |
| Shell & Package Manager | `bash` + `apt` | `ash` + `apk` | **None** |
| CVE Surface (Baseline) | Medium | Low | **Minimal** |
| Debugging Strategy | `docker exec` | `docker exec` | Ephemeral container (`kubectl debug`) |
| Decision | `<!-- TODO -->` | `<!-- TODO -->` | `<!-- TODO -->` |

### Selected Images & Digest Pinning

- **Builder Stage Image:** `<!-- TODO: e.g., golang:1.23.4-bookworm@sha256:... -->`
- **Runtime Stage Image:** `<!-- TODO: e.g., gcr.io/distroless/static-debian12:nonroot@sha256:... -->`
- **Architectural Justification:** `<!-- TODO: Explain glibc vs musl trade-offs, why static linking or distroless fits this workload, and how engineers will debug failures without an embedded shell. -->`

## 4. Multi-Stage BuildKit & OverlayFS Caching Design

```mermaid
flowchart LR
  S1["Stage 1: Dependency Cache (go.mod / lockfile)"] --> S2["Stage 2: Compile Artifact (CGO_ENABLED=0)"]
  S2 --> S3["Stage 3: Distroless Non-Root Runtime"]
```

- **Cache Ordering & Mounts:** `<!-- TODO: Explain lockfile-first COPY ordering and --mount=type=cache / --mount=type=secret usage. -->`
- **`.dockerignore` Boundary:** `<!-- TODO: List excluded paths (.git, .env, *.md, secrets) and explain how this prevents cache busting and context secret leaks. -->`
- **OverlayFS Immutability:** `<!-- TODO: Explain why read_only: true + bounded tmpfs avoids OverlayFS upperdir copy-up amplification. -->`

## 5. Non-Root Execution, Capabilities & Network Isolation

- **Numeric UID/GID:** `<!-- TODO: Document exact UID/GID (e.g., 65532:65532) and why numeric IDs avoid /etc/passwd lookup failures. -->`
- **Dropped Capabilities & Port Selection:** `<!-- TODO: Confirm cap_drop: [ALL], no-new-privileges: true, and listening on unprivileged port >= 1024 (e.g., 8080). -->`
- **Docker Compose Network Isolation:** `<!-- TODO: Document frontend_net vs internal: true backend network segmentation and cgroup memory/CPU limits. -->`

## 6. Verification Evidence (Hadolint, Trivy & Runtime Checks)

| Check | Command Run | Pass Criteria | Observed Output |
| :--- | :--- | :--- | :--- |
| Dockerfile Lint | `hadolint Dockerfile` | Exit `0`, zero warnings | `<!-- TODO -->` |
| Image CVE Scan | `trivy image --severity HIGH,CRITICAL --exit-code 1 <tag>` | Zero `HIGH`/`CRITICAL` findings | `<!-- TODO -->` |
| Config Misconfig Scan | `trivy config --severity HIGH,CRITICAL --exit-code 1 .` | Zero misconfigurations | `<!-- TODO -->` |
| Non-Root & Read-Only Check | `docker inspect <container>` (`User`, `ReadonlyRootfs`, `CapDrop`) | Non-zero UID, `true`, `["ALL"]` | `<!-- TODO -->` |

## 7. Acceptance Rubric Checklist

- [ ] Zero `:latest` image tags in `Dockerfile` or `compose.yaml`.
- [ ] Zero secrets in `ENV`, `ARG`, or build context.
- [ ] Container runs as non-root UID with `read_only: true` and `cap_drop: [ALL]`.
- [ ] Both `hadolint` and `trivy` pass locally with exit code `0`.
