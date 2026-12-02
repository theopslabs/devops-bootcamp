# Month 6 — Chapter 4: Values Hierarchy & `values.schema.json` Validation

- **Parent Volume:** [Month 6 Handbook Index](../month-06.md)
- **Mandatory Deliverable:** [Guide 006: Chart & Overlay Packaging Guide](../../docs/guides/006-chart-and-overlay-packaging-guide.md)

---

## 1. Learning Objectives

By the end of this chapter, you will be able to:

1. **Trace Helm's Exact Values Precedence Order:** Predict the deterministic outcome when defaults in `values.yaml`, parent-chart overrides, multiple `-f` files, `--set` flags, and `--reuse-values` / `--reset-values` collide.
2. **Design Fail-Fast `values.schema.json` (JSON Schema Draft-07) Contracts:** Enforce `required` fields, `additionalProperties: false`, regex `pattern` constraints, numeric bounds, and `oneOf`/`allOf` cross-field invariants *before* Go `text/template` rendering begins.
3. **Avoid `--reuse-values` Footguns & Subchart Scope Leaks:** Explain why `--reuse-values` breaks chart upgrades when new default keys are added, and how `global` vs. subchart-scoped keys propagate through `.Values`.
4. **Securely Handle Secrets in Values Pipelines:** Prevent plaintext credentials from leaking into `sh.helm.release.v1` Secrets by integrating External Secrets Operator (`ExternalSecret`) or `helm-secrets` with KMS-backed encryption.

---

## 2. Core Concepts & Internal Mechanics

### 2.1 The Deterministic Values Merge Hierarchy

Helm merges values using a deep-merge algorithm (`coalesce.go` inside `helm.sh/helm/v3/pkg/chartutil`), where **maps are merged recursively** and **lists (arrays) are replaced wholesale** (never element-merged).

```mermaid
flowchart LR
  A["1. Subchart values.yaml (Lowest)"] --> B["2. Parent Chart values.yaml (under subchart key)"]
  B --> C["3. -f file1.yaml (Leftmost)"]
  C --> D["4. -f fileN.yaml (Rightmost overrides Leftmost)"]
  D --> E["5. --set / --set-string / --set-json (Highest)"]
```

#### Precedence Rules You Must Memorize
1. **Chart `values.yaml` (Base):** Provides safe, minimal defaults. Never put environment-specific hostnames or secrets here.
2. **Parent Chart Overrides:** When Chart A depends on Subchart B (`alias: redis`), keys under `redis:` in Chart A's `values.yaml` override Subchart B's `values.yaml`. Keys under `global:` in Chart A are injected into **both** Chart A and every subchart under `.Values.global`.
3. **Multiple `-f` (`--values`) Flags:** Evaluated left-to-right; `--values base.yaml --values prod.yaml` lets `prod.yaml` win on colliding keys.
4. **CLI `--set` Flags:** Always beat `-f` files. Use `--set-string` for numeric-looking strings (e.g., git SHAs like `012345` or build numbers) so YAML type inference does not turn them into octal integers or scientific-notation floats (`1e+06`).
5. **List Replacement Trap:** If `values.yaml` defines `tolerations: [A, B]` and `prod.yaml` defines `tolerations: [C]`, the final result is `[C]`, **not** `[A, B, C]`. To delete a key inherited from a lower-precedence file, explicitly set it to `null` in the higher-precedence file (`key: null`).

### 2.2 `--reuse-values` vs. `--reset-values` vs. Clean `-f` State

During `helm upgrade`, engineers frequently misuse `--reuse-values` to avoid passing `-f prod.yaml` again. That creates a hidden state hazard:

