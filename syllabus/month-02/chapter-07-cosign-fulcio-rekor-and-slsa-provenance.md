# Month 2 — Chapter 7: Cosign Keyless Signing, Fulcio, Rekor & SLSA Provenance

- **Parent Volume:** [Month 2 Handbook Index](../month-02.md)
- **Mandatory Deliverable:** [Runbook 002: CI/CD Pipeline Operations](../../docs/runbooks/002-cicd-pipeline-operations.md)

---

## 1. Learning Objectives

1. **Trace Keyless Sigstore Cryptography:** Follow ephemeral ECDSA P-256 keypair generation -> Fulcio 10-minute OIDC-bound X.509 cert -> Rekor Merkle-tree transparency entry -> Sigstore TUF `trusted_root.json`.
2. **Verify SLSA Level 3 Provenance & Admission Enforcement:** Inspect `buildType`, `invocation.configSource`, and `materials` in in-toto attestations and enforce `cosign verify` before cluster admission.

---

## 2. Core Concepts & Keyless Architecture

```mermaid
sequenceDiagram
  participant RUNNER as GitHub Runner (id-token: write)
  participant FULCIO as Sigstore Fulcio CA
  participant REKOR as Sigstore Rekor Merkle Log
  participant REG as OCI Registry

  RUNNER->>RUNNER: Generate ephemeral ECDSA P-256 keypair in RAM
  RUNNER->>FULCIO: Send ephemeral public key + GitHub OIDC JWT
  FULCIO-->>RUNNER: Issue 10-min X.509 Cert (SAN = workflow_ref + issuer)
  RUNNER->>RUNNER: Sign @sha256: OCI digest (zero RAM afterward)
  RUNNER->>REKOR: Submit signature + cert -> Signed Entry Timestamp (SET) + Merkle proof
  RUNNER->>REG: Push .sig + .att (SPDX SBOM) OCI referrers
```

- **Why Verification Works Forever After a 10-Minute Cert Expires:** When an auditor or Kubernetes admission controller (Kyverno `verifyImages` / Sigstore `policy-controller`) verifies an image 6 months later, it checks: (1) Fulcio's root CA signed the cert (via Sigstore **TUF** `trusted_root.json`), (2) Rekor's cryptographic **Signed Entry Timestamp** proves the signature was logged *inside* the 10-minute cert validity window, and (3) the cert SAN matches exact `--certificate-identity` and `--certificate-oidc-issuer`.
- **SLSA Level 3 Provenance:** `docker/build-push-action` (`provenance: mode=max`) emits an in-toto SLSA v1.0 attestation recording `buildType` (BuildKit), `builder.id` (hosted runner), `invocation.configSource` (exact Git repo/SHA/workflow), and `materials` (resolved base image digests).

```yaml
      - name: Generate SPDX-JSON SBOM with Anchore Syft
        uses: anchore/sbom-action@78fc58e266e87a38d419d2f432b1904d20dc492a # v0.17.7
        with:
          image: ghcr.io/${{ github.repository_owner }}/orders-api@${{ steps.build.outputs.digest }}
          format: spdx-json
          output-file: orders-api.spdx.json
      - uses: sigstore/cosign-installer@3454372f4339360c3b208f2321e5b27f2a571c5a # v3.7.0
      - name: Keyless sign digest and attach SBOM attestation
        env:
          IMAGE_DIGEST: ghcr.io/${{ github.repository_owner }}/orders-api@${{ steps.build.outputs.digest }}
        run: |
          cosign sign --yes "${IMAGE_DIGEST}"
          cosign attest --yes --predicate orders-api.spdx.json --type spdxjson "${IMAGE_DIGEST}"
```

```bash
# Verify cryptographic signature & Rekor transparency entry
cosign verify \
  --certificate-identity="https://github.com/acme-org/orders-api/.github/workflows/release.yml@refs/tags/v1.5.0" \
  --certificate-oidc-issuer="https://token.actions.githubusercontent.com" \
  ghcr.io/acme-org/orders-api@sha256:<digest> | jq .
```

- **Reference:** Sigstore Cosign, Fulcio & Rekor: <https://docs.sigstore.dev/> | SLSA v1.0: <https://slsa.dev/>
