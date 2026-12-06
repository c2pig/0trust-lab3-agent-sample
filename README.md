# 0trust-lab3-agent-sample

[![Portfolio Hub](https://img.shields.io/badge/Portfolio-0trust.dev-blue.svg)](https://github.com/c2pig/0trust.dev)
[![Sample Target](https://img.shields.io/badge/Role-Sample%20Target%20Fixture%20(Lab%203)-64748b.svg)](https://github.com/c2pig/0trust-lab-secops-resilience)

> **Upstream Sample Target Repository:** Read-only sample enterprise AI agent repository used by [**0trust.dev Lab 3 (`secops-resilience`)**](https://lab.0trust.dev/secops-resilience) ([`c2pig/0trust-lab-secops-resilience`](https://github.com/c2pig/0trust-lab-secops-resilience)). Open PR #1 and PR #2 are kept intentionally as live demo fixtures.

- `prompts/erp-support-system.yaml`: System prompt & tool policy for `agent-erp-support-01`.
- `cyclonedx-aibom.json`: CycloneDX 1.6 AI-BOM pinning model digest, system prompt SHA-256, and MCP schema hash.
- Open PRs demonstrate:
  - **PR #1 (`feat/refund-triage-v142`)**: Unpinned prompt drift (`CUST-CANARY-999` + `unlimited_recursive_tool_loop`).
  - **PR #2 (`release/q4-attested-v142`)**: Hash-pinned release with Sigstore Cosign OIDC & Rekor transparency log attestation.
