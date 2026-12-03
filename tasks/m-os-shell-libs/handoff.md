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
    source_checkpoint: 9
    relation: "operator defines next redesign objective; prior loader inspection at checkpoint 8"
source:
  authority: "Operator stated next step is redesign of shell library loading, including native dot, broad context review, m loader functions, filesystem and stream injection"
  revision: "2026-12-03 / checkpoint 9"
---

# Handoff — shell library loading & context

Checkpoint 9, specification, EV-0001. [State](task-state.md), [draft specification](task-specification.md), [log](task-log.md). Starting source m-os/main d7c392109467921a7153ddfedfada4094f541255.

Next authorized step: on resumption, inventory current dot behavior, m loaders and callers, context contracts and implementation, pkg projections, prior m-core and stream generator, and coordination with the JS task. Distinguish physical resolution from receiver execution; present compact current-state diagrams and consequential scope/design alternatives for operator review. No substantive code modifications without approval. No need to repeat the bootstrap implementation. Existing bootstrap verification remains separate. No hard dependency edges added.
