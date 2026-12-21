# Consize

## Summary
Open-source control plane for infrastructure cost/rightsizing changes, structured as a strict pipeline: `Discover → Recommend → Check policy → Plan → Apply → Verify → Recover`. Every change is tied to the resource and evidence behind it, checked against policy before it runs, verified against workload health afterward, and automatically rolled back if a guarded change causes a regression.

## Why I Should Care
Most "AI/automated cost optimization" tools stop at recommending a change; Consize's distinguishing idea is treating the application itself (not just a rollback script) as the safety net — it watches post-change health signals and reverts automatically on regression. That's a pattern worth internalizing for any automated infra-change tooling, cost-related or not, especially relevant to EKS workloads.

## Problems It Can Remove
- Manually deciding whether a rightsizing recommendation is safe to apply.
- The "we auto-applied a cost optimization and it caused an incident" failure mode that makes teams disable automated rightsizing entirely.

## Practical Uses
- Run the interactive sandbox (seeded data, a live regression Consize catches and rolls back) to evaluate the Plan→Apply→Verify→Recover loop without touching real infra.
- Once past alpha, apply it to Kubernetes Deployment rightsizing against Prometheus metrics on a non-critical EKS workload.

## Product Opportunities
The guarded-rollout-with-automatic-rollback pattern is directly reusable as an internal building block for any "let an automated system change production infra" feature, independent of FinOps specifically.

## Agent / Automation Opportunities
The policy-check-before-action plus health-verify-after-action loop is a solid reference architecture for giving an agent permission to make infra changes autonomously while bounding the blast radius.

## Integration
Helm chart for installation on Kubernetes; read-only by default until least-privilege `RoleBindings` are granted. Not yet usable for direct AWS/EC2/Lambda cost optimization outside Kubernetes — the current alpha only works end-to-end with Kubernetes Deployments plus Prometheus. Integration effort: Medium once broader cloud support lands; not yet applicable to a non-Kubernetes AWS footprint.

## Architecture Notes
Provider-specific work (discovery, metrics, cost estimates, infrastructure actions) is isolated into plugins; the control plane itself owns approval, policy, recovery, and audit so a new provider integration doesn't need to reinvent those. Cost values in the current alpha are explicitly labeled as estimates, not realized savings — an honest maturity signal rather than an overclaim.

## Maturity
Emerging/early. v0.2.0 is the current tagged release (2026-09-09); v0.3.0-alpha (provider-neutral resource model, plugin SDK, policy checks, rollback) is active on `main` but incomplete — broader cloud discovery, GitOps execution, and billing reconciliation are explicitly "still being built." Real small team (two primary contributors with 200+ commits each, plus others), not a solo project. Created 2026-09-08.

## License
Apache-2.0. No commercial-use restriction.

## Alternatives
oseghalep/cloud-cost-optimization-hub (checked same day — rejected, mock-data demo only, not functional), AWS Compute Optimizer / Trusted Advisor rightsizing recommendations (no automated guarded rollback), Kubecost (cost visibility, not automated guarded remediation).

## Risks / Limitations
- Genuinely not yet usable for AWS-outside-Kubernetes cost optimization — most of what would be directly relevant to his stack is still on the roadmap.
- Pre-1.0 and self-described alpha for the interesting parts (policy/rollback); treat the architecture as the current value, not the shipped feature set.

## Recommendation
STUDY — the Discover→Recommend→Check policy→Plan→Apply→Verify→Recover pipeline and automatic-rollback-on-regression pattern are worth internalizing now; revisit for actual adoption once broader cloud/non-Kubernetes support ships.

## Change History
### 2026-12-21
Discovered and reviewed. GitHub API verified: Apache-2.0, 14 stars, 6 forks, created 2026-09-08, v0.2.0 released 2026-09-09 (current tagged release; v0.3.0-alpha in progress on main per README). Contributors confirmed as a small multi-person team (210 + 132 commits from two primary contributors), not a solo project.
