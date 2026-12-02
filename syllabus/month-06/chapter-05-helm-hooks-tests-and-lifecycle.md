# Month 6 — Chapter 5: Helm Hooks, Lifecycle Weights & `helm test`

- **Parent Volume:** [Month 6 Handbook Index](../month-06.md)
- **Mandatory Deliverable:** [Guide 006: Chart & Overlay Packaging Guide](../../docs/guides/006-chart-and-overlay-packaging-guide.md)

---

## 1. Learning Objectives

By the end of this chapter, you will be able to:

1. **Trace the Full Helm Release & Hook State Machine:** Map `pre-install`, `post-install`, `pre-upgrade`, `post-upgrade`, `pre-rollback`, `post-rollback`, `pre-delete`, `post-delete`, and `test` hooks to exact `kube-apiserver` execution phases.
2. **Design Deterministic Hook Ordering & Cleanup:** Combine `helm.sh/hook-weight` (ascending integer sort) with `helm.sh/hook-delete-policy` (`before-hook-creation`, `hook-succeeded`, `hook-failed`) to avoid `AlreadyExists` collisions and orphan `Job` clutter.
3. **Explain Why Hooks Bypass 3-Way Merge & `helm uninstall`:** Understand that hook resources are excluded from the release manifest diff and must be managed via delete policies or TTL controllers.
4. **Build Zero-Trust Migration Jobs & `helm test` Suites:** Implement non-root, digest-pinned database migration Jobs and smoke-test Pods that run cleanly under `--wait` and CI gates.

---

## 2. Core Concepts & Internal Mechanics

### 2.1 How Helm Executes Hooks During an Upgrade

Unlike normal chart templates (which are applied together and tracked in `sh.helm.release.v1` for 3-way merge and `helm uninstall`), templates annotated with `"helm.sh/hook"` are **extracted into a separate execution queue**:

```mermaid
flowchart LR
  R["1. Render All Templates"] --> S["2. Separate Hooks from Release Manifests"]
  S --> PRE["3. Execute pre-upgrade Hooks (sorted by hook-weight)"]
  PRE --> W1["4. Wait for pre-upgrade Jobs/Pods Ready/Complete"]
  W1 --> APP["5. Apply Release Manifests (3-Way Merge)"]
  APP --> POST["6. Execute post-upgrade Hooks (sorted by hook-weight)"]
  POST --> REL["7. Mark sh.helm.release.v1 Status = deployed"]
```

Key internal behaviors:
- **Blocking Semantics:** Helm waits until every `Job` or `Pod` hook reaches `Complete`/`Succeeded` (or fails/times out at `--timeout`) before advancing to the next phase. Non-Job hooks (e.g., a `ConfigMap` used by a hook Job) are considered ready as soon as `kube-apiserver` accepts them.
- **Weight Sorting:** `helm.sh/hook-weight` accepts signed integer strings (`"-10"`, `"0"`, `"5"`). Helm sorts hooks in **ascending numerical order** (`-10` runs before `0`, which runs before `5`) and lexicographically by `Kind` + `Name` when weights tie.
- **Not Tracked in Release History:** Because hooks are omitted from the release manifest, `helm uninstall` does **not** delete leftover hook `Job`s unless `hook-delete-policy` deleted them or `ttlSecondsAfterFinished` cleans them up.

### 2.2 Hook Delete Policies (`helm.sh/hook-delete-policy`)

| Policy | When Helm Deletes the Hook Resource | Production Use Case |
| :--- | :--- | :--- |
| **`before-hook-creation`** | Deletes the previous hook resource *right before* launching the new one | **Default if omitted**, and mandatory for Jobs with static names (`orders-db-migrate`) so upgrades do not fail with `jobs.batch "orders-db-migrate" already exists` |
| **`hook-succeeded`** | Deletes the hook resource immediately after it completes with exit code `0` | Keeps namespaces clean; **caveat:** deletes Job logs unless shipped to Loki/OpenTelemetry first |
| **`hook-failed`** | Deletes the hook resource if the hook fails | Rarely desired in debugging; prefer keeping failed Pods briefly so engineers can inspect `kubectl logs` |

**Recommended Production Pattern:** Combine `"before-hook-creation,hook-succeeded"` with `ttlSecondsAfterFinished: 3600` on `Job` specs, and ship stdout/stderr to centralized logging so post-mortem logs survive cleanup.

### 2.3 `helm test` & GitOps Controller Caveats

- **`helm.sh/hook: test`:** Triggered *only* when an operator or CI pipeline runs `helm test <release> -n <ns>` (it does **not** run automatically on `helm install`/`upgrade`).
- **Argo CD Translation:** Argo CD does not shell out to `helm install`; it runs `helm template` and maps `helm.sh/hook` annotations to Argo CD sync phases (`PreSync`, `Sync`, `PostSync`, `SyncFail`). Note that `pre-delete` and `post-delete` Helm hooks do **not** run in Argo CD—use Kubernetes `finalizers` instead if teardown cleanup is required.

