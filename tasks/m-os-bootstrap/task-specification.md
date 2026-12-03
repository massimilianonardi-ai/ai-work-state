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
    source_checkpoint: 5
    relation: "operator approved correction, progressive implementation and local verification"
  - chat_id: "2026-12-02_09-21_388015d0-893b-4276-9cfc-5eb2ea1be3fb"
    branch_id: 0
    source_checkpoint: 54
    relation: "previous local physical-bootstrap smoke validation"
source:
  authority: "Prior D01–D05 approvals preserved; operator explicitly rejects full-stream staging and unnecessary rewriting at checkpoint 4"
  revision: "2026-12-03 / checkpoint 5"
---

# Specification — m-os bootstrap & runtime

## Outcome and boundaries
Restore a transport-neutral runtime stream injection mechanism to m-os/main, reusing the historically working m-core generator as reference, not blindly adopting obsolete paths or architecture. Preserve the three physical bootstrap modes validated locally on Linux. rsudo is the principal practical future consumer, not the owner or a requirement for the initial local test. Do not change pkg, context, state, JS integration, rsudo or unrelated repositories in this milestone; correct only demonstrated bootstrap regressions within approval. Avoid unnecessary abstractions and redundant guards.

## Requirements and decision status
- REQ-01 (established): executable-only m resolves its canonical path, loads sys/lib/m.runtime.lib.sh and sys/lib/m.environment.lib.sh, dispatches native exec or shell. Symlink use supported; hardlink not supported. Separate filesystem-independent runtime functions from physical environment. Shell-specific initialization belongs in sys/shell/{bash/bashrc,sh/env}. No m_LOAD_MODE dispatcher.
- REQ-02 (established): normal command prologue is `. "${m_RUNTIME_LIB:?m: environment not initialized}" || exit 2`. Preserve native exec; do not introduce m_exec or a registry to override exec. An external process cannot inherit ordinary shell functions/readonly state.
- REQ-03 (established): stream works on a clean receiving POSIX shell without an installed m-os filesystem, with explicitly supplied libraries and commands. Local end-to-end test before any SSH/sudo integration. Do not promise arbitrary package/context support on receiver.
- REQ-04 (approved detailed contract): reuse loadlib_inject_stream grammar, repeated bare system library refs, --library REF LOCAL_SOURCE, --command NAME LOCAL_SOURCE, optional -- COMMAND_SOURCE ARGS..., and continuation code from non-TTY stdin. Resolve sources on sender; emit runtime, memory loaders, explicit libraries, optional named and one-shot command wrappers and continuation. Validate grammar, readability, names, duplicates and statuses. Canonical memory loadsyslib REF; legacy loadlib sys/sh/REF alias for same registered system reference. No filesystem fallback; no arbitrary general library namespace.
- REQ-05 (approved): in stream only, same interpreter has already loaded runtime; use non-exported readonly m_RUNTIME_LIB=/dev/null so standard dot prologue is a no-op, not an external child contract. Verify this with actual generator. Memory loadlib/loadsyslib should expose explicitly available sources, preserve invocation order and failure codes, never fall back to physical paths. Do not silently import physical environment variables. Handle logging/lang fallback independently of filesystem; guard unset variables. Empty source needs syntactically valid wrapper; validate duplicate refs and reserved names.
- REQ-06: POSIX shell portability; Bash/sh/dash/ash initially, Linux/macOS/Windows Git Bash as available; report exact tested environments. Interactive shell startup hooks are not noninteractive startup hooks.

- REQ-07 (operator correction): true live stdout generation; receiver executes complete shell statements before generator EOF, no temporary staging or whole-stream buffering. Reuse original proven generator with minimum necessary adaptations.

