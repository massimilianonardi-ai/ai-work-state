# Utility filesystem — approvazione e verifica nome P06

Checkpoint 9. P05 approvata dall'operatore salvo il nome linkdir. Nome preferito lntree a condizione di assenza di conflitti. Autorizzazione condizionale all'implementazione su m-os/main nel path dei comandi di sistema.

## Verifiche
- App::lntree, https://metacpan.org/pod/App%3A%3Alntree (mirror via symlink).
- lntree di Johan Vromans, https://www.vromans.org/software/sw_lntree.html (confronto e hardlink di file equivalenti).
- distribuzione lntree su Snap, https://snapcraft.io/lntree.
- nome storico lntree(VI), https://www.typewritten.org/Manual/UCB/UNIX/1BSD/manVI/lntree.html.
Conflitto esterno reale. Ricerca per m-lntree non ha individuato corrispondenze esatte pertinenti; non è garanzia universale. Proposta m-lntree, da approvare esplicitamente.
- m-os/main HEAD verificato d7c392109467921a7153ddfedfada4094f541255; tree non troncato, sys/bin presente; nessuna entry lntree, m-lntree o ln-tree. Default branch del repo è master, ma la destinazione autorizzata è main.
- Nessun codice prodotto scritto o test eseguito. Non aggirare la condizione con una scelta autonoma di nome. Dopo conferma del nome, usare il branch main e sys/bin; verificare nuovamente HEAD, convenzioni repository, test e readback.
