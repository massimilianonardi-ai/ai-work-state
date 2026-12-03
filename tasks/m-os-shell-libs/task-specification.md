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

# Task specification — shell library loading & context

Status: draft; no implementation authorization.

## Confirmed objective
Design a coherent shell library resolution/loading system across filesystem and real-time stream injection. Consider native POSIX dot, context (substantial review), and m-specific loaders together. Preserve previous streaming constraints and avoid unnecessary reimplementation.

## Starting evidence
Verified starting point: m-os/main d7c392109467921a7153ddfedfada4094f541255, inspected at checkpoint 8. sys/lib/m.environment.lib.sh defines physical loadlib using m_LIB_DIR and loadsyslib using m_SYS_LIB_DIR; core sets m_LIB_DIR=$m_ROOT/lib, environment sets m_SYS_LIB_DIR=$m_ROOT/sys/lib. context.lib.sh publishes selected shell package library views (v1 lib/sh, v2 link/lib/sh) in PATH and Java views in CLASSPATH; it validates collisions and package views. Stream generator defines memory loadsyslib dispatch with legacy loadlib sys/sh/ alias, explicit ordered sources, no full-stream staging. Some manuals still document old paths. Native dot can resolve files, not arbitrary memory functions. Related task:m-os-bootstrap remains verifying; task:m-os-context-js-libs has its own approved direction and open architecture; task:rsudo-deploy is a potential consumer. No changes to their dependencies or approvals.

## Proposed investigation and acceptance scenarios (not yet approved)
| ID | Scenario | Candidate observable check |
| --- | --- | --- |
| UC-01 | Physical system and package/application libraries | Identify selected source/version and load via proposed native or m interface |
| UC-02 | Different contexts | Same logical library reference resolves as specified under distinct selected contexts; no accidental leakage |
| UC-03 | Stream without installed m-os | Explicitly selected sources execute in fresh receiver, with consistent logical identity where feasible; command executes before producer EOF |
| UC-04 | Dependency, repetition, collision and missing source | Observable documented order, repeat behavior, errors and collision policy in both modes |
| UC-05 | Existing bootstrap and consumer compatibility | Exercise exec/lib/shell/stream and representative package consumers; migration behavior documented |

## Open architecture decisions
- Distinguish resolution from execution; determine whether m loaders remain, change or disappear, and where native dot is appropriate. Native dot cannot directly call a memory-resident library function; no assumption of identical implementation.
- Determine logical identity, namespace, version selection, dependency resolution, priority, repeat semantics and collision handling.
- Review context responsibilities and interactions with pkg, state, PATH and existing Java/JS direction. No assumption that current context contract must be retained or discarded; do not silently revise separately approved JS decisions.
- Determine how sender selects and resolves streams, receiver represents libraries and dependencies, and what context information (if any) is transmitted.
- Examine actual callers and legacy m-core implementation before proposing architecture, compatibility/migration and test plan.
- Clarify boundaries of broader context redesign and downstream rsudo integration; no implementation or migration until agreed.
