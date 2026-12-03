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

# Task state — m-os shell library loading & context

## Current objective
Redesign the shell library resolution/loading system as a whole, considering native POSIX dot, broad review of context, m-specific library functions, and both physical and stream execution.

## Confirmed scope and constraints
User requests the full combination of mechanisms and environments be considered, not piecemeal loader fixes. Preserve real progressive streaming: no temporary staging or complete-stream buffering; reuse tested code unless a concrete justified redesign is approved. No current authorization for product code changes. Review context broadly enough to understand its role, including package/version selection, environment, visibility and dependencies; depth of unrelated context changes remains open.

## Actual status
Verified starting point: m-os/main d7c392109467921a7153ddfedfada4094f541255, inspected at checkpoint 8. sys/lib/m.environment.lib.sh defines physical loadlib using m_LIB_DIR and loadsyslib using m_SYS_LIB_DIR; core sets m_LIB_DIR=$m_ROOT/lib, environment sets m_SYS_LIB_DIR=$m_ROOT/sys/lib. context.lib.sh publishes selected shell package library views (v1 lib/sh, v2 link/lib/sh) in PATH and Java views in CLASSPATH; it validates collisions and package views. Stream generator defines memory loadsyslib dispatch with legacy loadlib sys/sh/ alias, explicit ordered sources, no full-stream staging. Some manuals still document old paths. Native dot can resolve files, not arbitrary memory functions. Related task:m-os-bootstrap remains verifying; task:m-os-context-js-libs has its own approved direction and open architecture; task:rsudo-deploy is a potential consumer. No changes to their dependencies or approvals.

Current phase specification; main loader inventory completed; design criteria still to be developed. Public API direction chosen: one loadlib; detailed signature, context model and migration remain open. New independent root chosen for trackability; relationship to bootstrap and JS work is contextual, not a hard prerequisite edge. Research compared managed loaders, native dot, AST transformation and parse-time alias interception; single-loader direction now selected; detailed architecture pending. POSIX does not guarantee period as an alias name; successful interception on tested shells is an extension, not a portable runtime contract. 

## Accepted direction — checkpoint 12
Operator selects pragmatic staged direction for main: one public shell library loading function loadlib, effectively a thin wrapper of native POSIX dot in physical execution and equivalent logical dispatch for embedded sources in stream execution. Adopt for owned m-os/package development to make stream compatibility readily available; defer complete direct native dot compatibility for arbitrary external scripts to future design. Dot aliases considered too fragile and not a foundation. No parser dependency in immediate approach. Preserve true progressive stream, no temporary staging/full-stream buffering and existing proven generator structure. Direction accepted; details still open: literal filename vs suffix-appending reference, explicit paths and PATH/context visibility, system/package namespace and collisions, positional arguments/return/error semantics of wrapper vs special builtin, migration/retirement of loadsyslib, bootstrap and other explicit filesystem dot exceptions, explicit stream manifest/resolution and library eligibility. A thin wrapper is not semantically identical to dot: function call introduces its own positional parameter scope and special-builtin error/assignment behavior differs; no promise arbitrary scripts become streamable without available compatible dependencies. Proposed next step inspect all actual callers and context/pkg projections, derive consistent naming/contract, migration and tests, then present concise consequential synthesis for approval. Future universal dot support stays research/deferred, no new task or dependency edge. No product source changes authorized or made this turn.

## Main inventory — checkpoint 13
Static source census at m-os/main d7c392109467921a7153ddfedfada4094f541255: 70 production shell candidates incl old m copy, 32 CI scripts, 28 workflows, native C and nine selected docs. 72 ordinary loadsyslib sites in 31 files, 47 dot sites (20 bootstrap/startup incl inactive zsh, 17 runtime prologues, 2 loader internals, 4 core/config physical, 4 dynamic repository adapters); zero ordinary loadlib in production. Excluded six dots in tracked m (Copia), generated receiver alias/eager calls documented separately. CI counts 62/37/2 dot/loadsyslib/loadlib; line references and limitations in loader-census-d7c39210.md. Main blockers: nested refs vs native dot PATH only for slash-free names; PATH system setup after core/context initial import; stale adapter paths m_LIB_DIR/sys/sh at pkg-catalog:52/pkg-install:36; preserve validation and isolated dynamic adapter namespace; explicit stream identity/manifest and eager vs lazy adapter loading; stale CI/manual paths. Recommended candidate exact filename basename + PATH system views, not approved. Retain bootstrap/prologue/config dots. No product code edits, no runtime tests or external package audit; lexical census not exhaustive for dynamically constructed code.

## Candidate context/loadlib separation — checkpoint 14
Operator proposes separating directory/context selection from a single dot-wrapper loadlib, e.g. context selecting system lib subdirectory pkg followed by loadlib pkg-install.lib.sh. Feasible design direction, not currently implemented or approved detailed API. Current context supports selected package projections, not generic dir/libsubdir syntax; dot searches PATH only for slash-free filenames. In filesystem mode context would publish the selected directories into PATH; avoid per-call context reconfiguration for already-visible dependencies, prefer stable initial system view and explicit context changes only where required. Context must be bootstrapped before any context-dependent imports (existing core/context dependency cycle requires a minimal bootstrap path). In stream mode physical paths like m_SYS_LIB_DIR are absent, so same application code with context calls needs portable logical context identifiers and a receiver-side minimal logical selection/registry, or select context solely on sender before emission when no receiver switching is required. Existing flat stream dispatch cannot distinguish identical filenames from different contexts; use context-qualified identity if switching between those is required. Pre-embed explicit selected sources, no parser, no file staging, no complete buffering, no implicit arbitrary remote context/filesystem access. Context changes do not undo already loaded definitions; preserve ordering, collision policy, state/scope and adapter subshell isolation. Thin loadlib wrapper differs from special builtin in positional parameters and missing-source/error behavior. No code change. Exact context syntax, PATH priorities, minimal context split and stream contract remain proposals for design review.

Latest EV-0006. [Draft specification](task-specification.md), [handoff](handoff.md).
