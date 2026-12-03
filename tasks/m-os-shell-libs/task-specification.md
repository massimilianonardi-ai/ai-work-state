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

# Task specification — shell library loading & context

Status: draft; no implementation authorization.

## Confirmed objective
Design a coherent shell library resolution/loading system across filesystem and real-time stream injection. Consider native POSIX dot, context (substantial review), and m-specific loaders together. Preserve previous streaming constraints and avoid unnecessary reimplementation.

## Starting evidence
Verified starting point: m-os/main d7c392109467921a7153ddfedfada4094f541255, inspected at checkpoint 8. sys/lib/m.environment.lib.sh defines physical loadlib using m_LIB_DIR and loadsyslib using m_SYS_LIB_DIR; core sets m_LIB_DIR=$m_ROOT/lib, environment sets m_SYS_LIB_DIR=$m_ROOT/sys/lib. context.lib.sh publishes selected shell package library views (v1 lib/sh, v2 link/lib/sh) in PATH and Java views in CLASSPATH; it validates collisions and package views. Stream generator defines memory loadsyslib dispatch with legacy loadlib sys/sh/ alias, explicit ordered sources, no full-stream staging. Some manuals still document old paths. Native dot can resolve files, not arbitrary memory functions. Related task:m-os-bootstrap remains verifying; task:m-os-context-js-libs has its own approved direction and open architecture; task:rsudo-deploy is a potential consumer. No changes to their dependencies or approvals.

## Proposed investigation and acceptance scenarios (not yet approved)
| ID | Scenario | Candidate observable check |
| --- | --- | --- |
| UC-01 | Physical system and package/application libraries | Identify selected source/version and load via proposed native or m interface |
| UC-02 | Different contexts | Same logical library reference resolves as specified under distinct selected contexts; no accidental leakage |
| UC-03 | Stream without installed m-os | Explicitly selected sources execute in fresh receiver, with consistent logical identity where feasible; command executes before producer EOF |
| UC-04 | Dependency, repetition, collision and missing source | Observable documented order, repeat behavior, errors and collision policy in both modes |
| UC-05 | Existing bootstrap and consumer compatibility | Exercise exec/lib/shell/stream and representative package consumers; migration behavior documented |

## Open architecture decisions
- Distinguish resolution from execution; determine whether m loaders remain, change or disappear, and where native dot is appropriate. Native dot cannot directly call a memory-resident library function; no assumption of identical implementation.
- Determine logical identity, namespace, version selection, dependency resolution, priority, repeat semantics and collision handling.
- Review context responsibilities and interactions with pkg, state, PATH and existing Java/JS direction. No assumption that current context contract must be retained or discarded; do not silently revise separately approved JS decisions.
- Determine how sender selects and resolves streams, receiver represents libraries and dependencies, and what context information (if any) is transmitted.
- Examine actual callers and legacy m-core implementation before proposing architecture, compatibility/migration and test plan.
- Clarify boundaries of broader context redesign and downstream rsudo integration; no implementation or migration until agreed.

