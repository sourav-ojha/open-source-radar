# Haben

## Summary
A self-hosted, open-source bookkeeping, e-invoicing (ZUGFeRD/XRechnung), and German tax-filing (ELSTER) application for freelancers, Kleinunternehmer, and small GmbH/UG companies. Immutable ledger enforced via Postgres triggers for GoBD compliance, bank reconciliation with explained match suggestions, DATEV export, and a read-only MCP server for querying invoices via an LLM. Docker/Podman self-hosted. AGPL-3.0, Beta.

## Why I Should Care
Not a fit for Sourav's own invoicing — he is not a German taxpayer, and the entire app, tax logic, and documentation are German-specific (ELSTER, SKR03/SKR04, EÜR, GoBD). What's worth the look is the architecture: a Postgres-trigger-enforced immutable ledger (Festschreibung) with a full audit log, a migration tool that recomputes every prior year's figures so they can be cross-checked against what was actually filed, and a direct government e-filing integration rather than a third-party API wrapper. That combination — regulator-grade audit trail plus direct filing, with every reported number traceable back to the invoices/receipts/payments behind it — is a transferable pattern for any feature that needs to survive an audit.

## Problems It Can Remove
Nothing directly for Sourav (wrong jurisdiction). For a product that needs tamper-evident financial records, it removes the need to invent an immutability/audit-trail scheme from scratch.

## Practical Uses
- Reference implementation for "festschreiben, then only correct via reversal (Storno), never edit" as a pattern for any ledger-like feature.
- Reference for a bank-reconciliation UI that shows *why* a transaction was matched to an invoice (amount, reference, counterpart, date proximity) instead of a black-box auto-match.
- Reference for a year-end archive with checksums (SHA-256 per exported ZIP) for tamper-evidence.

## Product Opportunities
The append-only ledger + DB-trigger immutability + structured export pattern is reusable for any product needing auditable financial or compliance records, independent of the German-tax-specific parts.

## Agent / Automation Opportunities
Ships a read-only MCP server so an LLM (Claude, a local model) can be asked things like "which invoices are overdue" directly against the ledger — a concrete, narrow example of exposing a financial app to an agent without giving it write access.

## Integration
Docker or Podman, self-hosted; straightforward to stand up, but all downstream value requires German tax domain setup (ELSTER registration, SKR03/SKR04 chart of accounts). **Integration effort: Medium** (easy to run, heavy domain setup if actually used for its intended purpose).

## Architecture Notes
Postgres triggers enforce the immutability of "festgeschriebene" (locked) bookkeeping entries — corrections only happen via reversal entries, never edits, which is a direct mechanical enforcement of the GoBD requirement rather than an application-layer convention. Bank reconciliation suggestions carry an explicit reason (amount/reference/counterpart match) rather than a bare confidence score. Migration from incumbent closed SaaS tools (Lexware/sevDesk/FastBill/BuchhaltungsButler/Accountable) includes a full prior-year recomputation step for cross-checking against what was actually filed, rather than trusting the import blindly.

## Maturity
Emerging/Beta. Created 2026-10-02, 855 stars, 108 forks, 6 subscribers, actively pushed daily, latest release v0.15.1 (2026-11-27). The README explicitly warns the data model and workflows can still change between versions and migrations are not reversible.

## License
AGPL-3.0, confirmed via LICENSE file. Flagged per AGENT.md §14: any hosted/modified redistribution would need to release source. Not a blocker for the intended self-hosted/personal-use case.

## Alternatives
Lexware Office/lexoffice, sevDesk, FastBill, BuchhaltungsButler, Accountable — all closed, subscription-based German accounting SaaS products the project explicitly targets for migration.

## Risks / Limitations
- Beta status, non-reversible migrations — back up before every update.
- German-language-only app and docs; no English UI.
- AGPL-3.0.
- Rapid star growth (855 in ~2 months) plausibly tied to Germany's expanding mandatory B2B e-invoicing rollout rather than hype; fork count (108) is proportionate to stars, unlike star-inflation patterns flagged in prior runs, so the growth reads as organic.

## Recommendation
STUDY — the immutable-ledger-via-DB-trigger and reasoned-reconciliation patterns are worth reading the code for; direct adoption doesn't apply outside the German market.

## Change History
### 2026-11-29
Discovered and reviewed during the slot-5 run. GitHub API confirmed: AGPL-3.0, 855 stars, 108 forks, 6 subscribers, created 2026-10-02, latest release v0.15.1 (2026-11-27), archived: false. README (German, partial English summary) read directly for feature set, immutability mechanism, and migration-source list.
