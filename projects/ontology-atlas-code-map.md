# Ontology Atlas

## Summary
A desktop app (Tauri/Rust + React, signed/notarized macOS build, Linux .deb/rpm/AppImage,
Windows beta) that keeps a Markdown map of what a codebase's parts are for, what depends
on what, and what nobody has documented yet — one Markdown file per "concept" under an
`atlas/` folder, versioned and reviewed in Git alongside the code. A coding agent reads
the map over MCP before a task and proposes updates as a reviewable Markdown diff after.
MIT, full source included (app, MCP server, docs all in the one repo).

## Why I Should Care
The "give an agent persistent context about a codebase" niche is saturated in this
catalog (ctx, Headroom, mcp-memory-service and the repeated same-day waves of thin
memory-store clones already rejected). Ontology Atlas is differentiated by scope rather
than claiming a new storage mechanism: it ships a real visual map (a "Neural" clustered
view and a "Flat" view of the same concepts), traces Git commits to the concepts they
touched, tracks which cited wiki pages still match their source document, and is honest
about what it doesn't know — an undocumented relationship shows as unknown, not as safe.
It also publishes its own differentiation doc (`atlas-compared.md`) against a code graph,
a wiki, Obsidian, and `CLAUDE.md`, which is a stronger signal of self-awareness than most
entrants in this niche.

## Problems It Can Remove
Removes the recurring "re-explain the architecture to the agent" tax on a codebase that
changes faster than any one person's mental model of it, and gives a second CTO-track use
on top of that: a living architecture record for a growing product rather than a wiki page
nobody updates after month two.

## Practical Uses
- Keep a living map of a MERN/NestJS service's domains and capabilities that an agent
  reads before starting a task, instead of re-deriving the architecture from source every
  session.
- Review an agent's proposed documentation updates as a Git diff before merging, the same
  way code review works.
- Trace which concepts a given day's merged PRs touched, for a retro or an onboarding doc.
- Point it at customer-facing documentation sources and get cited wiki pages plus a
  staleness check against the source.

## Product Opportunities
None directly — this is an internal engineering-productivity tool rather than a
component to embed in a product.

## Agent / Automation Opportunities
Ships an MCP server that Claude Code, Codex, Cursor, and Antigravity can all connect to
directly. On Linux x64 and the signed macOS build, the MCP server lives inside the app;
elsewhere (Arm Linux, Intel Mac) it has to be built and run standalone from source.

## Integration
Desktop app install for the full map/visualization experience (macOS Apple Silicon,
Linux x64, Windows beta); a source-built Rust MCP server alone works cross-platform for
agent connectivity without the GUI. Medium integration effort — it's an app to adopt and
a folder convention (`atlas/`) to maintain, not a drop-in library.

## Architecture Notes
Every Markdown file with `kind:` frontmatter is a concept — project, domain, capability,
or element — identified by a stable `uid` independent of its current `slug`/path. Agent
edits apply as Markdown diffs that a human keeps, corrects, or reverts, never silently.
Git commits are attributed back to the concepts they changed via the same frontmatter
linkage, giving a "what did we actually change under domain X this week" view for free.

## Maturity
Emerging but polished for its age. Created April 2026, v2.11.2 by December. 181 stars,
25 forks, 3 subscribers, 2 open issues. Multi-platform native builds with real
signing/notarization rather than an unsigned side-project binary.

## License
MIT across the whole repo (app, MCP server, docs) — confirmed via the LICENSE file, not
inferred from GitHub's reported license.

## Alternatives
ctx, Headroom, mcp-memory-service, and the broader agent-memory/context wave already
tracked in this catalog — all simpler flat memory stores rather than a structured,
versioned, visually-mapped ontology with Git-commit tracing.

## Risks / Limitations
No app build for Intel Mac or Arm Linux (MCP-server-only path on those platforms).
Windows build is an unsigned beta. Adopting this means maintaining a second artifact
(the `atlas/` folder) alongside the code, which only pays off if it's actually kept
current — the same discipline problem every architecture-documentation tool has.

## Recommendation
PROTOTYPE — worth running on one real repository to see whether the map stays accurate
enough to trust, given how many similar-sounding tools in this niche have not held up.

## Change History
### 2026-12-12
Initial discovery and review.
