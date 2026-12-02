# Month 2 Engineering Handbook: CI/CD & Cryptographic Supply Chain

- **Target Stack:** GitHub Actions, AWS STS OIDC Federation, Anchore `syft`, Sigstore `cosign` (Fulcio + Rekor + TUF), `vale`, `markdownlint-cli2`, `checkov`, `trivy`
- **Mandatory Deliverable:** [Runbook 002: CI/CD Pipeline Operations & Cryptographic Supply Chain](../docs/runbooks/002-cicd-pipeline-operations.md)
- **Version Matrix:** [Technology Stack & Version-Lock Specifications](../docs/reference/tech-stack-specs.md)

---

## Volume 2 Chapter Map (12-Chapter Deep-Dive Sub-Book)

| Chapter | Title | Focus Area | Status |
| :--- | :--- | :--- | :--- |
| **01** | [Runner VM Isolation & Event Trust Boundaries](month-02/chapter-01-runner-vm-isolation-and-trust-boundaries.md) | Ephemeral microVMs, broker long-poll, `pull_request` vs. `pull_request_target` | Available |
| **02** | [Deterministic Pipelines, SHA Pinning & Injection Defense](month-02/chapter-02-deterministic-pipelines-and-injection-defense.md) | 40-char SHA pinning, `env:` indirection, `$GITHUB_ENV` injection | Available |
| **03** | [Reusable Workflows, Matrix Builds & Cache Security](month-02/chapter-03-reusable-workflows-matrix-and-cache.md) | `workflow_call`, `fail-fast: false`, `zstd` cache LRU & poisoning | Available |
| **04** | [OIDC JWT Federation & AWS STS Internals](month-02/chapter-04-oidc-jwt-federation-and-aws-sts.md) | RS256 JWT claims, JWKS, `AssumeRoleWithWebIdentity`, `:environment:` `sub` | Available |
| **05** | [SemVer 2.0.0 & Immutable Digest Promotion](month-02/chapter-05-semver-and-immutable-digest-promotion.md) | Conventional Commits, SemVer 2.0.0, `@sha256:` promotion | Available |
| **06** | [Syft SBOM & Package-DB Scanning](month-02/chapter-06-syft-sbom-and-package-db-scanning.md) | Layer tar unpacking, `dpkg`/`apk`/Go `BuildInfo` catalogers, SPDX | Available |
| **07** | [Cosign Keyless Signing, Fulcio, Rekor & SLSA](month-02/chapter-07-cosign-fulcio-rekor-and-slsa-provenance.md) | Keyless ECDSA, Fulcio 10m certs, Rekor Merkle proofs, TUF, SLSA v1.0 | Available |
| **08** | [Docs-as-Code with Vale & `markdownlint-cli2`](month-02/chapter-08-docs-as-code-vale-and-markdownlint.md) | Markdown AST (`markdownlint-cli2`), Vale NLP/regex, Write-the-Docs gate | Available |
| **09** | [Runner Secret Redaction & Ephemeral Pools](month-02/chapter-09-runner-secret-redaction-and-ephemeral-pools.md) | Aho-Corasick masking bypasses, `--ephemeral` ARC pods | Available |
| **10** | [Production Failure Modes & Rollbacks](month-02/chapter-10-production-failure-modes-and-rollbacks.md) | `pull_request_target` RCE, OIDC `sub` outage, cache poisoning, tag race | Available |
| **11** | [Hands-On Labs & Week 4 Capstone](month-02/chapter-11-hands-on-labs-and-capstone.md) | 4 Progressive Labs + Week 4 `pull_request_target` Exploit Audit | Available |
| **12** | [System Design Interview Bank, Rubric & References](month-02/chapter-12-interview-bank-rubric-and-references.md) | 6 System Design Interview Questions, Runbook 002 Rubric & References | Available |
