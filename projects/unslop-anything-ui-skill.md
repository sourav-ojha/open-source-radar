# unslop-anything

## Summary
An agent skill (`npx unslop-anything`, then `/unslop-anything review my app`) that reviews a
running app's UI for tells that it was AI-generated — purple gradients, sparkle icons, generic
stat-row dashboards, invented copy, silent empty/error states — and has the coding agent fix them.
Works in Claude Code, Codex, Cursor, OpenCode, Gemini CLI, and GitHub Copilot, on mobile apps, web
apps, and websites.

## Why I Should Care
A concrete, demonstrated before/after run against a real open-source app (QuizHub) dropped
detector findings from 39 to 0 on one screen and fixed a silently-failing empty state — not just a
claim.

## Problems It Can Remove
Cataloguing the specific visual and copy patterns that read as "AI-generated" and turning them
into an actionable agent prompt is exactly the kind of fiddly, ongoing taxonomy work worth
borrowing rather than redoing by eye every time.

## Practical Uses
- Running a pass over a vibe-coded MVP or internal tool before showing it to a client or user, to
  strip the generic-AI visual tells
- A pre-ship checklist step for any UI a coding agent generated largely unsupervised
- Mobile-app and website variants of the same check, not just desktop web

## Product Opportunities
None identified — this is a workflow utility, not a product component.

## Agent / Automation Opportunities
Itself a coding-agent skill — directly runnable inside an existing Claude Code workflow with no
separate tool to adopt.

## Integration
Deployment: npx CLI / agent skill, no server, no persistent install required
Interfaces: CLI, coding-agent skill (Claude Code/Codex/Cursor/OpenCode/Gemini CLI/Copilot)
Integration effort: **Low**

## Architecture Notes
Ships a detector plus a before/after reporting format (score out of 24, named findings) that the
coding agent consumes directly, rather than a vague "make it look better" prompt.

## Maturity
Experimental — one month old (created 2026-11-09). 3,455 stars, 319 forks, 3 subscribers, 78 open
issues. The low subscriber count paired with high stars would normally be a yellow flag in this
catalog, but the proportionate forks (319) and open issues (78) argue for genuine usage rather
than the inflated-engagement pattern seen elsewhere (which typically pairs high stars with
near-zero forks/issues).

## License
MIT — fully permissive.

## Alternatives
- Manual design review
- No direct open-source equivalent found this run

## Risks / Limitations
- One month old; low subscriber count is still worth a second look over time
- Heuristic/taste-based detection — will need spot-checking against false positives on an
  intentionally minimal design

## Recommendation
**USE NOW** (score 7.3/10) — low-risk, low-effort to try, with a demonstrated real-world result.

## Change History
### 2026-12-09
First discovered and reviewed (today's Small but High-Leverage Utility). GitHub API verified:
MIT, 3,455 stars, 319 forks, 3 subscribers, 78 open issues, created 2026-11-09, pushed
2026-12-09, not archived. npm registry confirms unslop-anything v3.5.0, license MIT.
