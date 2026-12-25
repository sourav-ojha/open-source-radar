# rashomon (AutoSteer)

## Summary
A Claude Code steering and verification layer: before a turn, briefs the agent with the
repository's own architecture/dependency graph, applicable conventions, and the checks to
run before "done"; after the turn, independently checks — from its own local record, not the
agent's account — whether a test or build actually ran and passed. Local-only, no network
calls, no telemetry.

## Why I Should Care
Directly usable in an existing Claude Code workflow. Addresses two distinct failure modes in
one tool: an agent missing context about the codebase it should have used, and an agent
claiming success it didn't earn — without sending anything off-machine.

## Problems It Can Remove
- Re-explaining the same architecture/conventions context to the agent every session.
- Trusting a "done"/"tests pass" claim at face value when nothing in the loop actually ran a
  test or build after the last edit.

## Practical Uses
- Brief Claude Code with repo-specific architecture, dependency and convention context before
  it starts a task, for a Go or Python repo with the graph indexed.
- Catch an agent claiming "done" with no test or build run after its last edit, inside a live
  session.
- Import and approve a "lesson" at a terminal to feed back into future agent briefings,
  building up a team's conventions over time.

## Product Opportunities
None directly — this is a personal/team coding-agent tooling layer, not a product component.

## Agent / Automation Opportunities
Purpose-built as a Claude Code plugin/steering layer — installable via
`claude plugin marketplace add altrace-dev-role/rashomon` with no wrapping required.
Local-only design (verified: no telemetry, request text itself is not kept) makes it safe to
run against client codebases under NDA.

## Integration
Install script (`curl ... | sh`, macOS/Linux) or as a Claude Code plugin from the plugin
marketplace. Needs Claude Code 2.1.280+. Building `pgraph` (the companion repo-graph indexer)
from source needs Go 1.25+. Integration effort: Low for the baseline note+verify behavior;
Medium to get full repo-graph-aware briefing on a Go/Python repo.

## Architecture Notes
The "AutoSteer" loop: know the project (index the repo's dependency graph once), understand
the task (match request paths against the graph and any trusted spec rules), brief the agent
(hand it only what matters for the task), record what it does, verify the result
independently, and keep what helped. The verification step deliberately reads rashomon's own
local record rather than parsing the agent's reply — the same design principle as
already-catalogued DvalinCode (never ask the model that made the change whether it worked).

## Maturity
Emerging. 253 stars, 6 forks, 3 subscribers, 24 open issues; created 2026-09-18, pushed
2026-12-25; 7 releases, latest tagged `v1.2.1-AutoSteer`.

## License
Apache-2.0. No restrictions.

## Alternatives
- Tracekit (already catalogued) — tamper-evident cryptographic audit trail of tool calls,
  with no proactive context-briefing feature.
- DvalinCode (already catalogued) — independent re-run verification of a claimed fix, with
  no repo-graph briefing.
- Reticle (already catalogued) — verifies a running app's real state rather than the agent's
  tool-call record.

## Risks / Limitations
- Early stage — "what works today" is explicitly limited: Go and Python get full
  repo-graph-aware briefing; other languages, including the primary Node/TS stack, only get
  the baseline note+verify, not graph-aware briefing yet.
- Requires a specific pinned Claude Code version (2.1.280+) — version coupling to track as
  Claude Code updates.
- Needs Go 1.25+ to build the `pgraph` companion tool for repository-graph indexing.

## Recommendation
PROTOTYPE — install the baseline plugin now for the end-of-turn verification alone (works
regardless of language); revisit repo-graph briefing once Node/TS support lands.

## Change History
### 2026-12-04
Discovered. GitHub API verified Apache-2.0, 183★/8 forks/3 subscribers/34 open issues, created
2026-09-18, 5 releases (latest v1.0-AutoSteer).

### 2026-12-25
v1.0 → v1.1 → v1.2.1-AutoSteer. The repo-graph hook now builds and refreshes
`.rashomon/graph.json`/`graph.jsonl` itself (ships `pgraph` in the release/plugin instead of
requiring a separate build), and verification got measurably more conservative: it now says
"not known" rather than "failed" when it can't see where a build command started, tracks
multi-repo turns with a per-repo outcome, and keeps a test runner's actual pass/fail/skip
counts. v1.2 added `rashomon demo` (a zero-setup, no-token scripted demo of it catching a false
"tests pass" claim) and per-request test-note hints with no setup required. The core risk from
the last review is unchanged: full repo-graph-aware briefing is still Go/Python only — the
primary Node/TS stack still only gets the baseline note+verify behavior. Score and
recommendation unchanged (7.6, PROTOTYPE) — this is real maturity/UX progress, not a
capability-axis change for this stack. Catalog updated: Yes.
