# IAM Policy Autopilot

## Summary
IAM Policy Autopilot is an AWS Labs open-source CLI and MCP server that performs deterministic static analysis of application source code (Python, Go, JavaScript, TypeScript, Java) or a Terraform plan JSON to generate baseline least-privilege IAM identity policies. It maps AWS SDK calls in the code to the exact IAM actions they require, with an `--explain` flag that shows which code line produced each included action.

## Why I Should Care
Sourav's AWS footprint (S3, EC2, ECR, CloudFront, Lambda, SQS, IAM, EB, ALB, EKS) means IAM policy authoring is a recurring tax: either ship something close to `*` to move fast, or spend hours tracing access-denied errors back to the missing action. This tool removes that trade-off by generating the policy from the code itself, before first deploy, and keeps up with new AWS service actions because AWS itself maintains it.

## Problems It Can Remove
- Hand-mapping AWS SDK calls to IAM actions across boto3/aws-sdk-js-v3/aws-sdk-go-v2/aws-sdk-java-v2.
- Overly broad `*`-scoped roles shipped "to move fast" and never tightened.
- Hours of access-denied debugging after deploy, by resolving the question ahead of time.

## Practical Uses
- Generate a Lambda/EB/ECS service role's baseline policy straight from its SDK calls.
- Wire the MCP server into Claude Code/Kiro so infra-as-code scaffolding ships with a real least-privilege policy by default.
- Feed it a `terraform plan -out=plan.json` and get the IAM permissions the plan's resource changes actually need.
- Use `--explain 's3:*'` mid-debugging to find which SDK call in the codebase is pulling in a specific action.

## Product Opportunities
- An internal CI gate that fails a PR when new AWS SDK calls aren't reflected in the deployed role's policy.
- A least-privilege-policy suggestion step inside an MSSP/security-admin-portal workflow for client AWS accounts — directly applicable to Sourav's MSSP security-admin-portal SaaS context.

## Agent / Automation Opportunities
Ships an official MCP server out of the box — a coding assistant can call it mid-session while writing AWS infra code and get a deterministic (non-LLM) policy suggestion back, rather than guessing permissions from training data. The CLI is equally usable standalone in a CI step.

## Integration
`pip install iam-policy-autopilot` or `uvx iam-policy-autopilot`, or a direct curl-installed binary for macOS/Linux. MCP server config is a one-block JSON addition for Claude Desktop/Kiro/Kiro CLI. AWS credentials are only needed for the optional apply/access-denied-debugging workflow, not for pure policy generation. Integration effort: **Low**.

## Architecture Notes
Deterministic static analysis (not an LLM call) walks application source for AWS SDK call sites and maps them to IAM actions via a maintained knowledge base of AWS service actions. `--service-hints` lets you scope down ambiguous method-name collisions (e.g. `listAccounts()` matching both Organizations and Chime). Supports Terraform plan JSON as an alternate input, mapping resource changes to the actions the Terraform AWS provider performs.

## Maturity
Emerging (v0.4.0, created 2025-10-15) but officially maintained by AWS Labs with active, current development (pushed the day of this review). 510 stars / 64 forks / 9 subscribers — a healthy, non-inflated ratio for an AWS Labs repo.

## License
Apache-2.0, confirmed via the repo's license badge. No restrictions on commercial use, internal tooling, or redistribution.

## Alternatives
- **AWS IAM Access Analyzer's policy generation** — generates a policy from real CloudTrail usage history, so the app must already have run with broad permissions first. Autopilot works ahead of time, from source, before first deploy.
- **Parliament / cfn-nag** — lint an existing policy for over-breadth; don't generate one from code.
- **Hand-writing from AWS SDK docs** — the actual status quo this replaces.

## Risks / Limitations
- Pre-1.0 (v0.4.0) — CLI flags and the MCP tool surface may still change.
- Only identity-based policies are generated; resource-based policies (S3 bucket policies, KMS key policies), SCPs, and permission boundaries are explicitly out of scope.
- Static analysis can over-include actions when method names collide across AWS services; `--service-hints` is the mitigation, not a full fix.
- Doesn't predict runtime-determined resource targets (e.g. a bucket name resolved at runtime).

## Recommendation
USE NOW — low integration effort, official AWS backing, directly addresses a recurring cost in Sourav's AWS-heavy stack, and the MCP server makes it immediately usable from a coding agent.

## Change History
### 2026-12-11
Initial discovery and review. Slot 3 (developer utilities, debugging, testing) run.
