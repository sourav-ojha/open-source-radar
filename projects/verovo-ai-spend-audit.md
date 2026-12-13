# Verovo

## Summary
Open-source AI economics and financial verification: audits AI/LLM spend back to actual tasks,
catches billing discrepancies (OpenAI cached-token double-counting, dropped usage on context
overflow, multi-currency invoice drift), and measures task economics — cost versus accepted
outcome — across tools, models and workflows. Ships as a CLI, a Python SDK, and an MCP server.

## Why I Should Care
LLM billing has real, documented discrepancies that most teams never catch because nothing
audits the invoice against the actual call log. This answers a genuinely different question
from a cost-observability dashboard: not "how much did we spend" but "were we charged correctly,
and was the spend worth the outcome."

## Problems It Can Remove
Replaces manual invoice-vs-usage-log reconciliation and the spreadsheet most teams fall back to
when they suspect an LLM provider's bill doesn't match actual usage.

## Practical Uses
- Audit a month of LLM API billing against actual usage logs to catch provider-side billing
  errors.
- Compare real cost-per-accepted-outcome across two models or two agent workflows doing the
  same job.
- Produce a procurement/finance-facing report on what a specific AI supplier actually delivered
  for the spend.
- Wire into an agent-ops workflow via MCP to flag abnormal spend automatically.

## Product Opportunities
Could be the cost-accountability layer inside any product that lets an AI agent run with a
budget. Packageable as a client-facing "AI spend audit" report for an MSSP-adjacent
AI-governance offering.

## Agent / Automation Opportunities
Ships `verovo-mcp`, letting an agent-ops pipeline query spend/conformance data directly over
MCP rather than through a bespoke script.

## Integration
`pipx install verovo` — zero API key, zero upload for the offline tryout
(`verovo review --sample`). Low effort: CLI/SDK/MCP all included in one PyPI package.

## Architecture Notes
Scope is deliberately narrow: "AI spend verification and task economics, not a model
leaderboard or a generic observability dashboard." The first engagement workflow covers one
supplier and one billing period rather than trying to be a continuous multi-provider monitor out
of the gate. Ships a browser WASM proof verifier for its audit fixtures.

## Maturity
Emerging: created 2026-08-16, 321 stars, 11 forks, 8 contributors (including some automated/
agent-assisted commits). PyPI package `verovo` confirmed live, versioned v1.12.3 with active CI
(conformance workflow badge).

## License
MIT, confirmed via LICENSE — no restriction.

## Alternatives
- Helicone, Langfuse — LLM observability platforms that track cost but don't audit billing
  correctness or task economics.
- Hand-rolled token-usage logging plus a spreadsheet — the default today.

## Risks / Limitations
- Very young and solo/small-team-authored — verify its billing-discrepancy claims against your
  own invoice before trusting the numbers.
- Narrow scope by design (currently "one supplier, one billing period") — not yet a
  multi-provider continuous monitor.
- Active rename/package churn visible in its own README (a "package boundaries" note dated
  2026-12-11) — check current command names before scripting against it.

## Recommendation
PROTOTYPE — worth running the offline sample audit once, and worth pointing at one real billing
period if LLM API costs are material enough to be worth double-checking.

## Change History
### 2026-12-13
First catalogued. Discovered via GitHub search/repositories during a slot-5 run. A hidden-gem
candidate: narrow, genuinely underserved niche (auditing AI billing correctness, not just
tracking spend).
