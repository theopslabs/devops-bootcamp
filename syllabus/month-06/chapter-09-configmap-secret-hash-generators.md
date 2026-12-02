# Month 6 — Chapter 9: `configMapGenerator`, `secretGenerator` & SHA-256 Rollout Hashing

- **Parent Volume:** [Month 6 Handbook Index](../month-06.md)
- **Mandatory Deliverable:** [Guide 006: Chart & Overlay Packaging Guide](../../docs/guides/006-chart-and-overlay-packaging-guide.md)

---

## 1. Learning Objectives

By the end of this chapter, you will be able to:

1. **Explain Why Static `ConfigMap` Edits Cause Stale-Config Drift:** Understand why `Deployment` controllers ignore `ConfigMap` mutations and why Kustomize's SHA-256 suffix hashing guarantees deterministic `RollingUpdate` triggers.
2. **Trace Automatic `kyaml` Reference Rewriting:** Follow how Kustomize rewrites `envFrom`, `valueFrom.configMapKeyRef`, `volumes[].configMap.name`, and `secretRef` across every workload in the build graph.
3. **Configure `behavior: create | merge | replace` & `generatorOptions`:** Override specific keys cleanly in overlays, mark generated resources `immutable: true` to cut `kube-apiserver` watch overhead, and understand when `disableNameSuffixHash: true` is required.
4. **Enforce Zero-Trust Secret Hygiene:** Keep plaintext credentials out of Git while leveraging `ExternalSecret` or SOPS-encrypted generators.

---

## 2. Core Concepts & Internal Mechanics

### 2.1 The Kubernetes Stale-Config Problem & Content-Addressed Hashing

In vanilla Kubernetes, if you update a static `ConfigMap` named `orders-config` in place:
- The `Deployment` controller **does not** trigger a rolling restart because `spec.template` did not change.
- Even worse, **existing Pods** see mutated volume files asynchronously (after up to 60–90 seconds of kubelet sync delay) while `env`/`envFrom` values remain frozen until Pod death—and `kubectl rollout undo` cannot restore the old configuration!

Kustomize's `configMapGenerator` solves both problems by making configuration **content-addressed**:

```mermaid
flowchart LR
  IN["configMapGenerator (app.properties + LOG_LEVEL=info)"] --> HASH["Compute SHA-256 Suffix -> orders-config-8d4f2k9m7c"]
  HASH --> REWRITE["Rewrite Deployment envFrom / volumeMounts to orders-config-8d4f2k9m7c"]
  REWRITE --> ROLL["Deployment spec.template Hash Changes -> Safe RollingUpdate + Instant Rollback"]
```

#### Why This Pattern Scales
1. **Zero-Downtime Rollouts:** New Pods mount `orders-config-8d4f2k9m7c` while terminating Pods keep reading the previous `orders-config-3a1b9e4c2d`.
2. **Instant Rollback Fidelity:** `kubectl rollout undo deployment/orders-api` reverts `spec.template` back to the old ReplicaSet, which still points to `orders-config-3a1b9e4c2d`.
3. **`immutable: true` Optimization:** Setting `generatorOptions: { immutable: true }` tells `kube-apiserver` the ConfigMap will never change, eliminating thousands of etcd/apiserver watch connections on large clusters.

### 2.2 `behavior: create | merge | replace` & `generatorOptions`

When a `base/` defines a `configMapGenerator` named `orders-config`, an overlay can customize it without copying every key:
- **`behavior: create` (default):** Creates a new `ConfigMap`; fails if one with the same logical name already exists in the `Kustomization` scope.
- **`behavior: merge`:** Merges new `literals`/`files`/`envs` into the base generator's map (overlay keys win on collision) and recomputes a single combined SHA-256 suffix.
- **`behavior: replace`:** Discards all base keys and replaces the `ConfigMap` payload wholesale before computing the hash.
- **`disableNameSuffixHash: true`:** Suppresses the 10-character hash suffix. Use *only* when an external controller (e.g., CoreDNS or an admission webhook) hardcodes a fixed `ConfigMap` name.

### 2.3 Contrast with Helm (`checksum/config` Annotation)

Helm does not rewrite `ConfigMap` names by default; instead, Helm charts inject an annotation on `Deployment.spec.template.metadata.annotations`:
```yaml
checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
```
While `checksum/config` triggers a rolling restart, it still mutates the single `ConfigMap` in place—meaning old Pods or rollbacks lose the previous config snapshot unless Kustomize-style content-addressed names are used.

---

## 3. Annotated Production Examples

### 3.1 Base `configMapGenerator` with `immutable: true` (`base/kustomization.yaml`)

```yaml
# base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml
  - service.yaml

generatorOptions:
  immutable: true  # Eliminates kube-apiserver watch overhead; safe because hash suffix creates new names
  labels:
    app.kubernetes.io/part-of: orders-platform

configMapGenerator:
  - name: orders-config  # Referenced in deployment.yaml as name: orders-config (Kustomize rewrites it!)
    literals:
      - LOG_LEVEL=info
      - OTEL_TRACES_SAMPLER=parentbased_traceidratio
      - OTEL_TRACES_SAMPLER_ARG=0.1
    files:
      - configs/app.toml
```

### 3.2 Production Overlay Merging Keys (`overlays/prod/kustomization.yaml`)

```yaml
# overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

configMapGenerator:
  - name: orders-config
    behavior: merge  # Keeps OTEL_* keys from base while overriding LOG_LEVEL & adding prod endpoint
    literals:
      - LOG_LEVEL=warn
      - PAYMENT_GATEWAY_URL=https://payments.prod.acme.internal
```

---

## 4. Production Failure Modes & Troubleshooting

### Failure Mode 1: Unbounded Orphaned `ConfigMap` / `Secret` Accumulation in `etcd`
- **Symptom:** After 500 CI deployments, `kube-system` or `orders-prod` contains 500 old `orders-config-<hash>` objects, bloating `etcd` memory and `kube-apiserver` list latency.
- **Root Cause:** Kustomize creates a new `ConfigMap` on every content change, and plain `kubectl apply` does not garbage-collect unreferenced ConfigMaps automatically.
- **Fix:** Use GitOps pruning (`argocd` `Prune=true` / Flux `prune: true`) or `kubectl apply --prune` with a scoped label selector (`-l app.kubernetes.io/part-of=orders-platform`), keeping only the active revision (plus `kubectl rollout history` window if desired).

### Failure Mode 2: Plaintext Credentials Committed in `secretGenerator`
- **Symptom:** Trivy / Gitleaks CI gate blocks PR after an engineer puts `DB_PASSWORD=secret` inside `secretGenerator.literals`.
- **Fix:** Never put raw credentials in `secretGenerator`. Render an `ExternalSecret` manifest (External Secrets Operator) or use a SOPS-encrypted `KSOPS` generator plugin so Git only stores KMS-encrypted ciphertext.

---

## 5. Summary & Key Takeaways

- `configMapGenerator` appends a deterministic SHA-256 content hash and rewrites every PodSpec reference in the `kyaml` AST, guaranteeing safe rolling restarts and rollback fidelity.
- Use `behavior: merge` in overlays and `generatorOptions.immutable: true` for production scale, paired with GitOps pruning to prevent `etcd` orphan accumulation.
