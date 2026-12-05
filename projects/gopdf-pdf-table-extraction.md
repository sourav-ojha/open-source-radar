# gopdf

## Summary
Pure Go library and CLI for extracting tables (rows/columns) from PDFs — bank statements,
invoices, reports — plus positioned text, text search, PDF merge/watermark/redaction, and
basic PDF creation. Zero dependencies outside the Go standard library: no CGo, no AGPL.
MIT.

## Why I Should Care
Getting structured rows and columns out of a PDF normally means leaving Go for Python
(camelot/tabula) or regexing `pdftotext -layout` output by hand. gopdf does
header-anchored or auto-tuned column detection natively in Go, with an honest limitations
section rather than overclaiming — it says plainly where ruling-line tables, OCR, and
row/column-spanning cells aren't handled.

## Problems It Can Remove
Removes the need for a Python microservice or CGo/MuPDF dependency just to pull a table
out of a PDF bank statement or invoice inside a Go backend.

## Practical Uses
- Extract structured rows/columns from uploaded bank statements, invoices or reports in a
  Go service.
- True redaction (glyph deletion from the content stream, not a drawn rectangle) for a
  document-handling feature that must actually delete sensitive text.
- Watermark or overlay text/images onto generated PDF reports from a Go backend.
- Read encrypted PDFs (RC4/AES-128/AES-256) received from a client without a CGo
  dependency.

## Product Opportunities
Lightweight invoice/statement data-extraction building block for a micro-SaaS product,
avoiding a heavier Python/camelot dependency or a commercial unipdf license.

## Agent / Automation Opportunities
None specific — it's a library/CLI, not agent-facing. Could be wrapped as a CLI tool an
agent shells out to for PDF-table extraction tasks.

## Integration
`go get github.com/razvandimescu/gopdf` for the library, or `go install
.../cmd/gopdf@latest` for the CLI binary. Low integration effort: no CGo, no system
dependencies, produces static binaries and `FROM scratch`-compatible containers.

## Architecture Notes
`FindTableAcrossPages` locates the header row and follows the table across pages;
`AutoTune` tries several `MergeGap`/`MaxRowGap` values and keeps whichever produces the
most rows with the best fill rate. `AnchorColumn` starts a new row only where that column
has text, so a continuation line without a date joins the row above it instead of starting
a spurious new row.

## Maturity
Emerging. v0.13.0, created 2026-03-26. Small real team (3 contributors: razvandimescu,
joe-conigliaro, zoharbabin). CI, Go Report Card and codecov badges present.

## License
MIT. No restrictions. The project's own comparison table highlights it as the only
table-extraction library listed with zero dependencies, deliberately avoiding AGPL
MuPDF-based alternatives.

## Alternatives
- **pdfcpu** — more mature for document operations (encryption, form filling, page
  manipulation) as a primary need; gopdf's own README recommends pdfcpu for that use case.
- **unipdf** — broader feature set, commercial license.
- **MuPDF bindings** — better rendering fidelity, but CGo + AGPL.
- Python camelot/tabula — the status quo this specifically avoids for a Go-native team.

## Risks / Limitations
- Small (17 stars) — verify against your own real-world PDF samples before depending on
  it for anything compliance-sensitive.
- No OCR — text-only PDFs; a scanned statement needs a separate OCR step first.
- Tables are found from text position alone; ruling lines and row/column-spanning cells
  are not detected as such.
- PDF creation supports the standard 14 fonts only (no custom font embedding).

## Recommendation
USE NOW for the narrow case — invoice/statement table extraction in a Go service — after
validating against your own real sample documents. Low adoption risk given the zero-
dependency footprint.

## Change History
### 2026-12-05
Initial discovery and review. GitHub API verified: MIT, 17 stars, 3 forks, 4 open issues,
created 2026-03-26, pushed 2026-12-05, not archived.
