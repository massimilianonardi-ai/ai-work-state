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
    source_checkpoint: 6
    relation: "operator manual live-pipeline verification"
  - chat_id: "2026-12-02_09-21_388015d0-893b-4276-9cfc-5eb2ea1be3fb"
    branch_id: 0
    source_checkpoint: 54
    relation: "previous local physical-bootstrap smoke validation"
source:
  authority: "Prior D01–D05 approvals preserved; operator explicitly rejects full-stream staging and unnecessary rewriting at checkpoint 4"
  revision: "2026-12-03 / checkpoint 6"
parent: null
depends_on: []
active_plan: plans/plan-005.yaml
---

# Task state — m-os bootstrap & runtime

Objective: complete four-mode bootstrap with true progressive stream injection. Corrected generator published and local live/functional tests passed; operator checkout regression pending.

## Established direction
Executable m only; runtime/environment split; shell-specific startup hooks; no m_LOAD_MODE; native exec preserved; standard prologue unchanged. D01 non-exported readonly m_RUNTIME_LIB=/dev/null in fresh receiving shell, standard prologue unchanged; D02 memory loadsyslib REF and legacy loadlib sys/sh/REF alias only; D03 embed actual m.runtime.lib.sh, no physical core/context/environment, lang fallback without filesystem paths; D04 explicit eager ordered libraries, repeated loads, no discovery; D05 named and one-shot commands in subshell, stdin appended as shell code not runtime input, preserve final status or $?; D06 revised: no staging or whole-stream buffering, direct progressive stdout, preflight selectors/readability, no full-stream atomic syntax check; trusted source, not a sandbox.

## Verified status
m-os/main published and read back at c65fcc49201c05b47b3e798f61a887bd651bda4f; seven files verified. Actual locally tested generator, shared runtime, and both test scripts matched published blob hashes. Physical fixture bootstrap files m, environment, runtime-loader, shell command and both shell hooks hash-verified against original remote sources; no core in fixture. Stream test succeeded on Linux sh/dash/bash/BusyBox ash receivers, repeated with sh/Bash/ash senders. Actual sender source files deleted before receiver; clean env, explicit library, dependency, one-shot status 7, repeated command, continuation, unknown refs, invalid names/duplicate/source/syntax, logs, nonexported runtime, no root, quoted empty/spaces/apostrophe/metacharacters. Physical fixture passed nested native exec status42 via symlink, repeated dot load, physical-to-stream, language lookup and interactive sh/dash/bash/ash startup. At checkpoint 2 the operator checkout regression was still pending; see checkpoint 3 evidence below. No rsudo change or transport test. Container cannot resolve GitHub directly; actual source reconstruction checked by Git blob hashes.

Baseline pre-stream f7872eacd3448993e1d4beec8220329e8c70c68a contains prior locale and inherited core-marker corrections. Operator's previous full local Bash/sh/dash physical smoke tests passed on corrected working tree; exact tested SHA unknown. No unrelated changes. Related tasks context JS libs and rsudo deploy are downstream consumers, not modified or new dependency edges.

## Operator acceptance — checkpoint 3
Operator supplied terminal output 2026-12-03, current chat checkpoint 3: git pull fast-forward f7872eac..c65fcc49, local HEAD c65fcc49, matching independently verified remote main c65fcc49201c05b47b3e798f61a887bd651bda4f. Published runtime-stream-test.sh reports PASS sh/dash/bash; runtime-physical-test.sh reports PASS shell sh/dash/bash and physical exec/lib/lang and exec-to-stream. Manual clean-env stream emits 'hello world' ''; actual sys/bin/log one-shot emits [info] [stream.test] stream.test. Full checkout interactive smoke with quote, context, repeated source, context invocation and loading generator reports OK/status=0 on bash/sh/dash. The operator ran the full agreed verification set; characteristic acceptance is met for Linux. No exhaustive package/core test suite or new ash test on operator host; macOS/Windows not verified, push workflow query returned no runs for tested commit. Real SSH/sudo and rsudo integration excluded. No product files modified on this turn.

## Corrective requirement — checkpoint 4
Operator rejects unnecessary rewrite of proven m-core generator and temporary staging. Hard requirement: real progressive emission to stdout, receiver can execute complete statements before producer EOF; no temporary staging files or full-stream memory buffering. Prior D06 full-stream sh -n before emission is superseded; retain argument/reference/duplicate/readability preflight as appropriate, but later read/write/syntax failures can occur after earlier receiver effects, no atomicity guarantee. Preserve D01–D05 and the three physical bootstrap modes. Prefer minimal diff from pinned m-core source 9c8e36e45e3b405f763c770c7b6d4cfeac93dab1: original parser/control flow/names/quote logic, adapt sender system library directory, runtime preamble/readiness, memory loadsyslib plus legacy loadlib alias, necessary reserved names and empty wrappers. Avoid unrelated changes. Add live pipeline test with delayed stdin, observe one-shot command before producer EOF, retain existing functional/physical checks; replace obsolete syntax-error/no-output assertion with realistic streaming error semantics. No product changes yet; proposed corrective synthesis before implementation.

## Corrective implementation — checkpoint 5
Operator approved the corrective synthesis at checkpoint 5. Reconstructed pinned m-core source and verified original blob 9977e8dd370c9b4f00b9f31469eca8b6001680d0. Adapted original source directly (57 additions, 15 deletions versus original; 203 to 245 lines), preserving original parser/control flow/variable names/quote logic, with approved runtime preamble, path, loaders, reserved names, reference and empty wrapper changes. No temporary staging, full-stream buffering or sender full-stream syntax check. Generator and updated test blobs c91514936d9946c646ba78106a761f27ec76b4ad and fde66f8fc17ed69e6d82af8d795c9e37633c8fcc match local tested bytes. New test waits for STARTED before releasing continuation input, bounded 10-second failure path; only test fixture uses files. Passed live, functional and late syntax error tests for sh/dash/bash/BusyBox ash receivers; repeated stream test with sh/bash/ash senders. Independent Python pipe negative control with stdin held open: prior generator produced no STARTED before EOF within 2 seconds, corrected generator did; both completed after continuation. Physical minimal fixture regression passed sh/dash/bash/ash, nested native exec, lib/lang and exec-to-stream. Four product files published, exact main d7c392109467921a7153ddfedfada4094f541255 and contents read back verified. No changes to shared runtime, physical startup, core/context, rsudo or CI configuration. Full operator checkout rerun on this revision and macOS/Windows not yet verified; push workflow query returned no runs. Prior operator acceptance remains historical only.

## Operator manual verification — checkpoint 6
Operator reported successful fast-forward c65fcc49..d7c39210 and manual real sys/bin/log one-shot piped directly to a clean sh with continuation supplied after sleep 5. Output contains expected info stream.test and subsequent continuation message, with no error shown. This verifies manual real-command and continuation behavior on operator checkout; pasted output alone has no timing measurement for second line. Local before-EOF handshake already passed in EV-0010. Remote m-os/main independently confirmed d7c392109467921a7153ddfedfada4094f541255; no push workflow runs returned. Operator automated runtime-stream-test.sh (including live handshake), runtime-physical-test.sh and final full checkout core/context smoke not yet reported for this revision. No product changes.

Latest event EV-0011. [Specification](task-specification.md), [baseline v003](baseline-v003.md), [plan](plans/plan-005.yaml), [handoff](handoff.md).
