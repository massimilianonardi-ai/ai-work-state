# Replicazione dei pkg e state indipendenti — P07

Checkpoint 13. L'operatore conferma la semantica attuale di lntree per symlink e osserva che un pkg ben strutturato, con symlink relativi da root verso var (v1 e analogo v2), si presta alla replicazione hardlink per istanze con state separato e facilmente backuppabile. Registrazione del caso d'uso e criterio di progettazione, non approvazione di un nuovo layout state.

## Meccanismo
- Replicare il payload e la struttura utile del pkg tramite lntree -h; file regolari immutabili e inode dei symlink condivisi, directory reali.
- I symlink relativi root -> var mantengono il loro testo e si risolvono rispetto alla posizione della singola entry. Preservare la geometria relativa, compresa la profondità dei path.
- Ogni istanza deve avere un var indipendente, con directory reali o collegamenti ai propri state. Se si replica l'intero pkg, non lasciare invariati i collegamenti di var che risolvono allo state operativo originale; non hardlinkare file mutabili. Preparare separatamente var, oppure rimuovere le entry condivise nella replica e ricrearle (non modificare gli inode condivisi). lntree da solo non seleziona/inizializza state.
- Backup/copia/migrazione dello state separatamente dal payload; se var contiene symlink a dati esterni, il backup deve includere i dati effettivi, non soltanto i link. Consistenza dei dati in uso a responsabilità del prodotto/operatore.
- Uso: istanze, servizi, sviluppo, test; indipendenza di state e software, zero copy del payload. Nessun meccanismo speciale aggiunto a lntree.

Riferimenti: [P02](context-state-proposal-p02.md), [P03](service-cache-use-case-p03.md), [lntree](lntree-delivery.md), baseline v007. Layout e contratto pkg_integrate/state ancora aperti. Nessun codice prodotto modificato o nuovo test eseguito.
