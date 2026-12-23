# devvm

## Summary
A CLI that creates one isolated VM per project (Lima/QEMU-backed on macOS and Linux), auto-detecting the
project's toolchain and letting a human or a coding agent run commands inside it at the same path as the
host — so an agent with broad shell/file permissions never touches the real machine.

## Why I Should Care
Agent-safety by VM isolation is a more defensible boundary than relying on an agent's own permission
prompts, and is directly relevant given how much of an AI-agent workflow already runs with elevated
local permissions (`bypassPermissions`-style autonomy in Claude Code/Codex).

## Problems It Can Remove
Manual per-project `venv`/`nvm`/`rbenv` juggling; the risk of letting a coding agent run arbitrary shell
commands directly on a real development machine.

## Practical Uses
- Run Claude Code/Codex with broad autonomy inside a disposable VM instead of directly on the host.
- Give every project its own clean, reproducible toolchain without polluting the host machine.
- Throwaway environment for testing a risky dependency upgrade or an unfamiliar client codebase.

## Product Opportunities
None directly — this is internal tooling/infrastructure, not a product building block.

## Agent / Automation Opportunities
Directly addresses "how do I let an agent run shell commands without risking my actual machine" — a
problem that comes up constantly with autonomous coding agents running with elevated permissions.

## Integration
Homebrew install on macOS (`brew install devvmhq/tap/devvm`, requires Lima), or an install script on
Linux/macOS. Requires Lima 2.2+ and virtualization access (KVM/HVF). `cd` into a project and run `devvm`;
it detects the toolchain and offers to build a matching VM. Medium effort — not zero-dependency, and VM
overhead adds latency versus a plain container.

## Architecture Notes
Releases are signed with a minisign key, and the install script itself can be verified against that key
before running — a notable supply-chain-security detail for a tool whose whole purpose is sandboxing
untrusted/agent-driven commands.

## Maturity
Emerging. Created 2026-11-06 (about 6 weeks old), v0.2.1, 936 stars, 45 forks, 3 subscribers, 9 open
issues. Issue tracker shows diverse real external reporters (a WSL/VS Code Remote-SSH issue, a
tmp-space build issue, a 404 bug, a proxy-timeout fix) plus automated vulnerability/dependency bots and
at least one external feature contribution (Kiro CLI support) — not a solo-self-filed-issue pattern.
Author (`w3cj`) is a known developer-educator (Coding Garden).

## License
MIT. No restrictions.

## Alternatives
Docker/devcontainers give namespace-level isolation, not full VM isolation, so they don't sandbox
kernel-level or VM-escape-relevant risk the same way. GitHub Codespaces/cloud devboxes are hosted with
ongoing cost and aren't local-first.

## Risks / Limitations
macOS 13+ or Linux only (arm64/x86_64) — no native Windows support. Requires Lima and virtualization
access, so it's not a zero-dependency install. Six weeks old with a still-small community.

## Recommendation
PROTOTYPE — trial it for one coding-agent session that would otherwise run with broad host permissions,
before deciding whether the VM overhead is worth it versus a devcontainer-based approach.

## Change History
### 2026-12-23
First reviewed and catalogued.
