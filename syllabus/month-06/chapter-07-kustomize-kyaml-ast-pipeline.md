# Month 6 — Chapter 7: Kustomize `kyaml` AST Pipeline & Components

- **Parent Volume:** [Month 6 Handbook Index](../month-06.md)
- **Mandatory Deliverable:** [Guide 006: Chart & Overlay Packaging Guide](../../docs/guides/006-chart-and-overlay-packaging-guide.md)

---

## 1. Learning Objectives

By the end of this chapter, you will be able to:

1. **Trace the Kustomize `kyaml` `RNode` AST Pipeline:** Explain how Kustomize v5.5+ parses YAML into structured `RNode` Abstract Syntax Trees (`sigs.k8s.io/kustomize/kyaml`), preserving comments, key ordering, and schema-aware paths without fragile string templating.
2. **Map the Deterministic Kustomize Execution Order:** Predict the exact sequence across Resource Loading, Generators, Transformers, Patches, and Validators.
3. **Choose Between `resources`, `bases` (Deprecated), and `Component` (`v1alpha1`):** Compose reusable cross-cutting capabilities (e.g., Prometheus scraping, OpenTelemetry sidecars, ExternalSecrets) without duplicating overlay boilerplate.
4. **Prevent `commonLabels` Selector Mutation Outages:** Contrast legacy `commonLabels` against `labels` (`includeSelectors: false`) so `spec.selector.matchLabels` on existing Deployments is never broken.

---

## 2. Core Concepts & Internal Mechanics

### 2.1 Why `kyaml` `RNode` AST Beats String Templating

Unlike Helm's Go `text/template` (which manipulates raw UTF-8 text and can emit invalid YAML if indentation slips), Kustomize parses every input manifest into a typed **YAML Abstract Syntax Tree (`kyaml.RNode`)** before applying transformations:

```mermaid
flowchart LR
  IN["1. Load resources & components (Validates YAML -> kyaml RNode AST)"] --> GEN["2. Execute Generators (configMapGenerator / secretGenerator)"]
  GEN --> TRANS["3. Apply Built-in Transformers (namespace, namePrefix, labels, images)"]
  TRANS --> PATCH["4. Apply Patches (patches: Strategic Merge / JSON 6902)"]
  PATCH --> HASH["5. Compute SHA-256 Suffixes & Rewrite PodSpec References"]
  HASH --> OUT["6. Emit Deterministic Kubernetes YAML Stream"]
```

Why this architecture matters in production:
- **Always Valid YAML:** Every transformation operates on parsed AST nodes, making indentation-induced syntax errors impossible.
- **No Unbounded Parameter Explosion:** Base manifests remain valid, `kubectl apply`-able Kubernetes YAML at all times—there are no `{{ .Values.* }}` placeholders to reverse-engineer.
- **Security Sandbox by Default:** `kustomize build` blocks reading files outside the Kustomization root directory (`--load-restrictor=LoadRestrictionsRootOnly`) to prevent path-traversal leaks (`../../etc/passwd`) in multi-tenant GitOps controllers like Argo CD and Flux.

### 2.2 `Kustomization` (`v1beta1`) vs. `Component` (`v1alpha1`)

In older Kustomize versions, sharing an optional feature (like adding an OpenTelemetry Collector sidecar + RBAC + ServiceMonitor) across *only* `staging` and `prod` (not `dev`) forced awkward directory trees.

- **`kind: Kustomization` (`kustomize.config.k8s.io/v1beta1`):** Represents a **complete, deployable** set of Kubernetes manifests. Every resource listed in `resources:` is emitted as output.
- **`kind: Component` (`kustomize.config.k8s.io/v1alpha1`):** Represents an **injectable capability bundle** containing both new `resources` *and* `patches`/`configMapGenerator` mutations targeting workloads in the consuming overlay. Components are imported via `components:` rather than `resources:`.

### 2.3 Legacy Traps Removed or Deprecated in Kustomize v5+

