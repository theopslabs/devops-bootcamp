# Month 2 — Chapter 3: Reusable Workflows, Matrix Builds & Cache Security

- **Parent Volume:** [Month 2 Handbook Index](../month-02.md)
- **Mandatory Deliverable:** [Runbook 002: CI/CD Pipeline Operations](../../docs/runbooks/002-cicd-pipeline-operations.md)

---

## 1. Learning Objectives

1. **Centralize Pipelines with `workflow_call`:** Design typed inputs/outputs and multi-architecture (`amd64`/`arm64`) matrices with `fail-fast: false`.
2. **Prevent Cache Poisoning:** Understand GitHub's `10 GB` `zstd` cache LRU/prefix matching and isolate BuildKit `type=gha` scopes.

---

## 2. Core Concepts & Annotated Reusable Matrix Workflow

Under the hood, `actions/cache` and `type=gha` compress trees with `zstd`, store chunks in Azure Blob SAS URLs up to **10 GB per repo** (7-day LRU eviction), and perform longest-prefix `restore-keys` matching. Feature branches can read `main`'s cache, never write to `main`—provided you isolate `scope=${{ matrix.platform }}-${{ github.ref_name }}`.

```yaml
name: Reusable Multi-Arch Deterministic Build
on:
  workflow_call:
    inputs:
      image-name: { required: true, type: string }
      image-tag: { required: true, type: string }
    outputs:
      digest: { value: ${{ jobs.build-matrix.outputs.digest }} }
permissions:
  contents: read
jobs:
  build-matrix:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    outputs:
      digest: ${{ steps.build.outputs.digest }}
    strategy:
      # NON-DEFAULT: Keep sibling legs running when one architecture fails for full diagnostics.
      fail-fast: false
      matrix:
        platform: [linux/amd64, linux/arm64]
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
      - uses: docker/setup-qemu-action@49b3bc8e6bdd4a60e611645a128c9a8532b15c13 # v3.2.0
      - uses: docker/setup-buildx-action@c47758b77c9736f4b2ef60d56f6c12d642eeea2c # v3.7.1
      - id: build
        uses: docker/build-push-action@ca877d9245402d1537745e0e356eab47c3520991 # v6.10.0
        with:
          context: .
          platforms: ${{ matrix.platform }}
          push: false
          tags: ${{ inputs.image-name }}:${{ inputs.image-tag }}
          cache-from: type=gha,scope=${{ matrix.platform }}-${{ github.ref_name }}
          cache-to: type=gha,mode=max,scope=${{ matrix.platform }}-${{ github.ref_name }}
```

- **Reference:** Reusable Workflows: <https://docs.github.com/en/actions/sharing-automations/reusing-workflows>
