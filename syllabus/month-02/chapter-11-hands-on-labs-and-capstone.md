# Month 2 — Chapter 11: Hands-On Labs & Week 4 Capstone

- **Parent Volume:** [Month 2 Handbook Index](../month-02.md)
- **Mandatory Deliverable:** [Runbook 002: CI/CD Pipeline Operations](../../docs/runbooks/002-cicd-pipeline-operations.md)

> **Zero-Spoilers Rule:** Complete [Runbook 002](../../docs/runbooks/002-cicd-pipeline-operations.md) **before** authoring any workflow YAML or IAM trust policies.

---

## Lab 1: Deterministic Reusable Matrix Pipeline & Anti-Injection Audit
1. Author `.github/workflows/reusable-oci-build.yml` (`workflow_call`) enforcing root `permissions: contents: read`, 40-char SHA-pinned actions (`git ls-remote` verified), `strategy.matrix` (`linux/amd64`, `linux/arm64`) with `fail-fast: false`, and branch-scoped BuildKit caching (`scope=${{ matrix.platform }}-${{ github.ref_name }}`).
2. Author a caller `pull_request` workflow passing PR metadata safely via `env:` indirection and outputting the built `@sha256:` digest.
3. Verify `checkov --framework github_actions` and `trivy config` report zero `HIGH`/`CRITICAL` findings.

## Lab 2: AWS OIDC JWT Federation (Zero Static Secrets)
1. Fetch GitHub's live `.well-known/openid-configuration` and JWKS keys (`kid`, `alg`) and document the verification chain in Runbook 002.
2. Author `iam-trust-policy.json` restricting `sts:AssumeRoleWithWebIdentity` via `StringEquals` on `aud: sts.amazonaws.com` and exact `sub: repo:<org>/<repo>:environment:production`.
3. Author a `production` environment deployment workflow setting `id-token: write` solely on the deploy job, `cancel-in-progress: false`, and `role-duration-seconds: 900`.

## Lab 3: Syft `SPDX-JSON` SBOM & Keyless Cosign Attestation
1. Run `go version -m` on your Month 1 compiled binary and compare its embedded module list against `syft <image> -o spdx-json`.
2. Build a SemVer tag workflow (`v[0-9]+.[0-9]+.[0-9]+`) that pushes the image, captures `steps.build.outputs.digest`, generates `app.spdx.json` with Syft, and executes `cosign sign --yes` + `cosign attest --yes --type spdxjson` against the `@sha256:` digest.
3. Verify both signature and SBOM attestation locally using `cosign verify` and `cosign verify-attestation` with explicit `--certificate-identity` and `--certificate-oidc-issuer`.

## Lab 4 (Week 4 Capstone): Docs-as-Code Gate & `pull_request_target` Exploit Audit
1. Configure `.vale.ini`, `.markdownlint.yaml`, and a PR gate running `vale`, `markdownlint-cli2`, and `write-the-docs-gate`.
2. In an isolated scratch file, construct a broken workflow combining `on: pull_request_target`, `permissions: write-all`, `actions/checkout@main` with `ref: ${{ github.event.pull_request.head.sha }}`, inline `${{ github.event.pull_request.title }}` in `run:`, and `AWS_SECRET_ACCESS_KEY`.
3. Run `checkov` and `trivy config` on the broken file, document the full step-by-step attacker exploit chain in Runbook 002, and verify your final production workflows pass all scanners with exit `0`.
