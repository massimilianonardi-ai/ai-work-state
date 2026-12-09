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

## Vincoli architetturali approvati al checkpoint 3

| ID | Vincolo |
| --- | --- |
| A01 | m è il bootstrap. |
| A02 | sys/ contiene esclusivamente gli elementi strettamente indispensabili a m-os (comandi e librerie essenziali, tra cui pkg). |
| A03 | src/ contiene repository Git indipendenti; pkg/ contiene solo i pacchetti materializzati da pkg a partire da pkg-catalog. |
| A04 | Nessun'altra directory o symlink nella root è assunto: ogni aggiunta richiede una decisione esplicita. Struttura interna sys/ non decisa. |
| A05 | Schema standard pkg v2, da estendere con librerie js (JavaScript) e so (shared objects nativi). |
| A06 | Le sole variabili di piattaforma sono m_OSARCH_OS, m_OSARCH_ARCH, m_OSARCH; nessuna altra. |
| A07 | Le sole aree di state sono conf, data, home, cache, log, run, tmp. |
| A08 | Mantenere l'impostazione attuale di pkg-catalog e il processo generale di pkg install; definire per bene pkg_integrate e tutte le responsabilità di integrazione di pkg. |
| A09 | Riprogettare completamente da zero context, state e osarch. Le loro strutture, variabili (eccetto A06), interfacce e assunzioni attuali non costituiscono vincoli. |
| A10 | Definire prima ruolo e responsabilità di mk coerenti con il resto; rivederne l'implementazione alla fine. |

A01–A10 sono decisioni esplicite dell'operatore. R01 della baseline iniziale si intende come conservazione del risultato del package manager e del processo install, non del contratto attuale di integrazione. R02–R07 rimangono invariati. La fotografia as-is resta evidenza storica, non architettura prescrittiva. Nessun altro task o decisione JS precedente viene modificato automaticamente; riesaminare compatibilità prima di riutilizzare i relativi meccanismi.

## Interpretazioni e punti aperti (non approvati come dettaglio)
- Root minima rappresentata da m, sys/, src/, pkg/; sys/ è interpretata come directory di primo livello. Non si presume state/, bin/, lib/, res/ né symlink globali nella root. La collocazione dello state è aperta, non esclusa in via definitiva.
- link/lib/js e link/lib/so sono l'estensione naturale proposta dello schema v2, con contratto di export/risoluzione da definire. Non decidere ora header, static libraries, risorse o nuove proiezioni. V1 non è standard target; migrazione/compatibilità legacy da valutare separatamente.
- m_CONTEXT_OSARCH non è una variabile di piattaforma ammessa nel nuovo modello. Cross-target, rilevamento, validazione e scelta piattaforma da progettare senza introdurre altre variabili di piattaforma.
- Non assumere scope, profili, identità, istanze, selector current, envelope, variabili o layout state preesistenti. Ruolo/necessità launcher aperti. Conservare solo requisiti e responsabilità decisi.
- Nessuna architettura completa né implementazione autorizzata.

## Stato e confini
Fase specification; fotografia statica iniziale completata; vincoli A01–A10 approvati, architettura completa ancora aperta. Nessuna modifica ai prodotti o test eseguito. Nessuna implementazione autorizzata.

## Relazioni
Root indipendente; nessuna dipendenza formale imposta. Coordinare con [m-os-context-js-libs](../m-os-context-js-libs/task-state.md), [rsudo-deploy](../rsudo-deploy/task-state.md), [m-os-shell-libs](../m-os-shell-libs/task-state.md) e [textedit-app-service](../textedit-app-service/task-state.md). I primi due forniscono rispettivamente evidenze JS e caso shell. Nessuna modifica alle loro decisioni o stato; eventuale dipendenza formale da valutare dopo analisi.

Baseline attiva [v002](baseline-v002.md), [v001](baseline-v001.md) storica; [specifica](task-specification.md); ultimo evento EV-0004. [Fotografia runtime as-is](runtime-as-is-2026-12-09.md) resta riferimento storico. Discussione checkpoint 4: [proposta context/state P01](context-state-proposal-p01.md), stack filesystem+env, state indipendente con default per package e concurrency product-specific; distinzione symlink/hardlink/copy. Proposta non approvata; baseline v002 invariata. Prossimo passo: validare direzione e definire responsabilità, contratti, precedenze e state senza assumere layout legacy.
