# Month 6 — Chapter 14: Lab 4 Capstone & Broken Packaging Triage Drills

- **Parent Volume:** [Month 6 Handbook Index](../month-06.md)
- **Mandatory Deliverable:** [Guide 006: Chart & Overlay Packaging Guide](../../docs/guides/006-chart-and-overlay-packaging-guide.md)

---

## 1. Learning Objectives

By the end of this chapter, you will be able to:

1. **Execute an End-to-End Supply-Chain Packaging Capstone:** Lock dependencies (`Chart.lock`), validate rendered manifests (`kubeconform`, `trivy`, `checkov`), push to an OCI registry, and sign/verify by immutable `@sha256:...` digest.
2. **Triage Broken Helm & Kustomize Releases Under Incident Pressure:** Diagnose stuck release locks, CRD array clobbering, `etcd` payload ceilings, and immutable selector errors systematically.

---

## 2. Lab 4 Capstone: Signed OCI Packaging & 4-Stage CI Gate

### Architecture
Combine the artifacts from Labs 1–3 into a single production release workflow:
1. **Lock Verification:** Run `helm dependency build ./charts/orders-api` (fails if `Chart.lock` drifted from `Chart.yaml`).
2. **Schema & Security Gate:** Execute `scripts/validate-manifests.sh` from [Chapter 11](chapter-11-multi-env-promotion-and-ci-validation.md) (`helm lint --strict` -> `kubeconform -strict` -> `trivy config --severity HIGH,CRITICAL --exit-code 1` -> `checkov`).
3. **OCI Distribution & Signing:** Package with `helm package`, push with `helm push` to `oci://ghcr.io/<org>/charts`, extract the `@sha256:...` digest, and run `cosign sign --yes` + `cosign verify` (OIDC identity check).
4. **Post-Render & Smoke Verification:** Render with `--post-renderer`, deploy with `--atomic --cleanup-on-fail --history-max 10`, and execute `helm test orders-api -n orders-prod`.

### Capstone Acceptance Checklist
- `helm template ... --set image.tag=latest` is rejected by `values.schema.json`.
- `trivy config` and `checkov` report `0` HIGH/CRITICAL findings.
- `cosign verify` succeeds against the exact `@sha256:...` digest (never a mutable tag).
- `helm history orders-api` shows `status: deployed` and `helm test` exits `0`.

---

## 3. Broken Packaging Triage Drills

### Drill A: `UPGRADE FAILED: another operation (install/upgrade/rollback) is in progress`
- **Symptom:** A CI deploy timed out at `5m` while waiting on a `pre-upgrade` DB migration Job. Every subsequent pipeline run fails immediately with the lock error above.
- **Diagnostic Commands:**
  ```bash
  helm history orders-api -n orders-prod
  kubectl get secrets -n orders-prod -l owner=helm,name=orders-api --show-labels
  kubectl logs job/orders-api-db-migrate -n orders-prod --tail=50
  ```
- **Resolution:** Fix the migration blocker, run `helm rollback orders-api <last-deployed-rev> -n orders-prod` to advance to a clean `deployed` revision, and add `--atomic --cleanup-on-fail` to CI.

### Drill B: Gateway `HTTPRoute` Loses Canary Rules After Kustomize Overlay
- **Symptom:** `overlays/prod` intended to update `weight: 90` on route `0`, but route `1` (`canary-v2`) vanished completely after `kustomize build`.
- **Diagnostic Commands:**
  ```bash
  diff -u <(kustomize build base) <(kustomize build overlays/prod)
  ```
- **Resolution:** Because `HTTPRoute` is a CRD without OpenAPI `patchMergeKey` metadata, Strategic Merge Patch replaced the entire `rules` array. Convert the patch to **JSON 6902** (`- op: replace`, `path: /spec/rules/0/backendRefs/0/weight`, `value: 90`).

### Drill C: `Error: create: failed to create: Secret "sh.helm.release.v1.app.v8" is invalid: Request entity too large`
- **Symptom:** Adding a `3.5 MiB` GeoIP data file via `.Files.Get` into a `ConfigMap` template broke `helm upgrade`.
- **Diagnostic Commands:**
  ```bash
  helm template app ./chart | wc -c
  kubectl get secrets -n app -l owner=helm -o custom-columns='NAME:.metadata.name,LEN:.data.release' | awk '{print $1, length($2)}'
  ```
- **Resolution:** Remove large binary/data blobs from Helm templates (distribute them via OCI volume artifacts or an initContainer fetch) so `sh.helm.release.v1` stays well below `etcd`'s `1.5 MiB` ceiling.

### Drill D: `The Deployment "orders-api" is invalid: spec.selector: Invalid value: ... field is immutable`
- **Symptom:** Adding `commonLabels: {tier: backend}` to `overlays/prod/kustomization.yaml` caused `kubectl apply` to fail on existing Clusters.
- **Diagnostic Commands:**
  ```bash
  kustomize build overlays/prod | grep -A5 "selector:"
  ```
- **Resolution:** Replace `commonLabels:` with `labels: [{pairs: {tier: backend}, includeSelectors: false, includeTemplates: true}]`.

---

## 4. Summary & Key Takeaways

- Always pair automated shift-left gates (`kubeconform`, `trivy`, `checkov`, `cosign verify`) with read-only forensics (`helm history`, `diff -u`, Secret byte-length checks) to keep packaging pipelines deterministic and recoverable.
