# CaddyUI

## Summary
A modern, self-hosted web UI for Caddy: manage proxy hosts, redirects, SSL certificates, DNS providers and layer4 routing through a form-based interface, with fleet management across multiple Caddy servers, instead of hand-editing the Caddyfile.

## Why I Should Care
It removes the config-file-editing friction of running Caddy for small self-hosted deployments, and it has genuinely organic adoption (315 stars, 28 forks, a healthy issue ratio, active weekly releases) rather than a hype spike — a useful self-hosted-SaaS-alternative-class tool for anything smaller than "needs an ALB."

## Problems It Can Remove
- Manually editing and reloading a Caddyfile for every new host, redirect or cert.
- Tracking certificate expiry and DNS-provider config by hand.
- Managing several Caddy instances without a single pane of glass.

## Practical Uses
- Front a small self-hosted service or side project on a VPS/EC2 box without reaching for AWS ALB + ACM.
- Manage SSL certs and multiple proxy hosts from one dashboard.
- Apply consistent security-header/compression/health-check defaults across many proxy hosts at once (a defaults feature shipping in v2.53+).
- Manage a small fleet of Caddy servers from one UI.

## Product Opportunities
None specific — this is an internal/operational tool rather than something to embed in a product.

## Agent / Automation Opportunities
REST API alongside the web UI, so proxy-host/cert management could be scripted or driven by an agent/automation if needed; no MCP server observed.

## Integration
Docker (multi-arch amd64/arm64, SBOM/provenance attestations, runs non-root) is the recommended path; native Linux binary + systemd install also available for LXC/VM/bare-metal. Low effort.

## Architecture Notes
Nothing architecturally novel — it's a Caddyfile-to-form mapping plus a REST API and fleet-management layer over Caddy's own admin API/config. The value is entirely in execution: polish (Lighthouse 99/100/100/100), docs (a full wiki), and operational details (defaults propagation, layer4 routing, hardening).

## Maturity
Emerging but healthy. Created April 2026, already at v2.71.0 by review time with steady weekly feature releases (fleet deployment, certificates, layer4 routing, hardening shipped across v2.53–v2.66).

## License
Apache-2.0. No restrictions on commercial or SaaS use.

## Alternatives
- Nginx Proxy Manager — same ergonomics and the more mature/mainstream choice, but nginx-only.
- Caddy's own admin API — headless, no UI, requires scripting everything.

## Risks / Limitations
- Single maintainer.
- The homepage links to a personal case-study site, which could signal a future move toward monetization.
- Only useful if Caddy — not nginx or Traefik — is the chosen reverse proxy.

## Recommendation
USE NOW for any self-hosted deployment already using or willing to use Caddy as the reverse proxy; low effort, real traction, no licensing concerns.

## Change History
### 2026-12-07
Initial discovery and review. v2.71.0.
