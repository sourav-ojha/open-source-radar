# Buggregator

## Summary
A single ~40 MB binary that catches nearly everything an app sends during local
development: Sentry SDK errors/traces/LLM calls, Symfony VarDumper and Spatie Ray
dumps, Monolog logs, SMTP mail, XHProf profiles, and arbitrary HTTP traffic — then
exposes all of it through a local web UI, an HTTP mock/proxy server, and an MCP server
for AI agents. No account, no cloud, no Buggregator package added to the app itself.

## Why I Should Care
This collapses five or six separate local-dev tools (mail catcher, error tracker, HTTP
mock server, profiler, in-browser debugger) into one binary with a 30-second install.
The MCP server and LLM-call capture (OpenAI/Anthropic/Gemini/Ollama prompts, tool calls,
token/cost estimates) mean a coding agent debugging an issue can read captured errors,
requests, and LLM traffic directly instead of the developer copy-pasting logs into chat.

## Problems It Can Remove
Replaces Mailhog/MailCatcher for SMTP capture, a throwaway Sentry dev project for error
tracking, a separate mock server (Prism/WireMock) for stubbing external APIs, and manual
console-log debugging of outgoing HTTP calls — all run from one process instead of four.

## Practical Uses
- Catch outbound SMTP mail from a Node/Next.js app during development, with an API to
  wait for a message and pull a verification link or code out of it for E2E tests.
- Catch Sentry SDK errors and traces locally during development instead of burning a
  real Sentry project or trusting console output.
- Mock an external API from an OpenAPI spec, or capture-and-replay real responses, while
  building against a dependency that isn't ready yet.
- Proxy outgoing calls with injected delays or broken-connection rules to test
  resilience paths without standing up a separate chaos-engineering tool.
- Let an AI agent read captured errors, HTTP traffic, and LLM-call logs over MCP while
  diagnosing a bug in the same session.

## Product Opportunities
The MCP + LLM-call-capture angle is directly reusable as a debugging aid while building
or maintaining his own AI-agent-backed products, beyond its general use as a local dev
tool for client or personal projects.

## Agent / Automation Opportunities
Native MCP server exposes captured errors, dumps, HTTP traffic, and LLM calls as tool
calls, so an agent working on a bug can query what the app actually sent/received
without the developer manually relaying it.

## Integration
Single binary (Linux/macOS/Windows, x86-64/ARM) installed via a one-line curl/PowerShell
script, or Docker. Integration effort: Low — no code changes needed in the app for mail,
HTTP, dump, or profile capture; Sentry/Monolog capture needs pointing the existing SDK's
DSN/handler at the local Buggregator instance.

## Architecture Notes
Speaks the wire protocols of existing SDKs (Sentry, VarDumper, Monolog, SMTP, XHProf)
rather than requiring a Buggregator-specific client library — the app doesn't know it's
talking to Buggregator instead of the real service. This is the same trick that makes
Mailhog/MailCatcher drop-in; Buggregator just does it across many more protocols at once
and adds an MCP read layer on top.

## Maturity
Mature. 1092 stars, 46 forks, created May 2022, actively released (v2.24.0 on
2026-12-30), Docker pulls in the tens of thousands, active Discord community.

## License
MIT. No restrictions on commercial use, self-hosting, or embedding.

## Alternatives
- **Mailhog / MailCatcher** — SMTP capture only, no errors/profiling/MCP.
- **Prism, WireMock** — API mocking only, no error/dump/mail capture.
- **Sentry (hosted/self-hosted)** — production-grade but heavier to stand up just for
  local dev, and has no local Xdebug/dump/mail capture.
- **ngrok + manual console logging** — ad hoc, no persistent UI or MCP access.

## Risks / Limitations
- Originated in and still documents itself heavily around the PHP/Symfony ecosystem
  (VarDumper, XHProf, Xdebug); Node/JS coverage is real but secondary — verify the Sentry
  JS SDK, SMTP, and HTTP capture paths meet the actual workflow before relying on it
  daily.
- Single maintainer-led project (butschster) despite a real community (Discord, 46
  forks) — check bus-factor before treating it as permanent infra.
- Local-only tool; not designed or intended for production use.

## Recommendation
USE NOW — low-risk, low-effort install that replaces several smaller dev tools at once;
worth trying immediately on the next project needing mail capture, API mocking, or
Sentry-style error catching during development.

## Change History
### 2026-12-31
Discovered via GitHub topic search (`topic:developer-tools`+`topic:debugging`) during
slot 2 (product infrastructure, APIs, backend components) discovery. A prior run logged
`buggregator/trap` (a client-side dump library under the same org) as evaluated but
never catalogued it; `buggregator/server` is the main project and a distinct, more
relevant entry. Catalogued as USE NOW, 8.3/10.
