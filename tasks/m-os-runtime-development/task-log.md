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
    source_checkpoint: 1
    relation: "explicit task creation and initial requirements"
source:
  authority: "Operator request, 2026-12-09; candidate details distinguished from accepted constraints"
  revision: "2026-12-09T10:06:00+01:00 / checkpoint 1"
---

# Task log — m-os — architettura runtime e ambiente di sviluppo

### EV-0001 — 2026-12-09T10:06:00+01:00 — Creazione task
- Fonte: richiesta esplicita, conversazione 2026-12-09_10-06_a40befa5-a545-46c6-9c34-04f15b89f380, checkpoint 1.
- Obiettivo: contratto runtime comune prima dell'integrazione sviluppo; preservare pkg install e abilitare sviluppo da repo Git indipendenti, dipendenze installate, switch e test senza release; shell, JS, Java, C/C++.
- Evidenze: elenco task e stato rsudo-deploy e m-os-context-js-libs letti dal repository state; precedente rifiuto documentato di pseudo-pacchetti manuali e decisioni JS da preservare/riconciliare.
- Decisione: requisiti espliciti registrati; workflow design-only come interpretazione iniziale della richiesta di architettura, non autorizzazione di implementazione. Root indipendente; relazioni informative, nessun altro task modificato.
- Effetto: inizializzazione baseline v001 e specifica draft; nessun codice o test runtime eseguito.

### EV-0002 — 2026-12-09T10:25:25+01:00 — Fotografia runtime as-is
- Fonte: checkpoint 2, richiesta esplicita di analisi dello stato attuale.
- Evidenze statiche: m-os 7a0c9de351bb9f1bb72850445c62890608db736a, m-mk 9475f8a1785772532becd4f877f243c26ab1a2a6; letti entrypoint m, context, state-path, pkg install/integration/provider/launcher, mk engine/manual; [fotografia](runtime-as-is-2026-12-09.md).
- Risultato: separazione install/materializzazione/default/contesto/exec; source resolution assente in context e launcher vincolato a pkg; precedenza PATH dipende da bootstrap vs context; stateful var legato a current; JS proposal non implementata; mk delega già context e supporta dipendenze di progetto.
- Limiti: nessun test runtime o osservazione host, catalogo effettivo non inventariato; niente modifiche product. Nessuna decisione architetturale nuova approvata. Phase specification invariata.

### EV-0003 — 2026-12-09T10:53:44+01:00 — Vincoli architetturali espliciti
- Fonte: checkpoint 3, decisioni dell'operatore.
- Decisioni A01–A10: root minima m/sys/src/pkg, nessuna ulteriore directory o symlink implicita, v2 con js/so, tre sole variabili piattaforma, sette aree state, catalogo e processo install mantenuti, integrazione pkg da definire, context/state/osarch riprogettati da zero, ruolo mk prima e implementazione rivista alla fine.
- Effetto: nuova baseline v002; v001 e fotografia as-is immutate. R01 precisato. Layout interno, state location, esportazione/risoluzione, launcher, compatibilità/migrazione restano aperti. Nessuna modifica a task correlati o prodotti; nessun test. Fase specification invariata.

### EV-0004 — 2026-12-09T11:24:53+01:00 — Discussione context/state
- Fonte: checkpoint 4; indicazioni operatore su bin/env stack, state corrente per pkg e istanze native, symlink/hardlink/copy.
- [Proposta P01](context-state-proposal-p01.md): separare context e state; vista fisica e composizione per package, evitare residui di export; state nativo o link, real tree con hardlink immutabili/copy se necessario; switch globale solo a riposo; mk delega al runtime.
- Stato: proposta non approvata, baseline v002 invariata; nessun test o modifica ai prodotti o task correlati. Fase specification.

### EV-0005 — 2026-12-09T11:57:46+01:00 — Correzioni operatore a P01
- Fonte: checkpoint 5. Rifiutati resolver/coerenza automatica delle sovrapposizioni, generazioni atomiche, layout state precedente. Context secondo semantica nativa e responsabilità utente; preferenza state per nome e gestione copie/istanze; symlink di protezione root anche con env/CLI; cache fisica hardlink payload e state effimero separato, possibile riuso per sviluppo; osarch da env, nessun symlink; sei principi confermati.
- [Baseline v003](baseline-v003.md), [P02](context-state-proposal-p02.md). V002/P01 preservate. Dettagli non decisi. Nessun codice, test o modifica ai task collegati; phase specification invariata.

