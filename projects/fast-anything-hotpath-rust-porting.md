# fast-anything

## Summary
A CLI that profiles a running app, has a coding agent (Claude, Codex, or any agent reading a
prompt on stdin) port only the hot, deterministic, pure-data functions to Rust, replay-
verifies the port against real recorded calls plus held-out and edge cases, and swaps it in
only if every case matches and it's actually faster. Covers Python, JS/TS, Ruby, Java,
Kotlin, Go, PHP, C/C++, C#, R, PowerShell and, as of v3.2.0, Rust (Cargo projects).

## Why I Should Care
Automates a task that otherwise takes days of manual profiling and hand-written Rust FFI
work, with a correctness harness most agent-driven rewrites skip entirely. Directly
applicable to any Node/Python service with a known-slow hot path.

## Problems It Can Remove
- Manual profiling + hand-rolled PyO3/napi-rs FFI glue for a one-function performance fix.
- The common failure mode of an agent-generated rewrite that looks right but silently
  changes behavior on an edge case.
- A multi-day "should we rewrite this in Rust" side project.

## Practical Uses
- Run `fast-anything go --agent claude -- node app.js` against a known-slow service to find
  and port the actual hot function.
- Use `fast-anything scan --explain` as a one-off profiling/triage step, without ever running
  the port step.
- Use `fast-anything bench` for an A/A-noise-controlled before/after comparison before
  deciding whether a rewrite is worth shipping.
- `fast-anything report` for a markdown+SVG card to drop into a PR description.

## Product Opportunities
Could anchor a "performance audit" add-on service for client codebases, since the agent does
the triage and porting work largely unattended.

## Agent / Automation Opportunities
The tool itself is an agent-orchestration CLI — it drives Claude/Codex/any stdin-prompt agent
through the profile/port/verify loop. Ships a Claude Code plugin and an MCP server out of the
box.

## Integration
`npm i -g @el4cteo/fast-anything` or `cargo install fast-anything`. Scanning needs only the
app's runtime; porting needs a local Rust toolchain (rustup). `fast-anything doctor` checks
both are present. Integration effort: Low for scanning, Medium once the port/verify/enable
loop is run against a real codebase (requires reviewing the generated Rust the same as any
agent-generated code).

## Architecture Notes
The verification design is the interesting part: every port is replayed against up to 500
real recorded calls plus edge cases (NaN, ±infinity, -0.0, empty, non-ASCII, larger inputs);
every 5th call is deliberately held out from the agent so it can't special-case what it was
shown; nothing is enabled until all cases match and the port is actually faster per call.
Python and JS/TS get native bindings (PyO3, napi-rs); other languages call the port through a
single C entry point.

## Maturity
Emerging. 8,194 stars, 659 forks, 23 subscribers, 7 open issues; created 2026-11-21, pushed
2026-12-22. npm package has 18+ published versions since creation; crates.io package also
published. CI passing. Carries a Trendshift "Rust repository of the day" badge.

## License
Dual MIT OR Apache-2.0. No restrictions on commercial or embedded use.

## Alternatives
- Manual profiling (py-spy/perf/Chrome DevTools) plus hand-written FFI bindings — the status
  quo this replaces.
- Hyperfine-style micro-benchmarking tools — narrower, measurement only, no porting/
  verification loop.
- Generic coding-agent prompting ("rewrite this in Rust") with no automated correctness
  harness — the exact failure mode this project's replay-verification guards against.

## Risks / Limitations
- Elevated star:subscriber ratio (5,895:16, ~368:1) matching a pattern flagged repeatedly in
  this catalog as potentially inflated — though real npm downloads, a published crates.io
  package, passing CI and rapid legitimate-looking release cadence corroborate genuine
  activity rather than a pure star farm.
- Only 13 days old at review — no long-term production track record.
- Ports only deterministic, pure-data-in/pure-data-out top-level functions — not useful for
  stateful or I/O-heavy hot paths.

## Recommendation
PROTOTYPE — try it against one real known-slow function in a side project before trusting it
on anything client-facing; the verification design is rigorous enough to take seriously
despite the project's youth.

## Change History
### 2026-12-04
Discovered. GitHub API verified dual MIT/Apache-2.0, 5,895★/461 forks/16 subscribers, created
2026-11-21. npm registry confirms @el4cteo/fast-anything 1.5.1, 18 versions, ~8k monthly
downloads. crates.io confirms published fast-anything crate.

### 2026-12-23
Meaningful update: v1.5.1 → v3.2.0. Added Rust/Cargo-project profiling support (previously
single-file `rustc` only) and fixed Node query timing through `pg`/`better-sqlite3`/`mysql2`
ES-module imports, package-manager workspace flag parsing (`npm -w`, `pnpm --dir`,
`yarn workspace`, `bun --cwd`), and Ruby `shuffle`/`sample` non-determinism detection. Several
fixes merged from real external contributors (#241/#243/#244/#245), not solo-authored. Star:
subscriber ratio has improved somewhat (8,194/23, ~356:1) but remains elevated — treated as a
secondary signal given corroborating npm/crates.io activity and genuine external PRs.
Recommendation unchanged (PROTOTYPE); score 8.5 → 8.6.
