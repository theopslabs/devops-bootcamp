# Month 1 — Chapter 9: Hadolint AST & Trivy Scanning

- **Parent Volume:** [Month 1 Handbook Index](../month-01.md)
- **Mandatory Deliverable:** [ADR-001: Container Runtime & Base Image Selection](../../docs/adr/001-container-runtime-and-base-image.md)

---

## 1. Learning Objectives

1. **Enforce Dockerfile Static Hygiene (`hadolint`):** Catch unpinned `:latest` tags (`DL3006`), missing `USER` directives (`DL3002`), and unsafe shell pipes (`DL4006`) via Haskell AST + ShellCheck.
2. **Enforce Vulnerability & Misconfiguration Gates (`trivy`):** Run `trivy config` (IaC/Dockerfile/Compose) and `trivy image` (OS + language CVEs) with `--severity HIGH,CRITICAL --exit-code 1`.

---

## 2. Core Concepts & Scanner Internals

```mermaid
flowchart LR
  DF["Dockerfile / compose.yaml"] -->|"AST + ShellCheck"| HAD["hadolint (.hadolint.yaml)"]
  DF -->|"Rego Misconfig + Secret Regex"| TRIVY_C["trivy config"]
  IMG["Built OCI Image"] -->|"Layer Tar + dpkg/apk/Go BuildInfo"| TRIVY_I["trivy image --severity HIGH,CRITICAL"]
```

- **Why Both `hadolint` and `trivy` Are Required:** `hadolint` catches *build-script* anti-patterns (`apt-get` without `--no-install-recommends` or missing cleanup, `curl | sh` without `pipefail`) via ShellCheck, whereas `trivy` inspects *both* Compose/Kubernetes/Dockerfile misconfigurations (`privileged: true`, host mounts, leaked secrets) and compiled binary/OS CVEs (`CVE-*`) against NVD/OS advisories.

---

## 3. Hands-On Verification Commands & Exercise

```bash
hadolint Dockerfile
trivy config --severity HIGH,CRITICAL --exit-code 1 .
trivy image --severity HIGH,CRITICAL --exit-code 1 bootcamp/orders-api:1.0.0
```

- **Exercise:** Run `hadolint` and `trivy config` against an intentionally broken spec (`FROM ubuntu:latest`, `ENV API_SECRET=123`, `privileged: true`, `network_mode: host`) and map each emitted rule ID (`DL3006`, `DS002`, `AVD-DS-*`) to its kernel/security risk in ADR-001.

- **References:** Hadolint Rules (<https://github.com/hadolint/hadolint#rules>), Trivy Docs (<https://trivy.dev/latest/docs/>).
