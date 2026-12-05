# Louvain Engine

## Summary
Self-hosted hybrid (keyword + vector) retrieval engine for agents and RAG, built around
one idea: the permission check runs inside every query's SQL, not as a filter applied
after retrieval. Postgres + pgvector underneath, MCP tools for agents, an HTTP ingest
door, and a small browser app. Apache-2.0, solo-maintained, 3 weeks old.

## Why I Should Care
Any RAG feature built on "embed everything, then filter results in app code" silently
breaks under real access control: a reader who can see 5% of a corpus gets starved to a
fraction of top-k, and hidden documents still leak through counts, snippets, and "did you
mean" suggestions. Louvain's docs/security-model.md names and tests each of these leakage
channels explicitly rather than hand-waving "it's permission-aware." That rigor is rare
enough to be worth tracking even at v0.6.0.

## Problems It Can Remove
Replaces a bespoke permission-filtering layer bolted onto a vector DB after the fact, and
the debugging effort of discovering top-k starvation or metadata leakage in production
instead of in a design review.

## Practical Uses
- RAG over internal documents in a product where different users/roles/tenants must only
  ever see their own permitted documents.
- A sellable "scoped document search" add-on for the MSSP admin-portal SaaS, where client
  org members need access limited to their own compliance/audit documents.
- Give a coding agent or internal tool read access to a mixed-sensitivity document set
  (HR, contracts, engineering docs) with per-collection grants instead of one shared index.

## Product Opportunities
Permission-aware document search as a feature inside a multi-tenant SaaS product,
differentiated from a flat full-text-search box by being safe to point at a mixed-access
document set from day one.

## Agent / Automation Opportunities
MCP server exposes `louvain_search_sources`, `louvain_lookup_source`, and
`louvain_read_source` over HTTP with a bearer token — drop-in for Claude Code or any MCP
client. Plugins (readers, sources, rerankers) are plain TypeScript functions, so adding a
new document source or swapping a reranker is a small, typed extension, not a fork.

## Integration
Docker Compose (Postgres 17 + pgvector, an embedding sidecar, a BM25 sidecar); one `./engine
up` command, secrets generated locally and never printed. Four ports on 127.0.0.1. Medium
integration effort: straightforward to stand up, but it's a new service with its own
Postgres instance to operate, not a library you import.

## Architecture Notes
The fence resolves a reader's readable collections once per request and joins them inside
every statement sent to Postgres, so no row outside the grant set is ever ranked, counted,
paginated, or returned — and every returned row is checked against the set again. This is
closer to row-level security done right than to a results.filter(canRead) call. Worth
studying even for teams that won't adopt the engine itself.

## Maturity
Experimental. Created 2026-11-15, currently v0.6.0. Solo-maintained (single human
contributor, scotty595, plus a CI bot) — no multi-person track record yet, but the
documentation (security model, limits, "what it is not") is unusually disciplined for a
project this young.

## License
Apache-2.0. No restrictions on commercial use. Project name/brand artwork are separately
trademarked (TRADEMARKS.md) — doesn't affect code use.

## Alternatives
- **PipesHub AI** (catalogued) — broader, more mature (4,187 stars) permission-aware
  enterprise AI search/context layer. Louvain is narrower and far newer, but states its
  permission threat model in much more technical detail.
- Rolling a custom Postgres row-level-security + pgvector setup by hand.
- Hosted enterprise RAG platforms (e.g. Glean) — not self-hostable.

## Risks / Limitations
- Solo-maintained, 3 weeks old, v0.6.0 — no production track record.
- No OCR, no connectors, no knowledge graph — ingest is files/records only.
- No accounts/SSO; a "reader" is a bearer token with collection grants in config.
- Real operational footprint for a RAG layer: Postgres + two sidecars via Docker Compose.

## Recommendation
PROTOTYPE — stand up `./engine up` against a small multi-permission test corpus (two
readers, overlapping and non-overlapping collections) and confirm the fence behaves as
documented before considering it for anything touching real access-controlled data.

## Change History
### 2026-12-05
Initial discovery and review. GitHub API verified: Apache-2.0, 33 stars, 2 forks, 8 open
issues, created 2026-11-15, pushed 2026-12-05, not archived. Single contributor
(scotty595) plus github-actions bot.
