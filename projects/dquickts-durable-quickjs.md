# dquickts

## Summary
A fork of Fabrice Bellard's QuickJS (also pulling in ports from quickjs-ng) that adds two
capabilities to the embeddable JS engine itself: durable execution — pause a running program
mid-statement (even inside a `for` loop or a pending host call), serialize the entire heap to
bytes, and resume it later in a different process — and native TypeScript, with types erased
at parse time and no transpile step. Ships Rust bindings (a port of `rquickjs`) exposing both.
Maintained by Stencil Labs, Inc.

## Why I Should Care
This is a lower-level primitive than a workflow engine (Dagu, Temporal): it's durable
execution *inside the language runtime itself*, with branch-exact metering that survives
suspension and snapshotting. It's the kind of building block a workflow engine, a
long-running agent script host, or a Lambda-friendly "pause while waiting on an external
event" runtime would be built on top of — worth understanding even without adopting it
directly.

## Problems It Can Remove
- Hand-rolled checkpoint/resume logic for a long-running script that needs to survive a
  process restart or a Lambda timeout.
- A transpile step for running TypeScript in an embedded/sandboxed context.
- Building a custom "suspend while waiting on I/O" mechanism inside a scripting layer.

## Practical Uses
- A durable REPL (`qjs --drepl session.snap`) whose functions, variables, and closures survive
  quitting and restarting — useful for long exploratory scripting sessions.
- Embedding a sandboxed, pausable TypeScript runtime inside a Rust service (via the `rquickjs`
  bindings) for plugin/extension execution that needs to suspend on a host call.
- Studying `JS_RequestSuspend`/`JS_WriteSnapshot`/incremental snapshot delta design as a
  reference architecture before building (or extending) a durable job/workflow system.

## Product Opportunities
- A pausable-script execution primitive is a plausible building block for a micro-SaaS
  "durable automation" product (e.g. user-authored scripts that wait on webhooks/approvals
  without holding a process open) — this is infrastructure for that, not the product itself.

## Agent / Automation Opportunities
Not agent-specific by design, but the suspend/resume primitive maps directly onto the
"agent waits on a human approval or external event mid-task" pattern already seen in other
catalogued tools (e.g. glide-mq's `job.suspend()`); this operates one layer lower, inside the
script engine rather than the job queue.

## Integration
High effort: this is not an npm package — it's a C engine you build from source (`make`
produces `qjs`, `qjsc`, `libquickjs.a`) or embed via the Rust bindings. No prebuilt binaries
or package-registry distribution observed. Fits as embedded infrastructure inside a service
you build, not as a drop-in dependency.

## Architecture Notes
`JS_RequestSuspend()`/`JS_Resume()` pause and resume a running program, including a suspended
call stack; `JS_SuspendCall()`/`JS_ResumeWith()` let a C host function park its JS caller until
the host supplies a result — the mechanism that would let a host runtime suspend a script on
an external event rather than blocking a thread. Snapshots can be incremental (`JS_SNAPSHOT_
BASE`/`JS_SNAPSHOT_DELTA`), storing only what changed since a base snapshot. TypeScript support
erases types at parse time directly to bytecode — no separate transpile pass — and also
compiles decorators (2023-05 standard and TS legacy) and ES2026 explicit resource management
(`using`/`await using`).

## Maturity
Emerging but substantial: created October 2026, 531 stars, 18 forks, 21 contributors, active
commits. No tagged GitHub releases — versioned against the upstream QuickJS snapshot it tracks
(`2026-06-04` per `VERSION`), with unreleased changes tracked in `Changelog`. GitHub reports
license as `NOASSERTION`, but the repository's own `LICENSE` and README "Credits and license"
section confirm MIT (the GitHub detector likely fails on the modified copyright header, not an
actual license change).

## License
MIT (confirmed via repository LICENSE file, not GitHub's NOASSERTION metadata flag). No
commercial-use restrictions.

## Alternatives
- Stock QuickJS / quickjs-ng — no durable execution or heap snapshotting.
- Temporal, Dagu (already catalogued) — durable execution at the workflow-orchestration layer,
  not inside the language runtime; coarser-grained, not applicable to arbitrary suspension
  mid-statement.
- V8 isolates with manual checkpointing — no equivalent built-in heap-snapshot/resume
  primitive at this granularity.

## Risks / Limitations
- No package-registry or binary distribution — adopting this means building and maintaining a
  forked engine, a real maintenance burden if upstream QuickJS or quickjs-ng diverges further.
- No tagged releases yet; "stability" is judged by commit activity and contributor count, not
  a release history.
- Durable host calls and snapshotting have documented limitations in the README (host-side
  contract obligations) that need careful reading before relying on them for anything
  production-critical.

## Recommendation
STUDY — the suspend/resume/snapshot design is worth understanding as a reference architecture
for any future durable-execution or long-running-agent-script project; not something to adopt
as a dependency today given the build-from-source-only distribution.

## Change History
### 2026-12-25
Discovered during slot-3 (developer utilities, debugging, testing) research. GitHub API
verified: 531★/18 forks/21 contributors, created 2026-10-19, no tagged releases, license MIT
(GitHub metadata shows NOASSERTION but the repo's own LICENSE/README confirm MIT).
