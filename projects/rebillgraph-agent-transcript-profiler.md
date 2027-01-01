# RebillGraph

## Summary
A free, local-only, no-telemetry Python profiler for coding-agent transcripts (Claude
Code, Codex, Cursor, or generic JSONL). It finds exactly which segments — tool output,
system prefix, near-duplicates — get resent turn after turn, and estimates the tokens
"rebilled" by each repeat.

## Why I Should Care
"My agent quota/bill feels higher than the visible work explains" is a common, vague
complaint. RebillGraph turns it into a concrete, inspectable list of exactly which
repeated segments cost what, from a transcript already sitting on disk.

## Problems It Can Remove
Removes guesswork around whether a particular skill, MCP tool, or agent instruction set
is causing excessive context resend — without uploading anything or trusting a hosted
dashboard's aggregate number.

## Practical Uses
- Point it at a transcript to see which exact tool-output or system-prefix segments keep
  getting resent across turns, and in which turn each first appeared.
- Compare two transcripts (before/after a prompt or skill change) and get an improved/
  worse/mixed/inconclusive verdict.
- Run as a CI budget check with SARIF output and GitHub Actions annotations, or as a
  pre-commit hook, against a synthetic or consented transcript fixture.
- Export an offline, script-free HTML report with a built-in redaction checklist before
  sharing findings with a team.

## Product Opportunities
None — this is a personal/team diagnostic utility.

## Agent / Automation Opportunities
CI-native: SARIF output, GitHub Actions annotations, a pre-commit hook, and a composite
action for automated budget checks on transcript fixtures.

## Integration
`python3 -m pip install "git+https://github.com/chinnac52/Rebill-Graph.git"` — no PyPI
package by design. Fully local; no account, no network calls, no telemetry.

## Architecture Notes
Segments are matched by exact hash and by a transparent, inspectable near-duplicate
similarity threshold. Estimated tokens are kept in a separate bucket from reported usage
(cache read/write billing buckets where the transcript reports them), with an explicit
confidence level and reasons — an unusually honest accounting approach for an alpha tool.

## Maturity
Experimental/alpha (v0.9.0). Created 2026-12-25 — 7 days old at review time, no track
record yet. 43 stars, 0 subscribers, 5 forks. Documentation (a comparison page, a
token-accounting page, a stated limits section) is more thorough and more honest about
its own limits than most alpha-stage tools.

## License
MIT — no restrictions on commercial use, redistribution, or embedding.

## Alternatives
- Hosted agent-usage dashboards — aggregate totals, no local per-segment repeat
  attribution.
- OTel-based agent cost trackers (e.g. genai-otel-bridge) — aggregate cost metrics rather
  than segment-level repeat detection.

## Risks / Limitations
- Very new; no PyPI package, explicitly alpha, author is still asking for synthetic
  sample transcripts to fix format-handling bugs.
- Token counts are estimates unless the transcript itself reports usage — not exact
  billing, and the README is explicit about that.

## Recommendation
PROTOTYPE — worth a quick run against one real Claude Code transcript to see whether it
surfaces anything actionable, but too new to depend on for anything beyond curiosity
right now.

## Change History
### 2027-01-01
Discovered and catalogued. v0.9.0, 43 stars, 5 forks.
