# oh-my-pi

## Summary
A coding agent with the IDE wired in: a TypeScript/Rust/Bun fork of Pi (badlogic/pi-mono) built by
Stencil Labs, with 60+ model providers, 31 built-in tools, and native LSP (14 ops) + DAP (28 ops)
integration in an ~80k-line Rust core.

## Why I Should Care
Genuine LSP+DAP integration inside a coding-agent loop (not just shell + grep) is still rare; 4,800
forks against 103 subscribers signals real organic adoption — forking takes more effort than
starring, so this isn't the inflated-star pattern seen elsewhere in this catalog.

## Problems It Can Remove
Wiring 60+ model providers plus a working LSP/DAP bridge into an agent loop is a multi-month
undertaking; this ships it as a one-line install with an active Discord and CI behind it.

## Practical Uses
- Day-to-day coding-agent terminal replacing/complementing Claude Code, with native
  LSP-backed go-to-definition/diagnostics and DAP-backed debugging the agent can drive directly
- Multi-provider agent runtime when a single model vendor's CLI (e.g. Claude Code locked to
  Anthropic) is too narrow for a given task
- Reference implementation for how to wire LSP/DAP directly into an agent loop, worth studying
  even without switching daily drivers

## Product Opportunities
- Its LSP/DAP-integration pattern is directly reusable if ever building an internal
  agent-assisted debugging tool

## Agent / Automation Opportunities
Itself an agent harness — 60+ providers and 31 tools out of the box, scriptable via its CLI/skills
surface.

## Integration
Deployment: CLI (curl/brew/npm/nix installer), self-hosted, local install
Interfaces: CLI, library
Integration effort: **Low**

## Architecture Notes
~80k lines of Rust core with a TypeScript surface running on Bun; LSP and DAP are wired as
first-class agent tools (14 and 28 ops respectively) rather than bolted on via shell commands.

## Maturity
Mature by adoption (40,814 stars, 4,800 forks, 103 subscribers, 1,363 open issues), though young by
calendar age (created 2025-12-31) and using a non-standard version scheme (v19.4.9) rather than
semver — worth confirming stability expectations before relying on it exclusively.

## License
MIT — fully permissive, no restriction on commercial or SaaS use.

## Alternatives
- Claude Code (assumed already known)
- upstream Pi (badlogic/pi-mono, the project this forks — its GitHub API entry now returns a
  "Moved Permanently" redirect)
- Codex CLI

## Risks / Limitations
- Non-standard versioning; confirm release stability expectations before depending on it daily
- Forked from an actively-developed upstream — divergence risk if the fork and upstream pull apart
  on features

## Recommendation
**USE NOW** (score 8.2/10) — mature by adoption, MIT, low-effort install, genuinely differentiated
LSP/DAP integration.

## Change History
### 2026-12-09
First discovered and reviewed. GitHub API verified: MIT, 40,814 stars, 4,800 forks, 103
subscribers, 1,363 open issues, created 2025-12-31, pushed 2026-12-09, not archived.
