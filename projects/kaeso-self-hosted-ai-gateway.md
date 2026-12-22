# Kaeso

## Summary
Self-hosted, open-source AI gateway (Rust) that sits in front of 51 model providers (OpenAI, Anthropic, Gemini, ElevenLabs, local vLLM/Ollama/LM Studio/llama.cpp) behind one OpenAI-compatible API, with routing, budgets, guardrails, request logging, SSO/SCIM, an MCP portal, and a versioned-prompt eval system. Runs on PostgreSQL + ClickHouse + Valkey.

## Why I Should Care
He already juggles multiple model providers across projects; a self-hosted gateway removes per-project API-key sprawl, gives a single place to set hard budgets per project/key, and turns every app's existing OpenAI/Anthropic SDK call into a provider-agnostic one by changing only `base_url`. The published benchmark (5,660 req/s on two cores, 1.4ms added latency at p99) against LiteLLM and Portkey is a concrete reason to prefer it over hand-rolling a routing layer.

## Problems It Can Remove
Hand-written provider-fallback/retry logic; scattered per-app API keys and no central spend visibility; building a bespoke MCP-server directory for Claude/ChatGPT; adopting a paid gateway (Portkey, Helicone) just to get budgets and logging.

## Practical Uses
- Front every side project's LLM calls through one gateway with per-project hard budgets.
- Use the MCP portal to expose self-hosted MCP servers to claude.ai/ChatGPT without per-client wiring.
- Route to Claude Haiku/local llama.cpp by alias and fail over automatically if a provider is down or rate-limited.
- Deploy via the provided AWS CloudFormation quick-start directly onto existing AWS infra.
- Use request logs and guardrails (secret/PII masking) as a lightweight audit trail for client-facing agent work.

## Product Opportunities
Could underpin a multi-tenant AI feature in a product (per-customer budgets/keys via the gateway) without building billing-aware LLM proxying from scratch.

## Agent / Automation Opportunities
Native MCP portal; OpenAI-compatible endpoint any agent framework already speaks; evals feature versions prompts/datasets for regression-testing agent prompts over time.

## Integration
One-line install script (Docker-based) or platform deploy buttons for Render, DigitalOcean, AWS CloudFormation, Azure, Google Cloud Shell, Kubernetes, Railway, Fly.io, Coolify, Dokploy, CapRover. Stack is PostgreSQL + ClickHouse + Valkey, all bundled by the installer.
Integration effort: **Low** — one install command gets a running gateway; swapping an app's `base_url` is a one-line change per app.

## Architecture Notes
Format-translation layer normalizes each of the 51 providers' request/response shapes to one internal representation, with a separately published, keyless "Kaeso Provider & Model Registry" (KPMR) for prices/limits/model metadata — a cleaner separation than bundling pricing data inside the gateway binary itself.

## Maturity
Emerging. Created 2026-10-16 (just over 2 months old), 103 stars, 8 forks, 1 subscriber, v0.10.5 (rapid iteration — multiple releases per week). Primarily solo-maintained (one author with 1,600+ commits) with a small number of real external contributors and issue filers (e.g. a ClickHouse migration bug reported by an outside user). Open-source bots (Dependabot, Devin) also contribute, consistent with heavy AI-assisted development — common today, not treated as a red flag on its own.

## License
MIT, confirmed via GitHub API and repo LICENSE file. No commercial-use restriction.

## Alternatives
LiteLLM (Python, slower per its own published benchmark), Portkey (hosted/commercial), Bifrost (comparable performance, narrower provider list), hand-rolled provider-abstraction code.

## Risks / Limitations
- Solo-maintained with very rapid version churn (v0.10.x within weeks) — verify stability before trusting it with production budgets.
- Benchmarks are self-published by the maintainer; not independently reproduced here.
- Open issues (5) are all filed by the maintainer or a single external reporter — community size is still small.

## Recommendation
PROTOTYPE — stand it up against one existing project's LLM calls (swap `base_url`, set a hard budget) before trusting it for anything spend-critical.

## Change History
### 2026-12-22
First discovered and reviewed. Rotation slot 7 (experimental projects and hidden gems), surfaced via GitHub search/repositories.
