# dumbmonit

## Summary
Self-hosted monitoring for servers, network gear, hypervisors, storage, applications and websites in one Rust binary, with an embedded web UI, an embedded VictoriaMetrics instance and SQLite config storage. Over 100 integrations, 38 notification channels, host agents for Linux/Windows/macOS/FreeBSD, enterprise sign-in (OIDC/SAML/LDAP/passkey), and an MCP server.

## Why I Should Care
It sits in a gap this catalog hasn't filled yet: Uptime Kuma (already excluded as mainstream) only does HTTP/TCP/ping uptime, while Zabbix/PRTG-class tooling is too heavy to stand up for a side project or a small infra footprint. This covers servers, network gear, hypervisors and storage in the same single container, which is closer to what running real infra (including MSSP-adjacent client environments) actually needs.

## Problems It Can Remove
- Stitching together Uptime Kuma (uptime) with separate host/network monitoring tooling
- Hand-rolled alerting scripts for maintenance windows, silences, and escalation across multiple channels
- A heavyweight Zabbix/PRTG install just to get host-agent-based monitoring for a small number of machines

## Practical Uses
- Single dashboard across an EC2 fleet, network gear, and hypervisors
- Wall-mode display or public status page for client-facing uptime reporting
- Alerting with maintenance windows and parent-device suppression (avoid alert storms when a switch goes down)
- Enterprise sign-in if ever exposed to more than one operator

## Product Opportunities
A plausible foundation for an "infra health" module inside the MSSP admin-portal, rather than building host/network monitoring primitives from scratch.

## Agent / Automation Opportunities
Ships an MCP server, so an agent can query infra/network/app health as a single source of truth instead of scraping a dashboard UI.

## Integration
`docker compose up -d`, single container with the Rust binary, embedded UI, embedded VictoriaMetrics, and SQLite for config. Host agents installed separately per platform. Helm chart and manifests available for Kubernetes.

## Architecture Notes
One Rust binary bundles the UI, starts its own VictoriaMetrics instance for time-series storage, and uses SQLite for configuration — a deliberately "dumb simple" single-process design rather than a microservices stack, which is the whole point of the name.

## Maturity
Emerging — explicitly pre-1.0. The README's own Limits section states the HTTP API and database schema can still change between minor versions, some integrations have only been tested against fresh instances rather than years-old production hardware, and auto-discovery is partial.

## License
MIT, confirmed via LICENSE file. No commercial-use restrictions.

## Alternatives
- Uptime Kuma — mainstream, excluded per standing policy; HTTP/TCP uptime only, no network gear/hypervisor/host-agent monitoring
- Zabbix / PRTG — far broader scope, but heavyweight to install and license for a single operator or small team
- Checkmk — similarly broad, heavier install/licensing model than a single container

## Risks / Limitations
- Explicitly pre-1.0 per its own documentation — API and schema can still change
- Only 2 active contributors behind a large feature surface — concentrated bus-factor risk
- Very low star count (2) relative to the claimed scope — worth a trial run before relying on it for anything business-critical

## Recommendation
PROTOTYPE — worth standing up against a real (non-critical) part of the infra to validate the integration breadth claims before depending on it, given the explicit pre-1.0 caveats.

## Change History
### 2026-12-14
First catalogued. GitHub API verified: MIT, 2 stars, 3 forks, 0 subscribers, 14 open issues, created 2026-09-15, pushed 2026-12-14. Contributors (laupernoe: 819 commits, Theroxat: 132, plus dependabot and one smaller contributor) show real, concentrated multi-person work despite the near-zero star count — treated as a genuine hidden gem rather than a thin/abandoned repo.
