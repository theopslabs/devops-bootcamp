# Month 6 — Chapter 11: Multi-Environment Promotion & CI Validation Gates

- **Parent Volume:** [Month 6 Handbook Index](../month-06.md)
- **Mandatory Deliverable:** [Guide 006: Chart & Overlay Packaging Guide](../../docs/guides/006-chart-and-overlay-packaging-guide.md)

---

## 1. Learning Objectives

By the end of this chapter, you will be able to:

1. **Build a 4-Stage Shift-Left Manifest Validation Pipeline:** Combine `helm lint --strict`, `kustomize build`, `kubeconform -strict`, `checkov`, and `trivy config` so invalid or insecure Kubernetes YAML never reaches `kube-apiserver`.
2. **Validate Custom Resource Definitions (CRDs) Offline with `kubeconform`:** Configure `-schema-location` catalogs so `Gateway`, `HTTPRoute`, `ExternalSecret`, and `Rollout` CRDs are strictly checked in CI.
3. **Design DRY Artifact-Driven Promotion (`dev` -> `staging` -> `prod`):** Promote immutable `@sha256:...` digests across environment configs via automated GitOps PRs rather than rebuilding charts per environment.
4. **Automate Cluster Diff Previews:** Surface exact `helm diff` / `kubectl diff` deltas on pull requests before merge.

---

## 2. Core Concepts & Internal Mechanics

### 2.1 The 4-Stage Manifest Quality Gate

Relying on `kube-apiserver` admission webhooks alone gives slow feedback (failures happen *after* merge). A production CI pipeline validates rendered manifests **offline** across four sequential gates:

```mermaid
flowchart LR
  S1["Stage 1: Render & Lint (helm lint --strict / kustomize build)"] --> S2["Stage 2: OpenAPI Schema (kubeconform -strict -kubernetes-version 1.36.0)"]
  S2 --> S3["Stage 3: Zero-Trust Policy (trivy config + checkov)"]
  S3 --> S4["Stage 4: Live Diff Preview (helm diff / kubectl diff)"]
```

1. **Stage 1 (`helm lint --strict` / `kustomize build`):** Enforces Go template syntax, `values.schema.json` Draft-07 contracts, and `kyaml` patch targets.
2. **Stage 2 (`kubeconform -strict`):** Validates every rendered object against exact Kubernetes `v1.36.0` OpenAPI JSON schemas—catching typos like `spec.template.spec.restartPolic: Always` or removed APIs (`extensions/v1beta1`) that YAML linters miss.
3. **Stage 3 (`trivy config` & `checkov`):** Flags `:latest` tags, `runAsNonRoot: false`, missing `resources.limits`, `automountServiceAccountToken: true`, and overly permissive `Role` verbs (`*`).
4. **Stage 4 (`helm diff` / `kubectl diff`):** Computes server-side dry-run diffs against the target cluster in read-only mode so reviewers see exact replica/resource deltas.

### 2.2 DRY Promotion: Build Once, Promote Digest Everywhere

- **Anti-Pattern:** Maintaining separate `dev`, `staging`, and `prod` branches or rebuilding `orders-api:2.4.1` three times.
- **Production Pattern:** Build and sign the container image and OCI Helm chart **once**, then promote the **exact immutable `@sha256:...` digest** from `overlays/dev/kustomization.yaml` -> `overlays/staging/kustomization.yaml` -> `overlays/prod/kustomization.yaml` (or `values-dev.yaml` -> `values-prod.yaml`) via GitOps PRs.

---

## 3. Annotated Production Examples

### 3.1 CI Validation Script (`scripts/validate-manifests.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail

K8S_VERSION="1.36.0"
RENDERED_DIR="$(mktemp -d)"
trap 'rm -rf "${RENDERED_DIR}"' EXIT

# 1. Lint Helm chart strictly (including values.schema.json)
helm lint ./charts/orders-api --strict -f ./charts/orders-api/values-prod.yaml

# 2. Render both Helm and Kustomize production targets into clean YAML files
helm template orders-api ./charts/orders-api \
  --namespace orders-prod \
  -f ./charts/orders-api/values-prod.yaml \
  > "${RENDERED_DIR}/helm-prod.yaml"

kustomize build ./overlays/prod > "${RENDERED_DIR}/kustomize-prod.yaml"

# 3. Validate against Kubernetes v1.36.0 OpenAPI + Datree CRD JSON schemas
kubeconform \
  -strict \
  -kubernetes-version "${K8S_VERSION}" \
  -schema-location default \
  -schema-location 'https://raw.githubusercontent.com/datreeio/CRDs-catalog/main/{{.Group}}/{{.ResourceKind}}_{{.ResourceAPIVersion}}.json' \
  -summary \
  "${RENDERED_DIR}"

# 4. Run Trivy misconfiguration scan (fails on HIGH or CRITICAL Zero-Trust violations)
trivy config \
  --severity HIGH,CRITICAL \
  --exit-code 1 \
  "${RENDERED_DIR}"

# 5. Run Checkov Kubernetes policy checks
checkov -d "${RENDERED_DIR}" --framework kubernetes --compact --quiet
```

---

## 4. Production Failure Modes & Troubleshooting

### Failure Mode 1: `kubeconform` Skips CRDs Silently When `-ignore-missing-schemas` Is Abused
- **Symptom:** A typo inside an `ExternalSecret` or `HTTPRoute` CRD passes CI and fails at deploy time in `kube-apiserver`.
- **Root Cause:** Someone added `-ignore-missing-schemas` globally without supplying a CRD `-schema-location`, so `kubeconform` skipped all CRDs.
- **Fix:** Point `-schema-location` to `CRDs-catalog` (or vendor CRD JSON schemas into the repo for air-gapped CI) and remove `-ignore-missing-schemas`.

### Failure Mode 2: Validating Raw Templates Instead of Rendered Output
- **Symptom:** Running `trivy config ./charts/orders-api/templates/` misses violations introduced by `values-prod.yaml` or Kustomize patches.
- **Fix:** Always render final manifests per environment (`helm template` / `kustomize build`) into a temp directory and run `kubeconform`, `trivy config`, and `checkov` on the **rendered** YAML.

---

## 5. Summary & Key Takeaways

- Render per-environment YAML first, then validate sequentially with `helm lint --strict` -> `kubeconform -strict` -> `trivy config` + `checkov`.
- Promote immutable `@sha256:...` image and chart digests across `dev` -> `staging` -> `prod` overlays without rebuilding artifacts.
