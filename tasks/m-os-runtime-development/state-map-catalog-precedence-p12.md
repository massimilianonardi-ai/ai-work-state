# State-map v3 e precedenza del catalogo — P12

Checkpoint 18; A27, baseline v011. Integra P10 e P11, risolvendo la precedenza dello state e il modello logico della mappa.

## Contratto dichiarativo

Ogni elemento di state-map è una coppia (sorgente relativa a root/, destinazione relativa a state/). Esempi illustrativi:

| Sorgente | Destinazione |
| --- | --- |
| conf | conf |
| conf-plugins.cfg | conf/conf-plugins.cfg |
| conf-plugin | conf/conf-plugin |
| data | data |
| lib/quarkus | cache/lib/quarkus |
| var/log | log |

Il catalogo contiene i contenuti iniziali autorevoli in state/. Chi prepara il pkg sceglie se riprodurre lo state del payload originale o personalizzarlo (ad esempio convenzioni di hotkey fra prodotti). La responsabilità della correttezza applicativa rimane del preparatore.

## Flusso di installazione

1. Materializzare il payload e lo state iniziale del catalogo nel pkg.
2. Predisporre tutte le sette aree conf/data/home/cache/log/run/tmp e le destinazioni mappate (A25).
3. Per ogni coppia, rimuovere il corrispondente oggetto del payload dalla root/ e sostituirlo con un symlink relativo verso state/; il target relativo dipende dalla profondità della sorgente.
4. Nessuna estrazione o fusione dei dati originali; nessun mapping da interpretare a runtime.

Esempio: root/lib/quarkus -> ../../state/cache/lib/quarkus. Il payload e i symlink rimangono replicabili; lo state iniziale viene copiato indipendentemente oppure viene associato uno state esistente selezionato. La rimozione avviene solo sul payload in preparazione, non sui dati di istanze operative.

## Dettagli non definiti

Rappresentazione fisica delle coppie (file/formato/delimitatori), rappresentazione di directory vuote non tracciabili direttamente da Git, regola per target mancanti e mapping incompatibili. Non dedurre il tipo di file da un'euristica né generare arbitrariamente configurazioni vuote. La verifica minima strutturale dei path entro le rispettive root è distinta da controlli semantici sui contenuti applicativi, che non sono responsabilità di pkg_integrate. Nessuna scelta di serializzazione o sistema di validazione aggiuntivo approvata. Nessun codice prodotto o test; fase specification invariata.
