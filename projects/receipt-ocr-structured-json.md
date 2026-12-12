# Receipt OCR

## Summary
A Python CLI, library, and FastAPI service that turns a receipt photo into structured
JSON (merchant, address, date, time, total, line items) by sending the image to a vision
model over any OpenAI-compatible API (OpenAI, Gemini, Groq, or a custom endpoint). Also
bundles a separate Tesseract module for raw-text extraction without an LLM. MIT.

## Why I Should Care
Expense tracking, reimbursement, and bookkeeping features all eventually need "read a
receipt photo and get structured data out" — normally a small but annoying integration
to build from scratch against a vision model's raw API. This packages that specific,
narrow job cleanly: a default schema or a custom one, provider-agnostic rather than
locked to one vendor, and usable as a CLI, an importable function, or a microservice.

## Problems It Can Remove
Removes the need to hand-write the prompt, schema, and response-parsing glue for
receipt-to-JSON extraction, and the provider lock-in that comes from building directly
against one vendor's SDK instead of an OpenAI-compatible interface.

## Practical Uses
- Expense-report or reimbursement feature: upload a receipt photo, get structured JSON
  back for the ledger entry.
- Bookkeeping automation: batch-process a folder of receipt photos via the CLI.
- A small internal FastAPI service other internal tools call for receipt parsing.
- Swap providers (OpenAI → Gemini → a self-hosted OpenAI-compatible endpoint) without
  touching integration code.

## Product Opportunities
A natural feature-level building block for a micro-SaaS expense tracker, freelancer
invoicing tool, or small-business bookkeeping product — the exact "automation glue that
shortens the path from idea to shippable product" this radar looks for.

## Agent / Automation Opportunities
No MCP server or agent-specific wrapper as of this review; straightforward to wrap as a
CLI tool an agent shells out to, or call the FastAPI service as a webhook target.

## Integration
`pip install receipt-ocr`, set an API key, run. Low integration effort for the CLI/library
path; the FastAPI service needs normal service deployment (Docker-friendly, no unusual
infra). A separately hosted demo app exists for trying it without installing anything.

## Architecture Notes
Thin, deliberately — it's a schema-driven prompt plus response-parsing layer over
whatever OpenAI-compatible endpoint is configured, with a separate non-LLM Tesseract path
for raw text. No local model weights, no GPU requirement for the LLM path.

## Maturity
Established relative to its niche: created December 2023, 772 stars, 92 forks, 6
subscribers, active CI and code-coverage badges, releasing (v0.5.0, same day as this
review).

## License
MIT. No commercial restriction.

## Alternatives
Several receipt/invoice-OCR SaaS APIs (Veryfi, Mindee, Taggun) and generic
vision-LLM-wrapper scripts. Receipt OCR's edge is being a small, self-hostable,
provider-agnostic open-source library rather than a hosted API with per-call billing.

## Risks / Limitations
Accuracy and cost depend entirely on the chosen vision model/provider — this is a
schema-and-glue layer, not a dedicated receipt-trained model. No official MCP server yet.

## Recommendation
USE NOW — low integration effort, clean scope, and directly applicable to any
expense/invoicing feature without committing to a paid OCR API.

## Change History
### 2026-12-12
Initial discovery and review.
