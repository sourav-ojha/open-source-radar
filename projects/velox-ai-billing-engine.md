# Hardcount (formerly Velox)

## Summary
Hardcount — renamed from Velox at v0.9.0 (2026-10-28), same project and author — is a self-hosted, MIT-licensed billing engine built specifically for AI and usage-heavy SaaS. It owns the billing layer above the card charge — pricing, subscriptions, usage metering, invoicing, credits, and dunning — while Stripe still executes the underlying charge as a plain PaymentIntent. Pricing is natively multi-dimensional (`model × token_type`), so one meter can carry every LLM pricing dimension instead of needing a separate meter per model/role combination. GitHub redirects the old `getvelox/velox` URL to `gethardcount/hardcount`.

## Why I Should Care
Billing for AI-feature usage inside a commercial product is a real, recurring problem: generic usage-billing engines (Lago, Meteroid, OpenMeter, Flexprice — all already catalogued) treat tokens as just another numeric usage dimension and leave margin tracking to a data-warehouse project. Velox stamps provider cost onto every event at ingest, so "which customers lose us money?" is one API call. It also has a direct LiteLLM proxy integration, so an existing LLM gateway gets billed usage with zero SDK work.

## Problems It Can Remove
- Hand-rolled token-usage metering and pricing-rule logic for AI features
- A custom per-customer margin/COGS spreadsheet or warehouse query
- Stripe Billing's percentage fee on top of the underlying PaymentIntent
- Building dunning (failed-payment retry/escalation) from scratch

## Practical Uses
- Bill customers for LLM/agent token usage by model and token type
- Sell prepaid usage commits with automatic drawdown
- Surface per-customer margin to catch unprofitable pricing before it compounds
- Point an existing LiteLLM proxy's spend callback at Velox for instant dimensioned billing
- Use the Stripe-grade subscription primitives (proration, dunning, credit notes, hosted invoice pages) for billing that isn't AI-specific too

## Product Opportunities
- Billing/metering backbone for any AI-feature add-on sold inside an existing product
- Reference billing layer for a new micro-SaaS built around LLM usage

## Agent / Automation Opportunities
The LiteLLM spend-callback integration turns any existing coding-agent or LLM-gateway deployment into billed, margin-tracked usage automatically, with no SDK or schema work on the agent side.

## Integration
Single Go binary, Docker Compose for self-hosting (adds Postgres, Redis for distributed rate limiting, the static dashboard, and an nginx front door — five containers total, one of which is Velox). README claims ~5 minutes from clone to a finalized invoice. No Kubernetes/Helm packaging yet — deliberately deferred until a design partner names the k8s flavour they run. Integration effort: **Low**.

## Architecture Notes
- Multi-dimensional meters: one meter, N pricing rules, dimensions carried on every usage event; highest-priority rule claims each event (no double counting)
- Prepaid commits fund atomically on invoice finalization; usage draws down the balance (promotional credits first)
- Append-only audit log enforced by database triggers, not application convention
- Row-Level Security for serving multiple internal tenants from one deployment
- Transactional outbox: webhook/email side-effects commit in the same transaction as the state change that caused them
- Published, reproducible benchmarks: a leader process is SIGKILLed at five chosen kill points and a 4-leader race condition is forced; the project reports 0 duplicate/lost invoices and 0 cents of drift, with a documented negative control (drop one specific index and the same test produces 103 invoices for 40 periods) that makes the result a measurement rather than a marketing claim.

## Maturity
Experimental/emerging. Pre-1.0 (current tag v0.9.1); the README still states the public API is stabilising, and breaking changes can land on MINOR releases until 1.0.0 — the v0.9.0 rename release is itself a fresh-install-only breaking change (cannot upgrade a database created by Velox v0.8.x or earlier). Since the 2026-10-11 review, ten tagged releases shipped real production-hardening: mandatory idempotency keys on usage-event ingestion (v0.7.0), a fix for a real correctness gap where LiteLLM proxy usage was silently not recorded at all prior to v0.5.0, required multi-replica stop-all-then-start rollout support (v0.4.0), a security-review-driven requirement to set `METRICS_TOKEN` in production, a repair command for interrupted database migrations, private-IP webhook URL rejection, and a one-command Docker install with a full API reference. Still effectively single-maintainer. Only 6 GitHub stars at review time — still no independent community validation, but the gap between "rigorous-looking benchmarks" and "actually correct in the one integration most users will hit first" has now been closed.

