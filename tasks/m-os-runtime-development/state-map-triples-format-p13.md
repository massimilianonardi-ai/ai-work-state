# State-map v3 — terne e formato proposto P13

Checkpoint 19. A28, baseline v012. L'operatore sostituisce le coppie di P12 con terne (precedence-flag, sorgente relativa a root/, destinazione relativa a state/). Precedenza configurabile per singola mappatura. Il modello logico delle terne è approvato; le regole dettagliate di seguito sono proposte.

## Semantica proposta
Flag r = root/payload prevalente; s = state/catalogo prevalente. Se entrambi gli oggetti esistono, scegliere l'oggetto indicato dal flag; se uno solo esiste, usare quello disponibile. Per una directory scegliere l'intero albero, senza merge implicito. Quando mancano entrambi, le aree obbligatorie e le directory di cui è noto il tipo possono essere predisposte; non inventare file vuoti o assumere arbitrariamente il tipo. Proposta: errore per target di tipo sconosciuto o file richiesto privo di contenuto; resta da definire come dichiarare esplicitamente target directory inizialmente vuoti. Completare la materializzazione durante installazione, sostituire sorgente con symlink relativo e non interpretare la mappa a runtime. Nessuna modifica di dati operativi esistenti. A28 sostituisce precedenza esclusiva e divieto di recupero di P12/A27.

## Formato raccomandato (non approvato)
Un file testo state-map, TSV, tre campi non vuoti per riga, esattamente due TAB letterali, LF come terminatore, nessun quoting/escaping o valutazione shell.

```text
s	conf	conf
s	conf-plugins.cfg	conf/conf-plugins.cfg
s	conf-plugin	conf/conf-plugin
r	lib/quarkus	cache/lib/quarkus
r	data	data
```

Preferire supporto ai path testuali con spazi, accenti, punteggiatura e backslash letterali, non vincolo al solo POSIX Portable Filename Character Set (ASCII lettere/numeri/punto/underscore/trattino, slash separatore). Escludere NUL/TAB/CR/LF; non promettere supporto a tutte le sequenze di byte non testuali né portabilità di ogni nome su ogni filesystem/locale POSIX. Path relativi alle rispettive root; non consentire uscita dalle directory assegnate. Lettura POSIX.1-2017 mediante IFS= read -r line e separazione esplicita dei campi TAB (evitare collasso whitespace di IFS e mancato rilevamento campi vuoti). Nessun eval, parser esterno o escape. Commenti, righe vuote e trattamento dei componenti non canonici da definire. Il Portable Filename Character Set è alternativa più restrittiva, non obbligatoria per tutti i pathname. Riferimenti consultati: https://www.man7.org/linux/man-pages/man1/read.1p.html ; https://www.man7.org/linux/man-pages/man7/pathname.7.html ; https://osr600doc.sco.com/en/FD_files/_filename_conventions.html . Testo Open Group diretto non accessibile.

Nessun codice o nuovo test; fase specification invariata.
