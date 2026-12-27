# wacrm (Fabula CRM)

## Summary
An open-core, MIT-licensed self-hosted CRM built specifically around the official WhatsApp
Business Cloud API: shared inbox, pipelines, broadcasts, no-code automations, and a
bring-your-own-key AI reply assistant with hybrid retrieval over a knowledge base. The repo
is explicitly "the product" — fork it to run your own instance — with a managed/hosted
version sold separately as Fabula CRM (formerly wacrm.tech).

## Why I Should Care
WhatsApp-first sales/support is a real gap in the usual self-hosted CRM lineup (most are
email/web-form-centric). This ships a complete shared-inbox + pipeline + broadcast stack
on a stack I already use (Next.js 16 + Supabase/Postgres), with a genuinely honest
comparison table against Kommo/Trengo/Chatwoot/respond.io/WATI rather than vague marketing
claims.

## Problems It Can Remove
Replaces a per-seat hosted WhatsApp CRM (Kommo, Trengo, WATI, respond.io) for a small
business or client project, and removes the usual vendor lock-in of "your conversation
data lives in someone else's cloud."

## Practical Uses
- Self-host as a WhatsApp-based sales/support inbox for a small business or client,
  keeping data in an owned Supabase project.
- Use the no-code automation builder for lead-routing or FAQ auto-replies without writing
  a custom bot.
- Fork and rebrand as a white-labeled offering — the README explicitly designs for this
  ("fork it, brand it, host it").
- Study the "official WhatsApp Business API + knowledge-base-grounded AI reply" pipeline
  (Postgres full-text or pgvector semantic retrieval) as a pattern for any support-chat
  feature.

## Product Opportunities
The open-core split itself is a reusable business-model reference: MIT core repo, same
codebase, managed/hosted version sold separately at fabulacrm.tech — relevant as a direct
comparison point for Sourav's own SaaS/MSSP offerings.

## Agent / Automation Opportunities
BYO OpenAI/Anthropic key AI reply assistant with a capped, human-handoff-aware auto-reply
bot; no MCP server mentioned. Automation builder (triggers, conditional branches, waits,
webhooks) is usable as integration glue independent of the AI features.

## Integration
Next.js 16 + Supabase (Postgres + Auth); one-click deploy button for Hostinger, standard
`git clone`/self-host otherwise. **Integration effort: Low-Medium** — Supabase dependency
is an extra piece of infra beyond a plain Postgres instance if not already using Supabase.

## Architecture Notes
Account-scoped multi-seat model (owner/admin/agent/viewer roles) that still works as a
zero-setup single-user install; hybrid retrieval (Postgres full-text, optional pgvector
semantic search when an embeddings key is configured) for the knowledge-base-grounded AI
replies.

## Maturity
Active and real: created 2026-04-16, 5,230 stars, 8,342 forks (high because the project is
explicitly designed to be forked/rebranded as a template, not organic virality), 45
subscribers, 10+ distinct human contributors beyond the primary author, issue tracker shows
varied real-world bug reports (AI handoff going silent, MongoDB migration requests, Greek
language support) rather than a solo-author pattern.

## License
MIT on the open-source repo. The hosted/managed Fabula CRM offering is a separate
commercial product built on the same codebase — standard open-core, not a license
restriction on the repo itself.

## Alternatives
Chatwoot (broader omnichannel, already closer to mainstream/known), Kommo/Trengo/WATI/
respond.io (proprietary SaaS this replaces). wacrm's distinction is being purpose-built
around the official WhatsApp Cloud API specifically, with an honest, sourced comparison to
each, rather than WhatsApp being one channel among many in a general inbox tool.

## Risks / Limitations
- Supabase dependency adds an extra managed-infra piece if not already adopted.
- Official WhatsApp Business API setup (Meta Business verification, approved templates) is
  its own non-trivial onboarding cost, independent of this tool's quality.
- Primary author holds the large majority of commits (862 of the sampled top-10
  contributors' total); meaningful but not sole community involvement.

## Recommendation
**PROTOTYPE** — worth standing up for a WhatsApp-centric client or side-project use case;
the Supabase dependency and WhatsApp Business API onboarding are the real integration
costs, not the codebase itself.

## Change History
### 2026-12-27
Initial discovery and review (slot 5: self-hosted SaaS alternatives, productivity).
