# Invio

## Summary
A small self-hosted invoicing tool that generates invoices in EU e-invoice formats — Factur-X/ZUGFeRD 2.2 (BASIC profile), FatturaPA (Italian e-invoice), and UBL 2.1 / PEPPOL BIS Billing 3.0. No accounting ledger, no bank sync — just slim, standards-compliant invoice generation. Public domain (Unlicense).

## Why I Should Care
EU e-invoicing mandates (XRechnung-style requirements) are spreading across EU member states. A slim, public-domain tool that already speaks three of the relevant XML dialects is a useful reference or embeddable component the day that requirement shows up in a client engagement — without pulling in a full accounting suite like Haben (reviewed the same run, AGPL-3.0, German-specific).

## Problems It Can Remove
Correctly generating multiple national e-invoice XML formats against their respective validators (e.g. KoSIT for XRechnung) is fiddly, narrow domain knowledge not worth re-deriving from scratch for an invoicing feature.

## Practical Uses
- Generating EU-compliant e-invoices for client work involving EU B2B invoicing.
- A lightweight invoicing tool for a side project or micro-SaaS that doesn't need full double-entry accounting.

## Product Opportunities
Public-domain license makes its invoice-format-generation logic directly embeddable as a billing-module building block inside another product, rather than treating Invio only as a standalone app.

## Agent / Automation Opportunities
None found — no MCP server or API-first design documented at review time; it's a web UI tool.

## Integration
Docker, self-hosted. Narrow scope (invoice generation only) keeps setup minimal. **Integration effort: Low.**

## Architecture Notes
No deep architecture documentation beyond the README and wiki at review time; the differentiator is format coverage (Factur-X/ZUGFeRD, FatturaPA, UBL/PEPPOL) rather architectural novelty.

## Maturity
Emerging. Created 2025-08-25, 1,206 stars, 147 forks, but only 3 subscribers and 17 open issues — light on external validation relative to its star count. Latest release v2.6.0 (2026-11-25).

## License
Unlicense (public domain dedication), confirmed via LICENSE file. Maximally permissive — no attribution or source-sharing requirement, safe to embed directly in a commercial product.

## Alternatives
DRYTRIX/TimeTracker (already catalogued, bundles invoicing with time tracking, GPL-3.0), Haben (catalogued this run, full German bookkeeping suite, AGPL-3.0, far heavier).

## Risks / Limitations
- README explicitly disclaims legal-compliance guarantees in any country — verify against the actual target jurisdiction's requirements before relying on it for a real filing.
- No accounting ledger — solves only the invoice-document part of billing, not bookkeeping.

## Recommendation
USE NOW — low-risk, narrow-scope, permissively licensed; reach for it directly if an EU e-invoice format is ever needed rather than building XML generation from scratch.

## Change History
### 2026-11-29
Discovered and reviewed during the slot-5 run; selected as the day's Small but High-Leverage Utility. GitHub API confirmed: Unlicense, 1,206 stars, 147 forks, created 2025-08-25, latest release v2.6.0 (2026-11-25), archived: false. README and LICENSE read directly.
