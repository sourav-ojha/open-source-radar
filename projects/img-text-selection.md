# img-text-selection

## Summary
A JavaScript/TypeScript library that adds a selectable, copyable text layer over an existing `<img>` element. OCR runs entirely in the browser (ONNX Runtime Web, WebGPU with a WASM SIMD fallback, no server round-trip or image upload), recognizing text lines and table/grid cells so a user can drag-select and copy text or a table as HTML/TSV, exactly as on real page text. Ships bindings for vanilla JS, Vue 3 and React.

## Why I Should Care
Adding real text-selection UX to an image (not just an OCR text dump below it) is a narrow problem most apps punt on entirely. This solves it client-side with no backend cost, framework bindings for React/Vue, and a live demo that lets the claim be checked directly.

## Problems It Can Remove
Wiring ONNX Runtime Web with a WebGPU/WASM fallback, running a detection+recognition OCR model in a Web Worker, and positioning an SVG selection layer that tracks tilted text and table cells is a multi-day frontend task; this ships it as an npm install plus a few lines of binding code.

## Practical Uses
- Let a user copy an error message straight out of a screenshot pasted into a support/knowledge-base viewer
- Make a scanned-document viewer's image pages text-selectable without running server-side OCR
- Select rows out of a sales-slip or receipt image in an admin/ERP screen and paste into a spreadsheet
- Add "select text in this image" to a chat or ticketing UI that displays user-submitted screenshots

## Product Opportunities
A drop-in UI affordance for any admin panel or document viewer that currently shows images as opaque pixels — fits the admin-panel/dashboard building-block axis directly, with zero added backend infrastructure.

## Agent / Automation Opportunities
An installable AI coding-agent skill (`npx skills add vergil-lai/img-text-selection`) helps an agent choose an integration and troubleshoot OCR; no MCP/CLI surface since this is a frontend UI library, not a service.

## Integration
Deployment: npm package (`img-text-selection`), bundled into any frontend build; fully client-side, no backend, no OCR service, no image upload.
Interfaces: JS/TS API, Vue 3 directive/composable, React hooks.
Integration effort: **Low**

## Architecture Notes
Clicking a bound image transfers its bytes to a module Web Worker, which loads OCR models on demand (WebGPU, falling back to WASM SIMD), detects text regions and grid lines, and recognizes each line; the main thread then overlays an SVG text layer positioned from the recognized coordinates for native-feeling drag selection.

## Maturity
Emerging, pre-1.0. GitHub API verified: MIT, 24 stars, 0 forks, created 2026-09-03, pushed 2026-12-19. npm registry: `img-text-selection` v0.3.1, license MIT. Solo-maintained (34 commits, one author) with modest, organic-looking traction — no inflated-engagement signature.

## License
MIT, confirmed via npm package metadata and GitHub API. No restrictions on commercial or embedded use.

## Alternatives
- Server-side OCR (Tesseract, cloud OCR APIs) — requires a backend round-trip and typically an upload; this runs fully client-side instead
- The project's own documented in-browser-OCR-engine comparison (`guides/comparison.md`) against other options

## Risks / Limitations
- Solo-maintained — bus-factor risk for long-term support
- Model-asset bundle size adds to the frontend bundle (PP-OCRv6 Tiny by default); check against an app's bundle-size budget
- Pre-1.0 (v0.3.1) — API may still change

## Recommendation
**PROTOTYPE** (score 7.3/10) — today's Small but High-Leverage Utility. Worth dropping into one existing document/screenshot viewer to see real-world OCR accuracy before wider adoption.

## Change History
### 2026-12-19
First discovered and reviewed. Verified via GitHub API and npm registry.
