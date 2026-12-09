# State uniforme dal catalogo alle istanze — P11

Checkpoint 17, baseline v010, A26. L'operatore approva la rimozione di default/ e richiede state/ anche nel catalogo v3, mantenendo state-map/ per la generazione dei symlink durante installazione.

| Livello | state/ | state-map/ |
| --- | --- | --- |
| pkg-catalog v3 | Contenuti iniziali forniti dal catalogo | Mapping dichiarativo di root verso state |
| pkg store | State di fabbrica completo, template | Nessuna necessità operativa a runtime |
| pkgv instance | State operativo, copia indipendente o associazione esplicita | Nessuna risoluzione a runtime |

Il processo di installazione interpreta state-map/, materializza i contenuti iniziali nello state/ dello store, predispone tutte le aree e gli oggetti mappati, quindi crea i symlink relativi. L'istanza replica il payload immutabile con lntree -h, non i dati mutabili dello state. Lo store non è destinato all'esecuzione diretta. Non duplicare default/ e state/. La materializzazione può dover comporre contenuti factory presenti nell'archivio originale con quelli dichiarati nel catalogo; regole di precedenza da definire, non assumere sovrascritture. Git non conserva directory vuote: le sette aree e i target directory necessari vanno comunque creati durante l'installazione, senza imporre per ora file segnaposto o un formato particolare. Formato state-map v3 e conservazione opzionale dei metadati per diagnosi non decisi.

Nessun codice prodotto o test. Fase specification invariata.
