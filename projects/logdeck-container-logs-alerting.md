# LogDeck

## Summary
Self-hosted logs, alerting and container management for Docker and Podman, in one Go binary. Logs persist to disk so they survive restarts, rebuilds and container removal, and the project ships both a CLI and an MCP server so scripts and AI agents can read logs and act on containers directly.

## Why I Should Care
It replaces the specific failure mode of `docker logs` and Dozzle-style viewers: history disappears the moment a container restarts or gets removed during a redeploy. For anyone running Docker on EC2 without a full logging stack, that's a recurring, avoidable loss.

## Problems It Can Remove
- A lost-history log viewer during `docker compose up --build` or container churn
- A hand-rolled cron/webhook script for "alert me when a container dies or OOMs"
- Manually SSHing in to check container health across multiple hosts

## Practical Uses
- Primary log/alert dashboard for a small EC2/Docker fleet
- Mid-debugging-session log search (`logdeck grep "connection refused"`) from a terminal or an agent
- Editing env vars, memory/CPU limits and restart policy from the UI without recreating containers
- Multi-host view over Docker/Podman via socket, TCP or SSH

## Product Opportunities
Could anchor the "watch and alert on your own infra" baseline capability of an MSSP admin-portal product — persistent logs, alerting, and audit-friendly scoped tokens are the same primitives a client-facing monitoring feature would need.

## Agent / Automation Opportunities
Ships a first-party MCP server (`logdeck mcp` over stdio) and a `logdeck` CLI with scoped read/admin API tokens — usable immediately from Claude Code, Cursor, or any MCP-aware agent without building a wrapper.

## Integration
`docker run` with the Docker socket mounted; single binary, single persistent volume. No login by default — turn on authentication in Settings before exposing beyond localhost. Multi-host and Podman setup documented separately.

## Architecture Notes
Single Go binary with an embedded frontend; logs stored on disk rather than kept only in Docker's own log driver, which is the core design choice that differentiates it from Dozzle. Scoped API tokens (`read` vs `admin`) separate inspection from action.

## Maturity
Emerging — pre-1.0 (v0.12.0), but has a public website, docs site, CHANGELOG, GoReleaser pipeline, and an explicit "LogDeck vs Dozzle" comparison page.

## License
GPL-3.0, confirmed via GitHub API and LICENSE file. No open-core paywall. The copyleft applies to redistributing a modified LogDeck binary, not to other software that merely talks to it over its API/CLI/MCP — fine for internal/self-hosted use.

## Alternatives
- Dozzle — live-tail only, no persistence across restarts/removal, no alerting, no MCP
- Portainer — broader container management UI, no persistent searchable log history or alerting engine
- Grafana Loki + Promtail — far more infrastructure than needed for a single host or small fleet

## Risks / Limitations
- Pre-1.0: CLI/API surface could still shift between releases
- GPL-3.0 copyleft is relevant only if redistributing a modified binary
- Ships with no authentication by default

## Recommendation
USE NOW — low integration effort, directly replaces a real recurring gap in Docker-based infra, and the MCP/CLI surface is immediately usable in an agent workflow.

## Change History
### 2026-12-14
First catalogued. GitHub API verified: GPL-3.0, 155 stars, 11 forks, 1 subscriber, 0 open issues, created 2025-10-18, pushed 2026-11-18, current release v0.12.0.
