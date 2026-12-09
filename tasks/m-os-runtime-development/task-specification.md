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

# Specifica iniziale — m-os — architettura runtime e ambiente di sviluppo

Stato: draft; requisiti di origine operatore, criteri di verifica e questioni tecniche proposti. Non approvata per implementazione.

## Requisiti espliciti
- R01: preservare il risultato raggiunto da pkg e pkg install; pacchetti materializzati e gestiti da pkg, non pseudo-pacchetti manuali.
- R02: definire prima un contratto di runtime comune: ricerca comandi/librerie/risorse, variabili di environment, variabili e percorsi di state, selezione e risoluzione delle dipendenze.
- R03: repository Git indipendenti sotto src/<repo-in-sviluppo>, senza release o installazione artificiale per test.
- R04: esecuzione direttamente dai sorgenti quando applicabile, dipendenze installate via pkg, modifiche immediatamente utilizzabili (per compilati dopo build locale).
- R05: build, compilazione, test e run integrati nel sistema corrente, senza modificarne l'installazione e lo stato condiviso/persistente.
- R06: passaggio semplice e reversibile tra sviluppo e installato.
- R07: supportare almeno shell, JavaScript, Java, C/C++.

## Contratto da definire
- Runtime installato: layout, path di ricerca e relativa precedenza, environment e state, risoluzione/compatibilità delle versioni, ciclo di vita e responsabilità di pkg/context/mk/launcher.
- Runtime dev: selezione di sorgenti locali e dipendenze installate, eventuali prodotti di build, separazione dello state mutabile, ereditarietà, isolamento e ripristino. Nessun meccanismo specifico è ancora selezionato.
- Integrazione linguaggi: shell (comandi e librerie), JS (Node/Electron/browser e viste native da coordinare con task esistente), Java (classpath/module path, build), C/C++ (header, linker, loader e build). Toolchain e interfaccia CLI da accertare.

## Use case e accettazione proposti
| ID | Scenario | Verifica osservabile |
| --- | --- | --- |
| UC1 | Avvio installato | Selezionare pacchetto pkg esistente; comando e librerie risolti correttamente, compatibilità del flusso attuale. |
| UC2 | Sviluppo shell m-rsudo | Clone indipendente sotto src; avvio da sorgenti con dipendenze pkg; edit di una funzione e secondo run riflettono il cambiamento senza release/install. |
| UC3 | Sviluppo JS | Eseguire app e libreria dai sorgenti con dipendenze pkg; modifica locale osservabile; verificare risoluzione nei runtime pertinenti. |
| UC4 | Java | Build e run/test con dipendenze pkg e output locale; modifica e rebuild osservabili. |
| UC5 | C/C++ | Compilazione/link/run/test con header e librerie pkg; modifica e rebuild locale; loader risolve la dipendenza prevista. |
| UC6 | Switch e isolamento | Alternare dev/installato; misurare path, versioni e stato prima/dopo; nessuna scrittura a pkg, catalogo, configurazione o state installato non autorizzata; nessun residuo nella sessione originaria. |
| UC7 | Errore di dipendenza | Dipendenza mancante/incompatibile produce diagnostica chiara senza modifiche persistenti implicite. |

## Questioni da investigare
Inventario reale dei path e variabili; semantica state e profili, context, mk, pkg e launcher; confini isolamento di processo e state applicativo; multi-repo e dipendenze dev simultanee; compatibilità e gestione artefatti. Definire cosa è invariato e cosa è adattato dal dev. Distinguere runtime da build-time. Scelta tra alternative solo dopo ispezione; niente architetture introdotte per convenienza dell'assistente.

## Gate
Prima specifica e inventario; poi proposta architetturale completa con responsabilità, contratti, tradeoff e verifiche. Separata approvazione dell'architettura e autorizzazione alla modifica dei prodotti. Nessun test eseguito in questa registrazione.
