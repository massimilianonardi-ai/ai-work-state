# Livelli package e schema v3 — P09

Checkpoint 15. Baseline v008, A22–A24. [P08](package-store-runtime-replicas-p08.md) consolidata: pkg store, pkgv instance, pkgc context. Nomi pkgv/pkgc e collocazioni provvisori.

## Delta di schema
| Elemento | v2 | v3 |
| --- | --- | --- |
| link/lib/sh, link/lib/java | presenti | invariati |
| link/lib/js, link/lib/so | non previsti | introdotti |
| dichiarazione mapping | state-map/ | state-map/ |
| proiezione materializzata | var/ | state/ |

Ogni modifica al contratto del catalogo in v3; v1/v2 rimangono semanticamente invariati. Normali aggiornamenti del contenuto compatibili non equivalgono a revisione di schema. Distinguere schema del catalogo da processo di materializzazione. Store e istanze mantengono la geometria relativa root/state. Proposta tecnica da consolidare: store contiene software e inizializzazione factory, senza associazione allo state attivo; istanza replica il payload immutabile con lntree -h e predispone state/ indipendente o collegato allo state selezionato. Nessun hardlink dei file mutabili. Esempio concettuale root/conf -> ../state/conf (profondità appropriata). La struttura concreta di state/ nello store, inizializzazione, default/ factory, backup/migrazione e distinzione proiezione vs dati effettivi restano da definire. Context esporta istanze, non lo store; nessuna risoluzione automatica delle collisioni.

Nessuna modifica ai prodotti o test. Il task principale rimane specification.
