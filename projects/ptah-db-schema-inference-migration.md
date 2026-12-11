# Ptah

## Summary
Ptah is a Go-native, MIT-licensed database change-management tool with a split personality: a declarative schema-diff engine (compare a desired schema against a live database and produce reviewable migrations or apply directly) that works across Postgres, MySQL, MariaDB, SQLite, SQL Server, ClickHouse, CockroachDB, YugabyteDB, Oracle, and Spanner/YDB via official plugins — plus a genuinely novel "persistent inference state" migration workflow: it builds a candidate generation of re-embedded vector/inference data beside the active one, calls an external embedding endpoint, verifies the result, cuts traffic over, and keeps a rollback path.

## Why I Should Care
The schema-diff half competes directly with the already-catalogued pgschema (Postgres-only, more mature). The inference-migration half is the actual reason to pay attention: Sourav doesn't currently have tooling for safely re-embedding a production vector column (e.g. after swapping embedding models) without either a maintenance window or a hand-rolled one-off script. This is the first tool in this catalog to treat that as a first-class, rollback-safe migration problem.

## Problems It Can Remove
- Hand-written, one-off scripts for re-embedding vector/RAG data when swapping models.
- Maintenance-window downtime for schema or embedding changes.
- Per-engine migration tooling sprawl for a project that spans Postgres in prod and SQLite in tests.

## Practical Uses
- Postgres/MySQL schema migrations as reviewed, versioned SQL artifacts rather than ORM-driven drift.
- Blue-green re-embedding of a production vector table: build the candidate generation, verify against the active one, cut over, roll back if needed.
- A single CLI/library across a project's dev (SQLite) and prod (Postgres) database engines.

## Product Opportunities
The candidate-generation → verify → cutover → rollback state machine is a pattern worth lifting into any product that re-embeds search/RAG data — currently most teams do this with an ad hoc script and a maintenance window.

## Agent / Automation Opportunities
No MCP server yet; the CLI is scriptable but would need wrapping for agent-tool use. The Go API surface is a plausible backend for an internal "safely re-embed this table" admin-panel action.

## Integration
`curl -fsSL https://ptah.run/install.sh | sh` (or the PowerShell equivalent), which verifies checksums and installs `ptah`, `ptah-compat`, and `ptah-ls`. Same planning components are also available as Go packages for embedding directly. YDB support is a separate official plugin installed via `ptah providers install ydb`, keeping that dependency out of the base binary. Integration effort: **Medium** — the schema-diff workflow is low-effort, but the inference-migration workflow requires understanding its generation lifecycle (prepare/backfill/catchup/index/verify/cutover/retire) before trusting it on live data.

## Architecture Notes
Both workflows share one comparison-and-planning model; the difference is whether SQL becomes a reviewed version-controlled artifact before running. For inference state, Ptah orchestrates the migration but does not run inference itself — it reads source rows, calls the external embedding endpoint, and writes the candidate generation, leaving the active generation untouched until verification and cutover succeed. Rollback restores an eligible previous generation; retirement separately destroys an inactive one with no eligible rollback dependency.

## Maturity
Pre-GA by the project's own README ("the native command tree and public Go API can still change"), but unusually rigorous for that stage: unit, integration, and per-database-engine capability-matrix CI workflows, plus documentation localized into 4 languages. Solo-maintained — one contributor (denisvmedia) accounts for the large majority of commits.

## License
MIT, confirmed via the repo's license badge. No restrictions on commercial use or embedding.

## Alternatives
- **pgschema** (already catalogued, PROTOTYPE 8.7) — mature, Postgres-only, pure schema-diff; narrower but more battle-tested for that one job.
- **Atlas** (ariga/atlas) — the most established declarative schema-migration tool in this space; broader community, no inference-state migration feature.
- **Bytebase** (already catalogued) — GUI-first schema-change review platform, different workflow shape entirely.
- Hand-rolled re-embedding scripts — the real status quo for the inference-migration half; no established open-source tool does blue-green vector re-embedding with a rollback path.

## Risks / Limitations
- Pre-GA; command tree and Go API can still change.
- Solo-maintained — bus-factor risk despite the engineering rigor.
- The inference-migration feature is new and has far less real-world track record than the schema-diff half.
- GitHub reports 57 open issues against 22 stars/3 forks; checked directly and found to be renovate/dependabot automation plus the maintainer's own roadmap issues, not inflated engagement — but it does mean a thin external contributor base.

## Recommendation
PROTOTYPE — worth testing the schema-diff workflow on a non-critical database first, and specifically worth a hands-on trial of the inference-migration workflow if Sourav ever needs to re-embed a production vector column, since nothing else in this catalog solves that problem.

## Change History
### 2026-12-11
Initial discovery and review. Slot 3 (developer utilities, debugging, testing) run.
