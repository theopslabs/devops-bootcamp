# Month 6 — Chapter 15: Interview Question Bank, Rubric & Official References

- **Parent Volume:** [Month 6 Handbook Index](../month-06.md)
- **Mandatory Deliverable:** [Guide 006: Chart & Overlay Packaging Guide](../../docs/guides/006-chart-and-overlay-packaging-guide.md)

---

## 1. System Design & Internals Interview Bank (10 Questions)

1. **Why did Helm v3 move from 2-way merge (v2) to 3-way Strategic Merge Patch, and where does 3-way merge still fall short compared to Server-Side Apply (SSA)?**
   - *Senior Answer:* Helm v2 compared only Old vs. New manifests, clobbering `HPA`-scaled `replicas` and webhook-injected sidecars. Helm v3 adds Live cluster state into the diff, preserving untouched live fields. However, client-side 3-way merge still requires storing full manifests in `sh.helm.release.v1` Secrets and fails on CRDs lacking OpenAPI merge keys—whereas SSA tracks per-field ownership (`managedFields`) inside `kube-apiserver`.

2. **How does Helm store release state in `etcd`, and why can `--reuse-values` cause production outages?**
   - *Senior Answer:* Helm stores `sh.helm.release.v1.<release>.v<N>` Secrets (`type: helm.sh/release.v1`) containing double-base64 + gzipped JSON (`chart`, `config`, `manifest`). `--reuse-values` reuses the old release's computed values as the base and ignores newly added keys in the new chart's `values.yaml`, causing `nil pointer` template errors.

3. **How do `values.schema.json` and `additionalProperties: false` shift configuration errors left?**
   - *Senior Answer:* Helm v3 validates coalesced `.Values` against Draft-07 `values.schema.json` *before* Go `text/template` rendering. `additionalProperties: false` catches typos (`replicaCont`), while regex `pattern` and `minimum`/`not: {const: "latest"}` block unpinned tags or undersized quotas at `helm lint` / `helm template` time.

4. **Explain `helm.sh/hook-weight`, `helm.sh/hook-delete-policy`, and why hooks are excluded from `helm uninstall`.**
   - *Senior Answer:* Hooks run in ordered `pre-*`/`post-*` queues sorted by ascending integer `hook-weight` (`"-5"` before `"0"`). Because hooks are excluded from the release manifest tracked in `sh.helm.release.v1`, `helm uninstall` does not prune them; `before-hook-creation,hook-succeeded` plus `ttlSecondsAfterFinished` prevents `AlreadyExists` errors and orphan Jobs.

5. **How do OCI chart registries (`oci://`) solve legacy `index.yaml` scaling problems?**
   - *Senior Answer:* Legacy HTTP repositories force clients to download a monolithic `index.yaml` containing every chart version. OCI Distribution stores charts as content-addressable manifests (`helm.config.v1+json` + `helm.chart.content.v1.tar+gzip`), enabling single-chart pulls, unified registry IAM/OIDC auth, and immutable `@sha256:...` Cosign signing.

6. **Contrast `helm dependency update` vs. `helm dependency build` in CI/CD pipelines.**
   - *Senior Answer:* `update` re-resolves SemVer ranges and mutates `Chart.lock`; `build` strictly verifies and reproduces `charts/` from the committed `Chart.lock` SHA-256 digests, preventing unreviewed upstream drift in CI.

7. **Why does Kustomize use the `kyaml` `RNode` AST instead of text templating, and how does `Component` (`v1alpha1`) differ from `Kustomization`?**
   - *Senior Answer:* `kyaml` operates on parsed YAML AST nodes, preventing indentation syntax bugs and preserving valid YAML at every step. `Kustomization` is a deployable root, whereas `Component` bundles reusable resources + patches (`components:`) that overlays can opt into selectively without duplicating directories.

8. **When must you use JSON 6902 (`RFC 6902`) instead of Strategic Merge Patch in Kustomize?**
   - *Senior Answer:* CRDs (e.g., `HTTPRoute`, `Rollout`, `Certificate`) lack compiled OpenAPI `patchMergeKey` metadata in Kustomize, so SMP falls back to `RFC 7396` and replaces entire arrays. JSON 6902 targets exact array indices and escaped JSON Pointers (`~1` for `/`).

9. **Why does updating a static `ConfigMap` fail to roll a Deployment, and how does `configMapGenerator` fix both rollouts and rollbacks?**
   - *Senior Answer:* The Deployment controller only watches `spec.template`. `configMapGenerator` appends a 10-character SHA-256 content hash (`orders-config-<hash>`) and rewrites PodSpec references in the `kyaml` AST, forcing a clean `RollingUpdate` while keeping older ReplicaSets linked to their exact previous ConfigMap hash for `kubectl rollout undo`.

10. **How do you harden a third-party upstream Helm chart without forking it?**
    - *Senior Answer:* Pipe `helm template` / `helm upgrade` through `--post-renderer` (or Flux `spec.postRenderers`) invoking `kustomize build`, injecting `NetworkPolicy`, `seccompProfile`, and `resources` patches cleanly on `stdin` -> `stdout` while keeping upstream upgrades frictionless.

---

## 2. Competency Assessment Rubric

| Dimension | Developing | Production-Ready (Senior) | Staff / Principal |
| :--- | :--- | :--- | :--- |
| **Helm Internals** | Uses `helm install` with `-f`; unaware of 3-way merge or release Secrets | Enforces `values.schema.json`, `--atomic`, `--history-max 10`, and OCI digest signing | Designs `helm` + SSA migration strategies and `etcd` payload governance |
| **Kustomize AST** | Copies `base/` files per environment; uses deprecated `bases:` / `commonLabels:` | Uses `kyaml` `Component`s, `labels` (`includeSelectors: false`), JSON 6902 for CRDs, and `immutable: true` generators | Builds multi-cluster DRY promotion pipelines with `kubeconform` + `trivy` + `checkov` gates |
| **Incident Triage** | Deletes `sh.helm.release.v1` Secrets blindly when stuck | Diagnoses `pending-upgrade` via `helm history`, decodes gzipped release JSON read-only, and recovers cleanly | Automates drift/bloat detection and zero-downtime rollback playbooks |

---

## 3. Official References

- **Helm v3 Documentation (Architecture, Hooks, Schemas, OCI):** [https://helm.sh/docs/](https://helm.sh/docs/)
- **Kubernetes SIG CLI — Kustomize Reference (`v5.5+`):** [https://kubectl.docs.kubernetes.io/references/kustomize/](https://kubectl.docs.kubernetes.io/references/kustomize/)
- **OCI Distribution Specification:** [https://opencontainers.org/](https://opencontainers.org/)
- **Sigstore Cosign Documentation:** [https://docs.sigstore.dev/](https://docs.sigstore.dev/)
- **Kubeconform OpenAPI Validator:** [https://github.com/yannh/kubeconform](https://github.com/yannh/kubeconform)
- **JSON Schema Draft-07 Specification:** [https://json-schema.org/draft-07/schema](https://json-schema.org/draft-07/schema)
