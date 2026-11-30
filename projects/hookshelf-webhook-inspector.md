# hookshelf

## Summary
Self-hosted webhook receiver, inspector, and relay. Verifies provider signatures
(Stripe, GitHub, Shopify, Slack, Standard Webhooks, Paddle, Twilio, Telegram), stores
every delivery byte-exact in SQLite, forwards with jittered retries and a dead-letter
state, and streams captures live to a build-free dashboard over SSE.

## Why I Should Care
Removes both the SaaS-trust problem (webhook.site/smee.io hold your payloads) and the
correctness traps in rolling this yourself: byte-exact storage so replay doesn't break
signature verification, lease-based retry claiming instead of a status flag that can
strand in-flight work, and full-jitter backoff instead of naive fixed intervals.

## Problems It Can Remove
Trusting a third party with webhook payloads during integration debugging; re-deriving
retry/backoff/dedup/shutdown semantics for webhook relaying from scratch; losing the
exact bytes a provider sent because the app's own logs only show what the code did with
the request, not what arrived.

## Practical Uses
- Debug a failing Stripe/GitHub/Shopify webhook signature check locally with the exact
  bytes that arrived, instead of trusting a provider's partial delivery-log dashboard
- Replace webhook.site/smee.io for local development against real provider webhooks
  without handing payloads to a third party
- Keep an audit trail of what a provider actually sent during a client integration,
  since the raw body is preserved byte-exact rather than re-serialized
- Relay a provider's webhook to a local dev server with automatic retries, backoff, and
  deduplication already handled

## Product Opportunities
Could be embedded as the inbound-webhook ingestion/audit layer inside a billing or
notifications building block in a commercial product, given the byte-exact
signature-safe storage model.

## Agent / Automation Opportunities
None documented natively; the REST API (create endpoint, list/replay deliveries) is
simple enough to wrap as agent tools if an agent needs to inspect or replay a webhook
delivery.

## Integration
`docker compose up`, binds to 127.0.0.1 by default. Also runs directly via `npm install`
(Node/TypeScript, built on Hono + better-sqlite3). Low effort — one command to try it,
though production exposure needs your own reverse-proxy auth since it ships with none.

## Architecture Notes
The inbound body is read as bytes and stored as bytes, never parsed/re-serialized —
because a signature covers the exact bytes on the wire and a JSON round-trip isn't
byte-identical, which would quietly break replay. Forwarding happens from a separate
polling loop rather than the inbound request handler, so a slow destination can't turn
into duplicate deliveries via provider-side retries. A worker "claims" due deliveries by
pushing `next_attempt_at` forward rather than setting a `claimed` status — so a crashed
worker's claim simply expires instead of stranding the row forever. Retries use full
jitter (uniform over `[0, backoff]`) rather than a narrow band, to avoid synchronized
retry storms against a struggling destination.

## Maturity
Experimental. 0 stars, 0 forks, built in a 3-day burst (16 commits, August 2026) with no
activity since — essentially zero independent validation outside the author. 210 unit
tests + 22 end-to-end tests against a real spawned process, ~97% line coverage; the e2e
suite specifically targets the real HTTP layer, real sockets, and real shutdown signals
the unit suite's fake clock/transport can't reach — an unusually disciplined test split
for a 0-star repo.

## License
MIT — confirmed via repository LICENSE file. No restrictions on commercial or internal
use.

## Alternatives
webhook.site (hosted, third-party holds payloads), smee.io (hosted relay only, no
inspector), Svix and Hookdeck (paid SaaS webhook infrastructure). hookshelf's
distinction is self-hosted + byte-exact signature-safe storage + no third party in the
loop.

## Risks / Limitations
- 0 stars/forks and no activity since its initial 3-day build — unvalidated by anyone
  outside the author
- No authentication by default; exposing it beyond localhost requires fronting it with
  your own reverse-proxy auth
- Depends on a same-author sibling library (`webhook-kit`) for signature verification —
  verify that dependency independently before relying on it for a provider not yet
  tested

## Recommendation
PROTOTYPE — low-risk to try immediately for personal/team webhook debugging; not yet
something with enough track record to call USE NOW.

## Change History
### 2026-11-30
Initial discovery and review. Today's Small but High-Leverage Utility pick.
