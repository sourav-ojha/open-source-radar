# Backlot

## Summary
A local emulator for enterprise SaaS APIs — Slack, Gmail, Google Drive (Docs/Sheets/Slides), Microsoft Teams, GitHub, Jira, Confluence, Notion, Linear, HubSpot, Fireflies and Amazon S3 — reproducing real response shapes, pagination, authentication, vendor-shaped errors and per-document ACLs over a deterministic SQLite corpus you control. Point an official vendor SDK at it by changing one base URL and get real request/response behavior, with no vendor account, no OAuth approval, no secrets in CI and no network.

## Why I Should Care
Testing an integration against "the shape of the real API" rather than a hand-written mock is a recurring, underrated pain — pagination bugs, auth edge cases and vendor-specific error formats are exactly what hand-written mocks miss. Backlot implements the other side of 11 real integrations' contracts in one process.

## Problems It Can Remove
Replicating pagination, auth, error shapes and ACL-filtered views correctly for even one vendor API is a multi-day task; Backlot ships 11 of them pre-built and endpoint-matrix-documented, with a bug-tracker contract (an implemented endpoint that diverges from the real API is treated as a bug).

## Practical Uses
- Integration-test a Slack/Gmail/Drive/Teams/GitHub/Jira/Notion/Linear/HubSpot/S3 integration in CI with no live vendor credentials
- Let a coding agent spin up a mock Slack workspace or Jira project on demand to develop against, via its skill/MCP tools
- Reproduce a specific vendor pagination or ACL edge case deterministically instead of depending on live account state
- Local development for a feature touching an enterprise SaaS API, without waiting on OAuth app approval
- Demo or onboarding flow against a stable, resettable corpus instead of a shared sandbox account

## Product Opportunities
Directly reduces the setup cost of building and testing SaaS integrations — relevant to any product (including an MSSP admin-portal) that connects to Slack/Jira/Notion/GitHub/etc. Could become the default local dev/test harness for future integration work instead of hand-written per-vendor mocks.

## Agent / Automation Opportunities
`backlot mcp` exposes every supported source as MCP tools over stdio; the repo is its own plugin marketplace, so a coding agent (Claude Code, Codex) can install the skill with no manual `pip install` first.

## Integration
Deployment: `pip install backlot`, run locally or in CI; in-process via `backlot.serve()` context manager (nothing to start/stop separately); fully offline after install (a bundled corpus ships with the package).
Interfaces: HTTP (served under each vendor's own path prefix, so official SDKs point straight at it), CLI, MCP server.
Integration effort: **Low**

## Architecture Notes
One SQLite corpus (messages, files, issues, authors, timestamps, threads, comments, labels, readers) backs every emulated service; Backlot derives stable IDs, users, groups and tokens from it, so every run serves the same records, the same ACL-filtered views and the same pages. Each vendor API is served behind its own path prefix on one local port.

## Maturity
Emerging, pre-1.0 (v0.1.3, released 2026-12-18). GitHub API verified: Apache-2.0, 232 stars, 165 forks, 2 subscribers, 180 open issues, created 2026-07-02. PyPI: `backlot` v0.1.3. Contributors: nuriyoo (130), khj809 (125), tony1233200 (59), abhinavrastogi2627 (39), jnohclee-rgb (28), mangeshraut712 (24), WynandVStaden (20) and others — a real multi-contributor team (Discord + X presence) consistent with a small funded startup, not a solo-author inflated-engagement signature. Sampled recent issues are the core team's own dogfooding/bug-tracking, not external complaints.

## License
Apache-2.0, confirmed via GitHub API and LICENSE file. No restrictions on commercial use, CI integration, or embedding in a product's test suite.

## Alternatives
- Hand-written per-test mocks (the status quo) — cover the happy path and the specific fields a test asserts on, not real pagination/auth/error behavior
- WireMock / Prism (generic HTTP-stub tools) — require hand-authoring each vendor's response shapes rather than shipping them pre-built
- Vendor sandbox accounts — real but slow to provision, rate-limited, and not deterministic across test runs

## Risks / Limitations
- Pre-1.0 (v0.1.3) — check the endpoint coverage matrix (`docs/supported-sources.md`) against what a specific integration actually calls before relying on it
- Python-first tooling (pip install, PyPI-published); the server itself is just HTTP so any language's SDK works as a client, but there's no npm-native install path yet
- 180 open issues on a young repo, though this reflects active internal development rather than reported instability

## Recommendation
**PROTOTYPE** (score 8.0/10) — worth trialing against one real SaaS integration's test suite (e.g. a Slack or Jira integration) to see how much of the vendor behavior it actually reproduces before adopting it as the default test harness.

## Change History
### 2026-12-19
First discovered and reviewed. Verified via GitHub API and PyPI.
