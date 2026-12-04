# ephyra

## Summary
A property-based testing library for Rust from Datadog Systems Research, purpose-built for
agentic use: given a set of properties, it writes a test-case generator, measures code
coverage, then optimizes the generator (hill-climbing, inductive rather than mutation-based)
to reach new, uncovered regions of the code — a loop a coding agent can run autonomously and
unattended.

## Why I Should Care
Not directly adoptable in the Node/TS stack, but the architecture (inductive generator
optimization plus agent-driven autonomous test writing) is a genuinely novel pattern worth
understanding, with a real, independently checkable bug-finding track record behind it.

## Problems It Can Remove
For a Rust component specifically: the manual work of writing property generators and
shrinkers by hand, and the limits of plain mutation-based fuzzing for finding deep,
structurally-valid bugs.

## Practical Uses
- Study the hill-climbing-optimized-generator plus coverage-guided approach as a design
  pattern, independent of adopting the library.
- Point it at a Rust component in the stack — including output from fast-anything's porting
  loop (also found this run) — for property-based regression testing.
- Reuse the STARTUP.md prompt pattern ("let's test X with ephyra... autonomously start
  writing and optimizing tests until we find any bugs") as a template for agent-driven test
  generation in any language.

## Product Opportunities
None directly — this is a Rust-ecosystem testing library, not a product-building block.

## Agent / Automation Opportunities
Explicit design for autonomous-agent-driven test-writing: the README ships a ready-to-paste
prompt that tells a coding agent to write and optimize generators and report bugs unattended.

## Integration
`cargo install ephyra-cli`; `ephyra guide` / `ephyra test` to run a suite. Library use is via
a Rust macro (`#[ephyra::test]`) and `cargo test`. Integration effort: High — no path into a
Node/TS codebase without first building a Rust harness against the code to be tested.

## Architecture Notes
Ephyra frames itself against coverage-guided fuzzing (CGF): CGF is deductive, mutating
promising inputs; ephyra is inductive, rewriting the generator itself with a hypothesis about
what inputs would be promising. The published case-studies directory is the strongest
evidence: real bugs reported upstream in SQLite (70+), PostgreSQL (20), Lean 4, FoundationDB,
TigerBeetle, Bun, Envoy and others, each with a link to the filed report and its status.

## Maturity
Experimental. 660 stars, 23 forks, 1 subscriber, 63 open issues; created 2026-10-16, pushed
2026-12-03. crate version 0.0.1; no GitHub releases/tags. README explicitly states "almost
all of the code in this repository is experimental and subject to change."

## License
MIT. No restrictions.

## Alternatives
- proptest / quickcheck (established Rust property-testing libraries, assumed known) — ephyra
  adds coverage-guided hill-climbing generator optimization and the explicit agent-driven
  workflow neither has.
- fast-check (JS/TS property-based testing, not independently evaluated this run) — the
  closest conceptual analogue in the Node ecosystem, worth comparing before applying this
  pattern in TypeScript.

## Risks / Limitations
- Rust-only (macro-based) — no direct path to using it against Node/TS code without first
  writing a Rust harness.
- Version 0.0.1, explicitly experimental — not a stable dependency to build on yet.
- No GitHub releases/tags — version pinning is on commit SHA only today.

## Recommendation
STUDY — the architecture and the STARTUP.md agent-driven-testing pattern are worth
understanding and potentially replicating in TypeScript (e.g. against fast-check); direct
adoption isn't practical given the Rust-only surface.

## Change History
### 2026-12-04
Discovered. GitHub API verified MIT, 660★/23 forks/1 subscriber/63 open issues, created
2026-10-16. Confirmed 'datadog-labs' is a genuine Datadog org (blog: datadoghq.com).
crates.io confirms published crate at 0.0.1.
