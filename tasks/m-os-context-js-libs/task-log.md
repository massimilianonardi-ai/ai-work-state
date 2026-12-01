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

# Task log — m-os context js libs
### EV-0001 — Recovered discovery (checkpoints 14–15)
- Source: [migration snapshot](../../conversations/2026-11-23_13-03_dbc9f717-cee0-45bb-86e4-f9bfe8316ce4/snapshots/0014-textedit-source-migration.md); prior resolution discussion.
- Observed pkg typed-export limitations; native runtime mechanisms differ. Candidate JS export/projection documented but not implemented or approved.
- Effect: general architecture decision needed before changing system tooling.
### EV-0002 — 2026-11-24T13:15:53+01:00 — Register independent prerequisite
- Source: operator current registration request; assistant delegated choice.
- Decision: independent root task, no dependencies identified; task:textedit-app-service depends on it. Separate infrastructure ownership.
- Effect: refinement may proceed; no new substantive system code changes authorized.

### EV-0003 — 2026-11-24 — Partial contract approval and runtime investigation
- Source: current conversation checkpoint 2.
- Approved link/lib/js and NODE_PATH = JS_PATH. Browser and node_modules integration investigated; proposals remain unapproved.
- Inspected pkg/context code and ran isolated Node 22.16.0 resolution probes. No source edits; STEP-01 remains in progress.

### EV-0004 — 2026-11-24 — Prefer native node_modules
- Operator conditional preference: eliminate NODE_PATH if node_modules is feasible.
- Verified isolated ESM transitive dependency behavior: default symlink projection fails; preserve-symlinks or per-package dependency links succeed. Existing mk context and dependency interfaces inspected. No source changes.

### EV-0005 — 2026-11-24T15:55:45+01:00 — Approve state runtime view
- Source: operator checkpoint 8; approved state view through existing launcher, hard links as serious fallback if symlinks incompatible.
- Local Node ESM transitive hardlink and symlink probes executed; hardlinks passed without flags. Electron not available. No product changes.

### EV-0006 — 2026-12-01T08:52:16+01:00 — Clarify immutability responsibility
- Operator: trust pkg-catalog immutability contract; keep package file permissions and do not enforce immutability at runtime; mutable view directory acceptable.
- Runtime link creation feasibility still to verify; no product changes.

### EV-0007 — 2026-12-01T11:32:45+01:00 — Seek alternative to hardlink projections
- Operator wants shared package storage, version pinning, separate m-os and npm ecosystems; avoids per-file hardlinks because source directory additions/removals would require synchronization.
- Tested fixed symlink graph and context-specific symlink indexes with Node flags or official resolve hooks, both CJS and ESM, two pins. Electron/real third-party graph not yet tested. No product implementation.

### EV-0008 — 2026-12-01T11:45:44+01:00 — Prefer context symlinks
- Operator favors per-context directory symlinks. Concrete state view and launcher contract proposed, actual CJS/ESM multi-context probe passed with both flags. Electron and real third-party graph remain unverified. No implementation approval.

### EV-0009 — 2026-12-01T12:05:27+01:00 — Investigate NODE_PATH with symlinks
- Operator proposes NODE_PATH without runtime flags and asks to verify Electron suffix constraint. Actual Node tests pass CJS pinning via both state index and direct JS_PATH, fail native ESM bare imports. Electron unavailable, suffix unverified. No implementation approval.

### EV-0010 — 2026-12-01T14:34:42+01:00 — Approve native symlink direction and consolidate architecture
- Source: operator checkpoint 31, agreed to proceed as recommended. Supersedes NODE_PATH preference in baseline v008.
- Actual target Node/Electron probes establish NODE_PATH and globalPaths limits; Electron context view works with both flags for CJS/ESM imports and transitive v1/v2 pinning. Context-envelope prerequisite defect fixed and launch smoke verified.
- Published product proposal in m-os 7a0c9de351bb9f1bb72850445c62890608db736a: docs/js-runtime seven documents, all exact readback verified. No executable changes; new concrete interfaces remain proposed. Revised baseline v009, plan-002 and architecture phase.
