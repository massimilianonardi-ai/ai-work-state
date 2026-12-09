---
id: "task:m-os-runtime-development"
status: refining
scope: "m-os / runtime and source development integration"
subject: "m-os — architettura runtime e ambiente di sviluppo"
workflow_refs:
  - behavior/task-records.md
  - workflows/system-design.md
  - behavior/specification.md
state_refs:
  - chat_id: "2026-12-09_10-06_a40befa5-a545-46c6-9c34-04f15b89f380"
    branch_id: 0
    source_checkpoint: 21
    relation: "context layout and environment proposal at checkpoint 21"
source:
  authority: "Operator request, 2026-12-09; candidate details distinguished from accepted constraints"
  revision: "2026-12-09T14:58:38.473+01:00 / checkpoint 21"
parent: null
depends_on: []
active_plan: null
phase: specification
---

# Task state — m-os — architettura runtime e ambiente di sviluppo

Obiettivo: rendere lo sviluppo locale praticabile attraverso un'architettura runtime coerente, comune al software installato e ai repository sorgente. Il contratto runtime precede il disegno dell'integrazione dev.

## Requisiti espliciti
- R01: preservare il risultato raggiunto da pkg e pkg install; pacchetti materializzati e gestiti da pkg, non pseudo-pacchetti manuali.
- R02: definire prima un contratto di runtime comune: ricerca comandi/librerie/risorse, variabili di environment, variabili e percorsi di state, selezione e risoluzione delle dipendenze.
- R03: repository Git indipendenti sotto src/<repo-in-sviluppo>, senza release o installazione artificiale per test.
- R04: esecuzione direttamente dai sorgenti quando applicabile, dipendenze installate via pkg, modifiche immediatamente utilizzabili (per compilati dopo build locale).
- R05: build, compilazione, test e run integrati nel sistema corrente, senza modificarne l'installazione e lo stato condiviso/persistente.
- R06: passaggio semplice e reversibile tra sviluppo e installato.
- R07: supportare almeno shell, JavaScript, Java, C/C++.

## Vincoli architetturali approvati al checkpoint 3

| ID | Vincolo |
| --- | --- |
| A01 | m è il bootstrap. |
| A02 | sys/ contiene esclusivamente gli elementi strettamente indispensabili a m-os (comandi e librerie essenziali, tra cui pkg). |
| A03 | src/ contiene repository Git indipendenti; pkg/ contiene solo i pacchetti materializzati da pkg a partire da pkg-catalog. |
| A04 | Nessun'altra directory o symlink nella root è assunto: ogni aggiunta richiede una decisione esplicita. Struttura interna sys/ non decisa. |
| A05 | Schema standard pkg v2, da estendere con librerie js (JavaScript) e so (shared objects nativi). |
| A06 | Le sole variabili di piattaforma sono m_OSARCH_OS, m_OSARCH_ARCH, m_OSARCH; nessuna altra. |
| A07 | Le sole aree di state sono conf, data, home, cache, log, run, tmp. |
| A08 | Mantenere l'impostazione attuale di pkg-catalog e il processo generale di pkg install; definire per bene pkg_integrate e tutte le responsabilità di integrazione di pkg. |
| A09 | Riprogettare completamente da zero context, state e osarch. Le loro strutture, variabili (eccetto A06), interfacce e assunzioni attuali non costituiscono vincoli. |
| A10 | Definire prima ruolo e responsabilità di mk coerenti con il resto; rivederne l'implementazione alla fine. |

A01–A10 sono decisioni esplicite dell'operatore. R01 della baseline iniziale si intende come conservazione del risultato del package manager e del processo install, non del contratto attuale di integrazione. R02–R07 rimangono invariati. La fotografia as-is resta evidenza storica, non architettura prescrittiva. Nessun altro task o decisione JS precedente viene modificato automaticamente; riesaminare compatibilità prima di riutilizzare i relativi meccanismi.

