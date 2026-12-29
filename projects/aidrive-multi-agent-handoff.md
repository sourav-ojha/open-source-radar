# AIDrive

## Summary
AIDrive is a local workspace that lets multiple AI coding assistants (Claude Code, Codex, OpenCode via direct connect; Cursor, Antigravity via MCP) share one project's files, decisions, and handoffs. Every file write is versioned with optimistic-concurrency checks (a write against a stale version is refused with HTTP 409, never silently merged), and an assistant hands work to another via a structured "handoff" that cites exact file versions or session moments rather than pasting the whole conversation. Runs locally (API, dashboard, and a bundled PostgreSQL instance all on `127.0.0.1`).

## Why I Should Care
Working across more than one coding agent on the same project (a very plausible pattern given this very catalog tracks a growing stable of coding agents and orchestrators) currently means either copy-pasting context between tools or trusting an agent's own summary of what it did. AIDrive's structural answer — versioned writes with conflict detection, plus a reviewable handoff object instead of a full transcript dump — is a genuinely different design from "agent memory" tools that only serve one assistant.

## Problems It Can Remove
- One assistant silently overwriting another's edit when switching tools mid-task.
- Manually re-explaining project state/decisions when resuming work in a different assistant.
- Trusting an agent's self-reported summary of a handoff instead of a reviewable, version-cited record.

## Practical Uses
- Start a refactor in Claude Code, hand off to Codex with a structured summary + next step + cited file versions, and continue without re-establishing context.
- Import a captured Claude Code session so Codex can search it directly.
- Use "strict review" mode to approve every cross-assistant handoff by hand before it's trusted, or "review by exception" once confidence is established.

## Product Opportunities
None identified directly — this is a developer-workflow tool, not an embeddable product component.

## Agent / Automation Opportunities
This is itself an agent-orchestration/memory layer exposed over MCP (`get_workspace`, `get_project_brief`, `create_file`, `record_handoff`, etc.), directly usable as an MCP tool from any MCP-capable client; per-key roles (low/medium/grand) enforced via PostgreSQL row-level security give fine-grained control over what an agent key can touch.

## Integration
Windows Desktop app (Tauri, bundles PostgreSQL 17, PDFium) is the primary supported path; a CLI archive with an install script also covers Linux. macOS support is **unclear based on available documentation** — only Windows Desktop and a Linux/Windows CLI archive are documented. Connecting Claude Code/Codex/OpenCode needs their CLI on PATH; Cursor/Antigravity need an `--mcp-json` connect step pointed at the assistant's MCP config. Integration effort: **High** — multiple moving parts (bundled Postgres, per-assistant hooks, capture opt-in) for what is explicitly an experimental preview.

## Architecture Notes
Local API + dashboard + bundled PostgreSQL, all on `127.0.0.1`; versioned file writes enforced via PostgreSQL optimistic concurrency (HTTP 409 on stale writes) rather than last-write-wins or silent merge. Session capture (Claude Code/Codex only) is off by default per the project's own stated caution about what gets saved.

## Maturity
Experimental source preview — repo created 2026-11-26, current open-source release v0.0.3 (2026-12-21). 11 stars, 0 forks, single apparent maintainer. The README explicitly warns "read Limits before you rely on AIDrive" and points to a ROADMAP for planned safety checks — this is pre-production by the project's own description, not just by external assessment.

## License
Apache-2.0 OR MIT (dual) for the open-source core/CLI, confirmed via repo. Note: this is an **open-core model** — separate "Free" and paid "Pro" Windows desktop apps exist outside this repository with their own versioning; the open-source scope covers the core/CLI only.

## Alternatives
Single-assistant agent-memory tools already catalogued (claude-self-reflect, Graft, Beads) solve persistence within one assistant's sessions, not handoff *between* different assistants. Manually maintained `CLAUDE.md`/scratch-file conventions are the current no-tool baseline. AIDrive's differentiator is the structured, version-cited, multi-assistant handoff object plus enforced optimistic-concurrency writes.

## Risks / Limitations
- Explicitly experimental; the project's own README cautions against relying on it yet.
- macOS support unconfirmed; Linux path is CLI-only (no desktop app parity with Windows described).
- Open-core structure (separate paid Windows Pro app) means long-term feature direction for the free/open core is not guaranteed to stay on parity.
- Single maintainer, 11 stars — minimal external validation so far.

## Recommendation
WATCH — the versioned-handoff architecture is worth tracking given the real multi-agent-handoff pain it targets, but platform support (no confirmed macOS), the project's own "experimental preview" framing, and single-maintainer status make it too early to adopt.

## Change History
### 2026-12-29
Initial discovery and review. Slot 7 (experimental projects and hidden gems) run.