### EV-0006 — 2026-12-09T12:05:39+01:00 — Caso d'uso cache servizio e ownership
- Fonte: checkpoint 6, nota esplicita per futura memoria. Prodotto misto: demone con utente dedicato in cache fisica hardlink e utente normale dalla pkg dir; proposta ownership root installata all'utente servizio nel caso standard.
- [P03](service-cache-use-case-p03.md): registrato caso e valutazione ownership directory/file/state, limiti inode condivisi, ciclo di vita state servizio. Ownership standard ancora aperta; baseline v003 invariata. Nessun prodotto o task correlato modificato, nessun test.

### EV-0007 — 2026-12-09T12:31:55+01:00 — Primitive filesystem
- Fonte: chiarimento operatore, checkpoint 7. Non nuovi comandi di alto livello context/cache, ma primitive generiche di creazione directory con symlink assoluti/relativi e replica ricorsiva via hardlink.
- [P04](filesystem-primitives-p04.md): contratto richiesto e dettagli proposti; uso da pkg/context/mk/launcher, indipendenza da dominio, niente registry o lifecycle implicito. Nomi e semantica dettagliata aperti. Baseline v003 invariata, nessun codice o test.

### EV-0008 — 2026-12-09T12:37:53+01:00 — Portabilità POSIX delle primitive
- Fonte: checkpoint 8, richiesta esplicita POSIX e domanda uno/due comandi.
- Vincolo A18 nella [baseline v004](baseline-v004.md): solo POSIX shell, tool e opzioni standard per le primitive filesystem. [P05](filesystem-primitives-p05.md): raccomandazione unico linkdir, due modalità esclusive, sottoinsieme 2017 proposto; scelte non approvate. V003 immutata; nessun codice/test, fase specification.

### EV-0009 — 2026-12-09T12:43:02+01:00 — Approvazione utility unica, conflitto nome
- Fonte: checkpoint 9. Operatore approva P05 salvo nome, propone lntree e autorizza implementazione m-os/main sys/bin condizionatamente all'assenza di conflitti.
- [Baseline v005](baseline-v005.md) A19; [P06](filesystem-primitives-p06.md): conflitti documentati con prodotti esistenti. Nome alternativo m-lntree proposto, non approvato. Branch main e sys/bin verificati, nessuna modifica a m-os o test; implementazione condizionale sospesa. Phase specification del task principale invariata.

### EV-0010 — 2026-12-09T12:46:11+01:00 — Consegna lntree
- Fonte: checkpoint 10, nome lntree confermato nonostante omonimie; autorizzazione esplicita limitata alla utility su m-os/main sys/bin. [Baseline v006](baseline-v006.md), A20.
- [Consegna](lntree-delivery.md): commit d81d7ae281639d233b7bcc1e6253d3d2d1ded686 verificato; comando, manuale e test in repo; blob comando/test uguali ai testati localmente; suite PASS sotto Dash, Bash POSIX e BusyBox sh. Nessuna CI, macOS/Windows, bootstrap m o installazione verificati. Altri componenti e task correlati invariati. Fase specification del task principale invariata.

### EV-0011 — 2026-12-09T12:56:06+01:00 — Semplificazione CLI lntree
- Fonte: checkpoint 11, richiesta esplicita -h/-r/-a esclusivi. [Baseline v007](baseline-v007.md), A21.
- Commit m-os/main 93295d8626a9fd00fcc4776a73442c1a04165a14; aggiornati comando, manuale e test, verificati ref/blob/mode. Suite locale PASS sh/Dash/Bash POSIX/BusyBox sh, controllo target e opzioni. Nessuna CI/test host utente o altri componenti modificati. Fase specification del task principale invariata.

### EV-0012 — 2026-12-09T13:11:47+01:00 — Replicazione pkg e state indipendenti
- Fonte: checkpoint 13, approvazione semantica attuale lntree e osservazione operatore su symlink relativi verso var e backup state.
- [P07](replicable-pkg-state-p07.md): registrato uso di lntree -h per istanze, separazione esplicita var/state, nessuna condivisione dati mutabili. Nessun nuovo layout approvato, baseline v007 invariata, nessun codice o nuovo test.

