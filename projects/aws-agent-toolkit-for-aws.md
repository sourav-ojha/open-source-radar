# Agent Toolkit for AWS

## Summary
AWS's official, GA MCP server, agent skills and coding-agent plugins for building,
deploying and managing applications on AWS. One managed MCP server exposes all 300+ AWS
APIs plus sandboxed script execution and live documentation search; plugins bundle that
server with curated skills for Claude Code, Codex, Cursor, Devin, Kiro and fx, covering
core AWS usage, Bedrock/AgentCore agent-building, data/analytics, DevSecOps (AWS DevOps
Agent, AWS Security Agent), security-risk remediation (AWS Continuum) and startup
architecture guidance.

## Why I Should Care
Directly matches the AWS surface already in use (S3, EC2, ECR, CloudFront, Lambda, SQS,
IAM, EB, ALB, EKS): instead of hand-rolling boto3/AWS CLI wrapper scripts to let Claude
Code or Codex act on AWS resources, this is a maintained, official integration with real
IAM-level guardrails and audit logging built in.

## Problems It Can Remove
Removes the need to build and keep patched a custom AWS MCP server; removes the need to
manually keep an agent's AWS knowledge current against new services/APIs (live docs
search is part of the MCP server); removes ad hoc "let the agent run `aws` CLI commands
with my full IAM role" setups that have no action-level audit trail.

## Practical Uses
- Claude Code / Codex sessions that provision or inspect S3/Lambda/ECS/EKS resources via
  the `aws-core` plugin's bundled MCP server + skills.
- Building Bedrock/AgentCore-based agents via `aws-agents` if moving agent inference onto
  AWS-native infra.
- `aws-agents-for-devsecops` / `aws-continuum` for incident investigation, code review,
  vulnerability scanning and release-readiness UAT — directly relevant to the MSSP/PTaaS
  secondary context.
- `aws-startup-advisor` for architecture/cost guidance and migration help, if ever moving
  workloads from Azure/GCP/Heroku or evaluating AWS Activate credits.
- IAM condition keys to write policies that apply only to agent-originated actions, even
  when the underlying IAM role could also take write actions as a human.

## Product Opportunities
None directly — this is an adoption target rather than an embeddable component — but the
IAM agent-vs-human condition-key pattern is worth copying into any internal AWS-facing
agent tooling built for the MSSP admin portal.

## Agent / Automation Opportunities
This *is* the agent/MCP capability: a managed MCP server with full AWS API coverage,
sandboxed script execution, and real-time documentation search, plus curated skills
installable into Claude Code, Codex, Cursor, Devin, Kiro and fx.

## Integration
Installed via `aws configure agent-toolkit` (AWS CLI), or per-agent plugin install
commands (Claude Code official marketplace, Codex plugin marketplace, Cursor team
marketplace import, Devin plugin install). Kiro/fx need the MCP server added to their own
config plus `npx skills add aws/agent-toolkit-for-aws/skills`. Needs an AWS account with
credentials configured locally for API calls and script execution (not required for docs
search or skill discovery). Integration effort: **Low**.

## Architecture Notes
The MCP server is managed by AWS (not self-hosted), reached at a fixed regional endpoint
(`https://aws-mcp.us-east-1.api.aws/mcp`) via a small `mcp-proxy-for-aws-cli` launcher.
Skills are plain directories with a `SKILL.md` plus an optional `references/` folder the
agent reads on demand — loaded lazily rather than always in context. IAM condition keys
let policies distinguish calls that came from the MCP server (agent-originated) from
calls the same IAM role makes directly (human-originated).

## Maturity
Mature / GA. Created 2026-04-23, already 3,742 stars / 510 forks / 30 subscribers / 123
open issues at review — a healthy, proportionate ratio for an official AWS repo, not an
inflated one. Positioned explicitly as the successor to the 2025 AWS Labs MCP
servers/skills/plugins, which AWS says will keep working but migrate over time.

## License
Apache-2.0 on the toolkit/skills themselves, no restrictions. The AWS MCP Server is a
managed AWS service, not self-hosted code. Some bundled plugins front paid AWS services
(AWS DevOps Agent, AWS Security Agent, AWS Continuum) that bill separately from the free,
open toolkit.

## Alternatives
The predecessor AWS Labs MCP servers/skills/plugins (github.com/awslabs) — still working
but being superseded. Hand-rolled boto3/AWS CLI wrapper scripts exposed as a custom MCP
server (the status quo for most teams). Generic cloud-agnostic infra MCP servers, which
have narrower AWS API coverage and no IAM agent/human action distinction.

## Risks / Limitations
Vendor-specific to AWS, no portability to GCP or other clouds. Some bundled plugins
front paid AWS services, so "free toolkit" does not mean every workflow inside it is
free. No tagged GitHub release exists; plugin versions track each agent's marketplace
independently, which makes pinning an exact toolkit version for reproducibility unclear.

## Recommendation
USE NOW — official, well-scoped, directly matches the existing AWS stack, and the
IAM agent/human action distinction plus CloudTrail/CloudWatch visibility are real
guardrails a self-built wrapper would not include by default.

## Change History
### 2026-12-02
Initial discovery and review. No tagged GitHub release at review time; README badge
reports GA status.