## Interpretazioni e punti aperti (non approvati come dettaglio)
- Root minima rappresentata da m, sys/, src/, pkg/; sys/ è interpretata come directory di primo livello. Non si presume state/, bin/, lib/, res/ né symlink globali nella root. La collocazione dello state è aperta, non esclusa in via definitiva.
- link/lib/js e link/lib/so sono l'estensione naturale proposta dello schema v2, con contratto di export/risoluzione da definire. Non decidere ora header, static libraries, risorse o nuove proiezioni. V1 non è standard target; migrazione/compatibilità legacy da valutare separatamente.
- m_CONTEXT_OSARCH non è una variabile di piattaforma ammessa nel nuovo modello. Cross-target, rilevamento, validazione e scelta piattaforma da progettare senza introdurre altre variabili di piattaforma.
- Non assumere scope, profili, identità, istanze, selector current, envelope, variabili o layout state preesistenti. Ruolo/necessità launcher aperti. Conservare solo requisiti e responsabilità decisi.
- Nessuna architettura completa né implementazione autorizzata.

## Correzioni e vincoli approvati al checkpoint 5

| ID | Vincolo |
| --- | --- |
| A11 | Context: stack di directory di ricerca e file env secondo la semantica nativa dei runtime. L'utente decide se sovrapporre context o crearne uno indipendente. La scelta e la compatibilità della combinazione sono responsabilità dell'utente e della conformità del prodotto. Nessuna risoluzione automatica delle collisioni, esclusione delle esportazioni residue, fusione coerente obbligatoria o resolver aggiuntivo. |
| A12 | State: preferenza attuale per state associato al nome del package, condivisibile tra versioni; non escludere state per versione se opportuno. L'utente deve poter gestire, copiare, creare e selezionare più istanze. Il layout proposto in P01 è rifiutato, nessun nuovo layout approvato. |
| A13 | In definizione e integrazione del pkg, i percorsi mutabili di default interni a root devono essere protetti/esternalizzati con symlink anche quando il prodotto supporta CLI/env, per avvio accidentale senza configurazione. Il launcher privilegia le possibilità native env/CLI/API, poi gli altri meccanismi quando necessari. |
| A14 | Fallback per prodotti non configurabili o che bypassano symlink: replicare in cache la struttura di directory della root del pkg con hardlink ai file di payload immutabili, state mutabile esclusivamente in cache, senza modificare il pkg. Rimuovere cache rimuove quello state. Riutilizzare potenzialmente la tecnica per sviluppo: build/compilati in cache, sorgenti sh/js editabili direttamente in tempo reale. |
| A15 | Nessuna generazione o pubblicazione atomica nella composizione/selezione dei context proposta. Evitare complessità preventiva non motivata; non estendere il vincolo ad altri usi già necessari di atomicità, estranei a questa scelta. |
| A16 | osarch corrente da env caricato indirettamente dal bootstrap; nessun symlink per la selezione della piattaforma. Restano le sole tre variabili A06. |
| A17 | Principi: environment first; zero copy quando possibile; state indipendente dalla selezione del software; risoluzione anticipata; eccezioni locali; stesso modello runtime per sviluppo e produzione. |

A11–A17 precisano A01–A10 e R01–R07; le decisioni in conflitto con P01 prevalgono sulla proposta storica. La baseline v002 e P01 restano immutate per tracciabilità.

## Limiti tecnici intrinseci (non nuovi sottosistemi)
- Hardlink condivide inode e contenuti/metadata: non protegge da scritture in-place sul payload condiviso. I path mutabili identificati nella definizione, inclusi default di configurazione, vanno materializzati come file/directory reali indipendenti in cache, mai hardlink al pkg o link che porti allo state operativo. Eventuali altre symlink del payload vanno trattate secondo il loro significato, non dereferenziate in massa. Hardlink solo sullo stesso filesystem; se non possibile, copia. Non promettere sandbox per software non conforme.
- Lo state esclusivo in cache è effimero per scelta; se l'utente vuole conservarlo, deve poterlo copiare/salvare esplicitamente in una posizione persistente. Nessuna struttura o politica di pulizia approvata. La cache non va eliminata implicitamente mentre contiene l'unica copia di dati che l'utente desidera mantenere.
- Per sviluppo, preferire accesso diretto ai sorgenti quando il runtime lo consente. Hardlink a sorgenti permette visibilità in-place, ma editor che sostituiscono inode e aggiunte/eliminazioni non si riflettono automaticamente nella cache; per casi che richiedono albero fisico, aggiornare la vista prima di esecuzione/build quando necessario. Nessuna sincronizzazione continua automatica prescritta. Build output separati da sorgenti e pkg.
- Il symlink di default esternalizza state, non impedisce all'eseguibile di scrivere altrove. Conformità a contratto del prodotto, non guardia generalizzata.
- Le indicazioni su cache non impongono hardlink per tutti i prodotti, né aggiungono directory root senza decisione. Il ruolo e il contratto dettagliato di launcher, pkg_integrate, context/state/osarch e mk restano da definire.