| Flag | Behavior on `helm upgrade` | Production Risk |
| :--- | :--- | :--- |
| **Default (neither flag)** | Discards previous release overrides; merges **new chart `values.yaml`** + current `-f`/`--set` | **Safe & Declarative** (matches GitOps state) |
| **`--reuse-values`** | Takes **old release's computed values** as the base and ignores newly added keys in the new chart's `values.yaml` | **High Risk:** New chart templates referencing new `.Values.newFeature.enabled` fail with `nil pointer evaluating interface {}` |
| **`--reset-values`** | Explicitly clears old release overrides and uses only the new chart's `values.yaml` + current `-f`/`--set` | **Safe** (equivalent to default when no prior state should persist) |
| **`--reset-then-reuse-values`** | Applies new chart's `values.yaml` *first*, then merges previous user overrides on top | **Safer than `--reuse-values`**, though explicit Git-tracked `-f` files remain superior |

### 2.3 `values.schema.json` (JSON Schema Draft-07) Internals

When a file named `values.schema.json` exists at the root of a chart, Helm **automatically validates** the coalesced `.Values` object against it during `helm install`, `helm upgrade`, `helm template`, and `helm lint`—**before** executing a single Go template.

Why this matters:
- **Without `values.schema.json`:** A typo like `replicaCont: 3` silently falls back to the chart default (`1`), or fails deep inside a template with an opaque `nil pointer` error.
- **With `values.schema.json`:** Setting `"additionalProperties": false` rejects `replicaCont` immediately with a crisp schema path error (`- (root): Additional property replicaCont is not allowed`).

#### Key Draft-07 Keywords for Production Charts
- `"$schema": "https://json-schema.org/draft-07/schema#"`: Locks Draft-07 semantics (Helm v3 uses `xeipuuv/gojsonschema`, which targets Draft-07; Draft 2020-12 keywords like `$defs` or `unevaluatedProperties` are **not** universally supported).
- `"required": ["image", "resources"]`: Guarantees critical production blocks cannot be omitted.
- `"additionalProperties": false`: Catches misspelled keys at lint/template time (remember to include `"global": { "type": "object" }` if parent charts pass `global` keys).
- `"pattern"`: Validates image digests (`^sha256:[a-f0-9]{64}$`), DNS-1123 names, or Kubernetes quantity strings (`^[0-9]+(m|Mi|Gi)$`).
- `"minimum"` / `"maximum"`: Prevents `replicaCount: 0` in production or unbounded `1000` replica typos.

---

## 3. Annotated Production Examples

### 3.1 Strict `values.schema.json` (Draft-07) Enforcing Zero-Trust & Version Lock

```json
{
  "$schema": "https://json-schema.org/draft-07/schema#",
  "title": "Orders API Helm Chart Values Schema",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "replicaCount",
    "image",
    "resources",
    "serviceAccount"
  ],
  "properties": {
    "global": {
      "type": "object",
      "description": "Allows parent charts to inject global.* keys without tripping additionalProperties"
    },
    "replicaCount": {
      "type": "integer",
      "minimum": 2,
      "maximum": 100,
      "description": "Minimum 2 replicas for PodDisruptionBudget & multi-AZ availability"
    },
    "image": {
      "type": "object",
      "additionalProperties": false,
      "required": ["repository", "tag", "digest", "pullPolicy"],
      "properties": {
        "repository": {
          "type": "string",
          "pattern": "^[a-z0-9.-]+/[a-z0-9._/-]+$"
        },
        "tag": {
          "type": "string",
          "not": { "const": "latest" },
          "pattern": "^v[0-9]+\\.[0-9]+\\.[0-9]+(-[a-z0-9.-]+)?$"
        },
        "digest": {
          "type": "string",
          "pattern": "^sha256:[a-f0-9]{64}$"
        },
        "pullPolicy": {
          "type": "string",
          "enum": ["IfNotPresent", "Always"]
        }
      }
    },
    "serviceAccount": {
      "type": "object",
      "additionalProperties": false,
      "required": ["create", "automountServiceAccountToken"],
      "properties": {
        "create": { "type": "boolean" },
        "name": { "type": "string" },
        "automountServiceAccountToken": {
          "type": "boolean",
          "const": false
        }
      }
    },
    "resources": {
      "type": "object",
      "additionalProperties": false,
      "required": ["requests", "limits"],
      "properties": {
        "requests": {
          "type": "object",
          "additionalProperties": false,
          "required": ["cpu", "memory"],
          "properties": {
            "cpu": { "type": "string", "pattern": "^[0-9]+m?$" },
            "memory": { "type": "string", "pattern": "^[0-9]+(Mi|Gi)$" }
          }
        },
        "limits": {
          "type": "object",
          "additionalProperties": false,
          "required": ["cpu", "memory"],
          "properties": {
            "cpu": { "type": "string", "pattern": "^[0-9]+m?$" },
            "memory": { "type": "string", "pattern": "^[0-9]+(Mi|Gi)$" }
          }
        }
      }
    }
  }
}
```

