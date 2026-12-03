# Decisioni, vincoli e alternative

Task: `task:m-os-shell-libs` · 2026-12-03 · checkpoint 17 · Specification/refinement.

Registro sintetico delle scelte con provenienza; gli identificatori seguenti sono introdotti a fini di tracciabilità e non rappresentano nuove approvazioni.

Authority: **consolidated** = operator-confirmed direction/constraint; **observed** = source or recorded test evidence; **proposal** = not yet approved; **open** = needs decision/evidence. Code baseline: [m-os/main d7c39210](https://github.com/massimilianonardi-ai/m-os/tree/d7c392109467921a7153ddfedfada4094f541255). See [index](README.md) and [chronology](task-log.md).

## Consolidato

| ID | Decisione / vincolo | Origine |
|---|---|---|
| D-01 | Un'unica interfaccia pubblica di caricamento gestito, loadlib, per il codice m-os e package di nostra produzione. Fisicamente wrapper del dot, nello stream dispatch di sorgenti incorporati. | EV-0004 / cp12 |
| D-02 | Dot nativo resta disponibile per sorgenti fisici, bootstrap, configurazioni e script esterni. Supporto generale del dot nello stream differito; alias del dot troppo fragile, parser non obbligatorio per main. | EV-0003–0004 / cp11–12 |
| D-03 | Riprogettare context da zero, usando il codice attuale come evidenza e non come architettura vincolante. | EV-0007 / cp15 |
| D-04 | Injection esplicita: chi prepara lo stream determina file/librerie/versioni e dipendenze disponibili, senza ricerca automatica o interpretazione preventiva dello script. Anche foo 1.3 dichiarato mentre lo script richiede 1.2 è responsabilità del preparatore. | EV-0008 / cp16; contratto storico m-core |
| D-05 | Conservare emissione progressiva: niente staging su file temporanei, niente buffering integrale, nessuna dipendenza da m-os installato nel ricevente per il caso base. Riutilizzare codice collaudato salvo motivazione concreta. | task:m-os-bootstrap, EV-0001, EV-0004 |
| D-06 | Trattare distintamente l'effetto di context sul loader streaming e quello delle chiamate context presenti nello script. | EV-0007–0008 |

## Proposte e alternative

| Opzione | Stato / motivazione |
|---|---|
| context seleziona le directory/risorse, loadlib esegue | Proposta dell'utente cp14, direzione promettente; sintassi, priorità e portata non definite |
| Una chiamata context per ogni loadlib | Non necessaria se le risorse sono già visibili; valutare gruppi e contesto iniziale stabile |
| Nomi di file esatti con suffisso, ricerca PATH | Proposta; evita duplicare risoluzione e mantiene dot nativo; slash e collisioni da risolvere |
| Sostituire tutti i dot indiscriminatamente | Da evitare: bootstrap non può dipendere dal loader ancora non definito, env non sono necessariamente librerie |
| Alias . o funzione .() come fondamento | Scartato come base portabile, vedi ricerca |
| Parser proprietario | Sconsigliato; parser esistenti da valutare solo per futuro supporto generale |
| File temporanei o staging | Esclusi dal caso base concordato |
| Context streaming completamente emulato | Non richiesto dal contratto statico; rischia di duplicare sistema fisico |
| Context nello script sempre no-op | Aperto, non approvato; può alterare semantica |
| Varianti incorporate con dispatch dinamico | Opzione aggiuntiva proposta |
| Sorgenti recuperati on demand | Ricerca futura, dipende da accesso/trasporto; nessuna decisione di implementazione |

Le decisioni D-01–06 sono requisiti/direzioni, non approvazione della firma definitiva, del modello context o della migrazione. Non modificare decisioni JS separate senza esplicita revisione. L'ordine della ricerca futura non costituisce una dipendenza del task base.
