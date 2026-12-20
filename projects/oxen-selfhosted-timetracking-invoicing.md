# Oxen

## Summary
Minimal, self-hosted time-tracking and invoicing service built on Django: timesheets, PDF invoice generation, multi-client/project/currency/VAT handling, passkey-only authentication (no stored passwords or emails), and a per-user token API. Deliberately excludes AI features, expense tracking, online payments, and anything else beyond its stated scope.

## Why I Should Care
It's a direct, honest, self-hosted replacement for Harvest-style time-tracking-and-invoicing SaaS, aimed at exactly the kind of billing need a freelance/consulting arrangement (e.g. the PTaaS partnership) generates, without paying a monthly fee or a Stripe-routed percentage cut on invoices.

## Problems It Can Remove
A paid time-tracking + invoicing subscription, or hand-rolling PDF invoice generation, multi-currency/VAT handling, and passkey auth for an internal billing tool.

## Practical Uses
- Freelance/consulting time tracking and invoice generation for personal or partnership billing
- Simple internal billing records for a small team, split by client/project/currency/VAT
- Reference implementation to study before building a minimal billing module in-house

## Product Opportunities
Clean, small-scope reference for a billing/invoicing module in an internal admin tool, when a narrow need doesn't justify adopting a heavier platform like FOSSBilling or Killbill.

## Agent / Automation Opportunities
Exposes a REST API with per-user tokens, so scripted or agent-driven invoice generation/export is straightforward even though the project itself has no agent features.

## Integration
Deployment: Docker Compose, with first-class support for Coolify (a ready-made `coolify.yml`).
Interfaces: Web UI, REST API.
Integration effort: **Low** — single Django app, no external service dependencies beyond the database.

## Architecture Notes
The README's "what's NOT included" list (no expense tracking, no per-employee rates/budgets, no online payments, no retainers, no automated invoicing) is as informative as the feature list — a maintainer actively keeping scope narrow rather than drifting toward a general billing platform.

## Maturity
Emerging. Created 2026-11-24, 31 stars, 1 fork, 1 subscriber, latest release 0.11.0 (2026-12-03). Two contributors (kevinrenskers, Cabalist); effectively solo-maintained.

## License
MIT. No restrictions. No hosted/cloud version exists or is planned — self-hosting is the only option.

## Alternatives
Harvest (the SaaS this explicitly replaces — pricier and more feature-bloated since its acquisition by Bending Spoons, and its free tier takes a 2% cut on Stripe-routed invoices). Invoice Ninja (heavier, broader feature set). FOSSBilling / Killbill (already standing-rejected in this catalog as mainstream/established, and aimed at recurring SaaS billing rather than freelance time+invoice tracking — a different scope).

## Risks / Limitations
- Solo-maintained, small, and new (31 stars, created 2026-11-24)
- Reports, custom invoice templates, and e-invoicing are roadmap items, not yet shipped
- Narrow scope by design — will not grow into a full billing platform if requirements expand beyond simple time+invoice tracking

## Recommendation
**PROTOTYPE** — worth standing up against one real freelance/consulting billing need (e.g. PTaaS partnership invoicing) to see if the narrow feature set is actually sufficient before relying on it.

## Change History
### 2026-12-20
Discovered and reviewed. GitHub API verified: MIT, 31 stars, 1 fork, 1 subscriber, created 2026-11-24, pushed 2026-12-12, archived:false, latest release 0.11.0 (2026-12-03).
