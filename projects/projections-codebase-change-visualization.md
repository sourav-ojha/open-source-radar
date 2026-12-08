# Projections

## Summary
An early-stage research prototype from GitHub Next: a framework for building repeatable, customizable "projections" of a codebase — at a point in time (e.g. a commit) or across a change (e.g. a pull request) — via an extractor → comparator → renderer pipeline. Built-ins cover public-API breaking changes, CI pipeline DAG diffs, security-policy diffs, database schemas, dependency-injection graphs, infra plans, and more.

## Why I Should Care
"There's simply too much code to actually read it line by line" (the README's own framing) is the exact problem with reviewing a large PR or understanding an unfamiliar codebase quickly. Projections is an architectural answer to that — a generalized, deterministic-by-default way to turn a diff into the specific representation that matters (API surface, pipeline change, policy change) instead of raw text.

## Problems It Can Remove
Hand-rolled, one-off scripts for "show me what changed in the API surface" or "diff this CI pipeline" or "diff this security policy" that most teams write once, badly, for a single use case and never generalize.

## Practical Uses
- Show exactly which public API signatures a PR breaks, instead of asking a reviewer to infer it from a diff.
- Visualize how a PR changes a CI pipeline's stage dependencies as a DAG diff.
- Diff a runtime security policy (the README's own example uses a Tetragon-style ruleset) in a form that shows what behavior actually changed.
- Track database schema or dependency-injection graph drift across commits over time.

## Product Opportunities
The extractor/comparator/renderer split is a reusable template for a "structured diff" feature inside an internal admin or audit portal — e.g. visualizing permission or policy changes in an MSSP admin-portal SaaS — instead of showing a raw JSON diff to an operator.

## Agent / Automation Opportunities
Designed from the start to be configured by a coding agent: the README's own quick-start is literally a prompt telling an agent to read `SETUP.md` and implement project-specific projections, then show them in the viewer. A concrete, working example of handing repo-specific tool configuration to an agent rather than hand-writing it — worth studying for how to design other tools the same way.

## Integration
Installation: clone and configure per-project; the extractor can be written in any language and run on compute you control (CI or a dev machine). The comparator is a built-in default or custom CEL (Common Expression Language) rules. The renderer is a React app that runs in a browser.
Interfaces: CLI/scripts (extractor), CEL rules (comparator), browser viewer (renderer).
Integration effort: **Medium** — there's no zero-config "it just works" mode; getting a useful projection out of it means writing or adapting an extractor for your own codebase's conventions, even with built-ins to start from.

## Architecture Notes
Three-part pipeline: an **Extractor** produces a static JSON representation of the system (any language, any tooling, runs where you control compute); a **Comparator** diffs two extractions (a default implementation or custom CEL rules); a **Renderer** displays extractions and comparisons in a browser (built in React). Determinism is "strongly recommended but not enforced" — generative aspects are explicitly allowed when useful, which is an interesting middle ground between fully-deterministic static analysis and LLM-generated summaries.

## Maturity
Experimental. The README states plainly: "Projections is an early prototype, pre-1.0. Features are incomplete, breaking changes are basically guaranteed." Created 2026-11-14 (about three weeks old at review), 267 stars, 9 forks, 1 subscriber, 29 open issues. Confirmed as an official GitHub Next project via the `githubnext` GitHub org, not inferred from README branding alone.

## License
MIT, confirmed via GitHub API.

## Alternatives
- Hand-rolled dependency-graph or schema-diff scripts per project — exactly what Projections tries to generalize into reusable pieces.
- PatchScope (catalogued this same run) — narrower and more mature: fixed, rule-based risk flags (breaking changes, credential leaks, destructive SQL) rather than a general visualization framework; complementary, not competing.

## Risks / Limitations
- Explicitly pre-1.0 per the README itself — expect breaking changes and incomplete documentation.
- 1 subscriber and 29 open issues against 267 stars on a one-month-old repo — early, with a low track record despite the credible official source.
- Determinism for custom extractors is a recommendation, not an enforced property — a poorly written extractor could produce a misleading projection and no one would be warned.

## Recommendation
STUDY — the extractor/comparator/renderer architecture and the "let an agent configure this tool for your repo" setup pattern are worth learning from now; actually depending on it for day-to-day review is premature given its own pre-1.0 disclaimer.

## Change History
### 2026-12-08
First discovered and reviewed. Rotation slot 7 (experimental projects and hidden gems), surfaced via GitHub search/repositories topic:developer-tools query sorted by recent update.
