# Ant AI Vision

## Summary
Self-hosted, open-source agent observability and diagnostics platform: traces, token usage/cost, tool and MCP calls, memory, and skill loads across agent sessions, with a built-in trace-comparison view, release-regression checks, and Langfuse-SDK compatibility. Jointly developed by Ant Group's observability team and OceanBase.

## Why I Should Care
Any agent-facing feature or internal tool eventually needs an answer to "why did this run take longer / cost more / fail compared to a similar one." Ant AI Vision ships that as a self-hosted, Langfuse-SDK-compatible drop-in, with MCP- and skill-level observability that general LLM tracers don't model, backed by two real engineering teams rather than a weekend project.

## Problems It Can Remove
Building bespoke tracing, token-cost accounting, and run-comparison tooling in-house for any agent system in a product or internal workflow — normally a multi-week investment once you need more than raw logs.

## Practical Uses
- Compare two runs of the same task side by side to see what retried, or where token usage spiked
- Track MCP tool/resource/prompt calls grouped by server and tool, with latency, error rates, and argument-rejection detail
- Recalculate a past run's cost using the model pricing that was in effect at the time, without rerunning the agent
- See which skills loaded in a session and distinguish reported tool calls from calls inferred from execution records

## Product Opportunities
Drop-in observability layer for any agent-facing feature shipped inside a product, instead of building tracing and cost estimation in-house — directly relevant if an MCP server or agent workflow ever becomes customer-facing.

## Agent / Automation Opportunities
Collection plugins for Codex, Claude Code, and OpenClaw instrument everyday agent sessions with no app-level code changes; OTel-based instrumentation covers LangGraph, Deep Agents, and Go/Eino for custom agent builds. MCP-call observability treats the agent-to-tool-server interaction as a first-class signal, not just LLM calls generally.

## Integration
Deployment: a single-command "personal all-in-one" deploy skill for local use, or Docker/Kubernetes for team deployment.
Interfaces: Web dashboard, Langfuse-compatible SDK, OpenTelemetry export, MCP-observability, coding-agent collection plugins.
Integration effort: **Low** — existing Langfuse SDK instrumentation or a collection plugin gets data flowing without rewriting instrumentation.

## Architecture Notes
Ships an explicit, maintained comparison page against Langfuse rather than only a feature list — a good sign of a team that understands its own differentiation (MCP/skill-call observability, pricing-aware historical cost recalculation) rather than just cloning a competitor's surface.

## Maturity
Emerging. Created 2026-11-13 (~1 month old as a public repo), 71 stars, 21 forks, latest release v0.7.1 (2026-12-10). Feature work is still tracked against explicit 0.8 ("Tick," features) and 0.9 ("Tock," stability) milestones — not yet declared stable. Contributors are real and distributed (webup 79, knqiufan 41, XiaoFeiASK 21, sc-source 20, and more) rather than a single-author pattern, consistent with a company-backed team rather than a solo project.

## License
Apache-2.0. No restrictions on commercial use or embedding.

## Alternatives
Langfuse (mainstream, general LLM tracing — not catalogued per this radar's policy, but ai-vision explicitly markets against it). Laminar (catalogued) — general LLM call tracing without MCP/skill-call specifics. Opslane (catalogued) — on-call/alerting focus, a different problem from agent trace diagnostics.

## Risks / Limitations
- Very new as an independent public repo (created 2026-11-13) — still building a track record outside its parent org's internal use
- Stability milestones (0.8/0.9) not yet reached — expect breaking changes
- Evaluated via README/docs; storage/retention behavior at real production scale not independently verified

## Recommendation
**PROTOTYPE** — worth instrumenting one agent workflow (a Claude Code or Codex session, or a custom MCP server) to see the trace/cost data quality before depending on it for anything beyond personal debugging.

## Change History
### 2026-12-20
Discovered and reviewed. GitHub API verified: Apache-2.0, 71 stars, 21 forks, 0 subscribers, created 2026-11-13, pushed 2026-12-20, archived:false, latest release v0.7.1 (2026-12-10). Contributors distributed across multiple real individuals, not a single-author commit pattern.
