# UniSessions (session-export)

## Summary
SDK-first Python tool (CLI + library + MCP server) that converts AI coding CLI session transcripts between formats — Codex, Claude Code, Pi, OpenCode, Devin, Factory, Windsurf Cascade, Grok Build, Freebuff Desktop, OMP, Command Code, and T3 Code (132 conversion directions total) — and exports sessions as HuggingFace/OpenAI-fine-tuning/ShareGPT traces for training data.

## Why I Should Care
Switching between coding-agent CLIs (which he does in practice — Claude Code, and whatever else gets evaluated week to week) currently means losing conversation history and context on every switch; this is a direct, narrow fix with zero adoption cost (`pip install`, run a conversion command).

## Problems It Can Remove
Manually re-explaining context to a new coding-agent CLI after switching tools; losing a session's useful history when trying out a different agent; building a custom trace-export pipeline for fine-tuning data by hand.

## Practical Uses
- Convert a Claude Code session to Codex (or any of the 132 supported directions) before switching tools mid-task.
- Run the included MCP chat-recall server so an agent can search past sessions across every project and provider for prior fixes.
- Bulk-export sessions as HuggingFace/OpenAI/ShareGPT traces for fine-tuning or evaluation data.
- Use the SDK directly to build a custom viewer or GUI on top, rather than being locked into the CLI/MCP surface.

## Product Opportunities
None direct — a personal workflow utility, not a product building block.

## Agent / Automation Opportunities
The MCP chat-recall server is the most interesting piece: it lets an agent query prior sessions across tools and projects for "did I already solve this" recall, without manually re-pasting context.

## Integration
`pip install unisessions`; CLI, SDK, and MCP server are all built on the same core.
Integration effort: **Low** — single `pip install`, no external services.

## Architecture Notes
Explicitly SDK-first: the CLI and MCP server are described as thin layers over a reusable SDK, so the author (and others) can build other tools — a GUI, for instance — on the same core rather than being limited to the shipped interfaces.

## Maturity
Emerging. Created 2026-07-12, 31 stars, 5 forks, 163 passing tests claimed in the README. Primarily solo-maintained (35 of ~37 commits) but has genuine external contributors filing feature requests and PRs (new provider support, format fixes) — a healthier pattern than a purely solo, self-filed-issue project.

## License
MIT, confirmed via GitHub API.

## Alternatives
Manually copy-pasting session history between tools; no other converter of this scope was found during discovery (the author states they built it after finding nothing equivalent).

## Risks / Limitations
- Session-format parsing for 12 different tools is inherently fragile to upstream format changes in any one of them; verify conversions on a low-stakes session before trusting it with something important.
- Small community — if a specific provider's format changes, a fix may lag until the maintainer or a contributor notices.

## Recommendation
PROTOTYPE — try converting one real session between two CLIs already in use, and try the MCP chat-recall server on an existing project history.

## Change History
### 2026-12-22
First discovered and reviewed. Rotation slot 7 (experimental projects and hidden gems), surfaced via GitHub search/repositories. Today's Small but High-Leverage Utility.
