# Month 2 — Chapter 5: SemVer 2.0.0 & Immutable Digest Promotion

- **Parent Volume:** [Month 2 Handbook Index](../month-02.md)
- **Mandatory Deliverable:** [Runbook 002: CI/CD Pipeline Operations](../../docs/runbooks/002-cicd-pipeline-operations.md)

---

## 1. Learning Objectives

1. **Automate SemVer 2.0.0 from Conventional Commits:** Map `fix:`, `feat:`, and `BREAKING CHANGE:` to `vMAJOR.MINOR.PATCH` tags and enforce pre-release precedence (`v1.5.0-rc.1 < v1.5.0`).
2. **Enforce Immutable `@sha256:` Digest Promotion:** Explain why OCI tags are mutable pointers and why production deployments must pin content-addressed manifest list digests.

---

## 2. Core Concepts & Promotion Architecture

Under **Semantic Versioning 2.0.0**, version increments communicate exact API compatibility contracts:
- `fix: ...` -> `PATCH` (`1.4.0 -> 1.4.1`): Backward-compatible bug fixes and CVE base-image rebuilds.
- `feat: ...` -> `MINOR` (`1.4.1 -> 1.5.0`): Backward-compatible new endpoints or capabilities.
- `feat!: ...` / `BREAKING CHANGE:` -> `MAJOR` (`1.5.0 -> 2.0.0`): Incompatible API or schema changes.
- **Pre-Releases (`v1.5.0-rc.1`):** Sort strictly below `v1.5.0` and must publish only to staging/canary channels, never production release feeds.

```mermaid
flowchart LR
  COMMIT["Conventional Commit Merged to main"] --> TAG["Release Automation Tags v1.5.0"]
  TAG --> BUILD["BuildKit Pushes OCI Multi-Arch Manifest List"]
  BUILD -->|"Outputs Immutable Digest"| DIG["ghcr.io/acme/orders-api@sha256:9f8a..."]
  DIG -->|"Pinned in GitOps / Kustomize"| PROD["Production Cluster (Bit-Identical Bytes)"]
```

### Why Tags Alone Break Immutability
In an OCI registry, `:1.5.0` is merely a mutable symlink pointing to a manifest JSON digest. A compromised CI step or accidental `docker push` with the same tag overwrites `:1.5.0` silently—so Staging tested Digest A while Production pulls Digest B. Capturing `steps.build.outputs.digest` and pinning `ghcr.io/acme/orders-api:1.5.0@sha256:9f8a...` guarantees cryptographic immutability from CI to Kubernetes `kubelet`.

---

## 3. Best Practices, Anti-Patterns & Exercise

- **Best Practice:** Tag releases with SemVer for human readability, sign the `@sha256:` digest with Cosign, and promote the `@sha256:` digest across `dev -> staging -> prod`.
- **Anti-Pattern:** Rebuilding the image per environment (`orders-api:dev`, `orders-api:prod`) or deploying floating `:latest` / `:main` tags.
- **Exercise:** Configure a GitHub Actions workflow triggered on `v[0-9]+.[0-9]+.[0-9]+` tags that builds with `docker/build-push-action`, outputs `steps.build.outputs.digest`, and records the full `image:tag@sha256:digest` reference as a build artifact.

- **Reference:** Semantic Versioning 2.0.0 Specification: <https://semver.org/>
