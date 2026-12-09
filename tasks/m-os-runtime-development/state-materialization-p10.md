# Materializzazione completa dello state v3 — P10

Checkpoint 16, baseline v009, A25. Estende A22–A24 e P09 senza cambiare le scelte precedenti.

## Esempio operatore

```text
foo@1.2!linux-x86_64/
  root/
    bin/
    lib/
    conf -> ../state/conf
    conf-plugins.cfg -> ../state/conf/conf-plugins.cfg
    conf-plugin/ -> ../state/conf/conf-plugin/
    data -> ../state/data
  link/
    bin/
    target/
    lib/{sh,js,java,so}/
  default/
  state/
    conf/
      conf-plugins.cfg
      conf-plugin/
    data/
    home/
    cache/
    log/
    run/
    tmp/
```

## Contratto
- Store: state/ contiene inizialmente default state; tutte e sette le aree reali esistono anche se vuote; tutti i target dichiarati dalla state-map/ sono materializzati secondo natura e contenuti di default. Root protetta mediante symlink relativi, non esecuzione diretta.
- Nuova istanza: payload immutabile tramite lntree -h; state iniziale indipendente dal payload condiviso, o state già esistente selezionato esplicitamente. Non applicare lntree -h ai file mutabili. Conservare default e dati persistenti esistenti, senza inizializzazione distruttiva.
- Mapping generale root path -> state area/path: non presumere corrispondenza uno-a-uno tra top-level directory, singole aree e oggetti. Esempio tre sorgenti distinte root/conf, root/conf-plugins.cfg e root/conf-plugin proiettate nell'area conf. Il formato concreto del descrittore v3, collisioni reali tra contenuti mappati e semantica dei percorsi mancanti da precisare. In caso di target file mancante non creare arbitrariamente configurazione vuota. Nessun resolver aggiuntivo a runtime.
- Proposta di responsabilità: pkg_integrate interpreta state-map, separa default, materializza interamente directory/oggetti, crea link; costruzione istanze conserva geometria e associa state. Ruolo di default/ rispetto a state/ (eventuale ridondanza) ancora da valutare; non imporre doppie copie di default senza motivo.

Nessun nuovo schema concreto, codice o test. Fase specification del task principale invariata.
