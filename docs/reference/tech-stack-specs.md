# Authoritative Technology Stack & Version-Lock Specifications

This reference specification defines the pinned software versions, architectural constraints, and explicit deprecations enforced across all 10 volumes of the DevOps Engineering Handbook and by [AGENTS.md](../../AGENTS.md).

## 1. Monthly Stack & Version Matrix

| Month | Domain | Required Tools & Pinned Baseline Versions | Explicitly Forbidden / EOL Alternatives |
| :--- | :--- | :--- | :--- |
| **01** | Containers & Runtime | Docker Engine `v29+`, `containerd` `v2.x`, BuildKit, `runc`, `gcr.io/distroless/static-debian12:nonroot`, `hadolint` `v2.12+`, `trivy` `v0.58+` | `:latest` tags, `root` runtime containers (`UID 0`), `--privileged`, Docker Content Trust |
| **02** | CI/CD & Supply Chain | GitHub Actions, AWS OIDC Federation (`id-token: write`), Anchore `syft`, Sigstore `cosign`, `vale`, `markdownlint-cli2` | Static `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`, `@main` action refs, `pull_request_target` with untrusted checkout |
| **03** | K8s Core & Compute | Kubernetes `v1.36+`, `etcd` `v3.5+`, CoreDNS, `kube-proxy` (`IPVS` / eBPF), `kind` | Missing `requests`/`limits`, missing `livenessProbe`/`readinessProbe`, default `automountServiceAccountToken: true` when unused |
| **04** | K8s Storage & Routing | Kubernetes `v1.36+`, CSI Drivers, `Gateway API v1` (`gateway.networking.k8s.io/v1`), Cilium `v1.16+` / Calico `v3.29+`, RBAC, PSA (`restricted`) | Wildcard `"*"` RBAC verbs/resources, flat unsegmented namespaces, legacy `PodSecurityPolicy` (removed) |
| **05** | K8s Resilience & Ops | Kubernetes `v1.36+`, `autoscaling/v2` HPA, VPA, `policy/v1` PDB, `topologySpreadConstraints` | `BestEffort` production pods, unguarded single-replica deployments, solving chaos labs via AI |
| **06** | K8s Packaging | Helm `v3.16+` (OCI registries, `values.schema.json`), Kustomize `v5.5+` (bundled in `kubectl`), `--post-renderer` | Unvalidated `values.yaml` allowing `:latest`, hardcoded mutable ConfigMap names without hash suffixes |
| **07** | Amazon EKS | Amazon EKS `v1.36+`, AWS VPC CNI (Prefix Delegation), EKS Pod Identity / IRSA, Karpenter `v1` (`karpenter.sh/v1`), AWS Load Balancer Controller `v2.11+` | Cluster Autoscaler (superseded by Karpenter v1 here), IMDSv1 (`http_tokens = optional`), wildcard IAM roles |
| **08** | GitOps & Observability | Argo CD `v3.6+`, `kube-prometheus-stack`, Grafana `v13`, Loki `v3`, Tempo `v3.1`, **Grafana Alloy / OpenTelemetry Collector** | **Promtail (EOL — strictly forbidden)**, push-based `kubectl apply` from CI, un-correlated logs without `trace_id` |
| **09** | Infrastructure as Code | Terraform `v1.15+`, S3 + KMS + DynamoDB locking (`use_lockfile` / DynamoDB), `checkov`, OPA/`conftest`, `terraform-docs` | Local `.tfstate`, unencrypted S3 state, list-index `count` for stateful infra, `0.0.0.0/0` SSH/RDP ingress |
| **10** | Immutable Golden Images | HashiCorp Packer `v1.16+` (**HCL2 `*.pkr.hcl` only**), Ansible `v14`, CIS Benchmarks, Amazon Linux 2023 / Ubuntu 24.04 LTS | **Legacy Packer JSON (`*.json` — strictly forbidden)**, mutable SSH pet patching in production, `PermitRootLogin yes` |

## 2. Universal Zero-Trust Invariants

1. **Immutability:** Every container image, Helm chart, GitHub Action, and Terraform module pins an exact semantic version or cryptographic digest (`@sha256:...`).
2. **Least Privilege:** Workloads execute as non-root (`UID >= 1000` or `65532`), drop all Linux capabilities (`ALL`), mount `readOnlyRootFilesystem: true`, and assume scoped short-lived credentials via OIDC, EKS Pod Identity, or IRSA.
3. **Observability Parity:** Every HTTP service exposes `/healthz`, `/readyz`, Prometheus `/metrics`, structured JSON logs ingested by **Grafana Alloy** into **Loki v3**, and W3C `traceparent` spans exported to **Tempo v3.1**.
4. **Documentation Parity:** No infrastructure change merges without updating its corresponding `docs/` ADR, Architecture Doc, Packaging Guide, PRR, Runbook, Module Guide, or Handover Whitepaper.
