# OpenPrim

## Summary
A set of independent, adapter-based TypeScript npm packages covering the recurring
undifferentiated plumbing of a SaaS product — auth, tenancy/RBAC, billing (Stripe/
PayPal), entitlements, audit log, affiliate/referral, commerce orders, file uploads —
installed individually, each on Drizzle/Postgres (some also support Cloudflare D1).

## Why I Should Care
This targets the "shorten the path from idea to shippable paid product" axis directly:
pick two or three packages (say, auth, billing, entitlements) instead of building or
re-learning Stripe refund edge cases, plan/feature gating, and audit logging from
scratch on the next micro-SaaS idea.

## Problems It Can Remove
Removes hand-rolled, easy-to-get-subtly-wrong plumbing: idempotent Stripe/PayPal refund
handling, plan/feature entitlement gating, tamper-evident audit logging, and affiliate
payout tracking — each shipped as a separately tested package rather than copy-pasted
boilerplate.

## Practical Uses
- Bolt on usage-based entitlements/feature-gating (`@openprim/entitlements`) to a new
  product without hand-building a plan/feature matrix.
- Add an audit log (`@openprim/audit`) for "who changed what, when" compliance asks with
  one package instead of a bespoke events table.
- Wire Stripe or PayPal billing with idempotent refund handling
  (`@openprim/commerce-orders` demonstrates double-refund protection via a
  `RefundExceedsPaidError`) instead of re-learning refund edge cases per project.
- Add an affiliate/referral program (`@openprim/affiliate`) to a micro-SaaS launch
  without building payout tracking from scratch.
- Swap a transactional-mail provider (Resend to Postmark) behind one adapter interface
  (`@openprim/mail`) instead of rewriting call sites.

## Product Opportunities
Directly usable as a speed-up for the next micro-SaaS idea: adopting even two or three
packages (auth + billing + entitlements) likely saves a week of early-stage boilerplate
versus building each from scratch.

## Agent / Automation Opportunities
A dedicated "Using it with an AI agent" page (openprim.net/agents) suggests the project
is explicitly designed to be installed and wired up by a coding agent, though this run
did not independently verify agent-specific tooling beyond that page existing.

## Integration
`npm install @openprim/<package>` per package into an existing TypeScript/Drizzle/
Postgres (or Cloudflare D1, for supported packages) app. Integration effort: Low per
package — no separate service to deploy, just library code against an existing schema
via Drizzle.

## Architecture Notes
Each package wraps a provider behind an adapter interface (e.g. `mail.send()` works the
same whether backed by Resend or Postmark), and packages are designed to be adopted
independently rather than as a monolithic platform — a deliberate contrast to
full-stack SaaS boilerplates that require adopting the whole thing at once.

## Maturity
Emerging. 3 stars, 2 forks, 0 subscribers, created June 2026 — unproven in production
outside the maintainer's own use. Per-package npm versioning (checked `@openprim/auth`
at 0.8.2) suggests active, incremental development.

## License
Apache-2.0, confirmed via npm registry metadata. No restrictions on commercial use or
embedding.

## Alternatives
- **evomedia-net/evo.platform** (catalogued same run) — full-platform boilerplate,
  adopt-the-whole-stack rather than pick-individual-packages.
- **SaaS Pegasus, BoxyHQ** — heavier or more prescriptive full-stack starters.
- **Clerk/WorkOS** for auth specifically — hosted, not self-hosted, and narrower in
  scope than the full OpenPrim package set.
- Hand-rolled Stripe/RBAC/audit-log code per project — the status quo this replaces.

## Risks / Limitations
- Very early — 3 stars, 2 forks, 0 subscribers, created 2026-06-22 — unproven in
  production outside the maintainer's own use.
- Drizzle-only (plus Cloudflare D1 for some packages) — a Prisma- or raw-SQL-based
  project would need an adapter layer or a migration.
- Single-maintainer project; verify each package's own commit/release cadence before
  depending on it for billing-critical logic.

## Recommendation
PROTOTYPE — worth trying one or two lower-risk packages (e.g. `@openprim/audit` or
`@openprim/mail`) on a side project before trusting billing-critical packages in
production, given the single-maintainer, pre-1.0 status.

## Change History
### 2026-12-31
Discovered via GitHub topic search (`topic:billing`+`topic:saas`) during slot 2 (product
infrastructure, APIs, backend components) discovery, as part of a same-day wave of
SaaS-billing-building-block repos. Catalogued as PROTOTYPE, 7.9/10.
