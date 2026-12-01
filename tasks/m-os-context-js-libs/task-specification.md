---
id: "task:m-os-context-js-libs"
status: refining
scope: "m-os / JavaScript library resolution and package integration"
subject: "m-os context js libs"
phase: architecture
workflow_refs:
  - behavior/task-records.md
  - workflows/develop.md
  - workflows/progressive-levels.md
state_refs:
  - chat_id: "2026-11-24_14-16_2d25a3ce-52bf-4652-9cae-15df88a54824"
    branch_id: 0
    source_checkpoint: 31
    relation: "operator approval of native symlink resolution direction and continuation"
source:
  authority: "Operator approval of recommended direction; detailed interface proposal prepared by assistant"
  revision: "2026-12-01T14:34:42+01:00 / checkpoint 31"
---

# Task specification — m-os context js libs

Approved direction in [baseline-v009](baseline-v009.md). Canonical detailed product proposal [docs/js-runtime](https://github.com/massimilianonardi-ai/m-os/tree/7a0c9de351bb9f1bb72850445c62890608db736a/docs/js-runtime), at exact verified m-os commit 7a0c9de351bb9f1bb72850445c62890608db736a. Product docs distinguish approved requirements and proposed interface contracts.

## Objective
Select versioned JS libraries from local builds or installed package store; same application imports/assets for Node.js, Electron and browser. Avoid duplicate payloads and private loader mechanisms.

## Acceptance
| ID | Use case |
| --- | --- |
| UC-01 | mk builds dependencies and selects local artifacts without publishing |
| UC-02 | installed JS-only library and opted-in app launch without source tree |
| UC-03 | actual native CJS/ESM and transitive resolution in Node/Electron, two pins |
| UC-04 | explicit public browser URL assets and safe renderer delivery |
| UC-05 | context isolation, live local edits, fail-closed collisions, separate npm graph |
| UC-06 | no regressions to existing sh/java/pkg/context/launcher/mk/JSC |

## Boundaries
- Central versioned package store, pkg v2 directory exports link/lib/js, context-managed JS_PATH.
- Native node_modules in state runtime views, directory symlinks for app and libraries, both preserve-symlinks flags scoped to relevant processes. Shared builder called by mk and launcher. No managed NODE_PATH, hardlink file projections or custom loader.
- Package immutability belongs to pkg-catalog; no runtime integrity checks or permission changes. Browser uses public URL assets; npm remains a separate locked dependency graph with shared-store objective.
- Preserve existing interfaces unless narrowly justified; no source changes between development and installed usage. TextEdit is first acceptance consumer; remains dependent on this task.

## Contract proposal awaiting review
- Reuse typed directory descriptor materialization; maintain v1/v2 envelope readers, managed JS_PATH prefix and host lifecycle.
- Explicit installed opt-in range/js-app/<command>; existing executable target receives logical view paths; no changed generic launcher semantics.
- mk optional process action jsRuntime app/entry/local export map; build/context first; shared view bridge, preserve existing process actions.
- Versioned reusable cache keyed by app + mapping, no live retarget; public browser/ projection under web/js and host URL /js/<name>/<asset>. npm separate lockfile graph, candidate shared-store manager validated before adoption.

## Evidence and limits
- Earlier Node 22.16.0 isolated two-context CJS/ESM symlink probes passed. Actual Node 26.13.1 NODE_PATH CJS passed but Electron 45.5.0 (embedded Node 24.22.3) ignored it. Native bare ESM imports did not resolve via NODE_PATH. Exact globalPaths.push test failed both target runtimes.
- Actual Electron external app directory symlink + real sibling node_modules + both flags: CJS and ESM imports resolved transitive b-v1/b-v2 in distinct contexts, lexical main entry retained. No packaged executable, ESM-only Electron main, renderer, full npm graph or platform-wide acceptance yet.
- Preexisting context envelope ordering defect fixed in m-os d923420a7dc2d2642f2b85304a5f1128abedc4c8; user smoke tests for Node/Electron launcher passed; full regression not evidenced.

Tests/flows/code design/plan in linked product documents, not yet implemented. Older baseline-v008 contains detailed exploration and prior candidates. Next approve material interface choices and implement ordered plan-002.
