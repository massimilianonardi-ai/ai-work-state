# Cache fisica e servizi — caso d'uso aggiuntivo P03

Checkpoint 6. Nota per futura progettazione, richiesta esplicita di memorizzazione. Baseline v003 invariata; nessuna decisione completa su ownership/permission approvata.

## Indicazione operatore
Un pkg può fornire un prodotto eseguito sia come demone con utente dedicato dalla cache dir fisica (hardlink al payload), sia come normale utente dalla pkg dir. Nel caso standard di servizio dedicato, l'operatore propone owner della root del pkg sull'utente dedicato.

## Valutazione
- Caso misto: cache root fisicamente distinta, directory di proprietà dell'utente servizio, payload immutabile hardlink ai file originali e state mutabile indipendente. Esecuzione ordinaria dalla root installata con state appropriato all'utente. Se le opzioni native bastano, cache non obbligatoria.
- Caso servizio dedicato: distinguere UID di esecuzione, proprietà della directory root, proprietà dei file immutabili, proprietà dello state. Default raccomandato: payload e directory installate in proprietà dell'installatore/pkg manager, leggibili/eseguibili dal servizio, state di proprietà dell'utente servizio. Se il prodotto richiede ownership della directory root, valutare owner dedicato solo delle directory necessarie, oppure cache privata; non chown ricorsivo automatico. Directory scrivibile dal servizio consente sostituzione/rimozione di entry anche se file sottostanti non scrivibili; root owner può modificare i permessi della directory.
- Hardlink condivide inode, UID/GID, mode e contenuto: chown/chmod dei file linkati in cache modifica anche l'originale. Cambiare owner delle sole directory reali e dei file state non condivisi; se prodotto richiede ownership o permessi differenti dei file payload, copia indipendente (o reflink dove disponibile). Non introdurre meccanismi generali aggiuntivi.
- Una cache di servizio può sopravvivere a riavvio del demone. Se contiene l'unica copia dello state, eliminazione equivale a reset; non confondere con cache eliminabile indiscriminatamente. State persistente, eventuale salvataggio, lifecycle cache da definire; non imporre struttura.
- Test futuri: normale utente e demone dedicato concorrenti, state distinti, immutabilità dei file pkg, ownership e permessi coerenti, restart e cancellazione esplicita cache. Nessun test eseguito.

Nessun nuovo layout root, nuovo sottosistema o modifica ai prodotti. L'ownership standard resta punto da decidere esplicitamente.
