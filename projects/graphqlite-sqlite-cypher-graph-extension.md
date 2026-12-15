# GraphQLite

## Summary
GraphQLite is an SQLite extension (MIT, Python/Rust/raw-SQL bindings) that adds a Cypher query engine and a set of graph algorithms (PageRank, Louvain, Dijkstra, BFS/DFS, connected components) directly on top of a plain SQLite file. There is no server process — graph data lives in the same `.sqlite` file as everything else, queried with openCypher syntax.

## Why I Should Care
Most "I need graph queries" situations in a side project or a product feature don't justify standing up Neo4j/Memgraph or hand-rolling recursive CTEs. GraphQLite gives Cypher-style traversal and ready-made graph algorithms as a `pip install` / `cargo add` / `brew install`, embedded in the same SQLite file a small app already uses — genuinely useful as a reusable component rather than a toy.

## Problems It Can Remove
- Removes the need to run a separate graph database for features like "who knows whom," recommendation graphs, dependency graphs, or org-chart-style relationship queries in a small-to-medium app.
- Removes hand-written recursive SQL CTEs for traversal queries.
- Removes the GraphRAG boilerplate of wiring a vector store + a separate graph store — the repo ships a working GraphRAG example over HotpotQA using just this extension.

## Practical Uses
- Embedding relationship/traversal queries (e.g. permission graphs, social graphs, dependency graphs) inside an existing SQLite-backed Node or Python service without adding infrastructure.
- Prototyping GraphRAG pipelines locally before deciding whether a dedicated graph database is actually justified.
- Running graph algorithms (PageRank, Louvain community detection, shortest path) on data that already lives in SQLite, without an ETL step to a separate graph store.

## Product Opportunities
A lightweight, self-hostable "graph features without graph infrastructure" building block — relevant to any product feature needing relationship modeling at a scale that doesn't justify a dedicated graph DB (e.g. a micro-SaaS admin panel with org/permission hierarchies).

## Agent / Automation Opportunities
No MCP server or CLI agent wrapper is shipped; it's a library (Python/Rust/SQL), so agent use would mean wrapping it yourself. The GraphRAG example is directly relevant to agent-memory/RAG architectures that want a local, dependency-light graph layer instead of a hosted graph+vector combo.

## Integration
`pip install graphqlite`, `cargo add graphqlite`, or `brew install graphqlite`; works against any SQLite database file, no server or config. Integration effort: **Low**.

## Architecture Notes
Validated against the official openCypher Technology Compatibility Kit (TCK): 98.5% of 3,880 conformance scenarios pass. Documented gaps concentrate in DST-aware timezone arithmetic, nested existential subqueries, and multi-row MERGE — core clauses (MATCH, CREATE, SET, DELETE, UNWIND, booleans/strings/null handling) are at 100%. This kind of published conformance-suite result, rather than a bare "Cypher support" claim, is a real trust signal for a from-scratch query engine.

## Maturity
Emerging — created 2025-07-19 (~17 months old), hit v1.0.0 on 2026-11-10. 547 stars / 37 forks / 5 subscribers, multi-contributor (one primary maintainer at 166 commits plus 4 other contributors), 0 open issues at time of review. Real distributed development, not a solo-author repo.

## License
MIT. No commercial-use restrictions.

## Alternatives
Neo4j/Memgraph (full graph databases, real infrastructure to run), hand-written recursive SQL CTEs, DuckDB's experimental graph extensions, dedicated GraphRAG frameworks that bundle a vector store + graph store as separate services.

## Risks / Limitations
- v1.0.0 is only ~1 month old; long-term API stability beyond this release is unproven.
- Cypher conformance is 98.5%, not 100% — check the semantic-coverage-matrix for the specific gaps (timezone arithmetic, nested subqueries, multi-row MERGE) before relying on those features.
- Zero open issues could mean either a clean backlog or low external usage surfacing edge cases; worth rechecking after a few months of wider adoption.

## Recommendation
USE NOW — low integration effort, real conformance testing, genuinely removes infrastructure for small-to-medium graph feature needs.

## Change History
### 2026-12-15
Initial discovery and review. Slot 7 (experimental projects and hidden gems) run.
