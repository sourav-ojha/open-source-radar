# InkUI

## Summary
InkUI applies the shadcn/ui model — a CLI that copies TypeScript component source into your own project rather than shipping a black-box npm dependency — to [Ink](https://github.com/vadimdemedes/ink), the React renderer for terminal UIs. `npx @inkui-cli/inkui add spinner` drops an editable `Spinner.tsx` straight into your project.

## Why I Should Care
Every CLI tool he builds in Node ends up needing the same spinner/progress-bar/select-menu/table components rewritten from scratch. InkUI removes that rebuild without committing to an opaque dependency — the copy-paste model means the components stay editable alongside the rest of the CLI's code, exactly like shadcn/ui for web components.

## Problems It Can Remove
- Removes rebuilding spinners, progress bars, select menus, and tables for every new Ink-based CLI.
- Removes the choice between "write it from scratch" and "depend on an opaque component library" for terminal UI — gives the editable middle ground.

## Practical Uses
- Scaffolding a new internal CLI tool (deploy scripts, admin utilities, agent-facing tools) with a consistent terminal UI without starting from zero.
- Building a polished setup/onboarding CLI for a micro-SaaS product (the project's own demos — DeployKit, AuditShield, DevDash — are aimed at exactly this kind of CLI).
- Quickly assembling interactive prompts (multi-select, confirm, dialog) for internal tooling.

## Product Opportunities
Not a product component itself, but directly useful for building polished CLIs for his own products (onboarding wizards, admin CLIs) faster.

## Agent / Automation Opportunities
None directly — this is a human-developer-facing component library, not an agent tool. Indirectly useful for building CLI tools that an agent could shell out to.

## Integration
`npx @inkui-cli/inkui add <component>` after `npm install ink@^6 react@^19`. No server, no config, no Docker. Integration effort: **Low**.

## Architecture Notes
37 components plus 4 terminal hooks, organized in build phases (foundations, then layout/navigation). Published as a real npm package (`@inkui-cli/inkui`, confirmed v0.8.0) with CI and a documentation/demo site (Vercel-hosted), not just a GitHub README.

## Maturity
Early — created 2026-04-07 (~8 months old), only 12 stars / 1 fork / 0 subscribers. Thin community traction, but the implementation itself (real npm package, CI, docs site, 37 shipped components) reflects genuine sustained engineering effort rather than a weekend throwaway.

## License
MIT. No commercial-use restrictions.

## Alternatives
Hand-rolled Ink components (the status quo), `ink-spinner`/`ink-select-input` and similar single-purpose Ink packages (narrower scope, traditional dependency model rather than copy-paste), Clack/Prompts (different UX model, not component-based).

## Risks / Limitations
- Very thin adoption signal (12 stars, 1 contributor visible) — a solo project; no evidence yet of sustained maintenance beyond the current build-out.
- No MCP/agent angle — purely a human-developer tool.

## Recommendation
PROTOTYPE — worth pulling into the next internal CLI tool to see if the copy-paste model holds up in practice; too thin on adoption evidence to call USE NOW outright, but zero risk to try given the copy-paste distribution model (no ongoing dependency to break).

## Change History
### 2026-12-15
Initial discovery and review. Slot 7 (experimental projects and hidden gems) run. Flagged as today's Small but High-Leverage Utility.
