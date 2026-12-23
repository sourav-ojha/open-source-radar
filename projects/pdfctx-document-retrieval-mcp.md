# pdfctx

## Summary
Local-first document retrieval for AI agents over PDF, Word, PowerPoint, HTML and Markdown. Parses
documents into a section tree of paragraphs and tables with page + bounding box on every block, and
exposes MCP/REST/CLI tools to navigate, search, cite and pack context — with no LLM call at indexing
time.

## Why I Should Care
A benchmarked (not just claimed) document-retrieval layer that's genuinely cheap to run: no model at
index time, ~50ms search, about 2 tool calls and 12k tokens per question, matching the open-source
PageIndex's published 97% FinanceBench accuracy. Directly useful as a building block for any product
feature needing "ask a question about this document."

## Problems It Can Remove
Paying for a hosted document-RAG SaaS tier, or running an LLM at ingestion time, just to support
"search this PDF/contract/filing."

## Practical Uses
- Give an agent precise page+bounding-box citations when answering questions over financial filings,
  contracts, or reports.
- Local-first document indexing for a client deliverable where sending documents to a third-party RAG
  API isn't acceptable.
- Embed `pdfctx` as the retrieval layer behind a "chat with this report" feature in a product.

## Product Opportunities
A self-hosted document-Q&A feature for client reports/deliverables, differentiated on no-API-key local
indexing and precise citations rather than approximate chunk retrieval.

## Agent / Automation Opportunities
MCP server exposes navigate/search/cite/context_pack tools directly to Claude, Cursor, or any MCP
client. REST (FastAPI) mode available for non-MCP integration.

## Integration
`pip install pdfctx`, Python 3.11+. MCP server, FastAPI REST server, CLI, and a web demo UI all ship in
the same package. Medium effort — straightforward install but requires understanding the section-tree
model to get full value.

## Architecture Notes
Reads borderless SEC-style tables row by row (a common parsing failure point for naive PDF-to-text
tools), logs every read for auditability, and grades its own benchmark two ways (strict: numeric match;
lenient: PageIndex/Mafin 2.5 FinanceBench methodology) rather than self-reporting a single number.

## Maturity
Emerging. Created 2026-11-27 (about 1 month old), v0.4.1 (PyPI and GitHub release tag match), 1,121
stars, 11 forks, 4 subscribers. Effectively solo-maintained (commits from the author plus an AI-assistant
account). A SQL-injection issue in the benchmark harness (not the core library) was reported and closed
within days — responsive maintenance.

## License
MIT. No restrictions.

## Alternatives
LlamaIndex and the open-source PageIndex are the closest comparisons; pdfctx's differentiator is
matching PageIndex's accuracy without a model at indexing time. Standard chunk-and-embed RAG pipelines
lose the exact-location citations and borderless-table structure pdfctx preserves. Unstructured.io is
heavier and more general-purpose, without the agent-in-the-loop benchmark.

## Risks / Limitations
One month old, effectively solo-maintained. Low fork count (11) relative to stars (1,121) — expected for
a library/CLI people use rather than fork, but worth re-checking adoption in a future run. Review the
benchmark/agent code before trusting it on sensitive documents given the recent security fix.

## Recommendation
PROTOTYPE — trial it on one real document-search use case (e.g. a client report or filing) before
committing to it as the retrieval layer behind a product feature.

## Change History
### 2026-12-23
First reviewed and catalogued.
