# OntoPoc

## Summary
OntoPoc is an "ontology backbone" platform (Python/Node, AGPL-3.0) that sits between an organization's tables/documents and the AI that answers questions from them. Every definition, rule, and relation is tied to its source and a named human confirmer, versioned against the data it reads. Questions resting on an unconfirmed definition are refused outright — "the language model was not called" — rather than answered from a guessed or stale meaning.

## Why I Should Care
This is the architecture, not the product, that's worth the attention: most RAG/agent setups will confidently answer from whatever context happens to be retrieved, with no distinction between "a human verified this means X" and "the model guessed X." OntoPoc's core mechanism — code-checked evidence citations, two-person confirmation, and automatic re-review when underlying data changes — is a concrete pattern for building any agent-facing data layer that needs to refuse rather than hallucinate.

## Problems It Can Remove
Nothing at its current alpha stage — this is firmly a "study the idea" entry, not a "replace something" entry.

## Practical Uses
- Studying the refusal-on-unconfirmed-definition pattern for any internal tool where an agent answers business questions from a semantic/metrics layer.
- Reference for "change reach" design — when a dataset gets a new version, every confirmed definition that reads it is automatically flagged for re-review, with what depends on it shown before the change is approved.
- The MCP tool design (`list_unconfirmed`, `definition_standing`, `ontopoc_query`) is a reusable pattern for exposing a governed, permissioned view of structured business data to an agent, as opposed to raw database access.

## Product Opportunities
If the trust-layer pattern (evidence + confirmer + version-aware re-review + refusal) proves out, it's a pattern worth borrowing for a narrower internal tool — e.g. a lightweight "confirmed facts only" layer in front of an internal support or ops agent — without adopting OntoPoc itself.

## Agent / Automation Opportunities
MCP server with scoped, per-person tokens and eleven read tools, each respecting what that person may see; `ask`/`call_function` keep an audit record of every agent call. An agent is explicitly limited to at most 3 read-only queries per user action, with every step traced — a concrete rate/scope-limiting pattern for agent-to-data access.

## Integration
One-shot shell script (`ontopoc-start.sh`) or manual Python 3.11+ / Node 22+ setup; self-hosted only, data stored locally (`~/.ontopoc/data`). Integration effort: **High** — this is a full platform (accounts, roles, pipelines, MCP server) to stand up and operate, not a library to embed.

## Architecture Notes
Layered model: sources → datasets → pipelines → object types/relations/rules/actions → Q&A/agents over MCP. Three properties enforced across all layers: every item has evidence and a named confirmer (code-checked against source rows/documents); changes propagate — a new data version or a replaced cited document sends every dependent confirmed definition back for re-review; and anything rest on an unconfirmed definition is refused, with the refusal itself treated as a first-class, recorded answer rather than an error.

## Maturity
Alpha — created 2026-08-29 (~3.5 months old), 205 stars / 18 forks / 12 subscribers (a real organic-interest signal for an alpha project). The README states plainly: "So far the author is the only user, and it has only been run on macOS." Treat all claims as unvalidated at production scale.

## License
**AGPL-3.0 — flagged loudly.** Versions up to and including v0.2.0 were MIT; the switch to AGPL-3.0 happened at v0.2.0 or after, with a commercial-license option offered separately (see the project's NOTICE.md). Any self-hosted or embedded use beyond evaluation needs this checked against his commercial-product plans.

## Alternatives
Commercial semantic-layer/ontology platforms (dbt Semantic Layer, Cube, data catalogs with governance features) — OntoPoc's FAQ explicitly distinguishes itself: a semantic layer defines metrics, OntoPoc additionally records who confirmed each definition and on which data version, and stops the AI from using a definition once the underlying data moves.

## Risks / Limitations
- Explicitly alpha, single-user-tested, macOS-only validation.
- AGPL-3.0 licensing is a real constraint for any commercial embedding without a paid license.
- Handles at most 500,000 rows / ~200MB per data pull — not built for scale.
- High setup/operational complexity relative to its current maturity.

## Recommendation
STUDY — the confirmation-gate/refusal architecture is a genuinely useful pattern to borrow for agent-facing data access, independent of whether OntoPoc itself is ever deployed. Revisit for direct use only after it has users beyond its own author.

## Change History
### 2026-12-15
Initial discovery and review. Slot 7 (experimental projects and hidden gems) run.
