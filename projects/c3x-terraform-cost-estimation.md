# c3x

## Summary
Go CLI that statically parses Terraform, OpenTofu, Terragrunt, or CloudFormation and prices the plan — no `terraform init`, no cloud credentials, no SaaS account, no telemetry. Posts a per-resource cost delta as a PR comment on GitHub, GitLab, Bitbucket, or Azure DevOps.

## Why I Should Care
He runs Terraform against AWS (EC2, EB, ALB, EKS, Lambda, etc.) and currently has no automated "this PR will cost $X more/month" signal. c3x reads the plan JSON directly, so there's no baseline file to maintain and no base-branch checkout — just point it at `plan.json` in CI.

## Problems It Can Remove
- Manually eyeballing a `terraform plan` to guess what a change will cost before merging.
- Needing an Infracost account/API key just to get PR cost comments.
- Surprise AWS bill line items traceable to a specific infra PR.

## Practical Uses
- Add the GitHub Action to any Terraform repo touching AWS resources; get an automatic cost-delta comment on every PR.
- Run `c3x comment github --path plan.json` locally before merging a risky infra change.
- Use `--baseline` to diff against a saved baseline instead of the plan's prior state, for tracking drift over longer periods.
- Use `untrusted-input mode` (`--no-remote-modules`) automatically on fork PRs — relevant if any of his repos accept external contributions.

## Product Opportunities
Could be wired into an internal platform/admin tool as a pre-merge cost gate, or offered as part of an MSSP/PTaaS infra-review deliverable ("here's what this change costs, not just whether it's secure").

## Agent / Automation Opportunities
Straightforward CLI invocation (`c3x comment github --path plan.json`) that a coding agent or CI pipeline can call directly; output is structured enough (dollar delta, per-resource breakdown) for an agent to summarize or act on.

## Integration
Single static Go binary — Homebrew, install script, Docker image on GHCR, or `go install`. GitHub Action available on the Marketplace. Low integration effort: drop the action into an existing Terraform CI workflow.

## Architecture Notes
Prices from a local resource catalog rather than calling a hosted pricing API per request — avoids per-seat/API-key gating that locks the mainstream alternative (Infracost) behind an account for full pricing data. Explicit resource-usage limits (10,000 instances/resource, 200,000 resources, 5,000 module expansions, two-minute wall clock) guard against a hostile or pathological Terraform config when run as a service on untrusted input.

## Maturity
Emerging. Created 2026-04-23, 38 stars, 7 forks, v0.3.21 (released 2026-10-23). 91 commits from the primary author plus several external contributors; open issues show author diversity, not a single-person echo chamber.

## License
Apache-2.0. No commercial-use or redistribution restriction.

## Alternatives
Infracost (mainstream, requires an account/API key for full cloud pricing data and has usage-based limits on the free tier), Terraform Cloud's built-in cost estimation (vendor-locked to Terraform Cloud), manual `terraform plan` review.

## Risks / Limitations
- No tagged release since 2026-10-23 at last check — verify active maintenance before depending on it for CI.
- Static pricing catalog means pricing data can drift from current AWS pricing between catalog updates; cross-check for large estimates.

## Recommendation
PROTOTYPE — wire the GitHub Action into one real Terraform repo and compare its cost-delta output against actual AWS billing for a month before trusting it as the sole cost gate.

## Change History
### 2026-12-21
Discovered and reviewed. GitHub API verified: Apache-2.0, 38 stars, 7 forks, created 2026-04-23, v0.3.21 released 2026-10-23. README and install docs confirmed via raw.githubusercontent.com.
