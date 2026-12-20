# Shumai

## Summary
Open-source, self-hosted Frame.io alternative for creative teams: frame-accurate video/image review with timestamped annotation, secure client sharing with watermarking, S3-compatible storage with auto-archival, and round-trip export to Premiere Pro, DaVinci Resolve, Final Cut Pro, and Avid Media Composer. An optional AI-agent layer (MCP server, `@mention` agent reviewers, sandboxed script execution) sits on top but is explicitly not required to use the core product.

## Why I Should Care
Frame.io is the default for client video/creative review and has gotten more expensive and more feature-bloated. Shumai replicates the core workflow (frame-accurate comments, approvals, secure sharing, NLE round-trip) as a self-hosted MIT tool, so a product with a client-approval step doesn't need to pay per-seat for that workflow or build it from scratch.

## Problems It Can Remove
Building or licensing frame-accurate media annotation, secure client share links, watermarking, and NLE export formats (four different edit-list formats) — each is nontrivial on its own, and Shumai ships all of them together.

## Practical Uses
- Self-hosted client review/approval portal for video, image, 3D, and office-document deliverables
- Timestamped, frame-specific feedback that exports straight into an editor's timeline as markers
- Local, searchable video transcription (whisper-small) with click-to-seek
- Semantic (vector-embedding) search across a media library

## Product Opportunities
Could be embedded or white-labeled as the client-approval layer inside an agency- or creative-services-facing product rather than building review tooling in-house. The "agentic Kanban" pattern — mention a scoped AI agent as a teammate directly in a comment thread, with per-agent MCP tool access and resource quotas — is worth studying for any human+agent approval workflow, even outside media review.

## Agent / Automation Opportunities
Built-in MCP server (`/mcp`) and `shumai-cli` for terminal-driven project/asset/comment management. Agents can be `@mentioned` in comments as context-aware reviewers, chatted with privately, or extended with custom skills/tools run in an isolated sandbox.

## Integration
Deployment: Docker Compose or Kubernetes (an EKS deployment example ships in-repo) for horizontally-scaled transcoding. Dependencies beyond the app itself: PostgreSQL, S3-compatible object storage (AWS S3, R2, or MinIO), Gotenberg (office-doc-to-PDF), whisper-small (transcription), and DBOS (durable workflow orchestration on Postgres).
Interfaces: Web UI, MCP server, CLI.
Integration effort: **Medium** — straightforward to run as a single Docker Compose stack for evaluation, but the full feature set depends on several supporting services, raising the operational surface for a production self-host.

## Architecture Notes
Durable background work (transcoding, AI agent workflows) runs through DBOS on top of Postgres for automatic recovery rather than a bespoke job queue — a pattern worth studying for any self-hosted app that needs reliable async work without adding Redis/a separate queue broker. Archive-storage policies let teams tier original master files to cheaper cold storage while keeping fast proxies for browsing.

## Maturity
Emerging. Created 2026-05-19 (~7 months old), 305 stars, 41 forks, 3 subscribers, latest release v0.7.5 (2026-12-16) — weekly-or-faster release cadence, active Discourse forum, live docs site, and a published Docker Hub image. Effectively one dominant maintainer (Yiling-J, ~1,495 commits; next contributor at 3) despite the healthy external engagement — a bus-factor risk.

## License
MIT. No restrictions on commercial use, self-hosting, or embedding/white-labeling.

## Alternatives
Frame.io (the SaaS this directly targets — pricier and more feature-bloated than it used to be). Vimeo Review / Wipster-style review tools. A hand-rolled S3 + signed-link sharing setup (the status quo it replaces for teams not yet paying for a review tool).

## Risks / Limitations
- Many moving parts to self-host well (Postgres, S3-compatible storage, Gotenberg, whisper, DBOS) — more ops surface than a single-binary tool
- AI agent / agentic-Kanban features are explicitly labeled work-in-progress by the maintainer
- Single dominant maintainer despite real community stars/forks — verify project continuity before depending on it for client-facing work

## Recommendation
**PROTOTYPE** — worth standing up via Docker Compose for one real review workflow (even a personal video project) to judge annotation quality and NLE export fidelity before considering it for client-facing use.

## Change History
### 2026-12-20
Discovered and reviewed. GitHub API verified: MIT, 305 stars, 41 forks, 3 subscribers, created 2026-05-19, pushed 2026-12-20, archived:false, latest release v0.7.5 (2026-12-16). Top contributor Yiling-J at ~1,495 commits vs. next contributors at 1–3 commits each.
