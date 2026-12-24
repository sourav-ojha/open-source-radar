# Mailbox (benethos-hub)

## Summary
Mailbox is a self-hosted mail gateway split into five packages: a service that holds
credentials and connects to IMAP/SMTP, Microsoft Graph, JMAP, POP3 and Gmail accounts
behind one uniform REST API; a Python client for that API; an MCP server built on the
client so AI assistants (Claude, etc.) can read/search/move/forward mail; and small
scoped agents that answer narrow mail questions. Every caller (script, app, assistant,
agent) gets its own token scoped to specific accounts and operations — none of them
hold provider credentials directly.

## Why I Should Care
It solves the "every mail provider speaks a different dialect, and every integration
has to learn all of them and be handed the passwords" problem once, centrally, instead
of per-tool. The capability-scoped-token model (an AI assistant gets exactly the
accounts/operations it was granted, nothing more) is the right shape for letting an
agent touch a real mailbox without handing it raw IMAP/Gmail credentials.

## Problems It Can Remove
- Per-integration IMAP/Graph/JMAP/Gmail client code for anything that needs to read or
  act on mail across more than one provider.
- The all-or-nothing credential exposure of handing an AI agent a mail app password
  directly.
- Building a change-feed/webhook layer to notice new mail from multiple providers.

## Practical Uses
- Point Claude (via the MCP server) at a scoped token to triage, tag, and forward
  invoices from a specific sender without exposing the full mailbox.
- A single REST integration point for an app that needs to read mail across a personal
  Gmail account and a company Microsoft 365 mailbox.
- Scripted automation ("forward today's invoices to the tax advisor") via the Python
  client instead of bespoke IMAP scripting.
- Signed webhooks notifying other systems of mailbox changes.

## Product Opportunities
The scoped-token-per-caller model is a reusable pattern worth studying for any product
feature that lets an AI agent act on a user's connected account (mail or otherwise)
without over-granting access.

## Agent / Automation Opportunities
Purpose-built for this: `mailbox-mcp` is the primary intended agent interface, and
`mailbox-agents` ships small narrow-question agents (e.g. "what's the amount and due
date on this invoice attachment") on top of the same client used by scripts.

## Integration
Five PyPI packages (`benethos-mailbox-service`, `-client`, `-mcp`, `-agents`,
`-common`) plus matching container images on ghcr.io. The service runs on your own
machine/server; everything else talks to it over REST. Integration effort: **Medium**
— standing up the service and connecting each mail provider (OAuth for Microsoft/Gmail,
IMAP credentials otherwise) is more setup than a single-binary tool, but each piece is
independently documented and containerized.

## Architecture Notes
Strict separation between the credential-holding service and every consumer (client,
MCP server, agents) — none of the latter ever sees a provider password/token directly,
only a scoped service-issued token. This is the same shape as an OAuth-token-broker
sitting in front of third-party APIs, applied specifically to mail protocols.

## Maturity
Beta (self-labeled), v0.19.0. Created 2026-09-25, 9 stars, solo-maintained (1,069
commits from one account plus dependabot), MIT. All five packages confirmed live on
PyPI. The README is explicit that breaking API/config changes are still possible and
will be announced in the changelog — an honest maturity signal rather than an
overclaim.

## License
MIT. No commercial-use restrictions.

## Alternatives
Direct IMAP/Graph API integration per provider (the status quo), hosted email APIs
(Postmark, SendGrid — sending-focused, not a unified inbox-reading gateway). Mailbox's
distinction is being a read/act gateway across multiple existing personal/company
mailboxes rather than a transactional-sending API.

## Risks / Limitations
- Solo-maintained, 9 stars, 6 months old — real risk the project stalls before the
  "beta" label becomes "stable."
- OAuth setup per provider (Microsoft Graph, Gmail) adds real integration overhead
  beyond the Docker-and-go story of a single-binary tool.
- Granting any system broad mailbox access, even scoped, is a meaningfully sensitive
  trust boundary — review the token-scoping model carefully before connecting a
  primary mailbox.

## Recommendation
PROTOTYPE — the credential-isolation design is worth testing with a low-stakes
secondary mailbox before deciding whether to trust it with anything sensitive; too
early and too thinly maintained for anything business-critical yet.

## Change History
### 2026-12-24
Initial discovery and review. Slot 2 (product infrastructure, APIs, backend components) run.
