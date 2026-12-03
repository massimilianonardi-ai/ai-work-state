---
id: "task:m-os-shell-libs"
status: refining
scope: "m-os / shell library resolution, context, physical and stream loading"
subject: "m-os shell library loading & context"
phase: specification
parent: null
depends_on: []
active_plan: null
workflow_refs:
  - behavior/task-records.md
  - behavior/specification.md
  - workflows/develop.md
  - workflows/progressive-levels.md
state_refs:
  - chat_id: "2026-12-03_14-57_9cdae801-12a4-40eb-bcb6-e955260937aa"
    branch_id: 0
    source_checkpoint: 12
    relation: "operator selects single loadlib interface for main and defers native dot stream support"
source:
  authority: "Operator selects single loadlib wrapper/dispatch direction; detailed interface and migration remain unapproved"
  revision: "2026-12-03 / checkpoint 12"
---

# Handoff — shell library loading & context

Checkpoint 12, specification, EV-0004. [State](task-state.md), [draft specification](task-specification.md), [log](task-log.md). Starting source m-os/main d7c392109467921a7153ddfedfada4094f541255.

Operator selects pragmatic staged direction for main: one public shell library loading function loadlib, effectively a thin wrapper of native POSIX dot in physical execution and equivalent logical dispatch for embedded sources in stream execution. Adopt for owned m-os/package development to make stream compatibility readily available; defer complete direct native dot compatibility for arbitrary external scripts to future design. Dot aliases considered too fragile and not a foundation. No parser dependency in immediate approach. Preserve true progressive stream, no temporary staging/full-stream buffering and existing proven generator structure. Direction accepted; details still open: literal filename vs suffix-appending reference, explicit paths and PATH/context visibility, system/package namespace and collisions, positional arguments/return/error semantics of wrapper vs special builtin, migration/retirement of loadsyslib, bootstrap and other explicit filesystem dot exceptions, explicit stream manifest/resolution and library eligibility. A thin wrapper is not semantically identical to dot: function call introduces its own positional parameter scope and special-builtin error/assignment behavior differs; no promise arbitrary scripts become streamable without available compatible dependencies. Proposed next step inspect all actual callers and context/pkg projections, derive consistent naming/contract, migration and tests, then present concise consequential synthesis for approval. Future universal dot support stays research/deferred, no new task or dependency edge. No product source changes authorized or made this turn.

Next authorized step: inventory real m-os and package call sites, context/pkg path contracts, then propose single loadlib interface and migration/test plan. No dependent code changes before approval. Bootstrap verification and JS task remain separate; no hard dependency edges added.
