# Month 2 — Chapter 2: Deterministic Pipelines, SHA Pinning & Injection Defense

- **Parent Volume:** [Month 2 Handbook Index](../month-02.md)
- **Mandatory Deliverable:** [Runbook 002: CI/CD Pipeline Operations](../../docs/runbooks/002-cicd-pipeline-operations.md)

---

## 1. Learning Objectives

1. **Eliminate Upstream Action Hijacks:** Pin every third-party action to its immutable 40-character Git commit SHA.
2. **Prevent Shell & File-Command Injection:** Defend against `${{ github.event.* }}` bash AST injection and `$GITHUB_ENV` / `$GITHUB_PATH` multiline injection.

---

## 2. Core Concepts & Injection Mechanics

- **40-Character SHA Pinning:** Mutable tags (`@v4`, `@main`) can be force-pushed if an upstream maintainer's account is compromised. Resolve exact commit SHAs via `git ls-remote https://github.com/actions/checkout.git refs/tags/v4.2.2^{}` and pair with a version comment.
- **Bash AST Injection:** GitHub Actions macro-substitutes `${{ github.event.pull_request.title }}` *before* handing the string to `/bin/bash -e`. Always bind untrusted metadata to `env:` variables (`PR_TITLE: ${{ github.event.pull_request.title }}`) so the kernel passes it via `execve(2)` `envp[]` rather than bash source code.
- **`$GITHUB_ENV` & `$GITHUB_PATH` Injection:** Writing unsanitized PR input into `$GITHUB_ENV` allows attackers to inject `LD_PRELOAD=/tmp/evil.so` or `NODE_OPTIONS`, hijacking every subsequent step in the job. Always use randomized heredoc delimiters (`EOF_$(openssl rand -hex 8)`).

---

## 3. Hands-On Verification & Exercise

```bash
# Scan workflows for floating tags, missing permissions, and script injection
checkov -d .github/workflows --framework github_actions
trivy config .github/workflows --severity HIGH,CRITICAL --exit-code 1
```

- **Exercise:** Convert a workflow using `@v4` and inline `${{ github.head_ref }}` in `run:` to 40-char SHA-pinned actions and `env:` indirection, then verify `checkov` passes cleanly.
