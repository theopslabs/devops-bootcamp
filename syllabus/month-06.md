# Month 6 Engineering Handbook: Configuration Engines (Helm v3 & Kustomize Internals)

- **Target Stack:** Helm `v3.16+` (OCI registries, Go `text/template`, `values.schema.json`), Kustomize `v5.5+` (`kyaml` AST, `configMapGenerator`), `kubeconform`, `checkov`, `trivy`
- **Mandatory Deliverable:** [Guide 006: Chart & Overlay Packaging Guide](../docs/guides/006-chart-and-overlay-packaging-guide.md)
- **Version Matrix:** [Technology Stack & Version-Lock Specifications](../docs/reference/tech-stack-specs.md)

---

## Volume 6 Chapter Map (15-Chapter Deep-Dive Book — Target `90,000+` Words)

| Chapter | Title | Focus Area | Status |
| :--- | :--- | :--- | :--- |
| **01** | [Configuration Management First Principles](month-06/chapter-01-configuration-management-first-principles.md) | Config entropy, templating vs. patching, DRY promotion | Available |
| **02** | [Helm v3 Architecture & Go `text/template` Engine](month-06/chapter-02-helm-v3-architecture-and-go-templating.md) | Client-only architecture, AST parsing, Sprig, `_helpers.tpl` | Available |
| **03** | [Helm 3-Way Strategic Merge & Release Secret Storage](month-06/chapter-03-helm-3way-merge-and-release-secrets.md) | 3-way merge vs. SSA, `sh.helm.release.v1`, rollbacks | Available |
| **04** | [Values Hierarchy & `values.schema.json` Validation](month-06/chapter-04-values-hierarchy-and-json-schema.md) | `values.yaml` precedence & `values.schema.json` Draft-07 | Available |
| **05** | [Helm Hooks, Lifecycle Weights & `helm test`](month-06/chapter-05-helm-hooks-tests-and-lifecycle.md) | Hook weights, delete policies, `helm test` | Available |
| **06** | [OCI Chart Registries, Supply-Chain Provenance & Signing](month-06/chapter-06-oci-chart-registries-and-provenance.md) | OCI media types, `helm push`, Cosign chart signing | Available |
| **07** | [Kustomize `kyaml` AST Pipeline & Components](month-06/chapter-07-kustomize-kyaml-ast-pipeline.md) | `kyaml` RNode AST pipeline, `resources` vs. `components` | Available |
| **08** | [Kustomize Bases, Overlays & Patch Mechanics](month-06/chapter-08-kustomize-bases-overlays-and-patches.md) | Strategic Merge vs. JSON 6902, `images` transformers | Available |
| **09** | [`configMapGenerator`, `secretGenerator` & SHA-256 Rollout Hashing](month-06/chapter-09-configmap-secret-hash-generators.md) | SHA-256 suffix hashing & rolling update triggers | Available |
| **10** | [Helm + Kustomize `--post-renderer` Composition](month-06/chapter-10-helm-kustomize-post-rendering.md) | `--post-renderer` stdin/stdout pipeline | Available |
| **11** | [Multi-Environment Promotion & CI Validation Gates](month-06/chapter-11-multi-env-promotion-and-ci-validation.md) | `helm lint`, `kubeconform`, `checkov`, `trivy` gates | Available |
| **12** | [Production Failure Modes & Forensics](month-06/chapter-12-production-failure-modes-and-forensics.md) | Stuck release locks, `etcd` bloat, silent patch misses | Available |
| **13** | [Hands-On Labs (Helm v3, Kustomize Overlays & `--post-renderer`)](month-06/chapter-13-hands-on-labs-helm-and-kustomize.md) | Labs 1–3 (Helm chart, Kustomize overlays, Post-Renderer) | Available |
| **14** | [Lab 4 Capstone & Broken Packaging Triage Drills](month-06/chapter-14-capstone-packaging-and-broken-drills.md) | Lab 4 Capstone & Broken Packaging Triage | Available |
| **15** | [Interview Question Bank, Rubric & Official References](month-06/chapter-15-interview-bank-rubric-and-references.md) | 10 System Design Questions, Rubric & Official References | Available |
