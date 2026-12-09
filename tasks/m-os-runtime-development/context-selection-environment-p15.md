# Context: selezione, proiezione ed environment — P15

Checkpoint 21. Proposta architetturale, non approvata; baseline v013 invariata. Attua A11, A16–A17, A22–A29. Context non è un resolver runtime: directory di ricerca + file env. Nomi pkgv/pkgc e collocazioni ancora provvisori. Nessuna nuova directory root fissata.

## Struttura candidata

```text
pkgc/
  default/
    pkg/
      foo -> ../../../pkgv/foo@1.2!linux-x86_64-default
      temurin -> ../../../pkgv/temurin@25+36!linux-x86_64-default
      nodejs -> ../../../pkgv/nodejs@v26.8.2!linux-x86_64-default
    provider/
      java -> ../pkg/temurin
      nodejs -> ../pkg/nodejs
    bin/
    lib/{sh,js,java,so}/
    env
  test/
    pkg/foo -> ../../../pkgv/foo@1.2!linux-x86_64-test
    ...
  development/
    ...
```

pkg/ interno al context contiene selezioni nome -> istanza, non pacchetti materializzati. provider/ contiene selezioni facility -> istanza, anche tramite la selezione package quando coincide. Se serve scegliere un provider diverso dal package normalmente esposto, è possibile puntare direttamente all'istanza; non introdurre una risoluzione implicita di tutti i comandi del provider. Default è un context ordinario caricato normalmente da m; non altro database di default. Una selezione è esplicita e concreta. I nomi degli esempi e la sintassi degli ID sono illustrativi.

## Proiezione e preparazione
- link/bin/* delle istanze selezionate -> bin/; link/lib/{sh,js,java,so}/* -> corrispondente lib/ del context; symlink relativi, possibile riuso di lntree -r. Non bypassare eventuali entry wrapper.
- Le selezioni package e provider sono l'input; le proiezioni bin/lib e il file env sono il risultato della preparazione esplicita del context. Nessuna scansione del catalogo, risoluzione di dipendenze o materializzazione di state durante il caricamento.
- Provider selezionato espone le proiezioni facility previste, incluse env e comandi quando dichiarati. Non esporre automaticamente tutti i comandi di un package per il solo fatto che sia provider. Eventuali collisioni dentro una singola directory sono normali conflitti filesystem: scelta esplicita del preparatore, nessun algoritmo automatico di priorità/versioni. Fra context sovrapposti, semantica nativa PATH/env.
- Separare installazione nello store, preparazione istanza e selezione/proiezione context. Un comando di alto livello potrà orchestrare questi passaggi; non definita ancora CLI o policy di prima installazione/default. Nessun aggiornamento implicito dei context o dello state al semplice cambio di versione nello store.
- Verifica statica m-os/main 93295d8626a9fd00fcc4776a73442c1a04165a14 e pkg-catalog/main: facility temurin 25+36 linux-x86_64 = java 25; facility-env/java/JAVA_HOME = root; nodejs v26.8.2 facility = nodejs 26, env = PATH="$pkg_launch_root/bin:$PATH" e export PATH. Concetti facility/facility-cmd/facility-env esistenti riusabili, non importare la vecchia risoluzione o i binding. L'env del singolo package può essere destinato a launcher e non a context; non caricarlo indiscriminatamente a livello globale. Wrapper attuali richiedono revisione per istanze; non claim compatibilità attuale.

## Environment candidato
```sh
export PATH="/m/pkgc/default/bin:/m/pkgc/default/lib/sh${PATH:+:$PATH}"
export JAVA_HOME="/m/pkgc/default/provider/java/root"
export JS_PATH="/m/pkgc/default/lib/js${JS_PATH:+:$JS_PATH}"
export CLASSPATH="/m/pkgc/default/lib/java/*${CLASSPATH:+:$CLASSPATH}"
```
Esempio non vincolante, path assoluti generati/risolti in preparazione; non presupporre relocatabilità automatica. PATH include la vista sh per ricerca shell standard. JS_PATH è path logico, non risoluzione nativa Node/Electron/browser; da coordinare con relativo task. Java, C/C++ e shared object richiedono adattamenti nativi da definire; non presumere una singola variabile di loader portabile. Distinguere environment context (condiviso, path e provider) da environment applicativo (HOME/state specifico, CLI/env di lancio). Le sole variabili piattaforma restano m_OSARCH_OS, m_OSARCH_ARCH, m_OSARCH. Nessuna nuova variabile piattaforma. File env sorgente POSIX, non processi figli che pretendono di modificare la shell madre.

## Composizione
Bootstrap m prepara piattaforma e sys, carica default nell'avvio normale. Context aggiuntivi caricati esplicitamente dall'utente nella shell o nel processo figlio; ordine di prepend determina la priorità, assegnazioni scalari sovrascritte dalla sorgente successiva. Esempio development -> test -> default -> sys -> host in ricerca. Per context indipendente partire da environment base noto (non basta cambiare solo PATH in shell già caricata); nessun gestore dello stack, rimozione automatica delle vecchie variabili o resolver. Nessuna promessa di isolamento da modifiche intenzionali ai symlink di un context in uso; ricaricare env quando serve. Contratto di bootstrap ripetuto e comandi di caricamento da definire, evitare che m reinserisca default davanti a context scelti.

## Criteri di verifica proposti
- Selezionare foo stessa versione state default/test in due context: comando avvia l'istanza scelta, store invariato.
- Due versioni in context distinti: prepend ricerca secondo ordine nativo; JAVA_HOME corrisponde al provider selezionato quando il relativo env viene caricato.
- Context indipendente da base noto; nessuna mutazione della shell genitore con esecuzione in figlio.
- Una variazione dev usa sorgenti/build locale senza creare pkg fittizio né alterare default; stessa interfaccia di esportazione o proiezione, da progettare.
- Verificare che un cambio esplicito di selezione e preparazione aggiorni bin/lib/env, senza ricostruire o duplicare payload.

## Decisioni aperte
Approvazione della struttura pkg/provider/bin/lib/env, responsabilità e gestione di selezioni/proiezioni; posizione fisica e nomi; confini di pkg_integrate/istanze/context e bootstrap m; applicazioni speciali, ambiente di build e integrazioni linguaggio; dipendenze, ciclo di vita, compatibilità/migrazione. Non definire ancora dettagli CLI. Proposta soltanto; nessun codice prodotto o test eseguito.
