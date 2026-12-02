# Month 6 — Chapter 13: Hands-On Labs (Helm v3, Kustomize Overlays & `--post-renderer`)

- **Parent Volume:** [Month 6 Handbook Index](../month-06.md)
- **Mandatory Deliverable:** [Guide 006: Chart & Overlay Packaging Guide](../../docs/guides/006-chart-and-overlay-packaging-guide.md)

---

## 1. Learning Objectives

By the end of this chapter, you will have built and verified:

1. **Lab 1 — Hardened Helm v3 Chart:** A Helm chart enforcing Draft-07 `values.schema.json`, non-root `securityContext`, digest-pinned images, a `pre-upgrade` Job hook, and a `helm test` smoke Pod.
2. **Lab 2 — Kustomize Base, `Component` & Production Overlay:** A multi-environment Kustomize tree using `configMapGenerator` (`immutable: true`), `images:` digest pinning, and `labels:` (`includeSelectors: false`).
3. **Lab 3 — Helm `--post-renderer` Pipeline:** A non-forking Kustomize post-renderer injecting a Zero-Trust default-deny `NetworkPolicy` and `seccompProfile` into an upstream chart.

---

## 2. Lab 1: Hardened Helm v3 Chart with `values.schema.json` & Hooks

### Goal
Create a Helm chart `orders-api` that rejects `:latest` tags and missing resource limits at lint/template time, runs a `pre-upgrade` migration Job, and passes `helm test`.

### Step-by-Step Procedure
1. **Scaffold & Clean Boilerplate:**
   ```bash
   helm create orders-api
   # Remove generated boilerplate that violates Zero-Trust defaults before writing hardened templates
   rm -rf orders-api/templates/tests/*
   ```
2. **Add Strict `values.schema.json`:** Copy the Draft-07 schema from [Chapter 4](chapter-04-values-hierarchy-and-json-schema.md) into `orders-api/values.schema.json`, requiring `image.digest` (`^sha256:[a-f0-9]{64}$`), `serviceAccount.automountServiceAccountToken: false`, and `resources.limits`.
3. **Add `pre-upgrade` Hook & `helm test` Pod:** Place the `pre-install,pre-upgrade` Job (`hook-weight: "-5"`, `hook-delete-policy: before-hook-creation,hook-succeeded`) and `helm.sh/hook: test` Pod from [Chapter 5](chapter-05-helm-hooks-tests-and-lifecycle.md) into `orders-api/templates/`.
4. **Verify Offline & In-Cluster:**
   ```bash
   # Negative test: must FAIL schema validation when :latest is passed
   helm template orders-api ./orders-api --set image.tag=latest && exit 1 || echo "PASS: :latest rejected"

   # Positive test: strict lint + OpenAPI schema check
   helm lint ./orders-api --strict -f ./orders-api/values-prod.yaml
   helm template orders-api ./orders-api -f ./orders-api/values-prod.yaml \
     | kubeconform -strict -kubernetes-version 1.36.0 -summary
   ```

---

## 3. Lab 2: Kustomize Base, `Component` & Hash-Suffixed Overlay

### Goal
Package `orders-api` using Kustomize v5.5+ so `dev` and `prod` share one `base/`, `prod` opts into an OpenTelemetry sidecar `Component`, and `ConfigMap` edits automatically roll the Deployment.

### Step-by-Step Procedure
1. **Create Directory Layout:**
   ```text
   kustomize-lab/
   ├── base/
   │   ├── kustomization.yaml
   │   ├── deployment.yaml
   │   └── service.yaml
   ├── components/
   │   └── otel-sidecar/kustomization.yaml
   └── overlays/
       ├── dev/kustomization.yaml
       └── prod/kustomization.yaml
   ```
2. **Configure `base/kustomization.yaml`:** Declare `configMapGenerator` (`orders-config`) with `generatorOptions.immutable: true` (as shown in [Chapter 9](chapter-09-configmap-secret-hash-generators.md)).
3. **Configure `overlays/prod/kustomization.yaml`:** Reference `../../base`, include `components: [../../components/otel-sidecar]`, pin `images:` by `@sha256:...` digest, set `replicas: 6`, and use `configMapGenerator` with `behavior: merge`.
4. **Verify Reference Rewriting & Selector Safety:**
   ```bash
   # Confirm ConfigMap name gained a 10-char hash and Deployment envFrom was rewritten to match
   kustomize build kustomize-lab/overlays/prod | grep -E "name: orders-config-"

   # Confirm immutable Deployment spec.selector.matchLabels was NOT mutated by environment labels
   diff -u <(kustomize build kustomize-lab/base) <(kustomize build kustomize-lab/overlays/prod)
   ```

---

## 4. Lab 3: Upstream Chart Hardening via Helm `--post-renderer`

### Goal
Take an upstream chart without editing its templates and inject `seccompProfile: RuntimeDefault` plus a default-deny `NetworkPolicy` using `kustomize build`.

### Step-by-Step Procedure
1. **Create `post-render/kustomization.yaml` & `post-render/netpol-deny.yaml`:**
   ```yaml
   # post-render/netpol-deny.yaml
   apiVersion: networking.k8s.io/v1
   kind: NetworkPolicy
   metadata:
     name: default-deny-all
   spec:
     podSelector: {}
     policyTypes: ["Ingress", "Egress"]
   ```
2. **Create `post-render/render.sh`:** Use the `mktemp -d` isolated wrapper pattern from [Chapter 10](chapter-10-helm-kustomize-post-rendering.md) (`chmod +x post-render/render.sh`).
3. **Verify Post-Rendered Stream:**
   ```bash
   helm template upstream-app ./orders-api \
     --post-renderer ./post-render/render.sh \
     | trivy config --stdin --severity HIGH,CRITICAL --exit-code 1
   ```

---

## 5. Summary & Key Takeaways

- Lab 1 proves shift-left enforcement via `values.schema.json` and bounded lifecycle hooks.
- Lab 2 proves `kyaml` AST composition, `Component` reuse, and content-addressed `ConfigMap` rollouts.
- Lab 3 proves upstream chart hardening without maintaining a long-lived Git fork.
