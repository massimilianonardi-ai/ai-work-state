---
id: "task:m-os-bootstrap"
status: verifying
scope: "m-os / bootstrap, runtime and transport-neutral stream injection"
subject: "m-os bootstrap & runtime"
phase: verification
workflow_refs:
  - behavior/task-records.md
  - workflows/develop.md
  - workflows/progressive-levels.md
state_refs:
  - chat_id: "2026-12-03_14-57_9cdae801-12a4-40eb-bcb6-e955260937aa"
    branch_id: 0
    source_checkpoint: 2
    relation: "operator approval D01-D06 and authorized implementation, local verification and main publication"
  - chat_id: "2026-12-02_09-21_388015d0-893b-4276-9cfc-5eb2ea1be3fb"
    branch_id: 0
    source_checkpoint: 54
    relation: "previous local physical-bootstrap smoke validation"
source:
  authority: "Operator approved all six decisions and explicitly authorized proceeding in this conversation"
  revision: "2026-12-03 / checkpoint 2"
parent: null
depends_on: []
active_plan: plans/plan-002.yaml
---

# Task state — m-os bootstrap & runtime

Objective: complete four-mode bootstrap. Stream restored and published; local characteristic tests pass; verification remains open for operator's full installation and platform CI.

## Established direction
Executable m only; runtime/environment split; shell-specific startup hooks; no m_LOAD_MODE; native exec preserved; standard prologue unchanged. D01 non-exported readonly m_RUNTIME_LIB=/dev/null in fresh receiving shell, standard prologue unchanged; D02 memory loadsyslib REF and legacy loadlib sys/sh/REF alias only; D03 embed actual m.runtime.lib.sh, no physical core/context/environment, lang fallback without filesystem paths; D04 explicit eager ordered libraries, repeated loads, no discovery; D05 named and one-shot commands in subshell, stdin appended as shell code not runtime input, preserve final status or $?; D06 prevalidate references, names, duplicates, readability, stage and sh -n on sender before emission; no receiver temporary files; trusted source, not a sandbox.

## Verified status
m-os/main published and read back at c65fcc49201c05b47b3e798f61a887bd651bda4f; seven files verified. Actual locally tested generator, shared runtime, and both test scripts matched published blob hashes. Physical fixture bootstrap files m, environment, runtime-loader, shell command and both shell hooks hash-verified against original remote sources; no core in fixture. Stream test succeeded on Linux sh/dash/bash/BusyBox ash receivers, repeated with sh/Bash/ash senders. Actual sender source files deleted before receiver; clean env, explicit library, dependency, one-shot status 7, repeated command, continuation, unknown refs, invalid names/duplicate/source/syntax, logs, nonexported runtime, no root, quoted empty/spaces/apostrophe/metacharacters. Physical fixture passed nested native exec status42 via symlink, repeated dot load, physical-to-stream, language lookup and interactive sh/dash/bash/ash startup. Full core/context installed regression and macOS/Windows not rerun; workflow query found no run at check. No rsudo change or transport test. Container cannot resolve GitHub directly; actual source reconstruction checked by Git blob hashes.

Baseline pre-stream f7872eacd3448993e1d4beec8220329e8c70c68a contains prior locale and inherited core-marker corrections. Operator's previous full local Bash/sh/dash physical smoke tests passed on corrected working tree; exact tested SHA unknown. No unrelated changes. Related tasks context JS libs and rsudo deploy are downstream consumers, not modified or new dependency edges.

Latest event EV-0007. [Specification](task-specification.md), [approved baseline v002](baseline-v002.md), [plan](plans/plan-002.yaml), [handoff](handoff.md).
