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
---

# Handoff — m-os bootstrap & runtime
2026-12-03, checkpoint 2, phase verification, latest EV-0007. Approved [baseline v002](baseline-v002.md), [state](task-state.md), [specification](task-specification.md), [plan-002](plans/plan-002.yaml), [log](task-log.md). Prior chat gaps 1–54 remain in prior branch only.

m-os/main published and read back at c65fcc49201c05b47b3e798f61a887bd651bda4f; seven files verified. Actual locally tested generator, shared runtime, and both test scripts matched published blob hashes. Physical fixture bootstrap files m, environment, runtime-loader, shell command and both shell hooks hash-verified against original remote sources; no core in fixture. Stream test succeeded on Linux sh/dash/bash/BusyBox ash receivers, repeated with sh/Bash/ash senders. Actual sender source files deleted before receiver; clean env, explicit library, dependency, one-shot status 7, repeated command, continuation, unknown refs, invalid names/duplicate/source/syntax, logs, nonexported runtime, no root, quoted empty/spaces/apostrophe/metacharacters. Physical fixture passed nested native exec status42 via symlink, repeated dot load, physical-to-stream, language lookup and interactive sh/dash/bash/ash startup. Full core/context installed regression and macOS/Windows not rerun; workflow query found no run at check. No rsudo change or transport test. Container cannot resolve GitHub directly; actual source reconstruction checked by Git blob hashes.

Next authorized action: on operator's checkout after pull, execute sh .github/scripts/runtime-stream-test.sh and sh .github/scripts/runtime-physical-test.sh, then full core/context interactive smoke on Bash/sh/dash (same commands as last chat), native exec/nesting status and repeated source. Check CI workflow run if present. No rsudo integration until separately authorized; no unnecessary changes. User has approved architecture and implementation; do not ask for those again. Main source commit c65fcc49201c05b47b3e798f61a887bd651bda4f.
