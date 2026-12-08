# PatchScope

## Summary
Zero-install CLI (`npx patchscope` / `bunx patchscope`) and GitHub Action that runs deterministic, rule-based analysis over a Git diff to flag breaking API/route/schema changes, leaked credentials, and regression risk — destructive SQL, critical-file churn, removed tests, privileged CI workflow edits. No LLM call, no API key, no account; findings are explainable heuristics, not a model's guess.

## Why I Should Care
This is exactly the kind of pre-commit/CI gate a MERN+AWS team ends up hand-rolling piecemeal (a credential-leak grep here, a "did you change this route" reminder there) and never finishes. PatchScope ships the whole thing as one command, with SARIF/Markdown/JSON output ready for CI or a PR comment.

## Problems It Can Remove
Hand-written regex for credential leaks in diffs; a manual checklist for "did this change a public API/HTTP route/GraphQL or OpenAPI schema"; ad hoc detection of destructive SQL or newly privileged CI workflow permissions sneaking into a PR; building a GitHub Action wrapper and SARIF exporter from scratch.

## Practical Uses
- `npx patchscope --staged --interactive` before every commit to review exactly what's staged.
- `npx patchscope HEAD~1..HEAD --ci --fail-on high --markdown` in CI, piped into a PR comment or `$GITHUB_STEP_SUMMARY`.
- `npx patchscope --pr <url>` to review a public GitHub PR without cloning it.
- Export SARIF to feed an existing code-scanning dashboard.
- Use the typed ESM API from the npm package for custom tooling instead of shelling out.

## Product Opportunities
The deterministic, no-LLM diff-risk model is a reusable building block for a pre-merge security/regression gate inside an internal dev platform or a PTaaS-adjacent review product — no per-call AI cost, no vendor API dependency, and the logic is auditable.

## Agent / Automation Opportunities
SARIF/JSON output is directly agent-consumable: a coding agent can run `patchscope --json` against its own diff before handing control back to a human, self-checking for breaking changes or leaked credentials first. Also wraps cleanly as a CLI-based MCP/agent tool.

## Integration
Installation: `npx --yes patchscope` or `bunx patchscope`, no install step, no account.
Deployment: GitHub Action (`.github/workflows/*.yml` snippet in the README), npm library for custom integration, or a browser workspace for visual inspection.
Interfaces: CLI, GitHub Actions, npm/ESM API, SARIF/JSON/Markdown output.
Integration effort: **Low** — one `npx` command or a five-line Action step; no config required to get useful output, `--config patchscope.json` for rule-severity tuning.

## Architecture Notes
Findings are deterministic heuristics evaluated directly against the diff text/AST-level signal (visible public signatures, HTTP routes, GraphQL/OpenAPI schemas, credential-like literals, critical files, branch points, destructive SQL, test changes, privileged workflow permissions) rather than an LLM call — the project's own docs are explicit that this trades recall for reproducibility and zero cost, and ask users to confirm findings against the actual code.

## Maturity
Emerging. Created 2026-10-23 (46 days old at review), 424 stars, 100 forks, 14 subscribers, 1 open issue — a healthy fork:star ratio for a repo this age, suggesting people are actually using it, not just starring it. Active release cadence (v2.1.0 shipped the day before this review).

## License
MIT, confirmed via GitHub API license field and the npm registry's license field directly (not inferred from README).

## Alternatives
- Danger JS — a similar diff-based CI gate, but rules have to be hand-written per repo rather than shipped built-in.
- LLM-based PR-review bots — require an API key and a model call per diff; PatchScope's heuristics are deterministic, free, and reproducible.
- Projections (githubnext/projections, catalogued this same run) — a general change-visualization framework (extractor/comparator/renderer), not a specific risk-flagging gate; complementary rather than competing.

## Risks / Limitations
- Heuristic/regex-based — the project's own docs say to confirm findings against the full code and its tests, not trust them blindly; false negatives are possible on obfuscated breaking changes.
- 46 days old, 14 subscribers — good engagement signal but still a short track record.
- Requires Node.js 22+ (or Bun) to run via npx/bunx.

## Recommendation
USE NOW — zero-install, zero-config, zero-risk to try (`npx patchscope --staged --interactive`). Worth wiring into CI (`--fail-on high`) once the default rule set has been sanity-checked against one real PR in this stack.

## Change History
### 2026-12-08
First discovered and reviewed. Rotation slot 7 (experimental projects and hidden gems), surfaced via GitHub search/repositories topic:developer-tools query sorted by recent update.
