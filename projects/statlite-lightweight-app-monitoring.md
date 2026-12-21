# StatLite

## Summary
Single Go binary that polls application metrics endpoints (Spring Boot Actuator, native Express/Fastify/Hono/NestJS/FastAPI/Django/Flask/Laravel/Symfony/Axum/Actix targets, or a generic JSON endpoint via "StatLite Metrics v1"), stores history in local SQLite, and serves built-in dashboards and alerting — without standing up Prometheus or Grafana.

## Why I Should Care
For a small VPS/EC2-hosted Node/Express or NestJS service, running Prometheus + Grafana is disproportionate operational overhead. StatLite gives traffic, latency, CPU, memory, and health history with one binary at ~15 MiB idle memory and ~1.2 GiB disk for five apps at 90-day retention — a realistic fit for side projects, client deployments, or the MSSP admin-portal's own infra.

## Problems It Can Remove
- Standing up and maintaining a Prometheus + Grafana stack just to see latency/error-rate history on one or two small services.
- Hand-rolled health-check cron jobs with no historical charting.
- Sending application metrics to a third-party monitoring SaaS for low-traffic services where that's overkill.

## Practical Uses
- Monitor an Express/NestJS API on a small EC2 instance or VPS without adding a metrics stack.
- Point it at Caddy/Traefik to get HTTP traffic and latency visibility on a reverse-proxied deployment.
- Use the generic "Metrics v1" JSON endpoint for a Next.js app or any framework without a native target.
- Set up Telegram/webhook alerting via the provided cron/systemd-timer recipes for collection failures or elevated 5xx rates.

## Product Opportunities
A lightweight monitoring layer like this could be bundled into a client-facing admin portal as "included observability" without the cost of running a shared Prometheus/Grafana stack per client.

## Agent / Automation Opportunities
No MCP/agent-specific surface; it exposes a small external API (`docs/api.md`) that a script or agent could poll for current health/metric state, but this is an infra tool, not an agent tool.

## Integration
Single Go binary, installable on macOS/Linux (Windows supported too). No external dependencies beyond the target application's existing metrics endpoint. Low integration effort for any already-instrumented framework (Express/NestJS via the native target); slightly higher if a custom endpoint needs to be added for an unsupported stack.

## Architecture Notes
Deliberately scoped to predefined metrics with built-in charts rather than an open-ended query language — the tradeoff documented explicitly in its own `docs/monitoring-options.md` (capabilities vs. limitations vs. Prometheus/Grafana). No telemetry sent anywhere; all polling and storage stays local.

## Maturity
Emerging. Created 2026-07-14, 351 stars, 11 forks, v0.11.1 released 2026-12-18, actively pushed (same day as this review). Effectively one dominant maintainer (485 commits) but with external issue filers including a recognizable name from the Micrometer/observability community.

## License
MIT. No commercial-use restriction.

## Alternatives
Prometheus + Grafana (heavier, the mainstream default), Netdata (broader scope, more resource-hungry), hosted APM SaaS (Datadog, New Relic — paid, sends data off-box).

## Risks / Limitations
- Solo-maintainer project; bus-factor risk if sole maintainer stops.
- Predefined-metrics model means no ad-hoc querying — fine for the stated use case, a real limitation if requirements grow past "small server dashboard."

## Recommendation
PROTOTYPE — stand it up against one small Node/Express service already running on a VPS or EC2 instance to judge whether its predefined dashboards are sufficient before considering it for anything client-facing.

## Change History
### 2026-12-21
Discovered and reviewed. GitHub API verified: MIT, 351 stars, 11 forks, created 2026-07-14, v0.11.1 released 2026-12-18. README confirmed via raw.githubusercontent.com, including native Express/Fastify/Hono/NestJS targets.
