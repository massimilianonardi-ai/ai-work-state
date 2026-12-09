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
    source_checkpoint: 1
    relation: "explicit task creation and initial requirements"
source:
  authority: "Operator request, 2026-12-09; candidate details distinguished from accepted constraints"
  revision: "2026-12-09T10:06:00+01:00 / checkpoint 1"
---

# Handoff — m-os — architettura runtime e ambiente di sviluppo

Task task:m-os-runtime-development; phase specification; checkpoint 1; ultima registrazione EV-0001. Leggere [task-state](task-state.md), [log](task-log.md), [baseline v001](baseline-v001.md) e [specification](task-specification.md). Nessun piano attivo, nessuna implementazione autorizzata o eseguita.

## Next
Esaminare il repository m-os reale: pkg install/materializzazione, context, state, mk, launcher, variabili e path effettivi. Produrre inventario sintetico del runtime installato, distinguendo responsabilità e invarianti, confrontarlo con gli usi dev e con le decisioni JS esistenti; definire un contratto runtime unico e valutare adattamenti. Non creare pseudo-pacchetti manuali. Usare m-rsudo come caso shell di verifica proposto. Presentare la proposta e le decisioni materiali prima di implementare. Nessun blocco di accesso noto per la registrazione; accesso e versione del codice da verificare all'avvio dell'analisi.
