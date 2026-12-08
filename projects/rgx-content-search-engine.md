# rgx

## Summary
A ripgrep-compatible Rust CLI — same flags, same `path:line:text` output, same exit codes — that searches *inside* container formats ripgrep treats as opaque bytes: PDFs, Office documents, archives, 3D models, LLM checkpoints (GGUF), databases, e-mail, media metadata. Every format adapter runs in-process; nothing is shelled out to a helper binary, unlike the established `ripgrep-all` (`rga`).

## Why I Should Care
"Can't grep inside a zip/PDF/docx" is a recurring small friction point when digging through an S3-downloaded archive, a compliance/PTaaS evidence bundle, or a vendored LLM checkpoint. rgx removes that friction with a drop-in `rg`-compatible binary rather than a bespoke extraction step per format.

## Problems It Can Remove
Manually unzipping an archive, running `pdftotext`, or writing a one-off script before grep can see inside a file; maintaining per-format extraction glue in a log-review or audit pipeline.

## Practical Uses
- Search the contents of a zipped log bundle or an S3-downloaded archive without extracting it first.
- Search PDF/Office document text during a compliance audit or PTaaS report review.
- Search inside a GGUF/LLM checkpoint's embedded metadata or a vendored database dump.
- Drop into an existing shell alias/script that already calls `rg`, unchanged, on inputs that might be a container format.

## Product Opportunities
None direct — this is a developer/ops utility, not a product building block.

## Agent / Automation Opportunities
Gives a coding or research agent one ripgrep-compatible tool call that can search PDFs/archives/Office docs/email, instead of wiring up a separate MCP tool per file format.

## Integration
Installation: single Rust binary; Windows installer or `scoop` bucket (`scoop-alts`), `install.sh`/`install.ps1` for macOS/Linux/Windows.
Interfaces: CLI only, intentionally matching ripgrep's flag surface, output format, and exit codes (0 matches / 1 none / 2 error).
Integration effort: **Low** — it's a binary that behaves like `rg`; no config to adopt it in a pipeline that already calls `rg`.

## Architecture Notes
Workspace of a dozen-plus adapter crates (archive, office, 3D, LLM, media, tabular, docs, mail, inspect, PDF) that each extract searchable text in-process, bytes-in/text-out, rather than shelling out to a format-specific helper per file the way `ripgrep-all` does — that's the whole architectural difference the README leads with. A sibling project by the same author, `rgy`, reuses rgx's matching engine (`rgx_core::regex::ByteRegex`, imported verbatim) inside an indexed, fuzzy filename-search daemon/TUI; rgx itself stays a single-binary engine with no index to build or maintain.

## Maturity
Experimental, pre-1.0. crates.io shows `rgx-search` at `0.1.14` with ~106 total downloads — essentially unused outside the author so far. GitHub: 33 stars, 2 forks, 2 subscribers, 0 open issues, created 2026-10-28, actively pushed (same day as this review).

## License
Apache-2.0. GitHub's API field reports `NOASSERTION`; the repository's own `COPYING` file states Apache-2.0-only, and the project's own test suite (`tests/cli.rs::every_file_carries_its_spdx_header`) audits every tracked `.rs` file for an Apache-2.0 SPDX header, failing the build if one is missing or different. Confirmed by reading `COPYING` directly, not from the misreported GitHub badge.

## Alternatives
- `ripgrep-all` (`rga`) — reaches the same formats by shelling out to a helper binary per file; rgx runs every adapter in-process, nothing to spawn.
- `rgy` (same author) — an indexed, fuzzy filename-search app built on top of rgx's engine; use rgy if you want a persistent index and file-by-name search, rgx if you want a scriptable `rg`-compatible content-search engine.

## Risks / Limitations
- Pre-1.0, ~106 crate downloads total — no real-world usage track record beyond the author yet.
- No tagged GitHub release; version is only trackable via crates.io.
- GitHub's license metadata is wrong (`NOASSERTION`) — a future automated check must keep reading `COPYING` directly rather than trusting the repo's license badge.

## Recommendation
PROTOTYPE — worth keeping as the go-to binary for "grep inside a weird file" once it's handy, but too early (pre-1.0, near-zero adoption) to depend on for anything load-bearing yet.

## Change History
### 2026-12-08
First discovered and reviewed. Rotation slot 7 (experimental projects and hidden gems), surfaced via GitHub search/repositories topic:developer-tools query sorted by recent update.
