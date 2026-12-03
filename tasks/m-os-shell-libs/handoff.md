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
    source_checkpoint: 11
    relation: "operator requests verification of dot alias portability"
source:
  authority: "Operator stated next step is redesign of shell library loading, including native dot, broad context review, m loader functions, filesystem and stream injection"
  revision: "2026-12-03 / checkpoint 11"
---

# Handoff — shell library loading & context

Checkpoint 11, specification, EV-0003. [State](task-state.md), [draft specification](task-specification.md), [log](task-log.md). Starting source m-os/main d7c392109467921a7153ddfedfada4094f541255.

Next authorized step: inventory actual dot and m loader callers, context contracts and pkg projections; evaluate explicit common loader versus optional dot adapter, test alias semantic limits and existing parser feasibility before proposing a final design. Parser research and local alias probe are recorded in EV-0002; EV-0003 establishes non-portability of dot alias and repeat tests. Do not treat successful alias interception as POSIX guarantee. Distinguish physical resolution from receiver execution; present compact current-state diagrams and consequential scope/design alternatives for operator review. No substantive code modifications without approval. No need to repeat the bootstrap implementation. Existing bootstrap verification remains separate. No hard dependency edges added.
