# Guide 006: Chart & Overlay Packaging Guide (Helm v3 & Kustomize)

- **Corresponding Handbook:** [Month 6 — Configuration Engines: Helm v3 & Kustomize Internals](../../syllabus/month-06.md)
- **Author:** `<!-- TODO: Student Name / GitHub Handle -->`
- **Application / Package:** `<!-- TODO: e.g., orders-api -->`
- **Helm Chart Version / AppVersion:** `<!-- TODO: e.g., 1.2.0 / 1.4.2 -->`

> **Docs-First Gate:** Complete every `<!-- TODO -->` section in this packaging guide **before** authoring or modifying Helm charts (`Chart.yaml`, `templates/`, `values.schema.json`) or Kustomize overlays (`kustomization.yaml`).

---

## 1. Configuration Architecture: Templating vs. Patching

```mermaid
flowchart LR
  H["Helm v3 Chart (Go text/template + values.schema.json)"] -->|"helm template"| K["Kustomize Post-Renderer (kyaml AST + Strategic Merge)"]
  K -->|"Injects PDB, NetPol, Env Overlays"| OUT["Deterministic Kubernetes v1.36+ YAML"]
```

- **Helm v3 vs. Kustomize Boundary:** `<!-- TODO: Explain which layers are parameterized via Helm Go templates vs. patched via Kustomize overlays or --post-renderer. -->`
- **Release Lifecycle Hooks:** `<!-- TODO: Document pre-upgrade / post-install / helm test hooks and hook-delete-policy rationale. -->`

## 2. `values.schema.json` Draft-07 Security Contract

| JSON Path | Type | Constraint / Regex | Security Guardrail Enforced |
| :--- | :--- | :--- | :--- |
| `image.repository` | `string` | `minLength: 1` | Prevents ambiguous default registry lookups |
| `image.tag` | `string` | `^(?!latest$).+` | Blocks `:latest` mutable tags at `helm lint`/`install` time |
| `securityContext.runAsNonRoot` | `boolean` | `const: true` | Guarantees non-root container execution |
| `resources.limits.memory` | `string` | `^[0-9]+(Mi|Gi)$` | Prevents `BestEffort` unbounded memory OOMs |

## 3. Multi-Environment Promotion Matrix (`dev` / `staging` / `prod`)

| Setting | `dev` | `staging` | `prod` | Mechanism (`values` / Kustomize Patch) |
| :--- | :--- | :--- | :--- | :--- |
| Replica Count | `1` | `2` | `3+` (HPA enabled) | `<!-- TODO -->` |
| CPU / Memory (`Guaranteed`) | `100m / 128Mi` | `250m / 256Mi` | `500m / 512Mi` | `<!-- TODO -->` |
| `PodDisruptionBudget` | Disabled | `minAvailable: 1` | `minAvailable: 2` | `<!-- TODO -->` |
| `configMapGenerator` Hash | Enabled | Enabled | Enabled | SHA-256 suffix triggers rolling update |

## 4. Verification Evidence

| Check | Command | Expected Output | Observed Result |
| :--- | :--- | :--- | :--- |
| Helm Lint + Schema | `helm lint charts/<app> -f values-prod.yaml` | `0 chart(s) failed` | `<!-- TODO -->` |
| Kustomize Build | `kubectl kustomize overlays/prod` | Valid YAML + hashed ConfigMap | `<!-- TODO -->` |
| Post-Renderer Output | `helm template ... --post-renderer ./post-render.sh` | Includes org PDB & security patches | `<!-- TODO -->` |
| Policy & Config Scan | `checkov` & `trivy config` on rendered YAML | Zero `HIGH`/`CRITICAL` violations | `<!-- TODO -->` |

## 5. Acceptance Rubric Checklist

- [ ] `values.schema.json` rejects `:latest` tags and `runAsNonRoot: false`.
- [ ] Kustomize overlays use `configMapGenerator` / `secretGenerator` with hash suffixes (no `disableNameSuffixHash: true` without justification).
- [ ] Rendered manifests enforce non-root UID, `requests`/`limits`, `readinessProbe`, and `livenessProbe`.
