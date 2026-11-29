# DayOtter

## Summary
A self-hosted, AI-native scheduling platform that unifies Google, Microsoft 365, Apple (CalDAV), and generic ICS calendars into one conflict-aware availability surface behind a single booking link. A built-in confirm-first AI assistant ("Otter"), reachable via the app, voice, or WhatsApp/SMS, drafts bookings, protects focus time, and handles rescheduling — but never changes a calendar without explicit approval. TypeScript, AGPL-3.0.

## Why I Should Care
Multi-calendar unification is a real feature gap neither of the already-catalogued lean Calendly clones (Calnode, calit) cover — both manage a single calendar source. Anyone juggling a personal account, a work account, and client calendars has exactly this problem. The AI assistant's confirm-first design (drafts, never executes without approval) is the correct trust model for anything with write access to a calendar.

## Problems It Can Remove
- Double-booking across personal/work/client calendars that a single-calendar scheduling tool can't catch.
- Manual back-and-forth rescheduling — handled via natural language, including over WhatsApp/SMS.
- A Calendly or Motion subscription.

## Practical Uses
- A single booking link for client-facing or sales calls (PTaaS scoping calls, MSSP sales calls) that stays conflict-aware across every calendar involved.
- Team round-robin booking for a small sales or support team.
- Natural-language rescheduling instead of manual calendar editing.

## Product Opportunities
Could be embedded as the scheduling layer behind client-facing booking flows where both Sourav and the client juggle multiple calendar accounts — a scenario generic single-calendar booking tools don't handle well.

## Agent / Automation Opportunities
The built-in assistant is itself an agent pattern worth studying: it drafts calendar actions from natural language (app, voice, WhatsApp, SMS) and requires explicit human confirmation before any write — a concrete reference for "agent proposes, human approves" applied to a system with real side effects.

## Integration
Docker, self-hosted "in one command" per the README. Setup work is mostly calendar-provider OAuth (Google, Microsoft 365, Apple). **Integration effort: Medium.**

## Architecture Notes
TypeScript throughout. Positions itself explicitly against Cal.com's 2026 move to closed-source (documented in its own `docs/COMPARISON.md`) and against closed Calendly/Motion. No deep architecture doc found beyond the README at review time.

## Maturity
Emerging. Created 2026-07-10, 52 stars, 9 forks, 1 subscriber, latest release v0.5.0 (2026-10-06). Small, early-stage project — pre-1.0, breaking changes plausible.

## License
AGPL-3.0, confirmed via GitHub API license field, matching the README's own badge. Flagged per AGENT.md §14 for any hosted/modified redistribution.

## Alternatives
Cal.com (went closed-source in 2026, per the project's own comparison doc), Calendly (closed SaaS), Motion (closed SaaS, AI scheduling), Calnode (already catalogued, single Go binary, no multi-calendar unification), asm0dey/calit (previously evaluated, Quarkus-based, no multi-calendar unification). DayOtter's distinguishing bet is genuine multi-calendar unification plus a confirm-first AI layer, at the cost of being the least mature of the group.

## Risks / Limitations
- Early-stage (v0.5.0, 52 stars, 1 subscriber) — small team, limited external validation so far.
- AGPL-3.0.
- The WhatsApp/SMS assistant channel implies a third-party messaging integration (Twilio-class) as an extra operational dependency beyond the core app.

## Recommendation
PROTOTYPE — the multi-calendar unification angle is genuinely differentiated; worth a small real trial (e.g. a client-booking page) before depending on it, given its early stage.

## Change History
### 2026-11-29
Discovered and reviewed during the slot-5 run. Previously seen in an earlier run's discovery pass (listed in `evaluated_repos`) but not catalogued and not rejected. GitHub API confirmed: AGPL-3.0, 52 stars, 9 forks, created 2026-07-10, latest release v0.5.0 (2026-10-06), archived: false. README read for feature set and competitive positioning.
