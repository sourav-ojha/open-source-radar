# OpenDocKit

## Summary
Python library/CLI that converts PDF, DOCX, PPTX, XLSX, HWP/HWPX, ODF, RTF, EPUB, HTML,
email and images into clean, LLM-ready Markdown with per-page/slide/sheet sectioning for
citations. No ML model or GPU needed for the base conversion; optional OpenAI/Claude/
Gemini vision-model plug-in for images, charts and scanned pages. MIT, ~105 MB installed.

## Why I Should Care
Document converters are usually benchmarked on their own cherry-picked samples.
OpenDocKit instead publishes a reproducible comparison against 6 named competitors
(MarkItDown, Kreuzberg, Unstructured, Docling, kordoc, DocVortex) across format coverage,
structure-preservation checks, speed, memory, and an "un-tunable" fresh round of PDFs
pulled from the public web after the comparison round was announced — and states plainly
where it loses (tables on the public PDF benchmark, raw speed vs. Kreuzberg). That's the
standard this radar is supposed to hold projects to.

## Problems It Can Remove
Removes the need to hand-build a format-specific pipeline (a PDF parser here, an Excel
reader there, a bespoke HWP handler for Korean clients) for any feature that has to accept
real user document uploads rather than clean sample files.

## Practical Uses
- Document-ingestion step for a RAG or agent pipeline that must handle real uploads:
  merged Excel cells, borderless PDF tables, legacy `.doc` files.
- Give Claude Code, Cursor or another agent the ability to read Office/PDF files its own
  Read tool can't open, via the bundled MCP server or the Claude Code plugin.
- Safe conversion of untrusted uploads: `IsolatedConverter` bounds a bad file to one
  disposable worker process with memory and time limits — useful directly in a product's
  document-upload feature.
- Any work touching Korean office documents (from-scratch HWP/HWPX parser; most
  general-purpose converters can't read these at all).

## Product Opportunities
"Upload any document, get clean Markdown + per-page citations" as a drop-in feature for a
micro-SaaS product, replacing a bespoke multi-library pipeline.

## Agent / Automation Opportunities
MCP server (`opendockit-mcp`) for agent document access; loaders for LangChain, LlamaIndex
and LightRAG; plugins for Dify, Hermes Agent and Claude Code (reviewed/listed by those
projects' own maintainers). `convert`/`aconvert` are deterministic and offline except for
the optional vision-model describer step.

## Integration
`pip install opendockit`; CLI, library, or MCP server. Low integration effort — one
function call (`convert_file`) for the common case, `IsolatedConverter` for serving
untrusted uploads behind a web app. Optional LibreOffice install needed only for pictures
inside legacy `.doc`/`.ppt`.

## Architecture Notes
Detects file type by content/magic bytes rather than trusting the extension (catches an
HTML table saved as `.xls`, an MHTML page named `.doc`). `max_chars` stops work outright
instead of truncating after the fact, so a file that will be rejected anyway doesn't cost
parsing time or vision-model calls. Worth reading `docs/decisions/` for the stated
trade-off behind each design choice.

## Maturity
Emerging. Created 2026-11-11 (~3 weeks old at review), already on v0.4.1. Single
contributor (1,673 commits) — extremely solo, but backed by a genuinely rigorous,
reproducible benchmark suite and 0 open issues.

## License
MIT for the core package; everything `pip install opendockit` pulls in is MIT/BSD/
Apache-style with no ML models. The optional `heic` extra pulls in GPL/LGPL-licensed codec
libraries — skip that extra in a commercial build unless specifically reviewed.

## Alternatives
- **MarkItDown** (Microsoft) / **Docling** (IBM) — named directly in OpenDocKit's own
  comparison table. OpenDocKit reads more formats (26 of 31 tested vs. 19–22) and installs
  far smaller (105 MB vs. 337–6,763 MB), but loses to kordoc/Docling on raw PDF-benchmark
  accuracy and is much slower than Kreuzberg.
- **Unstructured-IO/unstructured** — broader ETL framing, heavier install, lower
  structure-preservation score in OpenDocKit's own benchmark.
- **Xberg/Kreuzberg** (catalogued) — faster, already catalogued and USE NOW, but doesn't
  read HWP/HWPX and scored lower on OpenDocKit's structure checks.

## Risks / Limitations
- Single-maintainer project (no other human contributors) — no succession signal yet.
- Young and fast-moving: created 3 weeks before this review, already 4+ releases in.
- No OCR for scans/images without plugging in a paid vision-model API key.
- Loses to kordoc/Docling on the public PDF benchmark; markedly slower on large PDF
  batches (406s vs. kordoc's 96s for the same 321 PDFs).

## Recommendation
PROTOTYPE — run it against a real set of messy uploaded documents (not the project's own
sample set) for any document-ingestion feature, especially one touching Korean office
files, before committing to it over Kreuzberg or Docling.

## Change History
### 2026-12-05
Initial discovery and review. GitHub API verified: MIT, 71 stars, 9 forks, 0 open issues,
created 2026-11-11, pushed 2026-12-05, not archived. PyPI package `opendockit`. Listed in
the Dify Marketplace and the Hermes Agent plugin catalog.
