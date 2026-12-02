# Month 4 — Chapter 11: Hands-On Labs & Week 4 Storage/Policy Capstone

- **Parent Volume:** [Month 4 Handbook Index](../month-04.md)
- **Mandatory Deliverable:** [Architecture 004: Zero-Trust Networking, Gateway API v1, CSI & RBAC](../../docs/architecture/004-zero-trust-networking-and-storage.md)

> **Zero-Spoilers Rule:** Complete [Architecture 004](../../docs/architecture/004-zero-trust-networking-and-storage.md) **before** authoring any Month 4 manifests.

---

## Lab 1: CSI `WaitForFirstConsumer`, Persistence & Online Resize
Deploy a 2-replica `StatefulSet` in a `PSA: restricted` namespace (`runAsNonRoot: true`, `fsGroup: 999`, `OnRootMismatch`), verify data survives Pod deletion, and expand PVC storage live (`df -h`).

## Lab 2: Gateway API `v1` Cross-Namespace Routing & `ReferenceGrant`
Deploy a `Gateway` (`allowedRoutes: Selector`), attach a `95/5` canary `HTTPRoute` in `app-prod`, confirm an `HTTPRoute` in an unlabeled `rogue-ns` is rejected (`Accepted=False`), and resolve `RefNotPermitted` via `ReferenceGrant`.

## Lab 3: Cilium eBPF Default-Deny `NetworkPolicy` & Hubble Verification
Bootstrap `kind` with `disableDefaultCNI: true` + Cilium/Hubble, apply `default-deny-all` (`Ingress` + `Egress`), add CoreDNS `UDP/TCP 53` + app allow rules, and prove unauthorized Pods time out (`DROPPED` in `hubble observe`).

## Lab 4 (Week 4 Capstone): Least-Privilege RBAC & Broken Storage/Policy Triage
Author a scoped `Role` (`resourceNames`, zero `"*"`) + `RoleBinding` verified via `kubectl auth can-i --list`, then diagnose and fix broken PVC (`ReadWriteMany`/nonexistent `StorageClass`/missing `fsGroup`) and broken RBAC/NetPol faults using read-only commands (`kubectl describe pvc`, `kubectl get volumeattachments`, `kubectl auth can-i`, `hubble observe --verdict DROPPED`) and verify final manifests pass `checkov` and `trivy config --severity HIGH,CRITICAL --exit-code 1`.
