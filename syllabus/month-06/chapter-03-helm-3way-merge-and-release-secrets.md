# Month 6 — Chapter 3: Helm 3-Way Strategic Merge & Release Secret Storage

- **Parent Volume:** [Month 6 Handbook Index](../month-06.md)
- **Mandatory Deliverable:** [Guide 006: Chart & Overlay Packaging Guide](../../docs/guides/006-chart-and-overlay-packaging-guide.md)

---

## 1. Learning Objectives

By the end of this chapter, you will be able to:

1. **Trace Helm's 3-Way Strategic Merge Patch Algorithm:** Explain how Helm v3 computes diffs across **(1) Old Release Manifest**, **(2) New Rendered Manifest**, and **(3) Live Cluster State**—and why Helm v2's 2-way merge broke `HPA`-scaled replicas and mutating webhook injections.
2. **Contrast 3-Way Merge vs. Kubernetes Server-Side Apply (SSA):** Understand field-ownership tracking (`managedFields`) and when to prefer SSA over client-side 3-way merge.
3. **Inspect `sh.helm.release.v1` Secret Internals:** Decode Helm's base64 + gzip + JSON release payloads stored in `etcd`, explain `--history-max` retention bounds, and diagnose `etcd` secret-size bloat.
4. **Execute & Debug Rollbacks Safely:** Trace what `helm rollback` actually increments (it creates a **new** revision `N+1` rather than rewinding revision `N`), and recover from stuck `pending-upgrade` locks safely.

---

## 2. Core Concepts & Internal Mechanics

### 2.1 Why Helm v2 2-Way Merge Failed Production Clusters

In Helm v2, `helm upgrade` compared *only* the **Old Chart Manifest** against the **New Chart Manifest** (2-way diff), completely ignoring the **Live Cluster Object**. If an HPA controller had scaled `replicas` from `2` to `8`, or an Istio/Kyverno mutating webhook had injected a sidecar container into the live Deployment, Helm v2 either clobbered live state or left orphaned fields behind.

Helm v3 implements **3-Way Strategic Merge Patch (SMP)**—comparing three snapshots before patching `kube-apiserver`:

```mermaid
flowchart TB
  OLD["1. Old Release Manifest (Decoded from sh.helm.release.v1.app.v1 Secret)"] --> DIFF["3-Way Strategic Merge Patch Engine"]
  NEW["2. New Rendered Manifest (Helm Template Output for v2)"] --> DIFF
  LIVE["3. Live Cluster Object (GET from kube-apiserver)"] --> DIFF
  DIFF -->|"Preserves HPA replicas / Webhook sidecars unless explicitly modified in New"| PATCH["HTTP PATCH / PUT to kube-apiserver"]
```

#### How 3-Way Strategic Merge Works Step-by-Step
1. **Deletion Detection (`Old` -> `New`):** If field `spec.template.spec.nodeSelector.disk=ssd` existed in `Old` and was removed in `New`, Helm generates a Strategic Merge deletion directive (`$patch: delete` or `null`) so the field is cleanly removed from `Live`.
2. **Live-State Preservation (`Live` vs. `Old`):** If `HPA` modified `spec.replicas` on `Live` from `3` to `7`, and neither `Old` nor `New` changed `replicas` (e.g., `replicas` is omitted when HPA owns it), Helm preserves `Live` (`7`)!
3. **Resource Pruning (`Old` minus `New`):** Any Kubernetes resource (such as an obsolete `ConfigMap` or `Ingress`) present in `Old` but absent from `New` is explicitly deleted via `kube-apiserver` during upgrade.

### 2.2 Server-Side Apply (SSA) vs. Client-Side 3-Way Merge

Kubernetes Server-Side Apply (`kubectl apply --server-side`) moves merge logic **inside `kube-apiserver`**, tracking per-field ownership inside `metadata.managedFields`:
- **Helm 3-Way Merge Limitation:** Requires storing the entire *previous* rendered manifest inside a cluster Secret (`sh.helm.release.v1`), and struggles with Custom Resource Definitions (CRDs) that lack OpenAPI strategic merge patch keys (`x-kubernetes-list-map-keys`).
- **Server-Side Apply Advantage:** Tracks individual field managers (`helm`, `hpa-controller`, `istio-sidecar-injector`) directly on the object in `etcd`, rejecting conflicting field overwrites cleanly (`409 Conflict`) without storing duplicate manifests in Secrets. (Note: Argo CD v3.6 supports `ServerSideApply=true` sync options for large CRDs that exceed annotation/Secret limits.)