## License
MIT. Nothing is gated — dunning, the audit log, and row-level-security multi-tenancy all ship unlocked, with an explicit stated commitment that nothing currently shipped will ever move behind a paid key. No AGPL/SSPL/BSL concerns. Self-hosting shifts billing-data compliance obligations (PCI, data residency) onto the operator — the project says this directly rather than implying self-hosted equals compliant.

## Alternatives
Lago, Meteroid, OpenMeter, Flexprice (all already catalogued, general-purpose usage-billing engines) — none ship AI-token-dimensioned pricing, a LiteLLM ingestion path, or per-customer margin/COGS as first-class unlocked features. Stripe Billing (proprietary, percentage fee on top of the card charge).

## Risks / Limitations
- Pre-1.0 API, not yet frozen
- Single-maintainer bus-factor risk despite the engineering quality
- No independent community adoption signal (4 stars)
- No Kubernetes/Helm deployment path yet
- Self-hosting transfers compliance obligations to the operator

## Recommendation
PROTOTYPE — the engineering rigor (reproducible failure-correctness benchmarks, explicit negative controls, transactional outbox, RLS multi-tenancy) is well above what a small, largely-solo repo usually shows, and the AI-token-native billing shape is a real gap in the already-catalogued alternatives. Three weeks of real production-hardening since the first review (including fixing a genuine LiteLLM-integration correctness gap) raise confidence further. Worth testing against a real AI-feature billing need before trusting it with production revenue, given the pre-1.0 status and single-maintainer risk.

## Change History
### 2026-10-11
First reviewed and catalogued. Discovered via GitHub topic search (`topic:invoicing`), confirmed via GitHub API (MIT, 4 stars, pushed 2026-10-11) and direct README/docs inspection, including the published benchmark methodology.

### 2026-11-01
Meaningful update: project renamed Velox → Hardcount at v0.9.0 (2026-10-28); `getvelox/velox` now 301-redirects to `gethardcount/hardcount` (confirmed via GitHub API). Ten tagged releases since the first review (v0.4.0 → v0.9.1) fixed a real correctness gap — LiteLLM proxy usage was silently not recorded at all prior to v0.5.0 — and added required multi-replica rollout support, mandatory idempotency keys, security-review fixes, a migration-repair command, and a one-command Docker install. Still MIT, still effectively single-maintainer, still pre-1.0. Stars grew from 4 to 6.

### 2026-12-16
Meaningful update, and a genuine architecture change: v0.9.2 -> v0.15.0. The project deliberately narrowed scope rather than broadening it. v0.11.0-v0.13.0 removed general subscription machinery entirely — trials, pausing, mid-period item changes, scheduled plan changes/cancels, graduated/package pricing, automatic payment retries, write-offs, card-update links, bounce tracking — in favor of doing one job: sell prepaid credit, bill AI usage from that credit, never charge a card directly for usage. v0.14.0 added accurate OpenAI pricing-model support (272k-token context pricing, GPT-5.6+ cache-write pricing, the GPT-6 family), verified in the release notes against a captured-record upgrade test (no call double-counted, every post-upgrade invoice line matched list price x markup). v0.15.0 fixed invoice-timing and tax-recalculation correctness bugs (a charge that stopped before reaching Stripe now holds its invoice for at most 5 minutes; usage plans bill from the instant they start rather than midnight; Finalize, not Retry, now owns failed-tax recomputation). This is a real trade-off, not pure improvement: Hardcount is no longer a general usage-billing engine competing with Lago/Meteroid/OpenMeter on their home turf — it is now a narrower, more correct tool specifically for the "sell AI usage credit" shape, which is arguably the right call given it was never going to out-feature those on generality. Still MIT, still effectively single-maintainer, still pre-1.0. Score raised slightly (8.3 -> 8.4) for the correctness hardening and OpenAI-pricing accuracy; status unchanged (PROTOTYPE).
