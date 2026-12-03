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
    source_checkpoint: 9
    relation: "operator defines next redesign objective; prior loader inspection at checkpoint 8"
source:
  authority: "Operator stated next step is redesign of shell library loading, including native dot, broad context review, m loader functions, filesystem and stream injection"
  revision: "2026-12-03 / checkpoint 9"
---

# Task log — shell library loading & context

### EV-0001 — 2026-12-03 — New redesign objective (2026-12-03_14-57_9cdae801-12a4-40eb-bcb6-e955260937aa, 0/9)
Operator identified next step: redesign shell loading considering native dot, broad context review, m-specific loading functions, and filesystem/stream environments. Prior source inspection identified divergent physical/stream loadlib semantics and context's PATH projection. Separate root task initialized; no product changes. Initial scope accepted as operator's stated objective; candidate use cases, architecture and detailed context scope not approved.

### EV-0002 — 2026-12-03 — Loader alternatives and parser research (2026-12-03_14-57_9cdae801-12a4-40eb-bcb6-e955260937aa, 0/10)
Research at checkpoint 10: POSIX dot loads readable files, PATH search for names without slash, not a memory function API (https://man7.org/linux/man-pages/man1/dot.1p.html). Existing parsers: mvdan/sh (https://github.com/mvdan/sh, BSD-3-Clause Go, syntax package POSIX variant, AST CallExpr and progressive StmtsSeq/InteractiveSeq via io.Reader https://pkg.go.dev/mvdan.cc/sh/v3/syntax); libdash (https://github.com/binpash/libdash, C with Python/OCaml bindings and JSON AST); Morbig (https://github.com/colis-anr/morbig, OCaml static CST). No parser executed/benchmarked. Static syntax alone does not solve runtime paths, eval-generated commands, child shells, aliases, or arbitrary remote filesystem state; converting special builtin dot into function changes positional-argument and error/assignment semantics. Local proof of concept: emitted alias .='m_dot' before parsing function definition; ordinary literal dot invocations (including inside subsequent function) intercepted on sh, dash, bash --posix, busybox ash; default noninteractive bash did not expand alias. command . /dev/null and quoted "." /dev/null bypass alias. Alias must be established before parse, not a universally transparent substitute. Candidate strategy: preserve native dot and context filesystem behavior, use explicit manifest/resolution and small common loader for stream-capable libraries, optionally support dot via alias or existing AST transformer only for documented subset; avoid forcing all scripts into managed subset or introducing parser as mandatory runtime. Consider native materialization/FD alternatives only with explicit platform/constraint tradeoffs. Need empirical caller inventory and PoC of alias/AST semantic equivalence, actual streaming before EOF, dynamic dependencies and error semantics before architecture decision. No product changes, no approval yet.
