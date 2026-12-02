# Month 6 — Chapter 10: Helm + Kustomize `--post-renderer` Composition

- **Parent Volume:** [Month 6 Handbook Index](../month-06.md)
- **Mandatory Deliverable:** [Guide 006: Chart & Overlay Packaging Guide](../../docs/guides/006-chart-and-overlay-packaging-guide.md)

---

## 1. Learning Objectives

By the end of this chapter, you will be able to:

1. **Trace the Helm `--post-renderer` `stdin`/`stdout` Pipeline:** Explain how Helm v3 pipes rendered Kubernetes manifests into an executable binary (`kustomize build`), captures the transformed YAML stream, and feeds the final output into 3-way strategic merge and `sh.helm.release.v1` storage.
2. **Patch Third-Party Upstream Charts Without Forking:** Inject hardened `securityContext`, `NetworkPolicy`, or `PodDisruptionBudget` objects into vendor charts (e.g., `cert-manager`, `ingress-nginx`, `prometheus`) that lack native `.Values` hooks.
3. **Compare Local `--post-renderer` vs. GitOps Native Post-Renderers:** Contrast CLI `--post-renderer` scripts against Flux `HelmRelease.spec.postRenderers` and Argo CD Config Management Plugins (CMPs).
4. **Prevent `Hook` vs. Release Manifest Post-Renderer Surprises:** Understand which resources pass through `--post-renderer` and why `helm.sh/hook` resources require extra care.

---

## 2. Core Concepts & Internal Mechanics

### 2.1 Why "Forking Upstream Charts" Is an Anti-Pattern

When a third-party vendor chart (such as `ingress-nginx` or `external-dns`) omits a required corporate annotation, `seccompProfile`, or `TopologySpreadConstraint`, teams often `helm pull --untar` and fork the entire chart into Git. Within 6 months, merging upstream CVE patches becomes painful.

Helm's `--post-renderer` interface solves this cleanly by composing **Helm** (upstream distribution + lifecycle) with **Kustomize** (last-mile `kyaml` AST patching):

```mermaid
flowchart LR
  H["1. helm upgrade --install (Go text/template Render)"] -->|"YAML Stream via stdin"| PR["2. post-renderer Script (cat > all.yaml && kustomize build .)"]
  PR -->|"Patched YAML via stdout"| M["3. Helm 3-Way Merge Engine & sh.helm.release.v1"]
  M --> K["4. kube-apiserver"]
```

#### Exact Execution Rules
1. Helm renders all normal templates (and hooks) into a multi-document YAML stream.
2. Helm invokes the executable passed to `--post-renderer <path>` (plus `--post-renderer-args` in Helm `v3.13+`), writing the rendered YAML to **`stdin`**.
3. The executable writes valid Kubernetes YAML to **`stdout`** (any logs must go to `stderr` or Helm will try to parse them as Kubernetes manifests!).
4. Helm computes the 3-way merge diff and stores the **post-rendered** manifest in `sh.helm.release.v1.<release>.v<N>`.

### 2.2 GitOps Equivalents: Flux & Argo CD

- **Flux v2 (`HelmRelease`):** Has first-class `spec.postRenderers[].kustomize` support (`patches`, `patchesStrategicMerge`, `images`) executed directly inside `helm-controller` without shell scripts.
- **Argo CD v3.6+:** Uses a **Config Management Plugin (CMP)** or an umbrella Helm chart/Kustomize `helmCharts:` inflation block (`kustomize build --enable-helm` inside an isolated sidecar) to apply Kustomize overlays on top of Helm output.

---

## 3. Annotated Production Examples

### 3.1 Kustomize Post-Renderer Directory (`post-render/kustomization.yaml`)

```yaml
# post-render/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - all.yaml         # Generated dynamically on stdin by the wrapper script
  - netpol-deny.yaml # Additional Zero-Trust NetworkPolicy injected alongside the upstream chart

patches:
  # Enforce RuntimeDefault seccompProfile & drop ALL capabilities on an upstream vendor Deployment
  - target:
      group: apps
      version: v1
      kind: Deployment
      name: vendor-metrics-adapter
    patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: vendor-metrics-adapter
      spec:
        template:
          spec:
            automountServiceAccountToken: false
            securityContext:
              runAsNonRoot: true
              seccompProfile:
                type: RuntimeDefault
            containers:
              - name: adapter
                securityContext:
                  allowPrivilegeEscalation: false
                  readOnlyRootFilesystem: true
                  capabilities:
                    drop: ["ALL"]
```

### 3.2 Atomic Wrapper Script (`post-render/render.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
TMP_YAML="${SCRIPT_DIR}/all.yaml"

# Ensure temporary stdin dump is always removed even if kustomize build fails
trap 'rm -f "${TMP_YAML}"' EXIT

# 1. Read Helm's rendered YAML stream from stdin into all.yaml
cat <&0 > "${TMP_YAML}"

# 2. Run kustomize build and emit patched YAML to stdout ONLY (errors stay on stderr)
kustomize build "${SCRIPT_DIR}"
```

```bash
# Invoke with Helm v3.16+ (always inspect diff first with helm diff or helm template!)
helm template vendor-adapter oci://ghcr.io/vendor/charts/metrics-adapter \
  --version 3.2.0 \
  --namespace monitoring \
  --post-renderer ./post-render/render.sh \
  | kubeconform -strict -summary
```

---

## 4. Production Failure Modes & Troubleshooting

### Failure Mode 1: Non-YAML Debug Output Written to `stdout`
- **Symptom:** `helm upgrade --post-renderer ./render.sh` fails with `error converting YAML to JSON: yaml: line 2: could not find expected ':'`.
- **Root Cause:** The post-renderer script ran `echo "Applying prod patches..."` to `stdout`, corrupting the YAML stream returned to Helm.
- **Fix:** Redirect all diagnostic messages to `stderr` (`>&2 echo "..."`) and ensure `kustomize build` is the *only* command writing to `stdout`.

### Failure Mode 2: Concurrent `post-render/all.yaml` Race in Shared CI Workspace
- **Symptom:** Parallel `helm template` jobs targeting `dev` and `prod` overwrite each other's `all.yaml` inside the same directory.
- **Fix:** Copy the `post-render/` directory into a per-invocation `mktemp -d` directory inside `render.sh`, write `all.yaml` there, run `kustomize build "${TMP_DIR}"`, and clean up via `trap`.

---

## 5. Summary & Key Takeaways

- Helm `--post-renderer` lets you keep upstream charts **unforked** while applying Kustomize `kyaml` patches and extra Zero-Trust resources (`NetworkPolicy`, `PDB`).
- Keep `stdout` strictly pure YAML, isolate temporary `all.yaml` files per invocation, and prefer Flux `spec.postRenderers` or Argo CD CMPs in GitOps clusters.
