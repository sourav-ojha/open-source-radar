# @nestjs/observe

## Summary
An officially maintained (NestJS org, Kamil Mysliwiec) observability agent for NestJS
applications. It instruments Nest's own request lifecycle directly — controllers,
interceptors, guards, queue consumers, resolvers — rather than wrapping a generic Node.js
agent around the framework, so traces are named in the vocabulary the app is written in
(classes and methods), not just HTTP routes. Covers HTTP, GraphQL, RPC/gRPC microservices,
BullMQ (and BullMQ Pro) consumers, and `@nestjs/schedule` jobs, with distributed tracing,
fingerprinted error grouping, correlated logs, and runtime metrics.

## Why I Should Care
This is the official framework team's own answer to "wire up observability for a NestJS
service" — a week of collector/exporter/instrumentation setup replaced by two environment
variables, with spans named after the actual Nest classes/methods that generic OpenTelemetry
auto-instrumentation cannot see. Directly relevant to the NestJS part of the stack. The
catch, and the reason this isn't a clean USE NOW, is the license: it is not open source in the
usual sense.

## Problems It Can Remove
- Manually wiring an OpenTelemetry collector, exporter pipeline, and framework-level
  instrumentation for a new NestJS service.
- Generic Node.js APM agents that can see HTTP routes but not which Nest class/method/
  interceptor actually spent the time.
- Hand-correlating logs to the request that produced them.

## Practical Uses
- Drop into an existing NestJS service to get request/job/RPC tracing, error fingerprinting,
  and correlated logs with `ObserveModule.forRoot({ serviceId, ... })` plus two env vars.
- Run it alongside an existing OpenTelemetry Node SDK setup (`openTelemetry: true`) so Nest-
  specific spans nest into the same trace as a polyglot service mesh already instrumented with
  OTel.
- Export spans via OTLP to a self-run backend (Jaeger, Tempo, or any OTel-compatible vendor)
  to avoid depending on the hosted dashboard for anything beyond initial evaluation.

## Product Opportunities
None directly for this project's own product lines — this is instrumentation for operating
NestJS services, not a component to embed in one.

## Agent / Automation Opportunities
Fingerprinted error grouping with the source frame and producing trace attached is a plausible
feed for an on-call or triage agent; no MCP or agent-specific interface is documented.

## Integration
Low effort for the basic path (`npm install @nestjs/observe`, `ObserveModule.forRoot()`,
two env vars) — but the default path reports to NestJS Observe's hosted collector
(observe.nestjs.com), not a self-run backend. Self-hosting the actual storage/dashboard is not
an option under the license (see below); the supported way to avoid the hosted dependency is
the `otlp` export option, forwarding spans to a self-run OpenTelemetry backend instead.

## Architecture Notes
Telemetry is compressed and sent from a detached worker thread so a slow or unreachable
collector never blocks a request; the agent is on from startup (so an instance's first
requests are traced) and keeps running through collector outages, pausing (with a log line)
only while credentials are refused or its worker is down. BullMQ jobs and microservice
messages (TCP/Redis on `@nestjs/microservices`, NATS, Kafka, RabbitMQ, MQTT 5, gRPC) carry W3C
trace context across service boundaries, including into services instrumented with plain
OpenTelemetry rather than this agent.

## Maturity
Early but official: created August 2026, 47 stars, 29 forks, 18 contributors, actively
released (v0.3.32, 2026-12-22). Backed by the NestJS org itself (confirmed: `nestjs` org, 5,238
followers, owner of the 77k-star `nestjs/nest` core framework) — not a third-party or
namesquatted package.

## License
**Not OSI-approved open source**, despite being published MIT-licensed through v0.3.20 — all
versions after 0.3.20 are under a custom "NestJS Observe Agent License." That license
explicitly prohibits (a) sending telemetry the agent collects to any backend other than the
NestJS Observe hosted service (observe.nestjs.com) or a proxy forwarding to it, and (b) using
the software to build, test, or operate a collector/backend that substitutes for that hosted
service. The license carves out one explicit exception: exporting telemetry through a
documented export option the software ships — OTLP export is named specifically — does not
violate the restriction, so forwarding spans to your own Jaeger/Tempo/OTel backend via the
`otlp` option is permitted. GitHub's license detector reports `NOASSERTION`, consistent with
this not matching a standard SPDX license. **This is a real commercial restriction, not a
technicality**: you cannot fork this to build a self-hosted alternative to NestJS Observe, and
by default telemetry goes to a third-party-operated SaaS collector.

## Alternatives
- A generic OpenTelemetry Node SDK with manual Nest instrumentation — fully self-hostable,
  but loses class/method-level span naming and requires the setup this agent replaces.
- Headroom, Monoscope, DataCat (already catalogued self-hosted observability platforms) — none
  are NestJS-lifecycle-aware the way this is, but none carry a hosted-service-only license
  either.
- Sentry, Datadog Node APM (assumed known commercial SaaS) — similar hosted-first model,
  without the Nest-native span naming.

## Risks / Limitations
- Default operation sends application telemetry to a third-party-operated hosted service; this
  needs an explicit decision (use the hosted free tier, up to 300k events/month, or configure
  OTLP export to a self-run backend from day one) rather than assuming it behaves like a
  normal open-source dependency.
- Early-stage as a standalone product (created August 2026) despite the parent framework's
  maturity — track its own release cadence and issue tracker separately from NestJS core.
- The free tier's 300k-events/month ceiling and pricing beyond it were not independently
  verified beyond the README's own claim.

## Recommendation
PROTOTYPE, with the licensing caveat applied deliberately: evaluate it with `otlp` export
configured to a self-run backend from the start, to capture the Nest-native span-naming
benefit without creating a dependency on the hosted SaaS or its pricing.

## Change History
### 2026-12-25
Discovered during slot-3 (developer utilities, debugging, testing) research. GitHub API
verified official `nestjs` org ownership, 47★/29 forks/18 contributors, created 2026-08-21,
latest release v0.3.32 (2026-12-22). License confirmed via repository LICENSE/NOTICE files: a
custom "NestJS Observe Agent License" (not MIT past v0.3.20, not OSI-approved), with telemetry
restricted to the hosted service except via documented export options (OTLP named explicitly).
