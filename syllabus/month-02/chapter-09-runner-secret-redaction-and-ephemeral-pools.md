# Month 2 — Chapter 9: Runner Secret Redaction & Ephemeral Pools

- **Parent Volume:** [Month 2 Handbook Index](../month-02.md)
- **Mandatory Deliverable:** [Runbook 002: CI/CD Pipeline Operations](../../docs/runbooks/002-cicd-pipeline-operations.md)

---

## 1. Learning Objectives

1. **Understand Aho-Corasick Secret Masking Bypasses:** Explain why `Runner.Worker` log redaction (`***`) fails against `base64`, `xxd`, or character-split transforms.
2. **Enforce `--ephemeral` Self-Hosted Runner Pools:** Prevent cross-PR state persistence (`~/.docker/config.json`, `/tmp` payloads) using Kubernetes Actions Runner Controller (ARC) single-job ephemeral Pods.

---

## 2. Core Concepts & Threat Mechanics

- **How Log Redaction Works (and Fails):** `Runner.Worker` registers an in-memory Aho-Corasick string matcher over every `secrets.*` value and replaces exact literal matches with `***` before streaming stdout/stderr. Any trivial encoding (`echo "$AWS_SESSION_TOKEN" | base64` or `sed 's/./& /g'`) bypasses redaction completely and prints the secret in plain sight!
- **Why Persistent Self-Hosted Runners Are Dangerous:** Running a persistent `actions-runner` systemd service on a shared EC2 instance leaves `~/.docker/config.json`, Terraform `.terraform/` caches, `/tmp` files, and background processes from Job #1 accessible to Job #2. Production self-hosted runner pools must use `--ephemeral` mode (e.g., **Actions Runner Controller (ARC)** on Kubernetes), tearing down and recreating a fresh Pod + empty volume for every single job.

- **Reference:** Self-Hosted Runner Security & ARC: <https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners-with-actions-runner-controller/about-actions-runner-controller>
