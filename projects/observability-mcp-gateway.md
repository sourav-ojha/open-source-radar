# observability-mcp

## Summary
A unified MCP observability gateway for AI agents: one MCP server connects to Prometheus, Loki and other backends through pluggable connectors, normalizes the data, adds cross-signal anomaly analysis and topology/blast-radius tools, and ships a web UI for configuration.

## Why I Should Care
It targets a very specific, well-documented pain point for agent-driven incident response: an agent debugging a production issue otherwise has to juggle N vendor query languages (PromQL, LogQL, etc.) one tool call at a time. This gateway gives it one normalized question instead. The author backs the pitch with a published, honestly-scoped benchmark rather than a bare marketing claim.

## Problems It Can Remove
- Writing and maintaining separate MCP wrappers per observability backend.
- An agent burning tokens/turns translating between vendor-specific query languages during root-cause analysis.
- Dumping raw metrics/log haystacks into an agent's context instead of pre-filtered, aggregated numbers.

## Practical Uses
- Wire Claude Code (or any MCP client) into a self-hosted Prometheus+Loki stack for one-shot incident triage.
- Use the topology/blast-radius tools to scope which services are actually affected before an agent proposes a fix.
- Front a client's monitoring stack (relevant to the MSSP/PTaaS work) with an agent-queryable incident assistant.

## Product Opportunities
Could be adapted to front his MSSP admin-portal's monitoring stack with an agent-queryable incident assistant for customers or internal ops.

## Agent / Automation Opportunities
This is the product: an MCP server exposing 12 read-only tools (`readOnlyHint: true` on every one), designed so agents get "numbers, not haystacks" via server-side filtering/aggregation.

## Integration
`npx @thotischner/observability-mcp` to start locally (UI on :3000); also ships as a Docker image (GHCR, cosign-signed, SBOM/SLSA provenance attestations) and a Helm chart. Low effort to try against an existing Prometheus/Loki stack.

## Architecture Notes
The notable claim is a reproducible benchmark (script included, `scripts/benchmark-rca.mjs`, run against a bundled k3s demo or an external OTel "Astronomy Shop" overlay) comparing a baseline 6-tool MCP surface against an 8-tool surface with `get_topology`/`get_blast_radius` added — measuring whether a small local model (8B, via Ollama) correctly identifies root cause. The README explicitly labels this "not a published score-card claim," with full methodology, prompt and scoring rule in-repo for independent verification — a stronger authenticity signal than most benchmark claims in this space.

## Maturity
Emerging. 7 stars / 1 fork at review time, single maintainer, but unusually thorough supply-chain engineering (cosign-signed images, CycloneDX/SPDX SBOMs, SLSA build provenance, an integration-test CI badge) for such a small project.

## License
Apache-2.0. No restrictions on commercial or SaaS use.

## Alternatives
- `grafana/mcp-grafana` — the official MCP server for Grafana, but Grafana-only, no cross-backend normalization or anomaly detection.
- IBM `mcp-context-forge` — a generic MCP gateway (already evaluated in this catalog), not observability-specific.

## Risks / Limitations
- Extremely small community and single-maintainer risk.
- Connector maturity beyond Prometheus/Loki is unclear.
- The depth of "cross-signal anomaly detection" is not independently verified beyond the README and benchmark doc.

## Recommendation
PROTOTYPE — worth wiring into an existing or test Prometheus/Loki setup to see whether the topology/blast-radius tools genuinely improve agent-driven triage, given the project's own benchmark is unusually honest about its scope.

## Change History
### 2026-12-07
Initial discovery and review. npm version 3.9.22.
