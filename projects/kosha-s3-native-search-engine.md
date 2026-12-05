# Kosha

## Summary
Rust search engine (BM25, kNN, hybrid reciprocal-rank-fusion) behind an
Elasticsearch-shaped HTTP API, built by DecoverAI so that S3 holds the only durable copy
of every segment and local NVMe is a read-through cache. A query node is disposable:
losing one means warming another cache, not a cluster-recovery operation. Apache-2.0.

## Why I Should Care
A legitimate small team publishing honest benchmarks that admit their own product is
currently about 2x slower (p50) than Elasticsearch/OpenSearch on a warmed, fully-merged
10M-document index is a stronger signal than a typical "Nx faster" launch post. The
architecture — split compute from storage so an idle tenant costs object-storage bytes
instead of a hot shard's heap and disk — is the right lever for multi-tenant search
workloads with uneven load, even though this implementation isn't there yet on raw speed.

## Problems It Can Remove
Nothing yet, in production — it's not a drop-in Elasticsearch replacement today given the
measured latency gap. What it removes conceptually is the "every tenant, even idle ones,
occupies heap and disk on a hot node" cost structure of a fused compute+storage search
cluster.

## Practical Uses
- Reference implementation for anyone building a disposable-compute search tier instead
  of a stateful cluster.
- Worth a prototype for a multi-tenant SaaS where most tenants' search indices sit idle
  most of the time, specifically to measure the real latency/cost trade-off against
  OpenSearch for that workload shape.

## Product Opportunities
None directly surfaced for Sourav's current stack — no indication he runs Elasticsearch/
OpenSearch at a scale where this would matter today. Worth revisiting if a product grows a
genuine multi-tenant search cost problem.

## Agent / Automation Opportunities
None specific to agents; it's an HTTP search service with SDKs (Python, TypeScript, Go,
Rust), not an agent-facing tool.

## Integration
Docker image (`decoverai/kosha`) for a quick look; `deploy/selfhost` for a durable
self-hosted stack with generated credentials; Kubernetes manifests for both single-tenant
(`k8s/base`) and multi-tenant (`k8s/saas`) deployment. Medium integration effort: it's a
new stateful service with its own S3/MinIO dependency and upgrade-order constraints
(`docs/reference/auth.md`), not a drop-in library.

## Architecture Notes
Segment files in S3 are the only copy that has to survive; each process keeps a
read-through NVMe cache in front of that. The published 10M-document MS MARCO BM25
benchmark (same hardware, same client, 30 minutes per phase, 0 errors) shows Kosha at
13.8ms/23.7ms/36.3ms (p50/p90/p99) against Elasticsearch 9.5.7 at 6.4ms/9.8ms/13.3ms —
roughly 2x behind on a warmed, fully-merged index. The README is explicit that this gap is
"the gap we're closing," not hidden behind a favorable benchmark configuration.

## Maturity
Experimental. v0.6.3, created 2026-07-19. Real small team (ravi-decoverai, decover-admin,
aditya-decover, kashish780, plus a Devin AI pair-programming bot with 402 contributions) —
not a solo-engagement-farm pattern. 79 open issues, but mostly self-filed by the core team
as their own backlog tracker, not external bug pressure.

## License
Apache-2.0. No restrictions. A managed "Kosha Cloud" exists alongside the self-hosted
server, but the self-hosted server itself is not feature-gated per the README.

## Alternatives
- **Elasticsearch / OpenSearch** — 2x faster today per Kosha's own benchmark, but fused
  compute+storage means an idle tenant still costs a hot shard.
- **Turbopuffer** — hosted-only S3-backed search; not self-hostable, so not directly
  comparable for a self-hosting-biased radar.
- **LanceDB / Lance** — compared directly in Kosha's README; faster when ids stay in
  memory, but Kosha's benchmark models a true S3-cold warm-cache scenario Lance's
  comparison doesn't.

## Risks / Limitations
- ~2x slower (p50) than Elasticsearch/OpenSearch on the one published apples-to-apples
  benchmark — not a performance win today.
- No full Elasticsearch Query DSL: `script_score`, `query_string`, nested documents are
  rejected outright by the Python client, not silently dropped.
- No gRPC despite a published proto; HTTP/JSON only.
- Still early (v0.6.3); vector-search has no cross-engine comparison yet.

## Recommendation
STUDY — the architecture is worth understanding even without adopting it; revisit for
direct use only if a real multi-tenant, uneven-load search cost problem shows up, and only
after Kosha closes more of its own documented latency gap.

## Change History
### 2026-12-05
Initial discovery and review. GitHub API verified: Apache-2.0, 449 stars, 17 forks, 79
open issues, created 2026-07-19, pushed 2026-12-05, not archived. Contributors checked to
rule out an inflated-engagement pattern: a real small team (5+ humans plus an AI
pair-programming bot), not a solo author.
