# GroktoCrawl

## Summary
A self-hosted, MIT-licensed web data platform compatible with the Firecrawl v2 API surface:
scraping, crawl/map jobs, search, structured extraction, browser automation, monitors, semantic
retrieval (Qdrant by default, optional PostgreSQL/pgvector), an autonomous research agent, and
an MCP server — all in one Docker Compose deployment.

## Why I Should Care
Adds an autonomous research agent, monitors, and a semantic retrieval layer on top of
Firecrawl-API compatibility, which the already-catalogued fastCRW/crw (a lighter single Rust
binary) doesn't attempt. The two serve genuinely different weight classes of the same niche —
useful to know which to reach for.

## Problems It Can Remove
Replaces a metered Firecrawl/Tavily subscription for teams that want to keep scraping/crawl
data and model choice under their own control, and replaces hand-wiring scraping + a vector
index + an agent loop into one stack.

## Practical Uses
- Point an existing Firecrawl-integrated app at a self-hosted instance instead of the metered
  API (drop-in, same request shape).
- Run an autonomous research agent against a self-controlled crawl/search stack instead of a
  hosted agent product.
- Maintain a self-hosted semantic index (crawl + embed + retrieve) for internal web research
  without sending data to a third party.

## Product Opportunities
Web-research/crawl backbone for an agent-driven product feature that needs to run on
infrastructure Sourav controls rather than a third-party API.

## Agent / Automation Opportunities
Ships an MCP server directly, plus a built-in autonomous research agent — usable as an
agent-callable tool for crawling/search/extraction rather than just a scraping API.

## Integration
Docker Compose, with a `fixture` profile for a credential-free local demo and a production
profile that needs an OpenAI-compatible LLM endpoint, a Brave Search API key, and API
authentication. Medium effort — several services to configure versus a single binary.

## Architecture Notes
Research memory keeps full artifacts in Valkey and defaults to Qdrant for vector lookup, with
an opt-in migration path to PostgreSQL/pgvector; a separate semantic page index has its own
PostgreSQL-only mode after a backfill. Positioned explicitly as "local-first, observable,
model-flexible" infrastructure for teams that want agentic research without surrendering data,
infra, or model choice to a vendor.

## Maturity
Emerging: created 2026-05-21, 90 stars, 14 forks, ~10 contributors (including dependabot/
github-actions/codex-attributed commits). Production-hardening of the heavier pieces (research
agent, monitors) is unverified beyond the project's own fixture-mode smoke test.

## License
MIT, confirmed via LICENSE — no restriction.

## Alternatives
- Firecrawl, Tavily (hosted, assumed known) — the paid services this is API-compatible with.
- **fastCRW/crw** (already catalogued) — a much lighter single Rust binary covering the same
  API-compat niche without the vector DB/agent/monitor layer. Pick fastcrw for a simple drop-in
  replacement; GroktoCrawl for a fuller self-hosted research platform.

## Risks / Limitations
- Heavier operational footprint than fastcrw — multiple services (LLM provider, Brave search
  key, vector DB) to configure and keep running.
- Emerging project — the research agent and monitor features in particular are unverified in
  production use.
- Requires a Brave Search API key and an OpenAI-compatible LLM endpoint for production — not a
  zero-dependency deploy.

## Recommendation
PROTOTYPE — worth the fixture-profile smoke test to see whether the fuller platform earns its
extra operational weight over fastcrw for a specific research-agent use case.

## Change History
### 2026-12-13
First catalogued. Discovered via GitHub search/repositories during a slot-5 run; evaluated
alongside the already-catalogued fastCRW/crw for differentiation.
