# TMA1

## Summary
Local-first observability for LLM coding agents (Claude Code, Codex, Copilot CLI, OpenCode, and any app emitting OTel GenAI traces), backed by an embedded GreptimeDB. It records every LLM call on the machine, then feeds a context block plus MCP tools back into the agent's own next turn, alongside a local dashboard for cost, latency, tool activity, session replay and ad hoc SQL. One binary, no Docker, no cloud account.

## Why I Should Care
This is directly applicable to how Sourav already works with coding agents — it answers "what did my agent actually do, and what did it cost" without standing up any infrastructure, and it feeds that information back into the agent's own loop automatically (build-broken status, session activity, anomalies) rather than requiring a manual status check each turn.

## Problems It Can Remove
- A manual habit of re-checking "is the build broken" or "what changed this session" before continuing an agent conversation
- The need for a cloud LLM-observability account (Langfuse/Helicone-style) just to see token cost and latency for local agent sessions
- Ad hoc digging through raw JSONL transcripts to compare why one session cost more or failed more tool calls than another

## Practical Uses
- Background service that silently records every Claude Code / Codex session on the machine
- On-demand comparison of two sessions (tokens, cache hit share, tool failures, compaction events)
- Keyword search across every recorded session via the MCP server, from inside another agent conversation
- SQL over raw trace tables for one-off cost/behavior analysis

## Product Opportunities
The local-only, no-cloud-account architecture is a reasonable reference pattern for a privacy-conscious "agent usage" feature inside an internal tool, should one ever be needed.

## Agent / Automation Opportunities
Ten MCP tools plus native Claude Code/Codex hooks wire directly into an existing coding-agent workflow with no bridging code — the single most directly actionable integration point in today's digest.

## Integration
One-line install script registers it as a background service; dashboard runs locally on port 14318. `TMA1_ADAPTER` selects which agent(s) to hook (`claude-code`, `codex`, `all`).

## Architecture Notes
Embeds GreptimeDB for local storage rather than requiring an external time-series database. Reads OTel metrics/logs/traces plus native hooks and JSONL transcripts depending on the source, normalizing all of it into one local data model. Pricing is a static table checked against provider list prices on a given date — a deliberate, disclosed limitation rather than a live lookup.

## Maturity
Experimental — every release to date is a pre-release (v0.3.0-beta8 as of 2026-12-14), with new betas landing every few days.

## License
Apache-2.0, confirmed via LICENSE badge and file. No commercial-use restrictions.

## Alternatives
- Langfuse / Helicone — cloud-first LLM observability, heavier setup, not focused on feeding context back into the agent's own loop
- Claude Code's native OTel export + a self-hosted Grafana/Prometheus stack — more moving parts for the same local-only goal

## Risks / Limitations
- Pre-1.0, API/schema may still move between betas
- One dominant contributor (288 of ~325 commits) — bus-factor risk
- Cost estimates are pinned to a fixed pricing snapshot date and will drift without maintenance, as the README itself states

## Recommendation
USE NOW — low integration effort, directly usable today on the same machine already running Claude Code, and the agent-feedback-loop angle is the most novel idea in this niche seen in this catalog so far.

## Change History
### 2026-12-14
First catalogued. GitHub API verified: Apache-2.0, 125 stars, 16 forks, 13 open issues, created 2026-03-13, pushed 2026-12-14. Contributors include a Microsoft employee alongside the dominant author, suggesting some external validation despite the low (1) GitHub-reported subscriber count.
