# Tern

## Summary
Tern is a cross-platform "neoterminal" from Stencil Labs (the team behind the already-catalogued `oh-my-pi`/omp) — a multiplexing terminal built on a from-scratch Rust native UI stack (retained DOM, CSS engine, text shaping, GPU renderer), with no Electron/web view. Sessions run in a per-user daemon, outlive the window, and are shared live across macOS, Windows, Linux, iOS, Android, and a browser tab (WebAssembly/WebGPU). It renders rich native blocks beside the shell (git client, browser, Jupyter, SQLite browser, kanban over `TODO.md`, and native chat blocks for Claude Code/Codex/Copilot/Antigravity/any ACP agent).

## Why I Should Care
This is a daily-driver terminal replacement built by a developer (`can1357`) already vetted once in this catalog via `oh-my-pi`, now applying the same rigor to the terminal itself. The persistent-session daemon (reboot/quit without losing panes or scrollback) and the "same session on desktop, phone, and browser" model solve a real recurring annoyance with long-running coding-agent sessions over SSH/tmux.

## Problems It Can Remove
- Losing an in-progress terminal/agent session to a reboot, closed laptop lid, or dropped SSH connection.
- Juggling a separate terminal, git GUI, and notebook — several are native blocks inside the same window.
- Running `tern remote serve` instead of hand-rolling a tmux-over-SSH setup for a remote dev box.

## Practical Uses
- Daily-driver terminal for local MERN/Node development, with Claude Code/Codex/Copilot rendered as native chat blocks beside the shell instead of a separate pane.
- `tern remote setup user@host` to get persistent, multi-device-accessible sessions on an EC2/dev box without `sudo`.
- Command lenses turning `git`, `cargo`, `docker`, `kubectl`, and `terraform plan` output into tables/trees instead of raw text.
- Markdown/Mermaid/diff preview inline without leaving the terminal.

## Product Opportunities
None identified directly — this is an end-user developer tool, not an embeddable component.

## Agent / Automation Opportunities
Native "agent chat" blocks for Claude Code, Codex, Copilot, Antigravity, and any ACP-speaking agent; a Luau plugin system and an SDK (Rust/Python/Go/TypeScript) for any CLI program to draw native UI via the "Tern Surface Protocol" instead of printing plain text.

## Integration
One-line install (`curl -fsSL https://stencil.so/tern.sh | sh` / `irm https://stencil.so/tern.ps1 | iex`), self-updating, installer checks a signed release manifest. No Docker/server needed for local use; `tern remote serve` for server access over QUIC. Integration effort: **Medium** — the install itself is trivial, but switching a daily-driver terminal has a real behavioral switching cost and learning curve (new keybinds, layouts, plugin model).

## Architecture Notes
Entirely custom Rust UI stack (StencilKit) instead of Electron/web view — README publishes its own benchmark claiming higher throughput than Ghostty on 6/8 input streams, lower peak memory on all 8, and lowest CPU-per-frame among StencilKit/Electron/GPUI/Rune across both Linux and macOS. Kitty-compatible core (`TERM=xterm-kitty`, kitty keyboard/graphics protocols, tmux control mode) for drop-in compatibility with existing terminal tooling.

## Maturity
Emerging — repo created 2026-12-08 (3 weeks old at review), but already on release v1.0.7 (published 2026-12-29) with 3,494 stars, 414 forks, 823 open issues, and a real multi-contributor list (10+ contributors with meaningful commit counts, not a single-author project). Active Discord and CI. Benchmarks and feature claims are first-party (README/CDN-hosted images), not independently verified.

## License
MIT, confirmed via GitHub API. No commercial-use restrictions.

## Alternatives
Warp, Ghostty, WezTerm, iTerm2, plain tmux. None combine a non-Electron native GPU-rendered UI stack, a persistent cross-device session daemon, and native in-terminal coding-agent chat blocks in one tool — the closest overlap is Warp (also agent-aware) but Warp is closed-source and cloud-account-based.

## Risks / Limitations
- Three weeks old; long-term maintenance and stability unproven despite the credible author.
- Switching daily-driver terminals is disruptive; worth a parallel trial, not a cutover.
- Benchmark claims (vs. Ghostty, vs. Electron/GPUI/Rune) are self-published, not independently reproduced.
- 823 open issues against 3,494 stars suggests real usage but also real rough edges at this stage.

## Recommendation
PROTOTYPE — worth running as a parallel daily-driver experiment given the credible author and genuinely differentiated architecture, but not a cutover from an existing terminal/tmux setup yet.

## Change History
### 2026-12-29
Initial discovery and review. Slot 7 (experimental projects and hidden gems) run.
