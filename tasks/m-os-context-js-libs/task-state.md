---
id: "task:m-os-context-js-libs"
status: refining
scope: "m-os / JavaScript library resolution and package integration"
subject: "m-os context js libs"
parent: null
depends_on: []
active_plan: plans/plan-001.yaml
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

# Task state — m-os context js libs
Registered 2026-11-24T13:15:53+01:00. Status refining, specification phase. Independent root prerequisite of task:textedit-app-service.

## Current objective
Resolve the general JS-library selection and loading contract for development and production under m-os, in Node.js, Electron and browser. Reuse existing runtime/native mechanisms where feasible and maintain compatibility with mk/jsc/pkg/context.

## Known facts and boundaries
- PATH is executable discovery, not native JS import resolution. NODE_PATH is CommonJS-only; browser uses URLs; Electron is Node + Chromium.
- m-os current v2 library export accepts sh/java only and rejects env-only library packages. Exact implementation refs and candidate alternatives in specification.
- TextEdit package acceptance is blocked until usable solution exists.
- User explicitly delegated whether to create separate task; creation is authorized, architecture changes not yet approved.
No code changes. link/lib/js and NODE_PATH = JS_PATH approved at checkpoint 2; node_modules projection, export shapes and browser adapter remain proposals.

Baseline [v005](baseline-v005.md); [specification](task-specification.md); proposed plan plans/plan-001.yaml; latest EV-0006.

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

## Isolated verification — checkpoint 8
Actually executed Node v22.16.0 in temporary directories. Separate app, a and b roots; ESM app imports a, a imports b; NODE_PATH and NODE_OPTIONS removed. State view of symlinks: default failed ERR_MODULE_NOT_FOUND; preserve-symlinks-main alone failed; both preservation flags passed (a:b). State view with real directories and hard-linked regular files passed with no flags (a:b); verified shared inode, same device. Hard links require same filesystem, platform/permissions support, cannot hard-link directories; modification/chmod through a link affects original inode. Development rebuild atomic replacement can stale hardlinks; no hardlink fallback selected automatically. Earlier runtime immutability enforcement proposal superseded at checkpoint 10. Electron unavailable in local environment; browser/Electron and m-os launch integration not tested. Next verify runtime contract and topology, provider resolution, operational view lifecycle and web public projection; propose concrete policy before code changes.

## Approved responsibility boundary — checkpoint 10
- Package immutability is a pkg-catalog/package preparation contract, not an additional runtime guarantee. Launcher/runtime view trusts correctly prepared packages; no runtime integrity scans, permission hardening, checksums, or automatic integrity repair.
- Hard-linked files retain original inode permissions and ownership; never chmod/chown them as part of view preparation. Generated directory entries may be mutable; no extra protection of the view is required now.
- This supersedes earlier proposals for runtime enforcement of package/view immutability. Basic operational error handling (link creation, collisions, incomplete views) remains distinct from immutability enforcement.
- Whether the actual launcher can create hard links remains a feasibility check: same filesystem and effective user permissions, e.g. Linux protected_hardlinks. No weakening of OS policy or automatic privilege escalation proposed. Hardlink primary versus fallback not yet explicitly settled.
