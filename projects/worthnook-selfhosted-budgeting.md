# Worthnook

## Summary
A self-hosted envelope-budgeting app (give every rupee/dollar a job, see what's left to
spend) from mr-karan — the maintainer behind listmonk. Single SQLite file, a web app, an
HTTP API, and a built-in MCP server with read-only or full-access modes. Installable by
pasting one prompt into a coding agent, which follows a published `install.md` and never
sees the login password.

## Why I Should Care
This is YNAB/Actual-style budgeting with the operational footprint mr-karan's other tools
are known for (listmonk): one binary-equivalent, one SQLite file, no external DB
dependency. The MCP server with an explicit read-only mode is a concrete, conservative
pattern for "let an agent look at my finances without letting it touch them" — worth
studying even independent of using it for budgeting.

## Problems It Can Remove
Replaces a paid YNAB/Actual Budget Cloud subscription, or a spreadsheet, for personal or
household budgeting, without handing financial data to a third party.

## Practical Uses
- Run it as a personal/household budget tracker on an existing home server or small VPS.
- Point a read-only MCP connection at it from a coding agent for "what did I spend on X"
  queries without any write risk.
- Use the HTTP API to pull budget state into a personal dashboard or script.
- Study the agent-driven install flow (`install.md` fed to a coding agent, which runs
  Docker Compose but never touches the login) as a pattern for shipping self-hosted
  software that's easy for non-experts to stand up.

## Product Opportunities
The "install via a coding-agent prompt, agent never sees the password" onboarding pattern
is reusable for any self-hosted product aimed at a technical-but-busy audience — lowers
the setup-friction bar below a README.

## Agent / Automation Opportunities
Native MCP server, explicitly documented with separate read-only and full-access modes;
also a plain HTTP API for scripts. No LLM required for the app itself to function ("works
with AI off").

## Integration
Docker Compose only — `docker compose up -d --wait`, open `localhost:8787`, create a
login in the browser. Single SQLite file holds all data; no external database or object
storage. **Integration effort: Low.**

## Architecture Notes
Single SQLite file as the entire persistence layer; release notes document exact migration
behavior per version (which tables get added, whether a backup is needed, how to roll back)
— unusually disciplined changelog hygiene for a pre-1.0 project.

## Maturity
Early and fast-moving: repo created 2024-04-30 but real release activity is extremely
recent — v0.3.0 through v0.8.0 shipped within about 24 hours around 2026-12-26/27, each
with careful upgrade/rollback notes. 3 stars, solo-maintained (106/106 commits by
mr-karan). Low adoption signal by star count, but the maintainer's track record (listmonk)
and the engineering discipline visible in the changelog are the reasons to take a 3-star
repo seriously here — a textbook hidden-gem case, not a popularity read.

## License
AGPL-3.0-only. Flagged per policy; not a practical concern for personal self-hosted use,
but would matter if ever adapted into a hosted/multi-tenant offering.

## Alternatives
Actual Budget (established self-hosted YNAB-style budgeting, larger community, Node/React
stack) is the closest comparison and arguably the safer pick today given Worthnook's
single-maintainer, days-old release history. Worthnook differentiates on a tighter
single-SQLite-file footprint and a first-class MCP/HTTP-API design rather than UI feature
breadth.

## Risks / Limitations
- Solo maintainer, bus-factor of one.
- Released functionality is literally days old; no track record of stability yet.
- No bank-sync/import — manual entry only, by design ("no bank connection and no offline
  saving").

## Recommendation
**PROTOTYPE** — worth a quick Docker Compose trial given the maintainer's track record,
but treat the current release pace as evidence of active building, not evidence of
stability. Re-check in a few weeks once the release cadence settles.

## Change History
### 2026-12-27
Initial discovery and review (slot 5: self-hosted SaaS alternatives, productivity).
