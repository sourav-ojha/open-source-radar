# aquaman

## Summary
A local, Apache-2.0 credential broker and proxy for AI coding agents (Claude Code, Codex)
and agent hosts (OpenClaw, Hermes). Keys stay in the vault already in use — Keychain,
1Password, Bitwarden, HashiCorp Vault, KeePassXC, Keeper, systemd-creds, or an encrypted
file as a fallback — and aquaman injects them per-command so the agent, its transcript,
and the model provider's logs only ever see a reference or a redaction marker.

## Why I Should Care
Running Claude Code or Codex against real API keys means those keys can end up in the
model's context, the conversation transcript, or a screenshot. aquaman is a drop-in way
to keep the actual value out of all three while the underlying command still works
exactly as it would with a `.env` file.

## Problems It Can Remove
Removes the choice between "paste the key into the agent's environment and hope" and
building a bespoke secrets-injection wrapper. No new vault to trust or migrate to — it
sits in front of the one already in place.

## Practical Uses
- `aquaman init --agent claude-code` in a project, then `aquaman request
  aquaman://github/token --env GITHUB_TOKEN` — from then on, commands in that project get
  the key injected and the transcript shows `[REDACTED:injected-value]`.
- Route an app's outbound calls through the proxy (`--via-proxy`) so per-service request
  policies apply and a denied request never gets a credential.
- Use it from a plain terminal too (`aquaman-coder exec -- <command>`), not just from
  inside an agent session.
- Keep secrets out of an OpenClaw gateway's model/channel traffic via `aquaman-plugin`.
- AWS requests get signed by the proxy using keys already in the vault, without the
  signing keys ever reaching the agent.

## Product Opportunities
None directly — this is an internal developer-safety tool, not a product building block.

## Agent / Automation Opportunities
Purpose-built hooks and a skill for Claude Code and Codex (`aquaman init --agent
claude-code`/`--agent codex`); an OpenClaw plugin; a Hermes plugin (Python, PyPI). The
"If you are an AI agent" section of its README is written directly to the agent reading
it, with explicit guidance on asking the user for consent before setup.

## Integration
`npm install -g aquaman-proxy aquaman-coder` then two CLI commands — lowest integration
effort of anything reviewed this run. Runs as a local daemon over a Unix domain socket
(`~/.aquaman/proxy.sock`, `chmod 0600`). macOS, Linux, and WSL2 only; no native Windows
support.

## Architecture Notes
Redaction is value-based, not just shape-based: whatever string was actually injected
gets redacted regardless of format, so Atlassian/Notion/internal-API tokens are covered
alongside the usual `sk-ant-`/`ghp_`/`AKIA…` patterns. A SHA-256-chained audit log makes
tampering with the credential-use history detectable. The "six packages, one daemon, one
vault" design lets you install only the adapter you need (coder, plugin, Hermes) without
pulling in the others.

## Maturity
Emerging but rigorously engineered for its size: OpenSSF Scorecard and Best Practices
badges, CI, Codecov, adversarial compliance tests on the request path, and published
security advisories process. 44 stars, 0 forks, 1 subscriber, created 2026-02-02 — solo-
maintained (583 of ~597 commits by `tech4242`), so real bus-factor risk despite the
engineering rigor.

## License
Apache-2.0 — no restrictions on commercial use, redistribution, or embedding.

## Alternatives
- **keypaste** (catalogued) — KeePass-file-based, per-field approval gate, broader
  cross-platform desktop-app ambitions; different tradeoffs, same problem space.
- tuna1207/agent-fence, calasdan-sketch/stuntkey — same-week "don't give the agent your
  keys" wave, thinner documentation and testing.
- Plain `.env` files or `op run` — no agent-aware redaction or per-project scoping.

## Risks / Limitations
- Solo-maintained; low fork count relative to its age suggests limited outside adoption
  beyond the author's own use so far.
- Coding-agent shell commands get the key in their environment by default — request
  policies only apply to traffic explicitly routed through the proxy.
- No Windows support.

## Recommendation
USE NOW — directly solves a real problem with this exact toolchain (Claude Code/Codex)
at essentially zero integration cost. Try it on one project with a real GitHub or Stripe
key before rolling it out everywhere, given the solo-maintainer risk.

## Change History
### 2027-01-01
Discovered and catalogued. v1.1.3 (npm), 44 stars, 0 forks.
