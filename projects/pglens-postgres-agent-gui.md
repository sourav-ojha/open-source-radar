# pglens

## Summary
A self-hosted, MIT-licensed pgAdmin alternative: a fast local web UI for browsing,
filtering, editing, and charting PostgreSQL data, with schema visualization and
diff/migration generation — plus a `pglens mcp` mode that gives coding agents read-only
database access with a human-approval queue for any write.

## Why I Should Care
Postgres is already in the stack. pglens is a single-command replacement for pgAdmin
that's also the one database GUI reviewed this run with a built-in, write-gated MCP mode
for coding agents — letting an agent inspect schema and data freely without being
trusted to mutate it unsupervised.

## Problems It Can Remove
Replaces pgAdmin for day-to-day data/schema work, a separate schema-diff/migration tool,
and ad hoc copy-pasting of query results into an agent's context.

## Practical Uses
- Day-to-day table browsing, filtering, and inline editing instead of pgAdmin.
- `pglens mcp` for Claude Code/Cursor/Codex: the agent reads schema and data directly;
  any write it proposes waits on an "Agent requests" page until approved.
- Generate forward/backward migrations from a schema diff between two connections, with
  destructive statements flagged.
- Export an ER diagram (SVG/Mermaid) for documentation or onboarding.
- AI mode (Beta): ask a question in plain English, review the generated SQL before
  running it — bring your own Anthropic/OpenAI key, or run fully local via Ollama.

## Product Opportunities
None directly — this is developer tooling, not a product building block.

## Agent / Automation Opportunities
`pglens mcp` is the direct agent-facing surface: read-only schema/data access plus a
write-approval queue, purpose-built for Claude Code, Cursor, and Codex.

## Integration
One-line install script (`curl -fsSL https://pglens.org/install.sh | bash`, bundles Node
if missing) installed under `~/.pglens`; an npm package mirrors the same release but the
maintainer recommends the install script since GitHub is the primary distribution
channel. Binds to `127.0.0.1` only by default, with a per-install auth token and
OS-keychain-backed secrets.

## Architecture Notes
The no-code UI never sends raw SQL fragments — structured specs are turned into
parameterized queries server-side, with a "Show SQL" disclosure on every no-code action.
Advanced mode is a schema-aware Monaco editor with transaction mode and idle
auto-rollback. Worth noting as a reasonable default posture for a tool that's explicitly
designed to also be driven by an AI agent.

## Maturity
Emerging, with steady incremental releases (the README's "New in 3.6" AI SQL mode note,
now at v3.9.1). Created 2025-11-13 (~14 months old) but only 24 stars, 0 subscribers, 4
forks — a real hidden-gem signal given the feature surface, but thin community evidence.
Single apparent maintainer.

## License
MIT — no restrictions on commercial use, redistribution, or embedding.

## Alternatives
- pgAdmin — heavier, no agent integration.
- TablePlus/DBeaver — not self-hosted as a service, no MCP mode.
- LibreDB Studio (catalogued) — broader database-tooling scope, different focus.
- Bare read-only Postgres MCP servers — no full GUI alongside the agent access.

## Risks / Limitations
- Thin community signal (24 stars after 14 months) despite the feature completeness —
  worth a sanity check on a non-critical database before trusting it on anything
  production-adjacent.
- AI mode sends schema/question to a third-party model unless run fully local via Ollama.
- Single apparent maintainer; no stated governance or succession plan.

## Recommendation
USE NOW — try it as the default local Postgres GUI on the next project, and point
`pglens mcp` at a dev database to see the write-approval queue in practice before judging
whether it changes agent-assisted database work.

## Change History
### 2027-01-01
Discovered and catalogued. v3.9.1, 24 stars, 4 forks.
