# Notifuse

## Summary
A self-hosted email marketing and transactional-email platform (Go/React) positioned against Mailchimp, Brevo, Mailjet, Listmonk, Mailerlite, and Klaviyo: an MJML visual email builder, Liquid templating, a visual multi-step automation/flow builder (delay/branch/filter/webhook/A-B-test nodes), six sending-provider integrations plus SMTP, and a built-in cookieless, Postgres-only web-analytics module (merged from the Staminads project — no ClickHouse or extra services needed).

## Why I Should Care
Most self-hosted email-marketing tools, Listmonk included, stop at newsletters. Notifuse adds a visual automation/journey builder with per-contact enrollment state and a genuinely integrated cookieless analytics module running on the same Postgres instance — removing a second SaaS subscription (web analytics) most teams would otherwise run alongside their email tool.

## Problems It Can Remove
- Paying for Mailchimp/Brevo/Klaviyo for onboarding, lifecycle, and transactional email.
- Running a separate analytics SaaS (e.g. a privacy-first alternative to Google Analytics) for basic session/conversion tracking.
- Hand-rolling a cron-based drip-campaign sequencer for onboarding flows.

## Practical Uses
- Replacing Mailchimp/Brevo/Klaviyo for a product's onboarding, lifecycle, and transactional email in one self-hosted deployment.
- Running a cookieless, GDPR-friendly analytics layer on the same Postgres instance instead of standing up a separate analytics SaaS.
- Building a multi-step onboarding drip campaign visually (delay/branch/A-B-test nodes) rather than hand-rolling a cron-based email sequencer.
- A/B testing subject lines/content/send-times for a newsletter without a separate testing tool.

## Product Opportunities
- Drop-in email + lightweight analytics stack for a new micro-SaaS launch — removes two separate SaaS subscriptions (email marketing + web analytics) for one self-hosted deployment.
- The automation/flow-builder pattern (typed nodes, per-contact enrollment state, draft/live/paused) is a reusable reference for building any in-product journey-builder feature.

## Agent / Automation Opportunities
Transactional REST API and webhooks make it scriptable from any backend; no MCP server observed. The automation engine's webhook node type lets an external agent/service be called mid-journey with a retry budget — usable as a glue point for agent-driven workflows without Notifuse itself being agent-native.

## Integration
Docker Compose is self-contained and bundles its own Postgres (`compose.yaml` pulls the published image). Requires PostgreSQL 17+ specifically (ships 18, auto-upgrades from 17). Heavy-traffic analytics installs can run AlloyDB Omni via a provided compose override for columnar-engine acceleration with zero schema changes. Integration effort: **Medium** — real setup (Postgres version, SMTP or a sending-provider API key, workspace configuration) beyond a single `docker run`.

## Architecture Notes
Go backend + React frontend. The web-analytics module stores sessions in monthly-partitioned Postgres tables per workspace; data retention is enforced by dropping old partitions directly rather than row-level deletes, making expiry near-instant. The analytics SDK is ~21KB gzipped and parses the user-agent client-side so the raw UA string never reaches the server.

## Maturity
Mature: created 2025-03-15 (~20 months old), v45.0 (released 2026-11-27), Go Report Card A+, codecov integration. 2,320 stars, 13 subscribers, 245 forks, 7 open issues — the fork-to-issue ratio argues against star inflation despite a ~178:1 star:subscriber ratio.

## License
Business Source License 1.1 (custom terms) — **flagged loudly**. GitHub's API reports the license as NOASSERTION; the actual LICENSE file, read directly rather than trusted from the API field, is BSL-1.1 with two carve-outs: the `web_analytics_sdk/` directory is separately AGPL-3.0-or-later, and every release up to v39.x remains permanently AGPL-3.0-or-later. The licensor represents that this version carries no usage-metered fee gate server-side, but BSL still generally prohibits offering the Licensed Work itself as a competing hosted service without a commercial agreement. Using it as internal infrastructure behind your own product is fine; reselling Notifuse itself as a hosted service is not, absent a separate agreement.

## Alternatives
- Mailchimp, Brevo, Mailjet, Mailerlite, Klaviyo — the paid SaaS this targets directly.
- Listmonk — simpler, AGPL, no built-in analytics or visual automation builder.
- A hosted Notifuse Cloud tier exists (from $16/month) if self-hosting is not wanted.

## Risks / Limitations
- BSL-1.1 licensing — flagged loudly; the GitHub-reported NOASSERTION license required reading the actual LICENSE file rather than trusting the API field.
- Star:subscriber ratio (2,320:13 ≈ 178:1) is on the higher side, though 245 forks against only 7 open issues is a healthy fork-to-issue signal rather than a classic inflation pattern.
- Needs Postgres 17+ specifically — not a drop-in for an older Postgres deployment.
- Vendor hosts a competing paid Cloud tier, which is the usual commercial motivation behind a BSL license choice.

## Recommendation
**PROTOTYPE** — strong feature set and a real building-block fit for a new product's email + analytics needs, but the BSL licensing terms should be read in full before committing, and the email/analytics stack warrants a trial deployment before replacing existing tooling.

## Change History
### 2026-12-06
Initial catalog entry.
