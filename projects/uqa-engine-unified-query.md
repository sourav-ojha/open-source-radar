# UQA Engine

## Summary
Embeddable Rust database engine exposing a PostgreSQL 18-compatible SQL surface across relational queries, full-text search (BM25/Bayesian BM25), vector KNN search, hybrid ranked retrieval, and graph queries (named graphs, Cypher, path/centrality functions) — all through one typed query algebra instead of bolting a search server and a vector store onto Postgres separately. Grounded in a published paper ("A Typed Carrier Algebra for Unified Query Execution").

## Why I Should Care
A typical RAG or hybrid-search feature today means Postgres + pgvector + a separate full-text/BM25 layer + sometimes a graph database, each with its own query language and failure modes. UQA Engine's bet is that one typed execution engine can cover all of those access patterns behind a single, Postgres-shaped SQL surface — directly relevant to replacing a multi-component search/retrieval stack with one embeddable dependency.

## Problems It Can Remove
Running and keeping in sync a separate full-text search server, vector store, and graph database alongside a relational database for one application; writing separate client code for each of those systems' query languages.

## Practical Uses
- Embed it directly in a Rust service, or use the Python/Node.js/C bindings, to get hybrid BM25+vector search without provisioning Elasticsearch/OpenSearch or a separate vector DB.
- Use the Cypher/graph-query surface for a feature needing relationship traversal without standing up Neo4j.
- Start in-memory for prototyping, then move to the SQLite or pure-Rust redb backend without changing the query API.
- Drive it from the `usql` CLI for ad hoc exploration during development.

## Product Opportunities
A single embeddable dependency covering search + vector + graph + relational is a meaningful simplification for any product's data layer, particularly a micro-SaaS that cannot justify operating four separate database systems.

## Agent / Automation Opportunities
Ships an `llms.txt` specifically so a coding agent can navigate the manual, implementation, and verification workflow without loading the whole repository — a small but concrete sign the project is building for agent-assisted development and use.

## Integration
Deployment: embeddable library (Rust, C/C++), Python/Node.js/browser WASM bindings, `usql` CLI.
Interfaces: SQL (PostgreSQL 18-compatible surface), Cypher-style graph queries, CLI.
Integration effort: **Medium** — prebuilt Python package (`pip install uqa`) gets the binding and CLI immediately; building from source needs Rust 1.95+ and native build tools, and the project explicitly warns to retain a pre-upgrade database copy before upgrading across versions (storage record formats have changed between releases).

## Architecture Notes
The "Typed Carrier Algebra" paper is the real differentiator: it formalizes how document support, weighted relations, decorated postings, ranked views, SQL bags, join tuples, graph context, and aggregate state compose through one typed planning/execution framework, rather than treating full-text, vector, and graph as separate bolted-on subsystems. Backup/restore (introduced in 0.7.0) works across all supported storage backends (in-memory, native SQLite, SQLite Key/Value, redb) and supports incremental backups restorable after their parent is retired.

## Maturity
Emerging. Created 2026-05-05 (~7 months old), v0.7.0 (released 2026-11-29), 10 stars, 2 forks, 3 contributors, 100 commits in the last 30 days, 118 open issues — sampled and found to be genuine self-dogfooding issues tracking PostgreSQL-compatibility gaps (e.g. "Expose PostgreSQL sequence definitions in pg_sequence"), not spam. High churn for a database engine is worth watching before depending on it for anything with real data at stake.

## License
**License change, flag loudly per §14**: Apache-2.0 beginning with v0.6.2 (confirmed via the repo's `LICENSING.md` and GitHub API). Releases before 0.6.2 were AGPL-3.0-based with a FOSS/noncommercial exception; those earlier tags and registry versions retain their original AGPL terms. Only 0.6.2 and later are unrestricted for commercial/proprietary use — verify which version is actually pulled before assuming Apache-2.0 terms apply.

## Alternatives
Postgres + pgvector + a separate full-text/search layer (the status quo this replaces); dedicated graph databases (Neo4j, the already-catalogued LatticeDB, RushDB, SparrowDB) for just the graph piece; dedicated vector databases for just the vector piece. No other catalogued project combines all four access patterns behind one Postgres-compatible SQL surface.

## Risks / Limitations
- Very early (10 stars, 3 contributors) for the scope of what it's attempting (a PostgreSQL-compatible surface across four query paradigms).
- High commit/issue churn suggests the compatibility surface and storage format are both still actively settling — the upgrade-guide warnings about storage record formats changing between minor versions are a concrete sign of this.
- Pre-0.6.2 AGPL history means any already-deployed older version needs its license checked explicitly before being treated as permissive.

## Recommendation
PROTOTYPE — worth trying in a side project needing hybrid search over a non-critical dataset to evaluate whether the unified-algebra approach actually simplifies the stack in practice; too early and too fast-moving to depend on for production data without a tested backup/upgrade path.

## Change History
### 2026-12-01
First discovered and reviewed. Rotation slot 7 (experimental projects and hidden gems), surfaced via GitHub search for embedded-database repos sorted by recent update.
