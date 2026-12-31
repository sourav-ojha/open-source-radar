# slop-check

## Summary
A zero-dependency linter that reads only the lines a git diff adds and flags leftovers
characteristic of AI-generated code — swallowed errors, pasted `... existing code ...`
chat markers, narrating comments, `as any`, debug logs — giving the change a single
"slop score." Runs as a CLI, a GitHub Action, or a pre-commit hook.

## Why I Should Care
Sourav works heavily with coding agents, and agent-generated diffs reliably leave
behind small, specific junk — swallowed try/catch blocks, pasted ellipsis markers from
a chat transcript, comments that narrate the edit instead of explaining why, stray
`console.log`s. slop-check catches exactly these before a human reviewer has to.

## Problems It Can Remove
Removes the tedious manual pass of scanning an agent-generated diff for the same
handful of recurring leftover patterns before committing or opening a PR.

## Practical Uses
- Run before committing agent-generated changes (Claude Code, Codex, Cursor) to catch
  swallowed errors and pasted chat markers before a reviewer does.
- Add as a CI gate on PRs to catch AI-slop patterns across a team that mixes human- and
  agent-written code.
- Use as a pre-commit hook to stop debug `console.log`/narrating comments from an agent
  session from ever reaching a commit.

## Product Opportunities
None directly — this is a developer-productivity tool, not a product-building block.

## Agent / Automation Opportunities
Works identically regardless of which agent produced the diff (Claude Code, Cursor,
GitHub Copilot, ChatGPT, or a person), and is explicitly designed to run inside an
agent-assisted workflow as a pre-commit/CI gate rather than a human-only review step.

## Integration
`npx @tisankan/slop-check` inside any git repo (no config, no dependencies, no API
keys), or `npm i -g @tisankan/slop-check`. Also available as a GitHub Action
(`github.com/marketplace/actions/slop-check`) and a pre-commit hook. Needs Node.js 20+.
Integration effort: Low.

## Architecture Notes
Diff-scoped by design (only lines a git diff adds are checked, including uncommitted and
untracked changes), which keeps it fast and keeps false positives limited to new code
rather than flagging an entire file's pre-existing style. Rule set covers
vendored-folder awareness, per-language debug-statement patterns, and chat-marker
detection inside fenced code blocks — edge cases that take real iteration to get right.

## Maturity
Emerging but with a genuinely active contributor base: 11 stars but 113 forks tied to a
structured, round-based contribution process (issue titles reference "round 97" of
contributor PRs), with 10+ distinct contributor and issue-author logins checked directly
— this run specifically verified it does not match the solo-AI-agent-driven-development
signature flagged elsewhere in this catalog. Created November 2026.

## License
MIT, confirmed via npm registry metadata. No restrictions.

## Alternatives
- Manual code review — what this shortens by flagging obvious leftovers before a human
  looks.
- General-purpose linters (ESLint) — not targeted at AI-specific leftover patterns like
  pasted chat markers or narrating comments.

## Risks / Limitations
- Emerging — the unusual fork:star ratio (113:11) was specifically checked against the
  catalog's recurring inflated-engagement and solo-AI-dev signatures and found to reflect
  a real structured contribution process, not an engagement farm — but worth re-checking
  if growth patterns change.
- Heuristic/pattern-based, not semantic — will have false positives/negatives like any
  diff-based linter.

## Recommendation
USE NOW — low-effort, zero-dependency, free to try (`npx @tisankan/slop-check`) in any
repo with agent-generated commits; worth adding as a pre-commit hook or CI gate
immediately.

## Change History
### 2026-12-31
Discovered via GitHub topic search (`topic:code-review`+`topic:ai`) during slot 2
discovery, selected as this run's Small but High-Leverage Utility pick. Catalogued as
USE NOW, 7.7/10.
