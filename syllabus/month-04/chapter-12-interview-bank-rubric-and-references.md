# Month 4 — Chapter 12: System Design Interview Bank, Rubric & References

- **Parent Volume:** [Month 4 Handbook Index](../month-04.md)
- **Mandatory Deliverable:** [Architecture 004: Zero-Trust Networking, Gateway API v1, CSI & RBAC](../../docs/architecture/004-zero-trust-networking-and-storage.md)

---

## 1. System Design Interview Questions

1. **Multi-AZ `StatefulSet` Deadlock:** *A database `StatefulSet` is stuck `Pending` with `volume node affinity conflict` after a node failure. Walk through the CSI provisioner mechanics and how you prevent it.*
2. **Gateway API `v1` vs. `Ingress`:** *Why migrate 40 teams from `ingress-nginx` to Gateway API `v1`, and how does Envoy xDS (`LDS`/`RDS`/`CDS`/`EDS`) update canary weights without dropping connections?*
3. **Cilium eBPF Security Identities:** *How does Cilium achieve `O(1)` `NetworkPolicy` enforcement without `iptables` churn, and what breaks first when applying default-deny egress?*
4. **Silent RBAC Escalation:** *Explain how granting `pods/exec` and `secrets: list` in a single namespace allows an attacker to escalate privileges.*
5. **Large-Volume Startup Latency:** *Why does a Kafka `StatefulSet` take 18 minutes to mount an EBS volume after restart, and which single `PodSecurityContext` field fixes it?* (`fsGroupChangePolicy: OnRootMismatch`.)

---

## 2. Architecture 004 Engineering Review Rubric

| Review Dimension | Passing Criteria (100% Required) | Automatic Rejection Trigger |
| :--- | :--- | :--- |
| **CSI & StatefulSet** | Justifies `WaitForFirstConsumer`, `Retain`, `OnRootMismatch`, and `RWO` split-brain safety. | Using `Deployment` for `RWO` PVCs or `Immediate` in multi-AZ clusters. |
| **Gateway API v1** | Separates `Gateway` (`allowedRoutes`) from `HTTPRoute` + `ReferenceGrant`. | Legacy `Ingress` annotations or `allowedRoutes: All` in prod. |
| **Zero-Trust CNI & RBAC** | Proves default-deny via negative test, zero `"*"` RBAC wildcards, and `PSA restricted`. | Unenforced `kindnet`, missing DNS `53` rule, or `"*"` RBAC verbs. |

---

## 3. Official References & Further Reading

- Kubernetes CSI & Storage: <https://kubernetes.io/docs/concepts/storage/volumes/>
- Kubernetes `StatefulSet`: <https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/>
- Kubernetes Gateway API `v1`: <https://gateway-api.sigs.k8s.io/>
- Cilium eBPF Security & Hubble: <https://docs.cilium.io/en/stable/security/policy/>
- Pod Security Standards & RBAC: <https://kubernetes.io/docs/concepts/security/pod-security-standards/>
