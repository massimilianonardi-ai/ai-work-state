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

# Baseline v008 — m-os context js libs
Registered 2026-11-24T13:15:53+01:00. Revision of v007: partially approved requirements, not a fully approved solution. General infrastructure objective: determine how versioned JavaScript libraries can be selected and exposed in development and installed m-os environments, for Node.js, browser and Electron. TextEdit is the first acceptance consumer, not the owner of infrastructure.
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

## Checkpoint 15 — preferred context symlink design (conditional)
Operator favors symlinks per context and requests concrete resulting architecture. Prefer directory symlinks and native Node flags, not hardlink projections or custom hooks. This is a preferred candidate, not final authorization for product code; Electron compatibility and third-party graph are still gates.
- pkg remains central versioned physical store; link/lib/js exports logical names. context selects versions and publishes JS_PATH; no NODE_PATH in proposed design. Runtime index in state contains real node_modules directory with directory symlinks to selected library exports. App directory symlink must also be under view (e.g. runtime/app or runtime/apps/<app-id>) so node_modules is ancestor. Launcher passes --preserve-symlinks and --preserve-symlinks-main for Node. Do not equate CWD with module origin.
- Reuse view by effective selection fingerprint (including third-party graph when relevant), avoid changing target of links in use; app identity/version distinct where needed. Exact state/cache naming, lifetime and declaration remain proposals. No runtime integrity enforcement. No source file sync; additions/removals visible via directory links, but already-loaded modules still cached.
- mk uses same preparation after build/context selection; local directory exports replace selected installed library by explicit local override. Browser uses public web/js projection or URL mapping, not Node flags; explicit public assets, import maps for bare ESM names.
- npm packages remain separate and version-locked; shared physical store desired; one flat index cannot encode conflicting versions of same name inside one process. Do not assume pnpm isolated graph works with preserve flags; native third-party graph and Electron must be tested before choosing product integration. Electron generic executable with external JS app is candidate, not proven; packaged apps restrict NODE_OPTIONS, may ignore flags. Windows symlink creation authority to verify.

## Checkpoint 16 — prefer investigating NODE_PATH with directory symlinks
Operator proposes symlinks plus NODE_PATH, no special Node/Electron preservation flags, investigate whether Electron requires paths ending in node_modules before final implementation decision. This supersedes previous preference to eliminate NODE_PATH if feasible and to use preservation flags; candidate only, not implementation authorization. Keep m-os package selection/version pinning, centralized physical store, runtime state view if required and browser URL projection. No hardlink file synchronization or custom loader proposed.
