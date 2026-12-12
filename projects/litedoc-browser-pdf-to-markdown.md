# LiteDoc

## Summary
A 100% client-side, browser-based PDF-to-Markdown converter. Drop a PDF into the page,
get Markdown out (headings, tables, nested lists, page markers, figures) — nothing is
uploaded anywhere, nothing to install, no cost. MIT.

## Why I Should Care
Sometimes the job really is "turn this one 20-page PDF into Markdown right now," and
reaching for Marker, Docling, or a Python environment with ML model downloads is
overkill. LiteDoc's honest comparison table in its own README makes the positioning
explicit: it's not trying to beat Marker/Docling on hard layouts, it's trying to beat
"open a Python environment" on convenience for the common case.

## Problems It Can Remove
Removes the setup tax (Python env, ML model downloads, sometimes a GPU) for the frequent
small case of converting one or a few PDFs to Markdown for pasting into an LLM chat.

## Practical Uses
- Quickly convert a lecture PDF, paper, or report to Markdown to paste into a chat
  interface without burning API/token budget on a vision model doing the same job.
- Privacy-sensitive documents that shouldn't leave the machine, with no server in the
  loop at all — the browser does the work.
- A no-install fallback when away from a dev machine that has the heavier extraction
  tools set up.

## Product Opportunities
None directly — this is a personal-productivity utility, not a component to embed.

## Agent / Automation Opportunities
None — it's a manual, interactive browser tool, not scriptable or agent-facing.

## Integration
Open litedoc.xyz, or self-host the static site from the repo. Zero install for the
hosted version; trivially low effort to self-host as a static site if offline use or
no third-party hosting is preferred.

## Architecture Notes
Runs entirely as browser JavaScript — no backend call for the conversion itself ("your
files never leave your machine" is a client-side-execution claim, not just a privacy
promise).

## Maturity
Emerging. 226 stars, 20 forks, 3 subscribers, 0 open issues, actively released (v3.5.0).

## License
MIT. No restriction.

## Alternatives
Marker, Docling, Markitdown (all heavier, better on hard layouts, need a Python/ML
environment), the already-catalogued get-md and OpenDataLoader PDF (also need local
install). LiteDoc's differentiation is doing the simple case with zero setup.

## Risks / Limitations
Weaker than Marker/Docling on hard layouts by the project's own admission. A single
solo-maintainer side project — fine for occasional personal use, not something to build
infrastructure around.

## Recommendation
USE NOW as a personal-productivity utility for the "just need this one PDF as Markdown
right now" case — not a replacement for a production document-extraction pipeline.

## Change History
### 2026-12-12
Initial discovery and review — today's Small but High-Leverage Utility.
