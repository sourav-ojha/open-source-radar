# GetStream Agents

## Summary
A Go backend (with SDKs for Python/Go/Node/Ruby/PHP/.NET/Rust and client SDKs for
Swift/Kotlin/React/Flutter/React Native) for building text, voice, and video AI agents in a day,
from GetStream — the established Stream Chat/Video API company. Agents are defined as a folder of
YAML/Markdown (agent.yaml, routing.yaml, instructions.md, guardrail.md, skills/, knowledge/) with
guardrails, RAG knowledge, routing, connectors, sandboxes, skills, and telephony wired in by
default.

## Why I Should Care
Bundles the parts of voice/video AI agents that are tedious and easy to get wrong (edge audio
forwarding, telephony, routing, guardrails) from a vendor with a decade of chat/video-infra track
record, not a weekend project.

## Problems It Can Remove
Low-latency audio forwarding and multi-provider voice/video plumbing is a specialized,
time-consuming build; this gives a working path in a day per its own framing, instead of
hand-wiring Twilio/WebRTC plus a model API.

## Practical Uses
- Bootstrapping a text/voice/video AI assistant feature for a product without hand-wiring
  telephony, routing, and guardrails separately
- A Node/React-reachable voice-agent backend if a product ever needs "call and talk to an AI"
  rather than just chat
- Studying its folder-based agent-definition convention (agent.yaml/routing.yaml/guardrail.md) as
  a pattern for a simpler internal agent-config format

## Product Opportunities
Directly usable as the backend for a voice/video AI-assistant add-on to an existing SaaS product
(e.g. an MSSP portal's AI intake call handler).

## Agent / Automation Opportunities
Ships its own SKILL.md (getstream.io/SKILL.md) so Claude/Cursor/Lovable can scaffold a Stream
Agents integration directly.

## Integration
Deployment: Go backend (self-hosted or GetStream-hosted), SDKs across 7 server languages, client
SDKs for 5 platforms
Interfaces: REST/SDK, CLI (`getstream agents init`/`test`), folder-based agent config
Integration effort: **Medium** — quickstart is simple, but full capability likely still touches
GetStream's hosted chat/video infra for some pieces even when "self-hosting."

## Architecture Notes
Recently rewritten from Python to Go ("Using Python for Agents no longer makes sense" per its own
README) for concurrency/performance; edge acceleration offloads audio forwarding from the agent
backend, similar in spirit to OpenAI's own voice-agent latency approach.

## Maturity
Emerging — pre-1.0 (v0.9.0), 8,236 stars, 709 forks, 48 subscribers, 114 open issues, created
2025-08-11. Backed by an established company (GetStream), which offsets some of the usual
pre-1.0 risk.

## License
Apache-2.0 — permissive core. Full chat/voice/video infrastructure still generally runs through a
GetStream account even when self-hosting the agent logic; it explicitly supports self-hosting the
open-source Go stack and open-weight models, or using the hosted free tier — confirm the exact
self-host boundary and costs before committing a client-facing feature to it.

## Alternatives
- Rolling telephony/voice manually with Twilio + a model API
- LiveKit Agents (not evaluated this run)
- Vapi / Bland (commercial, not open-source)

## Risks / Limitations
- Pre-1.0 and recently rewritten from Python to Go — API surface may still shift
- Likely still leans on GetStream's hosted chat/video infra for some pieces even when
  "self-hosting"; verify costs and limits before committing a client-facing feature to it

## Recommendation
**PROTOTYPE** (score 7.4/10) — worth a trial for a voice/video agent feature, not yet a safe
default given the pre-1.0 status and the Python→Go rewrite.

## Change History
### 2026-12-09
First discovered and reviewed. GitHub API verified: Apache-2.0, 8,236 stars, 709 forks, 48
subscribers, 114 open issues, created 2025-08-11, pushed 2026-12-09, not archived.
