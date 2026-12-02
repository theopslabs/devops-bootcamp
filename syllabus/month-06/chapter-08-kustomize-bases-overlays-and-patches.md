# Month 6 — Chapter 8: Kustomize Bases, Overlays & Patch Mechanics

- **Parent Volume:** [Month 6 Handbook Index](../month-06.md)
- **Mandatory Deliverable:** [Guide 006: Chart & Overlay Packaging Guide](../../docs/guides/006-chart-and-overlay-packaging-guide.md)

---

## 1. Learning Objectives

By the end of this chapter, you will be able to:

1. **Architect Clean Base-and-Overlay Topologies:** Structure `base/` + `overlays/{dev,staging,prod}` repositories so shared invariants live once and environment diffs stay minimal and auditable.
2. **Choose Strategic Merge Patch (SMP) vs. JSON 6902 (`RFC 6902`):** Explain how Kustomize uses Kubernetes OpenAPI `x-kubernetes-patch-merge-key` (`name`, `mountPath`, `containerPort`) for SMP, and when CRDs or positional array edits require JSON 6902.
3. **Apply `$patch: delete` / `$patch: replace` & JSON Pointer Escaping:** Remove containers, volumes, or annotation keys (`~1` for `/`, `~0` for `~`) deterministically without silent no-ops.
4. **Use `images:`, `replicas:`, and `replacements:` Transformers:** Pin immutable `@sha256:...` digests and propagate cross-resource fields cleanly without deprecated `vars:`.

---

## 2. Core Concepts & Internal Mechanics

### 2.1 Strategic Merge Patch (SMP) Internals

When Kustomize applies a Strategic Merge Patch to a built-in Kubernetes resource (`Deployment`, `Service`, `Ingress`), it consults the compiled Kubernetes OpenAPI schema:
- **Map Fields:** Merged recursively by key.
- **Associative Lists (with `patchMergeKey`):** Lists like `spec.template.spec.containers` (key: `name`), `env` (key: `name`), and `volumeMounts` (key: `mountPath`) are merged **by key**, not by array index! You can patch `containers[name=api]` without repeating sidecar containers.
- **Deletion & Replacement Directives:**
  - `$patch: delete` inside a list item (e.g., `- name: debug-sidecar` + `$patch: delete`) removes that named element.
  - `$patch: replace` replaces an entire list or map wholesale instead of merging.
- **Limitation on CRDs:** Custom Resource Definitions (`Certificate`, `Application`, `Rollout`) lack compiled Go Strategic Merge schemas in Kustomize. SMP falls back to naive JSON Merge Patch (`RFC 7396`), which **overwrites entire arrays**! Always use **JSON 6902** when patching arrays inside CRDs.

### 2.2 JSON 6902 (`RFC 6902`) & JSON Pointer Escaping

A JSON 6902 patch is an array of atomic operations (`add`, `remove`, `replace`, `test`) targeting exact JSON Pointers:
- **Positional Arrays:** `/spec/template/spec/containers/0/resources/limits/memory` targets index `0` directly.
- **Escaping Special Characters:** In JSON Pointer (`RFC 6901`), `/` is escaped as `~1` and `~` is escaped as `~0`. For example, patching annotation `alb.ingress.kubernetes.io/scheme` uses path `/metadata/annotations/alb.ingress.kubernetes.io~1scheme`.
- **`op: test` Guard:** Adding a `test` operation before `replace` aborts `kustomize build` if the base value changed unexpectedly, preventing silent drift.

### 2.3 Built-In Transformers (`images:`, `replicas:`, `replacements:`)

```mermaid
flowchart LR
  BASE["Base Manifests (api:placeholder)"] --> IMG["images: Transformer (Pins @sha256:digest)"]
  IMG --> REP["replicas: Transformer (prod = 6)"]
  REP --> REPL["replacements: Transformer (Copies Service host/port into ConfigMap)"]
```

- **`images:`:** Rewrites `image:` fields across all PodSpecs without writing verbose YAML patches—ideal for CI/CD bots (`kustomize edit set image ghcr.io/acme/orders-api=ghcr.io/acme/orders-api@sha256:...`).
- **`replacements:`:** Replaces deprecated `vars:` by copying a field from any `source` resource (`ConfigMap`, `Service`, `Ingress`) into one or more `targets` using structured YAML paths.

---

## 3. Annotated Production Examples

### 3.1 Unified `patches:` (SMP + JSON 6902) & `images:` Digest Pinning

```yaml
# overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

# Pin immutable production image digest without editing base/deployment.yaml
images:
  - name: ghcr.io/acme-platform/orders-api
    newName: ghcr.io/acme-platform/orders-api
    digest: sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08

# Scale production Deployment cleanly
replicas:
  - name: orders-api
    count: 6

patches:
  # 1. Strategic Merge Patch: merge container resources by container name ("api")
  - target:
      group: apps
      version: v1
      kind: Deployment
      name: orders-api
    patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: orders-api
      spec:
        template:
          spec:
            containers:
              - name: api
                resources:
                  requests:
                    cpu: 500m
                    memory: 512Mi
                  limits:
                    cpu: 1000m
                    memory: 1Gi

  # 2. JSON 6902 Patch: escape "/" as "~1" in Ingress annotation & guard with op: test
  - target:
      group: networking.k8s.io
      version: v1
      kind: Ingress
      name: orders-api
    patch: |-
      - op: test
        path: /spec/rules/0/host
        value: orders.staging.internal
      - op: replace
        path: /spec/rules/0/host
        value: orders.prod.acme.io
      - op: add
        path: /metadata/annotations/cert-manager.io~1cluster-issuer
        value: letsencrypt-prod
```

---

## 4. Production Failure Modes & Troubleshooting

### Failure Mode 1: Strategic Merge Patch Silently Drops Sibling Items in a CRD Array
- **Symptom:** Patching a single `source` entry on an Istio `VirtualService` or Argo Rollout wipes out all other `http` routes defined in `base/`.
- **Root Cause:** CRDs lack OpenAPI `patchMergeKey` metadata in Kustomize, so SMP falls back to `RFC 7396` full-array replacement.
- **Fix:** Switch the CRD patch to **JSON 6902** (`- op: replace`, `path: /spec/http/0/route/0/weight`).

### Failure Mode 2: Patch Target Matches Zero Resources Silently
- **Symptom:** `kustomize build` succeeds (`exit 0`), but the production memory limit stays at the `128Mi` base value.
- **Root Cause:** Mismatch in `target.name` or `metadata.name` (e.g., `namePrefix: prod-` was applied, or a typo in `target.kind`).
- **Fix:** Always run `kustomize build overlays/prod | diff -u <(kustomize build base) -` in CI PR checks to visually verify every intended overlay diff actually landed.

---

## 5. Summary & Key Takeaways

- Strategic Merge Patch merges built-in K8s lists by OpenAPI `patchMergeKey` (`name`, `mountPath`), whereas CRDs and positional edits require JSON 6902 (`~1` for `/`).
- Use `images:` for digest pinning and `replicas:` / `replacements:` for clean, declarative overlay transforms.
