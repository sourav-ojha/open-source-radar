# CodeGraph-Rust

## Summary
CodeGraph-Rust is a native Rust binary that indexes a source tree into a local code graph — symbols as nodes, calls/imports/inheritance/references as edges — via tree-sitter extraction and SQLite/FTS5 storage. It deliberately has no AI, embeddings, or vector search inside the indexer: output is deterministic and guarded by byte-stable golden fixtures. Exposed via CLI, an MCP server, and a local browser viewer.

## Why I Should Care
Coding agents routinely rediscover code structure by repeated grep/text search, burning tokens on something that's a one-time indexing problem. CodeGraph-Rust separates "build the structural graph" (deterministic, cached, incremental) from "reason over it" (the agent's job), which is a cleaner architecture than agent-side tools that re-derive structure on every call.

## Problems It Can Remove
- Removes an agent's repeated re-discovery of callers/callees/impact-of-change by text search.
- Removes the need to trust an LLM's own code-structure summarization for tasks like "what calls this function" or "what does this file depend on" — these become deterministic graph queries instead.

## Practical Uses
- Give a coding agent (Claude Code, Codex) the MCP server as a structural-query tool before or alongside grep-based search.
- `codegraph context` to assemble task-relevant code context (callers, callees, file source) for a specific change before handing it to an agent.
- Local browser viewer for manually exploring an unfamiliar codebase's call graph and architecture map.
- Incremental re-indexing (`sync` + watcher) keeps the graph current without a full reindex on every file change.

## Product Opportunities
None directly — a developer/agent tool, not an embeddable product component.

## Agent / Automation Opportunities
MCP server exposes the same graph and verbatim source the CLI uses, so an agent gets callers/callees/impact analysis as a structured query rather than grep output it has to interpret itself. The deterministic/byte-stable design is a meaningful trust property for an agent-facing tool — the same query always returns the same answer.

## Integration
Verified installer script (checks `SHA256SUMS` before installing) or prebuilt per-platform archives (Linux x86_64/ARM64, macOS Intel/Apple Silicon, Windows x86_64/ARM64). Single native binary, no runtime dependency. Integration effort: **Low** (binary install) to **Medium** (wiring the MCP server and daemon into an existing agent workflow).

## Architecture Notes
Canonical graph output is checked against byte-stable golden fixtures in CI — an unusual and credible correctness discipline for a code-graph tool. Local-first: index lives under the project, with a local daemon and HTTP transport rather than a hosted service. Broad language coverage via tree-sitter grammars plus framework-aware relationship extraction (routes, navigation, rendered components).

## Maturity
Emerging — created 2026-06-12 (~6 months old), 29 stars / 6 forks / 1 subscriber / 5 open issues, v0.57.1 current, CI and Codecov badges present, documentation site live. Modest community size but real engineering infrastructure (installer verification, cross-platform releases, golden-fixture testing) behind it.

## License
MIT.

## Alternatives
The already-catalogued Gortex (zzet/gortex, PROTOTYPE, broader 257-language claim and higher star count, but no explicit "zero AI / byte-stable deterministic output" guarantee) covers similar ground from a different angle. Sourcegraph/Glean-style hosted code intelligence (heavier infra). Plain grep/ripgrep (no structural graph at all).

## Risks / Limitations
- Modest adoption (29 stars) — long-term maintenance beyond the current active-build phase is unproven.
- Overlaps meaningfully with the already-catalogued Gortex; worth comparing directly on a real repo before picking one over the other.
- Visual browser viewer is explicitly marked preview/in-progress.

## Recommendation
STUDY / PROTOTYPE — the deterministic, byte-stable-output design is worth studying even independent of adoption; worth a trial run against Gortex on the same repo before committing to either.

## Change History
### 2026-12-15
Initial discovery and review. Slot 7 (experimental projects and hidden gems) run.
