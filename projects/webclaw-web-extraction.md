# webclaw

## Summary
Turns a URL into clean markdown/JSON/LLM-ready content: handles blocked pages, login
walls, empty app shells, and boilerplate-heavy HTML that a naive scrape returns raw.
Ships as a Rust CLI, MCP server, REST API, and SDKs, plus a self-hostable OSS server;
webclaw.io is the maintainers' hosted version of the same engine.

## Why I Should Care
Removes a recurring "strip this webpage down to clean text for an LLM" task that
otherwise means maintaining Readability/Cheerio-style heuristics by hand, with a
CLI/MCP/REST surface that drops straight into an existing coding-agent or RAG pipeline.

## Problems It Can Remove
Removes the need to hand-write boilerplate/nav/ad-stripping heuristics for web content
ingestion, and removes the usual "scraper returns raw HTML or an empty app shell" failure
mode for JS-heavy or login-walled pages.

## Practical Uses
- `webclaw https://example.com --format markdown` for a one-off clean extraction.
- MCP server (`npx create-webclaw`) wired into Claude Code/Cursor/Codex for "fetch and
  summarize this page" tasks.
- Mermaid diagram preservation/recovery when scraping technical documentation sites into
  an internal knowledge base.
- Self-host the OSS server for a document-ingestion pipeline where sending URLs to a
  third-party hosted API is not acceptable.

## Product Opportunities
A self-hosted URL-to-clean-markdown step is a natural building block for any internal
docs/knowledge-base or RAG feature — avoids writing and maintaining boilerplate-stripping
heuristics in-house.

## Agent / Automation Opportunities
MCP server ships out of the box; CLI and REST API cover non-agent automation (batch
ingestion jobs, RAG pipeline preprocessing steps).

## Integration
Homebrew tap, prebuilt binaries (macOS/Linux/Windows), or `npx create-webclaw` for
MCP-client auto-configuration. Self-hostable OSS server for the non-hosted path.
Integration effort: **Low**.

## Architecture Notes
Rust extraction engine; CLI/MCP/REST/SDKs are all thin surfaces over the same core. The
hosted webclaw.io API and the OSS CLI/server share the engine — the OSS repo is not a
stripped-down teaser of the hosted product.

## Maturity
Emerging. Created March 2026 (under a year old at review). 2,468 stars / 245 forks / 13
subscribers — a proportionate, non-inflated ratio. Carries a Trendshift badge alongside
the hosted commercial SaaS, which warrants basic scrutiny but is not itself a red flag
given the proportionate fork count.

## License
AGPL-3.0 — **flagged loudly**. Self-hosting the OSS server inside an internal tool is
fine; offering it (modified or not) as a network-accessible service to third parties
requires releasing source under AGPL. Embedding the OSS core directly into a commercial
product/SaaS needs a closer read of the license or a commercial-license conversation with
the maintainers before shipping.

## Alternatives
get-md (today's Small but High-Leverage Utility, also catalogued) — narrower (HTML/PDF/
DOCX file conversion, no live URL fetching/crawling, no hosted API), MIT-licensed and
lighter; webclaw is the heavier, AGPL, crawl-capable option when live web fetching
matters. Firecrawl-style hosted scraping APIs (assumed known, usually not self-hostable
at this quality for free).

## Risks / Limitations
AGPL-3.0 — see License section before embedding in anything client-facing or hosted.
Under a year old. A hosted commercial SaaS alongside the OSS repo plus a Trendshift badge
warrants basic scrutiny of engagement authenticity, though the stars:forks:subscribers
ratio here looks proportionate rather than inflated.

## Recommendation
PROTOTYPE — worth trying for RAG/document-ingestion use cases where the AGPL terms are
acceptable (internal tooling, not a redistributed hosted service); re-evaluate before any
client-facing or SaaS embedding.

## Change History
### 2026-12-02
Initial discovery and review. v0.7.6 at review time.
