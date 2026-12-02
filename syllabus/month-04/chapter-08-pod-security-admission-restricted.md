# Month 4 — Chapter 8: Pod Security Admission (`restricted`) Enforcement

- **Parent Volume:** [Month 4 Handbook Index](../month-04.md)
- **Mandatory Deliverable:** [Architecture 004: Zero-Trust Networking, Gateway API v1, CSI & RBAC](../../docs/architecture/004-zero-trust-networking-and-storage.md)

---

## 1. Learning Objectives

1. **Enforce Pod Security Admission (`restricted`):** Configure `enforce`, `audit`, and `warn` namespace labels to reject non-compliant Pods at `kube-apiserver` admission time.
2. **Understand Exact `restricted` Field Requirements & Rollout Strategy:** Map every field checked by PSA `restricted` and roll out enforcement safely without breaking existing production deployments.

---

## 2. PSA Profiles, Exact Field Matrix & Rollout Strategy

| Profile | Enforced Controls | Target Namespaces |
| :--- | :--- | :--- |
| **`privileged`** | Unrestricted | System CNIs / CSI node DaemonSets only (`kube-system`) |
| **`baseline`** | Blocks `privileged: true`, `hostNetwork`, `hostPID`, `hostIPC`, `hostPath`, `CAP_SYS_ADMIN` | Legacy transition namespaces (`warn`/`audit`) |
| **`restricted`** | Requires `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]` (only `NET_BIND_SERVICE` may be added back), `seccompProfile.type: RuntimeDefault \| Localhost`, and blocks unsafe volume types (allowing only `configMap`, `csi`, `downwardAPI`, `emptyDir`, `ephemeral`, `persistentVolumeClaim`, `projected`, `secret`) | **All application & stateful namespaces** |

### Safe Progressive Enforcement (`warn` + `audit` -> `enforce`)
Because `enforce: restricted` immediately rejects non-compliant `ReplicaSet` Pod creations (silently stalling rolling updates or HPA scale-outs if an existing Deployment lacks `seccompProfile`), always roll out PSA in two phases:
1. **Phase 1 (Observe):** Apply `pod-security.kubernetes.io/warn: restricted` and `pod-security.kubernetes.io/audit: restricted` while keeping `enforce: baseline`. `kube-apiserver` logs audit annotations and prints CLI warnings without blocking traffic.
2. **Phase 2 (Enforce):** Once zero audit violations remain across CI/staging, flip `pod-security.kubernetes.io/enforce: restricted` (pinning `enforce-version: v1.36` in regulated clusters so future Kubernetes minor upgrades never break existing Pods unexpectedly).

- **Reference:** Pod Security Standards: <https://kubernetes.io/docs/concepts/security/pod-security-standards/>