## Stato e confini
Fase specification; fotografia statica iniziale completata; vincoli A01–A17 approvati (state per nome preferenza provvisoria), architettura completa ancora aperta. Implementazione circoscritta lntree completata e testata localmente; nessuna implementazione generale autorizzata.

## Relazioni
Root indipendente; nessuna dipendenza formale imposta. Coordinare con [m-os-context-js-libs](../m-os-context-js-libs/task-state.md), [rsudo-deploy](../rsudo-deploy/task-state.md), [m-os-shell-libs](../m-os-shell-libs/task-state.md) e [textedit-app-service](../textedit-app-service/task-state.md). I primi due forniscono rispettivamente evidenze JS e caso shell. Nessuna modifica alle loro decisioni o stato; eventuale dipendenza formale da valutare dopo analisi.

Baseline attiva [v013](baseline-v013.md), [v012](baseline-v012.md) storica, [v011](baseline-v011.md) storica, [v010](baseline-v010.md) storica, [v009](baseline-v009.md) storica, [v008](baseline-v008.md) storica, [v007](baseline-v007.md) storica, [v006](baseline-v006.md) storica, [v005](baseline-v005.md) storica, [v004](baseline-v004.md) storica, [v003](baseline-v003.md) storica, [v002](baseline-v002.md) e [v001](baseline-v001.md) storiche; [specifica](task-specification.md); ultimo evento EV-0020. [P02](context-state-proposal-p02.md) aggiorna [P01](context-state-proposal-p01.md), che resta storico. [Fotografia as-is](runtime-as-is-2026-12-09.md). Prossimo passo: definire contratti e responsabilità minimali per package normale, cache privata e sviluppo; layout state/context ancora aperti. [Caso servizio/cache P03](service-cache-use-case-p03.md): servizio dedicato in cache, normale utente dal pkg; ownership root standard proposta, valutazione aperta. Nessun codice o test.

[Proposta P04 — primitive filesystem](filesystem-primitives-p04.md): chiarimento operatore su due primitive generiche low-level, symlink lista e hardlink ricorsivo; nomi e dettagli ancora aperti. 

## Vincolo A18 — portabilità POSIX delle primitive filesystem

Richiesta esplicita operatore, checkpoint 8: i comandi low-level di creazione symlink lista e replica hardlink ricorsiva devono essere rigorosamente POSIX compliant e usare solo utility e opzioni garantite dallo standard POSIX. Non dipendere da GNU Coreutils, Bash o altri strumenti/estensioni non standard. A18 è approvato; la scelta tra uno o due comandi, nome, sintassi e precisa edizione POSIX di riferimento sono ancora aperti. Proposta conservativa: sottoinsieme POSIX.1-2017 anche sui sistemi conformi alle edizioni successive, senza dipendere da utility introdotte soltanto nell'edizione 2024.

[Proposta P05](filesystem-primitives-p05.md): unico comando linkdir a due modalità, sottoinsieme POSIX.1-2017 proposto; interfaccia approvata salvo nome al checkpoint 9. Nessun test o implementazione.


## Vincolo A19 — utility unica, interfaccia e destinazione

