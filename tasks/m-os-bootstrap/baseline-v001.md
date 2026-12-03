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

# Baseline v001 — recovered initial scope
Registered at checkpoint 55. Established physical-bootstrap direction and stream outcome from prior operator decisions; remaining stream detailed contracts are proposals, not approved implementation. Immutable initial recovered specification:

# Specification — m-os bootstrap & runtime

## Outcome and boundaries
Restore a transport-neutral runtime stream injection mechanism to m-os/main, reusing the historically working m-core generator as reference, not blindly adopting obsolete paths or architecture. Preserve the three physical bootstrap modes validated locally on Linux. rsudo is the principal practical future consumer, not the owner or a requirement for the initial local test. Do not change pkg, context, state, JS integration, rsudo or unrelated repositories in this milestone; correct only demonstrated bootstrap regressions within approval. Avoid unnecessary abstractions and redundant guards.

## Requirements and decision status
- REQ-01 (established): executable-only m resolves its canonical path, loads sys/lib/m.runtime.lib.sh and sys/lib/m.environment.lib.sh, dispatches native exec or shell. Symlink use supported; hardlink not supported. Separate filesystem-independent runtime functions from physical environment. Shell-specific initialization belongs in sys/shell/{bash/bashrc,sh/env}. No m_LOAD_MODE dispatcher.
- REQ-02 (established): normal command prologue is `. "${m_RUNTIME_LIB:?m: environment not initialized}" || exit 2`. Preserve native exec; do not introduce m_exec or a registry to override exec. An external process cannot inherit ordinary shell functions/readonly state.
- REQ-03 (established): stream works on a clean receiving POSIX shell without an installed m-os filesystem, with explicitly supplied libraries and commands. Local end-to-end test before any SSH/sudo integration. Do not promise arbitrary package/context support on receiver.
- REQ-04 (proposed detailed contract): reuse loadlib_inject_stream grammar, repeated bare system library refs, --library REF LOCAL_SOURCE, --command NAME LOCAL_SOURCE, optional -- COMMAND_SOURCE ARGS..., and continuation code from non-TTY stdin. Resolve sources on sender; emit runtime, memory loaders, explicit libraries, optional named and one-shot command wrappers and continuation. Validate grammar, readability, names, duplicates and statuses. Decide actual new logical references after inspecting call sites; avoid breaking old sys/sh namespace without evidence/approval.
- REQ-05 (proposed): in stream only, same interpreter has already loaded runtime; use non-exported readonly m_RUNTIME_LIB=/dev/null so standard dot prologue is a no-op, not an external child contract. Verify this with actual generator. Memory loadlib/loadsyslib should expose explicitly available sources, preserve invocation order and failure codes, never fall back to physical paths. Do not silently import physical environment variables. Handle logging/lang fallback independently of filesystem; guard unset variables. Empty source needs syntactically valid wrapper; validate duplicate refs and reserved names.
- REQ-06: POSIX shell portability; Bash/sh/dash/ash initially, Linux/macOS/Windows Git Bash as available; report exact tested environments. Interactive shell startup hooks are not noninteractive startup hooks.

## Use cases and acceptance
| ID | Scenario | Expected observation |
| --- | --- | --- |
| UC-01 | m exec, nesting, exit status | Command args retained, status 42 preserved |
| UC-02 | physical lib twice in same interpreter | Runtime and core functions available, no readonly errors |
| UC-03 | interactive shell (explicit -i when redirected) | quote, context and repeated load work; context succeeds |
| UC-04 | local generated stream, clean env, remove source fixtures | Runtime/explicit lib and command execute without installation, quoted argv including empty args preserved |
| UC-05 | named command twice, one-shot, library dependency and stdin continuation | Correct scope, statuses and order; missing lib rejected |
| UC-06 | invalid source, reserved/duplicate name, missing reference | Clear nonzero status; no invalid generated script accepted |
| UC-07 | physical regression after stream change | Repeat UC-01..03; check minimal no-core fixture, symlinks, clean environment |
| UC-08 | eventual rsudo transport | Out of current milestone; real SSH/sudo separately authorized and tested |

Acceptance of streaming is still pending. Before substantive product writes, consolidate actual source inspection, complete material choices and approval/authorization boundary. Existing physical design decisions stand; proposals above are not blanket approval. 
