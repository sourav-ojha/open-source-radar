# AgentSafe

## Summary
An Apache-2.0, open-core runtime from Decionis that sits in front of an AI agent's tool
calls and API writes. For each write it gets a decision — allow, escalate to a person, or
block — from a signed policy it can evaluate entirely locally (a WASM policy kernel, no
account needed), and chains every outcome into a signed, verifiable Decision Dossier.

## Why I Should Care
Giving an agent a valid API credential doesn't mean every call it makes is one I'd have
approved. AgentSafe puts an explicit, auditable decision point between "the agent has a
key" and "the action actually happens," with human-in-the-loop escalation for anything a
policy doesn't clearly allow or refuse.

## Problems It Can Remove
Replaces ad hoc "trust the agent" patterns or bespoke shell-command allowlists with a
real policy kernel: signed rules, shadow mode to test before enforcing, and a tamper-
evident audit trail instead of hoping nothing destructive slipped through.

## Practical Uses
- Front a coding agent's MCP server so `DROP TABLE`/`terraform destroy` are refused by
  policy, a scoped `DELETE` waits for approval, and routine reads/writes go through.
- Run in shadow mode first to see what a policy would have blocked before enforcing it.
- Wrap one consequential tool (e.g. `refundOrder`) in Vercel AI SDK/LangChain with
  `governTool()` so only an explicitly allowed call reaches the real API.
- Gate infrastructure agents (kubectl/terraform) or support agents (tickets/email/Slack)
  behind scenario-specific presets.

## Product Opportunities
The signed Decision Dossier and its compliance-evidence mapping are directly reusable as
an MSSP/PTaaS deliverable for clients adopting coding or support agents — a concrete
checklist item or resold review service.

## Agent / Automation Opportunities
Native MCP proxy mode (stands in front of any existing MCP server with no changes to the
server itself); an HTTP gateway for non-MCP agent frameworks; a TypeScript library for
in-process tool governance.

## Integration
`npx -y @decionis/agentsafe@1 test` runs a zero-setup boundary test. Real adoption is
`policy init --preset coding`, `policy sign`, then running `agentsafe mcp` in shadow mode
in front of an existing MCP server before switching to enforcement. Also installable via
Homebrew, `.deb`/`.rpm` with a hardened systemd unit, Docker, or Helm. No account or
network calls required for the open-source path.

## Architecture Notes
Policy decisions are made by a WASM-compiled policy kernel the runtime can run entirely
in-process against a locally signed policy bundle (JWS + JWKS) — the same core that
Decionis's hosted service uses for organization-wide policy when that's wanted instead.
The "trusted executor" pattern and `probe-containment` command (checks that the agent's
writes can't bypass the boundary) are worth studying even without adopting the product.

## Maturity
Emerging. Created August 2026 (~5 months old), 651 stars, 75 forks, 4 subscribers, 23 open
issues. Most commits come from an automated `decionis[bot]` account tied to the
maintainer's own release tooling, with `ocularminds` as the main human contributor — still
effectively single-org. OpenSSF Scorecard and Best Practices badges, SBOM/build
provenance, signed release tags, and a Zenodo DOI for releases are real maturity signals
for a project this young.

## License
Apache-2.0 for the open-source runtime, library, and MCP proxy — no restrictions on
commercial use, redistribution, or embedding. Decionis (hosted policy authoring,
approvals by passkey/Slack/Teams/Webex, compliance evidence packs, SSO) is the paid
add-on; the open-core split is documented in `OPEN-CORE.md`.

## Alternatives
- **Prismor** (catalogued) — broader security scanning (prompt injection, supply-chain/
  IOC, secrets cloaking) vs. AgentSafe's narrower allow/escalate/block authorization focus.
- Preloop, Destructive Command Guard, duncatzat/vigils, halofyai/halofy (all catalogued) —
  same agent-governance space, narrower feature sets.

## Risks / Limitations
- Sits in the critical path of every governed tool call — a bad policy can block
  legitimate work, not just risky actions; start in shadow mode.
- The project's own threat model names "recovery and release authority rests with one
  person" as an accepted risk.
- Still single-org despite healthy fork count; limited external contributor base so far.

## Recommendation
PROTOTYPE — worth testing in shadow mode in front of one real MCP server (coding-agent or
infrastructure preset) to see how the policy/approval flow feels before trusting
enforcement on anything that matters.

## Change History
### 2027-01-01
Discovered and catalogued. v1.10.1, 651 stars, 75 forks.
