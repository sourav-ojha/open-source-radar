# Achander

## Summary
Achander (formerly `a11y-toolkit`) is a zero-dependency, zero-telemetry WCAG 2.2 accessibility auditor built for coding agents, developers, and CI. It audits a URL or local HTML file, explains how to fix each finding, re-audits to confirm the fix, and exports a verifiable evidence pack for human review. It ships as a CLI (PyPI + npm), an MCP server (stdio), and a browser extension (Lince).

## Why I Should Care
Accessibility is normally either skipped entirely or handled by a paid scanning SaaS (axe DevTools Pro, Siteimprove, etc.). Achander gives a CI-integrable, MCP-wired, locally-run auditor with no telemetry and no per-scan cost — directly useful both for his own products and for the MSSP/PTaaS context where accessibility/compliance evidence sometimes matters.

## Problems It Can Remove
- Removes manual WCAG auditing or a paid SaaS subscription for baseline accessibility checks.
- Removes the "catch a regression after it ships" problem by running the same audit in CI on every PR.
- Removes the gap between "an AI agent wrote this UI" and "someone checked it's accessible" — the MCP server lets a coding agent call the auditor itself before declaring a task done.

## Practical Uses
- CI step that fails a PR when a WCAG 2.2 regression is introduced (diff against a previous audit).
- Wire the MCP server into Claude Code/Codex so agent-written UI gets accessibility-checked as part of the same session, not as an afterthought.
- Contrast-ratio checks (`achander pair`) during design-system work.
- Generate an evidence pack for a client or compliance review (EN 301 549, RGAA, Section 508 profiles supported).

## Product Opportunities
Could be embedded as a feature in an admin-portal SaaS (e.g. his MSSP admin portal) to offer accessibility-compliance evidence as part of a broader audit/report product, without taking on a dependency on a paid third-party scanner.

## Agent / Automation Opportunities
Ships a first-class MCP server (`a11y-toolkit-mcp` via `uvx` or `npx`) — an agent can call `a11y_contrast_pair` or run a full audit directly, verify its own fix, and only report done once the re-audit passes. This is a genuine "agent checks its own work" loop rather than a bolt-on.

## Integration
`uvx --from a11y-toolkit achander audit --url ...` or `npm`/`pip` install; MCP server registration is a one-line stdio command. No server to run, no database. Integration effort: **Low**.

## Architecture Notes
Zero core dependencies, no language model involved in producing a result (findings are deterministic, rule-based against WCAG 2.2 criteria). OIDC-signed releases, OpenSSF Scorecard and Best Practices badges, ACT (Accessibility Conformance Testing) rules assisted-review at 37/37 approved rules complete — a level of supply-chain and conformance rigor uncommon in a 32-star repo.

## Maturity
Emerging but credible — created 2026-08-22 (~4 months old as `achander`, built on the pre-existing `a11y-toolkit` project), 32 stars / 1 fork, current version v5.68.0 (PyPI), actively released. Built by named accessibility specialists in Galicia, Spain, with a public hosted-monitoring product (achander.com) using the same engine — a real team behind it, not a solo weekend project despite the low star count.

## License
MIT. No commercial-use restrictions.

## Alternatives
axe-core / axe DevTools (the mainstream open-source baseline, already assumed known), Siteimprove/Monsido (paid SaaS), Pa11y (older, less actively maintained CLI-only tool, no MCP/agent integration).

## Risks / Limitations
- Low star count (32) despite genuine engineering quality — adoption outside its own hosted product is unproven.
- Browser-check mode requires the same Python environment as Playwright; adds a dependency for that specific feature.

## Recommendation
USE NOW — low integration effort, real conformance rigor, and the MCP "agent checks its own accessibility work" loop is directly useful for anyone shipping AI-generated UI.

## Change History
### 2026-12-15
Initial discovery and review. Slot 7 (experimental projects and hidden gems) run.
