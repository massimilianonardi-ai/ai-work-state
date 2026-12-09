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
    source_checkpoint: 2
    relation: "explicit task creation and initial requirements"
source:
  authority: "Operator request, 2026-12-09; candidate details distinguished from accepted constraints"
  revision: "2026-12-09T10:25:25+01:00 / checkpoint 2"
---

# Handoff — m-os — architettura runtime e ambiente di sviluppo

Task task:m-os-runtime-development; phase specification; checkpoint 2; ultima registrazione EV-0002. Leggere [task-state](task-state.md), [log](task-log.md), [baseline v001](baseline-v001.md) e [specification](task-specification.md). Nessun piano attivo, nessuna implementazione autorizzata o eseguita.

## Ultimo risultato
[Fotografia runtime as-is](runtime-as-is-2026-12-09.md), analisi statica alle revisioni m-os 7a0c9de351bb9f1bb72850445c62890608db736a, m-mk 9475f8a1785772532becd4f877f243c26ab1a2a6. Nessuna esecuzione o test host. Rischi rilevati: precedenze PATH dipendenti dal bootstrap, context/launcher vincolati allo store installato, state var legato a system/current, mancanza di contratti generali JS/C/C++ e separazione build/runtime da definire.

## Next
Definire il contratto runtime comune, i livelli di precedenza e responsabilità, e confrontare alternative per sorgenti/build e state isolato. Conservare pkg e decisioni JS verificate, non creare pseudo-package manuali. Proporre prova verticale m-rsudo e sintesi architetturale prima di qualunque modifica. Nessuna nuova approvazione architetturale o implementazione autorizzata; fase specification invariata.