Checkpoint 9: l'operatore approva P05 salvo il nome. Un solo comando con modalità esclusive `-s [-r]` (symlink assoluti per default, relativi con -r) e `-h` (hardlink ricorsivi), sintassi DEST SOURCE..., solo shell/tool/opzioni POSIX. Riferimento conservativo POSIX.1-2017. Utility generica e senza semantica pkg/context/cache. Nessun aggiornamento o cleanup implicito. Nome proposto dall'operatore: lntree, condizionato all'assenza di conflitti. Implementazione autorizzata direttamente sul branch main di m-os, path comandi di sistema, soltanto se il nome va bene. Il controllo ha trovato prodotti esistenti con nome lntree; pertanto condizione non soddisfatta e nessuna modifica al prodotto. Nome alternativo m-lntree proposto, non approvato. Dettagli tecnici restanti da implementare/verificare secondo P04/P05.

[P06](filesystem-primitives-p06.md): conflitti nome lntree verificati; blocco nome superato esplicitamente al checkpoint 10.


## Decisione A20 — nome lntree e autorizzazione circoscritta

Checkpoint 10: l'operatore sceglie esplicitamente lntree nonostante i prodotti omonimi individuati, superando la condizione sul nome di A19, e autorizza la realizzazione sul branch main di m-os, path sys/bin. L'autorizzazione riguarda solo l'utility filesystem, non l'implementazione della nuova architettura runtime. Interfaccia e POSIX.1-2017 già approvati in A19.

[Consegna lntree](lntree-delivery.md): m-os/main d81d7ae281639d233b7bcc1e6253d3d2d1ded686, tre file verificati, suite locale PASS; nessuna CI/test host utente. Task principale resta specification.


## Decisione A21 — interfaccia definitiva lntree

Checkpoint 11: l'operatore modifica A19 limitatamente alle opzioni CLI. Un solo flag obbligatorio ed esclusivo: -h hardlink ricorsivi, -r symlink relativi, -a symlink assoluti. Sintassi lntree {-h|-r|-a} DEST SOURCE... . Eliminata -s (e -sr); nessuna alias retrocompatibile. Invariati POSIX.1-2017, semantica filesystem e perimetro di implementazione m-os/main. A21 prevale sulle precedenti descrizioni CLI.

Revisione utility consegnata su m-os/main 93295d8626a9fd00fcc4776a73442c1a04165a14. [Consegna aggiornata](lntree-delivery.md). Test locali PASS e readback verificato; architettura generale invariata.

[P07 — replicazione pkg e state](replicable-pkg-state-p07.md): symlink relativi root/var e lntree -h per istanze, var indipendenti e backup separato. Layout non deciso, baseline v007 invariata.

[P08 — store e repliche runtime](package-store-runtime-replicas-p08.md): direzione proposta dall'operatore pkg store non eseguibile direttamente, repliche pkgv (nome/path aperti), selezione default/provider/state esterna. Verificato state-map v2 catalogo, var runtime entrambe versioni. Baseline invariata.


## Decisioni A22–A24 — livelli package e schema v3

- A22: approvata la separazione concettuale dei tre livelli emersi in P08: pkg = store del software materializzato, non destinato all'esecuzione diretta; pkgv = istanze eseguibili che associano software e state; pkgc = context, selezione/default/provider ed esportazioni/path/env. pkgv e pkgc sono nomi provvisori; collocazione filesystem, identificatori e lifecycle non decisi. Nessuna nuova directory root approvata come layout definitivo. State selezionabile indipendentemente da versione/provider; preservare possibilità di condividere state tra versioni compatibili.
- A23: ogni evoluzione del contratto/schema pkg-catalog, anche marginale, va introdotta in v3, non alterando gli schemi v1/v2. A05 è precisato: v2 base di riferimento, v3 nuovo target; estensioni link/lib/js e link/lib/so in v3. Non implica congelamento dei normali aggiornamenti di contenuto del catalogo compatibili con gli schemi storici.
- A24: v3 mantiene state-map/ come dichiarazione nel catalogo; la proiezione materializzata dello state è denominata state/ anziché var/. I link relativi da root verso state devono essere predisposti coerentemente con la profondità del path. I nomi e le strutture dello state globale e dei riferimenti di default rimangono aperti.

