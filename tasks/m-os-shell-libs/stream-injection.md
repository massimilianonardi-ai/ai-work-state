# Stream injection — contratto e possibili evoluzioni

Task: `task:m-os-shell-libs` · 2026-12-03 · checkpoint 17 · Specification/refinement.

Raccoglie i meccanismi esistenti, l'autorità del preparatore e la distinzione tra caricamento statico, selezione dinamica e on demand.

Authority: **consolidated** = operator-confirmed direction/constraint; **observed** = source or recorded test evidence; **proposal** = not yet approved; **open** = needs decision/evidence. Code baseline: [m-os/main d7c39210](https://github.com/massimilianonardi-ai/m-os/tree/d7c392109467921a7153ddfedfada4094f541255). See [index](README.md) and [chronology](task-log.md).

## 1. Contratto consolidato

Il mittente dichiara esplicitamente quali sorgenti sono disponibili; non si analizza il corpo dello script per dedurre la chiusura delle dipendenze. Non è richiesta installazione m-os sul ricevente. Trasmissione progressiva, senza staging o buffering dell'intero stream; un errore tardivo può seguire effetti già eseguiti. La funzione fisica e la funzione in memoria hanno interfaccia comune futura, non lo stesso backend.

Sorgente effettivo: [loadlib-inject-stream.lib.sh](https://github.com/massimilianonardi-ai/m-os/blob/d7c392109467921a7153ddfedfada4094f541255/sys/lib/loadlib-inject-stream.lib.sh), [manuale](https://github.com/massimilianonardi-ai/m-os/blob/d7c392109467921a7153ddfedfada4094f541255/sys/manual/loadlib-inject-stream.lib.sh), [documentazione](https://github.com/massimilianonardi-ai/m-os/blob/d7c392109467921a7153ddfedfada4094f541255/doc/runtime-stream-injection.md).

```text
loadlib_inject_stream
  [REF | --library REF LOCAL_SOURCE | --command NAME LOCAL_SOURCE]...
  [-- COMMAND_SOURCE [ARGS...]]
```

**Attuale**: preflight di selettori e leggibilità; runtime minimo in testa, funzioni sorgente, dispatch loadsyslib e alias storico loadlib sys/sh/REF, caricamento eager in ordine esplicito, funzioni comando con subshell e argomenti, comando one-shot opzionale, continuazione stdin non TTY. Riferimenti bare risolti sotto m_SYS_LIB_DIR con suffisso. Prologo standard del comando usa m_RUNTIME_LIB=/dev/null nel ricevente. Questa implementazione è un punto di partenza, non la futura firma già approvata.

**Futuro statico consolidato**: loadlib risolve il binding esplicito senza imporre che corrisponda al context richiesto dallo script. Esempio: chi genera lo stream associa foo.lib.sh al sorgente 1.3; lo script contiene context pkg=foo@1.2 e loadlib foo.lib.sh. L'associazione resta 1.3 se il caricamento è raggiunto. Non effettuare downgrade, ricerca implicita, né validazione automatica delle versioni richieste dal codice. L'eventuale discrepanza è responsabilità del preparatore. Il comportamento di context stesso rimane aperto.

## 2. Duplice effetto di context

| Piano | Responsabilità | Regola/proposta |
|---|---|---|
| Mittente | Selezione risorse da incorporare | Context fisico può aiutare il preparatore; scelta esplicita finale |
| Ricevente: loadlib | Binding delle librerie incorporate | Statico indipendente da context, eventuale registro logico per varianti |
| Ricevente: chiamata context dello script | Effetto sul sistema che esegue | Da progettare, non dedurre automaticamente dal mittente |

Non trasferire PATH/state fisico del mittente come se fossero validi sul ricevente. Non presupporre m-os installato. Alternative per chiamate context: neutralizzazione esplicita (anche quando il preparatore sceglie consapevolmente di ignorare una selezione), implementazione logica minimale, interazione con context locale installato se esplicitamente prevista, errore per operazione non supportata. Un no-op non deve essere presentato come equivalenza universale; un successo silenzioso per funzionalità non offerta può far eseguire il comando/versione sbagliati. Definire chi sceglie la policy e come viene segnalata.

## 3. Tre modalità

| | A — Statico | B — Dinamico preconfigurato | C — On demand |
|---|---|---|---|
| Stato | Base consolidata | Proposta | Ricerca futura |
| Dichiarazione | Nome -> sorgente | Nome -> varianti dichiarate | Nomi intercettabili e fonti/policy autorizzate |
| Scelta | Preparazione | Runtime, tra sorgenti presenti | Runtime, sorgente recuperato |
| Canale | Unidirezionale | Unidirezionale | Richiesta/risposta o altra fonte accessibile |
| Parser | No | No | Non necessario per nomi intercettati |
| Dipendenza da context | Nessuna per binding statico | Eventuale contesto logico | Definire quale context risolve |

B: associare più varianti dello stesso nome a identità logiche e selezionare quando il comando viene invocato, senza duplicare il resolver fisico. Non obbligatorio per il caso base. Attenzione a eager evaluation: più versioni o adapter con gli stessi nomi di funzioni possono sovrascriversi. Conservare isolamento in subshell per comandi/adapter; registrazione e caricamento su richiesta da distinguere.

C: esempio illustrativo non approvato:

```sh
loadlib_inject_stream --command-dynamic foo --command-dynamic bar
# Nel ricevente: funzione generata
foo() {
  _stream_command_resolve_and_execute foo "$@"
}
```

```mermaid
sequenceDiagram
  participant R as Ricevente
  participant S as Mittente o sorgente accessibile
  R->>R: foo(args), wrapper dichiarato
  R->>S: Richiesta autorizzata nome + selezione
  S->>S: Risoluzione nel contesto scelto
  S-->>R: Sorgente / errore
  R->>R: Esecuzione nel subshell, status
```

Una pipe semplice produttore | sh non consente al mittente di apprendere quali funzioni vengono eseguite dal ricevente. Serve un canale separato o sorgente accessibile; se il sorgente è locale al ricevente, non serve recuperarlo dal mittente. Separare il context usato per risolvere il sorgente da quello che agisce sull'host di esecuzione. Il trasporto on demand non è parte del generatore base e non deve accoppiarlo a rsudo. Definire autorizzazione dei nomi e sorgenti, richiesta/risposta, framing distinto da stdin/stdout del comando, status, errori, timeout, concorrenza, ricorsione, scoping e lettura anticipata della shell; mai eseguire richieste arbitrarie non dichiarate. Nessun protocollo scelto.

Le funzioni generate intercettano chiamate ordinarie nella shell che le conosce, non path espliciti, invocazioni via command che saltano funzioni, né automaticamente shell figlie. Non promettere compatibilità universale.

## 4. Invarianti e verifica

- D-04 e D-05 in [decisioni](decisions.md) hanno priorità; B/C non devono modificare il caso A.
- Mantenere i test del runtime stream, clean env, ordine dipendenze, argomenti, status, caricamento ripetuto e handshake prima di EOF. La scelta dinamica va testata soltanto se approvata.
- Una sorgente assente dalla dichiarazione non diventa disponibile automaticamente. Definire comportamento di errore nel nuovo contratto.
- Nessun nuovo codice, protocollo o test eseguito per questo dossier. Vedi [scenari](migration-verification.md).
