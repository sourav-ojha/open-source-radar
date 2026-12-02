# Ratel

## Summary
Self-hosted platform for AI agents: your agent sends OTLP traces plus its tool/skill
catalog, and Ratel's console shows what the agent gets wrong, what people ask it for, and
which catalog/description changes would make it find and finish more tasks. Runs as one
app + one Postgres database — a durable job queue lives inside Postgres, with no separate
worker or scheduler to run — and ships an MCP server plus TypeScript/Python SDKs.

## Why I Should Care
Gives a ready-made "what does my agent get wrong" dashboard for any MCP-tool-based
product, without building trace analysis, self-correction detection, or tool-catalog
search-quality tooling from scratch. Self-hosts on plain Postgres, which fits existing
Postgres experience, and deploys with one Docker Compose command.

## Problems It Can Remove
Removes the need to build a custom agent-trace dashboard, a tool-catalog search-quality
test harness, or an intent-clustering view of what users actually ask an agent for.

## Practical Uses
- Wire an agent's OTLP traces into Ratel to see failed tool calls, retries, and
  self-corrections without writing a traces UI.
- Use the Catalog page's "Test a search" to debug why an agent picks the wrong tool when
  building MCP tools for a product.
- Self-host on a single VM with Docker Compose + Postgres — no Kafka/ClickHouse/extra
  worker infra needed.
- Connect an agent to Ratel over MCP so it can query its own past failures as part of a
  self-correcting loop.
- Back up the whole system with a plain `pg_dump`.

## Product Opportunities
The intent-clustering and catalog-search-quality measurement approach is a reusable
pattern worth studying for improving any internal tool/skill catalog built for an MSSP
agent product.

## Agent / Automation Opportunities
MCP server at `/api/mcp` (bearer-token authenticated per project) exposes up to 40 tools
(49 with experimental features on) for an agent to query its own trace/catalog history.
TypeScript and Python SDKs cover direct instrumentation.

## Integration
One-command installer (`curl ... install.sh | sh`) handles Docker/Compose/RAM/disk
checks, pulls the release image, and starts the stack. `deploy.sh` can additionally stand
up a VM on AWS/GCP/Azure/DigitalOcean/Hetzner via OpenTofu/Terraform. Manual path is
`git clone && docker compose up -d --wait`. Needs Docker Compose 2.24+, ~5GB disk, 4GB+
RAM. Integration effort: **Low**.

## Architecture Notes
Two containers share one image: `web` serves the console/API and only queues background
work; `worker` drains the Postgres-backed queue every minute (analysis, sweeps, model
calls) so a slow job never blocks a request. Model keys are optional — with none set,
readings that need a model report themselves as skipped rather than failing. The
`ratel-ai-core` engine lives in a separate `ratel-ai/ratel-sdk` repo under Apache-2.0
(explicit patent grant for embedders); the platform app, SDKs and telemetry helpers are
MIT.

## Maturity
Emerging. Created November 2025 (~1 year old at review). 582 stars / 36 forks / 2
subscribers / 34 open issues. Experimental features (Tasks, Ship, session replay,
improvement-loop MCP tools) are explicitly off by default and not yet proven.

## License
Apache-2.0 (ratel-ai-core engine, now in ratel-ai/ratel-sdk) + MIT (platform application,
SDKs, telemetry helpers, examples) — both permissive and commercial-friendly. An `ee/`
directory manifests Enterprise modules (open-core signal); check scope before relying on
anything under it.

## Alternatives
Langfuse / LangSmith / Helicone (mainstream LLM observability, assumed known — more
generic LLM-call tracing, not agent-specific tool/catalog health). AgentSight (already
catalogued, eBPF-based, no-SDK process observability) is complementary rather than
competing: AgentSight watches the process, Ratel watches the traces the agent/SDK sends
it.

## Risks / Limitations
Young project (~1 year old) for a "before you ship" QA gate. Experimental features are
unproven and off by default. `ee/` Enterprise-modules directory signals a possible
open-core trajectory to watch. The console has no login by default — must sit behind an
authenticated proxy before exposing it on a network.

## Recommendation
PROTOTYPE — worth standing up against a real MCP-tool-using agent to see whether the
agent-health/self-correction signals and catalog search-quality tooling are actually
useful before relying on it for anything production-facing.

## Change History
### 2026-12-02
Initial discovery and review. v0.11.0 at review time.
