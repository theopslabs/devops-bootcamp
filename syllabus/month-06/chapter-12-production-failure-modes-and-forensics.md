# Month 6 — Chapter 12: Production Failure Modes & Forensics

- **Parent Volume:** [Month 6 Handbook Index](../month-06.md)
- **Mandatory Deliverable:** [Guide 006: Chart & Overlay Packaging Guide](../../docs/guides/006-chart-and-overlay-packaging-guide.md)

---

## 1. Learning Objectives

By the end of this chapter, you will be able to:

1. **Diagnose & Recover Stuck Helm `pending-upgrade` Locks Safely:** Trace `sh.helm.release.v1` Secret state transitions and recover without deleting active release history.
2. **Prevent `etcd` Release Secret Bloat & `1 MiB` Object Ceiling Errors:** Enforce `--history-max=10`, audit `sh.helm.release.v1` payload sizes, and avoid embedding multi-megabyte ConfigMaps or CRDs inside Helm charts.
3. **Resolve Helm Resource Ownership Conflicts & SSA Field Drift:** Inspect `app.kubernetes.io/managed-by`, `meta.helm.sh/release-name`, and `metadata.managedFields` during migrations or adoption.
4. **Execute Read-Only Helm & Kustomize Forensics:** Decode compressed `sh.helm.release.v1` release payloads and diff live cluster objects against rendered manifests without mutating production state.

---

## 2. Core Concepts & Internal Mechanics

### 2.1 Release Lock & `etcd` Payload Forensics

Every Helm operation writes a new `Secret` (`sh.helm.release.v1.<release>.v<N>`) containing the entire chart, computed `.Values`, and **full rendered YAML manifest**, compressed with gzip and double-base64-encoded.

```mermaid
flowchart TB
  S1["pending-upgrade Secret Created"] -->|"CI Runner Killed / OOM"| STUCK["Lock Stuck: UPGRADE FAILED: another operation is in progress"]
  S1 -->|"Normal Completion"| DEP["Secret Label Updated -> status=deployed (Previous v(N-1) -> superseded)"]
  STUCK -->|"Safe Recovery"| REC["helm rollback <release> <last-deployed-rev> (Creates v(N+1))"]
```

Two common `etcd` failure modes hit high-churn clusters:
1. **Default Unlimited History (`--history-max=10`):** Helm v3 defaults to keeping **10** revisions (`--history-max=10`), but older releases or `--history-max=0` (unlimited) accumulate hundreds of Secrets per release, bloating `etcd` snapshots and slowing `helm list` across namespaces.
2. **Kubernetes `1.5 MiB` `etcd` Object Limit:** Embedding large GeoIP databases, TLS bundles, or massive CRD bundles inside a single chart pushes the gzipped `sh.helm.release.v1` Secret past `kube-apiserver`'s `Request entity too large` (`~1.5 MiB`) limit, causing every `helm upgrade` to fail atomically.

### 2.2 Ownership & `managedFields` Forensics

Helm refuses to adopt an existing Kubernetes resource unless **all three** ownership markers match:
- Label: `app.kubernetes.io/managed-by: Helm`
- Annotation: `meta.helm.sh/release-name: <release>`
- Annotation: `meta.helm.sh/release-namespace: <namespace>`

If an engineer manually ran `kubectl create configmap orders-config` before `helm install`, Helm aborts with:
`rendered manifests contain a resource that already exists. Unable to continue with install: ConfigMap "orders-config" in namespace "orders-prod" exists and cannot be imported into the current release`.

---

## 3. Annotated Forensics & Recovery Toolkit

### 3.1 Read-Only Helm Secret Inspection & Decoding

```bash
# 1. List release history and spot stuck pending-upgrade revisions
helm history orders-api -n orders-prod --max 20

# 2. Check sh.helm.release.v1 Secret sizes in bytes (spot >500KB etcd bloat early)
kubectl get secrets -n orders-prod -l owner=helm \
  -o custom-columns='NAME:.metadata.name,STATUS:.metadata.labels.status,BYTES:.data.release' \
  | awk 'NR==1 {print $1, $2, "B64_LEN"} NR>1 {print $1, $2, length($3)}'

# 3. Decode the exact release JSON payload (read-only) to inspect manifest/info/chart
kubectl get secret sh.helm.release.v1.orders-api.v12 -n orders-prod \
  -o jsonpath='{.data.release}' \
  | base64 -d | base64 -d | gunzip \
  | jq '{name, version, status: .info.status, last_deployed: .info.last_deployed}'

# 4. Inspect Server-Side Apply / 3-way merge field managers on a live Deployment
kubectl get deployment orders-api -n orders-prod \
  -o jsonpath='{range .metadata.managedFields[*]}{.manager}{"\t"}{.operation}{"\t"}{.time}{"\n"}{end}'
```

### 3.2 Safe Recovery from Stuck `pending-upgrade`

```bash
# Step 1: Identify the last known-good 'deployed' revision (e.g., revision 11)
helm history orders-api -n orders-prod

# Step 2: Roll back to revision 11 (creates revision 13 with status=deployed, unlocking the release)
helm rollback orders-api 11 -n orders-prod --wait --timeout 5m

# Step 3: Always include --cleanup-on-fail and --atomic in CI pipelines going forward
helm upgrade --install orders-api oci://ghcr.io/acme-platform/charts/orders-api \
  --version 2.4.1 \
  --namespace orders-prod \
  --atomic \
  --cleanup-on-fail \
  --history-max 10 \
  --timeout 5m \
  -f values-prod.yaml
```

---

## 4. Production Failure Modes Matrix

| Failure Signature | Root Cause | Immediate Triage & Fix |
| :--- | :--- | :--- |
| `another operation (install/upgrade/rollback) is in progress` | Previous Helm client was SIGKILLed mid-flight leaving `status=pending-upgrade` | `helm history` -> `helm rollback <rel> <last-deployed>` (never `kubectl delete secret` on the only deployed rev!) |
| `Request entity too large: limit is 3145728` / `etcdserver: request is too large` | Release Secret exceeded `etcd` object limit due to giant `ConfigMap`/CRD files | Move data files to OCI artifacts/initContainers; put CRDs in a dedicated CRD-only chart |
| `exists and cannot be imported into the current release` | Existing object lacks `managed-by: Helm` + `release-name`/`release-namespace` annotations | Annotate & label the existing object for safe adoption, or delete the conflicting unmanaged object |
| Kustomize overlay build succeeds, but prod replicas stayed at `1` | Patch `target.name` mismatched `namePrefix`/`nameSuffix` or `kind` | Run `kustomize build overlays/prod \| diff -u <(kustomize build base) -` in CI |

---

## 5. Summary & Key Takeaways

- Never blindly delete `sh.helm.release.v1` Secrets—always inspect `helm history`, decode the release payload read-only, and use `helm rollback` + `--atomic --cleanup-on-fail --history-max 10`.
- Keep large binary/config blobs out of Helm `.Files` and verify Kustomize overlay diffs (`diff -u` / `kubectl diff`) on every PR.
