---
id: "task:m-os-runtime-development"
subject: "Fotografia runtime as-is"
status: static_analysis
source:
  m-os: "7a0c9de351bb9f1bb72850445c62890608db736a"
  m-mk: "9475f8a1785772532becd4f877f243c26ab1a2a6"
  checkpoint: 2
---

# m-os — Fotografia dell'architettura runtime attuale

Analisi statica di sorgenti e manuali alle revisioni [m-os](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/README.md) e [m-mk](https://github.com/massimilianonardi-ai/m-mk/blob/9475f8a1785772532becd4f877f243c26ab1a2a6/README.md). Non è un dump di una installazione reale né un progetto to-be; nessun test eseguito. Le viste derivabili possono mancare prima della materializzazione. Catalogo effettivo, provider, default, stato host e versioni installate non osservati. Inventario dei contratti principali, non di ogni variabile privata o facility specifica.

## 1. Struttura

```text
m_ROOT/
  m                       bootstrap
  bin/sys/                comandi tecnici
  bin/sys-<osarch>/       comandi tecnici platform-specific
  bin/sys-osarch          selettore
  bin/ext/                proiezioni default dei package generici
  bin/ext-<osarch>/       proiezioni default dei package di piattaforma
  bin/ext-osarch          selettore
  bin/ai-<osarch>/        root/selector legacy predisposto da osarch update
  bin/ai-osarch
  lib/sys/sh/             core, base, context, store, registry, pkg/*
  res/sys/{manual,lang}/  risorse tecniche
  pkg/                    store gestito da pkg
  state/                  stato persistente e derivato
  src/                    root esportata, nessuna selezione automatica
```

Concreto reale pkg/<name>@<version>[!<osarch>] ; selettori pkg/<name>[!<osarch>] verso concreto default. v1: root, cmd, link/<cmd>, lib/sh, lib/java. v2: root, schema, link/bin (diretto a payload oppure cmd wrapper), link/target/<cmd>, link/lib/sh, link/lib/java. Opzionali env, dependency, repository, facility, facility-cmd/env/service, default, var; presenza per definizione. La proiezione pubblica è in bin/ext[-<osarch>], non una copia del payload. [bootstrap](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/m), [osarch](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/bin/sys/osarch), [integration](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/lib/sys/sh/pkg/pkg-integration.lib.sh).

## 2. Environment

| Variabili | Origine / semantica |
| --- | --- |
| m_BOOTSTRAP_BIN, m_ROOT | Percorso fisico di m e sua directory; export readonly nel bootstrap |
| m_BIN_DIR, m_BIN_SYS_DIR, m_BIN_SYS_OSARCH_DIR, m_BIN_EXT_DIR, m_BIN_EXT_OSARCH_DIR | Directory comandi e selector |
| m_LIB_DIR, m_PKG_DIR, m_RES_DIR, m_SRC_DIR, m_STATE_DIR | Root tecniche, pkg, risorse, sorgenti e state |
| m_LANG_DIR, m_LANG_CURRENT_DIR, m_LANG_FALLBACK_DIR, m_LANGUAGE_FALLBACK, m_TEXT_ENCODING | Localizzazione; en_US e UTF-8 baseline |
| PAGER, m_LOG_LEVEL | pager e logging |
| m_OSARCH_OS, m_OSARCH_ARCH, m_OSARCH | Piattaforma host rilevata da osarch.lib.sh quando caricata |
| m_CONTEXT_SYSTEM_PROFILE, m_CONTEXT_USER_IDENTITY, m_CONTEXT_LOCALE, m_CONTEXT_OSARCH | Selezioni process-local; target osarch distinto dall'host |
| m_CONTEXT_PACKAGES, m_CONTEXT_PROVIDER_PINS | Concreti selezionati e pin |
| m_CONTEXT_PATH_PREFIX, m_CONTEXT_CLASSPATH_PREFIX, m_CONTEXT_CLASSPATH_HOST_SET | Blocchi di ricerca posseduti da context e indicatore per reset |
| m_CONTEXT_ENVELOPE, m_CONTEXT_ENVELOPE_VALIDATED | Record dati ereditato, verificato con root, UID, registry e selezioni |
| m_STATE_SYS_DIR, m_STATE_USER_DIR | Root effettive system/user risolte da context; non readonly globalmente |
| PATH, CLASSPATH | Ricerca eseguibili/source e Java; context modifica solo blocchi propri |
| HOME | Invariato dal bootstrap come regola generale; launcher lo risolve per package e state instance |
| m_ENV_DO_NOT_OVERRIDE | Override una tantum dei valori in ingresso per il target, non cambia state resolution |
| m_PKG_LAUNCH_CONTEXT, m_PKG_LAUNCH_STATE_INSTANCE | Controllo interno launcher per srv system-service, consumati |
| m_GLOBAL_ENV_GENERATION | Coerenza snapshot globale generic/platform; generata da pkg-provider |
| m_MK_CALLER_PATH/HOME/HOME_DEFINED, m_MK_ACTIVE_CONTEXT, m_MK_DEPENDENCY_CHAIN, m_MK_WATCH_TRIGGER | Interni di mk: preservazione ambiente caller, recursion/context/watch |

Readonly shell non equivale a protezione immutabile in processi figli. m_COMMAND_BIN è ritirata; pkg_launch_root è locale alla valutazione env, non API export. Variabili specifiche facility (es. JAVA_HOME se dichiarata) non sono contratto uniforme del bootstrap. [m](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/m), [context](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/lib/sys/sh/context.lib.sh), [launcher](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/lib/sys/sh/pkg/pkg-launch.lib.sh), [provider](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/lib/sys/sh/pkg/pkg-provider.lib.sh), [mk](https://github.com/massimilianonardi-ai/m-mk/blob/9475f8a1785772532becd4f877f243c26ab1a2a6/lib/mk.lib.js).

## 3. State

state-path <system|user> <sys|ai|pkg> <identity> <conf|data|home|cache|log|run|tmp> [instance].
Risolve, valida e stampa, non crea directory. Instance solo pkg, identity@!instance.
- System: state/system/profile/<profile>/<owner>/<identity>/<area>. Registry .inventory (checkout baseline main, unico profilo main). system/current è selector globale legacy distinto da profilo locale.
- User logico: state/user/<identity>/<owner>/<identity>/<area> (prima identity utente, seconda componente). Default utente logico default, distinto da UID POSIX. Eventuale user/current è legacy.
- Store account: state/<effective-UID>/context/{defaults,preset.<name>}; ownership, permessi, lock, scrittura atomica. Non è lo stato dell'utente logico. Root su checkout non root-owned non usa default persistiti insicuri.
- state/system/profile/<profile>/sys/pkg/conf/catalog; .../sys/pkg/cache/catalog (checkout cache Git); .../sys/pkg/tmp/install2-<pid> (staging).
- .../sys/pkg/conf/provider/default/<facility>; .../pkg/<consumer>/conf/binding/<facility>.
- .../sys/environment/cache/{env,env-<osarch>,env-osarch}: snapshot globali generati; env-osarch selector.
- .../sys/shell/conf: adapter bash, sh, zsh; zsh usa state-path user sys shell home.
- state/user/<user>/pkg/<package>/{home,conf/.m/env}: launcher normale; system-service usa scope system e instance servizio.
- state/user/<user>/sys/mk/cache: cache incrementale/artifact non autorevole.
- Payload mutabile: integrazione sposta factory in default/<area>/<path>, inizializza state se assente, root/<path> -> var/<area>/<path>, var/<area> -> ../../../state/system/current/pkg/<package>/<area>. Stato per nome, non versione. Questo lega i package stateful a selector globale; launcher rifiuta profilo diverso se state mappings presenti. Disinstallazione non rimuove state.
[State path](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/bin/sys/state-path), [state materialization](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/lib/sys/sh/pkg/pkg-state.lib.sh), [context store](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/lib/sys/sh/context-store.lib.sh), [provider](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/lib/sys/sh/pkg/pkg-provider.lib.sh), [registry](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/state/system/profile/.inventory).

## 4. Ricerca e risoluzione

### Bootstrap e context
m risolve root fisico, esporta path, source core (base/context), valida envelope ereditato oppure inizializza context con defaults account; source env generico poi env-osarch selezionato dal profilo, infine prepende sys-osarch, sys, ext-osarch, ext, ed exec nativo. Nessuna consultazione catalogo. Senza comando entra in shell gestita.
PATH di bootstrap: sys-osarch:sys:ext-osarch:ext:contributi PATH platform:contributi generic:PATH precedente (che include il blocco context). Invece context invocato dopo bootstrap prepende il suo blocco al PATH residuo. Quindi precedenza dipende dal punto di applicazione; context-run riattraversa bootstrap, non garantisce precedenza assoluta della versione selezionata sul default pubblico omonimo. Da verificare con test di collisione dev/installed. Non assimilare a un singolo ordine totale invariabile.
context parte ogni volta dai default persistiti, applica selettori ordinati pkg, system, user, locale, osarch, provider, full-context; non accumula automaticamente selezioni precedenti non presenti nei default. Per package usa concrete identity esatta; verifica directory reale, schema, piattaforma host, link, collisioni fra pacchetti e con comandi tecnici protetti. Ordine più recente prima. Rimuove esattamente blocchi PATH/CLASSPATH posseduti, conserva altro; fallisce se manomessi. Non crea viste, non installa, non materializza env provider. context-run attiva nel figlio e re-exec m; non modifica ambiente parent. Selezione logica non sandbox filesystem.

### Linguaggi
- Comandi: PATH/exec nativo; path esplicito bypassa ricerca.
- Shell tecnica: loadlib relativo a m_LIB_DIR + .lib.sh; loadsyslib prefisso sys/sh. Non risolve package views. Shell package: dot-sourcing per nome via PATH, viste sh non eseguibili; helper pathsearch cerca file regolari su PATH e canonicalizza.
- Java: context aggiunge <lib/java>/* (v1) o <link/lib/java>/* (v2) a CLASSPATH; -cp può sostituirlo. Nessun contratto generale module-path.
- JS: nessuna proiezione ordinaria JS supportata nell'integrazione/attivazione esaminata. docs/js-runtime è proposta, non codice. Node/Electron/browser usano meccanismi nativi/config per progetto.
- C/C++: toolchain può essere eseguita da PATH o facility, ma nessun contratto generico m-os osservato per header, linker, loader; non inferire da una facility specifica.

### Facility
Provider dichiara facility/compatibilità, comandi/env/service. Dipendenza è requisito di capability, non necessariamente nome package. Durante install si pianifica da catalog snapshot; durante launcher si risolve da metadata installati. Precedenza consumer binding > pin del context validato > default system > discovery compatibile non ambigua. Se selezione esplicita incompatibile fallisce, non ricade silenziosamente su altra. context-run --resolve verifica pin o default, non installa e non applica direttamente env; questo query path è diverso da risoluzione consumer con fallback implicito. Default di package seleziona versione/proiezioni; default di facility seleziona provider (concetti distinti). Env facility valori tipizzati; PATH prepend, altre variabili assegnate; materializzazione globale da pkg-provider, non context.
[context](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/lib/sys/sh/context.lib.sh), [context-run](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/bin/sys/context-run), [base](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/lib/sys/sh/base.lib.sh), [dependency](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/lib/sys/sh/pkg/facility/pkg-dependency.lib.sh), [provider](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/lib/sys/sh/pkg/pkg-provider.lib.sh), [JS proposal](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/docs/js-runtime/README.md).

## 5. Ciclo di vita e ownership

| Operazione | Owner | Effetto |
| --- | --- | --- |
| Installazione | pkg install | Acquisisce snapshot catalogo, risolve root/versioni e dipendenze, scarica/estrae, integra dipendenze prima dei root, applica default per nuovi concreti |
| Integrazione | pkg_integrate | Valida envelope, sposta staging in root, crea proiezioni e metadata, materializza stato/privilegi, riconcilia index facility derivato; rollback dove previsto |
| Selezione globale | pkg default / provider default/bind | Selector e proiezioni persistenti, eventuali env snapshot derivati |
| Selezione locale | context / context-run | PATH/CLASSPATH, state roots, pin, envelope; niente install o modifica selector globale. Operazioni esplicite set-defaults/clear/default presets persistono separatamente |
| Esecuzione tecnica | m + exec | Bootstrap e dispatch; i comandi nativi caricano core autonomamente |
| Esecuzione package diretta v2 | OS / interprete | link/bin -> root, non passa automaticamente da launcher; solo ambiente già disponibile |
| Esecuzione wrapper | launcher | realpath $0, verifica concreto fisicamente sotto pkg e target, state HOME/conf, env consumer -> provider -> env utente -> eventuale override -> exec |
| Lifecycle dev | mk | mk.json, goal/operation DAG, process actions, requirements, project deps, outputs/incremental/cache/watch; nessuna install implicita |
| Service | srv | servizio e supervisore; riusa launcher nel caso system-host, scope system + instance |
| state-path | state model | API semantica di risoluzione, non crea stato |
| osarch | host platform | Rilevamento e aggiornamento esplicito dei selector globali |

Launcher: accetta comando wrapper fisicamente in pkg/<concreto>/cmd; non accetta un wrapper analogo in src. HOME viene creato con umask 077; state e contesto protetti readonly durante sourcing; user env conf/.m/env applicato per ultimo, m_ENV_DO_NOT_OVERRIDE restituisce valori iniziali al target. launcher_nss aggiunge sincronizzazione CA NSS per browser. m non interpreta shebang o introduce command identity. [install](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/lib/sys/sh/pkg/pkg-install.lib.sh), [integration](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/lib/sys/sh/pkg/pkg-integration.lib.sh), [launcher](https://github.com/massimilianonardi-ai/m-os/blob/7a0c9de351bb9f1bb72850445c62890608db736a/lib/sys/sh/pkg/pkg-launch.lib.sh).

## 6. mk e sviluppo esistente

m-mk è repository e pacchetto indipendente, Node è dipendenza pkg, non prerequisito bootstrap m. mk cerca mk.json risalendo cwd o --project <path>. build/test/run/clean sono goal definiti dal progetto, non built-in. mk.json v2 context opzionale -> figlio m context-run ... -- node <mk entry> ..., prima di plan/run/requirements/cache/watch; dipendenze possono avere contesti propri. Requirements interrogano context-run --resolve o pkg requirement resolve fallback. Process actions spawn senza shell, cwd progetto, ambiente caller preservato (PATH/HOME originali tramite variabili interne quando disponibili) + overlay progetto/operazione. Le dipendenze project-to-project orchestrano goal; non sono automaticamente librerie importabili. Esempio local-jsc compila repo sibling e importa esplicitamente artifact CommonJS, senza release. mk può scrivere cache nel user state selezionato e process actions possono scrivere dove hanno accesso: isolamento non garantito. Non esiste un generale selettore source in context; mk non trasforma src in un runtime package. [mk implementation](https://github.com/massimilianonardi-ai/m-mk/blob/9475f8a1785772532becd4f877f243c26ab1a2a6/lib/mk.lib.js), [manual](https://github.com/massimilianonardi-ai/m-mk/blob/9475f8a1785772532becd4f877f243c26ab1a2a6/res/manual/mk), [example](https://github.com/massimilianonardi-ai/m-mk/blob/9475f8a1785772532becd4f877f243c26ab1a2a6/examples/local-jsc/README.md).

## 7. Punti da chiarire nel to-be (non decisioni approvate)

1. Doppio meccanismo selezione globale filesystem e locale environment: ordine effettivo dopo re-bootstrap deve essere esplicito e verificato, specialmente default omonimo.
2. Concreto installato come requisito di context e launcher: manca identità/descrizione runtime che possa rappresentare un progetto source o build senza fingere un package.
3. Separare risoluzione e proiezione del runtime dalla materializzazione/installazione; evitare duplicazione in mk.
4. Isolamento state: profilo process-local non basta per payload var legato a system/current; HOME package e cache mk scrivono. Definire cosa è stato dev e cosa è condiviso in sola lettura.
5. Contratti distinti dei loader nativi: Shell e Java parzialmente coperti; JS proposta esistente; Java moduli e C/C++ generico non coperti. Niente universal PATH artificiale.
6. Facility requirement vs ambiente effettivo: pin non materializza env e query non equivale alla preparazione consumer.
7. Validazione verticale m-rsudo: eseguire sorgente senza install, osservare modifica, alternare installed/dev, verificare path/identità/state prima/dopo. Da eseguire successivamente; nessun test svolto.

## 8. Limiti e prossima attività

Analisi statica dei punti di ingresso e funzioni rilevanti, non audit di ogni adapter, servizio, test, catalogo o installazione. Revisioni Git verificate; nessuna modifica a m-os/m-mk. Architettura to-be non decisa. Prossimo passo: formalizzare il contratto comune di runtime, definire esattamente responsabilità e priorità, confrontare alternative rispetto a R01-R07 e proporre prova verticale senza mutazioni del sistema.
