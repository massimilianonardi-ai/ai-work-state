---
id: "task:m-os-bootstrap"
status: refining
scope: "m-os / bootstrap, runtime and transport-neutral stream injection"
subject: "m-os bootstrap & runtime"
phase: architecture
workflow_refs:
  - behavior/task-records.md
  - workflows/develop.md
  - workflows/progressive-levels.md
state_refs:
  - chat_id: "2026-12-02_09-21_388015d0-893b-4276-9cfc-5eb2ea1be3fb"
    branch_id: 0
    source_checkpoint: 54
    relation: "local physical-bootstrap smoke validation and transition to stream design"
source:
  authority: "Operator's prior bootstrap decisions and explicit request to persist restart context at checkpoint 55"
  revision: "2026-12-03 / checkpoint 55"
---

# Handoff — m-os bootstrap & runtime
2026-12-03, new conversation 2026-12-03_14-57_9cdae801-12a4-40eb-bcb6-e955260937aa, checkpoint 1. Phase architecture; latest event EV-0006; [state](task-state.md), [specification](task-specification.md), [baseline v001](baseline-v001.md), [plan](plans/plan-001.yaml), [log](task-log.md). Prior conversation gaps 1–54 remain in its own branch record, not this new chat.

Remote m-os/main verified f7872eacd3448993e1d4beec8220329e8c70c68a, includes both final physical fixes; operator's local smoke tests passed previously, exact tested tree SHA unknown. No new execution tests. Historical generator and manual read at pinned m-core revision; R1 actual-source test inspected. Next authorized action: review pending proposal with operator; after approval and explicit implementation authorization, recheck baseline and implement local vertical slice per plan, then regression. Pending architecture proposal, not approved: keep historical loadlib_inject_stream API and explicit eager caller-order libraries, named and one-shot subshell commands, non-TTY stdin appended as source; no dependency discovery, transport, core/context or filesystem environment on receiver. Embed actual m.runtime.lib.sh first and define memory loaders, with canonical loadsyslib REF and legacy loadlib sys/sh/REF alias for same registered system refs; other loadlib refs fail unless separately designed, no filesystem fallback. --library REF FILE retains system-ref semantics for explicit external sources. Stream readiness function checks current interpreter, no physical identity, non-exported readonly m_RUNTIME_LIB=/dev/null after removing inherited binding, no m_ROOT/PATH manipulation; native child exec cannot inherit functions. Make lang fallback safe without locale dirs (domain.id), preserve runtime log behavior; no duplicate runtime code. Prevalidate selectors, paths, duplicates and reserved runtime names, syntax-check complete staged source on sender before emitting; no receiver temp files; source trusted, not sandbox. Preserve one-shot status when last or observable by appended code; stdin continuation not runtime input. Test clean env with source fixtures deleted; quoting, dependencies, repeat, missing and invalid refs, exit status, no leaked receiver state, physical regressions. Operator approval pending for these contract choices; no code changes. Historical R1 test inspected, uses explicit base/array/map/term/menu/menu-command and clean env; current code search returned no matches, not a complete caller audit.
