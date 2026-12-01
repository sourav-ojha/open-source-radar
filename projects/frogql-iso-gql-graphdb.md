# froGQL

## Summary
Rust graph database implementing ISO/IEC 39075:2024 GQL (the formal international standard graph query language), with single-file storage inspired by SQLite's architecture and a gradual-typed query typechecker grown out of a published academic paper. CLI, Python, Node.js, and WASM bindings; a browser playground runs the real WASM engine with no install.

## Why I Should Care
This is squarely a "study the architecture" entry, not a tool to adopt into the current MERN/Postgres stack: it is a research project that implements a brand-new ISO standard query language with a type system capable of proving, before running a query, that it is guaranteed to return nothing because of a type mismatch ("Emptiness"). That static-correctness idea — catching a class of query bugs before execution rather than after — is a pattern worth understanding even without adopting the database itself.

## Problems It Can Remove
Nothing directly in the current stack; this is a candidate for architectural study rather than a dependency.

## Practical Uses
- Read the typechecker design as a reference for "detect queries that can't return results, before running them" if ever building or evaluating a query layer with static guarantees.
- Try the browser playground to get a feel for ISO GQL syntax, which is likely to show up in more graph-database products as the standard matures.
- Reference implementation if ever needing a minimal, single-file-storage GQL engine for an embedded use case (CLI, Python, Node, WASM bindings all exist).

## Product Opportunities
None directly identified; the standard-compliance angle (ISO GQL, not a proprietary query language) could matter if a future product needs portable graph-query code, but that is speculative at this stage.

## Agent / Automation Opportunities
Ships a dedicated "guide for AI agents" doc (`docs/frogql-for-agents.md`) — a small but genuine signal that the authors are thinking about agent-driven usage of the database directly.

## Integration
Deployment: embeddable (Rust crate), CLI, Python (PyPI), Node.js (npm), WASM (browser/npm).
Interfaces: GQL (ISO/IEC 39075:2024), CLI, library bindings.
Integration effort: **Medium** — bindings exist for the obvious targets, but the project itself describes LDBC Social Network Benchmark results as "coming here as the numbers stabilize," i.e. still actively measuring its own performance.

## Architecture Notes
The project is unusually transparent about its own development process: a hand-written Python reference implementation of the formal model (no AI, checked against the paper's soundness theorems) exists alongside the production Rust engine (built with AI assistance, test-suite-gated against that reference). Joins use the Leapfrog Triejoin worst-case-optimal join algorithm (from a VLDB Journal 2025 paper) rather than a traditional query planner, specifically because early joins were slow — a concrete example of profiling-driven architecture change documented in the README.

## Maturity
Experimental. Created 2026-04-01, v0.6.0 (released 2026-10-25), 16 stars, 3 forks, 6 contributors (including a Claude-attributed contributor), 11 commits in the last 30 days — the lowest commit velocity of this run's candidates, consistent with a small research team iterating carefully rather than shipping fast. Explicitly a "research prototype that grew into a working database," with LDBC benchmark numbers still pending.

## License
MIT (verified via GitHub API). No commercial-use restrictions.

## Alternatives
Already-catalogued graph/embedded databases (LatticeDB, RushDB, SparrowDB) solve adjacent problems but none target ISO GQL specifically or ship a formally-grounded gradual type system; mainstream graph databases (Neo4j, Memgraph) use proprietary query languages (Cypher, GQL-adjacent dialects) rather than the ISO standard itself.

## Risks / Limitations
- Research-grade maturity: benchmark numbers are not yet published, and the authors are explicit that the system is still being extended carefully to avoid breaking proven theorems.
- Narrow team, low commit velocity relative to other candidates reviewed this run — track adoption signals before expecting rapid feature growth.
- Graph-query niche is not directly applicable to the current relational/document-store-heavy stack.

## Recommendation
STUDY — the typed-path-pattern typechecker and the "detect empty-result queries statically" idea are worth understanding even without adopting the database; not a candidate for direct use given the current stack's needs.

## Change History
### 2026-12-01
First discovered and reviewed. Rotation slot 7 (experimental projects and hidden gems), surfaced via GitHub search for embedded-database repos sorted by recent update.
