# get-md

## Summary
Fast (<100ms), lightweight HTML/PDF/DOCX/Markdown-to-Markdown converter optimized for LLM
consumption, as a TypeScript library or CLI. Handles Mermaid diagrams four ways (preserve,
recover from rendered SVG, best-effort reconstruct from a PDF via a vision model, or
validate) — a case most HTML-to-Markdown converters drop entirely.

## Why I Should Care
A single small, fast, MIT-licensed TypeScript dependency replaces a recurring "strip this
PDF/DOCX/HTML down to clean Markdown for an LLM prompt" chore, with Mermaid-diagram
handling most converters skip entirely.

## Problems It Can Remove
Removes the need to hand-write or stitch together separate HTML-to-Markdown, PDF-text-
extraction, and DOCX-parsing logic for document-ingestion features.

## Practical Uses
- `convertToMarkdown(source)` inside a Node service to normalize uploaded documents
  before sending them to an LLM.
- `npx @nanocollective/get-md handbook.pdf -o output.md` for one-off conversions.
- Converting documentation sites with embedded Mermaid diagrams into a knowledge base
  without losing the diagrams as rasterized images.

## Product Opportunities
Useful as the document-normalization step in any internal knowledge-base or document-
ingestion feature across products.

## Agent / Automation Opportunities
Plain library/CLI — no MCP server shipped, but trivial to wrap as one if an agent needs
document-to-Markdown conversion as a tool call.

## Integration
`npm install @nanocollective/get-md`, or `npx @nanocollective/get-md` for the CLI.
Integration effort: **Low**.

## Architecture Notes
Pure TypeScript core with pluggable optional dependencies (`pdfjs-dist` + `@napi-rs/canvas`
for Mermaid reconstruction from PDFs, `mermaid` for validation) — the default path adds no
extra dependencies.

## Maturity
Emerging. 97 stars / 1 subscriber / 7 forks — modest external validation from a small
community collective (Nano Collective).

## License
MIT, confirmed by reading the LICENSE file directly. GitHub's API license field reports
NOASSERTION — a known API-misreport pattern this radar has hit before; the actual license
text is unambiguous MIT.

## Alternatives
webclaw (also catalogued this run) adds live URL fetching/crawling and a hosted API but
is AGPL and Rust-based; get-md is the lighter, MIT, pure-TS converter for files already in
hand. Pandoc (assumed known, heavier, not LLM-output-optimized by default).

## Risks / Limitations
Small team/community project with modest external validation. The AI-powered conversion
mode needs a local LLM model, adding complexity if used beyond the default fast path.

## Recommendation
USE NOW — small, cheap to adopt, MIT-licensed, and solves a real recurring chore; today's
Small but High-Leverage Utility.

## Change History
### 2026-12-02
Initial discovery and review. npm v1.7.0 (tag published 2026-07-26) at review time.
