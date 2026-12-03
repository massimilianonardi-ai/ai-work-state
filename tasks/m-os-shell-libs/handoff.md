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
    source_checkpoint: 14
    relation: "operator proposes context selection followed by unified loadlib"
source:
  authority: "Operator selects single loadlib wrapper/dispatch direction; detailed interface and migration remain unapproved"
  revision: "2026-12-03 / checkpoint 14"
---

# Handoff — shell library loading & context

Checkpoint 14, specification, EV-0006. [State](task-state.md), [draft specification](task-specification.md), [log](task-log.md). Starting source m-os/main d7c392109467921a7153ddfedfada4094f541255.

Operator selects pragmatic staged direction for main: one public shell library loading function loadlib, effectively a thin wrapper of native POSIX dot in physical execution and equivalent logical dispatch for embedded sources in stream execution. Adopt for owned m-os/package development to make stream compatibility readily available; defer complete direct native dot compatibility for arbitrary external scripts to future design. Dot aliases considered too fragile and not a foundation. No parser dependency in immediate approach. Preserve true progressive stream, no temporary staging/full-stream buffering and existing proven generator structure. Direction accepted; details still open: literal filename vs suffix-appending reference, explicit paths and PATH/context visibility, system/package namespace and collisions, positional arguments/return/error semantics of wrapper vs special builtin, migration/retirement of loadsyslib, bootstrap and other explicit filesystem dot exceptions, explicit stream manifest/resolution and library eligibility. A thin wrapper is not semantically identical to dot: function call introduces its own positional parameter scope and special-builtin error/assignment behavior differs; no promise arbitrary scripts become streamable without available compatible dependencies. Proposed next step inspect all actual callers and context/pkg projections, derive consistent naming/contract, migration and tests, then present concise consequential synthesis for approval. Future universal dot support stays research/deferred, no new task or dependency edge. No product source changes authorized or made this turn.

Static source census at m-os/main d7c392109467921a7153ddfedfada4094f541255: 70 production shell candidates incl old m copy, 32 CI scripts, 28 workflows, native C and nine selected docs. 72 ordinary loadsyslib sites in 31 files, 47 dot sites (20 bootstrap/startup incl inactive zsh, 17 runtime prologues, 2 loader internals, 4 core/config physical, 4 dynamic repository adapters); zero ordinary loadlib in production. Excluded six dots in tracked m (Copia), generated receiver alias/eager calls documented separately. CI counts 62/37/2 dot/loadsyslib/loadlib; line references and limitations in loader-census-d7c39210.md. Main blockers: nested refs vs native dot PATH only for slash-free names; PATH system setup after core/context initial import; stale adapter paths m_LIB_DIR/sys/sh at pkg-catalog:52/pkg-install:36; preserve validation and isolated dynamic adapter namespace; explicit stream identity/manifest and eager vs lazy adapter loading; stale CI/manual paths. Recommended candidate exact filename basename + PATH system views, not approved. Retain bootstrap/prologue/config dots. No product code edits, no runtime tests or external package audit; lexical census not exhaustive for dynamically constructed code.

Operator proposes separating directory/context selection from a single dot-wrapper loadlib, e.g. context selecting system lib subdirectory pkg followed by loadlib pkg-install.lib.sh. Feasible design direction, not currently implemented or approved detailed API. Current context supports selected package projections, not generic dir/libsubdir syntax; dot searches PATH only for slash-free filenames. In filesystem mode context would publish the selected directories into PATH; avoid per-call context reconfiguration for already-visible dependencies, prefer stable initial system view and explicit context changes only where required. Context must be bootstrapped before any context-dependent imports (existing core/context dependency cycle requires a minimal bootstrap path). In stream mode physical paths like m_SYS_LIB_DIR are absent, so same application code with context calls needs portable logical context identifiers and a receiver-side minimal logical selection/registry, or select context solely on sender before emission when no receiver switching is required. Existing flat stream dispatch cannot distinguish identical filenames from different contexts; use context-qualified identity if switching between those is required. Pre-embed explicit selected sources, no parser, no file staging, no complete buffering, no implicit arbitrary remote context/filesystem access. Context changes do not undo already loaded definitions; preserve ordering, collision policy, state/scope and adapter subshell isolation. Thin loadlib wrapper differs from special builtin in positional parameters and missing-source/error behavior. No code change. Exact context syntax, PATH priorities, minimal context split and stream contract remain proposals for design review.

Next authorized step: review current context responsibilities and dependency/bootstrap ordering; propose native PATH and logical stream context contracts, system baseline visibility, name collision/state semantics and migration. No product implementation before approval.
