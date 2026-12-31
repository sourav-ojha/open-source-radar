# Konifer

## Summary
A self-hosted image backend exposed as one HTTP API: multipart/S3-ARN/URL upload,
validation (size/dimensions/pixel-count/format), libvips-based resize/crop/convert with
named variant profiles, a replacement-and-history model keyed by application-defined
paths, and CDN/storage-backed delivery and cleanup. Deploys alongside PostgreSQL and
S3-compatible storage or a persistent filesystem. Reached v1.0.0 on 2026-12-31.

## Why I Should Care
Image upload/validate/transform/deliver/delete is a small but recurring piece of real
infrastructure — "someone needs a product photo, then thumbnails, then different upload
limits" — that most teams end up rebuilding per project across S3 buckets, Lambdas, and
queues. Konifer packages exactly that slice as one deployable service.

## Problems It Can Remove
Removes the need to coordinate image validation, thumbnail generation, replacement
history, and storage cleanup across multiple services per project; centralizes it
behind one API instead.

## Practical Uses
- Centralize profile-picture, product-gallery, and tenant-brand-asset image handling for
  a MERN/Next.js product behind one API instead of spreading it across S3 buckets,
  Lambdas, and ad hoc resize code.
- Replace a photo while keeping its history and the same application-facing URL (e.g.
  for a user avatar or marketplace listing image).
- Generate named thumbnail/variant profiles on upload or on demand without a separate
  thumbnail-generation worker.
- Bulk-delete all images under a path (e.g. when a tenant or listing is deleted) through
  one API call instead of coordinating storage and database records by hand.

## Product Opportunities
Internal infra for any product needing image uploads (marketplace listings, user
avatars, document attachments) without re-building the S3+Lambda+thumbnail pipeline each
time — directly relevant to both his existing SaaS and any new micro-SaaS idea with
user-uploaded media.

## Agent / Automation Opportunities
None beyond a normal REST API; no MCP or agent-specific surface observed.

## Integration
Deploys via Docker alongside Postgres and S3-compatible storage (or a persistent
filesystem). Integration effort: Medium — not a drop-in library; requires standing up
the supporting services, though the project provides a documented 10-minute quickstart.

## Architecture Notes
The replacement-and-history model (keep originals, metadata, and upload history at
application-defined paths; replace without changing the application-facing URL; delete
a path and its children through one API call) is the specific design decision worth
studying — it's the part of "add image uploads" that's easy to under-build and that
Konifer treats as a first-class concept rather than an afterthought.

## Maturity
Emerging but real engineering rigor: CI, Codecov coverage tracking, and a published
performance report. 25 stars, 1 fork, 3 subscribers, created April 2025, solo-maintained
(dmaiken). Just reached v1.0.0 (2026-12-31) after a release-candidate series — primarily
a breaking-change/housekeeping release, not new features.

## License
AGPL-3.0, confirmed via GitHub API license field. **Flag loudly**: AGPL's network-use
clause is commonly read to require offering source to anyone who interacts with the
running service over a network, even without redistributing the binary. Running it as
an unmodified internal service that only his own backend talks to is lower-risk than
exposing it directly to paying customers or modifying it. Unclear based on available
documentation whether the project offers a commercial/dual license — check before
embedding in a customer-facing SaaS.

## Alternatives
- **Cloudinary / imgix / Uploadcare** — hosted SaaS equivalents, ongoing per-request
  cost, not self-hostable.
- Hand-rolled S3 + Lambda + Sharp/libvips pipeline — what this replaces, typically
  rebuilt per project.
- **imgproxy** — URL-based on-the-fly transforms only, no upload/validation/history/
  replacement model.

## Risks / Limitations
- AGPL-3.0 — the loudest flag here; confirm with counsel or avoid customer-facing
  exposure before relying on it in a commercial SaaS.
- Solo-maintainer project despite real engineering rigor (CI, Codecov, published
  performance report) — 25 stars, 1 fork, 3 subscribers.
- Medium integration effort: requires standing up Postgres + S3-compatible storage
  alongside it, not a drop-in library.

## Recommendation
PROTOTYPE — worth testing as internal/admin image-handling infrastructure where AGPL's
network-use clause is less of a concern (e.g. behind an internal tool, not a
customer-facing product) before deciding on wider adoption.

## Change History
### 2026-12-31
Discovered via GitHub topic search (`topic:self-hosted`+`topic:backend`) during slot 2
(product infrastructure, APIs, backend components) discovery; timing coincided with the
project's v1.0.0 release the same day. Catalogued as PROTOTYPE, 7.6/10.
