# Month 4 — Chapter 7: Least-Privilege RBAC & Escalation Vectors

- **Parent Volume:** [Month 4 Handbook Index](../month-04.md)
- **Mandatory Deliverable:** [Architecture 004: Zero-Trust Networking, Gateway API v1, CSI & RBAC](../../docs/architecture/004-zero-trust-networking-and-storage.md)

---

## 1. Learning Objectives

1. **Apply Additive RBAC Scoping:** Bind namespace-scoped `Role` + `RoleBinding` with explicit `resourceNames` and zero `"*"` wildcards.
2. **Eliminate Privilege-Escalation Verbs:** Recognize how `pods/exec`, `secrets: list`, `escalate`, `bind`, and `impersonate` enable lateral cluster takeover.
3. **Understand `BoundServiceAccountTokenVolume`:** Explain how modern Kubernetes projects short-lived, audience-bound (`aud`) JWTs into Pods rather than static eternal Secret tokens.

---

## 2. Core Concepts & Audit Commands

Kubernetes RBAC has **no `Deny` rules**—permissions are strictly additive across `Role` (single namespace) and `ClusterRole` (cluster-wide, or bound to one single namespace via a `RoleBinding` for DRY reuse).

- **Hidden Escalation Vectors:**
  - `pods/exec`: Allows executing commands inside *any* Pod in that namespace and exfiltrating mounted `ServiceAccount` tokens.
  - `secrets` `list`: Dumps every Secret in the namespace (TLS private keys, DB passwords, higher-privilege SA tokens) in one API call.
  - `escalate` / `bind` / `impersonate`: Allows creating or binding roles with permissions exceeding the caller's own, or acting as another user/group (`system:masters`).
- **Projected Short-Lived Tokens (`BoundServiceAccountTokenVolume`):** Since Kubernetes v1.22+, `kubelet` mounts a time-bound (`1h` default), Pod-bound projected JWT via `TokenRequest` API rather than creating infinite-TTL `Secret` tokens—invalidating stolen tokens automatically when the Pod is deleted.

```bash
kubectl auth can-i --list --as=system:serviceaccount:app-prod:config-reloader-sa -n app-prod
```

- **Reference:** Kubernetes RBAC Good Practices: <https://kubernetes.io/docs/concepts/security/rbac-good-practices/>
