# Context e loadlib — modello concettuale

Task: `task:m-os-shell-libs` · 2026-12-03 · checkpoint 17 · Specification/refinement.

Descrive i confini di responsabilità e le ipotesi da approfondire; il nuovo context non è ancora progettato né implementato.

Authority: **consolidated** = operator-confirmed direction/constraint; **observed** = source or recorded test evidence; **proposal** = not yet approved; **open** = needs decision/evidence. Code baseline: [m-os/main d7c39210](https://github.com/massimilianonardi-ai/m-os/tree/d7c392109467921a7153ddfedfada4094f541255). See [index](README.md) and [chronology](task-log.md).

## Situazione osservata

- [m.environment.lib.sh](https://github.com/massimilianonardi-ai/m-os/blob/d7c392109467921a7153ddfedfada4094f541255/sys/lib/m.environment.lib.sh): loadlib aggiunge .lib.sh sotto m_LIB_DIR; loadsyslib sotto m_SYS_LIB_DIR; PATH di sistema configurato dopo core.
- [core.lib.sh](https://github.com/massimilianonardi-ai/m-os/blob/d7c392109467921a7153ddfedfada4094f541255/sys/lib/core.lib.sh): carica context, inizializza profili/state e context, esegue sorgenti env.
- [context.lib.sh](https://github.com/massimilianonardi-ai/m-os/blob/d7c392109467921a7153ddfedfada4094f541255/sys/lib/context.lib.sh): carica dipendenze tramite loadsyslib; seleziona concreti, verifica collisioni, pubblica bin e lib/sh su PATH e Java su CLASSPATH; v1 lib/sh, v2 link/lib/sh. Non esiste oggi la nuova sintassi dir/libsubdir.
- Il task [m-os-context-js-libs](../m-os-context-js-libs/task-state.md) ha requisiti/direzione JS propri (JS_PATH, viste native, package v2); coordinarli, non annullarli.

## Separazione proposta

```mermaid
flowchart TD
  A["Script gestito"] --> B["context: selezione risorse"]
  A --> C["loadlib: caricamento"]
  B --> D["Filesystem: PATH / viste"]
  D --> E["Dot nativo"]
  C --> E
  C --> F["Stream: binding esplicito"]
  F --> G["Funzione sorgente incorporata"]
```

Fisico, esempio illustrativo (non API esistente):

```sh
context dir="$m_SYS_LIB_DIR/pkg" || return 1
loadlib pkg-install.lib.sh || return 1
```

Un wrapper minimo candidato: `loadlib() { . "$@"; }`. Non garantisce equivalenza esatta a dot: funzione con propri parametri posizionali, differenze di assegnazioni, errori special builtin e return. Il numero di argomenti, la propagazione dei codici, le librerie mancanti, le opzioni e la semantica della ripetizione vanno definiti e testati. Non aggiungere implicitamente .lib.sh se si sceglie il nome esatto: decisione aperta.

Il dot cerca su PATH solo nomi privi di slash. `pkg/pkg-install.lib.sh` non effettua quella ricerca. Se si conserva gerarchia, context può pubblicare la sottodirectory o una vista; tutte le basename delle librerie di sistema censite sono distinte. Non serve cambiare context a ogni caricamento se le directory sono già attive. Valutare lookup per nome vs path esplicito, namespace, precedenze e collisioni anche con eseguibili.

## Bootstrap

```text
m (dot runtime + environment)
    -> definizione loader
    -> disponibilità minima librerie di sistema
    -> core/context e dipendenze
    -> inizializzazione contesto completo
```

L'ordine proposto evita il ciclo: context non può risolvere le librerie necessarie alla propria inizializzazione se ancora indisponibile. Attualmente environment carica core prima dell'inserimento PATH; correggere l'ordine o predisporre un livello minimo. Dot iniziali e prologo . m_RUNTIME_LIB restano eccezioni proposte. Vedere censimento e migrazione.

## Domande da chiudere ripartendo dagli obiettivi

| ID | Questione |
|---|---|
| C-01 | Cos'è un context: configurazione dichiarativa, selezione di risorse, stato process-local, gestione di profili o combinazione? |
| C-02 | Risorse da gestire: directory, comandi, librerie shell/Java/JS, versioni, profili, environment, provider e dipendenze. Separare obblighi da caratteristiche ereditate. |
| C-03 | Identità di package/concreti, namespace, precedenza, collisioni, sicurezza del PATH, sostituzione/aggiunta/reset/isolamento e reversibilità. |
| C-04 | Context di bootstrap minimo, ordine di inizializzazione e confini con pkg/state/runtime/launcher/mk. |
| C-05 | Portabilità di un riferimento logico rispetto a un percorso fisico; formato e semantica dei parametri pubblici. |
| C-06 | Differenza tra disponibilità di una libreria e funzioni già caricate: cambiare context non scarica le definizioni precedenti. |
| C-07 | Cosa fanno le chiamate context nello script iniettato? Vedere [stream injection](stream-injection.md). |

Il caso statico streaming **non deve** replicare la risoluzione fisica di context; il binding è deciso dal preparatore. La vista logica del ricevente è eventuale solo per una modalità dinamica. Non trasformare questa ipotesi in requisito obbligatorio.
