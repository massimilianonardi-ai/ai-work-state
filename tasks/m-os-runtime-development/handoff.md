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
    source_checkpoint: 15
    relation: "three package levels and v3 schema decisions at checkpoint 15"
source:
  authority: "Operator request, 2026-12-09; candidate details distinguished from accepted constraints"
  revision: "2026-12-09T13:44:37.339+01:00 / checkpoint 15"
---

# Handoff — m-os — architettura runtime e ambiente di sviluppo

Task task:m-os-runtime-development; phase specification; checkpoint 15; ultimo evento EV-0014. Baseline attiva [v008](baseline-v008.md), [specifica](task-specification.md), [stato](task-state.md), [log](task-log.md). Nessun piano attivo.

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

## Next
Definire responsabilità e layout minimali dei tre scenari package normale/cache privata/sviluppo, contratto pkg_integrate, state/context/osarch, mk coerente. Non introdurre nuovi path root o protezioni speculative. Considerare i limiti intrinseci degli hardlink senza sistemi aggiuntivi. Layout state e API non approvati, nessuna implementazione autorizzata.