### 2.3 Inside `sh.helm.release.v1.<release>.v<N>` Secrets

Every `helm install`, `helm upgrade`, or `helm rollback` creates a Kubernetes `Secret` in the release namespace:

```text
Secret Name: sh.helm.release.v1.orders-api.v3
Secret Type: helm.sh/release.v1
Labels:
  modifiedAt: "1764685500"
  name: "orders-api"
  owner: "helm"
  status: "deployed" | "superseded" | "pending-install" | "pending-upgrade" | "failed"
  version: "3"
Data:
  release: base64( base64( gzip( protobuf/json(Release{name, info, chart, config, manifest}) ) ) )
```

Why is `data.release` **double-base64-encoded** + **gzipped**? Kubernetes `Secret.data` values are base64-encoded in YAML/JSON by `kube-apiserver`, and Helm itself base64-encodes the gzip-compressed release JSON inside the `release` field before passing it to `client-go`!

#### The `1 MiB` Kubernetes Secret & `etcd` Quota Trap
A single Kubernetes Secret cannot exceed **`1 MiB`** (hard `etcd` object limit ~`1.5 MiB`). Because Helm stores the **entire `Chart` templates + `values` + full rendered `manifest`** inside *every* revision Secret:
1. Charts embedding large raw files (`Files.Get` dashboards or 50 CRDs) can breach `1 MiB` even after `gzip` compression, failing `helm upgrade` with `Secret "sh.helm.release.v1..." is invalid: Too long`.
2. Leaving default `--history-max 10` (or `0` = unlimited!) across 200 Helm releases retains thousands of Secrets in `etcd`, bloating `etcd` snapshots and slowing `kube-apiserver` `LIST /secrets` calls! Always set `--history-max 5` (or `3` in GitOps).

### 2.4 Rollback Mechanics: Revision `N+1`, Never Time-Travel

Executing `helm rollback orders-api 2` does **not** delete revision `3`. Instead, Helm:
1. Decodes `sh.helm.release.v1.orders-api.v2`,
2. Computes a 3-way merge between Revision `3` (Old), Revision `2` (Target), and `Live`,
3. Applies the patch to `kube-apiserver`, and
4. Writes a brand-new Secret **`sh.helm.release.v1.orders-api.v4`** with description `"Rollback to 2"`, marking `v3` as `superseded`.

**Critical Caveat:** `helm rollback` rolls back Kubernetes API objects—it does **not** automatically roll back destructive database schema migrations (`DROP COLUMN`) executed by `pre-upgrade` hooks!

---

## 3. Technology Comparisons & Design Trade-Offs

| Mechanism | Storage Overhead in `etcd` | Handles CRD Lists Without Merge Keys? | Multi-Controller Field Safety |
| :--- | :--- | :--- | :--- |
| **Helm v2 2-Way Merge** | ConfigMaps | Poor | **Unsafe** (clobbers HPA/webhooks) |
| **Helm v3 3-Way SMP** | `sh.helm.release.v1` Secrets (`--history-max`) | Falls back to JSON merge (overwrites lists) | Good for built-in K8s kinds |
| **Server-Side Apply (SSA)** | `metadata.managedFields` on object | **Excellent** (OpenAPI schema-aware) | **Best** (per-field conflict detection) |

---

## 4. Best Practices & Anti-Patterns

1. **Always Set `--history-max 5` and `--atomic --timeout 5m`:** `--atomic` automatically triggers a rollback if Pods fail `readinessProbe` within `--timeout`, preventing half-broken upgrades from lingering in production.
2. **Omit `replicas:` from Chart Templates When HPA Is Enabled:** If `HPA` manages `Deployment.spec.replicas`, wrap `replicas:` in `{{- if not .Values.autoscaling.enabled }}` so `helm upgrade` never resets HPA-scaled capacity back to `minReplicas`.
3. **Never Run `helm upgrade` Concurrently Without Locking:** Two parallel CI jobs running `helm upgrade` on the same release race to create `vN+1`, leaving one Secret stuck in `pending-upgrade` (`Error: another operation (install/upgrade/rollback) is in progress`).

---

## 5. Hands-On Examples & Low-Level Forensics

### 5.1 Decoding `sh.helm.release.v1` Secrets Directly from `etcd`/`kube-apiserver`

