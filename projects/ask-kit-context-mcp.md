# ask-kit

## Summary
ask-kit is an MCP server that gives a coding agent a single `ask` tool to keep its own context small. A cheap "investigator" model writes small JavaScript REPL programs on demand to search the current repository and the agent's own past Claude Code, Codex, Copilot CLI, Gemini CLI, and opencode session logs, returning a short answer with `path:line` or session/event citations instead of the primary agent doing the searching itself.

## Why I Should Care
Most of a long agent session's context gets spent on investigation — searching, opening files, following calls, checking what was already tried — rather than on the actual task. ask-kit moves that work into a disposable sub-context and hands back a short cited answer, which is a narrow, low-risk way to stretch a session's effective context budget. The multi-harness session-log search (Codex and Copilot CLI and Gemini CLI and opencode, not just Claude Code) is a detail most agent-memory tools skip entirely.

## Problems It Can Remove
- The primary agent burning context tokens reading files and grepping just to answer an investigative sub-question.
- Manually re-reading an old session transcript to recall what was already tried for a bug.
- Needing a different tool per coding-agent harness to search that harness's own session history.

## Practical Uses
- Ask "how are the exporters built and registered, and which tests cover them?" before adding a new one, without the primary agent opening every file itself.
- Ask "what did we already try for this bug?" against past session logs instead of manually re-reading transcripts.
- Add a project-specific "domain" beyond the two built-ins (code, sessions) for other structured data worth querying cheaply.

## Product Opportunities
None directly — this is a narrow developer-tooling utility, not a product-shaped project.

## Agent / Automation Opportunities
This is itself agent tooling: an MCP server adding one context-preserving tool, usable by any MCP-capable coding agent (Claude Code, Codex, GitHub Copilot CLI, Gemini CLI, opencode).

## Integration
- MCP server, installed and configured per-agent per the standard MCP server setup for each harness.
- No GitHub release tag or npm registry entry found at review time — version left unconfirmed rather than guessed.
- **Integration effort: Low** — adding an MCP server is a config change, not a dependency commitment.

## Architecture Notes
For each step of a question, the investigator model writes a fresh small JavaScript program and runs it in a REPL; the program does whatever the step needs (loops, filters, joins, counts, comparisons, parsing) against a "domain" that exposes the relevant data (repository code, or parsed past-session logs). Only what the program prints returns to the investigator's own context — the primary agent only ever sees the final short answer plus citations.

## Maturity
Experimental. Created mid-November 2026 (about one month old at review time), solo-maintained, 1 star, 6 open issues all self-filed by the sole author — no independent validation yet, but the documentation quality and the specificity of the multi-harness session-parsing claim suggest a real, working tool rather than a hype repo.

## License
MIT. No restriction.

## Alternatives
Claude Code subagents / Code Mode / recursive LLM calls — the project's own docs (`docs/user-guide/code-mode.md`) explicitly compare ask-kit against each. Plain grep/file-read tool calls by the primary agent — the status quo this is trying to reduce.

## Risks / Limitations
- Solo-maintained, very new (~1 month old) — treat as a prototype to trial, not a dependency to commit to.
- No published accuracy benchmark for the "cheap investigator model" approach, only example transcripts in the README.
- Quality will vary with which model is configured as the investigator.

## Recommendation
PROTOTYPE — low-risk, additive MCP server worth trialing directly given the potential context-budget payoff; re-evaluate maturity in a few months given how new it is.

## Change History
### 2026-12-16
Initial discovery and review. Rotation slot 1 (AI agents, MCP, coding productivity). Discovered via GitHub search/repositories.
