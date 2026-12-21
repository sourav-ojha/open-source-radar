# Sigillo

## Summary
Self-hostable secrets manager (open-source Doppler/Infisical alternative) built on Cloudflare Workers + D1. Replaces `.env` files with `sigillo run -- <command>`, which fetches and injects secrets as environment variables without writing them to disk, and redacts high-entropy secret values from stdout/stderr so they never leak into terminal history, CI logs, or — specifically — an AI agent's context window.

## Why I Should Care
Any agent given shell access can run `printenv` or similar and read raw secrets straight into its context. Sigillo's output-redaction is a direct, low-effort mitigation for that exact risk, and the self-hosted-on-your-own-Cloudflare-account model avoids a third-party SaaS holding his secrets.

## Problems It Can Remove
- `.env` files passed around over Slack/DM between team members or machines.
- Secrets leaking into an agent's chat context window when it runs a command that prints environment variables.
- Duplicating the same secrets across Cloudflare/Vercel/Docker/CI by hand.

## Practical Uses
- Wrap local dev commands (`sigillo run -- next dev`) on any project currently using `.env` files.
- Install the companion `skills` package so Claude Code/Cursor/Windsurf know how to use it directly.
- Export secrets in `docker`, `env`, `yaml`, or `dotnet-json` format for environments that can't call the CLI directly.
- Use multi-environment support (`-c production`) to separate dev/staging/prod secrets for a single project without separate tooling.

## Product Opportunities
Worth studying the output-redaction pattern specifically — it's a reusable idea for any internal tool that hands a shell or sandbox to an agent and wants to avoid secret leakage, independent of adopting Sigillo itself.

## Agent / Automation Opportunities
Built explicitly for the agent-era threat model: redacts secrets from any command's output rather than just from logs, and ships an installable "skill" for Claude Code and other coding agents out of the box.

## Integration
Self-hosted on Cloudflare Workers + D1 (`wrangler deploy`), not a generic Docker-deployable service — a real constraint if he wants it entirely inside AWS instead of Cloudflare. CLI installable via curl script, npm, or npx/bunx without installing anything. Medium integration effort given the Cloudflare-specific self-hosting model, low effort to just use the hosted sigillo.dev instance for personal use.

## Architecture Notes
Secrets are decrypted (AES-256-GCM) in a short-lived worker process and injected only into the spawned child process's environment, never written to disk; a redaction filter scans the child's stdout/stderr for the actual secret values and high-entropy-looking output and masks them before they reach the terminal.

## Maturity
Emerging. Created 2026-04-13, 131 stars, 10 forks, v0.15.0 (sigillo@0.15.0) released 2026-11-25. 460 commits from the primary author (a known prolific OSS maintainer), but recent issues are predominantly filed by an external user, not self-filed — a healthier pattern than the solo-author-self-filed-issues signature flagged elsewhere in this catalog.

## License
**Unclear based on available documentation.** README states "MIT licensed," but no `LICENSE` file exists in the repository root and the GitHub API reports no detected license (`license: null`). Treat as unlicensed until a LICENSE file is confirmed — do not assume MIT-grade reuse rights yet.

## Alternatives
Doppler, Infisical (both explicitly named by the project itself as what it replaces), HashiCorp Vault (much heavier), plain `.env` files plus a password manager.

## Risks / Limitations
- License ambiguity (see above) — a real blocker for any commercial embedding until resolved.
- Tied to Cloudflare Workers/D1 for self-hosting; not a drop-in fit for an AWS-only infra strategy.
- Output redaction is pattern/entropy-based, not a formal guarantee — verify it actually catches the specific secret formats in use before relying on it as a hard security control.

## Recommendation
STUDY — the agent-context-redaction architecture is worth learning from regardless of adoption; hold off on relying on it for real secrets until the license is clarified directly with the maintainer.

## Change History
### 2026-12-21
Discovered and reviewed. GitHub API verified: license null (contradicts README's MIT claim), 131 stars, 10 forks, created 2026-04-13, v0.15.0 released 2026-11-25. README and repo file listing confirmed via raw.githubusercontent.com and the GitHub contents API; no LICENSE file found at repo root.
