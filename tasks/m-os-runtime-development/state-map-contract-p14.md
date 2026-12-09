# Contratto state-map v3 — P14

Approvato integralmente dall'operatore al checkpoint 20. Baseline v013, A29. Sostituisce le proposte aperte di P13.

## Sintassi
File di testo state-map; una terna per riga, tre campi non vuoti, due TAB letterali, LF; niente quoting/escaping.
```text
s	conf	conf
s	conf-plugins.cfg	conf/conf-plugins.cfg
r	lib/quarkus	cache/lib/quarkus
s	logs	log/
s	plugins	data/plugins/
s	config.ini	conf/config.ini
```
Sorgente relativa a root/; destinazione relativa a state/. Path testuali, spazi/accenti/punteggiatura ammessi; NUL, TAB, CR, LF esclusi. Non consentire uscite dai confini. Interpretazione letterale; POSIX sh e read -r con separazione esplicita dei TAB.

## Precedenza e oggetti mancanti
| Root | State | r | s |
| --- | --- | --- | --- |
| presente | presente | root | state |
| presente | assente | root | root |
| assente | presente | state | state |
| assente | assente | creare directory se target termina con /; altrimenti errore | identico |

Intero oggetto/albero prevalente, nessun merge. Slash finale target identifica directory; non parte del basename del symlink. Non creare arbitrariamente configurazioni vuote. Aree conf/data/home/cache/log/run/tmp sempre presenti. Prima completare state/ nello store, poi il risultato di ogni mapping è un symlink relativo da root/ verso state/. State iniziale template, nessun default/ separato, nessun hardlink dei dati mutabili nelle istanze. Il preparatore garantisce coerenza applicativa.

## Limiti
Contratto approvato, non ancora implementato. Restano dettagli tecnici di parsing e mappe incompatibili, da definire coerentemente con semplicità e POSIX; nessun ulteriore sistema di configurazione. Nessuna modifica ai prodotti o test. Proseguire la definizione di pkg_integrate e dei confini store/instance/context.
