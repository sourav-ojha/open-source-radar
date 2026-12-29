# Botmop

## Summary
Botmop is a Rust CLI/TUI that finds and reclaims disk space used by idle Git worktrees created by Codex and Claude Code, on macOS and Linux. It shows per-project disk usage broken down by worktree, lets you selectively clean build/cache folders (Vite/VitePress builds, Swift package builds, Vite/Vitest caches, npm/pnpm packages, Playwright browsers) or remove whole finished worktrees, and can run automatically on an hourly schedule once a worktree is merged, unused, and quiet for three days.

## Why I Should Care
This is a narrow, real, and currently-unsolved annoyance for anyone running Claude Code (or Codex) across many Git worktrees: build artifacts and `node_modules` pile up per-worktree and nothing currently reclaims them deterministically. The author explicitly chose a dedicated deterministic CLI over "just an agent skill" so that cleanup decisions are repeatable and safe (e.g. it re-checks a build hasn't changed a file in `dist` after approval and skips it if so) rather than left to an LLM's judgment each time.

## Problems It Can Remove
- Manually hunting for and deleting stale `node_modules`/build caches across abandoned Claude Code/Codex worktrees.
- Accidentally deleting a worktree with uncommitted local changes, a `.env` file, or an open database lock.
- Running out of disk space on a machine that keeps many concurrent agent-driven worktrees around.

## Practical Uses
- Run `botmop` interactively to see which of several active projects' worktrees are safe to clean, sorted by reclaimable size.
- `botmop init` to set a standing rule that auto-clears build folders in idle worktrees every hour, or removes self-created worktrees after merge.
- `botmop clean --repo . --json` from a script or agent hook to preview a scripted cleanup before applying it.
- `botmop scan --repo . --json` to let an agent explain where disk space went, while Botmop itself still makes the actual deletion decision.

## Product Opportunities
None identified — this is a personal/local developer utility, not a product component.

## Agent / Automation Opportunities
Deliberately positioned as a deterministic complement to an agent skill rather than a skill itself: an agent can call `botmop scan --json`/`botmop explain <id>` to reason about disk usage, but the actual cleanup logic (CACHEDIR.TAG detection, merge-base verification, APFS shared-space accounting) stays outside LLM judgment.

## Integration
`brew install czekaj/tap/botmop` or `cargo install`. Single CLI binary, no server, no config required to start. Integration effort: **Low**.

## Architecture Notes
Detects "Finished" worktrees by confirming via Git that their changes reached the base (including matching squash merges), rechecking the base before removal rather than trusting a stale comparison; accounts for APFS copy-on-write shared data in its size estimates instead of over-reporting reclaimable space; keeps a 30-day (or configurable) local recovery copy of non-build files like `.env` before permanent deletion.

## Maturity
Early but unusually polished for its age — repo created 2026-12-17 (12 days old at review), current release v0.3.25 (2026-12-28), CI passing. Only 1 star, 0 forks, single apparent maintainer — essentially no external validation yet, but the README's depth (explicit safety docs, architecture doc, security doc, scripted dry-run mode) signals real engineering discipline rather than a weekend throwaway.

## License
MIT, confirmed via GitHub API. No commercial-use restrictions.

## Alternatives
Manual `rm -rf`/`git worktree prune`/ad-hoc shell scripts — there is no dedicated existing tool in this catalog for this specific problem; worktree bloat is a byproduct of the relatively new multi-worktree, multi-agent coding workflow this very catalog tracks.

## Risks / Limitations
- Single-maintainer, 12 days old, 1 star — essentially unproven outside the author's own use.
- Destructive-by-design tool category (disk cleanup); worth a dry-run/`--json` preview pass before enabling automatic hourly cleanup.
- macOS/Linux only; no Windows support mentioned.

## Recommendation
PROTOTYPE, and the pick for today's Small but High-Leverage Utility — worth trying in preview/scan mode on one machine with several Claude Code worktrees before opting into automatic cleanup.

## Change History
### 2026-12-29
Initial discovery and review. Slot 7 (experimental projects and hidden gems) run.
