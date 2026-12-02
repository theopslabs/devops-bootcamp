# Month 2 — Chapter 12: System Design Interview Bank, Runbook 002 Rubric & References

- **Parent Volume:** [Month 2 Handbook Index](../month-02.md)
- **Mandatory Deliverable:** [Runbook 002: CI/CD Pipeline Operations](../../docs/runbooks/002-cicd-pipeline-operations.md)

---

## 1. System Design Interview Questions

1. **`pull_request` vs. `pull_request_target`:** *How does a malicious fork PR steal cloud secrets from a `pull_request_target` workflow, and how do you safely comment on fork PRs?* (Separate unprivileged `pull_request` build/lint from a `workflow_run` job reading sanitized artifacts.)
2. **OIDC JWT Federation:** *Trace the cryptographic verification between GitHub Actions and AWS STS—and explain why adding `environment: production` breaks a branch-scoped `sub` trust policy.*
3. **40-Char SHA Pinning & `$GITHUB_ENV`:** *Why are floating `@v4` tags and unquoted writes to `$GITHUB_ENV` critical supply-chain vulnerabilities?*
4. **Keyless Cosign & Rekor:** *How can `cosign verify` validate a signature months after an ephemeral 10-minute Fulcio certificate expired without storing long-lived private keys?* (Rekor Signed Entry Timestamp + Merkle inclusion proof + Sigstore TUF root.)
5. **SBOMs on Distroless:** *How does `syft` catalog dependencies inside a shell-less Go distroless binary?* (Unpacks `lowerdir` tar layers honoring `.wh.*` whiteouts and parses ELF `runtime/debug.BuildInfo`.)
6. **Immutable Rollbacks:** *Why should `SEV-1` rollbacks re-deploy a verified `@sha256:` digest rather than rebuilding an old Git commit?*

---

## 2. Runbook 002 Engineering Review Rubric

| Review Dimension | Passing Criteria (100% Required) | Automatic Rejection Trigger |
| :--- | :--- | :--- |
| **Trust Boundaries** | Differentiates `pull_request` vs. `pull_request_target` and scopes OIDC `aud`/`sub`. | `pull_request_target` + head checkout or `repo:*` wildcards. |
| **Action & Token Hygiene** | 40-char SHA pinning, root `permissions: contents: read`, `env:` indirection, zero static keys. | `@main` tags, `write-all`, inline `${{ github.event.* }}`, or `AWS_SECRET_ACCESS_KEY`. |
| **Supply Chain & Docs** | Syft `SPDX-JSON` + keyless Cosign on `@sha256:`, `vale` + `markdownlint-cli2` pass. | Signing mutable tags or rebuild-based rollback SOP. |

---

## 3. Official References & Further Reading

- GitHub Actions Security Hardening & OIDC: <https://docs.github.com/en/actions/security-for-github-actions>
- Sigstore Cosign, Fulcio, Rekor & TUF: <https://docs.sigstore.dev/>
- SLSA v1.0 Provenance Specification: <https://slsa.dev/>
- Anchore Syft, Vale & markdownlint-cli2: <https://github.com/anchore/syft> | <https://vale.sh/docs/>
