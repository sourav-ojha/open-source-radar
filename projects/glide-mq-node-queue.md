# glide-mq

## Summary
glide-mq is a Node.js message/job queue built on Valkey/Redis Streams, using Rust NAPI
bindings (via the official AWS-maintained valkey-glide client) instead of a pure-JS
protocol parser. It completes a job and fetches the next one in a single server-side
Valkey Function call (1 RTT per job), ships DAG/flow workflows, cron scheduling,
rate limiting, and dedup like BullMQ — plus a set of "AI-native" primitives (cost
tracking, token streaming, suspend/resume for human-in-the-loop, model fallback chains,
TPM/budget caps) built into the core API rather than bolted on.

## Why I Should Care
This is a BullMQ-shaped queue for the same MERN/Node stack, with two concrete
differentiators backed by evidence rather than marketing copy: a published benchmark
against "the leading alternative" (methodology and repro script included) showing
9-38% higher throughput at realistic concurrency on AWS ElastiCache, and first-class
primitives for the exact LLM-pipeline bookkeeping (cost/token tracking, fallback,
budget caps, pause-for-approval) that would otherwise be hand-rolled on top of BullMQ
job data for any AI-agent-driven background work.

## Problems It Can Remove
- Hand-rolled cost/token accounting layered on top of a generic job's `data`/`returnvalue`
  fields for LLM background jobs.
- Custom suspend/resume plumbing for "pause a job until a human approves" flows.
- A second queue library or Kafka-style broker just to get DAG/flow (fan-in/fan-out)
  semantics across steps.
- The JS Redis protocol-parsing overhead that pure-JS queue clients pay on every command.

## Practical Uses
- Drop-in BullMQ-style background jobs (email, image processing, webhooks) on an
  existing Redis/Valkey instance.
- LLM inference queues with per-job cost/token reporting rolled up via
  `queue.getUsageSummary()`, instead of writing that aggregation by hand.
- Human-in-the-loop agent workflows: `job.suspend()` pauses mid-processor for approval,
  `queue.signal()` resumes it with the human's input.
- Multi-provider LLM calls with an ordered `fallbacks` array handling provider/model
  failover automatically on retry.
- Cross-language workers via the built-in HTTP proxy, for a non-Node service that needs
  to enqueue into the same queue.

## Product Opportunities
The AI-native primitives (budget caps, TPM limiting, usage summaries) are close to a
reusable billing/metering building block for any product that resells LLM calls to
end users — pairs naturally with a usage-based pricing layer.

## Agent / Automation Opportunities
Built for agent orchestration directly: token streaming (`job.stream()`), suspend/resume
for approval gates, and fallback chains are primitives an agent-driven backend would
otherwise need bespoke code for. Framework plugins exist for Hono, Fastify, NestJS,
Hapi, and Express.

## Integration
`npm install glide-mq`. Requires Node.js 20+ (or Bun/Deno via Node compat) and a
Valkey 7.0+/Redis 7.0+ server — no new infrastructure if Redis is already in use.
In-memory `TestQueue`/`TestWorker` for tests with zero Valkey dependency. A
`ServerlessPool`/lightweight `Producer` targets Lambda/Edge. Integration effort: **Low**.

## Architecture Notes
Persists the queue logic as a Valkey Function library (`FUNCTION LOAD`), so
completing a job and claiming the next one happens in one `FCALL` round trip rather
than the multiple round trips (or a per-call `EVAL`) a typical Lua-script-based queue
client needs. Keys are hash-tagged per queue (`glide:{queueName}:*`) so cluster mode
needs zero extra configuration — all of a queue's keys route to the same slot.

## Maturity
Emerging. Created 2026-02-14, 98 stars, 2 real contributors (455/205 commits) plus
Copilot/dependabot, Apache-2.0, CI and Codecov wired up. npm package confirmed live at
v0.20.0 (published 2026-10-24); GitHub activity continues past that into December
(docs/companion packages), so treat the exact current npm version as the source of
truth over GitHub's commit recency. A companion `@glidemq/hono` middleware package
(16 stars) and a small ecosystem (`@glidemq/dashboard`, `@glidemq/fastify`,
`@glidemq/nestjs`, `@glidemq/hapi`, `@glidemq/speedkey`) exist around it.

## License
Apache-2.0. No commercial-use restrictions.

## Alternatives
BullMQ (the incumbent, catalog assumes it's already known), pg-boss/Sidequest
(already catalogued, Redis-free Postgres/MongoDB-backed queue — different tradeoff:
no new infra vs. glide-mq's performance/AI-primitives focus on an existing Redis).
glide-mq's distinction from BullMQ specifically is the Rust-NAPI client plus the
built-in AI-orchestration primitives; from Sidequest it's "already have Redis, want
more throughput and LLM bookkeeping" vs. "don't want to run Redis at all."

## Risks / Limitations
- Small contributor base (2 people) for a queue library other production code would
  come to depend on — bus-factor risk.
- At-least-once delivery only; processors must be idempotent (explicitly documented,
  not hidden).
- Requires a server-side runtime (Node/Bun/Deno); no browser support, not relevant here
  but worth noting if scope ever changes.
- Benchmark is self-published by the author against an unnamed "leading alternative" —
  directionally useful but not independently reproduced here.

## Recommendation
PROTOTYPE — the architecture and AI-native primitives are a genuine fit for an
LLM-pipeline background-job use case on a stack that already runs Redis/Valkey; worth
trying on one real queue (e.g. an email or LLM-inference job) before depending on it
for anything production-critical, given the small contributor base.

## Change History
### 2026-12-24
Initial discovery and review. Slot 2 (product infrastructure, APIs, backend components) run.
