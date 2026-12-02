# 10-Month DevOps Engineering Handbook

A systems-first, documentation-driven **10-Month DevOps Engineering Handbook** built around **"Write the Docs" (Documentation-Driven Engineering)** and enforced by a strict, symlink-synchronized **Multi-Agent AI Harness** (`AGENTS.md`, `CLAUDE.md`, `.agent/rules/ai-harness.md`) plus an automated GitHub Actions CI Quality Gate.

## Repository Architecture

- **Progress Tracker:** [PROGRESS.md](PROGRESS.md)
- **AI Harness (Single Source of Truth):** [AGENTS.md](AGENTS.md) (symlinked to [CLAUDE.md](CLAUDE.md) and [.agent/rules/ai-harness.md](.agent/rules/ai-harness.md))
- **CI Quality Gate:** [.github/workflows/ci-quality-gate.yml](.github/workflows/ci-quality-gate.yml) (`markdownlint`, `vale`, `hadolint`, `checkov`, `trivy`, `write-the-docs-gate`)
- **Pinned Stack Reference:** [docs/reference/tech-stack-specs.md](docs/reference/tech-stack-specs.md)

## 10-Volume Deep-Dive Handbook & Mandatory "Write the Docs" Gates

| Month | Handbook Volume | Mandatory Deliverable (`docs/`) | Status |
| :--- | :--- | :--- | :--- |
| **01** | [Linux Kernel & Container Internals](syllabus/month-01.md) | [001-container-runtime-and-base-image.md](docs/adr/001-container-runtime-and-base-image.md) | Available |
| **02** | [CI/CD Internals & Cryptographic Supply Chain](syllabus/month-02.md) | [002-cicd-pipeline-operations.md](docs/runbooks/002-cicd-pipeline-operations.md) | Available |
| **03** | [Kubernetes Control Plane & Packet-Level Networking](syllabus/month-03.md) | [003-k8s-control-plane-and-networking.md](docs/architecture/003-k8s-control-plane-and-networking.md) | Available |
| **04** | [Storage Internals, Gateway API & Zero-Trust CNI](syllabus/month-04.md) | [004-zero-trust-networking-and-storage.md](docs/architecture/004-zero-trust-networking-and-storage.md) | Available |
| **05** | [K8s Scheduler Internals, Linux OOM & Chaos Debugging](syllabus/month-05.md) | [005-k8s-incident-post-mortems.md](docs/runbooks/005-k8s-incident-post-mortems.md) | Available |
| **06** | [Configuration Engines: Helm v3 & Kustomize Internals](syllabus/month-06.md) | [006-chart-and-overlay-packaging-guide.md](docs/guides/006-chart-and-overlay-packaging-guide.md) | In Progress (Ch 1–3/15) |
| **07** | Amazon EKS & AWS Cloud-Native Internals (`month-07.md`) | `docs/prr/007-eks-production-readiness-review.md` | Pending |
| **08** | GitOps Reconciliation & Telemetry Internals (`month-08.md`) | `docs/runbooks/008-slo-and-incident-triage-guide.md` | Pending |
| **09** | Terraform Engine Internals & Policy-as-Code (`month-09.md`) | `docs/modules/009-terraform-module-and-blast-radius-guide.md` | Pending |
| **10** | Immutable Infrastructure, Kernel Hardening & Capstone (`month-10.md`) | `docs/whitepaper/010-system-handover-whitepaper.md` | Pending |
