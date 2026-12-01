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

# Handoff — m-os context js libs

Latest EV-0010, [baseline-v009](baseline-v009.md), architecture/refining, [plan-002](plans/plan-002.yaml). Core native resolution approved: directory symlink app and libraries in state view, node_modules, both preserve flags, JS_PATH managed by context, shared mk/launcher preparation. No managed NODE_PATH or hardlink file projection. Actual target Electron pins CJS and ESM correctly; globalPaths mutation rejected. Previous m-os envelope-order fix validated by user smoke tests.

Seven detailed product proposal docs published and verified: [index](https://github.com/massimilianonardi-ai/m-os/tree/7a0c9de351bb9f1bb72850445c62890608db736a/docs/js-runtime). Read interfaces.md, architecture.md, flows.md, tests.md and execution-plan.md before coding; existing inspected m-os source d923420a, m-mk 9475f8a. Product docs-only commit 7a0c9de351bb9f1bb72850445c62890608db736a; no JS implementation yet. New material choices (installed opt-in descriptor, mk action member, cache/host-prefix policy, public browser convention) are proposed, not implicitly approved. Next authorized action: consolidate review with operator, then implement smallest installed Node vertical slice after contract approval, continue autonomously through plan within approved scope. No additional exploratory core probes. npm graph/platform/renderer and clean TextEdit acceptance pending.
