# AsterDrive

## Summary
AsterDrive is a self-hosted file infrastructure service in Rust (React frontend), focused narrowly on file-storage mechanics for small teams: reliable large-file upload paths, storage-policy routing across multiple backends, WebDAV, and WOPI-based Office preview/editing. It deliberately stops short of being a full private-cloud suite.

## Why I Should Care
Most "self-host your own file storage" projects either dump you at raw S3 or drag in an entire collaboration suite (calendar, chat, apps) to get decent upload reliability and sharing. AsterDrive occupies the narrower, more useful middle: a dedicated file-management layer with the upload/storage-routing/Office-editing problems already solved.

## Problems It Can Remove
- Resumable, presigned, and multipart large-file upload handling against S3-compatible storage, built by hand.
- Storage-backend routing logic (local/S3/OneDrive/SharePoint/Google Drive/SFTP) with fallback and simulation.
- Trash, version history, and quota enforcement that a raw object-storage bucket doesn't give you for free.
- WebDAV and WOPI protocol support for Office document editing, each non-trivial to implement correctly.

## Practical Uses
- Give a small team reliable large-file uploads without hand-building resumable/presigned/multipart logic against S3.
- Route files across local disk, S3-compatible storage, cloud drives, SFTP, or remote AsterDrive nodes via declarative policy rules.
- Mount team or personal workspaces over WebDAV from existing OS file managers.
- Edit Office documents in-browser through an existing OnlyOffice/Collabora deployment via WOPI.
- Run a lighter alternative to Nextcloud Files when the rest of the Nextcloud suite isn't needed.

## Product Opportunities
A ready file-storage layer (quotas, shares, trash, version history, audit logs, storage-policy groups) to embed as the file backbone of an internal admin tool or a small product, instead of building that layer on top of raw S3.

## Agent / Automation Opportunities
None identified specific to AI-agent workflows at review time.

## Integration
Single Docker image with embedded frontend assets (`ghcr.io/astercommunity/asterdrive:latest`), SQLite out of the box with optional PostgreSQL/MySQL. Ops CLI covers health checks, migrations, and a `doctor` diagnostic command. Integration effort: **Low**.

## Architecture Notes
Storage-policy groups route uploads across backends with ordered rules, file-category/size constraints, weighted selection, fallback, and a dry-run simulation mode — a more deliberate design than most "point it at S3" tools. The backend negotiates among direct, chunked, presigned, and multipart upload strategies based on policy and object size rather than using one upload path for everything.

## Maturity
Emerging. Created 2025-11-05, 68 stars, 25 forks, 1 subscriber, 142 open issues. Issue authorship sampling showed 28/30 from the primary contributor and 2/30 from a second account — a small-team project actively using issues as a working backlog, not the inflated-engagement pattern (no star/fork inflation) flagged elsewhere in this catalog.

## License
Dual-licensed MIT or Apache-2.0, per the README. No restriction on commercial use, modification, or self-hosting.

## Alternatives
Nextcloud Files (far more mature and feature-complete, but brings in — or requires explicitly excluding — a full private-cloud suite); rolling S3 plus a custom upload/sharing layer (the DIY status quo this replaces); SeaweedFS/RustFS/MinIO (lower-level object storage that AsterDrive sits a layer above, as the team-facing product).

## Risks / Limitations
- Young project; 1 subscriber against 142 open issues suggests a small core team, not broad community triage yet.
- Explicitly not aimed at teams needing mature native desktop/mobile sync clients, HA storage, or cross-region consistency.
- SQLite-default persistence is fine for a small team; evaluate the PostgreSQL/MySQL path before relying on it at higher concurrency.

## Recommendation
PROTOTYPE — solid, honestly-scoped engineering worth a trial for a small team's file-storage needs; not yet proven enough in the wild to call USE NOW outright.

## Change History
### 2026-12-17
Initial discovery and review. Slot 2 (product infrastructure, APIs, backend components) run.
