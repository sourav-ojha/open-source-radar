# Openship

## Summary
Open-source, self-hostable deployment platform with built-in CI/CD. Point it at a Git
repo, a local folder, or a prebuilt artifact and it detects the stack, builds, runs,
routes, and TLS-terminates the app — driven from a desktop app, web dashboard, or CLI,
with push-to-deploy via GitHub webhooks on every tracked push.

## Why I Should Care
Shrinks the gap between "built an app" and "reachable URL with TLS, a database, backups,
and CI/CD" to one CLI command, on infrastructure fully owned rather than rented. Directly
relevant to the micro-SaaS axis: shipping speed and avoiding recurring PaaS fees both
matter when testing new product ideas.

## Problems It Can Remove
Manually provisioning a reverse proxy + Let's Encrypt + CI pipeline + mail server per new
project; paying per-project Vercel/Heroku/Render fees for things that could run on a
single owned VPS; hand-rolled deploy scripts for client demo environments.

## Practical Uses
- Self-host a Vercel/Heroku-style push-to-deploy pipeline for personal micro-SaaS
  products on a Hetzner/DigitalOcean box instead of paying per-project PaaS fees
- Stand up disposable client-facing demo/staging environments for the MSSP admin-portal
  or PTaaS partnership without provisioning cloud infra by hand
- Drive deploys from an agent via the MCP server or SDK as part of an automated release
  workflow
- Deploy existing Docker Compose stacks as-is, keeping portability if a provider needs
  to change
- Use the desktop app for solo, no-ops deploys (nothing stays running on an always-on
  server) before committing to a self-hosted server install

## Product Opportunities
Internal PaaS for shipping and demoing new micro-SaaS ideas fast. Could also back a
"managed deploy" add-on for MSSP/PTaaS clients who want their own staging environment
without an AWS bill.

## Agent / Automation Opportunities
Native MCP server with a permission-checked, opt-in tool surface (only routes that opt
in become tools, every call re-checks permissions, credential/token routes can never
become tools), plus a first-party Claude Code/Codex plugin with OAuth. One of the more
complete agent-facing deployment tools reviewed so far.

## Integration
Three install paths: a desktop app (macOS/Windows/Linux, control plane runs locally over
SSH, nothing public), a self-hosted server via `openship up` (Docker Compose mode on
Linux — brings up Postgres/Redis/API/dashboard/OpenResty edge from published images — or
a bare single-process mode on macOS/Windows/Docker-less Linux), or raw Docker Compose
without the CLI. Low effort to get running; the guided CLI wizard handles domain + TLS +
admin setup.

## Architecture Notes
Routing and TLS happen *after* the app is already up, so a DNS or cert hiccup surfaces as
"action required" rather than failing the deploy or taking the app down. The resolved
build config is frozen into a snapshot so redeploys and rollbacks re-run exactly what
shipped. A monorepo push only rebuilds the services actually touched.

## Maturity
Emerging but fast-growing: created 2026-03-05 (~8 months old), 15.4k stars, 1,417 forks,
188 open issues, 100+ distinct contributors (top contributor 2,320 commits), commits
merging the same day as this review. Verified this isn't an inflated-engagement repo via
the contributor list and commit recency rather than trusting the star count alone.
Self-described "production-ready core, actively developed."

## License
Apache-2.0 for Openship-authored code, confirmed via the repo's LICENSE file. **Flagged
loudly per AGENT.md §14**: the bundled iRedMail mail engine (powering the built-in SMTP
server) is GPL-licensed and ships in several control-plane distributions even when mail
setup isn't used. Review `docs/licensing.md` before embedding a full distribution in a
commercial product — the Apache-2.0 core itself carries no such restriction.

## Alternatives
Coolify, Dokploy, CapRover (self-hosted); Railway, Render, Vercel, Heroku (hosted SaaS,
no self-host option). Differentiates via built-in CI/CD, mail server (DKIM/SPF/DMARC),
CDN, and a native MCP server + SDK out of the box rather than as bolt-ons.

## Risks / Limitations
- The `api` container mounts the host Docker socket to build/run deployed apps as host
  containers — host-privileged through that socket; the project's own docs say to run it
  only on a trusted host
- 8 months old despite the scale of adoption — fast growth, but less long-run production
  track record than the star count alone suggests
- "Production-ready core" is self-reported, not independently audited
- The GPL-licensed bundled mail engine needs a deliberate licensing review before
  white-labeling a full distribution commercially

## Recommendation
PROTOTYPE — stand up a self-hosted instance against a real small project (not the host
Docker socket on a sensitive machine) before relying on it for anything client-facing.

## Change History
### 2026-11-30
Initial discovery and review.
