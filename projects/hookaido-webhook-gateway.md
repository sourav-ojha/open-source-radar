# Hookaido

## Summary
Self-hosted webhook infrastructure as a single Go binary: receives webhooks at the edge,
queues them durably (SQLite/WAL or PostgreSQL), and delivers them via pull (DMZ-safe),
push, or subprocess exec, with exponential-backoff retries, a dead-letter queue, and
built-in HMAC-SHA256 verification with replay protection and secret rotation.
Caddyfile-style config with hot reload; includes a read/write MCP server and a VS Code
extension for the config format.

## Why I Should Care
The DMZ-safe pull mode (internal services fetch from the edge gateway instead of the
edge gateway reaching inward) is a real, specific answer to "how do I receive webhooks
without opening an inbound firewall rule" that most webhook-receiver tutorials skip,
packaged with the retry/DLQ/signature-verification plumbing that is usually hand-rolled
per integration.

## Problems It Can Remove
- Opening an inbound firewall hole just to receive third-party webhooks.
- Lost events when a downstream service is briefly down (no durable buffering).
- Re-implementing HMAC verification, replay protection, and secret rotation per
  integration.
- Scattered retry/backoff logic across services that each consume webhooks.

## Practical Uses
- Receive GitHub/Stripe/Shopify webhooks behind a firewall without an inbound hole, via
  pull-mode consumption from internal services.
- Durably absorb webhook bursts so a downstream outage doesn't lose events.
- Trigger local deploy scripts or CI jobs from webhook events via the subprocess-exec
  channel type.
- Centralize webhook signature verification instead of re-implementing it per
  integration.

## Product Opportunities
Could be the webhook-ingestion layer bundled into a self-hosted product that needs to
receive third-party callbacks reliably without a managed queue service.

## Agent / Automation Opportunities
Ships a role-gated MCP server for queue diagnostics and config inspection — usable
directly by a coding agent debugging webhook delivery issues.

## Integration
Download a prebuilt binary (no Go required), run the official GHCR Docker image, or
build from source (Go 1.26+). One config file (a "Hookaidofile") controls everything,
with hot reload via `SIGHUP` or `--watch`. Integration effort: Low — single binary or
one `docker run`, Caddy-style config.

## Architecture Notes
Channel types are `inbound` (edge webhooks), `outbound` (API-published queues), and
`internal` (job queues) — one durable queue abstraction covers all three. Pull API is
the DMZ-safe path: internal services fetch rather than the gateway pushing inward. HMAC
outbound signing supports multi-secret rotation windows. Provider-compatible mode exists
for GitHub and Gitea/Forgejo webhook conventions specifically.

## Maturity
Emerging. Created February 2026 (~10 months old), 14 stars, 3 forks, 0 subscribers, 4
open issues. 2-3 real contributors visible (7schmiede, p-i-p) plus dependabot — small
but real team, not a solo-AI-driven-development signature.

## License
Apache-2.0, verified via GitHub API license field. No restrictions on commercial use,
SaaS deployment, or embedding.

## Alternatives
- **Outpost** (hookdeck/outpost, already catalogued, PROTOTYPE 8.7) — built for sending
  outbound webhooks *to customers* at scale (multi-tenant delivery platform); Hookaido
  is built for safely receiving *inbound* webhooks from third parties into a
  DMZ-constrained network — adjacent but different directions of the same problem.
- **hookarmor** (pkdoddamani/hookarmor, surfaced same run, not catalogued) — a narrower
  DLQ/replay gateway scoped specifically to Stripe/Shopify; Hookaido is provider-
  agnostic and adds the DMZ-safe pull mode, hot reload, and a broader security feature
  set.
- ngrok / webhook.site-style tunneling tools (mainstream, assumed known) — fine for
  local dev, not a durable production ingestion layer.

## Risks / Limitations
- Thin adoption signal (14 stars, 3 forks, 0 subscribers) — real but small team, still
  early.
- Go 1.26+ required to build from source; most users will use the prebuilt binary or
  Docker image instead.
- Overlaps conceptually with the already-catalogued Outpost and the un-catalogued
  hookarmor — pick based on whether the need is inbound ingestion (Hookaido) or outbound
  delivery (Outpost).

## Recommendation
USE NOW — low integration cost, permissive license, and a specific, well-executed
answer to DMZ-safe webhook ingestion that most teams currently solve by either opening a
firewall hole or not solving at all. Today's Small but High-Leverage Utility.

## Change History
### 2026-12-10
Discovered via GitHub search during slot 2 (product infrastructure, APIs, backend
components) discovery. Catalogued as USE NOW, 7.1/10.
