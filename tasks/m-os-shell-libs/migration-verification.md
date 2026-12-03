# Migrazione e verifica — piano preliminare

Task: `task:m-os-shell-libs` · 2026-12-03 · checkpoint 17 · Specification/refinement.

Deriva dal censimento e dalle scelte consolidate. Sequenza e scenari candidati, non piano di implementazione approvato.

Authority: **consolidated** = operator-confirmed direction/constraint; **observed** = source or recorded test evidence; **proposal** = not yet approved; **open** = needs decision/evidence. Code baseline: [m-os/main d7c39210](https://github.com/massimilianonardi-ai/m-os/tree/d7c392109467921a7153ddfedfada4094f541255). See [index](README.md) and [chronology](task-log.md).

## Inventario di riferimento

[Censimento completo con righe](loader-census-d7c39210.md) al commit d7c39210.

| Area | Caricamenti ordinari loadsyslib |
|---|---:|
| sys/bin | 8 |
| core/context | 7 |
| pkg/facility | 10 |
| pkg | 35 |
| adapter repository | 12 |
| Totale (31 file) | 72 |

47 dot attivi nei sorgenti censiti (inclusi hook zsh inattivi nel bootstrap): 20 bootstrap/hook, 17 prologhi m_RUNTIME_LIB, 2 implementazioni loader, 4 core/configurazione, 4 adapter dinamici. Zero call site ordinari loadlib. Test/workflow: 62 dot, 37 loadsyslib, 2 loadlib. File m (Copia) separato (6 dot); codice generato separato. Analisi lessicale statica, non tracciamento di eval o package esterni. Consultare inventario per classificazione puntuale.

## Sequenza candidata

| Passo | Intervento | Condizione di uscita |
|---|---|---|
| 1 | Definire obiettivi/use case di context da zero; distinguere runtime, pkg, state, launcher/mk | Confini e scenari approvati |
| 2 | Definire risoluzione, nome esatto o altro, precedenze, gestione versioni e PATH | Contratto e decisioni presentati |
| 3 | Progettare bootstrap minimo e loadlib comune | Nessun ciclo di dipendenze; prologhi compatibili |
| 4 | Definire stream statico e policy context nello script | Binding esplicito mantenuto; contesto non emulato implicitamente |
| 5 | Presentare sintesi architetturale completa, strategia migrazione e test | Approvazione prima di codice |
| 6 | Migrare 72 call site ordinari, 4 dot adapter, loader e generatore | Unico loader gestito, eccezioni dot documentate |
| 7 | Aggiornare CI, manuali, documentazione e consumer autorizzati | Test e interfacce allineati |
| 8 | Validare quattro modalità exec/lib/shell/stream, context e pkg | Evidenza reale e limiti dichiarati |

Non sostituire ogni dot: m, runtime-loader e prologo standard restano fisici o no-op /dev/null; hook/configurazioni/state env sono sourcing, non necessariamente librerie gestite. Adattare le due implementazioni fisiche e le funzioni generate. Migrazione loadsyslib: rimozione definitiva o compatibilità transitoria da decidere. Adattatori dinamici: vecchi percorsi m_LIB_DIR/sys/sh in pkg-catalog:52 e pkg-install:36; preservare validazione e subshell, verificare eventuali link dell'installazione. Test vecchi citano base e core in path non presenti nel tree. Non dedurre fallimenti runtime senza eseguirli.

## Use case e controlli candidati

| ID | Azione | Risultato osservabile previsto |
|---|---|---|
| V-01 | Bootstrap nuovo m e shell/comando fisico con PATH pulito | Librerie di sistema risolvibili prima di context, prologo stabile |
| V-02 | Attivare due contesti package/directory; caricare stessa basename | Precedenza/versione e collisioni conformi al contratto; nessuna perdita di stato non prevista |
| V-03 | Stesso script gestito, una volta fisico e una volta stream con binding esplicito | Sorgenti dichiarati eseguiti, senza m-os nel ricevente; risultati equivalenti per il contratto concordato |
| V-04 | Dichiarare foo 1.3, script richiede context foo 1.2 | Se lo script raggiunge loadlib, il binding statico resta 1.3; effetto context secondo policy scelta |
| V-05 | Libreria mancante, doppio nome, argomenti, return, ripetizione | Errori e semantica documentati su sh/dash/bash/ash; niente fallback inatteso |
| V-06 | Producer invia comando, lascia stdin aperto finché ricevente segnala STARTED, poi continua | Esecuzione prima di EOF e continuazione; nessuno staging del generatore |
| V-07 | Selezionare adapter A e B con funzioni omonime | Isolamento dei subshell e status preservati, senza sovrascrittura indesiderata |
| V-08 | Chiamate context con effetti host in ricevente con/senza m-os | Comportamento esplicito concordato, non falso successo |
| V-09 | Solo se approvato B: switch fra due varianti dichiarate | Dispatch corretto al runtime, errore per variante non disponibile |
| V-10 | Solo se approvato C: richiesta on demand permessa e non permessa | Risposta/status/framing, errori e separazione trasporto, nessuna ricerca arbitraria |

Prove esistenti del task bootstrap sono evidenza storica della primitiva, non acceptance della riprogettazione. Nessun test nuovo oggi; dipendenze da piattaforme e package consumer da definire. Estendere test nativi dot per garantire compatibilità fisica; non cancellarli solo perché il codice gestito migra a loadlib.
