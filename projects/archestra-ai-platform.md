# Archestra

## Summary
A self-hostable "secure AI platform": one LLM gateway (cost limits, virtual API keys, dynamic
routing), one MCP gateway (OAuth On-Behalf-Of, private registry, Kubernetes-native orchestrator),
an agent runtime with sub-agent delegation and sandboxed code execution, an A2A gateway, a RAG
knowledge base, and enterprise SSO/RBAC/secrets management with OpenTelemetry/Prometheus
observability built in.

## Why I Should Care
Consolidates an LLM gateway, MCP gateway/registry/orchestrator, agent runtime, and enterprise
identity into one self-hosted platform — each of those pieces is individually a multi-week build.
The OAuth On-Behalf-Of model for MCP tools (so a shared tool runs as the calling user, not a
shared service account) is directly relevant to an MSSP admin-portal context.

## Problems It Can Remove
SSO/RBAC, MCP OAuth On-Behalf-Of, and "Lethal Trifecta" guardrails are the kind of
security-sensitive plumbing worth not re-deriving, especially given the MSSP-adjacent use case.

## Practical Uses
- One token/one URL for Claude Code, Codex and Cursor across a team instead of distributing raw
  provider API keys
- Private MCP registry plus OAuth On-Behalf-Of so a shared MCP tool runs as the calling user —
  directly relevant to an MSSP admin-portal context
- Migration path for teams already running "dangerous single-tenant agents" (its own framing)
  like Claude Cowork or OpenClaw who need SSO/RBAC/cost limits wrapped around them

## Product Opportunities
Could be the control-plane layer behind an internal AI-assistant offering for an MSSP's own staff
or client-facing portal, given its SSO/RBAC/secrets-management scope.

## Agent / Automation Opportunities
Its agent runtime supports scheduled/email/webhook-triggered agents with sub-agent delegation and
reusable skills — usable as the orchestration layer rather than something to wrap.

## Integration
Deployment: Docker (single-container quickstart), Kubernetes (MCP orchestrator operator),
self-hosted
Interfaces: REST (LLM/MCP gateway), web chat UI, MCP, Slack/MS Teams/email triggers, webhook A2A
Integration effort: **Medium** — Docker quickstart is simple; the full MCP-orchestrator/Kubernetes
feature set is a bigger lift.

## Architecture Notes
Bundles an LLM proxy, an MCP gateway/registry, an agent runtime, and identity/observability into
one platform rather than composing them from separate open-source pieces — worth studying even if
not adopted wholesale, as a reference for how those pieces should fit together.

## Maturity
Emerging — 4,476 stars, 17 subscribers, 54 open issues, created 2025-07-15 (~17 months old).
Forks (1,229) are unusually high relative to stars (~27%), consistent with people forking to
self-host/customize a platform rather than an inflated-engagement pattern, but still worth a
second look before trusting it at production scale.

## License
AGPL-3.0 (core) + separate Enterprise license — **flagged loudly**: running a modified version as
a network service obligates source disclosure under AGPL; an Enterprise tier exists for teams
that need to avoid that obligation. Fine to self-host internally; needs legal review before
embedding in a redistributed or hosted commercial product.

## Alternatives
- IBM/mcp-context-forge (already evaluated)
- Ratel (already catalogued, narrower trace-focused scope)
- Rolling your own LLM proxy + MCP registry from separate open-source pieces

## Risks / Limitations
- AGPL-3.0 core — see License above
- Broad enterprise-platform scope for a mid-sized, ~17-month-old project
- Depends on Docker/Postgres/Kubernetes for the full feature set — not a drop-in CLI

## Recommendation
**PROTOTYPE** (score 7.7/10) — worth testing as an MCP/LLM gateway given the AGPL license and
platform scope, not yet a "just install it" USE NOW for a solo developer.

## Change History
### 2026-12-09
First discovered and reviewed. GitHub API verified: license metadata reports NOASSERTION but
LICENSE.md states AGPL 3.0 / Enterprise dual license; 4,476 stars, 1,229 forks, 17 subscribers,
54 open issues, created 2025-07-15, pushed 2026-12-09, not archived.
