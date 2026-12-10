# QueryHub

## Summary
Per-query approval workflow for production databases: a developer submits a SQL
statement via Slack or a web UI, a DBA approves that exact statement, and QueryHub
executes it under a credential tier (RO/RW/DDL) matched to its classification. Masks PII
in results, delivers them as a CSV, and audits every decision. Supports PostgreSQL and
SQL Server (read/write) plus Amazon Athena and ClickHouse (read-only).

## Why I Should Care
This is a directly sellable governance feature for an MSSP security-admin-portal SaaS:
"who ran what SQL against production, approved by whom, with what masked" is exactly the
kind of compliance control such a product would want to offer or resell, and the
author's own comparison table shows the equivalent approval workflow is Enterprise-only
in Bytebase and Teleport.

## Problems It Can Remove
- The informal "Slack DM the DBA, wait, get a CSV back" process most orgs run for ad-hoc
  production data questions, with no audit trail.
- Role creep from developers accumulating long-lived read-only credentials "just for
  this one report."
- Handing an AI agent a standing database credential to answer ad-hoc questions.

## Practical Uses
- Let developers run ad-hoc production SQL without holding a standing credential.
- Give a DBA or security lead a per-statement approval gate instead of provisioning
  broad read-only roles.
- Produce an audit trail (statement, reason, approver) for SOC2/ISO-style evidence of
  controlled production data access.
- A paved path for AI agents that currently get handed raw database credentials.

## Product Opportunities
Directly reusable as a feature inside an MSSP/security-admin-portal SaaS, or white-
labeled as a compliance add-on for teams that need controlled production data access
without buying Bytebase/Teleport Enterprise.

## Agent / Automation Opportunities
Positions itself explicitly as the right shape for AI agents needing database access:
the agent submits, a human approves, nothing is ever handed a standing credential. Could
be wrapped as an MCP tool so a coding agent requests data through the same gate instead
of a connection string.

## Integration
Self-hosted via Docker; Python 3.11/3.12 package. Two surfaces (Slack `/sql` or a web
UI) over one core engine across four database engines. Integration effort: Medium — the
value is in wiring it to real production credentials and a DBA's Slack/approval flow,
which is an operational rollout, not just an install.

## Architecture Notes
Classifies each submitted statement as RO/RW/DDL and executes it under a credential tier
that matches, rather than ever handing the developer a credential directly. Every
decision lands in `audit_log`. The README's own comparison table against Bytebase
(governs schema migrations) and Teleport (brokers sessions, can't tell a SELECT from a
DROP) is an unusually clear statement of scope for a 30-star repo.

## Maturity
Experimental/early, by the author's own description: "This project runs in production
for its author, but the public release is young... Do not expose it to the internet."
Created July 2026 (~4.5 months old), 30 stars, 2 forks, 0 subscribers, 0 open issues.
Documents disaster recovery, key rotation, and a known-limitations file — unusually
thorough for its size, but single-maintained.

## License
Apache-2.0, verified via GitHub API and README badge. No enterprise tier or feature
gating — the author explicitly contrasts this with Bytebase/Teleport.

## Alternatives
- **Bytebase** — governs schema *migrations* via GitOps review, not ad-hoc queries; its
  per-query approval and custom workflows are Enterprise-only.
- **Teleport** — brokers and records *sessions*, not individual statements; cannot tell
  a SELECT from a DROP.
- Hand-rolled Slack bot + spreadsheet process — the status quo this replaces at most
  small/mid orgs, with no audit trail and role creep over time.

## Risks / Limitations
- Self-described "experimental/early": do not expose to the internet; interfaces/schema
  may change.
- Single maintainer against funded competitors (Bytebase, Teleport) — explicitly
  disclosed in the README, not inferred.
- No HA (one process, one host); only four engines, two of which (Athena, ClickHouse)
  are read-only.
- 0 subscribers / 2 forks at review time — no external validation yet beyond the
  author's own stated production use.

## Recommendation
PROTOTYPE — the approval-workflow idea and honest self-assessment are strong enough to
pilot behind internal network controls, but the author's own "do not expose to the
internet" caveat rules out USE NOW until it matures further.

## Change History
### 2026-12-10
Discovered via GitHub search during slot 2 (product infrastructure, APIs, backend
components) discovery. Catalogued as PROTOTYPE, 7.8/10.
