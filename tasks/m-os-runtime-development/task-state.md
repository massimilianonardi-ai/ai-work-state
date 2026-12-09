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
    relation: "initial requirements and current static runtime inventory"
source:
  authority: "Operator request, 2026-12-09; candidate details distinguished from accepted constraints"
  revision: "2026-12-09T10:25:25+01:00 / checkpoint 2"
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
Fase specification; fotografia statica iniziale completata, nessuna architettura approvata, nessuna modifica a m-os o ai pacchetti. Il rifiuto di pseudo-pacchetti manuali è già registrato in rsudo-deploy. Ruoli di pkg, context, mk, launcher e state da verificare sul codice corrente, non da assumere.

## Relazioni
Root indipendente; nessuna dipendenza formale imposta. Coordinare con [m-os-context-js-libs](../m-os-context-js-libs/task-state.md), [rsudo-deploy](../rsudo-deploy/task-state.md), [m-os-shell-libs](../m-os-shell-libs/task-state.md) e [textedit-app-service](../textedit-app-service/task-state.md). I primi due forniscono rispettivamente evidenze JS e caso shell. Nessuna modifica alle loro decisioni o stato; eventuale dipendenza formale da valutare dopo analisi.

Baseline [v001](baseline-v001.md); [specifica](task-specification.md) iniziale da affinare; ultimo evento EV-0002. [Fotografia runtime as-is](runtime-as-is-2026-12-09.md) alle revisioni m-os 7a0c9de351bb9f1bb72850445c62890608db736a e m-mk 9475f8a1785772532becd4f877f243c26ab1a2a6. Prossimo passo: definire contratto runtime, precedenze e responsabilità, alternative per source/build e state; verifica verticale proposta. Nessun test live eseguito. Nessuna implementazione autorizzata da questa registrazione.
