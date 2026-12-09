# lntree — consegna utility filesystem

Checkpoint 10. Decisione esplicita: nome lntree nonostante conflitti esterni già segnalati; autorizzazione m-os/main sys/bin. Contratto A18/A19/A20. Sottoattività di sviluppo completata nel task di progettazione, fase principale specification invariata.

## Prodotto
- Base main d7c392109467921a7153ddfedfada4094f541255.
- Commit main verificato d81d7ae281639d233b7bcc1e6253d3d2d1ded686, https://github.com/massimilianonardi-ai/m-os/commit/d81d7ae281639d233b7bcc1e6253d3d2d1ded686.
- sys/bin/lntree, mode 100755, blob f052721c7e215d20d370976e4cc2beb7d80bc22d.
- sys/manual/lntree, mode 100644, blob 48704de303e77b927c92b686156b7c38d02ab742.
- .github/scripts/lntree-test.sh, mode 100755, blob 1504dfb4caf8f14b24dca510c06afebbd11f9ee9.
- Verificati ref, contenuti esatti e modalità; blob comando e test identici a quelli eseguiti localmente.

## Contratto realizzato
lntree -s [-r] DEST SOURCE...; lntree -h DEST SOURCE... . POSIX sh/getopts/test/printf/cd/pwd/command -p/mkdir/ln -P/ln -s. Nessuna libreria o env m-os. Parent path fisici, componente finale symlink non dereferenziata, relativi rispetto a destinazione reale. basename per elemento, directory vuote e dotfiles; hardlink symlink esistenti via ln -P senza attraversamento (target relativo originale può risolversi diversamente), directory reali con umask, senza replica metadata directory. Altri file speciali rifiutati in -h. Collisioni rifiutate, no merge/overwrite. Destinazione interna alla sorgente rifiutata in -h, dopo mkdir dest; no rollback o copia implicita. Errori possono lasciare risultato parziale; no sincronizzazione o garanzia su modifiche concorrenti. Exit 0/1/2.

## Evidenze
sh -n eseguito con esito 0. Suite shell locale PASS sotto Dash, Bash --posix, BusyBox sh; testati anche comando stesso con wrapper che usa Bash --posix e BusyBox sh, oltre a /bin/sh. Suite copre symlink assoluti/relativi tramite accesso al target, lista di sorgenti, hardlink con verifica scrittura in-place condivisa, directory ricorsive/vuote, file nascosti, spazi/newline, symlink interni/dangling, collisioni, rifiuto destinazione interna, opzioni incompatibili, sorgente mancante. Backend utility host Linux; test non dimostrano universalmente conformità su tutte le piattaforme. Nessuna CI o test macOS/Windows/host utente; non modificato workflow CI. POSIX ln verificato via https://man7.org/linux/man-pages/man1/ln.1p.html; Open Group diretto non accessibile in questo turno. Nessun test attraverso bootstrap m, nessuna installazione o release. Nessuna modifica ad altri file prodotto o task correlati.

## Next
Continuare disegno runtime e definire layout state/context, pkg_integrate, ruoli mk/launcher. lntree disponibile come primitiva, non è ancora invocata dai componenti.

## Revisione checkpoint 11 — CLI -h/-r/-a

Autorizzazione esplicita operatore, A21. Commit m-os/main 93295d8626a9fd00fcc4776a73442c1a04165a14 (base d81d7ae281639d233b7bcc1e6253d3d2d1ded686).
- sys/bin/lntree, 100755, blob d72e1682bfd5aa56933d49ce0ed25f70fe10d3c0.
- sys/manual/lntree, 100644, blob a348b5a640b7ccacd0e8c49a03c2d4249bcd7013.
- .github/scripts/lntree-test.sh, 100755, blob 2679f99c75edca39be0cceb92eb129c25ec00d2b.
- Sostituzione dell'interfaccia precedente: tre modalità esclusive -h/-r/-a. Eliminato -s; nessuna modifica alle primitive di linking, ricorsione o errori filesystem.
- Verificati localmente sintassi sh -n, suite funzionale con sh/Dash/Bash --posix/BusyBox sh, modalità mancanti/incompatibili/ripetute e rifiuto vecchia sintassi, verifica stringhe target assolute/relative con Python (solo strumento di test, non dipendenza). Tutti PASS. Blob comando e test confrontati con git hash-object dei file eseguiti localmente; HEAD, contenuti e mode verificati in remoto. Linux soltanto; CI, macOS/Windows e bootstrap m non testati.
- Nessun altro file prodotto modificato. La nuova CLI sostituisce le precedenti descrizioni di questa consegna.
