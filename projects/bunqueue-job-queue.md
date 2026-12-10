# bunqueue

## Summary
MIT job queue and workflow engine for Bun, with polyglot producer/worker SDKs (Node,
Deno, Python, Go, Rust, Cloudflare Workers). SQLite/WAL by default, PostgreSQL 17-19 for
multi-broker HA, no Redis required. Purpose-built for AI/LLM/GPU workloads: weighted
token-per-minute rate limits, GPU capability-tag routing, overflow tiers, live SSE token
streaming, durable sagas, and a native 79-tool MCP server.

## Why I Should Care
It removes the usual assumption that a Node/Bun job queue needs Redis, which matters for
a self-hosted or early-stage product where standing up another infra piece is pure
overhead. The AI/GPU-specific routing (weighted TPM limits, GPU capability tags) is
purpose-built for exactly the agent/LLM workloads on the primary relevance axis, not a
generic queue with AI features bolted on.

## Problems It Can Remove
- Hand-rolled token-bucket rate limiting across multiple LLM API callers.
- Running Redis solely to back a job queue in a small deployment.
- Ad-hoc GPU-fleet job routing logic (which worker can handle this model/VRAM need).
- Durable multi-step workflow/saga code that must survive a worker crash mid-task.

## Practical Uses
- Queue LLM API calls with weighted TPM limits instead of custom rate-limiter code.
- Route GPU-bound jobs to workers tagged by capability across a small GPU fleet.
- Background job queue for a Node/Bun backend avoiding a Redis dependency.
- Cross-language worker fan-out (Python/Go/Rust workers consuming from one Bun-hosted
  queue) for a polyglot product.
- Durable sagas for AI-agent workflows that must survive a worker crash mid-task.

## Product Opportunities
Backbone queue for a micro-SaaS brokering LLM/GPU capacity to end users; could be
embedded as the job layer inside an internal admin tool or agent-orchestration product
without adding Redis as a dependency.

## Agent / Automation Opportunities
Ships a native MCP server (79 tools) for queue/job inspection and control directly from
a coding agent or orchestrator. SSE token streaming makes it a plausible transport layer
for streaming LLM responses through a durable queue rather than a raw HTTP call.

## Integration
`bun add bunqueue` for embedded in-process use (SQLite file or in-memory), or run the
server via Docker/single-binary installer/`bunx bunqueue start` for any language's
workers to connect over the wire protocol. Multi-broker Postgres HA mode needs a
docker-compose clone of the repo. Integration effort: Low — npm install or one `docker
run` gets a working queue; only the Postgres HA path adds real setup.

## Architecture Notes
Bun/SQLite-WAL is the default broker; Postgres 17-19 is a multi-broker HA option on the
same protocol. Only the server/embedded runtime requires Bun — producers and workers run
from Node.js, Deno, Bun, Cloudflare Workers, Python, Go, and Rust over the wire protocol.
Weighted TPM limits and GPU capability-tag routing are first-class dispatch concepts, not
plugins.

## Maturity
Emerging. Created January 2026 (~10 months old), 602 stars, 19 forks, 2 subscribers, 0
open issues, pushed within the last day at review time. 4 real contributors beyond the
primary author (egeominotti, simontong, mikemikimike, motopods) — not a solo-AI-driven-
development signature. Real but modest external adoption so far.

## License
MIT, verified via GitHub API. No restrictions on commercial use, SaaS deployment, or
embedding.

## Alternatives
- **BullMQ/Bull** (Node/Redis, mainstream) — bunqueue's pitch is removing the Redis
  dependency for small/self-hosted deployments while keeping a similar Queue/Worker API.
- **Sidequest** (already catalogued, Postgres-backed, USE NOW) — a more general-purpose
  durable job queue; bunqueue differentiates on Bun-native embedding, SQLite-first
  zero-infra mode, and AI/GPU-specific routing that Sidequest doesn't offer.
- **workhorse** (stablemates/workhorse, reviewed same run, held to Worth Watching) —
  Postgres-only and transactional-enqueue-focused; bunqueue trades that guarantee for
  broker flexibility and AI-specific routing.

## Risks / Limitations
- Young project — 602 stars but only 2 subscribers and 19 forks, so real external
  adoption is still thin despite the engagement ratio looking organic.
- Bun runtime required for the server/embedded mode; cross-language workers connect over
  the wire protocol and don't need Bun themselves, but the control plane does.
- Multi-broker Postgres HA mode is newer than the SQLite single-broker mode and likely
  has less production mileage.

## Recommendation
USE NOW — low integration cost (npm install or single Docker run), real MIT license, no
Redis requirement, and genuinely AI/GPU-workload-specific features that fit the primary
relevance axis directly.

## Change History
### 2026-12-10
Discovered via GitHub search during slot 2 (product infrastructure, APIs, backend
components) discovery. Catalogued as USE NOW, 8.1/10.
