---
id: "task:m-os-context-js-libs"
status: refining
scope: "m-os / JavaScript library resolution and package integration"
subject: "m-os context js libs"
phase: specification
workflow_refs:
  - behavior/task-records.md
  - workflows/develop.md
  - behavior/specification.md
state_refs:
  - chat_id: "2026-11-23_13-03_dbc9f717-cee0-45bb-86e4-f9bfe8316ce4"
    branch_id: 0
    source_checkpoint: 15
    relation: "source conversation; task registration at checkpoint 16"
source:
  authority: "Operator's previously evidenced product decisions and current explicit task registration request; assistant delegated task partition"
  revision: "2026-11-24T13:15:53+01:00 / checkpoint 16"
---

# Baseline v006 — m-os context js libs
Registered 2026-11-24T13:15:53+01:00. Revision of v005: partially approved requirements, not a fully approved solution. General infrastructure objective: determine how versioned JavaScript libraries can be selected and exposed in development and installed m-os environments, for Node.js, browser and Electron. TextEdit is the first acceptance consumer, not the owner of infrastructure.
Known constraints: PATH resolves executables, not JS module imports; NODE_PATH is not a universal answer (CommonJS only); browser consumes URL assets, Electron splits main/preload/renderer. Preserve existing mk, jsc, pkg, context behavior, prefer existing contracts and targeted justified changes. No arbitrary global loaders, duplicate libraries or dummy commands as a packaging workaround. Actual system architecture/contract must be investigated and approved before dependent code changes. 

## Approved decisions — checkpoint 2 (2026-11-24)
- pkg v2 declarative export namespace: `link/lib/js`.
- Context canonical JS_PATH and equality NODE_PATH = JS_PATH; investigate integration, not approval of all loader/projection choices.
- Browser support is a primary use case. Preserve existing task scope and no substantive implementation until consequential synthesis is approved.

## Checkpoint 3 — revised direction
Operator prefers native node_modules and removing NODE_PATH if feasible. This conditionally supersedes the earlier NODE_PATH = JS_PATH requirement. Do not build a dual resolution mechanism. Retain link/lib/js; JS_PATH retained provisionally for runtime-neutral discovery/browser pending necessity assessment. No approval yet of detailed projection lifecycle or dependency layout.

## Approved architecture — checkpoint 8
- Application runtime view in m-os state, usable via existing launcher; reuse preparation in mk for development. Preserve installed package immutability and context-specific selection.
- Investigate symlink realization first; seriously consider hard links if incompatible. No final materialization policy, exact state location, runtime declaration or browser/Electron contract approved yet.
- NODE_PATH removal remains conditional on native resolution feasibility. No product implementation authorized beyond the approved concept until complete synthesis.

## Approved responsibility boundary — checkpoint 10
- Package immutability is a pkg-catalog/package preparation contract, not an additional runtime guarantee. Launcher/runtime view trusts correctly prepared packages; no runtime integrity scans, permission hardening, checksums, or automatic integrity repair.
- Hard-linked files retain original inode permissions and ownership; never chmod/chown them as part of view preparation. Generated directory entries may be mutable; no extra protection of the view is required now.
- This supersedes earlier proposals for runtime enforcement of package/view immutability. Basic operational error handling (link creation, collisions, incomplete views) remains distinct from immutability enforcement.
- Whether the actual launcher can create hard links remains a feasibility check: same filesystem and effective user permissions, e.g. Linux protected_hardlinks. No weakening of OS policy or automatic privilege escalation proposed. Hardlink primary versus fallback not yet explicitly settled.

## Revised direction — checkpoint 14
- Operator asks for a shared/global installation model rather than duplicated project npm installations, distinguishes m-os catalog packages from ordinary third-party npm packages, and asks how to pin versions. Native ESM may be used for m-os modules and CommonJS for third-party modules; do not conflate package manager with module syntax.
- Avoid hardlink-based runtime projections of individual files: addition/removal requires directory synchronization, which is not desired. Investigate directory-symlink or direct-resolution alternatives. This supersedes preference for hardlinks as a potential primary implementation; no final replacement architecture approved.
- Keep approved state runtime view concept and existing launcher as appropriate, but the view may be only a logical name-to-version index instead of materialized application tree. Preserve existing context-based selection and no package duplication. Keep npm dependency management separate from pkg-catalog; global storage topology, npm manager and resolution mechanism remain proposals.
