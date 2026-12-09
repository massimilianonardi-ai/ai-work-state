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
parent: null
depends_on: []
active_plan: null
phase: specification
---

# Task state — m-os — architettura runtime e ambiente di sviluppo

Obiettivo: rendere lo sviluppo locale praticabile attraverso un'architettura runtime coerente, comune al software installato e ai repository sorgente. Il contratto runtime precede il disegno dell'integrazione dev.

## Requisiti espliciti
- R01: preservare il risultato raggiunto da pkg e pkg install; pacchetti materializzati e gestiti da pkg, non pseudo-pacchetti manuali.
- R02: definire prima un contratto di runtime comune: ricerca comandi/librerie/risorse, variabili di environment, variabili e percorsi di state, selezione e risoluzione delle dipendenze.
- R03: repository Git indipendenti sotto src/<repo-in-sviluppo>, senza release o installazione artificiale per test.
- R04: esecuzione direttamente dai sorgenti quando applicabile, dipendenze installate via pkg, modifiche immediatamente utilizzabili (per compilati dopo build locale).
- R05: build, compilazione, test e run integrati nel sistema corrente, senza modificarne l'installazione e lo stato condiviso/persistente.
- R06: passaggio semplice e reversibile tra sviluppo e installato.
- R07: supportare almeno shell, JavaScript, Java, C/C++.

## Stato e confini
Task nuovo, fase specification, nessuna architettura approvata, nessuna modifica a m-os o ai pacchetti. Il rifiuto di pseudo-pacchetti manuali è già registrato in rsudo-deploy. Ruoli di pkg, context, mk, launcher e state da verificare sul codice corrente, non da assumere.

## Relazioni
Root indipendente; nessuna dipendenza formale imposta. Coordinare con [m-os-context-js-libs](../m-os-context-js-libs/task-state.md), [rsudo-deploy](../rsudo-deploy/task-state.md), [m-os-shell-libs](../m-os-shell-libs/task-state.md) e [textedit-app-service](../textedit-app-service/task-state.md). I primi due forniscono rispettivamente evidenze JS e caso shell. Nessuna modifica alle loro decisioni o stato; eventuale dipendenza formale da valutare dopo analisi.

Baseline [v001](baseline-v001.md); [specifica](task-specification.md) iniziale da affinare; ultimo evento EV-0001. Prossimo passo: inventario architettura runtime attuale e verifica delle interfacce esistenti, poi definizione del contratto e alternative. Nessuna implementazione autorizzata da questa registrazione.
