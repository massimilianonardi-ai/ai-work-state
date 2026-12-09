# Context/state — correzione P02

Checkpoint 5. Decisioni registrate nella [baseline v003](baseline-v003.md). [P01](context-state-proposal-p01.md) resta storico; sono esplicitamente respinti § P01 sulla fusione coerente/risoluzione collisioni e generazioni atomiche, e il layout state ivi illustrato.

## Modello concettuale aggiornato
- Context: default bin/env, stack ordinario di dir/env oppure context indipendente; le librerie estendono l'idea secondo semantica nativa. Nessuna protezione automatica contro combinazioni volute dall'utente. Contratti di caricamento e gestione disattivazione da definire.
- State: selezione separata dal software, default per nome package preferito per ora. Gestione manuale copie/istanze; struttura aperta. Symlink obbligatori per state di default nella root del pkg; launcher usa prima meccanismi nativi del prodotto.
- Cache fisica alternativa: directory reali replicate; file immutabili hardlink al payload; percorsi state indipendenti in cache, non link alla produzione. Nessuna copia di payload se possibile, nessun pkg fittizio. Eliminazione della cache elimina lo state effimero. Sorgenti e build possono essere integrati secondo stesso modello: sorgenti reali editabili, artefatti build in cache. Verificare limiti hardlink come in baseline; non introdurre sync complessa.
- Piattaforma corrente definita in env caricato indirettamente da m; nessun symlink osarch. No pubblicazione atomica/generazioni per context.

## Prossimo passo
Definire responsabilità e layout minimali per i tre casi: pacchetto installato normale, pacchetto con cache privata e progetto in sviluppo; in particolare contratto pkg_integrate per state/export/env. Discutere layout state e context prima di fissarlo. Nessuna architettura completa approvata, nessuna implementazione/test.
