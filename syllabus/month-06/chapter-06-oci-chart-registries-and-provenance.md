# Month 6 — Chapter 6: OCI Chart Registries, Supply-Chain Provenance & Signing

- **Parent Volume:** [Month 6 Handbook Index](../month-06.md)
- **Mandatory Deliverable:** [Guide 006: Chart & Overlay Packaging Guide](../../docs/guides/006-chart-and-overlay-packaging-guide.md)

---

## 1. Learning Objectives

By the end of this chapter, you will be able to:

1. **Explain Why OCI Replaced Legacy `index.yaml` Chart Repositories:** Contrast monolithic HTTP `index.yaml` fetching against content-addressable OCI Distribution manifests.
2. **Inspect Helm OCI Media Types:** Identify the exact OCI manifest config and layer media types (`application/vnd.cncf.helm.config.v1+json` and `application/vnd.cncf.helm.chart.content.v1.tar+gzip`) stored in registries like `ghcr.io`, ECR, or Harbor.
3. **Sign & Verify Charts Using Keyless Cosign (Sigstore) vs. Legacy PGP `.prov`:** Pin Helm charts by immutable `@sha256:...` OCI digest and enforce OIDC issuer/identity verification before deployment.
4. **Lock Subchart Dependencies Reproducibly:** Distinguish `helm dependency update` from `helm dependency build` and enforce `Chart.lock` integrity in CI/CD pipelines.

---

## 2. Core Concepts & Internal Mechanics

### 2.1 Legacy `index.yaml` vs. OCI Distribution Registries

In classic Helm chart repositories (`https://charts.example.com/index.yaml`), every `helm repo update` downloads a **single monolithic YAML file** listing *every* version of *every* chart ever published. At enterprise scale (thousands of chart versions), `index.yaml` balloons to tens of megabytes, slowing CI runners and creating merge bottlenecks during concurrent publishes.

Since **Helm v3.8+** (GA), Helm natively speaks the **OCI Distribution Specification**, storing charts alongside container images inside the same registry (`ghcr.io`, Harbor, AWS ECR, Artifact Registry):

```mermaid
flowchart TB
  M["OCI Manifest (application/vnd.oci.image.manifest.v1+json)"] --> C["Config Blob: application/vnd.cncf.helm.config.v1+json (Chart.yaml metadata)"]
  M --> L1["Layer 1: application/vnd.cncf.helm.chart.content.v1.tar+gzip (chart.tgz)"]
  M --> L2["Optional Layer 2: application/vnd.cncf.helm.chart.provenance.v1.prov (PGP signature)"]
  M -. "Detached OCI Referrer / Cosign Signature" .-> SIG["Cosign Signature + Rekor Transparency Log"]
```

Why OCI wins in production:
- **Zero `index.yaml` Bottleneck:** `helm pull oci://ghcr.io/acme/charts/orders-api --version 2.4.1` fetches *only* that chart's manifest and layer blobs.
- **Unified Auth & RBAC:** Reuse existing OIDC workload identity (`aws ecr get-login-password`, GitHub `GITHUB_TOKEN`, Harbor robot accounts) instead of maintaining separate ChartMuseum credentials.
- **Content-Addressable Immutability:** Every pushed chart resolves to a cryptographic `sha256` manifest digest, enabling zero-trust signature verification.

### 2.2 Dependency Locking: `helm dependency update` vs. `helm dependency build`

When `Chart.yaml` declares subchart dependencies (including `oci://` dependencies):
- **`helm dependency update`:** Resolves SemVer ranges (e.g., `^12.1.0`), downloads matching archives into `charts/`, and **rewrites `Chart.lock`**. Use this *only* locally when intentionally upgrading dependencies.
- **`helm dependency build`:** Reads the existing **`Chart.lock`** strictly, verifies SHA-256 digests, and fails if `Chart.lock` is out of sync with `Chart.yaml`. **Always use `helm dependency build` in CI** to prevent supply-chain drift.

### 2.3 Chart Provenance: Legacy PGP `.prov` vs. Keyless Cosign (Sigstore)

1. **Legacy Helm PGP (`helm package --sign` / `helm verify`):** Generates a detached `<chart>-<version>.tgz.prov` file signed with a long-lived GPG private key. Requires distributing static GPG public keyrings to every CI runner and cluster operator.
2. **Keyless Cosign (Sigstore):** Uses short-lived OIDC tokens (e.g., GitHub Actions OIDC) via **Fulcio** (ephemeral X.509 cert) and records the signature in **Rekor** (immutable transparency log). No static signing keys exist to rotate or leak.

