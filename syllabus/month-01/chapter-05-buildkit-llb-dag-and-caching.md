# Month 1 — Chapter 5: BuildKit LLB DAG & Deterministic Caching

- **Parent Volume:** [Month 1 Handbook Index](../month-01.md)
- **Mandatory Deliverable:** [ADR-001: Container Runtime & Base Image Selection](../../docs/adr/001-container-runtime-and-base-image.md)

---

## 1. Learning Objectives

By the end of this chapter, you will be able to:

1. **Trace BuildKit's LLB Execution Graph:** Explain how BuildKit compiles `Dockerfile` instructions into a Low-Level Builder (LLB) Directed Acyclic Graph for concurrent stage execution and dead-branch pruning.
2. **Design Cache-Optimal `Dockerfile` Layers:** Order lockfiles, `.dockerignore`, and `--mount=type=cache` so source edits never invalidate dependency downloads.
3. **Eliminate Build-Time Secret Leaks:** Replace `ARG`/`ENV` tokens with BuildKit `--mount=type=secret` and `--mount=type=ssh` so credentials never persist in OCI layer tarballs or `docker history`.

---

## 2. Core Concepts & BuildKit Internals

### 2.1 Legacy `docker build` vs. BuildKit LLB DAG

Legacy `docker build` executed every line sequentially under a single global lock, streaming the *entire* directory into the daemon even when unused. Docker v29 **BuildKit** parses `# syntax=docker/dockerfile:1.10` into a content-addressed **LLB DAG**:

```mermaid
flowchart LR
  FE["Frontend Assets Stage (Node)"] -->|"Parallel Execution"| FINAL["Final Runtime Stage"]
  BE["Backend Binary Stage (Go)"] -->|"Parallel Execution"| FINAL
  TEST["Unused Lint/Test Stage"] -.->|"Not referenced by --target or COPY --from"| PRUNE["Pruned by BuildKit Solver"]
```

- **Cache Key Invalidation:** BuildKit hashes `(instruction string + parent vertex digest + content hash of COPY inputs)`. If `COPY . .` precedes `RUN go mod download`, editing `README.md` busts the dependency cache and triggers a full re-download.
- **`.dockerignore` Context Hygiene:** Excludes `.git/`, `.env`, `docs/`, and local artifacts before BuildKit even hashes files—accelerating builds and preventing accidental secret baking.
- **Cache Mounts (`--mount=type=cache`) vs. Secret Mounts (`--mount=type=secret`):** Cache mounts persist host compiler caches (`/go/pkg/mod`, `/root/.cache/pip`) across builds without committing them into the final OCI image. Secret mounts project a `tmpfs` file strictly for one `RUN` execution and vanish before layer commit.

---

## 3. Technology Comparisons & Design Trade-Offs

| Secret Injection Method | Persists in `docker history` / Config JSON? | Survives Layer Squash? | Security Verdict |
| :--- | :--- | :--- | :--- |
| **`ENV API_TOKEN=...`** | **Yes (Plaintext!)** | **Yes** | **Strictly Forbidden** |
| **`ARG API_TOKEN`** | **Yes (in Build History!)** | Partial | **Forbidden** for secrets |
| **`--mount=type=secret,id=tok`** | **No (Ephemeral `tmpfs`)** | **No** | **Production Standard** |

---

## 4. Best Practices & Anti-Patterns

- **Best Practice:** Pin `# syntax=docker/dockerfile:1.10`, copy lockfiles (`go.mod`, `go.sum`, `package-lock.json`) first, use `--mount=type=cache`, and exclude `.git`/`.env` in `.dockerignore`.
- **Anti-Pattern:** Running `ARG NPM_TOKEN` + `RUN echo "$NPM_TOKEN" > ~/.npmrc && npm ci && rm ~/.npmrc` in separate `RUN` steps—both `ARG` history and Layer N's `.npmrc` remain extractable by anyone who pulls the image!

---

## 5. Hands-On Example: BuildKit Cache & Secret Mounts

```dockerfile
# syntax=docker/dockerfile:1.10
FROM golang:1.23.4-bookworm AS builder
WORKDIR /src
# NON-DEFAULT: Copy only dependency manifests first to isolate module cache from code edits.
COPY go.mod go.sum ./
# NON-DEFAULT: Mount ephemeral host cache and private netrc secret without baking either into the OCI layer.
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=secret,id=netrc,target=/root/.netrc \
    go mod download
COPY cmd/ ./cmd/
RUN --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /out/app ./cmd/app
```

---

## 6. Real-World Engineering Scenario: The `ARG` Token Leak in a Public Registry

A startup passes `--build-arg GITHUB_TOKEN=ghp_...` during a Docker build to clone a private Go dependency, then publishes the resulting container image to a public registry. Within 4 minutes, automated scanners pull the manifest, run `docker history --no-trunc`, extract the plaintext `GITHUB_TOKEN` from the `ARG` build metadata, and compromise the company's private repositories. **Fix:** Use BuildKit `--mount=type=secret` / `--mount=type=ssh` and revoke leaked tokens immediately.

---

## 7. Practical Exercise & Interview Questions

- **Exercise:** Author a `.dockerignore` and multi-stage `Dockerfile` using `--mount=type=cache` and measure build duration on a 1-line `main.go` edit vs. a `go.mod` edit.
- **Interview Question:** *Why does `RUN unset MY_SECRET` or `rm /root/.npmrc` in a subsequent `Dockerfile` step fail to remove a secret passed via `ARG` or written in an earlier `RUN`?* (Answer: `ARG` values live in image config history; files written in earlier `RUN` layers persist permanently in immutable `lowerdir` tarballs behind `.wh.` whiteouts.)

- Docker BuildKit Storage & Secret Mounts: <https://docs.docker.com/build/building/secrets/>
