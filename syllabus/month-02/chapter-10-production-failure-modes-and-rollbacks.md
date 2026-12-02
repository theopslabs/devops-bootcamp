# Month 2 — Chapter 10: Production Failure Modes & Rollbacks

- **Parent Volume:** [Month 2 Handbook Index](../month-02.md)
- **Mandatory Deliverable:** [Runbook 002: CI/CD Pipeline Operations](../../docs/runbooks/002-cicd-pipeline-operations.md)

---

## 1. Four Catastrophic CI/CD Failure Modes

### Failure Mode 1: `pull_request_target` + PR Title RCE Secret Exfiltration
- **Mechanics:** Using `on: pull_request_target` with `actions/checkout` checking out `github.event.pull_request.head.sha` and interpolating `${{ github.event.pull_request.title }}` inside `run:` gives external fork PRs arbitrary code execution inside a secret-bearing runner with a write `GITHUB_TOKEN`.
- **Prevention:** Use `on: pull_request` (zero fork secrets, read-only token) and pass untrusted metadata strictly via `env:`.

### Failure Mode 2: OIDC `environment:` `sub` Claim Override Outage
- **Mechanics:** Adding `environment: production` to a deploy job overrides the emitted OIDC `sub` claim from `:ref:refs/heads/main` to `:environment:production`, breaking IAM Trust Policies with `sts:AssumeRoleWithWebIdentity` denied.
- **Prevention:** Decode JWT claims (`cut -d. -f2 | base64 -d | jq .sub`) and bind IAM Trust Policies to `:environment:<name>` from day one.

### Failure Mode 3: Cross-Branch BuildKit Cache Poisoning & Mutable Tag Race
- **Mechanics:** Unscoped `type=gha` caches or deploying mutable `:1.4.0` tags instead of `@sha256:` digests allows concurrent jobs or compromised PR steps to overwrite tags/cache layers before deployment.
- **Prevention:** Scope BuildKit caches per platform + branch (`scope=${{ matrix.platform }}-${{ github.ref_name }}`) and deploy exclusively by Cosign-verified `@sha256:` digests.

### Failure Mode 4: `GITHUB_TOKEN` Over-Privileged Scope & Artifact Tampering
- **Mechanics:** Leaving default repository `GITHUB_TOKEN` at Read/Write and omitting top-level `permissions: contents: read` lets a compromised floating `@v2` action push backdoored commits or overwrite release assets.
- **Prevention:** Set org/repo default `GITHUB_TOKEN` to read-only, declare `permissions: contents: read` at every workflow root, and pin all actions by 40-char SHA.

## 2. Immutable Digest Rollback

Never rebuild old commits during a `SEV-1` outage; re-deploy the previously Cosign-verified `@sha256:` digest directly (after running `cosign verify`), then follow with `git revert` to keep GitOps synchronized.
