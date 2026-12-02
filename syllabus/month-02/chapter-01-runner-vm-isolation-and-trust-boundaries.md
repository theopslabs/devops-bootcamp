# Month 2 — Chapter 1: Runner VM Isolation & Event Trust Boundaries

- **Parent Volume:** [Month 2 Handbook Index](../month-02.md)
- **Mandatory Deliverable:** [Runbook 002: CI/CD Pipeline Operations](../../docs/runbooks/002-cicd-pipeline-operations.md)

---

## 1. Learning Objectives

1. **Explain Ephemeral Runner VM Architecture:** Trace how GitHub-hosted microVMs isolate jobs, communicate outbound via HTTPS long-polling, and mint per-job `GITHUB_TOKEN` and OIDC credentials.
2. **Enforce Event Trust Boundaries:** Distinguish `pull_request` (read-only, zero fork secrets) from `pull_request_target` (base-branch write token + secrets) to prevent fork-PR secret exfiltration.

---

## 2. Core Concepts & Trust Architecture

```mermaid
sequenceDiagram
  participant FORK as External Fork PR (Untrusted)
  participant BROKER as GitHub Actions Broker
  participant PR_VM as Ephemeral VM (pull_request)
  participant MAIN_VM as Protected VM (main / environment:prod)

  FORK->>BROKER: Open PR
  BROKER->>PR_VM: Outbound Long-Poll Dispatch (GITHUB_TOKEN=read, secrets=EMPTY)
  Note over PR_VM: Safe: Untrusted PR code cannot access cloud secrets
  BROKER->>MAIN_VM: Merge to main (id-token: write)
  Note over MAIN_VM: VM destroyed immediately after job exit
```

- **Outbound Long-Poll Broker:** The `Runner.Listener` inside the ephemeral Hyper-V/Firecracker VM polls `pipelines.actions.githubusercontent.com` over TLS—zero inbound firewall ports are opened.
- **`pull_request` vs. `pull_request_target`:** `pull_request` checks out an isolated merge commit with zero secrets for fork PRs. `pull_request_target` runs in the `main` branch context with full `secrets.*` and write `GITHUB_TOKEN`—combining it with `ref: ${{ github.event.pull_request.head.sha }}` grants external attackers instant RCE inside a secret-bearing runner!

---

## 3. Best Practices, Anti-Patterns & Exercise

- **Best Practice:** Clamp root `permissions: contents: read` on every workflow and use `pull_request` for all lint/build/test jobs.
- **Anti-Pattern:** Running `make test` or `terraform plan` inside `on: pull_request_target` after checking out the PR head commit.
- **Exercise:** Audit `.github/workflows/ci-quality-gate.yml` and map every `permissions:` block to its minimal required GitHub App scope.

- **Reference:** GitHub Actions Security Hardening: <https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions>