### 3.2 Environment Promotion Values Files (`values.yaml` vs. `values-prod.yaml`)

```yaml
# values.yaml — Safe baseline defaults (digest-pinned, non-root, bounded resources)
replicaCount: 2  # Minimum 2 for multi-AZ PDB compliance

image:
  repository: ghcr.io/acme-platform/orders-api  # Explicit OCI registry (no implicit Docker Hub)
  tag: v2.4.1  # Immutable SemVer tag (never :latest)
  digest: sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08  # Immutable SHA-256 digest
  pullPolicy: IfNotPresent  # Safe because image is digest-pinned

serviceAccount:
  create: true
  name: orders-api-sa
  automountServiceAccountToken: false  # Zero-Trust: disable K8s API token mount unless needed

resources:
  requests:
    cpu: 250m
    memory: 256Mi
  limits:
    cpu: 500m
    memory: 512Mi
```

```yaml
# values-prod.yaml — Overlaid via: helm upgrade --install orders-api ./chart -f values.yaml -f values-prod.yaml
replicaCount: 6  # Overrides base 2; maps merge, scalar overwrites

resources:
  requests:
    cpu: 500m     # Deep-merged: overrides requests.cpu while keeping limits intact if omitted
    memory: 512Mi
  limits:
    cpu: 1000m
    memory: 1Gi
```

---

## 4. Production Failure Modes & Troubleshooting

### Failure Mode 1: Secret Leakage Inside `sh.helm.release.v1`
- **Symptom:** Security audit flags plaintext database passwords inside `kubectl get secret sh.helm.release.v1.orders-api.v4 -o jsonpath='{.data.release}' | base64 -d | base64 -d | gunzip`.
- **Root Cause:** Passing `--set db.password=supersecret` or committing encrypted-at-rest-only-in-Git values files means Helm stores the decrypted `.Values` (`config` field) inside the release Secret in `etcd`. Anyone with `get secrets` RBAC in that namespace can read it.
- **Fix:** Never pass secret values through Helm `.Values`. Render an `ExternalSecret` (External Secrets Operator) referencing a secret key path in AWS Secrets Manager / Vault, and mount the resulting Kubernetes `Secret` via `envFrom` or `volumeMounts`.

### Failure Mode 2: `--set` Comma & Type-Coercion Corruption
- **Symptom:** `helm upgrade orders-api ./chart --set app.buildId=00421 --set annotations.hosts=a,b` turns `buildId` into `273` (octal) or fails parsing `a,b` as a list.
- **Fix:** Use `--set-string app.buildId=00421` and escape commas (`\,`) or prefer `--set-json` / explicit `-f` YAML files in CI pipelines.

---

## 5. Summary & Key Takeaways

- Helm deep-merges maps across `subchart values.yaml` < `parent values.yaml` < `-f` (left-to-right) < `--set`, while **lists are replaced entirely**.
- Avoid `--reuse-values` in automated upgrades because it hides new chart defaults and causes `nil pointer` errors; maintain declarative `-f` files in Git instead.
- `values.schema.json` (Draft-07) shifts configuration errors left—catching missing `resources`, `:latest` tags, and misspelled keys before template rendering.
