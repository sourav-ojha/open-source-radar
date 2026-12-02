# SkillTotal

## Summary
Static security scanner for npm/PyPI packages, MCP servers, agent skills/plugins, VS Code
extensions and git repositories. Runs locally, never executes the scanned code, makes no
LLM call, and every finding cites a file and line. Detects shell execution, filesystem and
sensitive-path access, network egress, install-time execution, dynamic code execution,
obfuscation, MCP-specific risks, prompt-injection phrasing, and post-exploitation
indicators.

## Why I Should Care
Closes a real gap before adopting any of the many MCP servers and agent skills this radar
surfaces weekly: a zero-dependency, no-LLM, local scanner covering five component types in
one tool, runnable as a Claude Code plugin, a CLI, or a CI gate.

## Problems It Can Remove
Removes the manual "read the source before installing this MCP server/skill" step for a
first pass, and removes the need to maintain a bespoke list of red-flag patterns
(obfuscation, install-time execution hooks, MCP tool-poisoning phrasing) by hand.

## Practical Uses
- `skilltotal scan npm:express` / `pypi:name` / a git URL / a folder / an archive before
  letting a coding agent install something.
- Claude Code plugin intercepts installs inside an agent session and blocks/warns before
  `npm install` or similar runs.
- `skilltotal diff --fail-on-new` in CI to gate a dependency bump on new findings only.
- Fleet-wide scan of every MCP server/plugin/skill/editor extension already installed on
  a machine, exportable as an AI-BOM or fed to a SIEM.
- GitHub Action (`pezhik/skilltotal@v1.22.0`) to gate pull requests with `fail-on: high`.

## Product Opportunities
The AI-BOM export and fleet-scan mode is a feature pattern worth studying for the MSSP
admin-portal SaaS — a "what AI components are installed across our managed endpoints"
report is a plausible paid feature for that product.

## Agent / Automation Opportunities
Claude Code plugin, MCP server, and agent hooks for LangChain/OpenAI Agents
SDK/Strands/ADK/LiteLLM runtimes. GitHub Action for CI gating.

## Integration
`pipx install skilltotal` for the CLI; `/plugin marketplace add pezhik/skilltotal` +
`/plugin install skilltotal@skilltotal` for Claude Code; one `uses:` step for GitHub
Actions. Zero runtime dependencies, no outbound network call required for the scan
itself. Integration effort: **Low**.

## Architecture Notes
Pattern-based static analysis (not an IoC database of known incidents, not LLM-based
behavioral analysis) — scans for named risk categories across shell exec, filesystem,
network, install-time execution, dynamic code execution, obfuscation, MCP manifests, and
prompt-injection phrasing, citing file/line for each finding.

## Maturity
Emerging. Created June 2026. 16 stars / 1 subscriber / 1 fork — low external validation
so far, though it carries an OpenSSF Scorecard badge, real CI, and 0 runtime
dependencies.

## License
Apache-2.0, no restrictions.

## Alternatives
patient-zero (already catalogued) — narrower, IoC-database-driven detection of known
npm/PyPI supply-chain attacks rather than general static pattern analysis. Cisco MCP
Scanner (already catalogued) — heavier, multi-engine (YARA + LLM behavioral analysis +
VirusTotal + sandboxed execution), needs more setup and API keys; SkillTotal is the
lighter, zero-dependency, no-LLM alternative for a quick local/CI gate. SkillSpector
(already catalogued, NVIDIA) is skill-specific and part of a signing pipeline rather than
a general multi-component scanner.

## Risks / Limitations
Young project with low external validation so far. Static analysis only — will miss
anything that only manifests at runtime or behind dynamic code generation it cannot
statically resolve. The Claude Code plugin ecosystem for this is new; check hook ordering
against any other security plugin (e.g. SkillSpector) already in use.

## Recommendation
USE NOW — low-effort, zero-dependency, genuinely broad coverage; worth running against
anything new before it is installed, even while keeping an eye on its still-small
external validation.

## Change History
### 2026-12-02
Initial discovery and review. v1.22.0 at review time.
