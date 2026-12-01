---
id: "task:m-os-context-js-libs"
status: refining
scope: "m-os / JavaScript library resolution and package integration"
subject: "m-os context js libs"
parent: null
depends_on: []
active_plan: plans/plan-002.yaml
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

# Task state — m-os context js libs

Independent root prerequisite of task:textedit-app-service. Baseline [v009](baseline-v009.md); latest EV-0010; [specification](task-specification.md); [plan-002](plans/plan-002.yaml).

## Objective and approved current direction
General native JS resolution for source and installed applications, Node, Electron and browser.
- Central versioned package store, pkg v2 directory exports link/lib/js, context-managed JS_PATH.
- Native node_modules in state runtime views, directory symlinks for app and libraries, both preserve-symlinks flags scoped to relevant processes. Shared builder called by mk and launcher. No managed NODE_PATH, hardlink file projections or custom loader.
- Package immutability belongs to pkg-catalog; no runtime integrity checks or permission changes. Browser uses public URL assets; npm remains a separate locked dependency graph with shared-store objective.
- Preserve existing interfaces unless narrowly justified; no source changes between development and installed usage. TextEdit is first acceptance consumer; remains dependent on this task.

## Verified progress
- Earlier Node 22.16.0 isolated two-context CJS/ESM symlink probes passed. Actual Node 26.13.1 NODE_PATH CJS passed but Electron 45.5.0 (embedded Node 24.22.3) ignored it. Native bare ESM imports did not resolve via NODE_PATH. Exact globalPaths.push test failed both target runtimes.
- Actual Electron external app directory symlink + real sibling node_modules + both flags: CJS and ESM imports resolved transitive b-v1/b-v2 in distinct contexts, lexical main entry retained. No packaged executable, ESM-only Electron main, renderer, full npm graph or platform-wide acceptance yet.
- Preexisting context envelope ordering defect fixed in m-os d923420a7dc2d2642f2b85304a5f1128abedc4c8; user smoke tests for Node/Electron launcher passed; full regression not evidenced.

Detailed architecture proposal published in [m-os docs/js-runtime](https://github.com/massimilianonardi-ai/m-os/tree/7a0c9de351bb9f1bb72850445c62890608db736a/docs/js-runtime) (documentation-only commit, exact readback verified). Core feasibility established. Current phase architecture: present proposed interfaces and receive approval for new material contract choices before product code. TextEdit acceptance still blocked by missing infrastructure; no JS runtime implementation yet.
