# pdfmux

## Summary
A Python PDF-extraction router that audits its own output — detecting blank pages,
scrambled columns, and broken tables, then re-extracting them with a stronger backend
instead of silently dropping them — and, since v1.8.1, a standalone `pdfmux verify`
command that audits *any other* extractor's output (Reducto, Mistral OCR, LlamaParse,
Docling, an in-house parser) against the source PDF and reports which pages it silently
dropped. MIT. Routes each page across 7 built-in backends (PyMuPDF, OpenDataLoader,
RapidOCR, Docling, Surya, Marker, Mistral OCR) plus an optional BYOK LLM fallback.

## Why I Should Care
Every PDF-to-RAG pipeline eventually ships silently-truncated documents into an LLM
because the extractor dropped a page or garbled a table and nothing downstream noticed.
pdfmux's core idea — verify extraction output against the source rather than trust it —
is the missing QA layer the already-catalogued extractors (OpenDataLoader PDF, unpdf,
gopdf, pdf-mcp) don't provide on their own. The `verify` mode is useful even without
adopting pdfmux as the extractor: point it at output from any pipeline already in
production and get a silent-drop report.

## Problems It Can Remove
Removes the need to manually spot-check extracted documents for missing pages/tables, or
to build a bespoke extraction-QA step before documents reach a RAG index.

## Practical Uses
- Pre-ingestion QA gate in a document pipeline: run `pdfmux verify` on whatever extractor
  is already in use before indexing.
- Primary extractor for a new RAG pipeline where backend selection per page (digital text
  vs. scanned vs. heavy table) would otherwise be hand-tuned.
- MCP server exposing extraction/verification to Claude Desktop or another agent.
- LangChain / LlamaIndex document loader for existing RAG stacks.

## Product Opportunities
A document-ingestion reliability layer could be a sellable add-on for any product that
accepts user-uploaded PDFs (invoices, contracts, statements) where silent data loss is a
real risk.

## Agent / Automation Opportunities
Ships an MCP server directly. The `verify` command is also a good CI check: fail a build
or ingestion job if a document's page-coverage audit comes back incomplete.

## Integration
`pip install pdfmux`. CLI, Python API, MCP server, and LangChain/LlamaIndex loaders.
Low integration effort for the CLI/API path; backend selection (RapidOCR, Marker, Surya)
pulls in real ML dependencies if local OCR fallback is used — budget for that if running
fully offline rather than via the BYOK LLM/Mistral OCR paths.

## Architecture Notes
Router pattern: tries the cheapest/fastest backend first (PyMuPDF for digital text),
escalates to heavier backends (OpenDataLoader, then OCR/neural) only for pages that fail
its own audit, and flags what it still can't read rather than dropping it. The same audit
logic is exposed standalone (`verify`) to score a third-party extractor's output, claiming
0.903 on the opendataloader-bench benchmark (#2 of 8 engines at time of review).

## Maturity
Emerging. v1.9.0 (Nov 2026), created March 2026. 89 stars, 16 forks, 1 subscriber.
Contributions are mostly solo (NameetP, 86) with one real outside contributor
(florian-blischke) filing a feature request — a healthier signal than the solo-AI-agent
pattern flagged elsewhere in this catalog, but still effectively a single maintainer.

## License
MIT on the code. The README states the audit method is "patent-pending" — flagged
loudly: the code itself carries no license restriction, but a patent claim on the
underlying method is a risk worth tracking before building commercial infrastructure
specifically around the audit technique rather than just using the tool as-is.

## Alternatives
Docling, Marker, Mistral OCR, Reducto, LlamaParse (as extractors — pdfmux can wrap or
verify any of them) and the already-catalogued OpenDataLoader PDF / unpdf (as alternative
primary extractors with no built-in cross-engine verification step).

## Risks / Limitations
Single near-solo maintainer; thin community (1 subscriber). The "patent-pending"
claim needs watching rather than ignoring if this becomes load-bearing infrastructure.
Local OCR fallback paths pull in heavier ML dependencies than the headline "zero config"
framing suggests.

## Recommendation
PROTOTYPE — the self-verification idea is genuinely useful and the benchmark claim is
specific enough to take seriously, but try it as a QA layer on an existing pipeline
before depending on it as the sole extractor.

## Change History
### 2026-12-12
Initial discovery and review.