---

## 3. Annotated Production Examples

### 3.1 `Chart.yaml` with Digest-Aware OCI Subchart Dependency

```yaml
# Chart.yaml — Helm v2 API format (Helm v3)
apiVersion: v2
name: orders-api
description: Production Orders API microservice chart
type: application
version: 2.4.1      # Chart SemVer (immutable once pushed to OCI)
appVersion: "2.4.1" # Application version

dependencies:
  - name: common-library
    version: "1.8.2"  # Exact version pin (avoid floating ranges like ^1.0.0 in prod)
    repository: "oci://ghcr.io/acme-platform/charts"
```

### 3.2 CI/CD Package, OCI Push & Keyless Cosign Sign/Verify Workflow

```bash
#!/usr/bin/env bash
set -euo pipefail  # Fail immediately on any unset var, error, or pipe failure

CHART_DIR="./charts/orders-api"
OCI_REPO="oci://ghcr.io/acme-platform/charts"
CHART_VERSION="2.4.1"

# 1. Verify Chart.lock matches Chart.yaml strictly (never mutate lockfile in CI)
helm dependency build "${CHART_DIR}"

# 2. Lint & validate values.schema.json before packaging
helm lint "${CHART_DIR}" --strict

# 3. Package reproducible .tgz archive
PKG_PATH="$(helm package "${CHART_DIR}" --destination /tmp | awk '{print $NF}')"

# 4. Push to OCI registry and capture the immutable sha256 digest from stderr/stdout
PUSH_OUTPUT="$(helm push "${PKG_PATH}" "${OCI_REPO}" 2>&1)"
echo "${PUSH_OUTPUT}"
CHART_DIGEST="$(echo "${PUSH_OUTPUT}" | grep -oE 'sha256:[a-f0-9]{64}' | head -n1)"

# 5. Sign the exact OCI digest (never sign mutable tags!) using keyless Sigstore OIDC
cosign sign --yes "ghcr.io/acme-platform/charts/orders-api@${CHART_DIGEST}"

# 6. Verify signature & OIDC identity before promoting to production Argo CD / Flux
cosign verify \
  --certificate-identity="https://github.com/acme-platform/orders-api/.github/workflows/release.yml@refs/tags/v${CHART_VERSION}" \
  --certificate-oidc-issuer="https://token.actions.githubusercontent.com" \
  "ghcr.io/acme-platform/charts/orders-api@${CHART_DIGEST}"
```

---

## 4. Production Failure Modes & Troubleshooting

### Failure Mode 1: Tag Overwrite / Digest Mismatch After `cosign sign`
- **Symptom:** `cosign verify` fails with `no matching signatures` even though CI logged a successful push.
- **Root Cause:** CI signed a mutable tag (`orders-api:2.4.1`), and a second pipeline run overwrote the tag with a different build timestamp/tarball, or `cosign` verified against a cached tag rather than `@sha256:...`.
- **Fix:** Capture the `sha256:...` digest emitted by `helm push`, sign `registry/chart@sha256:...`, and store the digest in your GitOps `HelmRelease` / `Application` manifest (or Flux `OCIRepository` `ref.digest`).

### Failure Mode 2: `helm dependency build` Fails in Air-Gapped CI
- **Symptom:** `Error: could not find protocol handler for: oci` or `unauthorized: authentication required` when pulling subcharts.
- **Root Cause:** Helm client is older than `v3.8`, or `helm registry login` was not executed prior to `helm dependency build`.
- **Fix:** Lock Helm `>= v3.16.0` in CI images and authenticate with `echo "${TOKEN}" | helm registry login ghcr.io -u "${USER}" --password-stdin` before `helm dependency build`.

---

## 5. Summary & Key Takeaways

- OCI registries store Helm charts as standard content-addressable manifests (`helm.config.v1+json` + `helm.chart.content.v1.tar+gzip`), eliminating `index.yaml` bottlenecks.
- Always run `helm dependency build` (never `update`) in CI so `Chart.lock` guarantees reproducible subchart digests.
- Sign and verify OCI charts **by immutable `@sha256:...` digest** using keyless Cosign OIDC identity checks (`--certificate-identity` + `--certificate-oidc-issuer`).
