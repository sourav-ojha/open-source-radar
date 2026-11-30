# MoleSignal

## Summary
Self-hostable observability and incident response in one Rust binary. Logs, metrics,
traces, RUM, profiles, and synthetics share one Parquet/Tantivy storage layer and query
engine, feeding directly into on-call, escalation, status pages, postmortems, and a
built-in, permission-gated AI SRE agent (Mole Agent).

## Why I Should Care
Unifies the two halves of operational tooling — telemetry and incident response — that
are normally stitched together from 4-5 separate tools (Prometheus, Grafana, Loki,
Alertmanager, plus a separate on-call product), in a single self-hosted binary with an
AI agent layered directly on top rather than bolted on afterward.

## Problems It Can Remove
A pieced-together Prometheus + Grafana + Loki + Alertmanager + on-call-tool stack for a
small team without a dedicated observability function; a Datadog/PagerDuty SaaS bill for
internal MSSP ops tooling.

## Practical Uses
- Replace a pieced-together observability stack with one deployable binary
- Point an existing OpenTelemetry Collector pipeline at it with a single added exporter,
  no app-side changes
- Run on-call schedules, escalation policies, and status pages for internal MSSP ops
  without a PagerDuty/Opsgenie subscription
- Let an AI agent investigate incidents (hypotheses + evidence + root-cause writeup)
  within the platform's own permission model instead of a generic chatbot with broad
  access
- Migrate existing on-call schedules from PagerDuty/Opsgenie via JSON import with a
  preview step before anything is written

## Product Opportunities
Could become the internal observability+incident backbone for the MSSP
security-admin-portal's own operations, replacing multiple SaaS line items with one
self-hosted system.

## Agent / Automation Opportunities
Mole Agent is a built-in AI SRE with per-tool risk-based execution modes (automatic /
confirm in chat / single approval / dual approval), bring-your-own model (OpenAI,
Anthropic, or any OpenAI-compatible endpoint, settable per-org token budget),
org/team/person-scoped skills installable from Git repositories, and external MCP
servers for additional tools. A genuinely agent-native design rather than a chatbot
added on top of an existing product.

## Integration
Docker Compose (`--profile standalone` or `--profile multirole` to split by role), a
Helm chart (`oci://ghcr.io/molesignal/charts/molesignal`), Kubernetes manifests, or
Linux binaries + a systemd unit. One process runs every role by default; split by role
only when scaling requires it. Medium effort — straightforward to start, but real value
requires wiring OTel/Prometheus/Loki intake and SSO, not a one-command setup.

## Architecture Notes
A write is acknowledged once its WAL record lands in object storage, then flushed to
Parquet + Tantivy indexes from an in-memory buffer — no node keeps acknowledged data on
local disk, so any node can be replaced. Queries merge flushed files with what's still
buffered. The web UI is compiled into the binary, so there's no separate frontend to
deploy.

## Maturity
Experimental. Created 2026-08-05 (~4 months old), 5 stars, 0 subscribers, only 2 visible
contributors (1 human at 181 commits, 1 bot). Claims an enterprise-depth feature set
(SSO/SAML/LDAP, field-level governance, 40+ data source integrations) that is unusually
broad for the team size and age — treat every specific claim as unverified until tried
hands-on. Related repos (Helm chart, CLI, browser-RUM SDK, Flutter-RUM SDK) suggest a
deliberate product suite rather than a single throwaway repo, which partially offsets
the thin-contributor-count risk.

## License
Apache-2.0, confirmed via repository LICENSE file. Permissive, no network-copyleft
caveat — notably more commercial-friendly than several incident-management alternatives
in this catalog that sit under AGPL or Elastic License 2.0.

## Alternatives
SigNoz, OpenObserve, Highlight.io (observability-only, need a separate on-call/incident
tool); Grafana OnCall or the already-catalogued IncidentRelay (incident-only, need
separate telemetry); Better Stack, Datadog (hosted SaaS). MoleSignal's distinction is
doing both halves in one system with a shared query layer across signal types.

## Risks / Limitations
- Only 2 visible contributors and ~4 months old claiming an enterprise-depth feature set
  — verify each capability actually works as documented before trusting it with
  production alerting
- 5 stars / 0 subscribers at time of review — essentially no independent validation yet
- No independent security audit mentioned for the AI agent's approval-gating, despite it
  being positioned as a safety feature
- Unusual date-based version scheme (v26.4.0.0) makes release cadence/stability harder
  to judge at a glance

## Recommendation
PROTOTYPE — worth a hands-on trial for personal/internal use given the architecture, but
not yet something to point production alerting at without verifying the claimed feature
set directly.

## Change History
### 2026-11-30
Initial discovery and review.
