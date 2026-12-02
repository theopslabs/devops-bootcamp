# Runbook 002: CI/CD Pipeline Operations & Cryptographic Supply Chain

- **Corresponding Handbook:** [Month 2 — CI/CD Internals & Cryptographic Supply Chain](../../syllabus/month-02.md)
- **Service / Repository:** `<!-- TODO: org/repo -->`
- **Owner / On-Call Team:** `<!-- TODO: Team & Pager/Slack Handle -->`
- **Last Reviewed:** `<!-- TODO: YYYY-MM-DD -->`

> **Docs-First Gate:** Complete every `<!-- TODO -->` section in this runbook **before** authoring or modifying GitHub Actions workflows. Pull requests changing `.github/workflows/` without an updated runbook fail the CI quality gate.

---

## 1. Workflow Inventory & Trigger Trust Boundaries

| Workflow File | Trigger Events | Runner Isolation & Permissions | Purpose |
| :--- | :--- | :--- | :--- |
| `ci-pr.yml` | `pull_request` (`main`) | Ephemeral VM, `contents: read`, zero secrets | Vale, markdownlint, Hadolint, Checkov, Trivy |
| `reusable-oci-build.yml` | `workflow_call` | Ephemeral VM, `contents: read` | Multi-arch (`amd64`/`arm64`) BuildKit build |
| `release-sbom-cosign.yml` | `push` (`v[0-9]+.[0-9]+.[0-9]+`) | `id-token: write`, `packages: write` | SemVer release, Syft SBOM, Cosign keyless sign |
| `deploy-prod.yml` | `push` / `workflow_dispatch` | `environment: production`, `id-token: write` | AWS STS OIDC federation & `@sha256:` promotion |

## 2. OIDC JWT Federation Architecture (Zero Static Secrets)

```mermaid
sequenceDiagram
  participant GHA as GitHub Actions Runner VM
  participant OIDC as GitHub OIDC Issuer
  participant STS as AWS STS (AssumeRoleWithWebIdentity)
  participant REG as OCI Registry + Fulcio/Rekor

  GHA->>OIDC: GET ACTIONS_ID_TOKEN_REQUEST_URL (id-token: write)
  OIDC-->>GHA: RS256 Signed JWT (iss, aud, sub, job_workflow_ref)
  GHA->>STS: AssumeRoleWithWebIdentity(JWT, RoleArn)
  STS-->>GHA: Ephemeral STS Credentials (15-60m TTL)
  GHA->>REG: Push @sha256: Digest + Syft SBOM + Cosign Rekor Entry
```

- **IAM Role ARN:** `<!-- TODO: arn:aws:iam::<account-id>:role/<role-name> -->`
- **Exact `aud` Claim:** `sts.amazonaws.com`
- **Exact `sub` Claim:** `<!-- TODO: repo:<org>/<repo>:environment:production or repo:<org>/<repo>:ref:refs/heads/main -->`
- **Wildcard & `pull_request_target` Rejection Rationale:** `<!-- TODO: Explain why repo:<org>/* or pull_request_target + PR head checkout exposes production IAM roles. -->`

## 3. Cryptographic Supply Chain: Syft SBOM & Sigstore Cosign

- **Syft Scanner Format:** `<!-- TODO: spdx-json / cyclonedx-json and OCI referrer/release attachment -->`
- **Cosign Verification Command (Immutable Digest Only):**

```bash
# TODO: Replace <org>, <repo>, and <sha256-digest> with your exact release values
cosign verify \
  --certificate-identity="https://github.com/<org>/<repo>/.github/workflows/release-sbom-cosign.yml@refs/tags/v1.0.0" \
  --certificate-oidc-issuer="https://token.actions.githubusercontent.com" \
  ghcr.io/<org>/<image>@sha256:<digest>
```

## 4. Docs-as-Code AST Gates (`Vale` & `markdownlint-cli2`)

- **Markdown AST Rules (`.markdownlint.yaml`):** `<!-- TODO: Heading hierarchy, fenced code language tags, list style. -->`
- **Prose NLP/Regex Rules (`.vale.ini`):** `<!-- TODO: Forbidden ambiguous terms and canonical product casing. -->`

## 5. Failure Modes & Emergency Rollback SOP

| Symptom | Likely Root Cause | Diagnostic Check | Remediation |
| :--- | :--- | :--- | :--- |
| `sts:AssumeRoleWithWebIdentity` denied | `sub` claim mismatch (`environment:` overrides `ref:`) | Decode JWT claims / inspect IAM trust policy | Align IAM `StringEquals` `sub` condition with exact job claim |
| `cosign verify` SAN mismatch | Workflow ref or tag differs from `--certificate-identity` | Inspect Rekor UUID / Fulcio SAN extension | Pin exact workflow path + tag ref in verification policy |
| Cache poisoning or stale layers | Unscoped `gha` cache across feature PRs and `main` | Inspect `scope=` in `build-push-action` | Scope cache by platform and branch (`scope=${{ matrix.platform }}-${{ github.ref_name }}`) |
| `Resource not accessible by integration` | Top-level `permissions: contents: read` blocks step | Check job-scoped `permissions:` block | Grant minimal required scope (`id-token: write` / `packages: write`) on that single job |

### Emergency Rollback Procedure

1. **Halt Active Runs:** `gh run list --status in_progress` -> `gh run cancel <run-id>`
2. **Pin Verified Digest:** Run `cosign verify` on the previous known-good `@sha256:` digest and re-deploy via `workflow_dispatch` or `git revert`.
3. **Contain Compromised Role:** Disable GitHub `production` environment approvals or revoke `token.actions.githubusercontent.com` trust condition in AWS IAM.

## 6. Acceptance Rubric Checklist

- [ ] Top-level `permissions: contents: read` declared on every workflow.
- [ ] Zero static `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` secrets used anywhere.
- [ ] Every third-party action pinned to a 40-character commit SHA (zero `@main` or floating tags).
- [ ] Zero `${{ github.event.* }}` expressions interpolated directly inside `run:` shell scripts.
- [ ] Syft SBOM generated and Cosign keyless signature verified against `@sha256:` digest.
- [ ] `vale`, `markdownlint-cli2`, `checkov`, and `trivy` pass with exit code `0`.