| Legacy Field | Status in v5.5+ | Replacement & Rationale |
| :--- | :--- | :--- |
| `bases:` | **Deprecated / Removed** | Merge into `resources:` (Kustomize treats any directory containing `kustomization.yaml` as a sub-kustomization automatically) |
| `patchesStrategicMerge:` / `patchesJson6902:` | **Deprecated** | Unified under `patches:` (auto-detects Strategic Merge vs. JSON 6902 by presence of `op:`/`path:` or `patch:` string) |
| `commonLabels:` | **Discouraged** | Mutates **immutable** `spec.selector.matchLabels` on Deployments/StatefulSets; use `labels: [{pairs: ..., includeSelectors: false}]` instead |

---

## 3. Annotated Production Examples

### 3.1 Reusable `Component` (`components/otel-sidecar/kustomization.yaml`)

```yaml
# components/otel-sidecar/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1alpha1
kind: Component  # Injectable into overlays via components:, never deployed standalone

patches:
  # Inject bounded, non-root OpenTelemetry sidecar into any Deployment labeled app.kubernetes.io/part-of=orders
  - target:
      group: apps
      version: v1
      kind: Deployment
    patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: not-used  # Ignored when target: selector is provided
      spec:
        template:
          spec:
            containers:
              - name: otel-agent
                image: ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector-k8s@sha256:7d9e8a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f
                imagePullPolicy: IfNotPresent
                securityContext:
                  runAsNonRoot: true
                  runAsUser: 65532
                  allowPrivilegeEscalation: false
                  readOnlyRootFilesystem: true
                  capabilities:
                    drop: ["ALL"]
                resources:
                  requests:
                    cpu: 50m
                    memory: 64Mi
                  limits:
                    cpu: 200m
                    memory: 128Mi
```

### 3.2 Production Overlay Consuming Base + Component (`overlays/prod/kustomization.yaml`)

```yaml
# overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: orders-prod  # Applied cleanly to all namespaced resources in the AST

resources:
  - ../../base          # Replaces deprecated bases: field

components:
  - ../../components/otel-sidecar  # Injects OTel sidecar ONLY into overlays that opt in

labels:
  - pairs:
      environment: production
      app.kubernetes.io/managed-by: kustomize
    includeSelectors: false  # CRITICAL: Never mutate immutable Deployment spec.selector.matchLabels
    includeTemplates: true   # Propagates metadata.labels to Pod templates safely
```

---

## 4. Production Failure Modes & Troubleshooting

### Failure Mode 1: `LoadRestrictionsRootOnly` Blocks Shared Sibling File
- **Symptom:** `kustomize build overlays/prod` fails with `security; file '/repo/shared/config.env' is not in or below '/repo/overlays/prod'`.
- **Root Cause:** An overlay's `configMapGenerator` or `resources:` referenced a raw file (`../../shared/config.env`) outside its own root directory instead of referencing a Kustomization directory (`../../base`).
- **Fix:** Package shared files inside a base `Kustomization` or `Component` directory and import the directory via `resources:` or `components:` (never disable `--load-restrictor` in GitOps controllers).

### Failure Mode 2: `spec.selector: field is immutable` During Overlay Upgrade
- **Symptom:** `kubectl apply` rejects a Deployment update after adding `commonLabels: {release: v2}` to `kustomization.yaml`.
- **Fix:** Replace `commonLabels:` with `labels:` and set `includeSelectors: false` so Kubernetes `spec.selector.matchLabels` remains untouched.

---

## 5. Summary & Key Takeaways

- Kustomize transforms valid Kubernetes YAML through a typed `kyaml` `RNode` AST pipeline (`Load -> Generate -> Transform -> Patch -> Hash`), eliminating template-whitespace bugs.
- Use `kind: Component` (`v1alpha1`) for optional cross-cutting capabilities and `labels:` (`includeSelectors: false`) instead of `commonLabels:`.
