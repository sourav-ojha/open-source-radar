# node9

## Summary
Access control for AI agents: a CLI proxy that allows, blocks, or holds for approval every tool
call an agent makes against Slack, GitHub, email, a database, the filesystem, or cloud metadata
endpoints, plus a drop-in GitHub Action that scans pull requests for agent-configuration risk and
a team-wide OWASP Agentic Top 10 report. Works across Claude Code, Codex CLI, Antigravity, GitHub
Copilot CLI, Gemini CLI, Grok Build/Cursor, Windsurf, VS Code, Claude Desktop, Opencode, Pi,
Hermes Agent, and any MCP server.

## Why I Should Care
Differentiates from the already-saturated agent-credential-proxy niche via a static CI-time PR
scanner (catches risky agent config before it merges, not just at runtime) plus an explicit OWASP
Agentic Top 10 mapping and a published benchmark claim (AgentVerdict "top balanced score 81.9%",
not independently verified this run).

## Problems It Can Remove
Mapping tool-call risk across a dozen-plus agent harnesses to one policy model, and keeping a
GitHub Action in sync with it, is ongoing maintenance work this already does with OpenSSF
Scorecard and Best Practices badges as credibility signals.

## Practical Uses
- Guarding a daily Claude Code/Codex session against destructive or data-exfiltrating tool calls
  (cloud metadata reads, unexpected .env access) with inline approve/deny
- Dropping the GitHub Action into CI to flag risky agent configuration a PR introduces, with no
  account or secret required
- Producing a single team-wide OWASP Agentic Top 10 report across every agent and machine —
  directly relevant to an MSSP's own internal agent-governance story

## Product Opportunities
Could be referenced or white-labeled as part of an MSSP security-portal offering around "AI agent
governance" for clients adopting coding agents.

## Agent / Automation Opportunities
Is itself the agent-governance layer — not something to wrap, something to point other agents
through.

## Integration
Deployment: npm/brew CLI, GitHub Action, local proxy
Interfaces: CLI, GitHub Action, PR comment/check
Integration effort: **Low** — npm/brew install or a single Action YAML file, no server.

## Architecture Notes
Ships both a static analyzer (the GitHub Action, scanning PR diffs for risk) and a runtime proxy
(the CLI, intercepting live tool calls) from one package — most prior entrants in this niche do
only the runtime half.

## Maturity
Emerging — 227 stars, 21 forks, 0 subscribers, 0 open issues, created 2026-02-27. Small, but with
concrete maturity signals: OpenSSF Scorecard, OpenSSF Best Practices badge, real npm download
stats, and a mention in Awesome Claude Code.

## License
Apache-2.0 — permissive, safe to embed or offer as part of a service.

## Alternatives
- Destructive Command Guard / dcg (already catalogued, narrower shell-command-blocking scope)
- Prismor (already catalogued, broader agent-runtime security scope)
- The already-flagged-saturated agent-credential-proxy niche (phantom-secrets/gatehouse/nokey,
  all previously rejected in this catalog)

## Risks / Limitations
- Small project (227 stars, 0 subscribers) despite the credibility badges — not yet a settled de
  facto standard
- The "AgentVerdict top balanced score" benchmark is self-published; treat as a claim to verify
  independently rather than settled fact
- Niche (agent tool-call access control) already has several prior entrants in this catalog's
  rejection history for weaker differentiation — revisit if it stalls

## Recommendation
**PROTOTYPE** (score 7.6/10) — worth trying both halves (CLI guard + GitHub Action) given the
MSSP-relevant angle, not yet mature enough for an unqualified USE NOW.

## Change History
### 2026-12-09
First discovered and reviewed. GitHub API verified: Apache-2.0, 227 stars, 21 forks, 0
subscribers, 0 open issues, created 2026-02-27, pushed 2026-12-09, not archived. npm registry
confirms node9-ai v2.86.0.
