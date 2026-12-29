# 9RouterX

## Summary
9RouterX is a self-hosted LLM gateway written in Go, distributed as a single binary (also via npm and a GHCR Docker image). It routes Claude Code, Cursor, Codex, Cline, OpenCode, and other agent clients across 416 cataloged providers and 248 free models, with automatic failover, a "Token Saver" that compresses verbose tool output (`git diff`, test logs, `docker logs`) before it reaches the model, semantic/prompt-cache-aware routing, and per-key budgets/rate limits. It is an independent Go port/continuation of the Node-based 9Router project, SQLite-data-directory-compatible with it.

## Why I Should Care
This sits directly on the AI-agent-leverage axis: a single binary in front of Claude Code/Cursor/Codex that fails over between subscription accounts, API keys, and free/keyless models when one is rate-limited, and trims token spend on tool-heavy agent runs (README claims up to 40% on tool-heavy workloads — unverified independently). The only other LLM-gateway entry already in this catalog, Archestra, is AGPL-3.0 core plus a separate paid enterprise tier; 9RouterX is fully MIT and deliberately has no stack dependency (no Node/Python/Postgres/Redis).

## Problems It Can Remove
- A dropped-to-rate-limit coding-agent run that currently has no automatic fallback to a second account or provider.
- Hand-rolling per-project API-key budget enforcement for agent tooling.
- Re-sending the same verbose tool output to the model on every turn of a long agent session.

## Practical Uses
- Point `ANTHROPIC_BASE_URL`/`OPENAI_BASE_URL` at it from Claude Code/Cursor/Codex to get automatic multi-account/multi-provider failover.
- Use it as a cost backstop for agent-heavy workflows (this very radar's own coding-agent runs included) via per-key daily USD ceilings.
- Route cheap/free models for low-stakes agent tasks and reserve paid keys for the rest.

## Product Opportunities
Could be embedded as the internal LLM-routing layer behind an AI feature in a commercial product, given the single-binary/no-infra-dependency design — avoids building a bespoke provider-failover layer from scratch.

## Agent / Automation Opportunities
Exposes an MCP server and opt-in A2A routes directly; speaks OpenAI, Anthropic Messages, Responses API, embeddings, and Ollama-compatible protocols from one process, so it slots in front of nearly any existing agent client without client-side changes beyond a base-URL swap.

## Integration
`npm install -g 9routerx`, a one-line install script, prebuilt binaries for 5 targets, or Docker (GHCR). Embeds its own SQLite database and a Svelte dashboard in the binary — no external database or cache needed. Integration effort: **Low**.

## Architecture Notes
Single Go binary serving OpenAI-compatible Chat Completions, Anthropic Messages, Responses API, embeddings, model catalogs, and Ollama-compatible chat on one port, with an embedded SQLite datastore and dashboard. Notably, the README states the project itself is developed by a coding agent running on "SubQ Savant" — a meta point worth noting but not independently verifiable.

## Maturity
Emerging — created 2026-11-07, current release v1.13.0 (2026-12-24). 428 stars, 215 forks (high fork:star ratio suggests real forking/usage rather than inflated stars), real multi-contributor list including human contributors (`Wiliyantoro`, `kgwilly`, `lonely814`) alongside bot/CI commits. Active CI, npm package, and Docker image all confirmed live.

## License
MIT, confirmed via GitHub API. No commercial-use restrictions. Explicitly not affiliated with 9Router, OpenRouter, LiteLLM, or OmniRoute — using it still means being responsible for each upstream provider's own terms of service.

## Alternatives
LiteLLM, Archestra (already catalogued, AGPL-3.0 core + paid enterprise tier), OpenRouter (hosted, not self-hosted), the original Node-based 9Router it forks from. Differentiator: fully MIT, zero external infra dependency, and purpose-built around coding-agent clients specifically (Claude Code/Cursor/Codex/Cline/OpenCode) rather than general LLM-app routing.

## Risks / Limitations
- Six weeks old; the "9.7B tokens / 99.1K requests" self-reported development-process metrics in the README are unverifiable and should be read as marketing, not evidence of production maturity.
- Default local login password (`123456`) must be changed before any non-local exposure.
- Provider/model catalog freshness (416 providers, 248 free models) will need periodic reconfirmation as upstream APIs change.

## Recommendation
PROTOTYPE — worth testing as a gateway in front of existing Claude Code/Cursor usage to validate the failover and token-saving claims before relying on it for anything cost-critical.

## Change History
### 2026-12-29
Initial discovery and review. Slot 7 (experimental projects and hidden gems) run.
