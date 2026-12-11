# Mockttp

## Summary
Mockttp is a Node/browser-isomorphic HTTP mock server and scriptable proxy library: stub responses, verify what was actually sent over the wire (not just stubbed in-process), intercept HTTPS with built-in self-signed certificate generation, and run identical test code in Node or the browser. It is the library that powers HTTP Toolkit's own interception internals, and is fully usable standalone and headless.

## Why I Should Care
Most JS HTTP-mocking libraries stub the client in-process (nock, fetch-mock-style), which means tests exercise mock code rather than the real network path and miss encoding/header/TLS-handshake bugs. Mockttp runs a real server or proxy, giving true integration tests, and the same test code works in both Node and the browser.

## Problems It Can Remove
- In-process stubs that don't catch real network-layer bugs.
- Separate mocking setups for Node-backend tests vs. frontend-bundle tests.
- Ad hoc scripts for inspecting what a third-party SDK or native binary actually sends over HTTPS.

## Practical Uses
- True integration tests that make real HTTP requests through the actual network stack.
- A scriptable HTTPS-intercepting proxy for debugging exactly what a third-party SDK sends.
- Parallel test suites, each with an autoconfigured mock server/port, avoiding shared-state flakiness.
- One mock definition set covering both a Node backend and a frontend bundle's tests.

## Product Opportunities
Could back a "replay third-party API responses" fixture layer for integration tests against payment/notification providers, without hitting real endpoints in CI.

## Agent / Automation Opportunities
Scriptable as a headless proxy — usable inside a CI job or agent sandbox to capture and replay HTTP traffic for regression checks.

## Integration
`npm install --save-dev mockttp`. No server process to manage beyond what the library itself starts programmatically. Integration effort: **Low**.

## Architecture Notes
Mock server and mocking proxy share one core: requests are matched against registered rules (`forGet`, `forPost`, etc.), with full typing and promise-based assertions throughout. HTTPS interception generates self-signed certificates on the fly, dynamically, rather than requiring a pre-provisioned cert. Isomorphic design means the same API surface works whether the code under test runs in Node or a browser tab.

## Maturity
Mature — established 2016, 894 stars, 117 forks, actively maintained (pushed the day of this review), backing a real commercial product (HTTP Toolkit). Subscriber count (6) is thin relative to stars, though commit activity is current.

## License
Apache-2.0, confirmed via npm registry metadata.

## Alternatives
- **nock** — the more commonly reached-for Node-only in-process HTTP stub; doesn't do true integration testing or browser support.
- **MSW (Mock Service Worker)** — service-worker-based, popular for frontend mocking, doesn't double as a scriptable rewriting proxy.
- **WireMock** — JVM-based, more mature for polyglot teams, heavier to run alongside a pure Node stack.

## Risks / Limitations
- GitHub's reported "latest release" (v4.0.0, June 2025) is stale against npm's real current version (4.7.0) — another confirmation of the standing rule to check npm/PyPI over GitHub release metadata.
- Thin external maintainer visibility (6 subscribers) relative to 894 stars.

## Recommendation
USE NOW — low-effort npm install, mature and actively maintained, directly useful for integration-testing any Node/TS service that makes outbound HTTP calls.

## Change History
### 2026-12-11
Initial discovery and review. Slot 3 (developer utilities, debugging, testing) run.
