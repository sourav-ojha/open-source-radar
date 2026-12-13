# suchi

## Summary
A self-hosted document archive that files itself: drop in a scan, email attachment, or photo
and it OCRs it, suggests a title, and files it into a numbered Johnny.Decimal category tree,
leaving anything it's unsure about in an Inbox instead of guessing. One static Go binary with
SQLite and content-addressed storage — no Postgres, Redis, or queue. Ships a Paperless-ngx
importer and an iOS/Android companion app.

## Why I Should Care
Removes the recurring "where did I file this document" problem with deterministic
text-matching rules first and an optional local/hosted LLM only for what the rules can't
decide — a more honest default than tools that default straight to a hosted model for every
document.

## Problems It Can Remove
Replaces a multi-week OCR-pipeline-plus-storage-plus-search build, and the common failure mode
of Paperless-ngx-class tools needing a Postgres+Redis+worker stack for what is, for one person
or a small team, a fairly small job.

## Practical Uses
- Personal/household document archive (tax forms, bank statements, receipts) with OCR and
  full-text search.
- Freelancer/small-team invoice and tax document filing, with a Paperless-ngx migration path
  (`suchi import`).
- A lightweight internal document vault for a side project, without standing up Paperless-ngx's
  full stack.

## Product Opportunities
The single-binary + content-addressed-storage + optional-local-LLM-classification pattern is
worth studying for any future internal document-handling feature.

## Agent / Automation Opportunities
Ships an MCP server and a scoped HTTP API; "Ask your documents" answers questions with links to
the source documents used.

## Integration
Single Go binary, Docker/Docker Compose, or direct binary behind a reverse proxy; also runs on
a NAS. Low effort — no external database or queue to provision.

## Architecture Notes
Combines SQLite, content-addressed storage (SHA-256), a Svelte frontend, and a scoped HTTP API
in one static binary. Deterministic text-matching "automations" run before any model; an
optional model (local via Ollama/llama.cpp, or any OpenAI-compatible endpoint) only suggests
titles/categories/dates, and sending document text to a hosted model requires explicit
acknowledgement. OIDC, local 2FA, scoped tokens, and object-level ACLs are built in.

## Maturity
Early but polished for its age: v0.6.0, created 2026-08-03, 58 stars, 5 forks, 3 contributors.
The project's own README flags it as early and recommends testing a backup/restore before
relying on it.

## License
AGPL-3.0, confirmed via LICENSE. **Flagged loudly per AGENT.md §14**: fine to self-host for
personal/household/internal use; modifying it and offering it as a hosted service to third
parties would trigger source-disclosure obligations — do not use this as the base for a
multi-tenant document-vault product without re-checking the license.

## Alternatives
- Paperless-ngx (mainstream, assumed known) — heavier (Postgres+Redis+worker); suchi ships an
  importer specifically for migrating off it.
- Mayan EDMS — heavier, more enterprise-DMS-shaped.

## Risks / Limitations
- AGPL-3.0 — see License above.
- Early project (v0.6.0, 3 contributors) — back up before relying on it.
- Optional LLM classification requires explicit opt-in for hosted egress, but local-model
  classification still needs separate infra (Ollama/llama.cpp).

## Recommendation
USE NOW for personal/household self-hosting — low risk, low setup cost, immediately useful.
Do not repurpose as a multi-tenant hosted product without re-checking the AGPL obligations
first.

## Change History
### 2026-12-13
First catalogued. Discovered via GitHub search/repositories during a slot-5 (self-hosted SaaS
alternatives, productivity) run.
