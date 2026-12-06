# Scrumboy

## Summary
A self-hosted, zero-external-dependency (SQLite) project-management/issue tracker: realtime Kanban boards, custom workflows and priority tiers, outbound webhooks, a GitHub App integration, an MCP (JSON-RPC) server for AI agents, an append-only audit trail, 23-language i18n, a native Android app and PWA, and anonymous/public shareable boards.

## Why I Should Care
SQLite-only means there is genuinely nothing to provision beyond the binary or container — the lowest-friction self-hosted Jira alternative reviewed in this catalog so far. It has real organic engagement (454 stars, 6 subscribers, 45 forks, 21 open issues — a healthy, non-inflated ratio) and unusually deep documentation for a project this size, including a GitHub App integration and an MCP server for AI agent clients.

## Problems It Can Remove
- Paying for Jira/Linear/Trello for personal or small-team task tracking.
- Provisioning a database just to run a project tracker — SQLite is bundled.
- Building a separate roadmap/changelog page for a small product — public read-only boards cover it.

## Practical Uses
- A zero-setup personal or small-team kanban tracker — no database to provision, just a Docker run or a single binary.
- Letting Claude Code or Cursor create/update/move stories directly through the MCP server instead of manual board upkeep.
- A throwaway anonymous board (`/anon`) for a quick ad hoc sprint or client-facing planning session with no account needed.
- A published public read-only board as a lightweight roadmap page for a side project, without standing up a separate changelog/roadmap tool.

## Product Opportunities
- The public read-only boards feature could substitute for a dedicated roadmap/changelog micro-tool on a small product's marketing site.

## Agent / Automation Opportunities
MCP (JSON-RPC) server lets Claude, Cursor, and other MCP-compatible clients manage projects and stories directly. Outbound webhooks fire on story lifecycle events, assignment, and due-soon reminders for further automation. The GitHub App integration (opt-in, Full Mode) lets an instance discover and link repositories, with signed webhook ingestion driving in-app notification rules — read-only, no automated writes back to GitHub.

## Integration
Single Go binary with an embedded SQLite database (`./data/app.db`) — no external DB to run. Official Docker image on ghcr.io, a docker-compose build-from-source path, and native Windows/macOS executables (unsigned/unnotarized on macOS, so expect Gatekeeper friction on first run). A native Android app (Capacitor) connects to a running server; a PWA is also installable. Integration effort: **Low** — genuinely closer to zero-config than most self-hosted tools in this catalog.

## Architecture Notes
Go backend with an embedded SQLite store; realtime board sync for collaborative editing. Audit trail is an append-only `audit_events` table logging todo/member/project/link actions. Backup/restore works via JSON or a `.sbz` archive export, with Trello-import support for migrating an existing board.

## Maturity
Emerging: v3.45.0 (released 2026-11-28), created 2026-03-22. Single-maintainer signal (6 subscribers) but active CI, Snyk monitoring, and an OpenSSF Scorecard badge — unusually mature tooling hygiene for the apparent team size.

## License
AGPL-3.0. Same network-use source-disclosure obligation as any AGPL project if run as a hosted service for others; unproblematic for internal/personal use.

## Alternatives
- Jira, Linear, Trello — the paid SaaS this targets directly.
- Plane.
- Already-catalogued BureauCat — Postgres-backed, enterprise approval workflows, SSO, Zerodha-built; pick BureauCat for compliance-grade audit trails, Scrumboy for a lighter zero-config setup.

## Risks / Limitations
- AGPL-3.0 — flagged per policy.
- Single maintainer signal (6 subscribers) — bus-factor risk for anything beyond personal/small-team use.
- macOS release binaries are unsigned/unnotarized, so Gatekeeper friction on first run.
- SQLite backing store caps horizontal scaling for a larger team.

## Recommendation
**USE NOW** — low enough friction (single binary, SQLite, Docker) to try immediately for personal or small-team task tracking, with MCP support as a bonus for agent-driven workflows.

## Change History
### 2026-12-06
Initial catalog entry.
