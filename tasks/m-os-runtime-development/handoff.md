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
    source_checkpoint: 21
    relation: "context layout and environment proposal at checkpoint 21"
source:
  authority: "Operator request, 2026-12-09; candidate details distinguished from accepted constraints"
  revision: "2026-12-09T14:58:38.473+01:00 / checkpoint 21"
---

# Handoff — m-os — architettura runtime e ambiente di sviluppo

Task task:m-os-runtime-development; phase specification; checkpoint 21; ultimo evento EV-0020. Baseline attiva [v013](baseline-v013.md), [specifica](task-specification.md), [stato](task-state.md), [log](task-log.md). Nessun piano attivo.

## Ultimo risultato
Correzioni esplicite A11–A17: [P02](context-state-proposal-p02.md). Stack nativo scelto dall'utente o context indipendente; nessun resolver/coerenza automatica o generazioni atomiche. State per nome preferito per ora, layout rifiutato, gestione istanze/copie; symlink per default mutabili root; priorità env/CLI; cache fisica con hardlink payload immutabile e state proprio, sviluppo sorgente/build; osarch env senza symlink. P01 storico non prescrittivo. Nessuna modifica o test prodotto.

## Caso d'uso aggiuntivo
[P03 — cache servizio e ownership](service-cache-use-case-p03.md): uso misto con demone dedicato in cache e utente normale dalla root pkg; proposta ownership root dedicata nel caso standard da valutare, distinzione inode/directory/state, state servizio non cancellabile indiscriminatamente. 

## Primitive filesystem
[P04](filesystem-primitives-p04.md): chiarimento operatore, due primitive low-level, creazione symlink lista (assoluti/relativi) e replica ricorsiva directory con hardlink. Non comandi di gestione cache/context; riuso da livelli superiori. Contratti dettagliati e nomi aperti; nessun test o implementazione.

## Portabilità POSIX
A18 approvato: primitive rigorosamente POSIX. [P05](filesystem-primitives-p05.md): unico linkdir -s [-r] / -h proposto, uso sottoinsieme POSIX.1-2017 proposto; scelta e dettagli ancora aperti. Nessuna implementazione/test.

## Utility filesystem
lntree consegnato, CLI definitiva -h/-r/-a obbligatorie ed esclusive; -s eliminata. [Consegna aggiornata](lntree-delivery.md), m-os/main 93295d8626a9fd00fcc4776a73442c1a04165a14. Comando, manuale e test verificati; suite locale PASS, CI e host utente non verificati. Sottoattività conclusa, nessuna implementazione generale autorizzata.

## Replicazione pkg/state
[P07](replicable-pkg-state-p07.md): operatore conferma semantica lntree; symlink relativi da root a var per riutilizzo payload in istanze, var indipendente da predisporre, backup separato. Layout ancora aperto.

## Store e repliche runtime
[P08](package-store-runtime-replicas-p08.md): direzione pkg/ solo store, repliche eseguibili pkgv/ (nome/path aperti), default/provider e selezione state esterni. Catalogo v2 state-map/, materializzato var/ anche v2. Consolidare prima di fissare baseline/layout.

## Livelli package e schema v3
[P09](package-levels-schema-v3-p09.md): A22–A24 approvati. pkg store non eseguibile direttamente, pkgv istanze, pkgc context (nomi/path provvisori). v3 per ogni evoluzione schema, lib js/so, state-map/ dichiarativo invariato, state/ materializzato al posto di var/. V1/v2 semanticamente invariati. Dettagli layout/migrazione aperti; nessuna modifica prodotto autorizzata.

## Materializzazione state
[P10](state-materialization-p10.md): A25 approvato. Store e nuove istanze con default state completo, sette aree sempre presenti, materializzazione integrale mapping file/dir anche non lineari. No hardlink dei dati mutabili o reset di state esistenti. Formato state-map v3 e ruolo default/ ancora da definire.

## State uniforme
[P11](uniform-state-p11.md): A26 approvato. v3 senza default/, state/ anche nel catalogo, state-map/ per mapping/symlink install-time, state/ store template e state/ istanza operativo. Composizione dei dati factory e formato mapping aperti. Nessuna modifica ai prodotti.

## State-map e precedenza
[P12](state-map-catalog-precedence-p12.md): A27 approvato. Coppie sorgente relativa root/, destinazione relativa state/; rimozione sorgente e sostituzione symlink relativo in installazione. Catalogo state/ autorevole, nessun recupero/merge payload, preparatore responsabile default. Serializzazione e target mancanti aperti. Nessuna modifica prodotto.

## Revisione state-map
[P13](state-map-triples-format-p13.md): A28 approvata, state-map a terne con precedenza per mapping, sostituisce la precedenza esclusiva del catalogo di A27/P12. Proposta r/s, intero oggetto e fallback se uno solo presente, file TSV con path testuali esclusi NUL/TAB/CR/LF. Formato, flag concreti e trattamento oggetti mancanti da approvare. Nessuna modifica prodotto.

## Contratto state-map approvato
[P14](state-map-contract-p14.md): A29 consolida P13 e slash finale. TSV, r/s, unico oggetto disponibile, intero albero senza merge, path testuali esclusi NUL/TAB/CR/LF, destinazione con slash per creazione directory se entrambi assenti; altrimenti errore. Nessuna scelta di principio residua sul mapping; dettagli minori parsing e mappe incompatibili da precisare. Nessuna modifica prodotto autorizzata.

## Context proposto
[P15](context-selection-environment-p15.md): pkgc/<nome>/{pkg,provider,bin,lib,env}, selezione istanze/provider via symlink, proiezioni preparate, default ordinario, env context vs applicativo, stack nativo e context indipendente da base nota. Nomi/path, bootstrap ripetuto, costruzione istanze, integrazione lingue e CLI ancora da definire. Proposta non approvata; baseline v013 invariata. Nessuna modifica prodotto.

## Next
Definire responsabilità e layout minimali dei tre scenari package normale/cache privata/sviluppo, contratto pkg_integrate, state/context/osarch, mk coerente. Non introdurre nuovi path root o protezioni speculative. Considerare i limiti intrinseci degli hardlink senza sistemi aggiuntivi. Layout state e API non approvati, nessuna implementazione autorizzata.