### EV-0013 — 2026-12-09T13:23:18.665+01:00 — Store e repliche runtime
- Fonte: checkpoint 14, direzione operatore verso store puro e repliche eseguibili, selezione separata. [P08](package-store-runtime-replicas-p08.md): distinzione catalogo state-map/ v2 rispetto a var/ materiale, verificata in catalogo e codice. Nome, path e dettagli aperti; baseline v007 invariata, nessun codice o test.

### EV-0014 — 2026-12-09T13:44:37.339+01:00 — Livelli package e schema v3
- Fonte: checkpoint 15. Operatore approva pkg/store, pkgv/instance, pkgc/context (ultimi due nomi provvisori); ogni evoluzione schema in v3, link/lib/js e so, state-map invariato, proiezione state/ invece di var/.
- [Baseline v008](baseline-v008.md), A22–A24; [P09](package-levels-schema-v3-p09.md). Layout, compatibilità, migrazione e integrazione da definire. Nessun codice prodotto o test; fase specification invariata.

### EV-0015 — 2026-12-09T13:57:57.936+01:00 — Materializzazione completa dello state
- Fonte: checkpoint 16. Operatore definisce state/ iniziale di default nello store e nelle istanze, tutte le sette aree sempre presenti, materializzazione integrale dei percorsi mappati anche non lineari.
- [Baseline v009](baseline-v009.md), A25; [P10](state-materialization-p10.md). Distinzione dati iniziali e state esistente, niente hardlink mutabili. Formato mapping v3 e ruolo default/ aperti. Nessuna modifica prodotto o test; fase specification invariata.

### EV-0016 — 2026-12-09T14:07:13.734+01:00 — State uniforme dal catalogo alle istanze
- Fonte: checkpoint 17. Operatore approva rimozione default/, state/ anche in pkg-catalog v3, state-map/ per generare i symlink durante installazione.
- [Baseline v010](baseline-v010.md), A26; [P11](uniform-state-p11.md). Formato mapping, composizione dei default dell'archivio e del catalogo, directory vuote e metadati diagnostici da definire. Nessun codice prodotto o test; fase specification invariata.

### EV-0017 — 2026-12-09T14:20:05.660+01:00 — State-map a coppie e precedenza del catalogo
- Fonte: checkpoint 18. Operatore definisce coppie root-relative/state-relative, rimozione oggetto sorgente e sostituzione con symlink; default state del catalogo autorevole, preparatore responsabile dei contenuti equivalenti o personalizzati.
- [Baseline v011](baseline-v011.md), A27; [P12](state-map-catalog-precedence-p12.md). Nessun recupero/merge del payload. Modello logico definito; formato fisico e target mancanti ancora aperti. Nessun codice prodotto o test; fase specification invariata.

### EV-0018 — 2026-12-09T14:26:40.192+01:00 — State-map a terne con precedenza
- Fonte: checkpoint 19. Operatore modifica A27: precedenza configurabile per mapping, terne flag/sorgente/destinazione. [Baseline v012](baseline-v012.md), A28.
- [P13](state-map-triples-format-p13.md): proposta flag r/s, precedenza intero oggetto con fallback se un solo oggetto esiste, TSV senza escape con path testuali esclusi NUL/TAB/CR/LF. Regole di target mancanti e formato ancora da approvare. Nessun codice prodotto o test; fase specification invariata.

### EV-0019 — 2026-12-09T14:29:33.046+01:00 — Approvazione contratto state-map v3
- Fonte: checkpoint 20, approvazione integrale P13 e convenzione slash finale del checkpoint 19. [Baseline v013](baseline-v013.md), A29; [P14](state-map-contract-p14.md).
- TSV flag r/s, fallback unico oggetto presente, precedenza intero albero, path testuali esclusi NUL/TAB/CR/LF, slash finale per directory mancante, errore se file assente da entrambe le parti. Nessuna modifica prodotto o test; fase specification invariata.

### EV-0020 — 2026-12-09T14:58:38.473+01:00 — Proposta context
- Fonte: checkpoint 21, continuazione autorizzata della progettazione context. [P15](context-selection-environment-p15.md): selezioni pkg/provider a istanze via symlink, default context ordinario, bin/lib/env come proiezioni preparate, stack nativo. Verifica statica facility java/nodejs e distinzione env di prodotto. Proposta non approvata; baseline v013 invariata. Nessun codice prodotto o test; fase specification invariata.
