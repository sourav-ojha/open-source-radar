# React UI/UX Tool

## Summary
A local-first visual editor for React screens that opens an existing React/Next.js project, lets you click/drag/edit components on a canvas, and saves changes directly back to the project's own JSX/TSX files (reviewable as a normal Git diff). It ships alongside a separate "Report Studio" for designing printable documents (invoices, statements, letters) with export to PDF/HTML/CSV/XLSX/DOCX, and an experimental `.yrf` report-file editor.

## Why I Should Care
This runs entirely locally (no cloud account, no Docker, no database) against a real React codebase and writes back to source — a meaningfully different workflow from cloud design-to-code tools (Plasmic, Builder.io) that require buying into their hosting/CMS layer. The bundled Report Studio (PDF/invoice/statement design with CSV/XLSX data binding) is directly relevant to the product-building axis — invoice/statement generation is a recurring feature any billing-adjacent SaaS needs and would otherwise be hand-built with a PDF library.

## Problems It Can Remove
- Hand-writing layout/spacing tweaks in JSX for a component that would be faster to drag into place visually.
- Building a one-off invoice/statement/report designer from scratch with a PDF library for a billing feature.
- Needing a cloud design tool account (and its vendor lock-in) just to visually adjust an existing React UI.

## Practical Uses
- Fine-tuning spacing/alignment/color on an existing React component visually, then reviewing the resulting JSX diff in Git before committing.
- Designing an invoice or statement template for a product's billing feature using Report Studio, with CSV/XLSX sample data for preview.
- Scaffolding a new Vite React or Next.js App Router project from a template (Blank, Business Dashboard, Data Entry/Form, Operations Console) with Tailwind v4/CSS Modules.
- Extracting simple text from a PDF into editable report objects for a one-off document-generation task.

## Product Opportunities
The Report Studio piece (design once, export to PDF/HTML/CSV/XLSX/DOCX, barcode/QR support, named reusable styles) is itself a building block that could shortcut an invoicing/reporting feature inside a commercial product rather than building one from scratch.

## Agent / Automation Opportunities
Ships a CLI (`node dist/cli.js analyze <path> --json`) for a read-only, agent-consumable project structure check (framework, routes, components, what's editable) without starting the full application — usable as a pre-flight check before a coding agent touches a React project's UI.

## Integration
`git clone` + `npm install` + `npm run build` + `npm start`; opens a local server in the browser. No Docker, database, or cloud account. Integration effort: **Low** — but keep the project folder outside cloud-synced directories (iCloud Drive is called out explicitly as breaking builds).

## Architecture Notes
Three editors (React editor, Report Studio, experimental `.yrf` editor) share one layout model (Layers/Add/Files panel, canvas, properties). Edits stay in a draft with undo/redo until explicitly saved; concurrent edits on separate lines are merged, overlapping ones surfaced as a conflict rather than silently overwritten. Repeated/generated JSX is locked rather than silently misedited. Tailwind/PostCSS styling is explicitly not rendered in the canvas preview (noted limitation, not a silent gap).

## Maturity
Experimental — repo created 2026-11-02, current state version 0.1.0 per README/package.json (not published to npm, no GitHub release tag yet). Only 3 stars/0 forks, single apparent maintainer. The README itself is unusually thorough (user guide, compatibility matrix, known limitations, i18n) for a project this new, which is a positive signal despite the low star count.

## License
MIT, confirmed via GitHub API. No commercial-use restrictions.

## Alternatives
Plasmic, Builder.io, Figma-to-code tools, v0 — all are cloud/SaaS-first or import-only. This tool's differentiator is writing directly back to an existing project's own JSX/TSX with Git-reviewable diffs and no cloud account, plus the bundled printable-report design feature neither of the above targets.

## Risks / Limitations
- Pre-1.0, not on npm, single-maintainer, essentially no external validation yet (3 stars).
- Tailwind/PostCSS visual fidelity gap in the canvas (explicitly documented, not hidden).
- `.yrf` editor explicitly marked experimental; Report Studio's PDF/DOCX export "limits" are per-format and need checking per use case.

## Recommendation
PROTOTYPE — low cost to try on a real side-project React codebase given the zero-infra local setup; worth a trial specifically for the Report Studio invoice/statement angle given its direct product relevance.

## Change History
### 2026-12-29
Initial discovery and review. Slot 7 (experimental projects and hidden gems) run.
