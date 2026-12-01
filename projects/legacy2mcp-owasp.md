# OWASP legacy2mcp

## Summary
OWASP Incubator Project that statically analyzes a Python, JavaScript/TypeScript, or Java codebase, labels every business flow it finds by risk, and generates an audit-logged MCP server exposing only the flows a human explicitly approves. Runs entirely offline — no API key, nothing executed, nothing uploaded.

## Why I Should Care
Giving an agent access to an existing application usually means either writing a thin wrapper API by hand or granting broad, unaudited access. legacy2mcp automates the wrapper-writing step and bakes in a review gate (every flow is risk-labeled and must be approved before it becomes a callable tool) and an audit log of what was actually called — directly useful both for exposing an internal tool to an agent and, in the MSSP/PTaaS context, for assessing how much "AI-agent attack surface" an existing legacy app would expose if someone wrapped it carelessly.

## Problems It Can Remove
Hand-writing an MCP wrapper around an existing internal app or legacy service; manually auditing which code paths an "AI-ready" wrapper would expose; building an audit trail for agent-initiated calls into legacy business logic from scratch.

## Practical Uses
- Point it at an internal admin tool or legacy service to generate a reviewed, scoped MCP server instead of writing one by hand.
- Use the risk-labeling output as a quick first-pass map of an unfamiliar legacy codebase's business flows before deciding what (if anything) to expose to an agent.
- Guide library docs ("connect FHIR servers," "connect BizTalk," "connect MuleSoft APIs") suggest it's being built out as connective tissue for exactly the kind of legacy-integration work that shows up in enterprise/MSSP engagements.
- Generate a safe, read-only MCP surface over a legacy system as a stopgap while a real rewrite is scoped.

## Product Opportunities
A packaged "legacy-to-agent" audit/wrapper service is a plausible narrow offering for the PTaaS/MSSP side: assess what an AI agent could reach in a client's legacy stack and generate the scoped, audited integration layer.

## Agent / Automation Opportunities
This *is* an agent-access-generation tool. It ships as a PyPI package and is listed in the public MCP registry (`io.github.OWASP/legacy2mcp`), so the servers it generates slot into the standard MCP ecosystem directly.

## Integration
Deployment: PyPI package (`pip install legacy2mcp`), self-hosted, offline analysis.
Interfaces: CLI for analysis/approval workflow, generated output is an MCP server (Streamable HTTP or stdio).
Integration effort: **Medium** — offline static analysis plus a human-review step by design; that review step is the point, not friction to engineer away.

## Architecture Notes
The approval gate is the core design decision: flows are labeled by risk during static analysis, then only explicitly approved flows are compiled into the generated MCP server, with audit logging on calls. This is a reusable pattern for "agent-readiness" tooling generally — analyze, label, gate, log — independent of the specific legacy-language support.

## Maturity
Emerging. Created 2026-09-07, 16 stars, 13 forks, 10 contributors, 97 commits in the last 30 days, 86 open issues that read as a genuine feature backlog (new adapters, connector guides) rather than bug spam. OWASP Incubator level — real org process and review, not a solo weekend project, but still early (incubator, not a graduated OWASP flagship project).

## License
Apache-2.0 (verified via GitHub API). No commercial-use restrictions.

## Alternatives
No directly equivalent "codebase-to-risk-labeled-MCP-server" tool found in the catalog. Adjacent but distinct: AgentDock (tool runtime for file/shell/git access, not codebase analysis), DatI (database-specific semantic gateway, not general-purpose codebase analysis).

## Risks / Limitations
- Incubator-level OWASP project — process maturity is ahead of code maturity; expect breaking changes.
- Static-analysis-based flow detection will have blind spots on unusual codebases; treat the risk labels as a starting point for review, not a certification.
- Java/Python/JS/TS only — no Go, Rust, or .NET support yet.

## Recommendation
PROTOTYPE — worth running against a small internal legacy tool or a non-sensitive client codebase to evaluate the quality of the risk labeling and generated MCP surface before trusting it with anything sensitive.

## Change History
### 2026-12-01
First discovered and reviewed. Rotation slot 7 (experimental projects and hidden gems), surfaced via GitHub search for MCP-related repos sorted by recent update.
