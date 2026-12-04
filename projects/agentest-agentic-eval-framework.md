# agentest

## Summary
AiEnsured's offline, deterministic agentic-AI evaluation framework: reads OpenTelemetry
GenAI traces, A2A AgentCards, and MCP tool lists, and judges them against 165 rule-based
tests — catching unauthorized tool calls, prompt injection, unearned success claims and PII
leaks without an LLM judge. `pip install agentest-ai`; pytest and CI integrations included.

## Why I Should Care
Closes a gap none of the already-catalogued agent-verification tools fill on their own: a
broad, deterministic, framework-agnostic test suite over recorded agent behavior, usable as a
hard CI gate rather than an advisory score.

## Problems It Can Remove
- Writing bespoke assertions per failure mode (success-claim mismatches, prompt injection,
  PII leaks, retry storms) for every internal agent/MCP-tool project.
- Trusting an agent's own "done" reply without independently checking the trace that produced
  it.

## Practical Uses
- CI gate that fails a PR when an agent's recorded run claims success without the tool calls
  that would actually earn it.
- Judge any OpenTelemetry GenAI-instrumented agent — not tied to one framework or vendor —
  against the 165 built-in checks.
- Pytest-based regression suite for an internal agent/MCP-tool product before shipping a
  prompt or tool-catalog change.
- `agentest std run --agent <id> --ids <check-ids> --strict` to block a PR on a specific
  known failure mode.

## Product Opportunities
Could be the evaluation layer behind an internal "agent QA" gate before deploying an
MCP-tool or prompt update to clients.

## Agent / Automation Opportunities
Directly evaluates MCP tool-call traces and A2A AgentCards — a native fit for auditing any
MCP server or agent built in-house. No LLM judge needed, so results are deterministic and
reproducible across runs.

## Integration
`pip install agentest-ai`; the import and CLI stay `agentest`. No API key, no model, no
network required to run the bundled demo/examples. Integration effort: Low.

## Architecture Notes
Checks are keyed to specific IDs (e.g. `T1-002`, `T5-009`) each tied to one concrete failure
pattern with named evidence from the trace (e.g. "claims success" with no corresponding
`add_to_cart` call, or a "retry storm" of identical tool calls). The rule library is read
against the OpenTelemetry GenAI semantic convention rather than a proprietary trace schema,
which is what makes it usable across frameworks (OpenAI Agents SDK, LangGraph, custom
agents) rather than tied to one vendor.

## Maturity
Emerging. 60 stars, 52 forks, 1 subscriber, 65 open issues; created 2026-10-23, pushed
2026-12-03; 10 contributors, 12 releases in six weeks. Has a Discord, a Hugging Face demo
space ("Assurance Report Card"), and a Colab notebook.

## License
Apache-2.0 per GitHub API license field (PyPI's own license metadata field was empty at
review time — trust the GitHub LICENSE file). No restrictions on commercial use.

## Alternatives
- Reticle (already catalogued) — verifies a running app in real time during development,
  versus agentest's offline evaluation of recorded traces after the fact.
- DvalinCode (already catalogued) — re-runs tests/scans itself rather than judging a trace
  against a rule library.
- Tracekit (already catalogued) — tamper-evident audit log of tool calls, with no built-in
  rule-based evaluation layer.

## Risks / Limitations
- Fork count (52) is unusually close to star count (60) for a 6-week-old repo — worth
  independent corroboration over time, though the Discord/HF-space/Colab/release cadence
  evidence points to genuinely maintained tooling.
- Rule-based checks are necessarily finite — will miss failure modes outside the 165
  predefined tests.
- Young (6 weeks old); no multi-month production track record yet.

## Recommendation
PROTOTYPE — wire it into CI for one real MCP-tool-using agent project and see what the 165
checks actually surface before relying on it as the sole QA gate.

## Change History
### 2026-12-04
Discovered. GitHub API verified Apache-2.0, 60★/52 forks/1 subscriber/65 open issues, created
2026-10-23. PyPI confirms agentest-ai 3.8.0.