---

## 3. Annotated Production Examples

### 3.1 `pre-upgrade` Schema Migration Job (Zero-Trust & Bounded)

```yaml
# templates/job-db-migrate.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "orders-api.fullname" . }}-db-migrate
  labels:
    {{- include "orders-api.labels" . | nindent 4 }}
  annotations:
    # Run before new Deployment pods roll out on both initial install and upgrades
    "helm.sh/hook": pre-install,pre-upgrade
    # Negative weight ensures DB migration completes before weight-0 pre-upgrade checks
    "helm.sh/hook-weight": "-5"
    # Delete any prior Job before creation, and clean up after success
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  backoffLimit: 2              # Retry transient DB connection blips at most twice
  activeDeadlineSeconds: 300   # Hard 5-minute ceiling so a hung migration fails --wait cleanly
  ttlSecondsAfterFinished: 1800
  template:
    metadata:
      labels:
        {{- include "orders-api.selectorLabels" . | nindent 8 }}
    spec:
      restartPolicy: Never
      serviceAccountName: {{ include "orders-api.serviceAccountName" . }}
      automountServiceAccountToken: false  # Zero-Trust: migration container needs DB, not K8s API
      securityContext:
        runAsNonRoot: true
        runAsUser: 65532
        runAsGroup: 65532
        fsGroup: 65532
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: migrate
          # Digest-pinned image (never :latest)
          image: "ghcr.io/acme-platform/orders-migrate@sha256:4b227777d4dd1fc61c6f884f48641d02b4d121d3fd328cb08b5531fcacdabf8a"
          imagePullPolicy: IfNotPresent
          command: ["/usr/local/bin/migrate", "up"]
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          envFrom:
            # Credentials sourced from ExternalSecrets-managed Secret, never Helm .Values
            - secretRef:
                name: orders-db-credentials
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 250m
              memory: 256Mi
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir:
            sizeLimit: 64Mi
```

### 3.2 `helm test` Smoke-Check Pod (`templates/tests/test-health.yaml`)

```yaml
# templates/tests/test-health.yaml
apiVersion: v1
kind: Pod
metadata:
  name: "{{ include "orders-api.fullname" . }}-test-health"
  labels:
    {{- include "orders-api.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": test
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  restartPolicy: Never  # Required for test Pods so exit code != 0 marks helm test as FAILED
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 65532
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: smoke-check
      image: "cgr.dev/chainguard/curl@sha256:8c7e9a3d5f1b2e4c6a8d0f2b4e6a8c0d2e4f6a8b0c2d4e6f8a0b2c4d6e8f0a2b"
      command: ["curl"]
      args:
        - "--fail"
        - "--silent"
        - "--max-time"
        - "5"
        - "http://{{ include "orders-api.fullname" . }}:{{ .Values.service.port }}/healthz"
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
      resources:
        requests:
          cpu: 25m
          memory: 32Mi
        limits:
          cpu: 100m
          memory: 64Mi
```

---

## 4. Production Failure Modes & Troubleshooting

### Failure Mode 1: `pre-upgrade` Job Fails and Locks Release in `pending-upgrade`
- **Symptom:** A schema migration hook fails (`BackoffLimitExceeded`), `helm upgrade --wait` times out, and subsequent upgrades fail with `Error: UPGRADE FAILED: another operation (install/upgrade/rollback) is in progress`.
- **Root Cause:** Helm sets the new release Secret `status: pending-upgrade` before running `pre-upgrade` hooks. If the process is killed (`SIGINT`/CI timeout) before Helm marks it `failed`, the lock remains.
- **Fix:** Inspect the failed Job logs first (`kubectl logs job/orders-api-db-migrate`), fix the migration, and either roll back (`helm rollback orders-api <last-deployed-rev>`) or use `helm upgrade --cleanup-on-fail` in future CI runs so Helm automatically deletes newly created hook resources on failure.

### Failure Mode 2: Non-Idempotent Migration Hook Breaks `helm rollback`
- **Symptom:** Running `helm rollback orders-api 3` re-runs `pre-rollback` or `pre-upgrade` hooks, corrupting data because the migration assumed forward-only schema state.
- **Fix:** Keep database migrations **backward-compatible (expand-and-contract pattern)** so the previous application binary (`v(N-1)`) can still run safely against the expanded schema without destructive down-migrations.

---

## 5. Summary & Key Takeaways

- Helm hooks run in ordered phases (`pre-*` -> manifest apply -> `post-*`) sorted by ascending `helm.sh/hook-weight`.
- Always set `"helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded` and `activeDeadlineSeconds` on hook Jobs to prevent `AlreadyExists` collisions and infinite `--wait` hangs.
- Remember that GitOps controllers like Argo CD translate `helm.sh/hook` into sync waves/phases and ignore `pre-delete`/`post-delete` hooks.
