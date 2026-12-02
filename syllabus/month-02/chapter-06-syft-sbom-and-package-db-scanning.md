# Month 2 — Chapter 6: Syft SBOM & Package-DB Scanning

- **Parent Volume:** [Month 2 Handbook Index](../month-02.md)
- **Mandatory Deliverable:** [Runbook 002: CI/CD Pipeline Operations](../../docs/runbooks/002-cicd-pipeline-operations.md)

---

## 1. Learning Objectives

1. **Trace Static SBOM Generation:** Explain how Anchore `syft` unpacks `lowerdir` layer tarballs (honoring OverlayFS `.wh.*` whiteouts) without booting the container.
2. **Catalog OS & Compiled Binary Metadata:** Understand how `syft` parses `/var/lib/dpkg/status`, `/lib/apk/db/installed`, and ELF-embedded Go `runtime/debug.BuildInfo` to emit `SPDX-JSON` and `CycloneDX`.

---

## 2. Core Concepts & Cataloger Internals

When a zero-day vulnerability (such as Log4Shell or `xz-utils`) breaks, security teams cannot afford to pull and unpack thousands of production images. Generating an **SBOM (Software Bill of Materials)** at build time creates a machine-readable dependency graph bound to each `@sha256:` digest:

```mermaid
flowchart LR
  IMG["OCI Image Tarball / Manifest (@sha256:)"] --> UNPACK["Layer Unpacker (Applies .wh.* Whiteouts)"]
  UNPACK --> OS["OS Catalogers (/var/lib/dpkg/status, /lib/apk/db/installed)"]
  UNPACK --> LANG["Language Catalogers (Go BuildInfo ELF, package-lock.json, Cargo.lock)"]
  OS --> OUT["SPDX-JSON / CycloneDX (Package URLs: pkg:golang/...)"]
  LANG --> OUT
```

- **How Syft Inspects Shell-Less Distroless Go Binaries:** Even when a `distroless/static` image has zero shell and zero package managers, the Go compiler embeds full module dependency versions (`github.com/...`, stdlib version, `CGO_ENABLED` flags) inside the ELF `.gopclntab` / `go.buildinfo` section. `syft` parses that ELF section directly—requiring zero runtime execution.

```bash
# Inspect embedded Go module dependencies directly inside a compiled static ELF binary
go version -m ./orders-api

# Generate an SPDX-JSON SBOM locally via Syft
syft ghcr.io/acme-org/orders-api@sha256:<digest> -o spdx-json=orders-api.spdx.json
```

- **Reference:** Anchore Syft Catalogers & SBOM Formats: <https://github.com/anchore/syft>
