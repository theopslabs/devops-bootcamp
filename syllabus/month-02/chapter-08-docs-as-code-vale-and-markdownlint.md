# Month 2 — Chapter 8: Docs-as-Code with Vale & `markdownlint-cli2`

- **Parent Volume:** [Month 2 Handbook Index](../month-02.md)
- **Mandatory Deliverable:** [Runbook 002: CI/CD Pipeline Operations](../../docs/runbooks/002-cicd-pipeline-operations.md)

---

## 1. Learning Objectives

1. **Enforce Structural Markdown AST Rules (`markdownlint-cli2`):** Parse CommonMark via `markdown-it` tokens to enforce heading increments (`MD001`), fenced code language tags (`MD040`), consistent list markers (`MD004`), and valid tables (`MD055`/`MD056`).
2. **Enforce Prose & Domain Style (`Vale`):** Catch ambiguous filler words ("simply", "just", "obviously"), passive voice, and deprecated stack terminology (e.g., EOL `Promtail`, legacy Packer JSON) via `.vale.ini`.
3. **Gate Code Merges on Updated Specifications (`write-the-docs-gate`):** Block infrastructure PRs that modify workflows/Terraform/Kubernetes YAML without updating the corresponding `docs/` ADR or Runbook.

---

## 2. Annotated `.vale.ini` & Docs Quality Gate Workflow

```ini
# NON-DEFAULT: Point StylesPath to repo-local rules so CI and editors enforce identical checks.
StylesPath = .vale/styles
MinAlertLevel = suggestion

[*.md]
BasedOnStyles = Bootcamp
```

```yaml
name: Docs-as-Code Quality Gate
on:
  pull_request:
    paths: ["**/*.md", ".markdownlint.yaml", ".vale.ini"]
permissions:
  contents: read
jobs:
  lint-docs:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
      - uses: DavidAnson/markdownlint-cli2-action@b4c9feab76d80225259a111ad9c4c2f92c896a3b # v19.0.0
        with:
          globs: |
            docs/**/*.md
            syllabus/**/*.md
            README.md
      - uses: errata-ai/vale-action@86d80f685f422284546b77f86e6858285b9a32f9 # v2.1.1
        with:
          files: '["docs", "syllabus", "README.md"]'
          fail_on_error: true
```

- **Reference:** Vale Documentation (<https://vale.sh/docs/>) | markdownlint-cli2 (<https://github.com/DavidAnson/markdownlint-cli2>)
