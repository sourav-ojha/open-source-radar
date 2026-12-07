# Stackpit

## Summary
A drop-in, self-hosted replacement for Sentry's event ingestion and browsing: a single Go binary with a single SQLite file (PostgreSQL optional), no external dependencies. It implements Sentry's envelope and legacy store protocols, so any existing Sentry SDK points at it with zero code changes.

## Why I Should Care
It directly removes a recurring SaaS line item — Sentry billing — for side projects or for his MSSP admin-portal SaaS, without touching any application code. It also ships one of the more deliberately-designed MCP endpoints seen in this catalog: scoped to orgs, with read/write/admin tool tiers, built specifically so an agent like Claude Code can be asked "why is production broken" and get a real answer from error/trace data.

## Problems It Can Remove
- Per-seat/per-event Sentry subscription cost.
- The operational weight of self-hosting official Sentry (which needs Postgres, Redis/Kafka, ClickHouse and several services) just to get basic error tracking.
- Manually digging through logs/traces when debugging a production incident — the MCP endpoint lets an agent query this directly.

## Practical Uses
- Point an existing app's Sentry SDK at a self-hosted Stackpit instance instead of sentry.io.
- Use the web UI/JSON API for issue triage, release health, and Web Vitals without a hosted dashboard.
- Give Claude Code (or any MCP client) the `/mcp` endpoint to investigate a broken deploy during a debugging session.
- Cron check-in monitoring via Sentry's monitor protocol.
- Migrate historical events/issues in from an existing Sentry instance when leaving the SaaS.

## Product Opportunities
- Self-host as the error-tracking backbone for his own products instead of paying per-seat Sentry pricing.
- The open-core model (free core + paid Slack/webhook/issue-filing integrations) is itself a template worth studying for his own micro-SaaS products.

## Agent / Automation Opportunities
Native MCP server (OAuth-gated, scoped to orgs, read/write/admin tool tiers) — an agent can query why production is broken directly, rather than through log scraping.

## Integration
Single binary or Docker image (ghcr.io/franzos/stackpit); SQLite by default, PostgreSQL optional for larger installs. Low effort — this is designed to be a drop-in replacement, including a migration path from an existing Sentry instance.

## Architecture Notes
Full Sentry-protocol compatibility (envelope + legacy store endpoints, every auth method) is the interesting engineering bet here: it means zero SDK migration cost, which is the single biggest friction point with most "Sentry alternatives." Issue grouping is fingerprint-based with regression/resolution tracking, same conceptual model as Sentry itself.

## Maturity
Emerging. Created March 2026, actively released through v0.4.22 by review time. Only 7 stars / 0 forks / 0 subscribers at review time, solo-maintained — but backed by real CI, an OpenSSF Scorecard badge, and signed container images, which is unusually disciplined engineering for this stage.

## License
MIT for the core (ingestion, grouping, web UI, JSON API, organizations/roles, OIDC SSO, email alerting, retention — README states this is "everything you need to run it in production"). A commercial license is required only for Slack/webhook alert delivery, filing issues into GitHub/Forgejo/GitLab, and a Prometheus `/metrics` endpoint. This is open-core feature gating, not a copyleft restriction — fully fine to embed the free core in a commercial product.

## Alternatives
- GlitchTip — the established self-hosted Sentry-compatible alternative, but requires Postgres + Redis + Celery, a heavier stack than a single binary.
- Self-hosted Sentry itself — full-featured but resource-intensive to operate.
- Highlight.io — broader observability platform, different operating model.

## Risks / Limitations
- Extremely small community and single-maintainer risk at review time.
- No long-term maturity track record yet.
- Open-core gating could expand to more features over time.
- SQLite-only deployments likely won't scale past a handful of low-traffic projects; PostgreSQL migration path exists but adds ops weight back.

## Recommendation
USE NOW for a side project or small SaaS where Sentry's bill or operational weight isn't justified — low integration effort, drop-in SDK compatibility, and a genuinely useful MCP endpoint. Revisit community health before depending on it for anything business-critical.

## Change History
### 2026-12-07
Initial discovery and review. v0.4.22.
