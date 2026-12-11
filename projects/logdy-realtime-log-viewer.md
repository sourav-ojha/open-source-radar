# Logdy

## Summary
Logdy is a zero-dependency, single-binary realtime log viewer with an embedded web UI. It works like `grep`/`awk`/`jq` — pipe anything into it, follow log files, stream Docker container logs straight from the daemon, or embed it as a Go library inside an application for an instant in-process log viewer. It supports custom TypeScript-typed parsers/columns and a structured query language over the live stream.

## Why I Should Care
This is a zero-setup, self-hosted alternative to shipping logs to a SaaS log platform for a single service or local dev session, and the Go-library embedding mode is a genuinely different integration path from the rest of the log-viewer niche: logs become browsable from inside the process itself, without a side-loaded agent or external service.

## Problems It Can Remove
- Spinning up a full ELK/Loki stack just to get a searchable live view of one or two services.
- Scrolling raw terminal output or shipping logs to a paid SaaS log platform for small-scale or local debugging.
- Writing a custom in-app log viewer for a self-hosted admin panel.

## Practical Uses
- Tail and filter a production container's logs from a browser without piping them to a hosted platform first.
- `logdy docker api db` during local dev to get one searchable live view across several docker-compose containers.
- `logdyLogger := logdy.InitializeLogdy(...)` inside a Go service for a built-in log viewer with zero external dependency.
- `tail -f app.log | logdy` as a one-off replacement for scrolling a noisy terminal.

## Product Opportunities
Cheap internal-tooling building block for any self-hosted admin panel that needs a "view live logs" pane without standing up a full observability stack.

## Agent / Automation Opportunities
No MCP server exists yet. The REST read-API mode is a plausible candidate to wrap as one for an agent that needs to query recent logs mid-debugging session.

## Integration
`curl https://logdy.dev/install.sh | sh`, or Docker, or `go get` the library package. Cross-builds exist for Raspberry Pi (ARMv6/v7/ARM64). Integration effort: **Low**.

## Architecture Notes
Multiple input modes (files, stdin, sockets, REST API, Docker daemon) feed one in-memory buffer that the embedded web UI queries and filters in real time. `logdy docker` reads the container list directly from the Docker API and streams logs into the same buffer as every other input mode, tagging each line with its origin container so facets/queries can distinguish streams. The project flags its own risk here: the Docker-log-following mode talks to a root-equivalent API, and is gated behind the explicit `docker` subcommand (never the default) and `--ui-pass` when set.

## Maturity
Mature-ish for a 2024-born project: 2,325 stars, 77 forks, actively released (v0.20.2 the day of this review), "new features added actively" per its own README. Subscriber count (6) is thin relative to its star count, worth rechecking maintenance health periodically.

## License
Apache-2.0, confirmed via the GitHub API. No restrictions on commercial use, self-hosting, or embedding.

## Alternatives
- **Dozzle** — Docker-container-log-focused web UI; narrower (containers only, no file/stdin/socket modes).
- **lnav** — terminal-only (no web UI), more powerful query language, steeper learning curve.
- **Grafana Loki + a dashboard** — the heavyweight self-hosted alternative; appropriate at scale, overkill for a single service.

## Risks / Limitations
- Thin external contributor base (6 subscribers against 2,325 stars) — verify continued maintenance before any production-critical dependency.
- Docker-log-following mode requires access to the Docker socket, which is root-equivalent on the host.

## Recommendation
USE NOW — low-effort, single binary, genuinely useful for local dev and small self-hosted deployments today.

## Change History
### 2026-12-11
Initial discovery and review. Slot 3 (developer utilities, debugging, testing) run.
