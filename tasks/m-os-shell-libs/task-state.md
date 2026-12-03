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

# Task state — m-os shell library loading & context

## Current objective
Redesign context from first principles and unify shell library loading for owned m-os/package scripts, on filesystem and in stream injection. Preserve native dot outside managed loading and defer full arbitrary native-dot streaming support.

## Accepted direction and constraints
[Decision register](decisions.md) D-01–D-06 is the concise detailed reference: single loadlib wrapper/dispatch, ground-up context redesign, explicit stream source/version binding at preparer's responsibility even when script context differs, no parser required, progressive emission without staging or whole-stream buffering, separate script-context effects from stream loader behavior. No detailed API, context policy, dynamic injection or product implementation approved.

## Actual status
Specification/refinement. Source inventory at m-os/main d7c392109467921a7153ddfedfada4094f541255: 72 loadsyslib in 31 files, 47 dot, no ordinary loadlib; tests/workflows and caveats in [census](loader-census-d7c39210.md). Alias research and prior shell tests recorded; parser execution not tested. No product code changes. Current design discussions consolidated at cp17 in [dossier index](README.md), with [context/loadlib](context-loadlib.md), [stream mechanisms](stream-injection.md), [native dot research](native-dot-research.md), [migration and verification](migration-verification.md). Proposals remain proposals.

## Open decisions and next step
Define context's objectives, resources, state, operations and interfaces from first principles; bootstrap ordering; naming and resolution; policy for context calls within injected scripts; static binding contract and migration. Optional dynamic preconfigured and on-demand modes are research, not baseline requirements. Present material choices for approval before implementation.

Related task:m-os-bootstrap remains separate (verifying), task:m-os-context-js-libs retains its own approved direction and open architecture, task:rsudo-deploy potential consumer. No changes to dependency edges or approvals. Latest EV-0009. [Specification](task-specification.md), [handoff](handoff.md), [log](task-log.md).
