# Corvus (AWPG)

## Summary
Self-hosted reverse proxy with a built-in web application firewall (OpenResty data plane, Go control plane, React console). Positioned as "as easy as Nginx Proxy Manager, plus a WAF you don't have to tune": attack blocking on by default, automatic IP bans, per-host rate limits, a CAPTCHA-free bot challenge, a waiting room for traffic spikes, and live traffic monitoring — one Docker container, no traffic sent to a third-party cloud.

## Why I Should Care
He runs an MSSP security admin-portal SaaS and a PTaaS partnership; a reverse proxy that ships exploit-path blocking, automatic repeat-attacker bans, and one-click virtual patches for recent CVEs (React2Shell, wp2shell, PHP-CGI, Vite, n8n) in one box is directly applicable to protecting client-facing infra without bolting ModSecurity + fail2ban onto plain nginx by hand.

## Problems It Can Remove
A hand-assembled nginx + ModSecurity + fail2ban + CrowdSec stack; manually tracking which recent CVEs need a virtual patch; building a traffic-spike waiting room or bot-challenge page from scratch; paying for a hosted WAF just to get attack blocking and IP ban automation.

## Practical Uses
- Front an EC2/ALB-fronted app or an MSSP client's web app with attack blocking and automatic bans on day one, no custom WAF rules written.
- Use "under attack" mode (manual or automatic, threshold-triggered) during a traffic spike or active incident.
- Apply a one-click virtual patch for a disclosed CVE in the hours before a proper upgrade is possible — directly relevant to PTaaS/MSSP incident response.
- Import an existing Nginx Proxy Manager configuration rather than rebuilding host configs by hand.
- Use the request log's "why was this blocked, and what's the narrowest exception" feature to resolve false positives without disabling protection wholesale.

## Product Opportunities
The read-only, no-third-party-telemetry framing and virtual-patch feature are directly reusable talking points for MSSP/PTaaS client engagements (a fast, auditable perimeter control a client can self-host).

## Agent / Automation Opportunities
None built-in for AI agents specifically; it is infrastructure a product or an agent-driven deployment pipeline would sit behind, not something an agent calls directly.

## Integration
One Docker container (`ghcr.io/corvus-gateway/gateway` or `corvusgateway/gateway`), amd64/arm64. Five-minute quick setup per its docs; config changes are validated with `openresty -t`, applied atomically, and roll back on failure.
Integration effort: **Low** — single container, console-driven host/cert configuration, no code changes to the proxied app.

## Architecture Notes
Not a fork of Nginx Proxy Manager — a fresh implementation (OpenResty for the data plane, Go control plane, React console) that can still import an existing NPM setup. IP/User-Agent blocklists (including community lists with millions of entries) are merged into compact address ranges shared across gateway workers to keep memory low even on small devices. Carries an OpenSSF Scorecard badge, OpenSSF Best Practices badge, and a claimed SLSA Build Level 3 supply-chain attestation.

## Maturity
Emerging. Created 2026-11-03 (about 7 weeks old), 332 stars, 79 forks, 2 subscribers, v1.12.1, active weekly releases. Primary maintainer has the bulk of commits, but multiple external contributors and issue filers are visible (benchmark/docs/ACME contributions from accounts other than the maintainer) — a healthier pattern than a purely solo project.

## License
Apache-2.0, confirmed via GitHub API and repo badge. No commercial-use restriction.

## Alternatives
Nginx Proxy Manager (no built-in WAF), plain nginx + ModSecurity + fail2ban (more manual assembly and tuning), Traefik/Caddy (reverse proxy only, no built-in WAF/bot-challenge/waiting room), BunkerWeb/SafeLine (closer competitors per the project's own comparison page).

## Risks / Limitations
- Young (1.x, 7 weeks old) — the maintainer's own comparison page flags it has no Docker-label config or SSO in front of apps yet.
- A maintainer-reported regression (request-path throughput dropped ~15 percentage points relative to nginx between v1.10.16 and v1.12) was open at time of review — check the fix landed before relying on it for latency-sensitive traffic.
- Small subscriber count (2) despite real star/fork growth — community size is still modest.

## Recommendation
PROTOTYPE — trial it in front of one non-critical service (or a PTaaS lab target) to evaluate the WAF defaults and virtual-patch workflow before considering it for client-facing production traffic.

## Change History
### 2026-12-22
First discovered and reviewed. Rotation slot 7 (experimental projects and hidden gems), surfaced via GitHub search/repositories.
