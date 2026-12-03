---
id: "task:m-os-bootstrap"
status: completed
scope: "m-os / bootstrap, runtime and transport-neutral stream injection"
subject: "m-os bootstrap & runtime"
phase: complete
workflow_refs:
  - behavior/task-records.md
  - workflows/develop.md
  - workflows/progressive-levels.md
state_refs:
  - chat_id: "2026-12-03_14-57_9cdae801-12a4-40eb-bcb6-e955260937aa"
    branch_id: 0
    source_checkpoint: 3
    relation: "operator approval, implementation and successful operator checkout acceptance"
  - chat_id: "2026-12-02_09-21_388015d0-893b-4276-9cfc-5eb2ea1be3fb"
    branch_id: 0
    source_checkpoint: 54
    relation: "previous local physical-bootstrap smoke validation"
source:
  authority: "Operator approved all six decisions and explicitly authorized proceeding in this conversation"
  revision: "2026-12-03 / checkpoint 3"
parent: null
depends_on: []
active_plan: plans/plan-003.yaml
---

# Task state — m-os bootstrap & runtime

Objective: complete four-mode bootstrap. Stream restored, published and validated in the operator's Linux checkout; scoped milestone complete.

## Established direction
Executable m only; runtime/environment split; shell-specific startup hooks; no m_LOAD_MODE; native exec preserved; standard prologue unchanged. D01 non-exported readonly m_RUNTIME_LIB=/dev/null in fresh receiving shell, standard prologue unchanged; D02 memory loadsyslib REF and legacy loadlib sys/sh/REF alias only; D03 embed actual m.runtime.lib.sh, no physical core/context/environment, lang fallback without filesystem paths; D04 explicit eager ordered libraries, repeated loads, no discovery; D05 named and one-shot commands in subshell, stdin appended as shell code not runtime input, preserve final status or $?; D06 prevalidate references, names, duplicates, readability, stage and sh -n on sender before emission; no receiver temporary files; trusted source, not a sandbox.

## Verified status
m-os/main published and read back at c65fcc49201c05b47b3e798f61a887bd651bda4f; seven files verified. Actual locally tested generator, shared runtime, and both test scripts matched published blob hashes. Physical fixture bootstrap files m, environment, runtime-loader, shell command and both shell hooks hash-verified against original remote sources; no core in fixture. Stream test succeeded on Linux sh/dash/bash/BusyBox ash receivers, repeated with sh/Bash/ash senders. Actual sender source files deleted before receiver; clean env, explicit library, dependency, one-shot status 7, repeated command, continuation, unknown refs, invalid names/duplicate/source/syntax, logs, nonexported runtime, no root, quoted empty/spaces/apostrophe/metacharacters. Physical fixture passed nested native exec status42 via symlink, repeated dot load, physical-to-stream, language lookup and interactive sh/dash/bash/ash startup. At checkpoint 2 the operator checkout regression was still pending; see checkpoint 3 evidence below. No rsudo change or transport test. Container cannot resolve GitHub directly; actual source reconstruction checked by Git blob hashes.

Baseline pre-stream f7872eacd3448993e1d4beec8220329e8c70c68a contains prior locale and inherited core-marker corrections. Operator's previous full local Bash/sh/dash physical smoke tests passed on corrected working tree; exact tested SHA unknown. No unrelated changes. Related tasks context JS libs and rsudo deploy are downstream consumers, not modified or new dependency edges.

## Operator acceptance — checkpoint 3
Operator supplied terminal output 2026-12-03, current chat checkpoint 3: git pull fast-forward f7872eac..c65fcc49, local HEAD c65fcc49, matching independently verified remote main c65fcc49201c05b47b3e798f61a887bd651bda4f. Published runtime-stream-test.sh reports PASS sh/dash/bash; runtime-physical-test.sh reports PASS shell sh/dash/bash and physical exec/lib/lang and exec-to-stream. Manual clean-env stream emits 'hello world' ''; actual sys/bin/log one-shot emits [info] [stream.test] stream.test. Full checkout interactive smoke with quote, context, repeated source, context invocation and loading generator reports OK/status=0 on bash/sh/dash. The operator ran the full agreed verification set; characteristic acceptance is met for Linux. No exhaustive package/core test suite or new ash test on operator host; macOS/Windows not verified, push workflow query returned no runs for tested commit. Real SSH/sudo and rsudo integration excluded. No product files modified on this turn.

Latest event EV-0008. [Specification](task-specification.md), [approved baseline v002](baseline-v002.md), [plan](plans/plan-003.yaml), [handoff](handoff.md).
