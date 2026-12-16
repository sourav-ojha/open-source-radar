# SMG (Shepherd Model Gateway)

## Summary
SMG is an engine-agnostic, Rust-native LLM inference gateway. It centralizes worker lifecycle management and load-balances traffic across self-hosted serving engines (vLLM, SGLang, TensorRT-LLM, TokenSpeed, MLX) and cloud providers (OpenAI, Anthropic, Gemini, xAI, Bedrock, Azure OpenAI) behind one OpenAI/Anthropic-compatible endpoint, with KV-cache-aware radix-tree routing, gRPC prefill/decode disaggregation, chat-history storage, multi-tenant auth, and native MCP tool execution.

## Why I Should Care
Any time self-hosting an open model (Ollama, a small vLLM box, an Apple-Silicon MLX endpoint) becomes worth it instead of just paying for API tokens, this is the layer that turns a single GPU-serving process into something production-grade — load balancing, cache-aware routing so repeated prefixes don't get recomputed, observability, and one stable endpoint for everything downstream.

## Problems It Can Remove
- Hand-rolled load balancing across more than one self-hosted inference worker.
- Re-computing the same prompt prefix on every request because requests land on a random worker instead of the one holding that prefix's KV cache.
- A one-off script gluing together calls to several cloud providers and self-hosted engines with different request/response shapes.
- Building tool-call approval/audit logging from scratch for an MCP-capable agent talking to a self-hosted model.

## Practical Uses
- Front a self-hosted Ollama/vLLM deployment with a stable OpenAI-compatible endpoint.
- Load-balance across a small pool of GPU workers with cache-aware routing instead of round-robin.
- Give agent tooling one endpoint spanning both cloud providers and self-hosted engines.
- Use the built-in MCP tool-execution layer as a single chokepoint for approval and audit logging.
- Study the cache-aware radix-tree routing and prefill/decode disaggregation design even without adopting the binary.

## Product Opportunities
- Could anchor a self-hosted "bring your own GPU" inference tier for a product currently only reselling OpenAI/Anthropic tokens.
- The chat-history storage and multi-tenant auth are a usable starting point for a white-labelled LLM-gateway feature inside an existing SaaS.

## Agent / Automation Opportunities
Native MCP tool execution (stdio, SSE, streamable HTTP) with approval policies and audit logging means an agent's tool calls can be routed, approved, and logged centrally regardless of which model/engine is serving the request.

## Integration
- **Installed locally**: `cargo install smg` or `pip install smg` (version 1.16.0 confirmed directly on PyPI).
- **Docker**: `lightseekorg/smg` image.
- **Self-hostable**: yes, single binary with no required external dependencies for basic use.
- **Kubernetes**: Helm chart (`oci://ghcr.io/smg-project/charts/smg`) with native pod-watcher service discovery.
- **Integration effort: Medium** — trivial to point at one worker; getting real value out of cache-aware routing, mesh HA, and multi-engine routing requires an actual multi-worker GPU fleet to tune against.

## Architecture Notes
- Cache-aware routing tracks each worker's KV-cache state in radix trees to reuse prefixes across engines, with load modeling accounting for queued token work and KV pressure.
- Native gRPC streaming pipeline with prefill/decode disaggregation (plus a separate encode stage for vision) and data-parallel-aware routing.
- "Symphony" parser (as of v1.16.0, replacing two older parser crates) detects model output format and reads reasoning + tool calls together across DeepSeek, Qwen, Kimi, GLM, Llama, Mistral, Command, and Nemotron.
- High availability via a gossip-based mesh (SWIM) with CRDT-replicated state for multi-node deployments.
- WASM plugins for custom request/response middleware; pluggable chat-history storage (PostgreSQL, Oracle, Redis, or in-memory).

## Maturity
Mature for its age: created November 2025 under the "lightseek" org, with a real multi-contributor team (6+ contributors with four-figure commit counts, confirmed via the GitHub contributors API — not a solo-AI-agent-driven repo), a steady release cadence (v1.16.0 shipped 2026-12-14), and a technical write-up on the official PyTorch engineering blog. 781 stars / 251 forks but only 2 subscribers — community size is still small relative to the engineering surface area.

## License
Apache-2.0. No restrictions on commercial use, self-hosting, or embedding.

## Alternatives
Bifrost (maximhq/bifrost, already catalogued) — closed-model API aggregation and MCP/agent gateway focus rather than GPU-serving-engine routing. LiteLLM — broad provider coverage in Python, no native KV-cache-aware radix routing. A serving engine's own built-in router (e.g. vLLM's) — single-engine only. NVIDIA Triton / KServe — heavier, Kubernetes-native MLOps platforms, not a drop-in gateway.

## Risks / Limitations
- Primary value only materializes when actually self-hosting inference engines; for pure cloud-API use the edge over a simpler gateway like Bifrost is smaller.
- Young as a named project despite the PyTorch blog endorsement — verify production behavior before trusting it with real traffic.
- Small subscriber count (2) relative to star/fork count — treat as moderately validated, not battle-tested at scale by this radar's standards.

## Recommendation
PROTOTYPE — worth trialing against a self-hosted Ollama or small vLLM deployment if/when that becomes relevant; not immediately actionable for a pure cloud-API workflow.

## Change History
### 2026-12-16
Initial discovery and review. Rotation slot 1 (AI agents, MCP, coding productivity). Discovered via GitHub search/repositories; version confirmed against PyPI rather than the GitHub-rendered release page.
