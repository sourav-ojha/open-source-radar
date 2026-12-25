# Rigel

## Summary
A native (Rust, GPU-rendered via `gpui`, no Electron) desktop app and CLI for end-to-end
backend testing: one test can call an API, check the row it wrote in Postgres/MySQL/SQL
Server/SQLite/MongoDB/Redis/DynamoDB, and wait for the event it published on Kafka/RabbitMQ/
NATS/MQTT/cloud queues — across HTTP, GraphQL, gRPC, WebSocket, SSE, and Socket.IO. Git-native
(a TOML file per request, diffable in PRs), Postman-collection-compatible, and ships an MCP
server so an AI assistant can write and run tests directly, with write-call confirmation and
secret masking as safety rails.

## Why I Should Care
This is a Postman/Insomnia-class tool but git-native and built for the actual MERN-plus-infra
shape of testing: checking that an API call produced the right database row *and* published
the right event, in one test, instead of stitching together a Postman collection, a separate
DB assertion script, and a Kafka consumer to watch. The MCP server with write-confirmation and
secret-masking is a genuinely careful design for letting an agent run tests against a real
backend.

## Problems It Can Remove
- Hand-written integration-test scripts that call an API, then poll a database or message
  broker to confirm the side effect.
- A Postman/Newman setup for API checks that can't also verify the database write or the
  published event in the same run.
- Giving an AI assistant raw API/DB credentials to let it test a backend change — Rigel's MCP
  layer applies auth itself and asks before data-changing calls.

## Practical Uses
- One test per endpoint that posts, checks the HTTP response, confirms the DB row, and waits
  for the Kafka/webhook event — for an Express/NestJS API backed by Postgres or MongoDB plus a
  queue.
- Importing an existing Postman collection to get git-diffable TOML tests instead of a JSON
  blob, for code review on test changes.
- Pointing `rigel mcp` at a coding agent so it can write and run its own regression test for a
  bug fix, with production DB connections forced read-only and secrets masked in its output.
- Contract testing against an OpenAPI spec, with `rigel run` producing JUnit/JSON reports for
  CI.

## Product Opportunities
Not a product-building block directly — this is testing infrastructure for building/
validating products, most useful wired into CI for whatever backend is being shipped.

## Agent / Automation Opportunities
`rigel mcp` is the primary agent interface: an agent can build and run a cross-service test
(API → DB → Kafka) through it, with a live "Agent Activity" panel in the desktop app showing
what the agent did, `verify_change` for re-checking after a fix, and an audited governance
layer (`RIGEL-AUDIT-*` tokens) distinguishing agent-denied calls.

## Integration
Low-Medium effort: single-binary install (`curl | sh` or a Windows PowerShell one-liner),
signed multi-platform release binaries (macOS/Linux/Windows, including ARM) with a CycloneDX
SBOM attached to releases. No server component to run — tests execute from the desktop app or
`rigel run` in CI against whatever API/DB/broker endpoints you point it at.

## Architecture Notes
Database connections are read-only by default and production connections stay read-only
regardless of config — a deliberate guardrail rather than an opt-in. Secrets marked
`secret = true` never land in project files or git; they're held in an OS-keychain-backed
encrypted per-project vault (DPAPI on Windows, a 0600 key file on Linux without a keychain) and
masked in reports, the GUI, and agent output. Postman compatibility runs most `pm.*` scripts
against the same object Rigel's own API uses, including `pm.sendRequest` and `require('lodash')`.

## Maturity
Release candidate, early-stage: created December 2, 2026 (about 3 weeks old at review), v1.0.0
-rc.1 is the latest tagged release, 23 stars, 0 forks, 0 subscribers, 2 contributors per GitHub
metadata but effectively solo-maintained — every sampled issue and almost every commit is from
the single primary author. This is the catalog's recurring "solo development" pattern, but
here it's paired with evidence of real substance rather than inflated engagement: signed
multi-platform release binaries, an SBOM, a claimed 4,200+ test suite, and CI badges, with no
disproportionate star-to-substance ratio (visibility is simply still low, not manipulated).

## License
Apache-2.0. No commercial-use restrictions.

## Alternatives
- Postman/Insomnia (assumed known) — no native git-diffable file format, no first-class
  database/broker assertions in the same test, closed-source core.
- Hoppscotch, Bruno — API-focused, git-native, but without Rigel's built-in DB/Kafka/broker
  wait-for-event assertions or MCP layer.
- Hand-rolled integration test scripts — the status quo this replaces.

## Risks / Limitations
- Single real maintainer and ~3 weeks of history — treat as an early bet, not a dependency to
  build CI around yet.
- "Status: release candidate" — the README explicitly says only fixes land before 1.0; some
  rough edges in Postman-script compatibility are documented as known gaps.
- Perf claims ("native GPU UI, no Electron") are from a single self-reported 2026-12-03
  benchmark run under heavy load, not independently re-measured.

## Recommendation
PROTOTYPE, with caution given the solo-maintainer/early-stage profile — worth trying on one
non-critical service's integration tests (especially anything already mixing API + DB + queue
assertions) before relying on it for anything CI-gating.

## Change History
### 2026-12-25
Discovered during slot-3 (developer utilities, debugging, testing) research. GitHub API
verified: 23★/0 forks/0 subscribers, created 2026-12-02, latest release v1.0.0-rc.1
(2026-12-19) with signed binaries for 5 platforms plus an SBOM, Apache-2.0.
