# Zilla

## Summary
Zilla, from Aklivity, Inc., is a streaming-native, multi-protocol gateway that unifies three normally-separate proxy products into one declarative runtime configured via `zilla.yaml`: an LLM gateway (routing OpenAI/Anthropic/Gemini-shaped requests across providers with fallback), an MCP gateway (one governed tool endpoint over existing MCP servers, HTTP/OpenAPI services, and Kafka), and a Kafka gateway (topics exposed over REST/SSE/WebSocket/gRPC/MQTT).

## Why I Should Care
Routing, identity, access control, protocol mediation, and observability show up as separate concerns in most stacks — one proxy for LLM calls, another for MCP tool access, another for Kafka. Zilla treats them as one protocol-mediation problem in a single stateless runtime, which is a genuinely interesting architectural bet even before deciding whether to adopt it directly.

## Problems It Can Remove
- Hand-building a fallback/routing layer across multiple LLM providers while keeping existing provider SDKs unchanged.
- Writing custom wrapper services to expose Kafka topics, Kafka Connect, or Schema Registry operations as MCP tools.
- Building a separate protocol bridge for each of REST/SSE/WebSocket/gRPC/MQTT access to Kafka.

## Practical Uses
- Route LLM calls across OpenAI/Anthropic/Gemini with automatic fallback for an unreachable provider.
- Present one governed MCP endpoint in front of several existing MCP servers plus HTTP/OpenAPI services, with per-caller authorization over what can be discovered and invoked.
- Expose Kafka topics to browsers, services, and devices over REST/SSE/WebSocket/MQTT, if Kafka is already part of the stack.
- Study a single-runtime approach to the overlapping needs (routing, identity, access control, observability) of LLM, MCP, and event-streaming gateways.

## Product Opportunities
None directly — the license (see below) rules out building a competing hosted offering on top of it, which is the most obvious product angle for a gateway like this.

## Agent / Automation Opportunities
The MCP gateway consolidates multiple tool sources into one endpoint with per-caller authorization and eager/on-demand tool-catalog discovery — directly relevant to managing tool sprawl across several coding-agent integrations, independent of whether the rest of Zilla is adopted.

## Integration
Docker or Helm/Kubernetes, self-hosted, lightweight stateless runtime configured declaratively via `zilla.yaml`. Integration effort: **Medium** — straightforward to run, but the Kafka-gateway dimension assumes Kafka is already (or will be) part of the stack, which is a bigger commitment than a pure LLM/MCP gateway.

## Architecture Notes
Protocol-aware bindings connect clients and backends while routing, security, telemetry, and declarative configuration are managed through one shared runtime rather than as separate standalone proxies — each protocol keeps its own semantics and controls. This is the project's core thesis: that LLM access, MCP tool connectivity, and event streaming are different routes through the same gateway, not three products to deploy and operate independently.

## Maturity
Mature as infrastructure (created 2021-12-07, 5 years of development), with the AI-gateway and MCP-gateway features as comparatively newer additions on top of an established Kafka-gateway codebase. 1,669 stars, 149 forks, 70 subscribers, 440 open issues — a real multi-year community (an active Slack, an Artifact Hub listing), not an inflated-engagement signal.

## License
**Flagged loudly.** GitHub reports the license as NOASSERTION; the actual top-level LICENSE file states the project is under the custom **Aklivity Community License Agreement v1.0** (source-available, not OSI-approved) for most of the codebase, with selected components separately under Apache-2.0. The Community License explicitly forbids using the Software for an "Excluded Purpose" — making available any SaaS/PaaS/IaaS or similar online service that competes with Aklivity's own products or services. Free to self-host and use internally, or inside a commercial product that isn't itself a competing hosted Zilla-as-a-service offering. Do not redistribute or host it as a service without re-reading `LICENSE-AklivityCommunity` carefully.

## Alternatives
maximhq/bifrost (MIT-licensed AI/MCP gateway covering similar LLM-gateway and MCP-gateway ground, without Zilla's Kafka dimension or its source-available license); a hand-rolled LiteLLM-style proxy plus a separate MCP-aggregation tool (more moving parts, but avoids the licensing question entirely); Kong/Apache ShenYu/Zuplo for a pure API gateway if the Kafka/LLM/MCP convergence story isn't needed.

## Risks / Limitations
- Non-OSI source-available license with an explicit SaaS/PaaS/IaaS competing-use carve-out.
- "Zilla Plus" and "Zilla Console" are referenced as separate, presumably commercial, offerings layered on top of the open core — the free/open line needs reading the docs to pin down precisely.
- Kafka-centric design means the AI-gateway/MCP-gateway story, while real, is newer than the project's core Kafka-gateway capabilities.

## Recommendation
STUDY — the unified-gateway architecture and MCP tool-governance angle are worth learning from, but the source-available license (not permissive open source) rules out the most obvious "turn this into a product" use case, so direct adoption should be limited to internal self-hosting.

## Change History
### 2026-12-17
Initial discovery and review. Slot 2 (product infrastructure, APIs, backend components) run.
