# Better Auth Panel

## Summary
An admin panel and dashboard plugin for Better Auth, the popular TypeScript auth
library. Add one plugin line to an existing Better Auth config and get a hosted-feeling
UI at `/api/auth/dashboard` for managing users, organizations, and sessions — including
search, create/edit/ban/delete, impersonation, bulk actions, and CSV export — with no
separate server, API key, or telemetry.

## Why I Should Care
Better Auth itself ships no admin UI, and user/org/session management is a screen every
Better-Auth-backed Next.js or Node product eventually needs. This fills that specific
gap with a one-line integration rather than a bespoke internal tool or a separate
service to deploy and secure.

## Problems It Can Remove
Removes the recurring need to hand-build a user-management screen (search, bulk
actions, impersonation, safe CSV export) for every new product that uses Better Auth —
typically a few days of UI work that gets rebuilt slightly differently each time.

## Practical Uses
- Add a user/org/session admin UI to a Better-Auth-backed app without building one.
- Impersonate a user to debug a support ticket without touching the database directly.
- Bulk-manage and CSV-export users as a multi-tenant product grows.
- Give a non-technical teammate a safe UI for user/org administration instead of direct
  database access.

## Product Opportunities
Removes a recurring piece of early-stage SaaS scaffolding on any product already
committed to Better Auth, shortening setup time for the next micro-SaaS idea.

## Agent / Automation Opportunities
None beyond normal web-app usage; this is a UI plugin, not an API or MCP surface.

## Integration
`npm install better-auth-panel`, then add the `adminPanel()` plugin alongside Better
Auth's own `admin()`/`organization()` plugins. Integration effort: Low — one import and
one line in an existing Better Auth config, no new service to run. Requires Better Auth
1.7 or later.

## Architecture Notes
Ships as a Better Auth *plugin* rather than a standalone app, so it reads and writes
through Better Auth's own data model instead of a separate schema — the integration
surface is deliberately narrow (one function call) rather than a new service with its
own auth story.

## Maturity
Emerging. 24 stars, 2 forks, 0 subscribers, created January 2026. Already renamed once
(from `better-auth-admin` to `better-auth-panel`/`better-auth-dashboard`), with a
documented upgrade guide — a sign of real iteration rather than a one-shot repo.

## License
MIT, confirmed via npm registry metadata. No restrictions.

## Alternatives
- Hand-built admin screens per project — the status quo this replaces.
- Full admin-panel generators (AdminJS, Refine, AntelopeJS DMS) — heavier, generic
  CRUD-over-any-database tools, not Better-Auth-native.
- Clerk/Auth0 hosted dashboards — SaaS, not self-hosted, and not usable if already
  standardized on Better Auth.

## Risks / Limitations
- Emerging project — 24 stars, 2 forks, 0 subscribers — and already renamed once;
  expect further churn before it settles.
- Only useful if already committed to Better Auth as the auth layer.
- Requires Better Auth 1.7+, so it will track Better Auth's own breaking changes.

## Recommendation
PROTOTYPE — try it on the next Better-Auth-backed project that needs a user-management
screen; low effort, low risk given MIT license and one-line integration, but still too
new to treat as a permanent dependency without watching its release history.

## Change History
### 2026-12-31
Discovered via GitHub topic search (`topic:admin-panel`) during slot 2 (product
infrastructure, APIs, backend components) discovery. Catalogued as PROTOTYPE, 7.8/10.
