# Herald

## Summary
Herald is a self-hosted, multi-tenant account system built in Rust: isolated realms, RBAC, passkeys, TOTP 2FA, OAuth2/OIDC and social login, wired directly to billing (Stripe, Creem, WeChat Pay) and prepaid-credit usage metering, with an admin console included.

## Why I Should Care
AI coding tools build the visible product quickly; the parts users never see — accounts, tenancy, roles, subscriptions, credits, an admin console — still take weeks, and getting the security-critical account layer wrong is easy to do quietly. Herald targets exactly that gap, keeping identity, payments, and entitlements in one codebase you can read end-to-end rather than three disconnected services.

## Problems It Can Remove
- Multi-tenant identity and RBAC built from scratch for every new product.
- Wiring a purchase or subscription cancellation to the right access/credit grant or revocation by hand.
- An admin console for users, roles, billing, and credits that would otherwise be its own mini-project.
- Auth written from scratch by a human or an AI tool that "looks finished" but misses what attackers look for.

## Practical Uses
- Bootstrap accounts, tenancy, and billing for a new AI-coding-tool-built product instead of improvising them.
- Run credit-based pricing (prepaid balances, top-ups, rolling quota windows) without a separate billing service.
- Give each tenant its own users, roles, branding, and billing configuration in a single multi-tenant deployment.
- Use the hosted live demo (auth.fornetcode.com) to validate the product fit before self-hosting.
- Let a coding agent check permissions and credit balances via the Node/Rust SDK while building a feature.

## Product Opportunities
Removes the boring-but-security-critical boilerplate that stands between an idea and a shippable paid product — accounts, tenancy, billing, and an admin console, pre-wired. The self-hosted-on-your-own-Postgres model keeps user data out of a third party's cloud, which matters for compliance-sensitive customers.

## Agent / Automation Opportunities
MCP server with browser OAuth sign-in (no API key to leak) lets a coding agent interact with Herald as part of building a product on top of it, without handling a long-lived secret.

## Integration
Self-hosted via Docker/Cargo/npm against your own PostgreSQL instance. `herald-auth-web` handles browser-side register/login/2FA/token refresh; `herald-sdk` (Node and Rust) checks permissions and credit balances server-side against the same records. Integration effort: **Medium** — a Rust backend plus Node frontend is a larger surface than a narrow single-purpose library.

## Architecture Notes
Identity, payments, entitlements, and usage all live in one system, so the connection between "a purchase grants access and credits" and "a refund revokes them" is code you own rather than glue between three vendor APIs. The project is built with a hybrid Claude Code/GLM/Codex workflow and documents that explicitly, including a companion `web-dev-skills` repo and a Flutter example app developed entirely with AI.

## Maturity
Early-stage. Solo-maintained (timzaak, 494 commits), 17 stars, 7 forks, 0 subscribers, 0 open issues. No tagged GitHub release was found at review time despite active CI/CD badges — version/stability claims beyond what the README states should be treated as unclear.

## License
Apache-2.0, confirmed in the README's License section. No per-user license fee; usable in commercial products.

## Alternatives
Clerk/Auth0/Supabase Auth (hosted, no license-fee concern but recurring cost and data leaves your infrastructure); rolling your own auth and billing (the exact "last code you want improvised" problem Herald targets); Hardcount/Velox, already catalogued (narrower, billing-only — Herald bundles identity and billing together).

## Risks / Limitations
- Solo-maintained with no independent community validation yet.
- No tagged release found — treat maturity/stability as unconfirmed beyond the README's own claims.
- Bigger integration surface (Rust backend + Node frontend) than a single-purpose library.
- Maintainer contact is a personal email, not an org — bus-factor risk for anything load-bearing.

## Recommendation
PROTOTYPE — worth trying against the live demo for a side project needing accounts-plus-billing in one place, but too early (no release, solo-maintained) to depend on for anything production-critical yet.

## Change History
### 2026-12-17
Initial discovery and review. Slot 2 (product infrastructure, APIs, backend components) run.
