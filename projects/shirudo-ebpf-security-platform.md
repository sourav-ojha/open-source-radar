# shirudo

## Summary
A BPF-based security platform for Linux that lets an operator build and sign "upatches" —
signed micropatches containing BPF programs, kernel livepatches, or userspace runtime-patching
code — push them to an OCI registry, and verify a target node's measured upatch state with
TPM-signed evidence. After boot-time initialization, shirudo locks the target node down for
integrity, enforces signed BPF only, and protects its own deployed assets from root on that
node. Supports x86-64, arm64, and riscv64, with cross-architecture operator/target pairs.

## Why I Should Care
This is virtual-patching-plus-remote-attestation infrastructure for fleets of Linux hosts:
ship a mitigation for a vulnerable kernel or userspace code path without a reboot or a full
OS patch cycle, and get cryptographic (TPM-backed) proof of which patches are actually loaded
on a given node rather than trusting a config-management report. Directly relevant to the MSSP
security admin-portal context — this is the kind of control a security posture product would
want to either integrate or compete with conceptually.

## Problems It Can Remove
- Waiting for a full kernel/userspace patch-and-reboot cycle to mitigate a known vulnerable
  code path on a fleet.
- Trusting unverifiable claims about which security mitigations are actually active on a
  node — TPM-signed attestation closes that gap.
- Building a custom eBPF-based sandboxing/observability layer for containers, Kubernetes
  pods, or (explicitly called out) LLM agents from scratch.

## Practical Uses
- Deploying a stopgap mitigation for a CVE in a vulnerable kernel/userspace path across a
  fleet without waiting for a distro patch.
- Building a custom sandbox policy for containers or Kubernetes pods running untrusted
  workloads (the README explicitly lists "LLM agents" as a target use case).
- Observing process execution, network activity, and privilege changes across a fleet via
  BPF-based upatches instead of standing up a separate eBPF observability tool.
- Hardening edge/embedded devices with long update cycles, where a signed BPF-level mitigation
  is deployable faster than a firmware update.

## Product Opportunities
Secondary relevance to the MSSP admin-portal SaaS: a platform like this (or integrating with
one) could back a "live mitigation + attestation" feature distinct from passive vulnerability
scanning — showing a client cryptographic proof that a specific mitigation is loaded, not just
that a patch was "applied" per a config-management log.

## Agent / Automation Opportunities
Explicitly scoped for building custom BPF-based sandboxes for LLM agents, alongside containers
and Kubernetes pods — worth revisiting if a future project needs to sandbox an agent's local
execution more tightly than a container boundary alone provides.

## Integration
High effort: this is kernel/BPF-level infrastructure requiring a TPM on target nodes for
attestation, a signing/OCI-registry setup on the operator side, and real operational
investment to run safely — not something to pilot casually on a workstation. Delivery is
one-shot pull commands against an OCI registry, no daemon or listening socket on the target.

## Architecture Notes
The operator builds and signs upatches, pushes them to an OCI registry; each target node pulls
them and the kernel verifies the Livepatch or BPF loader's signature against a sealed BPF
keyring before running it (shirudo itself verifies userspace-only upatches). Every change to
loaded upatches extends a per-boot TPM register; `shirudo attest` returns evidence the operator
verifies offline. From initrd onward, shirudo's own guards protect its runtime and state from
root on the target — the operator's signing key is never held on the target node. A published
threat model documents how attacker-related risks are meant to be managed.

## Maturity
Emerging but substantial: created October 2026, 2,961 stars, 335 forks, 35 contributors, 14
subscribers — a real community rather than an inflated-engagement signature (no suspicious
star-to-fork/subscriber ratio). Has its own documentation site, a Zulip community chat, and a
published threat model.

## License
BSD-2-Clause. No commercial-use restrictions.

## Alternatives
- Standard kernel live-patching (kpatch, kGraft) — no BPF-centric delivery model, no built-in
  TPM attestation of patch state, no explicit sandboxing-for-agents use case.
- Falco, Tetragon — eBPF-based runtime security/observability, but focused on detection rather
  than signed micropatch delivery with remote attestation.
- Building a custom eBPF sandbox/observability layer in-house — the stated alternative this
  removes.

## Risks / Limitations
- Requires a TPM on target nodes for the attestation story to work as designed — not usable
  on hardware/VMs without one.
- Kernel/BPF-level software carries inherent operational risk (a bad upatch affecting a live
  kernel); the project's own threat model and "how it works" docs should be read in full
  before any real deployment.
- Young project (about 2.5 months old at review) despite a large community — worth watching
  for how the project handles its first real-world incident or CVE response before trusting it
  in production.

## Recommendation
STUDY — the signed-upatch-plus-TPM-attestation architecture is worth understanding for the
MSSP security context even without deploying it; the operational complexity (TPM, signing
infrastructure, kernel-level risk) argues against a casual pilot.

## Change History
### 2026-12-25
Discovered during slot-3 (developer utilities, debugging, testing) research, with secondary
relevance to the MSSP security context. GitHub API verified: 2,961★/335 forks/35 contributors/
14 subscribers, created 2026-10-13, BSD-2-Clause.
