# shift

## Summary
An open-source coding-agent harness (CLI/MCP/desktop/web) that runs a "Fast Arena" on one bug: two
workers independently attempt a fix in parallel git worktrees, a third worker writes tests from the
requirements alone (without seeing either patch), and a judge compares diffs plus test evidence to pick
a winner — instead of trusting a single agent's self-authored tests.

## Why I Should Care
The blind-test-writer role is a genuinely different idea from "run two agents and pick one": it
specifically guards against the common failure mode where an agent's fix passes only because it wrote
the test to match its own fix.

## Problems It Can Remove
Manually running two agent sessions on the same bug and eyeballing the diffs; trusting a single agent's
self-authored tests as proof a fix is correct.

## Practical Uses
- Run competing patches for an ambiguous bug (the README's own example: a cache TTL of zero vs. a
  falsy-default bug) where a single agent's self-authored tests might miss the real edge case.
- Use the blind-test-writer role as a standalone sanity check against an agent's tendency to write tests
  that pass its own patch.
- Split a larger goal across several parallel agent workers via the "Parallel"/`/swarm` mode.

## Product Opportunities
None directly — this is a power-user development tool, not a product building block.

## Agent / Automation Opportunities
The whole product is agent orchestration: scouting, parallel patch workers, an independent blind
test-writer, and a diff/evidence judge, exposed via CLI/MCP so it can sit inside an existing agent
workflow.

## Integration
Windows x64 installer is the primary distribution artifact; macOS/Linux support is claimed in the
README but less emphasized. CLI, MCP server, desktop and web UI all ship together. Requires the user's
own model provider API keys/quota. Medium effort.

## Architecture Notes
The scheduler (`src/server/teams.ts`) and arena logic (`src/server/team-arena.ts`,
`src/server/team-plan.ts`) are visible in the repo rather than hidden behind a closed backend — worth
reading even without adopting the tool, as a reference for coordinating parallel agent workers with an
independent judging step.

## Maturity
Experimental. Created 2026-11-30 (about 3 weeks old), v0.4.0, 1,408 stars, 200 forks, 25 subscribers, 3
open issues. Effectively single-primary-author on the core code, but with at least one real external
contributor adding a new model-provider integration — healthier than a pure solo-self-filed pattern,
though still early.

## License
MIT. No restrictions.

## Alternatives
Single-shot Claude Code/Cursor/Codex sessions have no independent test-authoring or cross-patch judging
step. SWE-agent/OpenHands are research-focused benchmarking harnesses without this blind-judge arena
workflow.

## Risks / Limitations
Three weeks old. Its own benchmark (DeepSeek V4.1 Flash resolving 48/51 tasks on a SWE-bench Pro HARD-51
subset) has not been rerun on the current v0.4.0 release. Costs real per-task model API spend
($0.38–0.64/task historically) to run the full arena — not free to use at scale.

## Recommendation
PROTOTYPE — worth trying on one genuinely ambiguous bug fix to see whether the blind-judge arena catches
something a single-agent session would have missed; not yet a default workflow replacement given its
age and per-run cost.

## Change History
### 2026-12-23
First reviewed and catalogued.
