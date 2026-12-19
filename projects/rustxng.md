# RustXNG

## Summary
Self-hosted metasearch and web-extraction infrastructure for humans and AI agents, written in Rust. Merges results from independent search providers into one ranked list, then fetches and extracts page content as structured Markdown/JSON. Runs as a single binary, speaks HTTP and MCP, and optionally maintains a local Tantivy-backed index (plus a Wikipedia-dump importer) so it can answer without any external provider calls.

## Why I Should Care
A SearXNG-style metasearch core rebuilt specifically for the agent-grounding use case rather than a human browser UI: MCP tools (`search`, `read_page`, `scrape_page`, `research`) ship out of the box, alongside real operational endpoints (`/healthz`, `/readyz`, `/metrics`) rather than a demo script.

## Problems It Can Remove
A correct multi-provider search aggregator plus a robots.txt-respecting, redirect-safe page-extraction layer with MCP wiring is a multi-week build; this ships it pre-solved with per-engine health reporting and pre-flight config validation.

## Practical Uses
- Self-hosted, privacy-respecting web search + page extraction for a coding agent, instead of a metered search API
- Ground a RAG pipeline's retrieval step in live web results without sending queries to a third-party SaaS
- Bounded crawl of a known site set into a local Tantivy index for fully offline agent research
- Structured Markdown+metadata extraction (`/scrape`) instead of a hand-rolled HTML-cleaning script
- Multi-stage `/research` endpoint for source-grounded answers with SSE/NDJSON streaming instead of a hand-built research-agent loop

## Product Opportunities
A self-hosted search/grounding backend behind an internal agent product avoids per-query SaaS search-API billing. Could also back a client-facing research or fact-grounding feature where response provenance (source URLs, extracted text) matters.

## Agent / Automation Opportunities
MCP server over stdio or Streamable HTTP with four read-only tools (`search`, `read_page`, `scrape_page`, `research`); official Rust, Python and TypeScript client SDKs for building on top of a running instance.

## Integration
Deployment: single binary (`cargo install rustxng` or release binary for Linux/macOS/Windows), official Docker image (multi-arch, loopback-bound by default), no external index required to start.
Interfaces: HTTP API, MCP server, CLI, Rust/Python/TypeScript SDKs.
Integration effort: **Low**

## Architecture Notes
Single Rust binary merging multiple independent search providers into one ranked, per-engine-health-annotated list, with a separate content-extraction layer (`/scrape`, `/crawl`, `/map`, `/extract`) turning pages into structured Markdown/links/records. Optional local index (Tantivy) decouples it from external providers entirely for a bounded, pre-crawled corpus.

## Maturity
Emerging, pre-1.0. GitHub API verified: AGPL-3.0, 1,030 stars, 85 forks, 2 subscribers, 6 open issues, created 2026-10-18, pushed 2026-12-19. crates.io: `rustxng` v0.70.1 (20 downloads — young). Contributors: sahenjp (288 commits, primary author) plus 6 other real human contributors (TKY-27, waylake, bluzername, souta-lab, konpan, wkd09) — a genuine small team, not a solo-author inflated-engagement signature.

## License
AGPL-3.0-or-later, confirmed via the repository's LICENSE file (not just the API's license field). **Flagged loudly**: running it internally as a grounding backend for your own agents carries no disclosure obligation, but self-hosting a modified version as a network service that others query (e.g. reselling search/grounding through a product) requires releasing source under AGPL or negotiating a separate license.

## Alternatives
- SearXNG — the Python project this is architecturally descended from; RustXNG is a from-scratch Rust rewrite aimed at agent/MCP use rather than human metasearch browsing
- Tavily / Exa — hosted, metered search-for-agents APIs; RustXNG trades their managed infrastructure for a free self-hosted binary, at the cost of needing your own provider keys/config
- fastCRW/crw (already catalogued) — narrower scrape/crawl-only tool without RustXNG's metasearch-provider-aggregation layer

## Risks / Limitations
- AGPL-3.0 — see License section
- Young project (created October 2026), pre-1.0 (v0.70.1); API surface may still shift
- Low subscriber count (2) despite 1,030 stars — community size is still small in absolute terms
- Metasearch quality depends entirely on which upstream providers are configured; no built-in index of its own unless you populate one

## Recommendation
**PROTOTYPE** (score 8.3/10) — worth standing up against one real agent-research workflow to evaluate result quality and extraction fidelity before depending on it; the AGPL license is fine for purely internal use but needs a second look before any resold/hosted use.

## Change History
### 2026-12-19
First discovered and reviewed. Verified via GitHub API and crates.io.