```bash
# 1. List all Helm release revision Secrets and their status labels
kubectl get secrets -n app-prod -l owner=helm

# 2. Decode the raw gzipped JSON payload stored inside revision v1
kubectl get secret sh.helm.release.v1.orders-api.v1 -n app-prod \
  -o jsonpath='{.data.release}' \
  | base64 -d | base64 -d | gzip -d | jq '{name, version, info, manifest_bytes: (.manifest | length)}'

# 3. Compare live cluster state against rendered chart without applying (helm-diff pattern)
helm get manifest orders-api -n app-prod > /tmp/live-release.yaml
helm template orders-api ./charts/orders-api -f values-prod.yaml > /tmp/desired-release.yaml
diff -u /tmp/live-release.yaml /tmp/desired-release.yaml || true
```

---

## 6. Real-World Engineering Scenarios

### Scenario 1: The Stuck `pending-upgrade` Lock Outage
A CI runner executes `helm upgrade --wait --timeout 10m orders-api ...`, and the GitHub Actions job is manually cancelled (`SIGKILL`) at minute 3. Because the client died mid-transaction, the Secret `sh.helm.release.v1.orders-api.v8` remains permanently labeled `status: pending-upgrade`. Every subsequent CI deploy and manual `helm upgrade` fails immediately with `Error: UPGRADE FAILED: another operation (install/upgrade/rollback) is in progress`. **Root Fix:** Inspect `helm history orders-api -n app-prod`, verify no Pod/Job is still mutating state, and execute `helm rollback orders-api 7 -n app-prod` (never delete release Secrets blindly without understanding orphaned state!).

### Scenario 2: `helm upgrade` Resetting Production Traffic Capacity During an Incident
During a Black Friday traffic spike, `HPA v2` scales `orders-api` from `3` to `14` replicas. An engineer deploys an unrelated `ConfigMap` timeout tweak via `helm upgrade` whose template hardcodes `replicas: {{ .Values.replicaCount }}` (`3`). Because `New` explicitly specifies `replicas: 3`, 3-way merge scales `orders-api` back down from `14` to `3` instantly—causing immediate `503` overload! **Root Fix:** Gate `replicas:` behind `{{- if not .Values.autoscaling.enabled }}` in `templates/deployment.yaml`.

---

## 7. Practical Exercises

1. **Release Secret Forensics:** Install a local Helm chart into `kind`, upgrade it twice with `--history-max 3`, decode `sh.helm.release.v1.<name>.v2` using the double-`base64 -d | gzip -d | jq` pipeline, and inspect `.info.status` and `.config` (overridden values).
2. **3-Way Merge HPA Preservation Lab:** Scale a Helm-managed Deployment manually with `kubectl scale --replicas=5`, run `helm upgrade` with `replicas` omitted vs. `replicas: 2` hardcoded, and observe the exact `ReplicaSet` behavior in both cases.
3. **Stuck Release Recovery Drill:** Simulate a cancelled `helm upgrade --wait` (`Ctrl+C` mid-rollout), inspect `helm history` (`pending-upgrade`), and recover cleanly via `helm rollback`.

---

## 8. System Design Interview Questions

1. **Helm v3 3-Way Merge:** *Walk through how Helm v3's 3-way strategic merge differs from `kubectl apply` and Helm v2's 2-way diff when an HPA or Istio sidecar mutates live Pods.*
   - **Key Evaluation Points:** Compares `Old` release Secret, `New` rendered YAML, and `Live` cluster state; preserves live HPA/webhook fields unless `New` explicitly modifies them; deletes resources present in `Old` but removed in `New`.
2. **`etcd` Secret Bloat & `1 MiB` Ceiling:** *Why can installing a large umbrella chart with 40 CRDs or embedded dashboards fail with `Secret is invalid: Too long`?*
   - **Key Evaluation Points:** Helm stores the entire compressed chart + values + rendered manifest inside a single `1 MiB`-capped Kubernetes Secret per revision; fix via `--history-max`, splitting CRDs, or avoiding huge `Files.Get` blobs.
3. **Rollback Revision Semantics:** *After `helm rollback app 2` on a release at revision `3`, what revision number is active, and what happens to a database migration executed in revision `3`?*
   - **Key Evaluation Points:** Revision `4` is created (marked `Rollback to 2`), revision `3` becomes `superseded`; Helm never reverts external DB state/migrations.

---

## 9. Official References & Further Reading

- Helm v3 Releases, Storage Backends & Upgrade Semantics: <https://helm.sh/docs/topics/advanced/#storage-backends>
- Kubernetes Strategic Merge Patch & Server-Side Apply: <https://kubernetes.io/docs/reference/using-api/server-side-apply/>
- Helm `rollback` and `history` CLI Reference: <https://helm.sh/docs/helm/helm_rollback/>
