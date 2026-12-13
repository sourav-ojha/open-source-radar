# LedgerForge

## Summary
An open-source double-entry ledger for fintech wallets, payouts, marketplaces and billing —
exact-integer money, a sealed/verifiable audit chain, and server-enforced spending limits and
approvals scoped specifically to AI agents. Connect via HTTP API, a Go library, or an MCP
server. It is a fork of [Blnk](https://github.com/blnkfinance/blnk) (628 stars) that preserves
Blnk's Git history and adds the AI-agent-safety layer on top.

## Why I Should Care
Any product where an AI agent is given money to spend — autonomous purchasing, an agent-run
marketplace, an agent that can adjust its own usage billing — needs a ledger that enforces a
hard spending cap server-side and can prove after the fact what happened. That is exactly what
this ships, as Apache-2.0 infrastructure rather than a bespoke audit log built and trusted on
faith.

## Problems It Can Remove
Replaces hand-rolled double-entry accounting code, ad hoc "trust the agent" spending limits
enforced only in a prompt, and an unverifiable transaction log that nobody can prove wasn't
tampered with after an incident.

## Practical Uses
- Ledger of record for a micro-SaaS with wallets, payouts, or usage-based billing.
- Give an AI agent a wallet with a server-enforced spending cap instead of a prompt-level limit.
- Reconcile marketplace/payout flows with a provable audit trail.
- Query balances/postings from an agent via MCP without giving it raw database access.

## Product Opportunities
Billing/wallet backbone for a new micro-SaaS instead of building double-entry accounting from
scratch. The "spending limits for AI agents" primitive is directly reusable if any future
product gives an agent an autonomous budget.

## Agent / Automation Opportunities
Ships a remote Streamable HTTP MCP endpoint (`/mcp`) and a local `ledgerforge-mcp` binary —
an agent can read balances/postings or request spend within policy directly through MCP rather
than through a custom API wrapper.

## Integration
Docker / Docker Compose (dev and test variants provided), a plain Go binary, or self-hosted on
any infra with PostgreSQL. HTTP API and Go library for direct integration. Medium effort: needs
Postgres and policy configuration, not a zero-dependency drop-in.

## Architecture Notes
Records wallet transfers, payouts, billing activity, reservations and refunds in exact integer
units; seals financial postings and agent provenance into a verifiable audit chain; enforces
server-side spending policies per API key. The NOTICE.md is explicit that this is a fork of
Blnk, preserving upstream commit history/authorship rather than a disguised rebrand — worth
noting since Blnk's own README has no agent/MCP/spending-limit features, so the AI-agent-safety
layer is a genuine addition, not just a rename.

## Maturity
Emerging as a distinct project: fork created 2026-05-10, 194 stars, 13 forks. Inherits a longer
history from Blnk, but the AI-agent-specific layer itself hasn't had years of production
hardening. Real CI (Go build/test workflow badge), ARCHITECTURE.md, SECURITY.md, GOVERNANCE.md
present.

## License
Apache-2.0, confirmed via LICENSE.md — no copyleft restriction. Open-core: the ledger engine
here is fully open-source; a separate hosted "LedgerForge Cloud" exists for anyone who doesn't
want to self-host Postgres. Safe to embed in a commercial product.

## Alternatives
- **Blnk** (blnkfinance/blnk) — the upstream project this forks; has the ledger core but no
  agent-specific spending limits, approvals, or MCP server.
- Formance Ledger.
- Hyperswitch (payments-focused, not a general ledger).
- Hand-rolled Postgres double-entry schema — the default build-it-yourself path.

## Risks / Limitations
- Young as a distinct project even though it inherits Blnk's longer history.
- Financial infrastructure: a bug here has real-money consequences — treat as PROTOTYPE/sandbox
  until it has run through a real reconciliation cycle.
- Open-core model: confirm which features stay in the Apache-2.0 core as the project matures.
- Being a fork of an actively-maintained upstream means watching for merge/divergence friction.

## Recommendation
PROTOTYPE — the AI-agent-spending-limit angle is a genuinely useful, currently rare primitive,
but it's financial-critical code from a young fork; pilot it in a sandboxed/test environment
before trusting it with real money movement.

## Change History
### 2026-12-13
First catalogued. Discovered via GitHub search/repositories during a slot-5 (self-hosted SaaS
alternatives, productivity) run. Confirmed the Blnk fork relationship and that the AI-agent
safety layer is additive, not cosmetic, via Blnk's own README (no agent/MCP/spending-limit
mentions).
