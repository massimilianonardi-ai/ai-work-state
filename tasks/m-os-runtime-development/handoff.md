---
id: "task:m-os-runtime-development"
status: refining
scope: "m-os / runtime and source development integration"
subject: "m-os — architettura runtime e ambiente di sviluppo"
workflow_refs:
  - behavior/task-records.md
  - workflows/system-design.md
  - behavior/specification.md
state_refs:
  - chat_id: "2026-12-09_10-06_a40befa5-a545-46c6-9c34-04f15b89f380"
    branch_id: 0
    source_checkpoint: 4
    relation: "context/state design discussion at checkpoint 4"
source:
  authority: "Operator request, 2026-12-09; candidate details distinguished from accepted constraints"
  revision: "2026-12-09T11:24:53+01:00 / checkpoint 4"
---

# Handoff — m-os — architettura runtime e ambiente di sviluppo

Task task:m-os-runtime-development; phase specification; checkpoint 4; ultimo evento EV-0004. Baseline attiva [v002](baseline-v002.md), [specifica](task-specification.md), [stato](task-state.md), [log](task-log.md). Nessun piano attivo.

## Ultimo risultato
[Proposta context/state P01](context-state-proposal-p01.md): bin/lib/env stack, coerenza override per package, default e state per package indipendenti, native env/CLI, symlink, hardlink solo immutabili, copy/reflink per isolamento; limite concorrenza path fissi. Indicazioni operatore registrate, proposta non approvata, layout e API aperti. [Fotografia as-is](runtime-as-is-2026-12-09.md) riferimento storico.

## Next
Discutere e validare la direzione; definire ownership m/pkg/context/state/osarch/mk e contratti minimi, scelta layout e precedenze, gestione state. Nessuna nuova root directory decisa. Nessuna implementazione autorizzata o eseguita.
