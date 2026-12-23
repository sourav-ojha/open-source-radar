# anti-slop

## Summary
A rulebook plus 7 modular skills (`npx antislop-ai`) an AI coding agent reads before/during/after
generating UI, copy, or code, to filter out generic "AI slop" output: 40 rules across 3 tiers,
WCAG-checked archetypes, a mandatory evidence-gate ("Delivery Gate") that scores the result, and
exporters/checks tuned specifically for Tailwind v4 and shadcn/ui.

## Why I Should Care
Targets the exact stack he already uses (React, Tailwind, shadcn). Turns a vague "make it not look like
AI slop" instruction into codified, scored rules an agent can actually follow, and that a CI gate can
check mechanically rather than by eyeballing.

## Problems It Can Remove
Generic, template-obviously-AI-generated UI and copy coming out of Claude Code/Cursor sessions; manual,
unversioned design-system reminders repeated in every prompt.

## Practical Uses
- Add as a skill before asking an agent to build or edit a UI component in a React+Tailwind+shadcn
  codebase.
- Run the Delivery Gate check in CI on any PR containing AI-generated UI/copy before merge.
- Use the copywriting/accessibility/mobile/code rule tiers independently when only one concern matters.
- Standalone single-file edition (`antislop.md`) for projects that don't want the full skill bundle.

## Product Opportunities
None directly — this is a dev-tooling quality gate, not a product building block.

## Agent / Automation Opportunities
Packaged specifically as agent skills, not a human style guide, with `--mode` persistence across a
multi-turn agent session (during vs. after usage modes).

## Integration
`npx antislop-ai` or drop-in skill files for Claude Code/Codex/Cursor and others. Node.js 20.12+
required. Low effort — no build step, no infra.

## Architecture Notes
Three-tier rule structure (copy / accessibility / mobile / code), a `DESIGN.md` direction file
("filter, not a style guide"), and a scored Delivery Gate rather than pass/fail linting. The project
explicitly frames itself as a filter layered on top of a design-system choice, not a replacement for one.

## Maturity
Emerging but already trending: created 2026-08-07 (4.5 months old), v4.1.5, 11,784 stars, 778 forks,
28 subscribers. Carries Trendshift daily/weekly/monthly trending badges and an active Discord. Genuinely
broad adoption signal, not an inflated-engagement pattern.

## License
MIT. No restrictions.

## Alternatives
Generic ESLint/stylelint/a11y linters check syntax, not "does this look AI-generated." Hand-written
design-system constraints in `CLAUDE.md` are unversioned and have no scoring gate. **mocasus/unprompted**
is a near-identical, much younger competitor — see Risks below and the 2026-12-23 daily digest for the
plagiarism dispute between the two; anti-slop is the original and better-established of the two.

## Risks / Limitations
The ruleset is opinionated and may need tuning against an already-established design system rather than a
from-scratch build. The niche is fast-moving and contentious — a plagiarism dispute already surfaced
from a same-week competitor (mocasus/unprompted), suggesting more clones are likely to appear.

## Recommendation
PROTOTYPE — trial it as a skill on one active frontend project before making it a standing part of the
agent workflow; check its rule tuning against the existing shadcn-based design system first.

## Change History
### 2026-12-23
First reviewed and catalogued, alongside its accused clone (mocasus/unprompted, rejected — see daily
digest 2026-12-23).
