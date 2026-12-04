# schemagate

## Summary
schemagate performs row-level-security-aware schema pruning for text-to-SQL agents. Before an agent's prompt is built, schemagate filters which tables and columns the caller is actually allowed to read, based on their grants/role, so a restricted table is absent from the prompt entirely rather than present but silently returning zero rows after the database's own RLS strips them. It supports LangChain, MCP, or any SQL agent, against Postgres, Oracle, MySQL, SQL Server, and SQLite.

## Why I Should Care
Row-level security alone produces a quiet, confusing failure: the model writes valid SQL against a table the caller cannot read, RLS strips every row, and the user sees "no records found" — indistinguishable from "this data does not exist." schemagate closes that gap at the schema-selection step, and does it across five database engines with a benchmarked, token-efficient implementation (its own numbers: ~383 vs ~2,036 prompt tokens on a bundled 42-object demo schema, 8 of 42 objects surfaced for the caller's actual grants).

## Problems It Can Remove
- Removes the risk of a text-to-SQL agent implicitly leaking a restricted table's existence through a "no rows" response.
- Removes hand-rolled, per-project role-based SELECT-list filtering in application code.
- Cuts prompt token spend on a multi-tenant SQL agent by scoping the schema to what the caller can actually see.

## Practical Uses
- Add an access-control layer in front of an internal text-to-SQL/BI chat agent.
- Add table/column-level authorization to an existing MCP SQL server without rewriting the agent.
- Audit which tables a given role/principal can reach via a natural-language query, as a security review step.

## Product Opportunities
Directly applicable to an MSSP/security-admin-portal context: a packaged, auditable access-control layer for any internal or customer-facing natural-language database assistant. Could be positioned as a compliance feature ("provably cannot leak a restricted table into the prompt") for a SaaS BI/reporting product.

## Agent / Automation Opportunities
Works as a LangChain component or directly in front of an MCP SQL server — the natural integration point is any agent that currently hands a full database schema to an LLM before writing SQL.

## Integration
`pip install schemagate`, then `schemagate demo "<question>"` to try it against a bundled demo schema with no database or API key, or `schemagate select ... --url <connection-string>` against a real database. CLI and Python library both ship from the same package. Integration effort: **Low** — it's a schema-filtering step inserted before an existing agent's prompt construction, not a new service to run.

## Architecture Notes
The core operation is grant-intersection: given a caller's principal/role and a live database schema, compute the subset of tables/columns that principal may read, then feed only that subset (as DDL or a table shortlist) into the prompt. It works identically across Postgres, Oracle, MySQL, SQL Server, and SQLite by normalizing each engine's grant model to a common representation.

## Maturity
Emerging — created September 2026, five releases (v0.1.58 through v1.3.0) in under three weeks, actively iterating. Solo-maintained: 248 of 252 commits from the author, remainder from dependabot and one Claude-assisted commit. CI, PyPI releases, an OpenSSF Best Practices badge, a public demo site, and an MCP Registry listing are all in place despite the low star count (8).

## License
Apache-2.0, confirmed via the repository's LICENSE file and PyPI metadata. No restrictions on commercial or embedded use.

## Alternatives
Vanna (text-to-SQL, no access-control layer — schemagate's own docs position directly against it as "coming from Vanna"), hand-rolled role-based SELECT-list filtering in application code, relying on database-native RLS alone (exactly the gap this closes, since RLS filters rows, not which tables enter the prompt).

## Risks / Limitations
- Very early traction (8 stars, single contributor) — verify continued maintenance before relying on it in production.
- No independent security audit mentioned — review the grant-intersection logic directly before trusting it as a sole access-control layer.
- Narrow scope by design: this controls what enters the prompt, not a replacement for database-level RLS/grants, which should stay in place as defense in depth.

## Recommendation
PROTOTYPE — a small, well-engineered utility solving a real and specific problem (silent RLS failures in text-to-SQL agents) that's directly relevant to a security/MSSP context. Worth testing against a real internal SQL agent despite the low star count, given the maturity signals (CI, PyPI, benchmarks, MCP registry listing) that outweigh the star count as evidence of quality.

## Change History
### 2026-10-10
Discovered via GitHub search (slot 4: data, search, documents, RAG). First catalog entry.

### 2026-10-24
Meaningful update: v1.3.0 → v1.10.0 (8 releases in 10 days). Now publishes BIRD Mini-Dev EX
benchmark scores (SQLite 81.0 / PostgreSQL 72.6 / MySQL 72.4) and a UniQL Oracle score (64.5%
first try) as badges, ships an in-browser demo requiring no install/database/model call, and adds
a "Coming from Vanna" comparison doc positioning it directly against the mainstream text-to-SQL
tool. Stars grew 8 → 105. The MCP Registry listing noted in the original entry was already in
place, not new. Still solo-maintained Apache-2.0; score bumped 7.8 → 8.0 on the strength of the
published, independently-reproducible benchmark numbers.

### 2026-10-28
Meaningful update: v1.10.0 → v1.14.0. Added a LlamaIndex retriever (`schemagate.integrations.llamaindex.SchemagateRetriever`) alongside the existing LangChain one, extending framework coverage; added a `deep_answer` MCP tool (opt-in via `SCHEMAGATE_MCP_DEEP=1`) that lets the model inspect a bounded sample of rows (EXPLORE step, first 10 rows) before committing to a final answer, rather than answering blind off the schema alone; added per-call `top_k` override and reranker `summary_width` tuning for wide tables with terse column names; fixed a hung-catalogue-re-read bug (now bounded by `SCHEMAGATE_REREAD_TIMEOUT`, default 30s, instead of blocking all queued callers indefinitely) and a SQL-injection-adjacent parsing bug where a trailing natural-language sentence after a model's SQL could be sent to the database or cause a false "multiple statements" rejection. New ecosystem integration plus a new agent-facing capability (deep_answer) — recommendation unchanged (PROTOTYPE), but the deep_answer feature is worth testing directly since it changes schemagate from pure schema-filtering into a (bounded, opt-in) data-aware answering step.

### 2026-11-07
Meaningful update: v1.14.0 → v1.16.0, driven mainly by three security advisories fixed in rapid
succession (v1.15.1–v1.15.7): a query hidden inside a string the database executes is now refused
(GHSA-r77g-5v43-wh54, PostgreSQL), a restricted table could still leak via foreign-key expansion
(GHSA-xp79-wpv4-qj59), and a web page could drive a local Studio session without authorization
(GHSA-5fcm-hgr8-...). Also confirmed #1 on the live BIRD Mini-Dev leaderboard across all three
dialects (independently merged by BIRD, not just self-reported), and added a Pydantic AI
capability (`SchemagateCapability`) giving an agent a `select_schema(question)` tool directly,
alongside the existing LangChain/LlamaIndex integrations. Given this is an access-control tool,
three real security advisories fixed inside two weeks is the most relevant signal in this update —
worth re-confirming the current version is in use on anything already running schemagate.
Recommendation unchanged (PROTOTYPE), score unchanged (8.0) pending hands-on testing.

### 2026-11-10
Meaningful update. v1.16.0 → v1.18.0. v1.17.0 added a genuinely new capability beyond schema-filtering: the schema exposed as a property graph (`schemagate graph`, `Catalog.graph(principal)`) — tables, views, columns, and concepts joined by foreign keys, scoped so nothing a caller may not see becomes a node or edge — plus query-log-mined join inference (reads `pg_stat_statements`/`performance_schema`/etc. to infer foreign keys from repeated joins) and an Oracle 23ai+ `CREATE PROPERTY GRAPH` generator (schemagate never runs it, only writes it for review). v1.18.0 reworked the rank-fusion algorithm (a column-level lexical channel, confidence-scaled lexical voting, a corrected fusion constant) and independently improved LiveSQLBench-Large recall@10 from 48.2→64.9 (hashed embedder) and 51.9→73.9 (all-MiniLM-L6-v2) — a substantial, benchmarked accuracy jump, not a cosmetic release. Also added a `schemagate certify --golden` self-test command that auto-generates a per-table/foreign-key/view golden question set. Score raised 8.0 → 8.2.

### 2026-12-04
Meaningful update. v1.18.0 → v1.23.0. Added saved-connection reuse: the registry install flow
now asks for database type/host/port/user/password/database from a pick list and builds the
URL safely through SQLAlchemy's `URL.create` (so passwords containing `@`/`/`/`:`/`#` work);
separately, `SCHEMAGATE_DB_CONNECTION` reuses a connection already saved in VS Code (SQL
Server/PostgreSQL/SQLTools extensions) or Oracle SQL Developer/SQLcl, reading host/port/user
from the tool's own shared store, with the password stored once in the system keychain via
`keyring` (a new dependency) rather than retyped. Two new MCP tools, `list_connections` and
`connect_database`, let the model list and switch between saved connections in chat without
reinstalling, never exposing passwords. Also fixed two real bugs: bare `postgres://`/
`mysql://`/`mariadb://`/`sqlserver://` URLs failing with every driver installed (no
SQLAlchemy dialect for some of these schemes), and a Windows-only deadline bug where a
short value-sampling budget could run past its limit because `time.monotonic()` advances only
every ~15.6ms on Windows (now `time.perf_counter()`). This lowers the integration-friction
score for teams already using VS Code/SQL Developer saved connections, without changing the
core schema-filtering value proposition. Score raised 8.2 → 8.3.
