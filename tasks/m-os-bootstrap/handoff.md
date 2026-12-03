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
  - chat_id: "2026-12-03_14-57_9cdae801-12a4-40eb-bcb6-e955260937aa"
    branch_id: 0
    source_checkpoint: 4
    relation: "operator correction: preserve proven source and require true streaming"
  - chat_id: "2026-12-02_09-21_388015d0-893b-4276-9cfc-5eb2ea1be3fb"
    branch_id: 0
    source_checkpoint: 54
    relation: "previous local physical-bootstrap smoke validation"
source:
  authority: "Prior D01–D05 approvals preserved; operator explicitly rejects full-stream staging and unnecessary rewriting at checkpoint 4"
  revision: "2026-12-03 / checkpoint 4"
---

# Handoff — m-os bootstrap & runtime
2026-12-03, checkpoint 4, phase architecture, latest EV-0009. [Baseline v003](baseline-v003.md), [state](task-state.md), [specification](task-specification.md), [plan-004](plans/plan-004.yaml), [log](task-log.md).

Operator rejects unnecessary rewrite of proven m-core generator and temporary staging. Hard requirement: real progressive emission to stdout, receiver can execute complete statements before producer EOF; no temporary staging files or full-stream memory buffering. Prior D06 full-stream sh -n before emission is superseded; retain argument/reference/duplicate/readability preflight as appropriate, but later read/write/syntax failures can occur after earlier receiver effects, no atomicity guarantee. Preserve D01–D05 and the three physical bootstrap modes. Prefer minimal diff from pinned m-core source 9c8e36e45e3b405f763c770c7b6d4cfeac93dab1: original parser/control flow/names/quote logic, adapt sender system library directory, runtime preamble/readiness, memory loadsyslib plus legacy loadlib alias, necessary reserved names and empty wrappers. Avoid unrelated changes. Add live pipeline test with delayed stdin, observe one-shot command before producer EOF, retain existing functional/physical checks; replace obsolete syntax-error/no-output assertion with realistic streaming error semantics. No product changes yet; proposed corrective synthesis before implementation.

Next authorized action: review corrective architecture then implement on explicit continuation; current main c65fcc49201c05b47b3e798f61a887bd651bda4f remains unchanged. Prior Linux functional acceptance preserved in EV-0008 but insufficient for actual streaming. No rsudo scope expansion. Prior chat gaps 1–54 remain in prior branch only.
