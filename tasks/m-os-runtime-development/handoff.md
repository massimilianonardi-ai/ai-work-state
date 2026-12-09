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
    source_checkpoint: 9
    relation: "filesystem command approval and conditional implementation at checkpoint 9"
source:
  authority: "Operator request, 2026-12-09; candidate details distinguished from accepted constraints"
  revision: "2026-12-09T12:43:02+01:00 / checkpoint 9"
---

# Handoff — m-os — architettura runtime e ambiente di sviluppo

Task task:m-os-runtime-development; phase specification; checkpoint 9; ultimo evento EV-0009. Baseline attiva [v005](baseline-v005.md), [specifica](task-specification.md), [stato](task-state.md), [log](task-log.md). Nessun piano attivo.

## Ultimo risultato
Correzioni esplicite A11–A17: [P02](context-state-proposal-p02.md). Stack nativo scelto dall'utente o context indipendente; nessun resolver/coerenza automatica o generazioni atomiche. State per nome preferito per ora, layout rifiutato, gestione istanze/copie; symlink per default mutabili root; priorità env/CLI; cache fisica con hardlink payload immutabile e state proprio, sviluppo sorgente/build; osarch env senza symlink. P01 storico non prescrittivo. Nessuna modifica o test prodotto.

## Caso d'uso aggiuntivo
[P03 — cache servizio e ownership](service-cache-use-case-p03.md): uso misto con demone dedicato in cache e utente normale dalla root pkg; proposta ownership root dedicata nel caso standard da valutare, distinzione inode/directory/state, state servizio non cancellabile indiscriminatamente. 

## Primitive filesystem
[P04](filesystem-primitives-p04.md): chiarimento operatore, due primitive low-level, creazione symlink lista (assoluti/relativi) e replica ricorsiva directory con hardlink. Non comandi di gestione cache/context; riuso da livelli superiori. Contratti dettagliati e nomi aperti; nessun test o implementazione.

## Portabilità POSIX
A18 approvato: primitive rigorosamente POSIX. [P05](filesystem-primitives-p05.md): unico linkdir -s [-r] / -h proposto, uso sottoinsieme POSIX.1-2017 proposto; scelta e dettagli ancora aperti. Nessuna implementazione/test.

## Utility filesystem
[P06](filesystem-primitives-p06.md): P05 approvata salvo nome. lntree ha conflitti esterni verificati; implementazione condizionata al nome e quindi non iniziata. Alternativa m-lntree proposta. Destinazione m-os/main sys/bin verificata; dopo conferma del nome, implementare e verificare solo l'utility, non la riprogettazione complessiva.

## Next
Definire responsabilità e layout minimali dei tre scenari package normale/cache privata/sviluppo, contratto pkg_integrate, state/context/osarch, mk coerente. Non introdurre nuovi path root o protezioni speculative. Considerare i limiti intrinseci degli hardlink senza sistemi aggiuntivi. Layout state e API non approvati, nessuna implementazione autorizzata.
