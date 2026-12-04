# DataCat

## Summary
Self-hosted observability in one Node.js/TypeScript app: metrics, logs, distributed traces,
dashboards, infrastructure maps and alerts. Stores telemetry in PostgreSQL or ClickHouse,
accepts OpenTelemetry (OTLP) traffic natively, and additionally accepts the Datadog Agent's
own intake protocol — an already-deployed Datadog Agent can point at it directly, no
re-instrumentation required. Built by Replit.

## Why I Should Care
Consolidates what would otherwise be a Prometheus + Loki + Tempo + Grafana stack (or a paid
Datadog/New Relic bill) into one deployable service with a single `docker compose up`.
Directly useful for the MSSP admin-portal SaaS as a self-hostable monitoring layer that
doesn't require integrating a third-party vendor.

## Problems It Can Remove
- Assembling and operating 3-4 separate observability services for a side project or small
  client deployment.
- A recurring Datadog/New Relic bill for a project where self-hosting is acceptable.
- Writing a custom OTLP ingestion endpoint and trace-waterfall UI from scratch.

## Practical Uses
- Point existing OpenTelemetry-instrumented Node/Python services at it with zero code changes.
- Trial a Datadog-to-self-hosted migration by pointing an already-deployed Datadog Agent at
  DataCat's compatible intake before touching any instrumentation code.
- Single-process observability backend for a client's self-hosted deployment where a full
  Prometheus/Loki/Tempo/Grafana stack is excessive operational surface.
- Webhook/Slack-notified monitors on metrics, logs or traces.

## Product Opportunities
- Bundled observability layer inside a self-hosted product offering instead of integrating a
  third-party SaaS.
- White-labelable monitoring add-on for a client's self-hosted deployment.

## Agent / Automation Opportunities
- OTLP endpoint that an already-catalogued agent-observability tool (Ratel, AgentSight) could
  point traces at for a fully self-hosted pipeline.
- `GET /api/v1/intake/stats` gives a scriptable per-intake-path health signal an ops script
  or agent could poll.

## Integration
Docker Compose quick start (clone, set `.env`, `docker compose up -d --build`); from-source
install needs Node.js 22.15+, pnpm 10.11.0, PostgreSQL 14+. One production process serves the
API, web UI, installer and downloads — no separate frontend server. Agent binaries and SDK
packages are separate release assets that must be placed in `downloads/` to be served from a
self-hosted instance. Integration effort: Low.

## Architecture Notes
Single Node process for API + web UI + installer/downloads simplifies ops versus a
multi-service observability stack. Storage is pluggable (Postgres default, ClickHouse
optional for telemetry at scale) rather than hard-committing to one engine. The dual-protocol
intake (native OTLP plus Datadog Agent wire-compatibility) is the differentiator: it functions
as a drop-in replacement for an existing Datadog Agent deployment without requiring
re-instrumentation first.

## Maturity
Emerging / pre-1.0. CHANGELOG lists 0.1.0 as "unreleased"/first public release — no tagged
GitHub release exists yet. 637 stars, 69 forks, 1 subscriber, 1 open issue; created
2026-11-17, pushed 2026-11-30. CI runs typechecks, unit tests, dependency/vulnerability
audits, end-to-end checks on both storage backends, library/agent tests, a Docker build and a
secrets scan on every PR.

## License
Apache-2.0, confirmed via LICENSE file. No restrictions on commercial or SaaS use. README
explicitly disclaims Datadog affiliation — "Datadog" is referenced only to describe protocol
compatibility.

## Alternatives
- Grafana + Prometheus + Loki + Tempo (assumed known; more moving parts, no Datadog-agent
  compatibility).
- SigNoz (established self-hosted OTel-native observability platform, not independently
  vetted this run) — more mature but ClickHouse-only and more operational surface.
- Monoscope (already catalogued) — narrower scope, natural-language-querying focus rather
  than DataCat's broader Datadog-replacement framing.

## Risks / Limitations
- Pre-1.0, no tagged release — evaluate stability before depending on it for anything
  production-critical.
- Elevated star:subscriber ratio (637:1) typical of a freshly-launched repo, though the
  Replit org itself is independently verified as genuine (blog: replit.com, 3,615 followers,
  created 2011).
- Agent binaries/SDKs are separate release assets you must self-host — one more moving part.

## Recommendation
PROTOTYPE — run it against one real service's OpenTelemetry traffic before relying on it for
anything production-facing; the architecture and protocol compatibility are strong enough to
be worth testing now despite the pre-1.0 status.

## Change History
### 2026-12-04
Discovered. GitHub API verified Apache-2.0, 637★/69 forks/1 subscriber, created 2026-11-17.
Confirmed genuine Replit org. Default branch is `develop`, not `main`.
