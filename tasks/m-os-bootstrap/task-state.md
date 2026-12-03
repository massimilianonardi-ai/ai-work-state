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
parent: null
depends_on: []
active_plan: plans/plan-001.yaml
---

# Task state — m-os bootstrap & runtime

Objective: complete four-mode bootstrap, especially restore general runtime stream injection in m-os/main. Physical exec/lib/shell smoke tests are successful on operator's local Linux tree, including repeat loading and core context. Stream not implemented.

## Established direction
Executable m only; runtime/environment split; shell-specific startup hooks; no m_LOAD_MODE; native exec preserved; standard command prologue reads m_RUNTIME_LIB. Stream is independent of rsudo, uses m-core reference and must first work locally without installation. Prefer simple POSIX shell implementation, explicit libraries, no new command execution abstraction. Detailed streaming memory namespace and environment contract remain proposed.

## Verified status
- Verified m-os/main f7872eacd3448993e1d4beec8220329e8c70c68a, one commit ahead of ae563fa8f5c283b2852832ffb94d8ef1a0d3e98e. Exact diff: core.lib.sh restores m_LANG_DIR=m_SYS_LANG_DIR and m_LANGUAGE_FALLBACK=en_US; m.environment.lib.sh no longer checks/exports inherited core marker; environment readiness guard retained. Both functional corrections are present remotely; exact local tested SHA and new remote execution not verified.
- On Linux Bash/sh/dash, user observed syntax PASS; exec/nested exec and status 42; runtime repeated sourcing and quote with empty arg; core symbols missing before marker fix, present after fix; interactive Bash/sh/dash and nesting; clean-env Bash launch; final `./m shell -ic` smoke including context, all exit 0. No full core/context/package regression, ash/macOS/Windows coverage or stream implementation yet.
- Core marker exported across exec was demonstrated cause: unsetting m_SYS_CORE_LIB_LOADED before dot restores context functions. Remove marker guard/export; environment function-based readiness guard protects same-shell repeat. Locale failure was old res/sys/lang path; proposed compatibility m_LANG_DIR=m_SYS_LANG_DIR and m_LANGUAGE_FALLBACK=m_LANG_FALLBACK; check actual local/remote edits.
- Earlier test branch test/m-standalone exists, not current baseline; no verified CI run. Do not use old branch tests as proof of this revision.

Related tasks task:m-os-context-js-libs and task:rsudo-deploy are potential downstream integration/revalidation consumers, not modified and no unapproved dependency graph edges. Parent null, no prerequisite task identified. Current phase architecture for streaming; last event EV-0006. [Specification](task-specification.md), [baseline](baseline-v001.md), [plan](plans/plan-001.yaml), [handoff](handoff.md).
