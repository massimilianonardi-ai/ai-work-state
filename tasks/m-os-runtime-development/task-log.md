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
