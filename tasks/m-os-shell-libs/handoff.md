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
    source_checkpoint: 17
    relation: "operator requests consolidation of reflections and mechanisms in task documents"
source:
  authority: "Operator selects single loadlib and ground-up context redesign; identifies both stream effects; detailed architecture remains unapproved"
  revision: "2026-12-03 / checkpoint 17"
---

# Handoff — shell library loading & context

Checkpoint 17 · specification/refining · EV-0009. [Index of consolidated documents](README.md), [state](task-state.md), [specification](task-specification.md), [history](task-log.md). Pinned source: m-os/main d7c392109467921a7153ddfedfada4094f541255.

## Start here
Read [decisions](decisions.md), [context/loadlib](context-loadlib.md), [stream injection](stream-injection.md), then [census](loader-census-d7c39210.md) and [migration/verification](migration-verification.md). [Native dot research](native-dot-research.md) is deferred but preserved.

## Boundary
Single loadlib direction, ground-up context redesign and explicit static source/version binding are consolidated; full API/context policy is not approved. Stream injection remains progressive and independent of installed m-os in base mode; dynamic variants/on-demand optional, not dependencies. Existing context is reference evidence only. No product changes or new tests at cp17.

## Next authorized step
Define context from objectives and use cases, separate source selection, load execution and receiver host context effects; resolve naming, bootstrap, state/priority/collision and policy. Then present material architecture/migration synthesis for approval. Do not start implementation without approval. Coordinate JS/bootstrap/rsudo tasks without silently changing their state/dependencies.
