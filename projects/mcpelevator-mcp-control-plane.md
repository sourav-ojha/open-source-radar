# mcpelevator

## Summary
Self-hosted control plane that turns stdio-only MCP servers (`npx -y …`, `uvx …`, a command, a Docker image) into authenticated, remote Streamable HTTP endpoints, in one container. It also proxies existing remote MCP servers behind the same auth layer, and can translate any OpenAPI document or GraphQL endpoint into MCP tools. Built on FastMCP for protocol bridging; mcpelevator is the supervision, auth, and UI layer around it.

## Why I Should Care
Most MCP servers assume the client can spawn a local process. That breaks the moment the client is a phone, a teammate's machine, or anything that isn't the box the server was installed on. mcpelevator is the piece that would otherwise have to be hand-built (a process supervisor + reverse proxy + token auth + UI) to make a local-only MCP server reachable from anywhere.

## Problems It Can Remove
Hand-rolling a bearer-auth reverse proxy in front of each stdio MCP server to make it reachable from Claude mobile or another remote client; writing an OpenAPI-to-MCP or GraphQL-to-MCP translation layer from scratch; building process supervision (start/stop/restart, per-server logs, health state) for a fleet of local MCP servers.

## Practical Uses
- Run a filesystem/memory/time MCP server locally but reach it from Claude mobile or a teammate's laptop through one authenticated URL.
- Put bearer auth and a consistent endpoint shape in front of an already-remote MCP server.
- Turn an internal REST API's OpenAPI doc, or a GraphQL endpoint, into MCP tools without writing a bridge by hand.
- Scope a token to one server or a named group of servers, then revoke it independently when a client is retired.
- Front an MCP fleet with SSO/OIDC + SCIM for a small team instead of distributing per-person tokens by hand.

## Product Opportunities
The control-plane pattern itself (SQLite SSOT + Kubernetes-style reconciler converging supervised processes to desired state) is a reusable architecture for any "run a fleet of untrusted local processes and expose each safely" product, not just MCP.

## Agent / Automation Opportunities
This *is* MCP-ecosystem infrastructure: a catalog browser for public MCP directories, one-click install, and a REST/OpenAPI surface (`/s/<slug>/rest/<tool>`) so non-MCP clients (curl, GPT Actions, automation scripts) can call the same tools.

## Integration
Deployment: single Docker container (FastAPI + SvelteKit SPA + SQLite), self-hosted only (no managed cloud option seen).
Interfaces: Streamable HTTP (MCP), REST/OpenAPI per server, web UI.
Integration effort: **Low** — one container, guided add-server flow, works immediately for local testing.

## Architecture Notes
SQLite is the single source of truth; a reconciler loop converges actually-running supervised processes to the desired state recorded there (the same idempotent-reconciliation pattern Kubernetes controllers use), so restarts and crashes self-heal rather than needing manual intervention. Each enabled server runs as its own supervised bridge process on a loopback port, giving fault isolation and real PID/logs per server rather than one shared process for everything.

## Maturity
Emerging. Created 2026-06-26, 7 stars, 1 fork, 6 contributors (including a Claude-authored commit history and automated dependency-update bots), but shipping a release the same day as this review (v1.11.1) and 100 commits in the last 30 days — genuinely active, just small and early in visibility.

## License
MIT (verified via LICENSE file). FastMCP, the protocol-bridging dependency it builds on, is Apache-2.0 — no restrictive dependency hiding underneath the MIT surface license.

## Alternatives
- AgentDock (already catalogued) — a tool *runtime* giving agents file/shell/git/browser access, not a transport bridge for existing MCP servers.
- DatI (already catalogued) — a semantic gateway specifically for relational/analytical databases, narrower scope.
- ThinkWatch (already catalogued) — a security/audit gateway (PII redaction, prompt-injection blocking) sitting in front of LLM+MCP traffic, a different problem (safety, not reachability).
- Hand-rolling: `nginx` + a token check + `supervisord` per server, which is exactly what mcpelevator replaces.

## Risks / Limitations
- Small team, 0 subscribers watching the repo — track record is short.
- The control-plane `api` container needs enough trust to supervise arbitrary child processes; run it on a host you control, not shared infra.
- OpenAPI/GraphQL-to-MCP translation quality depends on how well-specified the source document is — verify generated tools before trusting them with write access.

## Recommendation
PROTOTYPE — self-host it against two or three already-trusted local MCP servers (filesystem, memory) before trusting it with anything that touches real credentials or production systems.

## Change History
### 2026-12-01
First discovered and reviewed. Rotation slot 7 (experimental projects and hidden gems), surfaced via GitHub search for MCP-related repos sorted by recent update.

### 2026-12-08
Meaningful update: v1.11.1 → v2.0.3. The console's Settings section is retired in favor of dedicated Workloads/Access/Network pages (a breaking change for anyone scripting against the old Settings routes — legacy bookmarks route through a compatibility layout). Added server export/import in mcpelevator's own JSON format (`GET/POST /api/servers/export|import`, secrets excluded), public-URL configuration and verification from Network, scoped bearer tokens issuable from Server Overview, a keyboard command palette, bulk server lifecycle actions, and a real fix for the Docker image failing to build/start. Still 7 stars, 0 subscribers, 1 fork — status stays PROTOTYPE, score nudged 7.7→7.8 for the genuine maturity and UX consolidation.
