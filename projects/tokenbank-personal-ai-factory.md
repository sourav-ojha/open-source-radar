# Token Bank

## Summary
Token Bank is a local-first gateway that unifies the models and coding-agent harnesses installed across a person's own devices (laptop, workstation, server) behind one API and key, with direct P2P device connection and relay fallback (no Tailscale setup required). It also layers an opt-in "Agent Plaza" marketplace on top, where a user can publish their own agent for others to hire (paid in credits) to run tasks on that user's device, or hire someone else's.

## Why I Should Care
Most LLM-gateway projects stop at unifying provider APIs. This one additionally tries to unify an individual's own heterogeneous compute — a laptop's local model, a workstation's GPU, a server-side custom agent — behind one key, which is a less-crowded problem than yet another OpenAI-compatible router. The marketplace layer is also a legible early example of an "agent economy" product shape, independent of whether this specific implementation is adopted.

## Problems It Can Remove
- Separate configs/keys per machine when several personal devices each run a different model or agent.
- Manually setting up Tailscale or similar just to reach a home/office machine's model from elsewhere.

## Practical Uses
- Give a dashboard or script one stable endpoint across several personal devices instead of per-machine configs.
- Study the device-pairing and NAT-traversal-with-relay-fallback design as a pattern for a "reach my own homelab from anywhere" feature.
- Study the "Agent Plaza" hire-an-agent marketplace as a product-shape idea.

## Product Opportunities
The "hire an agent for a task, paid in credits, from a marketplace listing" pattern is a genuinely interesting micro-SaaS shape worth noting even without adopting this project — a narrower, trust-scoped version (e.g. an internal team agent marketplace) could be a real product.

## Agent / Automation Opportunities
Acts as a gateway in front of installed coding-agent harnesses (Cursor, Claude Code, Codex CLI, Gemini CLI) across devices, with one-click onboarding and no agent-side changes required.

## Integration
- Desktop app (macOS `.dmg`, Windows `.exe`, auto-update) runs the local gateway process.
- Direct P2P connection attempted first between paired devices, relay used only when needed.
- **Self-hostable** for the client/gateway itself; the Agent Plaza marketplace and relay service are hosted dependencies on wink.run, not self-hostable end-to-end today.
- **Integration effort: Medium** — install is simple, but the multi-device pairing and marketplace trust model need real evaluation before relying on it.

## Architecture Notes
Gateway exposes `/v1/agent/responses` and `/v1/agent/harnesses` endpoints; a task targets a `harness_id` and runs on the device actually hosting that agent. Device pairing requires signing in with the same account and approving each device. The marketplace ("Agent Plaza") lets a published agent run tasks for other users' credits on the publishing user's own device.

## Maturity
Emerging. Created May 2026, 111 stars / 19 forks / 2 subscribers — modest but plausible organic traction, not an inflated-engagement signature. Built with heavy AI-agent assistance: the contributors list shows "claude" (373 contributions) and "cursoragent" (154 contributions) alongside human maintainers — not unusual in 2026, but worth factoring into confidence about code-review rigor given the trust model involved.

## License
Apache-2.0 for the client/gateway. The Agent Plaza marketplace and relay service are a hosted third-party dependency (wink.run), not purely self-hostable.

## Alternatives
Tailscale/WireGuard plus a hand-built gateway for the cross-device-unification half. Hardcount or another already-catalogued AI-billing engine for the credits/billing half, if building a narrower internal version of the marketplace idea.

## Risks / Limitations
- Running arbitrary tasks from strangers on your own hardware via the Agent Plaza marketplace is a meaningfully different trust model than a normal gateway — no independent security review found.
- Consumer-product framing (desktop app, mobile app, YouTube demo) rather than dev-tool-first design — less directly reusable as infrastructure than a plain gateway.
- Marketplace/relay service is a hosted dependency, not something that can be fully self-hosted today.

## Recommendation
STUDY — the cross-device-unification and agent-marketplace architecture ideas are worth understanding even without adopting the implementation; the trust model is too unproven for direct use yet.

## Change History
### 2026-12-16
Initial discovery and review. Rotation slot 1 (AI agents, MCP, coding productivity). Discovered via GitHub search/repositories.
