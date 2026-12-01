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

# Task specification — m-os context js libs
Status: refining; [baseline-v008.md](baseline-v008.md) captures partial approval, not authorization for all system changes.

## Objective
A general, simple and robust method for selecting versioned JavaScript libraries from source builds and installed packages, making them available to Node.js, browser and Electron consumers without forcing application source changes for development vs production.

## Verified starting point
m-os@359469c59633f90c5f81e7825712544a15467c37: pkg v2 library validation accepts sh/java only; env-only facility package is insufficient under current validator. m-mk@9475f8a1785772532becd4f877f243c26ab1a2a6 coordinates project builds and context activation; JSC emits classic browser script and CommonJS bundles. Source documentation: [installed-library-boundary](https://github.com/massimilianonardi-ai/m-textedit-web/blob/3d7ddfd4ae5503e026a4d430caed60cf151de81b/docs/installed-library-boundary.md). link/lib/js is approved; facility-env asset roots remain hypotheses.

## Use cases and verification
| ID | Usage | Acceptance |
| --- | --- | --- |
| UC-01 | Local consumer selects local built lib | mk dependencies/build/context select actual intended source artifact, no publish/install |
| UC-02 | Installed consumer selects library | pkg installs correct compatible concrete, runtime finds it without sources/build tools |
| UC-03 | Node CommonJS/ESM consumers | Verify native resolution choices and documented constraints with actual execution |
| UC-04 | Browser and Electron consumers | Same selected assets delivered using URLs; main/renderer separation; no unsafe Node renderer access |
| UC-05 | Coexisting versions and local edits | Explicit selection, compatibility/fail-closed errors, local changes not changing installed releases |
| UC-06 | Existing m-os users | No regressions in shell/Java libraries, PATH/CLASSPATH, existing pkg/context and mk contracts |

## Open architecture decisions
- Model of JS artifacts and exports (classic script, CommonJS, ESM; package shape).
- Existing native resolution via node_modules vs explicit m-os-selected paths; whether/where a JS path projection is needed.
- Separation of library version selection, Node loader integration and URL asset serving; context local override and installed dependency rules.
- Whether minimal pkg changes can reuse existing typed export or facility contracts; scope, migration, security, impact and tests.
Investigate existing code and official runtime behavior. Present alternatives and one complete grounded recommendation before substantive changes. JS_PATH and NODE_PATH equality approved; no new loader or full implementation approved.

## Approved decisions — checkpoint 2 (2026-11-24)
- pkg v2 declarative export namespace: `link/lib/js`.
- Context canonical JS_PATH and equality NODE_PATH = JS_PATH; investigate integration, not approval of all loader/projection choices.
- Browser support is a primary use case. Preserve existing task scope and no substantive implementation until consequential synthesis is approved.

## Investigation / proposal (not approved implementation)
- Ordered colon-separated absolute search roots; context owns selection and lifecycle, including reactivation, deactivation, host state, envelope and readonly preflight. Host merge/conflict policy unresolved.
- m-os@359469c59633f90c5f81e7825712544a15467c37: pkg-integration.lib.sh lines 310–437 validates only sh/java and readable regular files; v2 descriptors are text paths and materialized symlinks. JS file or package-directory export and containment/entrypoint rules need explicit design. context.lib.sh lines 1460–1525 iterates selected concrete bin/sh/java; JS analogous but no Java wildcard. No source edits.
- Node 22.16.0 local isolated probe: CJS loads package through NODE_PATH, ESM fails with NODE_PATH alone; symlink node_modules enables ESM; nearer node_modules wins over NODE_PATH. Transitive ESM realpath dependencies remain to test; no production acceptance.
- Browser: JS_PATH is server-side only. Propose selected export registry mapped to stable public URL /js/<name>/<asset>; serve classic jsc outputs unchanged or use native import maps for browser ESM. Only explicit browser-public artifacts; protect containment, collisions, traversal, MIME, caching and authorization. No browser exposure of environment/local paths/private assets. Static deploy may generate projection/import map; Electron renderer uses same URLs/import map via local secure protocol or HTTP host, main uses Node; sandbox retained.
- Source/local override versus installed: same logical name and URL, context selects concrete root; no per-file fallback across versions. Project-specific node_modules projection optional; npm collision/precedence and transitive dependencies need tests. Exact browser entry metadata and URL implementation are proposals.
- References: https://nodejs.org/api/modules.html ; https://nodejs.org/api/esm.html ; https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script/type/importmap ; https://www.electronjs.org/docs/latest/tutorial/esm .

## Checkpoint 3 — revised direction
Operator prefers native node_modules and removing NODE_PATH if feasible. This conditionally supersedes the earlier NODE_PATH = JS_PATH requirement. Do not build a dual resolution mechanism. Retain link/lib/js; JS_PATH retained provisionally for runtime-neutral discovery/browser pending necessity assessment. No approval yet of detailed projection lifecycle or dependency layout.

## Practical investigation
- m-mk@9475f8a1785772532becd4f877f243c26ab1a2a6 docs/context-integration/{flows,interfaces}.md and examples/local-jsc/app/mk.json show existing dependency builds and context-run re-entry; no node_modules projection yet evidenced.
- Proposed: mk prepares app-specific generated symlinks after local dependency builds before relevant actions; installed launch prepares or uses context-specific projection independently of mk. Do not mutate shared installed immutable package roots at runtime, overwrite npm entries, or share a mutable view across incompatible concurrent contexts. Exact owner/location TBD.
- Executed isolated Node v22.16.0 ESM probe with NODE_PATH unset: app/node_modules/a and b symlink to separate real package roots; a imports b. Default fails ERR_MODULE_NOT_FOUND; --preserve-symlinks succeeds; a real package root with its own node_modules/b symlink also succeeds. Per-package links would need an appropriate immutable/install-time or isolated graph, not shared mutable roots. Flag has native-addon/module identity caveats; validate Electron and main-entry behavior. https://nodejs.org/download/release/v22.18.0/docs/api/cli.html ; https://nodejs.org/api/modules.html .
- Browser still needs public URL projection/import map; reuse same selected graph, not expose entire node_modules. Determine whether JS_PATH adds value once graph available. No product code changed.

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

## Revised direction — checkpoint 14
- Operator asks for a shared/global installation model rather than duplicated project npm installations, distinguishes m-os catalog packages from ordinary third-party npm packages, and asks how to pin versions. Native ESM may be used for m-os modules and CommonJS for third-party modules; do not conflate package manager with module syntax.
- Avoid hardlink-based runtime projections of individual files: addition/removal requires directory synchronization, which is not desired. Investigate directory-symlink or direct-resolution alternatives. This supersedes preference for hardlinks as a potential primary implementation; no final replacement architecture approved.
- Keep approved state runtime view concept and existing launcher as appropriate, but the view may be only a logical name-to-version index instead of materialized application tree. Preserve existing context-based selection and no package duplication. Keep npm dependency management separate from pkg-catalog; global storage topology, npm manager and resolution mechanism remain proposals.

## Investigation — checkpoint 14
- Official Node.js package-manager tips explicitly describe centralized versioned packages with node_modules symlinks from each concrete package to its dependencies. Fixed install-time dependency graph avoids realpath problem, no flags; cannot vary same package's transitive pin by context without distinct graph/indirection. Actual local Node 22.16.0 CJS and ESM test passed fixed graph.
- npm global prefix is not automatically ESM/CommonJS universal search root; NODE_PATH CJS only. A single flat mutable global name index cannot represent two versions of the same name simultaneously. Propose centralized storage and context-specific directory-symlink indexes (no per-file sync, no duplicate payloads).
- Actual isolated Node 22.16.0 test: single physical app and lib-a, two lib-b versions, shared thirdparty fixture, separate state node_modules indexes of directory symlinks; both --preserve-symlinks and --preserve-symlinks-main: ESM app with transitive ESM dependency and createRequire of thirdparty, and CJS app with transitive CJS dependency, passed for both contexts (a:lib-b-v1/v2 thirdparty). Added/removed file immediately visible/absent through symlink. No NODE_PATH.
- Alternative official module.registerHooks API introduced Node 22.15: small resolve-only adapter for selected names anchored at context node_modules. No custom load/format implementation; ESM nextResolve uses anchor parentURL; CJS prototype uses createRequire(anchor).resolve, delegates path to nextResolve with guarded recursion. First CJS attempts failed due to parentURL-only approach and conditions Set vs Array; corrected version passed all four context/ESM/CJS combinations without preservation flags or NODE_PATH, running app from original physical package path. Fixtures, not full npm graph; exports/subpaths, fallback boundaries, native addons, custom conditions and Electron integration need validation. Electron not available for real test. No production code changes.
- Browser can use same selected names through HTTP/protocol URLs and import map, directory symlinks or server-side mapping; no Node hook in browser. Third-party dependencies should use an existing npm-compatible manager with independent lockfile/pinning; consider pnpm shared store, not mandatory, not catalog entries. pnpm internal hardlinks/reflinks for immutable third-party payloads differ from synchronizing local source directories; validate graph semantics, avoid flattening incompatible transitive versions. Existing m-os pkg-repository-nodejs adapter only discovers Node runtime distributions, not npm packages.
- Official sources: https://nodejs.org/api/modules.html#package-manager-tips ; https://nodejs.org/download/release/v22.15.0/docs/api/module.html ; https://nodejs.org/download/release/v22.16.0/docs/api/esm.html ; https://docs.npmjs.com/cli/configuring-npm/folders/ ; https://www.electronjs.org/docs/latest/api/environment-variables/ ; https://pnpm.io/symlinked-node-modules-structure . Next settle native symlink graph versus resolve-only hook and confirm Electron, separate third-party lock graph, context lifecycle; full contract approval before implementation.

## Checkpoint 15 — preferred context symlink design (conditional)
Operator favors symlinks per context and requests concrete resulting architecture. Prefer directory symlinks and native Node flags, not hardlink projections or custom hooks. This is a preferred candidate, not final authorization for product code; Electron compatibility and third-party graph are still gates.
- pkg remains central versioned physical store; link/lib/js exports logical names. context selects versions and publishes JS_PATH; no NODE_PATH in proposed design. Runtime index in state contains real node_modules directory with directory symlinks to selected library exports. App directory symlink must also be under view (e.g. runtime/app or runtime/apps/<app-id>) so node_modules is ancestor. Launcher passes --preserve-symlinks and --preserve-symlinks-main for Node. Do not equate CWD with module origin.
- Reuse view by effective selection fingerprint (including third-party graph when relevant), avoid changing target of links in use; app identity/version distinct where needed. Exact state/cache naming, lifetime and declaration remain proposals. No runtime integrity enforcement. No source file sync; additions/removals visible via directory links, but already-loaded modules still cached.
- mk uses same preparation after build/context selection; local directory exports replace selected installed library by explicit local override. Browser uses public web/js projection or URL mapping, not Node flags; explicit public assets, import maps for bare ESM names.
- npm packages remain separate and version-locked; shared physical store desired; one flat index cannot encode conflicting versions of same name inside one process. Do not assume pnpm isolated graph works with preserve flags; native third-party graph and Electron must be tested before choosing product integration. Electron generic executable with external JS app is candidate, not proven; packaged apps restrict NODE_OPTIONS, may ignore flags. Windows symlink creation authority to verify.

## Actual isolated verification at checkpoint 15
Container node v22.16.0, temporary dirs, physical app with ESM/CJS entrypoints, lib-a with import/require conditional exports and transitive lib-b, two physical lib-b versions, shared third fixture CJS. Context A/B real node_modules with directory symlinks, app directory symlink. NODE_PATH/NODE_OPTIONS/NODE_PRESERVE_SYMLINKS unset. Both contexts and both entry formats passed with both flags (a:b1 third / a:b2 third); default and either flag alone failed. Created and removed file in physical lib-a, visible through context link immediately. Electron binary absent; not tested. No production code changes. References: https://nodejs.org/download/release/v22.18.0/docs/api/cli.html ; https://www.electronjs.org/docs/latest/api/environment-variables/ ; https://pnpm.io/faq .

## Checkpoint 16 — prefer investigating NODE_PATH with directory symlinks
Operator proposes symlinks plus NODE_PATH, no special Node/Electron preservation flags, investigate whether Electron requires paths ending in node_modules before final implementation decision. This supersedes previous preference to eliminate NODE_PATH if feasible and to use preservation flags; candidate only, not implementation authorization. Keep m-os package selection/version pinning, centralized physical store, runtime state view if required and browser URL projection. No hardlink file synchronization or custom loader proposed.

## Verified evidence — checkpoint 16
Official Node v22.16.0 ESM docs explicitly exclude NODE_PATH from import specifier resolution. Electron ESM tutorial says main uses Node's ESM loader, renderer Chromium, sandboxed preload limited. CommonJS docs say NODE_PATH searches additional directories after normal local node_modules lookup; platform separator colon Unix, semicolon Windows. Electron issue #1971 (2015) corroborates NODE_PATH use historically, not contemporary suffix or executable validation. No evidence of mandatory node_modules suffix found for Electron; Electron binary absent in current environment.
Actual local Node v22.16.0 test with physical app, CJS a requiring b, two b versions, two context views using symlink dirs named node_modules and js respectively. NODE_OPTIONS unset, no flags. Both context require chains pass respective v1/v2. ESM bare import of CJS a fails ERR_MODULE_NOT_FOUND in both. createRequire from ESM succeeds; require of simple synchronous ESM succeeds; require of ESM containing bare transitive import fails. Dynamic import of explicit resolved file URL succeeds for simple ESM. Separate actual test exports-only CJS module found in arbitrary NODE_PATH root; local node_modules shadows it. Separate actual test with exact proposed m-os link/lib/js descriptor symlinks in distinct installed package roots: NODE_PATH=JS_PATH (two colon-separated roots), same app and a, pin b v1/v2, both pass without state node_modules or app projection.
Implications: simplest CJS runtime candidate directly use NODE_PATH=JS_PATH, or state/node_modules index if Electron needs it. Can retain source ESM via build-to-CJS, but jsc actual format/export compatibility must be confirmed; require(ESM) is version-limited and not general fix. ESM bare imports remain unresolved without other mechanism. Pinning via NODE_PATH not exclusive: normal local node_modules takes precedence; ensure managed names not shadowed. Browser remains web URLs/import maps, no NODE_PATH. Next validate actual Electron main under normal invocation (not ELECTRON_RUN_AS_NODE) with same cases including directory names, pinning and mixed modules; assess current jsc output and required native ESM contract. No product modifications.
Sources: https://nodejs.org/download/release/v22.16.0/docs/api/esm.html ; https://nodejs.org/api/modules.html ; https://www.electronjs.org/docs/latest/tutorial/esm ; https://github.com/electron/electron/issues/1971 .
