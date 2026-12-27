# CloudMeet

## Summary
A single-admin, open-source Calendly alternative distributed as a GitHub template
repository, designed to run entirely on Cloudflare's free tier (Workers/Pages + D1 +
Cron Triggers). Google and Outlook calendar sync, automatic Meet/Teams link creation,
configurable event types, and email reminders, deployed via a GitHub Actions workflow
rather than a server you manage.

## Why I Should Care
A Calendly alternative that genuinely costs $0 to run (no VPS, no database bill) because
it's built for Cloudflare's free tier rather than "self-hosted" in the usual
Docker-on-a-server sense. Useful as a lead-gen/booking tool for a side project or client
work without adding infrastructure to maintain.

## Problems It Can Remove
Replaces a paid Calendly seat for a single admin/freelancer use case, and removes the
usual self-hosting cost (server + database) other Calendly alternatives still carry.

## Practical Uses
- Booking page for client calls on a side project or the PTaaS/MSSP work, with Google or
  Outlook calendar sync, at zero hosting cost.
- Fork-and-brand as a lead-capture booking tool bundled into a small product offering.
- Study the "GitHub template repo + Actions-driven deploy + upstream sync workflow" pattern
  for distributing a self-serve product without operating a SaaS backend for it.

## Product Opportunities
The deploy-via-template-and-GitHub-Actions model (click "Use this template," add repo
secrets, run a workflow) is a distribution pattern worth reusing for any small tool aimed
at non-ops users who already have a GitHub account.

## Agent / Automation Opportunities
None beyond the existing GitHub Actions-driven deploy/update/sync workflows; no MCP or
agent-facing API surface. The cron-driven reminder worker is a small, concrete Cloudflare
Workers + Cron Triggers reference if building something similar.

## Integration
No server to run: Cloudflare account, a Google OAuth app (and optionally Microsoft), and
GitHub Actions secrets; deploy via a workflow run. Single-admin model (`ADMIN_EMAIL`), not
multi-tenant. **Integration effort: Low** for the stated use case, but it is explicitly
single-user — not a path to a multi-customer product without rearchitecting auth.

## Architecture Notes
Cloudflare Pages (frontend) + Workers (API) + D1 (SQLite-compatible edge database) + a
Cron Trigger worker polling every 5 minutes for reminder sends; "Upstream Sync" GitHub
Action lets a forked deployment pull template updates without losing local config —
a reusable pattern for maintaining many deployed forks of one template.

## Maturity
Emerging but stable: created 2025-12-02 (about a year old), 579 stars, 71 forks, tagged
v1.0.0 (2026-12-19). Six contributors with real, varied issues (DST edge cases, reschedule
validation, timezone handling) — ongoing real-world bug reports, not a one-person demo.

## License
MIT — no restrictions on commercial or client use.

## Alternatives
Cal.com (self-hosted, far more mature and multi-tenant, but needs a real server/database
and more operational overhead), the already-catalogued Frame.io-style and CRM-focused
self-hosted tools from prior runs. CloudMeet's distinction is the zero-infrastructure-cost
deployment model for a single admin, which neither Cal.com nor a typical Dockerized
alternative offers.

## Risks / Limitations
- Single-admin only; not multi-tenant, so not directly usable as a bookable-by-many-staff
  product without forking per person or rearchitecting.
- Tied to Cloudflare's platform (Workers/Pages/D1) rather than portable infra.
- Only 1 GitHub subscriber despite 579 stars — low signal on long-term maintenance
  commitment beyond the primary author.

## Recommendation
**PROTOTYPE** — low-risk to spin up for a personal or single-admin booking page; not a fit
if the near-term goal is a multi-staff bookable product.

## Change History
### 2026-12-27
Initial discovery and review (slot 5: self-hosted SaaS alternatives, productivity).
