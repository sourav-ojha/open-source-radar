# EvoPlatform

## Summary
A multi-tenant SaaS platform-plus-template toolkit: a shared Node/NestJS+Prisma+
Postgres platform service owning tenants, auth (JWT/JWKS), billing, and SMTP; two SDKs
(Node, Python); a Next.js starter template with an offline-first IndexedDB sync layer;
and an `evo new` scaffold CLI. Templates can run fully standalone (local users table, no
platform dependency) and join the shared platform later by setting one environment
variable.

## Why I Should Care
This matches the shape of a problem he already has in some form — running more than one
small product (an MSSP admin-portal SaaS, a PTaaS partnership) — which raises the same
question EvoPlatform is built around: share tenancy/auth/billing/email across products,
or duplicate it per product? The standalone-or-platform duality and documented system
flows are a worked answer to that question.

## Problems It Can Remove
If adopted as architecture rather than code: removes re-implementing tenant isolation,
login, roles, billing, and admin tooling separately for each of several small products.

## Practical Uses
- Study the standalone-to-platform migration pattern (a local-first app that later
  points `PLATFORM_URL` at a shared auth/billing/tenancy service) for a multi-product
  setup.
- Reference the pattern of delegating login to a shared service while verifying JWTs
  locally against pulled JWKS keys, so each app stays up if the platform is briefly down.
- Use the `evo new` CLI/template as a starting point if several small products need the
  same tenancy/auth/billing shape.

## Product Opportunities
The shared-platform-service-plus-SDK architecture is a reusable pattern for running
several small SaaS products off one auth/billing/tenancy backend instead of duplicating
it per product — directly relevant given the existing MSSP/PTaaS context.

## Agent / Automation Opportunities
None observed; this is a conventional backend-plus-SDK architecture, not agent-specific
tooling.

## Integration
Self-hosted NestJS platform service plus a Next.js template, each potentially run
standalone. Integration effort: Medium — adopting the platform service (not just
studying the pattern) means committing to its NestJS/Prisma/Postgres stack.

## Architecture Notes
The standalone-mode fallback (local users table, single implicit tenant, works offline
if `PLATFORM_URL` is unset) is the most transferable idea here: it lets a new app start
simple and "graduate" onto shared infrastructure later without a rewrite, which is a
cleaner migration path than most multi-tenant-from-day-one architectures offer. The
documented system-flow diagrams (sign-up, tenant-site request, platform-down fallback)
are unusually explicit about what happens when the shared platform is unavailable.

## Maturity
Experimental. 0 stars, 0 forks, 0 subscribers, single named maintainer (Kelly Michels),
created July 2026. README claims production use under three named apps (ProvenSheet,
CivilCode, DocketMail); their domains were checked for basic HTTP liveness during this
review (all three responded) but production traffic/usage itself was not independently
verified.

## License
MIT, confirmed via GitHub API license field. No restrictions.

## Alternatives
- **OpenPrim** (catalogued same run) — the more modular alternative: pick individual
  packages instead of adopting a full platform service.
- **SaaS Pegasus, BoxyHQ, Supabase-based starters** — heavier or more prescriptive
  full-stack boilerplates.

## Risks / Limitations
- 0 stars, 0 forks, 0 subscribers, single named maintainer — claims of production use
  under three named apps are otherwise unverified by this run.
- Experimental maturity — treat as an architecture reference rather than a dependency
  until it has outside users or a release history.
- NestJS+Prisma-specific; adopting the platform service itself (not just the pattern)
  means committing to that stack.

## Recommendation
STUDY — the standalone-or-platform architecture and documented system flows are worth
reading before designing shared infra for a second or third product; direct adoption of
the code is premature given the zero-star, single-maintainer status.

## Change History
### 2026-12-31
Discovered via GitHub topic search (`topic:billing`+`topic:saas`) during slot 2 (product
infrastructure, APIs, backend components) discovery. Catalogued as STUDY, 7.1/10.
