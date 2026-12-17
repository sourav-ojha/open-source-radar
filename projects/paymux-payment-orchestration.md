# Paymux

## Summary
Paymux is a self-hosted payment orchestration hub in a single Go binary. It sits between your apps and Razorpay, Stripe, Cashfree, PayU India, Zoho Payments, Whop, and Paddle, giving each app one small JSON API while Paymux handles gateway routing, webhook verification, a unified ledger, and GST invoicing.

## Why I Should Care
Every product that takes payments eventually reinvents refund handling, dispute tracking, reconciliation, and (for an Indian business) GST invoice numbering. Paymux packages exactly that layer, with UPI AutoPay/e-mandate billing under RBI and NPCI rules already implemented — the single most India-specific piece of payments infrastructure in this catalog so far.

## Problems It Can Remove
- Multi-gateway integration: one app-facing API instead of reimplementing checkout/refunds/disputes per gateway.
- GST compliance: tax invoices, credit notes, IRP e-invoice JSON, and digitally signed PDFs, generated automatically instead of by hand.
- UPI AutoPay / e-mandate subscription billing with pre-debit notice, retry limits, and the ₹15,000 execution-window rule already coded.
- Reconciliation: a gateway webhook is treated as a hint only — Paymux re-fetches the real payment state before changing the ledger.

## Practical Uses
- Run several small products off one Razorpay or Stripe account without each one growing its own payment-notification handling.
- Route Indian customers to Razorpay/PayU/Cashfree and international customers to Stripe/Whop/Paddle from one set of routing rules.
- Issue compliant GST invoices and credit notes automatically for an Indian SaaS or digital-product business.
- Offer UPI AutoPay subscriptions without separately implementing RBI pre-debit and retry rules.
- Let a coding agent read payment state and, within scoped caps, approve refunds via the built-in MCP endpoint.

## Product Opportunities
Directly shortens the path from idea to shippable paid product for any India-facing (or India-plus-international) micro-SaaS: payments, GST invoicing, and subscription billing are usually the first integration tax a new product pays, and this removes most of it. The pluggable connector model (a Go package or a small signed HTTP service) means an unsupported gateway doesn't require forking the project.

## Agent / Automation Opportunities
Serves an MCP endpoint at `/mcp` so Claude Code or claude.ai can read payments and, with dashboard-granted scopes and refund caps, approve payments or issue refunds within limits a human sets. A dashboard user approves the MCP connection in the browser; scopes and an IP allowlist are configurable.

## Integration
Single Go binary (Linux/macOS, amd64/arm64) with a signed install script, or build from source with Go + Bun. Runs on SQLite by default, PostgreSQL when you grow. Docker, systemd, and Caddy/nginx deploy kits are included. JavaScript/TypeScript and Go SDKs are published separately. Integration effort: **Low**.

## Architecture Notes
A gateway webhook is never trusted directly — Paymux fetches the authoritative payment state from the gateway before touching the ledger, which avoids a whole class of double-processing and spoofed-webhook bugs. Idempotency keys are enforced on payouts/refunds at the database level, and the ledger itself is append-only. Releases are signed with cosign/Sigstore and carry build provenance.

## Maturity
Beta. v0.1.0 is the first signed release. Razorpay, Stripe, Cashfree, PayU, and Whop are verified end-to-end against real sandboxes; Zoho Payments only partially (payments confirmed, refunds/UPI AutoPay pending). A single-contributor project (velixio) created 2026-10-17, 7 stars, 5 forks, 0 subscribers — thin community traction, but with a documented October 2026 external security audit (50+ findings tracked and remediated) that is unusual rigor for this stage.

## License
Apache-2.0, confirmed in the repository LICENSE and README. No restrictions on commercial use, self-hosting, or redistribution.

## Alternatives
Hyperswitch (built for payment companies at real scale — heavier to operate than Paymux's single binary, per the project's own FAQ); rolling per-gateway integrations by hand (the status quo this replaces); a SaaS payment-orchestration vendor (defeats the self-hosted, no-recurring-fee angle).

## Risks / Limitations
- Beta software handling real money — read `docs/provider-verification.md` and run your own sandbox-to-live tests before trusting it with production traffic.
- Solo-maintainer project with no independent community validation yet.
- Load-tested to 20 payment requests/second — sized for a small team, not a high-volume payments business.
- Zoho Payments support is incomplete (refunds/UPI AutoPay still pending per the gateway capability table).

## Recommendation
PROTOTYPE — the architecture and India-specific compliance coverage (GST, UPI AutoPay) are exactly right for the target use case, but beta status and a single maintainer mean it belongs in a side project or low-stakes pilot before any real money depends on it.

## Change History
### 2026-12-17
Initial discovery and review. Slot 2 (product infrastructure, APIs, backend components) run.
