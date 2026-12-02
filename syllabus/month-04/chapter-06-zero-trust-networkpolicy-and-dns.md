# Month 4 — Chapter 6: Zero-Trust `NetworkPolicy` & CoreDNS Egress

- **Parent Volume:** [Month 4 Handbook Index](../month-04.md)
- **Mandatory Deliverable:** [Architecture 004: Zero-Trust Networking, Gateway API v1, CSI & RBAC](../../docs/architecture/004-zero-trust-networking-and-storage.md)

---

## 1. Learning Objectives

1. **Enforce Default-Deny Micro-Segmentation:** Understand Kubernetes `NetworkPolicy` additive allow semantics once any policy selects a Pod.
2. **Avoid YAML `AND` vs. `OR` Selector Traps:** Distinguish `- from: [{ namespaceSelector: ... }, { podSelector: ... }]` (OR) from `- from: [{ namespaceSelector: ..., podSelector: ... }]` (AND).
3. **Prevent DNS Blackholes & Block Cloud Metadata (`169.254.169.254`):** Pair `default-deny-all` with explicit `UDP/TCP 53` egress to CoreDNS and `ipBlock` `except:` rules.

---

## 2. Core Concepts & Best Practices

1. **Before Any Policy Selects a Pod:** 100% of Ingress and Egress traffic is allowed across all namespaces.
2. **Once Any Policy Selects a Pod for `Ingress` (or `Egress`):** Unmatched traffic in that direction is **dropped**; multiple matching policies union additively (OR).
3. **Mandatory CoreDNS Rule:** Applying `policyTypes: [Ingress, Egress]` with empty `podSelector: {}` breaks all Service DNS resolution unless `UDP/TCP 53` egress to `kubernetes.io/metadata.name: kube-system` (`k8s-app: kube-dns`) is explicitly allowed!
4. **The Dash (`-`) `AND` vs. `OR` YAML Trap:**
   - **AND (Single list item):** `- namespaceSelector: ...` followed immediately by `podSelector: ...` *without a leading dash* matches Pods in **that namespace** with **those labels** (safe!).
   - **OR (Two list items):** `- namespaceSelector: ...` followed by `- podSelector: ...` *with a second dash* allows **every Pod in that namespace** OR **matching Pods in the local namespace**—accidentally opening wide lateral access!
5. **Blocking Cloud Metadata SSRF (`169.254.169.254/32`):** When permitting outbound HTTPS (`TCP 443`) to external APIs via `ipBlock: cidr: 0.0.0.0/0`, always add `except: ["10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16", "169.254.169.254/32"]` so compromised Pods cannot pivot into private VPC ranges or legacy IMDS endpoints.
6. **Negative Testing:** Always verify policies on Cilium/Calico by running an unauthorized Pod `nc -zv`/`curl` that **must time out** (and appear as `DROPPED` in `hubble observe`).
