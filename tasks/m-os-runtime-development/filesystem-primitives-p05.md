# Primitive filesystem POSIX — proposta P05

Checkpoint 8; [P04](filesystem-primitives-p04.md) precisata dal vincolo A18, [baseline v004](baseline-v004.md). L'operatore domanda scelta fra uno/due comandi; raccomandazione non ancora approvata.

## Raccomandazione
Un solo comando `linkdir` (nome provvisorio), due modalità esclusive obbligatorie:
```sh
linkdir -s [-r] DEST SOURCE...
linkdir -h DEST SOURCE...
```
-s symlink (assoluti per default proposto), -r target relativi solo in -s; -h hardlink file e ricorsione directory reali. Condivisione parsing, validazione, mkdir destinazione, mapping basename, diagnostica; funzioni distinte per le due modalità. Nessun significato pkg/context/cache. Nessun nuovo sottosistema.

## POSIX
- Usare sh, getopts, test, mkdir -p, ln -s e ln, pwd -P, cd, parameter expansion POSIX, eventuale find -exec (senza parsing testuale di find); ricorsione shell è opzione semplice, gestire dotfile, directory vuote e nomi con whitespace.
- `ln -sr -t`, `cp -al`, `realpath --relative-to`, opzioni GNU e Bash non sono garantiti dalla baseline POSIX.1-2017. Non dipendere da readlink/realpath come utility della baseline 2017 (non confondere con API C); nessun requisito di escludere standard successivi, ma scelta 2017 proposta per portabilità reale.
- Calcolare target relativo rispetto alla directory contenente il link, non al cwd; normalizzare genitori esistenti via cd/pwd -P, preservare componente finale se si intende mantenere identità del symlink sorgente. Dettagli edge case e percorsi non esistenti da definire; non presentare pseudocodice come implementazione verificata.
- Hardlink via ln, non copia; directory reali ricorsive; link preesistenti: proposta non attraversare, definire politica per symlink con semantica POSIX (ln -P se si intende hardlink al symlink stesso). File speciali/collisioni/cross-filesystem: errori espliciti salvo scelta del chiamante. No fallback copia implicito. No chown/chmod ai file condivisi.
- Riferimenti verificati: https://man7.org/linux/man-pages/man1/ln.1p.html ; https://man7.org/linux/man-pages/man1/find.1p.html ; https://man7.org/linux/man-pages/man1/cp.1p.html (riproduzioni POSIX.1-2017). Testi Open Group Issue 8 diretti non accessibili via web nel turno; nessun test di conformità eseguito.

Nessun codice o nuovo comando implementato. Nomi e semantica dettagliata ancora da approvare.
