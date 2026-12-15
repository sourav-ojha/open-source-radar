# ygo

## Summary
Pure-Go implementation of Yjs, the CRDT framework for real-time collaborative editing,
binary-compatible with the JavaScript Yjs and Rust yrs reference implementations (byte-
for-byte on both V1 and V2 wire formats, verified by a cross-language conformance suite
and differential fuzzer in CI). Ships a Hocuspocus-compatible WebSocket server with
Redis-backed horizontal clustering, versioned persistence (including a CGo-free SQLite
store), and native iOS/Android embedding via gomobile.

## Why I Should Care
Most Yjs backend tooling assumes a Node.js server. ygo makes the same CRDT protocol
usable from a Go backend — a better fit for AWS Lambda/ECS Go services than embedding
Node — and, uniquely, lets the same library run natively inside an iOS/Android app
without a JS engine, which matters if a mobile client ever needs offline-capable
collaborative editing.

## Problems It Can Remove
- Running a separate Node.js/Hocuspocus service just to host Yjs collaboration when the
  rest of the backend is not Node.
- Embedding a JS runtime in a mobile app to get collaborative editing on-device.
- Hand-building a clustered, horizontally-scaled Yjs backend — ygo ships the Redis
  cluster relay and versioned persistence already.

## Practical Uses
- Stand up a real-time collaborative-editing backend (shared text, rich text, maps,
  arrays) without running a Node.js/Hocuspocus server.
- Add collaborative editing to a mobile app directly on-device without a JS runtime.
- Horizontally scale a Yjs-based collaboration backend via the Redis cluster relay.
- Drop-in WebSocket server for an existing Yjs-based frontend (e.g. Tiptap, BlockNote)
  that wants a Go-based backend instead of Node.

## Product Opportunities
Collaboration backend for any product feature needing shared documents/whiteboards/
forms, deployed as a single Go binary alongside existing infra; could back a note-
taking, document-editing, or admin-panel collaborative-editing feature without adopting
a Node-based collaboration stack.

## Agent / Automation Opportunities
Not agent-specific, but a durable, horizontally-scaled CRDT store is a reasonable
substrate for multi-agent shared-state coordination — agents editing a shared plan or
document concurrently.

## Integration
`go get github.com/reearth/ygo` as a library, or run the turnkey `ygo-server` binary for
a Hocuspocus-compatible WebSocket endpoint any Yjs frontend can connect to. Mobile
embedding via `gomobile bind`. Integration effort: Medium — straightforward if the
backend is already Go; requires Go familiarity otherwise (Sourav's stack lists Go as "a
little").

## Architecture Notes
The CRDT core has no transport dependency; WebSocket/HTTP bindings are addons. The
cluster relay offers two delivery tiers — Redis pub/sub (at-most-once, default) or Redis
Streams (at-least-once within a retention window, with trimmed-past-window gaps surfaced
as a counted `Gaps` metric rather than silent divergence). The offline-first client
(`provider/client`) is a `*crdt.Doc` readable/editable before any network connection,
with edits made while disconnected carried by the next sync handshake rather than a
separate offline-op queue.

## Maturity
Emerging. Created April 2025 (~1.8 years), 76 stars, 25 forks, 4 subscribers, 78 open
issues. Backed by Re:Earth, an established open-source geospatial-CMS org — 10 distinct
contributors visible, not a solo account. Healthy fork:star ratio for a CRDT library of
this size.

## License
MIT, verified via GitHub API license field. No restrictions on commercial use or
embedding.

## Alternatives
- **Hocuspocus** (ueberdosis/hocuspocus, mainstream Node/Yjs backend) — the reference JS
  implementation; ygo targets the same protocol but removes the Node/V8 runtime
  dependency and adds native mobile embedding.
- **yrs** (Rust Yjs port, mainstream) — ygo is wire-compatible with yrs and interops
  with it directly; choose yrs if the rest of the stack is already Rust, ygo if it's Go.
- Y-Sweet / Liveblocks-style hosted CRDT backends (not evaluated this run) — ygo is the
  self-hosted, no-SaaS-fee alternative at the cost of operating it yourself.
- **Deln0r/ygo** (same name, unrelated org, discovered 2026-12-15) — a second independent
  pure-Go Yjs port, also claiming byte-for-byte V1/V2 compatibility with yjs@13.6.33,
  checked by 307 cross-language fixtures, plus its own `yserve` WebSocket server with
  SQLite persistence. More aggressively versioned (v1.72.0 after ~7 months, effectively
  solo-maintained: 597 of ~603 commits by one author, 94 stars/13 forks/2 subscribers) —
  a rapid solo-release cadence that is itself a caution flag seen elsewhere in this
  catalog. re:Earth's ygo remains the better bet on community/org backing; Deln0r's is
  worth a second look only if its specific conformance-testing claims matter more than
  maintainer diversity.

## Risks / Limitations
- Relatively young for its claims (created April 2025), 76 stars/4 subscribers — real
  but modest adoption; 78 open issues against that size is worth checking before
  depending on it for a production collaboration feature.
- Requires comfort with Go for anything beyond running the prebuilt `ygo-server` binary.
- Redis-backed cluster relay introduces an extra moving part if horizontal scaling is
  actually needed; single-instance use avoids this.

## Recommendation
PROTOTYPE — genuinely rare capability (production-grade pure-Go Yjs with verified
binary compatibility and mobile bindings) worth testing against a real collaborative-
editing feature before depending on it, given the modest external adoption so far.

## Change History
### 2026-12-10
Discovered via GitHub search during slot 2 (product infrastructure, APIs, backend
components) discovery. Catalogued as PROTOTYPE, 7.2/10.

### 2026-12-15
Noted a competing independent implementation, Deln0r/ygo, during slot 7 discovery (see
Alternatives). No change to score or status — re:Earth's ygo remains the more
organically-maintained option; routine version bumps (v1.59.1→v1.62.1) since last
review are not meaningful per §10.
