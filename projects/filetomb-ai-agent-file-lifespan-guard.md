# FileTomb (obit)

## Summary
A local-only desktop app plus CLI (`obit`) that gives temporary files and folders an expiry date: expired items move to a local, restorable-for-7-days graveyard instead of being deleted outright. The CLI layer, built specifically for developers and AI coding agents, ships a delete guard that intercepts `rm -rf`, `git clean`, and destructive Docker/Podman/WSL commands — including ones a shell rewrites via quoting or `$(...)` — and buries the target instead of destroying it.

## Why I Should Care
Letting a coding agent run shell commands with delete privileges is a real, recurring risk in exactly the kind of workflow this radar is built around. FileTomb is a working, shipped answer to "what happens when the agent runs `rm -rf` on the wrong path" that makes the mistake recoverable instead of trying to prevent it perfectly.

## Problems It Can Remove
Manually backing up a repo before letting an agent run anything destructive; losing work to a single bad `rm -rf`, `git clean -fd`, or `docker compose down -v` issued by a human or an agent; recurring manual cleanup of debug scripts, logs, and screenshots an agent leaves behind.

## Practical Uses
- Enable the delete guard so an agent's destructive commands are redirected into a 7-day-recoverable graveyard instead of actually deleting anything.
- `obit mark` / `obit mktemp` to let an agent register its own scratch files and directories with an explicit lifespan.
- Auto-expiry policies for Downloads/Desktop/Screenshots and detected app receive folders, with extension/size filters.
- `obit resurrect <n>` to recover a buried file or folder in one command, without ever having had a backup.

## Product Opportunities
None direct — this is a personal/dev-workflow safety tool, not a product building block. The underlying pattern (intercept a destructive shell command, verify the real path, redirect to a recoverable store) is worth reusing conceptually in any internal tool that lets an agent execute shell commands.

## Agent / Automation Opportunities
A concrete, shipping example of a "make destructive agent actions reversible" guardrail, distinct from this catalog's already-tracked Destructive Command Guard (dcg), which blocks/warns rather than making the deletion recoverable. The two patterns — block outright vs. redirect-and-recover — are complementary rather than competing, and FileTomb already integrates with 30+ coding agents via an Agent Skill / MCP / `OBIT.md` convention.

## Integration
Installation: desktop app download (Windows `.exe`, macOS `.dmg`, Linux) or the `obit` CLI directly; `obit init` wires it into whichever coding agent is detected.
Interfaces: CLI, desktop GUI/tray, OS file-manager integration (Explorer, Finder, Nautilus, Dolphin), Agent Skill/MCP.
Integration effort: **Low** — `obit init`, enable the delete guard, done; everything is local, no account or network dependency.

## Architecture Notes
Files are tracked by volume-serial-number + 128-bit file ID rather than by path or name, so a renamed or moved file is still found and a different file later taking the old path is left alone. Before `obit rm` touches anything it resolves the real path on disk and refuses drive roots/system directories/the user profile itself — explicitly defending against shell-quoting bugs where `rm -rf "$OUT"/` can expand to `rm -rf /`. A resident tray daemon with self-heal diagnostics keeps the graveyard and auto-expiry policies running in the background.

## Maturity
Emerging. Created 2026-11-11 (about four weeks old at review), 139 stars, 13 forks, 1 subscriber, 0 open issues, pushed the day of this review. 576 of 582 total commits are from the solo author (plus dependabot); every version since 0.0.1 has reportedly been built and used in repositories the tool itself watches (genuine dogfooding, not the self-filed-issues inflation pattern flagged elsewhere in this catalog — there are simply no open issues to inflate).

## License
MIT, confirmed via GitHub API.

## Alternatives
- OS trash/recycle bin — doesn't catch CLI- or agent-issued shell-level `rm -rf`.
- Destructive Command Guard / dcg (catalogued) — blocks risky commands outright rather than making them reversible; a different, complementary safety strategy.
- Manual backup before letting an agent run anything destructive — what most people actually do today, inconsistently.

## Risks / Limitations
- Solo-maintained, 1 subscriber, four weeks old — short track record despite a surprisingly substantial commit history.
- Delete-guard interception depends on correctly recognizing the destructive command across shells and agents; verify behavior on your own setup before relying on it for anything irreplaceable.
- Desktop app distribution is early-stage; check release-artifact signing before installing on a work machine.

## Recommendation
USE NOW — low-risk, local-only, directly addresses a real failure mode of AI-agent-driven development. Worth installing and enabling the delete guard in any repo an agent is given shell access to.

## Change History
### 2026-12-08
First discovered and reviewed. Rotation slot 7 (experimental projects and hidden gems), surfaced via Hacker News Show HN feed (hn.algolia.com). Today's Small but High-Leverage Utility.

### 2026-12-22
Meaningful update: v2.5.1 → v2.8.2 (five releases). The material change is folder-policy scope moving from top-level-only to recursive (`--scope recursive`, per-file aging up to 8 levels deep, with leaf-empty-directory cleanup), plus a new protected-folders exclusion (`IgnoreDirs`/`--ignore-dir`) so specific subtrees can opt out of burial entirely. Remaining releases (v2.6.0, v2.8.0, v2.8.2) are desktop-UI polish and a Windows tray boot-race bug fix — not independently meaningful. Now 169 stars, 13→(unchanged tier) forks not re-checked individually this run. Recommendation unchanged (USE NOW); score nudged 7.5 → 7.6 to reflect the recursive-scope capability expansion.
