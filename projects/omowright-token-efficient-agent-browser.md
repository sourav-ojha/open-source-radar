# OmOWright

## Summary
OmOWright is a browser-automation library (JS, MIT) that deliberately mirrors the Playwright API (`page.goto`, `.locator().click()`, `getByRole`, etc.) because LLMs have seen more Playwright in training than any other browser API. Underneath, every method is a thin wrapper over raw Chrome DevTools Protocol calls — Playwright's shape without Playwright's own CDP abstraction layer — and the primary read primitive is a token-efficient accessibility-tree snapshot rather than raw DOM/HTML.

## Why I Should Care
This is a building block, not another "browser agent" app — relevant because of the token-efficiency argument it backs with real numbers: a compact accessibility snapshot runs 4.7%–36% the size of raw HTML depending on page type, with a `diff` mode that returns only what changed since the last snapshot. Any future project wiring an LLM to browser control benefits from this approach over feeding raw DOM.

## Problems It Can Remove
- Removes the token cost of feeding raw HTML/DOM to a model driving a browser.
- Removes the need to teach a model a new browser-automation vocabulary — it already knows Playwright's API from training data.
- Removes reliance on DOM structure for pages where the DOM lies (canvas apps, custom widgets) via a pixel-coordinate fallback mode (`createCua`).

## Practical Uses
- Backing library for a custom browser-automation agent tool where token cost per action matters (long-running or high-frequency browser tasks).
- `page.snapshot({ diff: true })` for agents that need to notice what changed after an action rather than re-reading the whole page.
- `page.snapshot({ find: "..." })` for a targeted look at one part of a page without the full accessibility tree.

## Product Opportunities
None directly — a lower-level library other tools would be built on top of, not an end-user product.

## Agent / Automation Opportunities
This is itself agent infrastructure: a token-efficient browser-control primitive for any custom agent that needs to drive a real browser. Distinct from the saturated wave of packaged "browser agent" apps — it's closer to Playwright itself than to a competing product.

## Integration
`npm install omowright` (or equivalent), `connectPipe()` against a Chromium binary path. No server beyond the browser process itself. Integration effort: **Medium** — it's a library to build on, not a drop-in tool; requires writing the agent loop around it.

## Architecture Notes
Explicitly built on the published argument (cited in the README) that browser agents should follow the model's training data shape (Playwright), minimize token cost (accessibility snapshot over raw DOM), treat CDP as an implementation detail, and fall back to pixel coordinates when DOM doesn't reflect what's rendered. Benchmark methodology is unusually transparent: exact commit, browser version, and date are given for every number, and the README openly notes run-to-run variance on live pages rather than presenting a single flattering figure.

## Maturity
Early — created 2026-08-27 (~4 months old), 24 stars / 8 forks / 0 subscribers, v0.5.1 (npm-confirmed). 20 of 30 sampled issues were filed by the project's own author in a rapid todo-list cadence, with a bot and one external contributor also present — a maintenance pattern closer to solo-author active development than a community project, though the published benchmarks and honest handling of known bugs (e.g. a documented timing issue in #152) read as real engineering rather than marketing.

## License
MIT.

## Alternatives
Playwright/Puppeteer directly (full DOM, not token-optimized for LLM use), the broader wave of packaged "browser agent" products (fastbrowse, Browser4, WeWorker, webbrain, octoweb, and similar — these are end-user agent apps, not an automation primitive library, so not a direct substitute).

## Risks / Limitations
- Solo-author issue-filing pattern — community engagement beyond the author is thin; bus-factor risk.
- A library, not a tool — requires writing the agent loop around it, unlike a ready-made browser-agent product.
- 4 months old; API stability not yet proven over time.

## Recommendation
PROTOTYPE — worth evaluating as the browser-control primitive underneath a custom agent tool if token cost on browser tasks becomes a real constraint; not a fit if a ready-made browser-agent product is what's actually needed.

## Change History
### 2026-12-15
Initial discovery and review. Slot 7 (experimental projects and hidden gems) run.
