# Dot nativo e parser POSIX — ricerca differita

Task: `task:m-os-shell-libs` · 2026-12-03 · checkpoint 17 · Specification/refinement.

Preserva le alternative esplorate, i risultati già registrati e i limiti. Nessuna nuova ricerca o test in questo checkpoint.

Authority: **consolidated** = operator-confirmed direction/constraint; **observed** = source or recorded test evidence; **proposal** = not yet approved; **open** = needs decision/evidence. Code baseline: [m-os/main d7c39210](https://github.com/massimilianonardi-ai/m-os/tree/d7c392109467921a7153ddfedfada4094f541255). See [index](README.md) and [chronology](task-log.md).

## Dot e alias

Dot è uno special builtin: legge un file nel contesto della shell corrente; nome senza slash risolto via PATH. Una funzione non è un sostituto perfettamente equivalente. POSIX.1-2024 XBD 3.10 Alias Name non include il punto tra i caratteri garantiti; le implementazioni possono accettarne altri come estensione. Fonte: [POSIX definitions](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html) (accesso diretto non riuscito al cp11; definizione corroborata da riproduzione normativa). [dot(1p)](https://man7.org/linux/man-pages/man1/dot.1p.html).

Risultati riportati in EV-0003, non rieseguiti oggi:

| Shell | Alias del dot | Funzione con nome punto |
|---|---|---|
| sh (dash), dash 0.5.12 | sì | no |
| Bash 5.2.37, non interattivo default | non espande | sì |
| Bash --posix | sì | no |
| Bash expand_aliases | sì | sì |
| BusyBox ash 1.37.0 | sì | sì |

Alias deve precedere parsing; stesso blocco già analizzato, command ., punto quotato, nome espanso possono sfuggire. Non testati ksh/mksh/zsh, macOS/Windows. Scelta utente cp12: alias troppo fragile, non usarlo come fondamento.

## Parser esistenti

| Progetto | Caratteristiche emerse dalla ricerca cp10 | Limiti/valutazione |
|---|---|---|
| [mvdan/sh](https://github.com/mvdan/sh) | Go, BSD-3-Clause, AST POSIX/Bash e altre varianti; [syntax API](https://pkg.go.dev/mvdan.cc/sh/v3/syntax), StmtsSeq/InteractiveSeq, io.Reader, printer | Primo candidato per eventuale PoC; latenza progressiva ed equivalenza da verificare |
| [libdash](https://github.com/binpash/libdash) | Parser derivato da dash, C, binding Python/OCaml e AST JSON | Integrazione e manutenzione da valutare |
| [Morbig](https://github.com/colis-anr/morbig) | OCaml, analisi statica POSIX, CST | Idoneità a trasformazione e streaming da verificare |

Non sono stati eseguiti benchmark o prove dei parser. Un parser riconosce istruzioni ma non risolve necessariamente `. "$library"`, `. "$(resolve_library "$name")"`, `eval "$code"` o `sh -c '...'` senza stato runtime, e non rende automaticamente equivalenti special builtin e wrapper. Il parsing incrementale non garantisce esecuzione prima di EOF: misurare su input aperto, blocchi, heredoc e rigenerazione.

Supporto dot nativo universale differito: preservare compatibilità del codice fisico; se in futuro necessario, valutare AST transformer esistente o altra strategia, esplicitando sottoinsieme, errori, prestazioni e requisiti di trasporto. No parser proprietario o materializzazione temporanea nel caso base.
