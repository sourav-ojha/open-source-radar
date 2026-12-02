# Gas City

## Summary
Open-source platform for running teams of coding agents (Claude Code, Codex, Gemini and
others) on a repository: work is broken into tasks via "formulas" (declarative graphs of
fan-out/gate/review steps), agents run on them in parallel, each step is gated on review,
and everything is tracked in a web dashboard. Built on the already-catalogued Beads
(Dolt-backed agent task graph) from the same org, Gas City, Inc.

## Why I Should Care
It is a concrete, working reference architecture for "more than one coding agent working
on the same codebase at once with mandatory review gates" — a problem worth understanding
even before it is worth adopting solo. It is also direct evidence of what a production
consumer of the already-catalogued Beads task tracker looks like.

## Problems It Can Remove
At scale, it would remove the need to manually fan work out across several coding-agent
sessions, track what each is doing, and gate merges on review — but for a solo developer
today it mostly removes nothing that isn't already handled by running one agent at a
time.

## Practical Uses
- Study the "formula" graph abstraction (fan-out, gate, review) as a pattern for any
  future internal multi-agent pipeline.
- Use `mol-do-work` (the smallest formula) to sanity-check the orchestration model on a
  throwaway repo before deciding whether it is worth the operational overhead.
- Reference the judge/review-gate design as a model for an internal code-review gate on
  agent-generated PRs, even without adopting the whole platform.

## Product Opportunities
The formula-graph + review-gate pattern could inform an internal multi-agent pipeline for
the MSSP portal's own automation, if that product ever needs more than one agent working
at once (e.g. parallel scan-remediation workflows).

## Agent / Automation Opportunities
Core capability *is* agent orchestration: `gc sling` dispatches work to a rig (project)
running a chosen provider (Claude/Codex/Gemini) under a named formula; `build-basic`
plans, reviews, implements in parallel, reviews the code, and opens a PR end to end.

## Integration
Homebrew install (`brew install gascity`) pulls `gc` plus its dependencies (`bd`, `dolt`,
`tmux`, `jq`, `flock`). Requires a Dolt-configured git identity, a city directory, and a
rig (target repository) to work on; runs a background supervisor service and a local web
dashboard at `http://127.0.0.1:8372`. Integration effort: **High** — meaningfully more
infrastructure than a solo developer typically runs day to day.

## Architecture Notes
Task state lives in Beads (Dolt-backed, git-mergeable graph database), so agent branches
can diverge and merge without colliding on task IDs the way a shared SQL table would.
Formulas are graphs, not scripts — "how the work gets done" is declarative and swappable
per project (`--template`). The supervisor service survives individual session loss and
reboots.

## Maturity
Emerging. Created 2026-02-22 (under a year old at review). 1,611 stars / 495 forks / 14
subscribers / 1,962 open issues — a notably high open-issue count relative to stars,
worth re-checking before relying on it for anything beyond study.

## License
MIT, no restrictions. Depends on Dolt (Apache-2.0) via Beads for its task-graph storage.

## Alternatives
Hivemill (volekerb/hivemill, held to Worth Watching this run) — a narrower, Claude-Code-
only self-hosted runner with a similar spec-gate/judge/mechanical-merge design, but
thinner external traction (43 stars, 0 subscribers). Running multiple coding-agent CLI
sessions by hand in separate terminal panes is the actual status quo for most solo
developers.

## Risks / Limitations
Heavier infra footprint than a solo developer typically needs (Homebrew + Dolt + tmux +
a background supervisor) for likely-uncertain payoff on a one-person workflow. Under a
year old. 1,962 open issues against 1,611 stars is a high ratio. Depends on the
still-PROTOTYPE-status Beads project for its core data model.

## Recommendation
STUDY — the formula-graph and judge/review-gate architecture is worth understanding now;
direct adoption makes more sense if or when working with more than one agent (or a small
team) on the same codebase becomes a real, recurring need.

## Change History
### 2026-12-02
Initial discovery and review. v1.5.1 at review time.