## Research and candidate approaches (not approved)
Research at checkpoint 10: POSIX dot loads readable files, PATH search for names without slash, not a memory function API (https://man7.org/linux/man-pages/man1/dot.1p.html). Existing parsers: mvdan/sh (https://github.com/mvdan/sh, BSD-3-Clause Go, syntax package POSIX variant, AST CallExpr and progressive StmtsSeq/InteractiveSeq via io.Reader https://pkg.go.dev/mvdan.cc/sh/v3/syntax); libdash (https://github.com/binpash/libdash, C with Python/OCaml bindings and JSON AST); Morbig (https://github.com/colis-anr/morbig, OCaml static CST). No parser executed/benchmarked. Static syntax alone does not solve runtime paths, eval-generated commands, child shells, aliases, or arbitrary remote filesystem state; converting special builtin dot into function changes positional-argument and error/assignment semantics. Local proof of concept: emitted alias .='m_dot' before parsing function definition; ordinary literal dot invocations (including inside subsequent function) intercepted on sh, dash, bash --posix, busybox ash; default noninteractive bash did not expand alias. command . /dev/null and quoted "." /dev/null bypass alias. Alias must be established before parse, not a universally transparent substitute. Candidate strategy: preserve native dot and context filesystem behavior, use explicit manifest/resolution and small common loader for stream-capable libraries, optionally support dot via alias or existing AST transformer only for documented subset; avoid forcing all scripts into managed subset or introducing parser as mandatory runtime. Consider native materialization/FD alternatives only with explicit platform/constraint tradeoffs. Need empirical caller inventory and PoC of alias/AST semantic equivalence, actual streaming before EOF, dynamic dependencies and error semantics before architecture decision. No product changes, no approval yet.

## Dot alias portability clarification
Operator recalls earlier proposal of dot alias and prior non-portability finding. POSIX.1-2024 XBD 3.10 Alias Name allows alphabetics, digits, ! % , - @ _, not period; additional characters permitted as extensions. Direct Open Group page inaccessible; corroborated by reproduced 2024 definitions and older POSIX text. Alias . is therefore permitted as implementation extension but not portable standard behavior. Repeated local Linux stdin tests: sh (dash), dash 0.5.12, Bash 5.2.37 --posix, Bash -O expand_aliases, BusyBox ash 1.37.0 intercept literal dot on separate command after alias; default noninteractive Bash accepts definition but does not expand. Same-line alias definition and invocation, function defined before alias, command . and quoted "." and expanded variable command bypassed in tested shells. Function named . rejected by sh/dash and Bash POSIX; accepted in Bash default and BusyBox ash. No ksh/mksh/zsh or macOS/Windows tested. Exact earlier historical discussion not recovered. Correction to EV-0002: alias is a non-portable optional adapter, not universal POSIX foundation. Recommend retaining native dot and not selecting alias as required runtime mechanism without explicit supported-shell contract; no architecture approval or source changes.

## Accepted direction — checkpoint 12 (supersedes prior open choice of mandatory alias/parser)
Operator selects pragmatic staged direction for main: one public shell library loading function loadlib, effectively a thin wrapper of native POSIX dot in physical execution and equivalent logical dispatch for embedded sources in stream execution. Adopt for owned m-os/package development to make stream compatibility readily available; defer complete direct native dot compatibility for arbitrary external scripts to future design. Dot aliases considered too fragile and not a foundation. No parser dependency in immediate approach. Preserve true progressive stream, no temporary staging/full-stream buffering and existing proven generator structure. Direction accepted; details still open: literal filename vs suffix-appending reference, explicit paths and PATH/context visibility, system/package namespace and collisions, positional arguments/return/error semantics of wrapper vs special builtin, migration/retirement of loadsyslib, bootstrap and other explicit filesystem dot exceptions, explicit stream manifest/resolution and library eligibility. A thin wrapper is not semantically identical to dot: function call introduces its own positional parameter scope and special-builtin error/assignment behavior differs; no promise arbitrary scripts become streamable without available compatible dependencies. Proposed next step inspect all actual callers and context/pkg projections, derive consistent naming/contract, migration and tests, then present concise consequential synthesis for approval. Future universal dot support stays research/deferred, no new task or dependency edge. No product source changes authorized or made this turn.

## Current loader census and migration analysis — checkpoint 13
Static source census at m-os/main d7c392109467921a7153ddfedfada4094f541255: 70 production shell candidates incl old m copy, 32 CI scripts, 28 workflows, native C and nine selected docs. 72 ordinary loadsyslib sites in 31 files, 47 dot sites (20 bootstrap/startup incl inactive zsh, 17 runtime prologues, 2 loader internals, 4 core/config physical, 4 dynamic repository adapters); zero ordinary loadlib in production. Excluded six dots in tracked m (Copia), generated receiver alias/eager calls documented separately. CI counts 62/37/2 dot/loadsyslib/loadlib; line references and limitations in loader-census-d7c39210.md. Main blockers: nested refs vs native dot PATH only for slash-free names; PATH system setup after core/context initial import; stale adapter paths m_LIB_DIR/sys/sh at pkg-catalog:52/pkg-install:36; preserve validation and isolated dynamic adapter namespace; explicit stream identity/manifest and eager vs lazy adapter loading; stale CI/manual paths. Recommended candidate exact filename basename + PATH system views, not approved. Retain bootstrap/prologue/config dots. No product code edits, no runtime tests or external package audit; lexical census not exhaustive for dynamically constructed code.
See [complete call-site inventory](loader-census-d7c39210.md). No public interface details approved.

## Candidate context selection and loading — checkpoint 14
Operator proposes separating directory/context selection from a single dot-wrapper loadlib, e.g. context selecting system lib subdirectory pkg followed by loadlib pkg-install.lib.sh. Feasible design direction, not currently implemented or approved detailed API. Current context supports selected package projections, not generic dir/libsubdir syntax; dot searches PATH only for slash-free filenames. In filesystem mode context would publish the selected directories into PATH; avoid per-call context reconfiguration for already-visible dependencies, prefer stable initial system view and explicit context changes only where required. Context must be bootstrapped before any context-dependent imports (existing core/context dependency cycle requires a minimal bootstrap path). In stream mode physical paths like m_SYS_LIB_DIR are absent, so same application code with context calls needs portable logical context identifiers and a receiver-side minimal logical selection/registry, or select context solely on sender before emission when no receiver switching is required. Existing flat stream dispatch cannot distinguish identical filenames from different contexts; use context-qualified identity if switching between those is required. Pre-embed explicit selected sources, no parser, no file staging, no complete buffering, no implicit arbitrary remote context/filesystem access. Context changes do not undo already loaded definitions; preserve ordering, collision policy, state/scope and adapter subshell isolation. Thin loadlib wrapper differs from special builtin in positional parameters and missing-source/error behavior. No code change. Exact context syntax, PATH priorities, minimal context split and stream contract remain proposals for design review.
