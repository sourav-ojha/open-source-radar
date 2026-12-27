# Endatix API

## Summary
A free, self-hosted headless REST API for form and survey management (.NET 10 / EF Core /
PostgreSQL or SQL Server), purpose-built around the SurveyJS library ecosystem (form
library, WYSIWYG creator, analytics dashboard). Form versioning, access control, lifecycle
states, templates, partial submissions, webhooks, multitenancy, and SSO (Keycloak/OAuth2)
are first-class, not bolted on. A separately, commercially licensed UI layer (Endatix Hub)
sits on top for non-technical users.

## Why I Should Care
Today's form-backend discovery surfaced a wave of near-identical single-purpose
Formspree-style tools (one Docker image, static-site form submissions). Endatix is a
different tier: an enterprise-grade, multitenant, RBAC/SSO-capable survey platform meant
to be the backend of an actual product, not just a contact-form relay. Worth knowing about
specifically as the "if I need the heavier version of this" answer.

## Problems It Can Remove
Replaces building a forms/survey backend with versioning, partial-submission resume,
multi-tenant isolation, and SSO from scratch for a product that needs to collect
structured data from end users (market research, intake forms, field service checklists).

## Practical Uses
- Backend for a SurveyJS-based form builder product without writing the CRUD/versioning/
  RBAC layer.
- Multi-tenant form collection for a B2B product (ORM-enforced tenant isolation is built
  in) rather than retrofitting tenancy onto a simpler form tool later.
- File-upload-bearing forms (documents, images, audio, video) backed by S3, Azure Blob, or
  self-hosted RustFS — reusable as a generic submission-with-attachments pattern.

## Product Opportunities
The open-core split (free headless API vs. commercially licensed Hub UI) is a second
reference point this run for that business model, alongside wacrm's version of the same
idea.

## Agent / Automation Opportunities
Webhooks on submission/create/update/delete events are the integration surface; no MCP
server. Usable as a webhook source feeding an automation/agent pipeline on form
submission.

## Integration
.NET 10 runtime, PostgreSQL/MS SQL/Azure SQL, Docker images published, deployable to
on-prem, AWS, Azure, or GCP. **Integration effort: Medium** — consumed over REST so it
doesn't require writing .NET code, but it's a separate runtime/ecosystem to operate
(health checks, SonarCloud-graded build, NuGet package) rather than a drop-in Node
dependency.

## Architecture Notes
Form versioning allows a form to keep collecting on an old version while live edits start
a new one; SonarCloud security/maintainability ratings and Coveralls coverage are published
openly, a maturity signal rarely seen in this size of self-hosted tool.

## Maturity
Established and professionally run: NuGet-published (`Endatix.Api`), CI/CD with published
build, coverage, and SonarCloud quality-gate badges, "Certified SurveyJS Partner" status,
59 stars, 5 forks, active release cadence (v0.9.5). Long-running relative to the rest of
today's form-tool wave (multi-year history implied by NuGet package maturity).

## License
MIT on the Endatix API (this repository). The companion Endatix Hub UI application is
commercially licensed — flagged per policy: the API alone is unrestricted, but the
full-featured non-technical UI is not.

## Alternatives
SurveyJS's own hosted options, Typeform/Qualtrics/Formstack (the proprietary SaaS this
targets), and today's wave of lightweight Formspree-style form backends (formlander,
StryveForms, and others) — those solve a narrower "send me an email on submit" problem;
Endatix solves the heavier "build a form/survey product" problem.

## Risks / Limitations
- .NET-only backend; integrating it means operating a .NET runtime alongside an otherwise
  Node/Python stack, even though it's consumed over REST.
- Full no-code UI (Endatix Hub) is commercial, not part of this free repo.
- Modest community size (59 stars, 5 forks) relative to its feature scope.

## Recommendation
**STUDY** — worth knowing as the heavier, multi-tenant option in the forms/surveys space;
not an immediate adoption candidate given the .NET operational overhead relative to the
project's Node-first stack, but a real alternative if a form product needs enterprise
features a lightweight backend doesn't offer.

## Change History
### 2026-12-27
Initial discovery and review (slot 5: self-hosted SaaS alternatives, productivity).
