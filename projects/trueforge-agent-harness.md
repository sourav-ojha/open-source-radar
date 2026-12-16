# TrueForge

## Summary
TrueForge, from TrueFoundry (an established MLOps/AI-infra company), is an open-source "agent harness" — the runtime layer that turns an LLM into a working agent. It runs the full agent execution loop (model calls, MCP tools, skills, sandboxing, approvals, context management, session state) and exposes it three ways: a bundled chat UI, an HTTP API with a TypeScript SDK, and an embeddable UI SDK. It scales from a single local SQLite process to a Postgres/Redis/Helm-deployed hosted mode.

## Why I Should Care
Shipping an "AI assistant" feature inside a product usually means re-building the same scaffolding first: streaming, session persistence, tool-call approval, sandboxed execution, context management. TrueForge packages that scaffolding as both a standalone platform and an embeddable SDK, which lines up directly with the micro-SaaS axis — it shortens the path from "idea for an AI feature" to "shipped".

## Problems It Can Remove
- Building session persistence, streaming, and tool-approval flows from scratch before an agent feature can ship.
- Hand-rolling a sandboxed code/file execution tool for an agent (ships with Daytona integration out of the box).
- Building a chat UI for an internal or customer-facing AI assistant.
- Building context-engineering plumbing (subagents, deferred tool loading, Code Mode, large-result offloading, compaction) from first principles.

## Practical Uses
- Stand up an internal agent assistant (models + MCP tools + skills + sandbox, catalog-configured) without building the harness plumbing.
- Embed the UI SDK directly into an existing React/Next.js product to ship an in-app AI assistant.
- Use the sandbox-as-tool feature to let an agent safely run and test code as part of a workflow.
- Run scheduled, unattended agent jobs via the built-in Schedules feature.
- Prototype an "agent product" in local mode, then graduate to hosted mode (Postgres/Redis/Helm) for real users.

## Product Opportunities
The embeddable chat UI SDK + HTTP API + TypeScript SDK combination is close to a ready-made "add an AI assistant to your product" building block. Could become the agent-runtime layer behind a client-facing assistant feature in one of Sourav's own products instead of hand-building session/tool/approval plumbing.

## Agent / Automation Opportunities
This is itself agent-runtime infrastructure: MCP client with remote-server support (header auth or OAuth, in-chat authorization), skills as git-backed `SKILL.md` instruction packs loaded on demand, and subagents/Code Mode for context engineering.

## Integration
- **Local mode**: `npx @truefoundry/trueforge@latest` — one process, SQLite. Explicitly documented as personal/trial use only, not for anything beyond localhost (no login by default).
- **Hosted mode**: Docker Compose, Kubernetes (Helm), or Railway — Postgres + Redis, for teams/multi-replica/production.
- **Embeddable**: `@truefoundry/trueforge-ui` for in-app UI, `@truefoundry/trueforge-sdk` for the TypeScript client.
- **Integration effort: Low** for a local prototype; **Medium** for a real hosted deployment with proper auth.

## Architecture Notes
Agent execution loop with pluggable model/MCP-server/skill/sandbox catalogs (shipped as customizable YAML). Context engineering features (subagents, deferred tool loading, Code Mode, large-result offloading, compaction) are first-class rather than bolted on. Published benchmark compares cost/accuracy against Claude Managed Agents and deepagents on the same tasks/tools/model, with the benchmark code open in `benchmark/`.

## Maturity
Emerging: created July 2026 (~5 months old), but with real traction (6,967 stars / 618 forks / 22 subscribers — a healthy, organic-looking ratio) and backing from TrueFoundry, a real company with a founder-email contact and a public vulnerability-disclosure program. npm packages (`@truefoundry/trueforge`, `-sdk`, `-ui`, `-core`) are independently versioned via changesets; `-ui` is at v0.189.0 (npm-confirmed).

## License
MIT. No restriction on commercial use, self-hosting, or embedding the UI SDK inside a paid product.

## Alternatives
Archestra (already catalogued, PROTOTYPE 7.7) — closer to an LLM/MCP gateway + registry + enterprise SSO platform than a per-product embeddable agent harness, and AGPL-3.0/Enterprise dual-licensed where TrueForge is plain MIT. LightAgent (already catalogued, PROTOTYPE 7.8) — durable-execution/job-subagent runtime, no bundled chat UI or embeddable UI SDK. Building directly on the Claude Agent SDK or OpenAI's Agents SDK — lower-level, no bundled UI/sandboxing/hosted-mode story. deepagents — named directly in TrueForge's own published benchmark as the comparison point.

## Risks / Limitations
- Young (~5 months old) — the hosted-mode production path is less battle-tested than the local-mode quickstart.
- Local mode has no login by default and is explicitly not meant for anything beyond localhost.
- Benchmarks are vendor-published, though the methodology and code are open rather than a bare marketing claim.
- Backed by a commercial company — core is MIT today, worth watching for any future dual-licensing of new features.

## Recommendation
PROTOTYPE — worth trialing for an actual "embed an AI assistant" product feature; the embeddable UI SDK angle is the most differentiated and immediately useful part.

## Change History
### 2026-12-16
Initial discovery and review. Rotation slot 1 (AI agents, MCP, coding productivity). Discovered via GitHub search/repositories; version confirmed against the npm registry for `@truefoundry/trueforge-ui`.
