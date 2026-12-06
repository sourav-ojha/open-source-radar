# BureauCat

## Summary
A single-binary, AI-native project-management platform from Zerodha Tech (the engineering org behind India's largest stockbroker, confirmed via the repo README's "Made at Zerodha Tech" badge) — a self-hosted Jira/Linear/Monday/ClickUp/Plane alternative with Kanban boards, approval workflows, a hash-chained tamper-evident audit log, a built-in AI assistant (Anthropic/OpenAI/OpenRouter/Bedrock/local-model compatible), and an MCP server. Designed to also run fully air-gapped.

## Why I Should Care
Self-hosted Jira alternatives are a crowded, often-abandoned niche. This one is credible for a different reason than usual star/fork metrics: it is built and operated by a real production engineering team (Zerodha, known for Kite Connect and other fintech infrastructure), not an anonymous solo account — despite the project itself being early (v0.x) and thin on external GitHub engagement (99 stars, 1 subscriber, 8 forks, 0 open issues). The feature set (approval-workflow state machines, a hash-chained audit log, SSO, an AI assistant wired to multiple providers, an MCP server) is unusually complete for a pre-1.0 release.

## Problems It Can Remove
- Paying for Jira/Linear/Monday/ClickUp seat licenses for internal engineering or client-engagement tracking.
- Building a bespoke tamper-evident audit trail for any workflow that needs a sign-off/approval record.
- Running project tracking somewhere data genuinely cannot leave client infrastructure (air-gapped install, no telemetry).

## Practical Uses
- An internal Jira/Linear-style tracker for engineering work or MSSP client engagements, where the hash-chained audit log can double as compliance evidence.
- Approval-workflow-gated task states (e.g. "Approval Pending") for anything needing a sign-off trail before a state transition.
- Letting Claude Code/Codex manage tasks directly via the MCP server instead of a human relaying status updates.

## Product Opportunities
- The hash-chained audit log is a genuine differentiator worth studying for an MSSP admin-portal context — adaptable as a pattern for tamper-evident client-engagement logs.
- The single-binary + air-gapped install story is a reusable template for selling a security-conscious client an on-prem tool bundled with other deliverables.

## Agent / Automation Opportunities
Ships an MCP server so Claude Code, Codex, and other MCP clients can manage tasks via a personal access token. The built-in AI assistant files and updates tasks conversationally and asks before risky changes, and can be pointed at a local model (Ollama/vLLM/llama.cpp) for the air-gapped deployment path.

## Integration
Single Go binary (frontend and migrations embedded) plus Docker/ghcr.io images. Requires PostgreSQL and an S3-compatible bucket (e.g. Garage or RustFS) — not a zero-dependency deploy despite the single-binary framing. `docker compose up` gives a full dev environment (Go API, Nuxt dev server, Postgres, pgweb). Integration effort: **Low** — standard Docker/Postgres stack, nothing exotic.

## Architecture Notes
Go 1.25 + Echo v5 backend, Nuxt 4 (Vue 3.5) frontend, PostgreSQL 18 + sqlc, Tailwind v4 + shadcn-vue. The audit log is append-only with each entry SHA-256 hash-chained to the previous one and verifiable in one click — a pattern worth lifting independently of the rest of the tool.

## Maturity
Emerging: created 2026-02-26 (~9 months old), currently v0.19.0 — pre-1.0, expect schema/API churn. Thin external GitHub traction (1 subscriber, 8 forks) is offset by the credibility of the author org, but real-world adoption cannot be judged from the repo alone.

## License
AGPL-3.0. No seat limits or license server — SSO and the audit log are included, not paywalled. Fine for internal tooling; offering a modified version as a hosted service to others would trigger AGPL's source-disclosure obligation. No separate commercial license is advertised.

## Alternatives
- Jira, Linear, Monday, ClickUp — the paid SaaS this targets directly.
- Plane — established open-source Jira alternative.
- Already-catalogued Scrumboy — SQLite-based, zero-external-dependency, lighter-weight; pick Scrumboy for quick personal/small-team use, BureauCat for Postgres-backed approval workflows, SSO, and a compliance-grade audit trail.

## Risks / Limitations
- AGPL-3.0 — flagged per policy; fine for internal use, a blocker for reselling a modified hosted version without open-sourcing changes.
- Thin external GitHub traction (99 stars, 1 subscriber, 8 forks, 0 open issues) despite the credible author — too early to judge real-world adoption from the repo alone.
- v0.19.0 — pre-1.0, expect schema/API churn.
- Requires PostgreSQL plus an S3-compatible bucket, so it is not a zero-dependency single-binary deploy in practice.

## Recommendation
**PROTOTYPE** — the Zerodha pedigree and feature completeness (approval workflows, audit log, MCP server, AI assistant) justify a real trial despite thin external traction and pre-1.0 versioning. Worth running against one real internal project before deciding whether it replaces an existing Jira/Linear subscription.

## Change History
### 2026-12-06
Initial catalog entry.
