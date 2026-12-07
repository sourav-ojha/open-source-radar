# HUATUO

## Summary
Kernel-wide observability for Linux built on eBPF (kprobes, tracepoints, ftrace): finer-grained metrics, automatic runtime context capture, AutoTracing and continuous profiling with zero application instrumentation. Open-sourced by DiDi and listed in the CNCF landscape. Recently picked up a built-in AI agent and MCP server.

## Why I Should Care
Kernel-level eBPF observability is architecturally interesting and proven at real production scale (DiDi), even though it sits a layer below where Sourav currently operates (EC2/EKS application and infra metrics, not raw kernel tracing). It's a study item more than an adoption candidate right now.

## Problems It Can Remove
In principle: root-causing scheduler stalls, syscall latency spikes, or OOM behavior that application-level metrics (CloudWatch, Grafana dashboards) can't see. Not something he currently needs to solve.

## Practical Uses
Not immediately practical for his current stack; would matter if he ever runs performance-sensitive workloads where application metrics stop explaining behavior and kernel-level visibility becomes necessary.

## Product Opportunities
None identified for his current product line.

## Agent / Automation Opportunities
Ships a built-in AI agent and MCP server per its description — but this exact phrase appears, word-for-word, across huatuo and its sibling repos ccfos/nightingale and ccfos/gitlink-cli, suggesting an org-wide description/feature rollout rather than a deeply benchmarked capability specific to huatuo. Treat it as unverified until checked directly.

## Integration
Docker images available; real deployment requires a privileged kernel-level agent (DaemonSet-style on Kubernetes). High effort — this is systems-level infrastructure, not a drop-in app-layer tool.

## Architecture Notes
The interesting part: one coherent agent unifying kprobes/tracepoints/ftrace/eBPF-based dynamic tracing for kernel-wide visibility, rather than point tools for individual subsystems. Worth studying the design even without adopting it.

## Maturity
Mature for its niche. Created 2025, already at v2.3.0, 1,155 stars / 162 forks / 22 subscribers, CNCF landscape listing, documented production use at DiDi scale.

## License
Apache-2.0. No restrictions on commercial or SaaS use.

## Alternatives
- Pixie — eBPF observability, CNCF, but less active lately.
- Cilium Hubble — eBPF-based but network-focused only.
- Parca — continuous profiling only, narrower scope.
- Qtap (already catalogued in this radar) — eBPF-based but focused on network visibility specifically, narrower than huatuo's kernel-wide scope.

## Risks / Limitations
- High integration effort: requires a privileged kernel-level agent, real Linux systems expertise to operate and interpret.
- Documentation is partly Chinese-first.
- 731 open issues against only 22 subscribers is a high ratio worth rechecking before any deeper commitment — may indicate heavy real usage, or an under-resourced issue queue; not independently resolved this run.
- The "AI agent + MCP server" headline feature is an org-wide description rollout (identical wording on three ccfos repos) rather than something confirmed unique to huatuo — don't overweight it.

## Recommendation
STUDY — the kernel-wide eBPF architecture is worth understanding even without adopting it; direct use isn't justified by Sourav's current EC2/EKS operational depth.

## Change History
### 2026-12-07
Initial discovery and review. v2.3.0.
