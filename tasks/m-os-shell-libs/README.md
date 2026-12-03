# m-os shell library loading & context — dossier di progettazione

Task: `task:m-os-shell-libs` · checkpoint 17 · 2026-12-03

Obiettivo: riprogettare context da zero e uniformare il caricamento delle librerie shell per filesystem e stream injection. Questo dossier conserva le riflessioni e le scelte maturate ai checkpoint 9–16; non costituisce approvazione della specifica completa o ordine di implementazione.

| Documento | Contenuto |
|---|---|
| [Decisioni e vincoli](decisions.md) | Scelte consolidate, motivazioni, alternative scartate, ricerca differita |
| [Modello context e loadlib](context-loadlib.md) | Separazione risoluzione/caricamento, bootstrap, PATH, semantica fisica e logica |
| [Stream injection](stream-injection.md) | Contratto esplicito, doppio ruolo di context, comandi statici/dinamici, trasporto |
| [Dot nativo e parser POSIX](native-dot-research.md) | Portabilità, alias, parser esistenti, limiti e ricerca futura |
| [Censimento](loader-census-d7c39210.md) | Tutti i call site rilevati sul main d7c39210, classificazione, CI e limiti |
| [Migrazione e verifiche](migration-verification.md) | Sequenza proposta, rischi, scenari osservabili e decisioni da chiudere |

## Stato e ripresa

- [Stato canonico](task-state.md), [specifica di lavoro](task-specification.md), [cronologia](task-log.md), [handoff](handoff.md).
- Baseline codice: [m-os/main d7c39210](https://github.com/massimilianonardi-ai/m-os/tree/d7c392109467921a7153ddfedfada4094f541255); riferimento storico [m-core generator](https://github.com/massimilianonardi-ai/m-core/blob/9c8e36e45e3b405f763c770c7b6d4cfeac93dab1/lib/sys/sh/loadlib-inject-stream.lib.sh).
- Nessun sorgente prodotto modificato; nessun nuovo test eseguito per questo consolidamento. Direzione approvata, fase specification. Nessuna baseline architetturale definitiva.
- I documenti sono nel task, non nel repository prodotto, su richiesta dell'utente; saranno riferimenti per la futura documentazione di prodotto dopo l'approvazione del progetto.
