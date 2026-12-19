# hanji

## Summary
Rust libraries and a CLI that read Word, PowerPoint, Excel and Hancom (HWPX/HWP) files as Markdown-like text, and write edits back into the original file losslessly. Content the text format cannot represent (formatting, images, charts, comment metadata, field instructions) is preserved as an explicit, immutable `<keep/>` placeholder rather than silently dropped. Enforces two formal invariants ("lens laws"): GetPut (reading and exporting with no edit reproduces the original byte-for-byte XML) and PutGet (reading back after an edit shows exactly what was written). An edit that would discard unreviewed content is refused with a stated reason instead of silently applied.

## Why I Should Care
Most "edit this Office doc programmatically" tooling either hand-waves lossy round-tripping or requires the caller to understand OOXML directly. hanji's explicit lens-law contract and its refuse-rather-than-silently-drop behavior is a genuinely disciplined approach to a problem — agent-safe document editing — usually solved with ad hoc scripts.

## Problems It Can Remove
Correctly round-tripping DOCX/PPTX/XLSX/HWPX OOXML/OWPML while preserving every element a text view can't represent, and proving it with a formal invariant rather than spot-checking, is a multi-week project in itself.

## Practical Uses
- Let a coding agent edit one cell of an Excel sheet or one paragraph of a Word doc via a text diff instead of a brittle OOXML-manipulation script
- Use the refuse-by-default safety net to stop an agent from silently dropping a tracked comment, footnote or chart while editing a document
- Generate an HTML/PNG/SVG preview of a specific worksheet range or slide without opening the file in Office

## Product Opportunities
The refusal-with-reason / explicit-placeholder pattern is reusable architecture for any agent-facing document-editing tool, independent of whether this specific project is ever adopted directly.

## Agent / Automation Opportunities
Positioned explicitly as "built for coding agents" — a text-in/text-out interface with an explicit, machine-checkable refusal mechanism is exactly the shape an agent tool needs; no MCP server yet, CLI only.

## Integration
Deployment: build from source (Rust); not yet published to crates.io. WebAssembly target is claimed in the README but not independently verified.
Interfaces: CLI (`open`/`read`/`edit`/`write`/`ops`/`validate`/`export`/`preview`/`reimport`/`history`/`diff`/`list`/`guide`), Rust library crates.
Integration effort: **High** (no packaged release to depend on; requires building from source and tracking an early, fast-moving API)

## Architecture Notes
A revisioned document model where every edit is tracked against a line/column-addressed text view; anything outside that view becomes a `<keep id=… kind=… summary=…/>` placeholder that can be moved or deleted but never altered or fabricated. Export refuses when unacknowledged "surfaced" content (e.g. an unreviewed comment) would be carried into the output, forcing an explicit `--acknowledge-surfaced` flag.

## Maturity
Experimental. GitHub API verified: Apache-2.0, 2 stars, 1 fork, 0 open issues, 1 contributor, created 2026-09-28, pushed 2026-12-19. No tagged releases; not found on crates.io under this name.

## License
Apache-2.0, confirmed via GitHub API and repository LICENSE. No commercial restrictions, but there is no published package to depend on yet.

## Alternatives
- python-docx / openpyxl / python-pptx — direct OOXML manipulation libraries with no round-trip-safety guarantee or agent-facing text representation
- Pandoc — format conversion, not in-place round-trip editing with content-preservation guarantees

## Risks / Limitations
- Extremely early: 2 stars, 1 contributor, 0 releases, not published to crates.io — nothing to install today
- Experimental DOCX/HWPX preview rendering explicitly called out as experimental in its own README
- No external validation yet of the round-trip guarantee beyond the project's own stated design

## Recommendation
**STUDY** (score 7.0/10) — not adoptable today given its immaturity, but the lens-law / explicit-refusal design is worth revisiting if building or evaluating any agent-facing document-editing tool, and worth checking back on once it has a tagged release.

## Change History
### 2026-12-19
First discovered and reviewed. Verified via GitHub API; no package registry presence found.
