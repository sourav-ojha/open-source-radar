# csvql

## Summary
Read-only SQL query engine and MCP server that runs `SELECT` directly against CSV/TSV/
XLSX files where they sit — no import, no server, no database to load data into. Zig
binary with no write statements in the parser and no network code at all, built so an
agent can query a multi-gigabyte file and get back a capped result instead of the whole
file in its context window. MIT.

## Why I Should Care
The interesting design decision isn't SQL-on-CSV — DuckDB already does that, faster in
some cases. It's that csvql is deliberately *incapable* of writing or reaching the
network, is auditable (`--audit` logs every query including refused ones), and supports a
column deny-list (`--deny-columns email,ssn`) enforced across SELECT/WHERE/ORDER BY/
subqueries. That makes it safe to hand an agent direct read access to a data folder
instead of routing every query through application code — a real, checkable security
property, not a configuration you have to remember to apply (unlike the DuckDB CLI, whose
network/write access is on by default).

## Problems It Can Remove
Removes the import/ingest step before anyone — human or agent — can ask a SQL question of
a CSV export, and removes the need to trust an agent with a general-purpose SQL engine
(DuckDB) that can write files and reach the network by default.

## Practical Uses
- Let an agent answer questions about a large CSV export (logs, financial data, analytics
  dumps) without paging the whole file into context — about 640 tokens for 5 questions
  regardless of file size, per the project's own measurement.
- Ad-hoc SQL against a data export in CI or a script without spinning up DuckDB or
  importing into Postgres.
- Give an agent scoped, read-only, no-network access to a data folder over SSH, with
  `--deny-columns` to keep PII out of results even from an otherwise-trusted agent.
- Quick schema inspection (`csvql --schema`) of an unfamiliar CSV before deciding how to
  process it further.

## Product Opportunities
None directly — it's an infrastructure/safety utility rather than a product component.

## Agent / Automation Opportunities
Ships as an MCP server (`csvql --mcp`) with three tools (`csv_query`, `csv_schema`,
`csv_list`), one-command install into Claude Code/Desktop (`csvql install`), and a Claude
Code skill/plugin. `--root` sandboxes the server to a directory; refuses to start at the
filesystem root without one.

## Integration
Homebrew, prebuilt binaries (macOS/Linux/Windows), `pip install csvql-query`, `npm install
csvql-query`, or build from source (Zig). Low integration effort — single binary, no
runtime dependencies.

## Architecture Notes
Flat memory use regardless of file size: an aggregate holds a running accumulator, not a
buffered dataset (74 MB peak on both a 0.7 GB and an 8 GB file in the published
benchmark). The read-only guarantee is structural (no `INSERT`/`UPDATE`/`DELETE`/`DROP` in
the grammar) rather than a runtime permission check — the kind of guarantee worth getting
from a focused, audited tool rather than a thin wrapper you'd have to trust yourself.

## Maturity
Emerging. v3.2.0 (npm), created 2026-02-23. Solo-maintained (melihbirim) with several real
external contributors (commits, not just issues). 22 open issues, all self-filed by the
maintainer as a tracked backlog of known limitations (e.g. MEDIAN performance, WHERE-
clause scalar functions) — legitimate dogfooding, not a red flag.

## License
MIT. No restrictions.

## Alternatives
- **DuckDB CLI** — far more SQL surface (window functions, full joins), but allows
  writes, network access and extension autoinstall by default, none of which an untrusted
  agent should have without explicit lockdown flags someone has to remember to set.
- **polars** — similar raw-CSV query speed, but 3–36x more memory on large files in
  csvql's own benchmark, and no built-in read-only/sandboxing story.
- Loading into Postgres/SQLite first — the status quo this specifically avoids.

## Risks / Limitations
- Not a full SQL engine: no `UNION`, no window functions, no `RIGHT`/`FULL`/`CROSS JOIN`
  (inner/left hash joins only); errors rather than silently returning wrong data when a
  query needs more than this supports.
- Quoted CSV is ~3x slower than unquoted (disables a scanner fast-path).
- `MEDIAN` and high-cardinality `GROUP BY` are slower than DuckDB on large files.
- Solo-maintained — verify behavior on your own data shapes before relying on it broadly.

## Recommendation
USE NOW as a safe MCP-exposed query tool for CSV/data-export folders an agent needs
read access to. Today's Small but High-Leverage Utility (2026-12-05).

## Change History
### 2026-12-05
Initial discovery and review. GitHub API verified: MIT, 32 stars, 6 forks, 22 open issues
(all self-filed by the maintainer), created 2026-02-23, pushed 2026-12-05, not archived.
Published on npm, PyPI and Homebrew.
