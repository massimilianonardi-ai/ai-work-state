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

# Task log — m-os bootstrap & runtime

### EV-0001 — Recovered physical bootstrap work (checkpoints 1–43)
Initial read-only analysis; user iterated toward executable-only m with canonical realpath, split runtime and environment. User authorized test branch and narrowly authorized standard command prologue updates. Commit babaf44b7b1ea09771b7eaa79a79d9ec354d6f9a updated 17 command prologues. User adopted separate startup files sys/shell. Current design preserves native exec; no m_exec. Test branch test/m-standalone ff518fb044bf43b31f8f5df032342089864983a9 (older baseline; no observed CI run). Earlier local fixture tests and historical CI are not current full product verification.

### EV-0002 — Historical stream reference and target (checkpoints 28–30)
User requested restore transport-neutral mechanism to m-os/main, not only rsudo; m-core reference chosen, local test first. Historical source m-core/main commit 9c8e36e45e3b405f763c770c7b6d4cfeac93dab1, lib/sys/sh/loadlib-inject-stream.lib.sh blob 9977e8dd370c9b4f00b9f31469eca8b6001680d0. Manual res/sys/manual/loadlib-inject-stream.lib.sh. Prior rumiai-os e31d930534e6536c62d7953fca9398f9006eee28 had formal validation; m-rsudo R1 actual-source composition workflow run 45345099993 pinned m-core source, success Ubuntu/macOS; these validate historical configurations only. Nonexported m_RUNTIME_LIB=/dev/null proposal and in-memory loader need actual new generator test.

### EV-0003 — Physical implementation and local failures (checkpoints 44–51)
Remote changes db5f02db -> dbff91ad -> ad2078c2 -> ae563fa8: remove recursive loader, restore ENV, chain dot loads, guard environment, remove duplicate m_TEXT_ENCODING. User syntax tests passed Bash/sh/dash. Initial exec blocked by context-locale-invalid old res/sys/lang/current. Local locale fix enabled exec/nested/status42 and runtime repeated source quote. Core functions absent in new interpreter. User's diagnostic unset m_SYS_CORE_LIB_LOADED restored functions, confirming inherited marker problem. User applied local correction; final repeated-source probe found quote/context/_m_system_state_selector_validate on all three shells with status0.

### EV-0004 — Physical shell acceptance smoke (checkpoints 52–54)
Assistant supplied noninteractive redirected-input test incorrectly; failed because no startup hook. Corrected explicit `SHELL="$(command -v "$s")" ./m shell -ic 'exist_function quote || exit 1; exist_function context || exit 2; . "$m_RUNTIME_LIB" || exit 3; context || exit 4; echo OK; exit 0'` passed on Bash/sh/dash, each status0. Earlier interactive nesting and clean-env Bash launch observed. This is base functional validation, not full compatibility/core regression. Exact tested local tree SHA not supplied; remote head observed ae563fa8f5c283b2852832ffb94d8ef1a0d3e98e.

### EV-0005 — 2026-12-03 — Register and handoff (checkpoint 55)
Operator explicitly requests save all necessary context for next chat focused on stream injection. Create one root task, state/spec/log/baseline/plan/handoff and snapshot in atomic state transaction. Historical conversation checkpoints 1–54 were not durably recorded; reconstructed only evidenced meaningful events, do not claim complete synchronization. No product source changes authorized by this save request. Next chat resumes architecture and source verification; then authorized implementation after consequential choices agreed.

### EV-0006 — 2026-12-03 — Resume and architecture review (2026-12-03_14-57_9cdae801-12a4-40eb-bcb6-e955260937aa, 0/1)
Verified main and historical generator source/manual at pinned m-core 9c8e36e45e3b405f763c770c7b6d4cfeac93dab1. Remote main f7872eacd3448993e1d4beec8220329e8c70c68a includes final physical fixes. No new runtime tests or product edits. Pending architecture proposal, not approved: keep historical loadlib_inject_stream API and explicit eager caller-order libraries, named and one-shot subshell commands, non-TTY stdin appended as source; no dependency discovery, transport, core/context or filesystem environment on receiver. Embed actual m.runtime.lib.sh first and define memory loaders, with canonical loadsyslib REF and legacy loadlib sys/sh/REF alias for same registered system refs; other loadlib refs fail unless separately designed, no filesystem fallback. --library REF FILE retains system-ref semantics for explicit external sources. Stream readiness function checks current interpreter, no physical identity, non-exported readonly m_RUNTIME_LIB=/dev/null after removing inherited binding, no m_ROOT/PATH manipulation; native child exec cannot inherit functions. Make lang fallback safe without locale dirs (domain.id), preserve runtime log behavior; no duplicate runtime code. Prevalidate selectors, paths, duplicates and reserved runtime names, syntax-check complete staged source on sender before emitting; no receiver temp files; source trusted, not sandbox. Preserve one-shot status when last or observable by appended code; stdin continuation not runtime input. Test clean env with source fixtures deleted; quoting, dependencies, repeat, missing and invalid refs, exit status, no leaked receiver state, physical regressions. Operator approval pending for these contract choices; no code changes. Historical R1 test inspected, uses explicit base/array/map/term/menu/menu-command and clean env; current code search returned no matches, not a complete caller audit.
