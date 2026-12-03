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

# Task state — m-os shell library loading & context

## Current objective
Redesign the shell library resolution/loading system as a whole, considering native POSIX dot, broad review of context, m-specific library functions, and both physical and stream execution.

## Confirmed scope and constraints
User requests the full combination of mechanisms and environments be considered, not piecemeal loader fixes. Preserve real progressive streaming: no temporary staging or complete-stream buffering; reuse tested code unless a concrete justified redesign is approved. No current authorization for product code changes. Review context broadly enough to understand its role, including package/version selection, environment, visibility and dependencies; depth of unrelated context changes remains open.

## Actual status
Verified starting point: m-os/main d7c392109467921a7153ddfedfada4094f541255, inspected at checkpoint 8. sys/lib/m.environment.lib.sh defines physical loadlib using m_LIB_DIR and loadsyslib using m_SYS_LIB_DIR; core sets m_LIB_DIR=$m_ROOT/lib, environment sets m_SYS_LIB_DIR=$m_ROOT/sys/lib. context.lib.sh publishes selected shell package library views (v1 lib/sh, v2 link/lib/sh) in PATH and Java views in CLASSPATH; it validates collisions and package views. Stream generator defines memory loadsyslib dispatch with legacy loadlib sys/sh/ alias, explicit ordered sources, no full-stream staging. Some manuals still document old paths. Native dot can resolve files, not arbitrary memory functions. Related task:m-os-bootstrap remains verifying; task:m-os-context-js-libs has its own approved direction and open architecture; task:rsudo-deploy is a potential consumer. No changes to their dependencies or approvals.

Current phase specification; inventory and design criteria still to be developed. No chosen public API, context model, or migration. New independent root chosen for trackability; relationship to bootstrap and JS work is contextual, not a hard prerequisite edge. Research compared managed loaders, native dot, AST transformation and parse-time alias interception; no architecture selected. POSIX does not guarantee period as an alias name; successful interception on tested shells is an extension, not a portable runtime contract. Latest EV-0003. [Draft specification](task-specification.md), [handoff](handoff.md).
