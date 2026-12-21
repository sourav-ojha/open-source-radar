# Kulshan

## Summary
Local-first, read-only-by-construction Python CLI that runs ten audit packs against a live AWS account — cost anomalies, security posture, waste detection, DR gaps, drift, tag compliance, observability blind spots, quota headroom, and network topology — scored 0-100 and exportable as HTML, JSON, SARIF, or CSV. Reads Cost Explorer and local CUR/Data Export Parquet files in place; no data leaves the machine, no SaaS account, no telemetry.

## Why I Should Care
One `pip install kulshan && kulshan report` against an AWS account gives both a cost view and a security-posture view in a single read-only pass — directly useful both for his own AWS footprint (EC2, S3, Lambda, EKS, etc.) and as a quick first-pass audit tool for the MSSP/PTaaS side of his work, where a read-only, no-telemetry audit tool is an easier sell to a client than anything that phones home.

## Problems It Can Remove
- Manually cross-referencing Cost Explorer and Trusted Advisor for a quick account health check.
- Trusting a SaaS cost tool with billing data access when a one-shot local CLI would do.
- Writing a one-off script per client engagement to sanity-check tagging, DR posture, or quota headroom.

## Practical Uses
- Run `kulshan report` against a personal or client AWS account for a fast cost + security + drift snapshot.
- Export SARIF output to feed into existing CI/code-scanning tooling for infra posture checks.
- Use the Consultant Evidence Export to hand a client an aliased (identifier-scrubbed) version of the findings — directly relevant to PTaaS-style client deliverables.

## Product Opportunities
The "read-only by construction, evidence export with aliased identifiers" framing is a reusable idea for any client-facing audit deliverable in the MSSP/PTaaS line of work, independent of this specific tool.

## Agent / Automation Opportunities
Straightforward CLI an agent can invoke and parse structured JSON/SARIF output from directly; no MCP server provided, but the output format is agent-friendly without one.

## Integration
`pip install kulshan`, Python 3.11+, ships a documented IAM read-only policy to scope exactly what access it needs. Low integration effort — no infrastructure to stand up, just AWS read-only credentials.

## Architecture Notes
Deliberately scoped to "what it does not do" as a first-class doc section rather than feature creep — reads existing Cost Explorer/CUR data rather than re-implementing pricing or usage collection itself.

## Maturity
Emerging. Created 2026-06-08, 23 stars, 1 fork, no open issues at review time, pushed 2026-12-03. Published on PyPI.

## License
Apache-2.0. No commercial-use restriction.

## Alternatives
AWS Trusted Advisor (paid tiers for full checks, not local-first), Steampipe (broader query surface, heavier setup), various paid FinOps SaaS tools (all require account-level data sharing).

## Risks / Limitations
- Low adoption signal (23 stars, 1 fork) — verify audit-pack accuracy against a known account before trusting findings for a client deliverable.
- Read-only by construction is a safety feature, not a completeness guarantee — cross-check high-stakes findings (e.g. security posture) against a dedicated tool before acting on them alone.

## Recommendation
PROTOTYPE — run it once against a low-risk personal or sandbox AWS account to validate the audit-pack output before considering it for any client-facing use.

## Change History
### 2026-12-21
Discovered and reviewed (small but high-leverage utility of the day). GitHub API and PyPI confirmed: Apache-2.0, 23 stars, created 2026-06-08, pushed 2026-12-03. README confirmed via raw.githubusercontent.com (master branch).
