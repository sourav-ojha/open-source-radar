# Kingfisher

## Summary
Open source secret scanner and live secret validator built in Rust by MongoDB. Uses a SIMD-accelerated regex engine (Vectorscan) for high-throughput scanning of files, local Git history, and integrated platforms (GitHub, GitLab, Bitbucket, Azure Repos, Gitea, Hugging Face, Jira, Confluence, Slack, Teams, Postman, Docker, AWS S3, Google Cloud Storage). Validates discovered credentials against live provider APIs to cut false positives, can revoke supported secrets from the CLI, and ships a browser-based report viewer that also triages Gitleaks/TruffleHog/SARIF output.

## Why I Should Care
Live validation against the actual provider — not just regex pattern matching — is the real differentiator from Gitleaks/TruffleHog, and it's shipped by MongoDB rather than a startup with a hosted upsell to protect. Directly relevant to both general dev hygiene and the MSSP/PTaaS side of the business.

## Problems It Can Remove
- Noisy secret-scanner output full of false positives from plain pattern matching
- A paid GitGuardian-style SaaS subscription for the same core capability
- Manually triaging findings across multiple scanner output formats

## Practical Uses
- CI gate that blocks PRs containing live, validated credentials
- One-off repo/S3/Jira/Confluence audits for leaked secrets
- Importing and triaging existing Gitleaks/TruffleHog scans in one viewer

## Product Opportunities
Embeddable as a scan capability inside the MSSP security admin-portal SaaS or as a PTaaS deliverable — the live-validation step is the part worth highlighting to clients over a plain regex scanner. Could be white-labeled as a client-facing secret-exposure report generator.

## Agent / Automation Opportunities
CLI-first with JSON/SARIF/TOON/HTML output and webhook alerting (Slack, Teams, Discord, Mattermost, Google Chat, generic HTTPS) — trivial to wrap as a CI step or an agent tool that gates merges or files tickets on findings.

## Integration
Single Rust binary or Docker image, CLI-driven. Scan-target integrations (GitHub, GitLab, S3, etc.) are built in — no glue code needed for the common cases.

## Architecture Notes
Multithreaded, Hyperscan/Vectorscan-powered scanning built for large codebases. Detector catalog is sourced in part from Betterleaks and Google OSV-SCALIBR's Veles detectors rather than reinvented from scratch — a reasonable way to keep pace with an ever-changing set of secret formats.

## Maturity
Mature: MongoDB-sponsored, v2.0.0 released 2026-08-23, wide integration matrix, active development (pushed 2026-08-30).

## License
Apache-2.0. No restrictions on commercial use, redistribution, or embedding.

## Alternatives
Gitleaks, TruffleHog, detect-secrets, GitGuardian (closed-source SaaS).

## Risks / Limitations
- Rust codebase — contributing fixes requires Rust, outside the primary stack
- Live validation calls out to provider APIs; scanning needs appropriate network egress and rate-limit awareness

## Recommendation
USE NOW — low-effort CI addition with a genuine differentiator (live validation) over the scanners already well known in this space.

## Change History
### 2026-08-30
Initial discovery and review.

### 2026-09-21
Meaningful update: v2.5.0 changes a default behavior — `scan --branch <ref>` now scans
all reachable Git history by default instead of just the branch tip, surfacing secrets
that were committed and later deleted (previously required an explicit flag). This
meaningfully increases what a routine CI scan catches, at the cost of longer scan times on
large repos. Does not change the USE NOW recommendation.

### 2026-09-28
Meaningful update: v2.6.0 added opt-in scanning of GitHub gists plus GitLab and Bitbucket
Cloud snippets (with full history), and cut peak scan memory by replacing the Bloom
prefilter with exact-digest dedup plus an opt-in `--disk-offload` mode. v2.7.0 added opt-in
bounded verification for ambiguous credentials (AWS, BrowserStack, ClickHouse Cloud,
MongoDB Atlas, PlanetScale, Razorpay, Wiz) — tries a small number of candidate pairings
within a time budget instead of reporting unverifiable noise. Genuine expansion of scan
surface beyond git repos, not a routine patch. Does not change the USE NOW recommendation.

### 2026-12-07
Meaningful update: v2.13.0->v2.20.0 added explicit, credential-scoped revocation for
Notion OAuth, Resend, Twilio key SIDs, Vercel AI Gateway, GCP API keys, Anthropic ordinary
keys, OpenAI project/admin keys, and GitHub App user tokens (owner-ID actions are
operator-assisted); embedded connection-string password detection rules (PostgreSQL/
MySQL/MariaDB/JDBC); and added Betterleaks v2 validation/analysis/revocation support.
This moves Kingfisher from pure detection toward detect-and-revoke for a growing set of
providers — a real capability expansion, not a patch bump. Score 8.4->8.5. Does not
change the USE NOW recommendation.
