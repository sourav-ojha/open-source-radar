# Egres

## Summary
Egres is a Postgres-wire-compatible database for heavy, multi-tenant workloads, written from scratch in Zig rather than as a Postgres fork. It ships as a single binary with its own write-ahead log and storage engine, and is Jepsen-tested for snapshot isolation under process crashes and pauses.

## Why I Should Care
Multi-tenant data isolation at scale is a genuinely hard, recurring SaaS-backend problem, and Egres is a credible from-scratch attempt at it from Manish Rjain, the creator of Dgraph and Badger. It's not something to put into production yet, but it's a real architecture worth following — and because it speaks the Postgres wire protocol, existing psql/ORM/driver tooling works against it unmodified if it does mature.

## Problems It Can Remove
Nothing today in production terms — this is a study/watch item, not a drop-in replacement for anything yet.

## Practical Uses
- Point existing Postgres client tooling (psql, pg-compatible ORMs, dashboards) at it to explore the project without rewriting a driver layer.
- Study the architecture of a ground-up, first-principles multi-tenant storage engine built outside the Postgres codebase, as input to future database-selection or scaling decisions.

## Product Opportunities
None identified at this stage — too early for production adoption.

## Agent / Automation Opportunities
None identified specific to AI-agent workflows.

## Integration
Single binary (prebuilt Linux x86_64 / Apple Silicon releases, or build from source with Zig 0.16.0). A node with no flags keeps its store and WAL under `egres-data` and listens for Postgres clients on port 3210. Integration effort: **Medium** — trivial to run, but production-readiness evaluation (extension support, full SQL surface, replication story) is a real additional step the README doesn't yet cover.

## Architecture Notes
Egres is explicitly not a Postgres rewrite — a ground-up redesign that happens to speak the same wire protocol. The project includes a documented Jepsen test suite checking snapshot isolation over pgwire, including process crashes and pauses, which is an unusually rigorous correctness signal for a project at this stage. The author states most of the codebase was written using AI agents (Claude Opus, then Claude Fable), with every live code path reviewed by hand — a real engineering process worth noting as its own kind of risk/benefit tradeoff.

## Maturity
Experimental. Created 2026-02-06, 291 stars, 14 forks, 2 subscribers, 10 open issues. Contributors: manishrjain (350 commits — the Dgraph/Badger author), plus 4 others including github-actions[bot]. Credible but very early; no stated production deployments.

## License
Apache-2.0, confirmed via the repository's SPDX-headered source files and LICENSE. Vendored third-party code and the Jepsen harness keep their own (separately listed) licenses. No commercial-use restriction.

## Alternatives
PostgreSQL itself (the mainstream default, excluded from this radar by policy but still the obvious production choice today); CockroachDB/YugabyteDB (established Postgres-wire-compatible distributed databases with years of hardening Egres does not yet have); managed multi-tenant Postgres offerings like PlanetScale/Neon (hosted, trade self-host control for operational maturity).

## Risks / Limitations
- Very early (291 stars, 2 subscribers, 14 forks) with no production track record.
- README is deliberately barebones; feature completeness relative to real Postgres (extensions, full SQL surface, replication) is undocumented and should not be assumed.
- Zig is a less common implementation language, meaning a smaller pool of contributors able to deeply review or extend it compared to Go/Rust equivalents.
- Most of the codebase is AI-agent-written with human review — a different risk profile than hand-written code with years of field exposure, not inherently worse but worth weighing.

## Recommendation
STUDY — the architecture and the author's track record make this worth following closely, but it is not yet a database to depend on for anything real.

## Change History
### 2026-12-17
Initial discovery and review. Slot 2 (product infrastructure, APIs, backend components) run.
