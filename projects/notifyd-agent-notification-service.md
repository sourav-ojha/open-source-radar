# notifyd

## Summary
notifyd is a single ~12 MB Rust binary that gives an application one API call
(`POST /v1/send`) for email, SMS, WhatsApp, push, in-app, Telegram, Discord and Slack
notifications, handling queueing, provider failover, retries, idempotency, and
per-recipient quiet hours internally. PostgreSQL is its only dependency — no Redis, no
broker, no separate dashboard process. It also exposes the same operations over an
MCP server so an AI agent can inspect delivery status, retry failed sends, or manage
suppressions without a human-facing admin UI.

## Why I Should Care
This directly replaces the notification-provider-integration code (Resend/Twilio/FCM
SDK calls, retry logic, quiet-hours math, provider-429 handling) that otherwise gets
rebuilt per project. The MCP interface means an agent-run ops process ("digest what
needs attention") is a first-class mode, not an afterthought bolted onto a human
dashboard.

## Problems It Can Remove
- Per-project glue code integrating Resend/SMTP/Twilio/FCM/APNs/Web Push separately.
- Hand-rolled retry/backoff and provider-failover logic when a provider rate-limits.
- A notification-preferences/quiet-hours feature that would otherwise be built from
  scratch per product.
- The need for a human to be the only operator of notification infra — the digest + MCP
  tools let an on-call agent run it.

## Practical Uses
- One `/v1/send` call from a Node/Express backend replacing direct SDK calls to
  Resend + Twilio + FCM.
- Password-reset and transactional mail routed at `priority: "high"` so it never queues
  behind a bulk campaign.
- An AI agent polling the digest endpoint and retrying/suppressing failed sends via MCP
  tools instead of a human checking a dashboard.
- Self-hosted alternative to Novu/Courier for a product that needs multi-channel
  notifications without adopting a hosted SaaS.

## Product Opportunities
Small enough (single binary, 13 MB idle RAM) to bundle as the notification layer inside
a self-hosted product rather than depending on a SaaS notification vendor — relevant to
the MSSP admin-portal SaaS, which needs client-facing alerting without per-seat
notification-vendor pricing.

## Agent / Automation Opportunities
No admin UI by design — a digest endpoint plus MCP tools (jobs, retry, suppressions,
settings) are the intended operating surface, including for an agent acting as on-call.
Also listed in the MCP registry and on skills.sh.

## Integration
Docker image (`ghcr.io/rmzlb/notifyd`) or the Rust crate from crates.io. PostgreSQL is
the only runtime dependency. Integration effort: **Low** — one container plus a
Postgres connection string, then REST calls from existing application code.

## Architecture Notes
Everything (queue, priority ordering, pacing, retry, failover) runs inside the single
process against PostgreSQL rather than farming state out to Redis/a broker — a notable
contrast with most notification infra, which assumes Redis is available. Claimed
throughput: 44,000 notifications/sec accepted, 3,500/sec drained on a laptop, per the
project's own documented benchmark methodology (not independently reproduced here).

## Maturity
Early. Created 2026-03-25, 20 stars, solo-maintained, MIT. Latest GitHub release
v0.4.0 (2026-09-14); crates.io and container image published. The README's claim of
"three instances run in production today, one per company" is self-reported and
could not be independently verified.

## License
MIT. No commercial-use restrictions.

## Alternatives
Novu, Courier (hosted SaaS, assumed already known), Apprise (push-notification fan-out
CLI, no queue/failover/MCP layer). notifyd's distinction is the single-Postgres-only
binary plus the MCP-first operating model — no admin UI to build or host.

## Risks / Limitations
- Solo-maintained with only 20 stars — real bus-factor and longevity risk for anything
  depending on it for production notifications.
- Latest tagged release (Sept) lags recent repository activity (Dec commits), so verify
  which features are actually shipped in the released binary vs. in-progress on `main`
  before depending on anything not covered by v0.4.0.
- Production-use claim in the README is unverified self-reporting.

## Recommendation
PROTOTYPE — worth a trial for a side project's transactional notifications given the
zero-new-infrastructure story (reuses an existing Postgres), but the solo maintainer
and small release-vs-activity gap argue against depending on it for anything
business-critical yet.

## Change History
### 2026-12-24
Initial discovery and review. Slot 2 (product infrastructure, APIs, backend components) run.
