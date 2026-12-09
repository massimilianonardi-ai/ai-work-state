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

# Specifica — m-os — architettura runtime e ambiente di sviluppo

Stato: draft; requisiti di origine operatore, criteri di verifica e questioni tecniche proposti. Non approvata per implementazione.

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

## Contratto da definire
- Runtime installato: layout, path di ricerca e relativa precedenza, environment e state, risoluzione/compatibilità delle versioni, ciclo di vita e responsabilità di pkg/context/mk/launcher.
- Runtime dev: selezione di sorgenti locali e dipendenze installate, eventuali prodotti di build, separazione dello state mutabile, ereditarietà, isolamento e ripristino. Nessun meccanismo specifico è ancora selezionato.
- Integrazione linguaggi: shell (comandi e librerie), JS (Node/Electron/browser e viste native da coordinare con task esistente), Java (classpath/module path, build), C/C++ (header, linker, loader e build). Toolchain e interfaccia CLI da accertare.

## Use case e accettazione proposti
| ID | Scenario | Verifica osservabile |
| --- | --- | --- |
| UC1 | Avvio installato | Selezionare pacchetto pkg esistente; comando e librerie risolti correttamente, preservazione del risultato del processo install; interfacce legacy non assunte. |
| UC2 | Sviluppo shell m-rsudo | Clone indipendente sotto src; avvio da sorgenti con dipendenze pkg; edit di una funzione e secondo run riflettono il cambiamento senza release/install. |
| UC3 | Sviluppo JS | Eseguire app e libreria dai sorgenti con dipendenze pkg; modifica locale osservabile; verificare risoluzione nei runtime pertinenti. |
| UC4 | Java | Build e run/test con dipendenze pkg e output locale; modifica e rebuild osservabili. |
| UC5 | C/C++ | Compilazione/link/run/test con header e librerie pkg; modifica e rebuild locale; loader risolve la dipendenza prevista. |
| UC6 | Switch e isolamento | Alternare dev/installato; misurare path, versioni e stato prima/dopo; nessuna scrittura a pkg, catalogo, configurazione o state installato non autorizzata; nessun residuo nella sessione originaria. |
| UC7 | Errore di dipendenza | Dipendenza mancante/incompatibile produce diagnostica chiara senza modifiche persistenti implicite. |

## Questioni da investigare
Inventario as-is disponibile; ridefinire semantica state, context e osarch da zero; responsabilità mk prima del disegno di dettaglio, integrazione pkg e ruolo launcher; confini isolamento di processo e state applicativo; multi-repo e dipendenze dev simultanee; compatibilità e gestione artefatti. Definire cosa è invariato e cosa è adattato dal dev. Distinguere runtime da build-time. Scelta tra alternative solo dopo ispezione; niente architetture introdotte per convenienza dell'assistente.

## Gate
Prima specifica e inventario; poi proposta architetturale completa con responsabilità, contratti, tradeoff e verifiche. Separata approvazione dell'architettura e autorizzazione alla modifica dei prodotti. Nessun test eseguito in questa registrazione.
