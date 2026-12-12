# dataprof

## Summary
A Rust library with a Python package on top that profiles CSV, JSON, JSONL, Parquet,
DataFrames, and Arrow tables in one call — types, nulls, distributions, patterns, and
named quality dimensions — then gates a pipeline on what it found, including drift from
a saved baseline. Dual-licensed MIT OR Apache-2.0. Needs no server, account, or network
access for local profiling.

## Why I Should Care
Most ad hoc data-quality checks in a pipeline are a pile of `assert`/`if` statements that
can't distinguish "this check genuinely failed" from "we don't have enough evidence to
say." dataprof's gate reports a third `undecided` verdict for checks the evidence can't
decide — an estimated count, or by default a check over rows that weren't actually read —
rather than quietly reporting a pass. That's a more honest default than most
data-quality tooling ships with, and it comes as a pip-installable library rather than a
hosted platform.

## Problems It Can Remove
Removes the need to hand-write column-drift detection and CI gating logic for a data
pipeline — the kind of script that gets written once, half-tested, and trusted more than
it deserves.

## Practical Uses
- Gate a CI job on a baseline comparison: `--baseline accepted.json --allow-missing-baseline`,
  promoting the baseline only on a pass.
- Profile a query result (via Arrow) against a saved baseline without re-exporting to CSV.
- Fail a build when a new data drop changes null rates, types, or patterns in a named
  column beyond a threshold, with a GitHub Action (`dataprof-action`) for direct CI use.
- Quick one-off profiling of inline bytes or a dict with no file or setup.

## Product Opportunities
A thin, embeddable "did the data just change under us" check for any product ingesting
third-party CSV/Parquet feeds (billing exports, bank statements, partner data drops)
before they reach a database or a customer-facing report.

## Agent / Automation Opportunities
Exit codes are explicit (0 pass / 1 fail / 2 inconclusive / 3 error) — straightforward
for a CI step or an agent-driven pipeline to branch on without parsing free text.

## Integration
`pip install dataprof` (wheels for CPython 3.11–3.15 on Linux/macOS/Windows, no Python
dependencies for the core path; pandas/polars inputs need pyarrow, database sources need
a source build) or `cargo add dataprof`. Low integration effort for the common CSV/JSON/
Parquet path; a GitHub Action is already provided for CI.

## Architecture Notes
Rust core with Python bindings — profiling logic runs natively, not through a Python
reimplementation. Quality score is an average over columns and dimensions, which the
docs are explicit about: a 200-row, 3-column file with 40 empty `customer_id` cells still
scores 97.2 overall, so a `min_quality_score` gate and a `max_null_count` gate on the same
data can disagree — worth understanding before picking which gate to rely on.

## Maturity
Emerging in star count (34) but has real packaging maturity: CPython 3.11–3.15 wheels
across three OSes, docs.rs documentation, a companion GitHub Action repo. 115 open
issues against a single primary maintainer (AndreaBozzo, 1,132 contributions) who files
most of them himself in detailed, specific language — a disciplined self-issue-tracking
practice rather than the inflated-engagement pattern flagged elsewhere in this catalog,
corroborated by several other named contributors with real commits (not just dependabot).

## License
Dual MIT OR Apache-2.0 — no commercial restriction.

## Alternatives
Great Expectations, Soda Core (both heavier, more platform-like), pandas-profiling/
ydata-profiling (profiling-only, no CI gate). dataprof's differentiation is the
no-server, no-account, library-first design plus the explicit undecided verdict.

## Risks / Limitations
Single primary maintainer in practice. Database-source profiling needs a source build
rather than a wheel. Young enough (34 stars) that production track record is thin.

## Recommendation
USE NOW — low-risk, pip-installable, and solves a real gap (honest quality gating) with
no infrastructure commitment; worth dropping into any pipeline currently trusting an
untested CSV/Parquet drop.

## Change History
### 2026-12-12
Initial discovery and review.
