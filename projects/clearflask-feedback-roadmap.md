# ClearFlask

## Summary
A self-hostable product feedback, roadmap, and changelog platform — an alternative to Canny and UserVoice. Spring Boot backend, React frontend, MySQL or DynamoDB for storage, Elasticsearch for search/ranking. Deployable via Docker, Kubernetes, or a one-click Railway button. Mature (first commit 2021), Apache-2.0.

## Why I Should Care
It covers the same niche as the already-catalogued Quackback, but under Apache-2.0 instead of Quackback's AGPL-3.0 — which matters specifically because the goal here is embedding things in commercial products. Apache-2.0 removes the obligation to release source for a modified, network-exposed deployment. It's also five years more mature, with a one-click Railway deploy path and a built-in roadmap/changelog view, not just a feedback inbox.

## Problems It Can Remove
- A Canny or UserVoice subscription for collecting and prioritizing product feedback.
- Hand-building a public roadmap/changelog page tied to internal feature-request voting.

## Practical Uses
- A branded feedback/roadmap board for a product.
- A client-facing feature-request intake board for the MSSP admin-portal SaaS or PTaaS partnership.
- Internal prioritization board fed by support tickets, gated or public voting.
- A changelog page auto-populated from completed roadmap items.

## Product Opportunities
White-label as a bundled feedback module inside a vertical SaaS product instead of integrating a third-party widget. The self-hosted + Apache-2.0 combination makes "feedback board as a built-in feature" viable without a licensing conversation.

## Agent / Automation Opportunities
None found beyond its own REST API and webhooks — no MCP server or agent-specific tooling in the current codebase.

## Integration
Docker, Kubernetes, or a one-click Railway deploy (API server, SSR frontend, MariaDB, no custom domain required). Needs MySQL/DynamoDB plus Elasticsearch, which is heavier than a typical single-service Node deployment. **Integration effort: Medium.**

## Architecture Notes
Java/Spring Boot backend with a React SSR frontend; Elasticsearch handles feedback search, deduplication-adjacent ranking, and the voting/roadmap views. Supports both a self-managed MySQL backend and a DynamoDB-backed mode for AWS-native deployments — relevant given the existing AWS footprint (RDS/EC2/ECR/etc.).

## Maturity
Mature. Active since 2021-08-03, 453 stars, 46 forks, 7 subscribers, CI configured, latest tagged release 2.7.4 (2026-11-27).

## License
Apache-2.0, confirmed via the GitHub API license field (the README's license badge links to a COPYING file). No restriction on commercial use, white-labeling, or offering the self-hosted instance as part of a paid product.

## Alternatives
Canny (closed SaaS), UserVoice (closed SaaS), Fider (mainstream, AGPL-3.0, simpler feature set), Quackback (already catalogued here, AGPL-3.0). ClearFlask's distinguishing bet is a more permissive license plus greater maturity, at the cost of a heavier Java/Elasticsearch stack.

## Risks / Limitations
- Heavier operational footprint than Quackback: Java/Spring plus an Elasticsearch dependency versus a lighter Node-style stack.
- Smaller community than the closed-SaaS incumbents it replaces — worth checking maintenance cadence before depending on it for a client-facing feature.

## Recommendation
PROTOTYPE — the license and maturity advantage over Quackback is real; worth standing up self-hosted for a real feedback-board use case before committing to it for a client-facing product.

## Change History
### 2026-11-29
Discovered and reviewed during the slot-5 (self-hosted SaaS alternatives, productivity) run. GitHub API confirmed: Apache-2.0, 453 stars, 46 forks, created 2021-08-03, latest release 2.7.4 (2026-11-27), archived: false. README confirms Docker/Kubernetes/Railway self-hosting paths and positions the project against Canny and UserVoice.
