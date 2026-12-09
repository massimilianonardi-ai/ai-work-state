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
    source_checkpoint: 3
    relation: "explicit architecture constraints at checkpoint 3"
source:
  authority: "Operator request, 2026-12-09; candidate details distinguished from accepted constraints"
  revision: "2026-12-09T10:53:44+01:00 / checkpoint 3"
---

# Handoff — m-os — architettura runtime e ambiente di sviluppo

Task task:m-os-runtime-development; phase specification; checkpoint 3; ultimo evento EV-0003. Baseline attiva [v002](baseline-v002.md), [specifica](task-specification.md), [stato](task-state.md), [log](task-log.md). Nessun piano attivo.

## Ultimo risultato
Vincoli A01–A10 approvati dall'operatore. Fotografia [as-is](runtime-as-is-2026-12-09.md) conservata come riferimento, non prescrizione. Riprogettare context/state/osarch da zero; non mantenere implicitamente layout e variabili legacy. Nessuna implementazione o test eseguito.

## Next
Proporre separazione sintetica di responsabilità e confini m, pkg, runtime/context/state/osarch, mk, valutare launcher senza presupporlo. Poi definire contratto runtime e integrazione pkg; non aggiungere directory o symlink root senza esplicita decisione. Specifica e architettura ancora da affinare e approvare prima di codice. Riconciliare evidenze dei task correlati senza modificarli implicitamente.
