# 0trust-lab3-agent-sample

Read-only sample enterprise AI agent repository used by **0trust.dev Lab 3** (`c2pig/0trust-lab-secops-resilience`).

- `prompts/erp-support-system.yaml`: System prompt & tool policy for `agent-erp-support-01`.
- `cyclonedx-aibom.json`: CycloneDX 1.6 AI-BOM pinning model digest, system prompt SHA-256, and MCP schema hash.
- Open PRs demonstrate:
  - **PR #1 (`feat/refund-triage-v142`)**: Unpinned prompt drift (`CUST-CANARY-999` + `unlimited_recursive_tool_loop`).
  - **PR #2 (`release/q4-attested-v142`)**: Hash-pinned release with Sigstore Cosign OIDC & Rekor transparency log attestation.