Decisioni esplicite dell'operatore al checkpoint 15, consolidate come vincoli di progetto. Nessuna approvazione di dettagli ulteriori o autorizzazione alla modifica di m-os/pkg-catalog. Compatibilità, migrazione e contratti di integrazione/selezione da progettare.

[P09](package-levels-schema-v3-p09.md): delta schema e livelli approvati; nessuna implementazione.


## Decisione A25 — materializzazione completa dello state

Checkpoint 16: l'operatore stabilisce che state/ nello store e nelle nuove istanze contenga inizialmente lo state di default e, in ogni caso, tutte le sette sottodirectory delle aree (conf, data, home, cache, log, run, tmp), anche vuote. La mappatura dello state deve essere materializzata integralmente: può comprendere file e directory distinti, percorsi annidati e destinazioni che non coincidono con il percorso originale nella root. I symlink relativi della root devono avere destinazioni predisposte coerentemente con la mappatura. Non rinviare la preparazione al primo avvio. Per nuove istanze i dati mutabili sono copie indipendenti o appartenenti allo state esplicitamente selezionato, mai hardlink al default dello store. Il requisito iniziale non implica azzerare uno state già esistente o selezionato. Struttura esatta del descrittore v3, gestione dei contenuti iniziali mancanti e ruolo di default/ rispetto a state/ da definire; non inventare file di configurazione vuoti o cambiare il tipo degli oggetti implicitamente. Nessuna autorizzazione alla modifica dei prodotti.

[P10](state-materialization-p10.md): struttura ed esempio operatore, contratto inizializzazione store/istanze; formato mapping v3 e ruolo default/ aperti.


## Decisione A26 — state uniforme e rimozione di default/

Checkpoint 17: l'operatore approva l'eliminazione di default/ nello schema v3 e introduce state/ anche nel pkg-catalog v3, per uniformare il modello. state-map/ resta la dichiarazione della mappatura, necessaria alla creazione dei symlink durante l'installazione, senza responsabilità di risoluzione a runtime. state/ nel catalogo contiene i contenuti iniziali dichiarati dal catalogo; state/ nello store contiene lo state di fabbrica completamente materializzato e costituisce il template; state/ nell'istanza contiene lo state operativo iniziale o quello selezionato. Nessuna directory default/ separata in v3. A25 resta valido: sette aree sempre presenti nella materializzazione, mapping completo, nessuna condivisione involontaria di dati mutabili. La mappa deve essere risolta in fase di installazione, non di avvio. Il formato preciso della mappa, la composizione fra contenuti originali dell'artefatto e contenuti state/ forniti dal catalogo (inclusa precedenza in caso di sovrapposizioni), la rappresentazione dei percorsi/dir vuote nel catalogo Git e l'eventuale conservazione diagnostica del descrittore non sono ancora decisi. Nessuna modifica agli schemi v1/v2 o ai prodotti autorizzata.

[P11](uniform-state-p11.md): state/ uniforme dal catalogo allo store alle istanze; default/ eliminata per v3. Formato mapping e composizione factory aperti.


## Decisione A27 — state-map a coppie e state iniziale autorevole

Checkpoint 18. L'operatore definisce state-map come elenco di coppie (sorgente, destinazione). La sorgente è un percorso relativo a root/ del pkg, la destinazione un percorso relativo a state/ del pkg (il secondo riferimento a "sorgente" nel messaggio è interpretato come destinazione, coerentemente con la coppia e gli esempi precedenti). Durante installazione/materializzazione, il path sorgente nel payload viene rimosso e sostituito dal symlink relativo verso la destinazione materializzata in state/. Il contenuto state/ dichiarato nel catalogo v3 è la fonte autorevole del default state; nessun recupero, estrazione, fusione, confronto o fallback implicito dai contenuti dello state presenti nel payload. La responsabilità di predisporre default equivalenti all'originale oppure volutamente diversi, funzionanti e coerenti con gli altri pkg (es. hotkey omogenee), è del preparatore del pkg. A25–A26 restano validi: tutte e sette le aree e tutte le destinazioni necessarie predisposte in installazione, nessun default/ in v3, dati mutabili indipendenti nelle istanze salvo condivisione di state esplicitamente selezionato. Il formato di serializzazione delle coppie, la rappresentazione di directory vuote nel catalogo Git e il comportamento per una mappa incompleta/malformata sono dettagli ancora da definire; non inventare file di configurazione mancanti. Nessuna autorizzazione alla modifica di m-os o pkg-catalog.