## Use cases and acceptance
| ID | Scenario | Expected observation |
| --- | --- | --- |
| UC-01 | m exec, nesting, exit status | Command args retained, status 42 preserved |
| UC-02 | physical lib twice in same interpreter | Runtime and core functions available, no readonly errors |
| UC-03 | interactive shell (explicit -i when redirected) | quote, context and repeated load work; context succeeds |
| UC-04 | local generated stream, clean env, remove source fixtures | Runtime/explicit lib and command execute without installation, quoted argv including empty args preserved |
| UC-05 | named command twice, one-shot, library dependency and stdin continuation | Correct scope, statuses and order; missing lib rejected |
| UC-06 | invalid source, reserved/duplicate name, missing reference | Preflight invalid selectors and missing files fail before emission; later syntax/I/O errors may follow partial execution |
| UC-07 | physical regression after stream change | Repeat UC-01..03; check minimal no-core fixture, symlinks, clean environment |
| UC-08 | eventual rsudo transport | Out of current milestone; real SSH/sudo separately authorized and tested |
| UC-09 | delayed/open continuation input | Receiver executes one-shot command while producer still awaits continuation; no staging file or full-stream buffer |

Prior functional tests passed, including operator checkout, but do not prove progressive execution. Reopened at checkpoint 4.

## Approved architecture D01–D06
D01 non-exported readonly m_RUNTIME_LIB=/dev/null in fresh receiving shell, standard prologue unchanged; D02 memory loadsyslib REF and legacy loadlib sys/sh/REF alias only; D03 embed actual m.runtime.lib.sh, no physical core/context/environment, lang fallback without filesystem paths; D04 explicit eager ordered libraries, repeated loads, no discovery; D05 named and one-shot commands in subshell, stdin appended as shell code not runtime input, preserve final status or $?; D06 revised by operator: direct progressive emission, no temporary staging and no full-stream buffering. Preflight inputs; later errors may occur after emitted code executes.

## Corrective architecture synthesis
Operator rejects unnecessary rewrite of proven m-core generator and temporary staging. Hard requirement: real progressive emission to stdout, receiver can execute complete statements before producer EOF; no temporary staging files or full-stream memory buffering. Prior D06 full-stream sh -n before emission is superseded; retain argument/reference/duplicate/readability preflight as appropriate, but later read/write/syntax failures can occur after earlier receiver effects, no atomicity guarantee. Preserve D01–D05 and the three physical bootstrap modes. Prefer minimal diff from pinned m-core source 9c8e36e45e3b405f763c770c7b6d4cfeac93dab1: original parser/control flow/names/quote logic, adapt sender system library directory, runtime preamble/readiness, memory loadsyslib plus legacy loadlib alias, necessary reserved names and empty wrappers. Avoid unrelated changes. Add live pipeline test with delayed stdin, observe one-shot command before producer EOF, retain existing functional/physical checks; replace obsolete syntax-error/no-output assertion with realistic streaming error semantics. No product changes yet; proposed corrective synthesis before implementation.

## Implementation verification — checkpoint 5
Operator approved the corrective synthesis at checkpoint 5. Reconstructed pinned m-core source and verified original blob 9977e8dd370c9b4f00b9f31469eca8b6001680d0. Adapted original source directly (57 additions, 15 deletions versus original; 203 to 245 lines), preserving original parser/control flow/variable names/quote logic, with approved runtime preamble, path, loaders, reserved names, reference and empty wrapper changes. No temporary staging, full-stream buffering or sender full-stream syntax check. Generator and updated test blobs c91514936d9946c646ba78106a761f27ec76b4ad and fde66f8fc17ed69e6d82af8d795c9e37633c8fcc match local tested bytes. New test waits for STARTED before releasing continuation input, bounded 10-second failure path; only test fixture uses files. Passed live, functional and late syntax error tests for sh/dash/bash/BusyBox ash receivers; repeated stream test with sh/bash/ash senders. Independent Python pipe negative control with stdin held open: prior generator produced no STARTED before EOF within 2 seconds, corrected generator did; both completed after continuation. Physical minimal fixture regression passed sh/dash/bash/ash, nested native exec, lib/lang and exec-to-stream. Four product files published, exact main d7c392109467921a7153ddfedfada4094f541255 and contents read back verified. No changes to shared runtime, physical startup, core/context, rsudo or CI configuration. Full operator checkout rerun on this revision and macOS/Windows not yet verified; push workflow query returned no runs. Prior operator acceptance remains historical only.
