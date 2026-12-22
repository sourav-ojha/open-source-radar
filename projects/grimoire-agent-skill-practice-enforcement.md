# Grimoire

## Summary
A package manager for AI-agent "best practice" skills: declare required practices (e.g. ADRs, contract testing, feature-toggle rollout) in `grimoire.toml`, install them with `grimoire install` from a 1,300+-skill official library (`grimoire-core`) or any git repo packaged to the same standard, and have the agent route to the right skill automatically. `grimoire check` then verifies — criterion by criterion — whether a project actually followed its declared practices, gating CI on the result, not just linting that a `CLAUDE.md`-style file is syntactically present.

## Why I Should Care
Agent skill files today are mostly ad hoc — a growing pile of markdown an agent may or may not consult. Grimoire turns that into something versioned, lockfile-pinned, and CI-enforceable, and the skills themselves are sourced to a named institution or study rather than invented, which matters if he wants an agent to actually apply something like Google SRE practice or a recognized security-review standard rather than a plausible-sounding paraphrase of it.

## Problems It Can Remove
Writing and maintaining a growing, un-versioned pile of project-specific `CLAUDE.md`/skill instructions by hand; an agent silently skipping a best practice it was never told about; "looks like it followed the standard" code review with no actual verification step.

## Practical Uses
- Declare required practices for a project (e.g. `apply-feature-toggles`, `design-contract-testing`) in `grimoire.toml`, shared across a team via `grimoire.lock`.
- Run `grimoire check` in CI to gate merges on whether declared practices were actually followed, not just present in a file.
- Use MCP mode so the full 1,300+-skill library is searchable on demand instead of bloating every agent's system-prompt skill listing.
- Mix official `grimoire-core` skills with company-internal or personal skill packages in one `grimoire.toml`.

## Product Opportunities
None direct for his own products, but the CI-enforcement pattern (declare a standard, verify compliance criterion-by-criterion, gate on it) is reusable for any internal tool that needs to prove an agent followed a required process, including compliance-adjacent MSSP/PTaaS deliverables.

## Agent / Automation Opportunities
Works with Claude Code, Copilot, Codex, Gemini, OpenCode, Pi, and 8+ other agents via a shared `~/.agents/skills` convention; this is explicitly agent-infrastructure, not a human-facing tool.

## Integration
Install via the `grimoire` CLI (details in repo); skills declared in `grimoire.toml`, pinned via `grimoire.lock`.
Integration effort: **Medium** — requires adopting the `grimoire.toml`/lockfile workflow and trusting the CI-check step, rather than a drop-in one-liner.

## Architecture Notes
Skills are described as "named, citable, executable units of expert practice" — one concept, one source, one set of steps — each following a published `STANDARD.md` (sourced, with adoption evidence and verifiable steps) rather than being freely authored prose. `grimoire check`'s "semantic compliance, not syntax checking" framing is the core differentiator from existing CLAUDE.md-linting tools.

## Maturity
Emerging. `grimoire` created 2026-06-03 (~6.5 months), 48 stars, 2 forks, 1 subscriber, v0.4.0 (released 2026-12-07). Companion `grimoire-core` skill library created 2026-06-18, 11 stars, 1 fork. Solo-maintained by an established longer-term open-source maintainer (visible sponsor/Patreon/Liberapay/Ko-fi infrastructure suggests a maintainer with existing projects, not an overnight account), but community size and external validation are still small.

## License
MIT, confirmed via GitHub API and repo LICENSE file. No commercial-use restriction.

## Alternatives
Hand-written `CLAUDE.md`/`AGENTS.md` files (no versioning, no enforcement), generic skill-sharing repos (no CI-verification layer), linters that check file presence/syntax rather than semantic compliance.

## Risks / Limitations
- Small community (48 stars, 1 subscriber) for a fairly ambitious scope (1,300+ skills across 26 domains) — verify skill quality/accuracy on a sample before trusting `grimoire check` verdicts wholesale.
- "Semantic compliance" checking is itself LLM-mediated, which means the enforcement layer can itself be wrong; treat it as assistive, not a formal guarantee.
- Ecosystem is new enough that community (non-official) skill packages following the standard are not yet widely available.

## Recommendation
PROTOTYPE — try it on one side project: declare 2-3 practices already followed informally, run `grimoire check`, and see whether its verdicts match reality before adopting it for CI gating.

## Change History
### 2026-12-22
First discovered and reviewed. Rotation slot 7 (experimental projects and hidden gems), surfaced via GitHub search/repositories.