[P12](state-map-catalog-precedence-p12.md): contratto logico coppie e precedenza esclusiva catalogo approvati; serializzazione e target mancanti da precisare.


## Decisione A28 — state-map a terne con precedenza per mapping

Checkpoint 19: l'operatore rivede A27 per la precedenza dello state. state-map è un elenco di terne (precedence-flag, sorgente relativa a root/, destinazione relativa a state/). Il flag stabilisce se l'eventuale oggetto originale del payload prevale sul default del catalogo oppure viceversa. A28 sostituisce le affermazioni precedenti di precedenza esclusiva del catalogo e di assenza assoluta di recupero dal payload: il recupero del payload è ora esplicitamente selezionabile per mapping. Invariati la sostituzione del path sorgente con symlink relativo, state/ come unico template materializzato nello store, sette aree sempre presenti, divieto di duplicazione default/, distinzione store/instance/context e responsabilità del preparatore per coerenza applicativa. Nomi/valori del flag, comportamento puntuale se un oggetto manca o entrambi mancano, semantica sostituzione intero albero vs merge, formato di serializzazione, caratteri ammessi e dettagli dei path sono ancora da approvare. Nessuna modifica prodotto autorizzata.

[P13](state-map-triples-format-p13.md): terne approvate; flag r/s, TSV con path testuali esclusi NUL/TAB/CR/LF e precedenza intero oggetto proposti, non approvati. P12 precedenza esclusiva storica/superata.


## Decisione A29 — contratto state-map v3 approvato

Checkpoint 20: l'operatore approva integralmente P13 e la proposta sullo slash finale del checkpoint 19. Il file state-map è TSV, tre campi non vuoti per riga (flag, sorgente relativa a root/, destinazione relativa a state/), separati da due TAB letterali, terminatore LF, senza quoting, escaping o valutazione shell. Flag r: prevale root/payload; s: prevale state/catalogo. Se un solo oggetto esiste, utilizzare quello; se entrambi esistono, scegliere integralmente l'oggetto prevalente, anche per directory, senza merge. Se nessuno esiste, lo slash finale nella destinazione dichiara directory da creare; senza slash e in assenza di entrambi gli oggetti, errore, non creare un file vuoto arbitrariamente. Le sette aree obbligatorie sono sempre directory. Path testuali con spazi, accenti, punteggiatura e backslash letterali ammessi; esclusi NUL/TAB/CR/LF. Path relativi confinati alle rispettive root; nessuna uscita tramite .. o altri meccanismi. Lettura mediante shell POSIX.1-2017, IFS= read -r e separazione esplicita dei campi, nessuna dipendenza da parser esterno. Materializzazione completa durante installazione, sostituzione del sorgente con symlink relativo, nessuna interpretazione a runtime. A29 risolve le alternative di precedenza, serializzazione e target mancanti di A28/P13. La convenzione slash finale è sul target, non sul nome del symlink da creare. Dettagli minori di parsing (commenti/righe vuote, normalizzazione), gestione delle mappe incompatibili e implementazione rimangono da definire; non sono necessarie ulteriori scelte di principio sul modello. Nessuna autorizzazione alla modifica dei prodotti; fase specification invariata.

[P14](state-map-contract-p14.md): P13 integralmente approvata con slash finale directory; contratto state-map consolidato. Nessun codice prodotto.

[P15 — Context, selezione, proiezione ed environment](context-selection-environment-p15.md): proposta di struttura pkg/provider/bin/lib/env, default come context ordinario, proiezioni symlink, env condiviso distinto da env applicativo, stack nativo o base indipendente. Baseline v013 invariata; proposta in attesa di approvazione, nessun codice prodotto.
