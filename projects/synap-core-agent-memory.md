# Synap Core (maximem_synap_core)

## Summary
Self-hosted, open-source memory server for AI agents. Instead of storing and re-searching raw text chunks, it extracts facts, preferences, events, and episodes from conversations, resolves who/what they refer to, tracks time, and replaces facts it later learns are no longer true. One `docker compose up`; speaks the same API as the paid Synap Cloud service, so moving between self-hosted and managed is a base-URL change.

## Why I Should Care
Agent memory is already a crowded catalog niche here (mex, Hippo, CortexDB, MuninnDB, deja-vu, mcp-memory-service). Synap Core's differentiator is that it publishes a reproducible benchmark number for the self-hosted build specifically (83.6% on LongMemEval) against its own cloud sibling (95.6%, with every answer published) on the same answer model and judge — most memory tools in this space assert quality rather than measure it against an external benchmark with a documented gap disclosed.

## Problems It Can Remove
Building entity resolution, temporal fact-tracking, and contradiction handling (user said X, later said not-X) on top of a plain vector-search memory layer; re-implementing a memory API separately for every agent framework in use.

## Practical Uses
- Give a personal coding-agent or automation setup memory that survives across sessions without re-explaining context each time.
- Back a customer-facing assistant with memory that forgets outdated preferences instead of retrieving stale ones alongside current ones.
- Prototype with the self-hosted version, then switch to Synap Cloud for a production customer-facing deployment without changing SDK code.

## Product Opportunities
Memory-as-a-feature for any agent-facing micro-SaaS product — the open eval harness (`memory_and_context_eval_harness`) is also a reusable pattern for benchmarking memory quality in a product rather than taking a vendor's claim at face value.

## Agent / Automation Opportunities
Ships SDK integrations for 23 agent frameworks (LangChain, LangGraph, LlamaIndex, CrewAI, AutoGen, Haystack, Google ADK, OpenAI Agents SDK, Semantic Kernel, Pydantic AI, Agno, LiveKit Agents, Pipecat, Claude Agent, Mastra, Vercel AI SDK, NVIDIA NeMo, Microsoft Agent Framework, Strands Agents, CAMEL-AI, Smolagents, Deepagents, and more) — broader out-of-the-box framework coverage than most self-hosted memory tools already in this catalog.

## Integration
Deployment: Docker Compose (self-hosted), Apache-2.0.
Interfaces: REST API (same shape as Synap Cloud), Python and JS SDKs.
Integration effort: **Medium** — first start downloads ~2.3 GB of models (embedding models from Hugging Face, a spaCy model from GitHub, each checksum-verified) and needs ~8 GB free disk plus 6 GB of Docker memory; later starts are fast.

## Architecture Notes
Pipeline is extraction → entity resolution → temporal reasoning → vector + graph retrieval behind one typed API, rather than a single vector-search pass. No telemetry by default: the README lists exactly four outbound calls (model provider, one-time model downloads, optional Synap Cloud, optional Jev), which is an unusually explicit disclosure for a self-hosted AI tool.

## Maturity
Experimental. Created 2026-11-03 (~1 month old at review), v0.1.0 (released 2026-11-19), 22 stars, 10 forks, 8 contributors, 25 open issues, 57 commits in the last 30 days. Very young — the published benchmark gap versus its own cloud version (83.6% vs 95.6%) is itself evidence the self-hosted build is not yet at feature/quality parity.

## License
Apache-2.0 (verified via GitHub API). No commercial-use restrictions.

## Alternatives
Already-catalogued self-hosted agent-memory tools: mex, Hippo (hippo-memory), CortexDB, MuninnDB, deja-vu, mcp-memory-service. This niche is saturated; Synap Core's case for a seventh entry rests specifically on its published, disclosed-gap benchmark and its unusually wide framework-SDK coverage, not on a fundamentally different memory model.

## Risks / Limitations
- One month old — treat every specific capability claim as unverified until tried hands-on.
- Self-hosted build is explicitly 12 points behind its own cloud sibling on the one benchmark it publishes; the gap's cause (model size, missing features) isn't documented.
- Crowded niche — do not add a memory tool to a stack that already uses one of the catalog's existing options without a concrete reason tied to this one's specific strengths.

## Recommendation
PROTOTYPE, with the explicit caveat that this niche is already well-covered in the catalog — worth a side-by-side trial against an already-catalogued memory tool specifically to see whether the entity-resolution/temporal-reasoning claims hold up in practice, not a default first pick.

## Change History
### 2026-12-01
First discovered and reviewed. Rotation slot 7 (experimental projects and hidden gems), surfaced via GitHub search for "agent memory" repos sorted by recent update.
