# safe-anything

## Summary
A single Rust binary (`cargo install safe-anything` / `npx safe-anything`) that scans a codebase for
injection/XSS/SSRF/weak-crypto bugs across 10 languages, leaked secrets and risky `.env` patterns,
vulnerable dependencies via OSV.dev across 15 lockfile formats, risky Docker/Compose/Kubernetes/
Terraform/GitHub Actions config, and — distinctively — the AI agent setup itself: MCP server configs,
Claude Code/Codex/Cursor/Gemini/OpenCode hooks and skills, unpinned MCP servers, `bypassPermissions`,
and tokens leaked into `.mcp.json`.

## Why I Should Care
Runs zero-config as a pre-commit or CI check and exits non-zero on high/critical findings. The
agent-setup scanning is the real differentiator: it checks the exact files (`.mcp.json`, Claude Code
hooks/skills) that a Claude Code / Cursor / Codex setup routinely carries, and that conventional SAST
tools never look at.

## Problems It Can Remove
Ad hoc manual review of `.env` files and AI agent config before a commit; a missing automated check for
the specific new class of risk introduced by giving coding agents shell/file access with pre-approved
commands.

## Practical Uses
- Pre-commit/CI gate for SQL/command injection, XSS, SSRF, weak crypto, unsafe deserialization.
- Scan `.env`/`.env.example` and source for committed secrets, including `NEXT_PUBLIC_`/`VITE_`-exposed
  values.
- Audit the AI agent setup itself: MCP server configs, hooks, skills, pre-approved Bash, curl-piped-to-sh
  hooks, invisible Unicode in prompts.
- Scan Docker/Compose/Kubernetes/Terraform/nginx config for privileged-container and host-access
  misconfigurations.
- SARIF output feeds straight into existing GitHub code scanning dashboards.

## Product Opportunities
Could anchor a low-cost automated pre-engagement scan step inside the MSSP/PTaaS pipeline ahead of
manual pentest work — the agent-setup checks in particular are a differentiated talking point most
competing scanners don't offer.

## Agent / Automation Opportunities
Ships a Claude Code plugin and MCP server specifically to audit the calling agent's own configuration —
a self-referential safety check. SARIF/GitHub Action mode makes it a drop-in CI gate with no custom
scripting.

## Integration
`cargo install safe-anything` or `npx safe-anything .`, no account, no config, no network calls except
the optional OSV.dev dependency check (`--offline` skips it). GitHub Action and Claude Code plugin install
separately. Native binaries for macOS, Linux, Windows.

## Architecture Notes
100% Rust, single binary, no runtime dependency. 115 rules organized by category (code, secrets, stack,
agent). Distinguishes "no problems found" from "the scan did not finish" (exit code 2) when a dependency
check, lockfile parse, or file read fails — avoids false confidence from a silently-incomplete scan.

## Maturity
Emerging. Created 2026-11-22 (about 1 month old at review), v1.2.1, 1,339 stars, 186 forks, 4
subscribers, 2 open issues. Solo-led by erKam Yaman but with genuine external contributors — 10+ people
with double-digit commit counts, real merged PRs closing specific rule gaps (not a solo-self-filed-issue
pattern). Published to both crates.io (645 downloads) and npm, matching the GitHub release tag.

## License
MIT. No restrictions on commercial, embedded, or redistributed use.

## Alternatives
Semgrep, Trivy, Gitleaks, Bearer, Snyk — strong on code/dependency/secret scanning, but none specifically
audit MCP server configs, agent hooks/skills, or AI-agent permission settings. The status quo without a
tool like this is manual review of `.mcp.json`/`CLAUDE.md` files.

## Risks / Limitations
One month old, no long security track record. Running a new, fast-moving Rust binary inside CI means
trusting its supply chain — pin a specific version/hash rather than tracking latest in a sensitive
pipeline. Author explicitly disclaims any crypto token using the project's name, which came up as a scam
risk worth knowing about separately from the tool itself.

## Recommendation
USE NOW — zero-config, low integration effort, and the agent-setup-scanning angle is genuinely useful
given how much of his workflow runs through Claude Code already. Pin a version before using in CI for a
client engagement.

## Change History
### 2026-12-23
First reviewed and catalogued. GitHub API, crates.io, and npm registry all confirm v1.2.1.
