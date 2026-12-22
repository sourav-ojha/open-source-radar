# SutraDB

## Summary
Embedded Rust hybrid retrieval engine (Python/Node.js/Rust/MCP bindings) purpose-built for AI-agent memory rather than static document chunking: fuses dense vector (HNSW), BM25, sparse/WAND, and ColBERT retrieval with time-decay Reciprocal Rank Fusion, adds atomic "superseding" so a corrected fact tombstones the stale one immediately, and supports native TTL on records. Zero external services required — embeds directly in-process or syncs to a hosted multi-tenant "SutraDB Cloud" with identical API semantics.

## Why I Should Care
Pure dense-vector retrieval (the default in most vector DBs he'd reach for) misses exact identifiers — error codes, API-key prefixes, file paths, symbol names — that agent memory and RAG-over-code workloads depend on; SutraDB's published benchmark shows 100% Hit@1 on exact-ID queries versus 20% for dense-only search on the same data. The superseding/TTL design also directly addresses stale-memory rot in long-running agent sessions, which plain append-only vector stores don't handle at all.

## Problems It Can Remove
Running a separate BM25/full-text index alongside a vector DB to catch exact-identifier queries; hand-rolling TTL/expiry and fact-correction logic on top of a vector store; standing up a Dockerized Qdrant/Chroma instance for a workload that could run embedded, in-process, at zero infrastructure cost.

## Practical Uses
- `npx -y sutradb-mcp` as a zero-API-key local memory server for Claude Desktop/Cursor/Windsurf.
- Embed `sutradb-core` directly in a Python or Node backend as agent long-term memory, with `remember`/`recall`/`correct`/`forget` semantics.
- Use native TTL for session-scoped or cache-like memory that should self-expire.
- Switch the same code from embedded to multi-tenant SutraDB Cloud by changing only `SUTRA_URL`/`SUTRA_API_KEY`.

## Product Opportunities
A reusable agent-memory layer for any product feature that needs an AI assistant to remember user-specific facts across sessions without standing up a separate vector-DB service.

## Agent / Automation Opportunities
Ships an MCP server (`sutradb-mcp`) out of the box with exactly the memory primitives (remember/recall/correct/forget/status) an agent needs — this is effectively purpose-built agent-memory infrastructure, not a general vector DB repurposed for the job.

## Integration
`pip install sutradb-core` / `npm install sutradb-core` / `cargo add sutradb-core`, or `npx -y sutradb-mcp` for the MCP server — all confirmed published and versioned (PyPI, npm, crates.io). No Docker or external service required for the embedded mode.
Integration effort: **Low** — library install, no infrastructure to stand up for local/embedded use.

## Architecture Notes
Durable `SWB2` write-ahead log plus mmap'd LSM segments for persistence; 1-bit binary quantization (BQ) option trades a small recall hit for ~8x lower steady-state memory and much faster cold-open/ingest, benchmarked against both its own FP32 baseline and Qdrant/ChromaDB on identical hardware with a reproducible benchmark script included in the repo.

## Maturity
Experimental/emerging. Created 2026-09-11, but the bulk of development and all reproducible-benchmark work is from the last ~3 weeks (v5.6.1 → v6.3.0 in that window) — rapid version churn, solo-maintained (103 of ~107 commits from one author), 6 stars, 0 forks, 0 subscribers. Real, independently-verifiable published packages (PyPI, npm, crates.io all confirmed) distinguish it from a marketing-only repo, but adoption and independent validation are effectively zero so far.

## License
MIT, confirmed via GitHub API and repo LICENSE file. No commercial-use restriction.

## Alternatives
Qdrant, ChromaDB (both compared directly in the project's own benchmark — dense-only, no native hybrid/TTL/superseding), Weaviate, pgvector (would need separate BM25 and TTL logic layered on top).

## Risks / Limitations
- Essentially a solo project with negligible external adoption signal (6 stars) — treat benchmark claims as unverified by any third party.
- Very rapid major-version churn in a short window is a sign of either fast iteration or insufficient stabilization between releases; watch for breaking changes between minor versions.
- No independent recall/accuracy audit beyond the maintainer's own reproducible-benchmark script.

## Recommendation
PROTOTYPE — worth running the included reproducible benchmark locally and trialing the MCP server for one agent-memory use case before depending on it for anything production-facing.

## Change History
### 2026-12-22
First discovered and reviewed. Rotation slot 7 (experimental projects and hidden gems), surfaced via GitHub search/repositories.
