# Discovery Mode — dettaglio

Si apre solo quando si mappa un progetto **da zero** (nessun `pmap/INDEX.md` esiste). Nelle sessioni d'uso della mappa, che sono il caso ricorrente, non serve: per questo sta fuori dal corpo di SKILL.md.

## Step 0: Rileva il tipo di progetto

Esegui il **project type detection** del protocollo (`../project-mapper/references/discovery-protocol-generic.md` §Phase 0). Identifica: linguaggio/i, framework, package manager, tipo di applicazione (backend API / frontend SPA / full-stack / library / data pipeline / static site), monorepo vs single-project.

Output: una sentenza tipo *"Python + Django + Postgres + Celery + Redis, single-project, package manager uv"*.

Se rilevi marker Unity (`Assets/` + `ProjectSettings/` + `Packages/manifest.json`) → fermati, usa `unity-project-mapper-setup`.

## Step 1: Conferma scope, location e opzioni con l'utente

Chiedi all'utente **tutte e 5 le scelte sotto**. Il tool `AskUserQuestion` accetta **max 4 domande per chiamata** → spezza su **più chiamate sequenziali** (es. 4 + 1), una scelta = una domanda separata (due scelte distinte in una multiSelect si confondono). Ognuna ha un default e l'utente può accettarli in blocco, ma vanno mostrate tutte, anche solo con «default: X» accanto: due di queste (regola nel `CLAUDE.md`, auto-update) cambiano file e abitudini dell'utente.

| # | Scelta | Default |
|---|---|---|
| 1.a | Depth (Quick/Standard/Deep) | Standard |
| 1.b | Location della cartella `pmap/` (Root / `.claude`) | Root |
| 1.c | Mappa Full o Progressive | Progressive |
| 1.d | Regola "Mappa progetto" nel CLAUDE.md (sì/no) | Sì |
| 1.e | Auto-update mappa (fine task / on commit / manuale) | Manuale |

Dettaglio di ogni scelta:

#### 1.a Depth

| Depth | Output | Quando |
|---|---|---|
| **Quick** | ~4 file topic, ~10k c totali | Prototype, script, piccoli tool. Solo metadata + entry + struttura |
| **Standard** | ~7-9 file topic, ~25k c totali | Default. Web app medie, libraries serie, monorepo piccoli. Aggiunge architecture, critical systems, conventions |
| **Deep** | 9 topic + sotto-topic, ~50k+ c totali (ogni file ≤ ~6000 c) | Sistemi grossi, legacy, mission-critical. Aggiunge dettaglio singoli moduli, relazioni complete, lessons |

Se non specifica, **proponi Standard**.

#### 1.b Location della cartella `pmap/`

Dove salvare la cartella generata (la scelta è permanente per questo progetto). Tutti i file (`INDEX`, `map/*.md`, `STATUS`, `STATUS.archive`, `CHANGELOG`) stanno **dentro `pmap/`**.

| Location | Path | Committabile? | Quando |
|---|---|---|---|
| **Root (committata)** | `<ProjectRoot>/pmap/` | ✅ Sì | Default consigliato. Condivisa col team via git |
| **`.claude/` (locale)** | `<ProjectRoot>/.claude/pmap/` | ❌ No (gitignore consigliato) | Mappa personale, non inquinare il repo, o niente permessi di scrittura su root |

Se non specifica, **proponi Root**.

#### 1.c Mappa intera o progressiva

| Opzione | Comportamento | Token |
|---|---|---|
| **Progressive** (default consigliato) | Seed minimo ora (metadata + entry points + struttura cartelle), poi cresce coi task (Grow). Topic non toccati = ⬜, senza file | Spesa diluita, paghi solo ciò che tocchi |
| **Full** | Mappa tutto subito secondo depth | Spesa grossa una-tantum |

Se non specifica, **proponi Progressive** — allineato a "un task a sessione" e al risparmio token. Eccezione: se l'utente chiede esplicitamente "mappa completa / voglio sapere tutto" → Full.

#### 1.d Regola "Mappa progetto" nel CLAUDE.md (sì / no)

Aggiungi al `CLAUDE.md` del progetto la regola che punta a `pmap/INDEX.md` (template `../project-mapper/assets/claude-rule-mappa.md`). È l'unico aggancio *always-on* che fa leggere la mappa all'avvio, prima ancora che la skill si attivi — quindi è l'unica cosa che la skill di mapping ha titolo di scrivere nel CLAUDE.md (la sua interfaccia).

| Opzione | Comportamento |
|---|---|
| **Sì** (default) | Appendi la regola come **nuova regola numerata** in fondo al `CLAUDE.md` (numero = max heading `## <n>.` esistente + 1), col path secondo la location scelta in 1.b. Idempotente (vedi Step 4). Chiedi conferma prima di scrivere |
| **No** | Non toccare il CLAUDE.md. La mappa resta consultabile ma nessun aggancio all'avvio: dovrai dire tu "leggi `pmap/INDEX.md`" |

Se non specifica, **proponi Sì**: senza questa regola nessuno legge la mappa all'avvio. Il `CLAUDE.md` è dell'utente: si scrive solo dopo la sua conferma.

> **Workflow rules opzionali** (gate anti-correzione + stop-to-test, `../project-mapper/assets/workflow-rules.md`): sono regole di *come lavorare*, separate dal mapping. Non fanno parte delle 5 domande e non si propongono: si installano solo se l'utente le chiede («aggiungi anche le workflow rules»). Installazione e rimozione → `reconfigure-protocol.md` §E.

#### 1.e Auto-update della mappa (quando aggiornarla)

Quando mantenere i file di `pmap/` sincronizzati col codice.

| Opzione | Comportamento |
|---|---|
| **A fine task** | A fine di ogni task Claude aggiorna mappa e status **da solo**, senza che tu lo chieda: topic toccati, marcatori, riga CHANGELOG, STATUS. In sessione, nessun hook. Con una mappa Progressive è la scelta che la fa crescere |
| **On commit** | Hook git che ricorda o esegue l'update al `git commit` (setup → `auto-update-setup.md`) |
| **Manuale** (default) | Aggiorni quando vuoi, o quando Claude rileva drift |

Il default resta **Manuale** perché è l'unica opzione che non cambia il comportamento delle sessioni senza che l'utente l'abbia scelto. Con **A fine task**, completato il lavoro, Claude esegue Grow/Update (`../project-mapper/references/grow.md` §Auto-update) senza chiedere conferma: è ciò che lascia la mappa pronta per la sessione dopo.

#### Sessione non interattiva (`-p`, subagent, background)

Non puoi fare domande: usa i default e non toccare nulla che richieda consenso.
- **Depth**: Standard
- **Location**: Root. `.claude/` solo se Root non è scrivibile.
- **Mode**: **Progressive** (Seed) — non spendere il discovery completo senza mandato.
- **Regola Mappa progetto**: non scriverla nel `CLAUDE.md`: è un file dell'utente. La mappa resta consultabile da `pmap/INDEX.md`.
- **Auto-update**: Manuale. Nessun hook git.
- **Hook di guardia**: non installarlo.

Nel report finale elenca cosa non è stato fatto per mancanza di consenso e come attivarlo («riconfigura project-mapper»).

## Step 2: Carica reference specifica per il tipo di progetto

In base al tipo rilevato in Step 0:

| Tipo rilevato | Reference da caricare |
|---|---|
| Python (Django/FastAPI/Flask/data science) | `../project-mapper/references/python-patterns.md` |
| Node.js / TypeScript | `../project-mapper/references/node-patterns.md` |
| Web statico / SPA frontend | `../project-mapper/references/web-static-patterns.md` |
| Go / Rust / Java / Kotlin / altro backend | `../project-mapper/references/backend-other-patterns.md` |

**Non leggere tutte le reference** — solo quella/e applicabili. Multi-stack (es. backend Python + frontend React in monorepo) → leggi entrambe.

## Step 3: Esegui il discovery protocol (filtrato per mode/depth)

`../project-mapper/references/discovery-protocol-generic.md`. **Non leggerlo intero**: esegui solo le fasi che la tua mode/depth richiede.

Quali fasi per quale modo (Seed / Full / Grow) e per quale depth (Quick / Standard / Deep) lo dice il protocollo stesso, in testa (§Modes) e in §Depth filtering: quelle due tabelle sono l'unica fonte.

- **Mode Progressive** → esegui solo il **Seed**: scheletro minimo, resto ⬜. Crescerà coi task (Grow).
- **Mode Full** → esegui le fasi 1→6 filtrate per depth.

I **marcatori di copertura** (⬜/🟡/✅) vivono **solo in `INDEX.md`** (routing table), non nei file `map/`. Quando un topic è ⬜, 🟡 o ✅ → `../project-mapper/references/grow.md` §I marcatori.

## Step 4: Genera la cartella `pmap/`

Crea la cartella `pmap/` nella location scelta in Step 1.b e genera i file dai template:
- Root → `<ProjectRoot>/pmap/`
- `.claude/` → `<ProjectRoot>/.claude/pmap/` (crea le cartelle se mancano)

| File | Template | Note |
|---|---|---|
| `INDEX.md` | `../project-mapper/assets/index_template.md` | Frontmatter (Location, Project type, Depth, Mode, **Auto-update**, Project, Date) + routing con **copertura** ⬜/🟡/✅ per topic + "DA QUI" |
| `map/N-topic.md` | `../project-mapper/assets/topic_template.md` | **Un file per topic esplorato**; Progressive lascia ⬜ in INDEX (nessun file) i topic non esplorati |
| `STATUS.md` + `STATUS.archive.md` | `../project-mapper/assets/project_status_template.md` | STATUS solo task corrente; backlog e topic ⬜ ("Aree Grow") → archivio |
| `CHANGELOG.md` | `../project-mapper/assets/changelog_template.md` | Prima riga: "Mappa generata" |

La copertura e il frontmatter stanno **solo in INDEX** (non duplicati nei file `map/`). Il campo `Auto-update` registra la scelta 1.e così le sessioni future la rispettano senza richiederla. Topic 5 (Domain Models) e 6 (API Schema) sono condizionali: se non applicabili al progetto marcali `n/a` in INDEX invece di ⬜.
Valgono le Regole di `../project-mapper/SKILL.md`: un file per topic, mai `MAP.md`; soglie in caratteri (topic ~6000 c → sotto-topic `map/N.M-….md` + riga in INDEX); voci `file:riga` + una riga, niente paragrafi.

Se **Step 1.d = Sì**, appendi la regola "Mappa progetto" al `CLAUDE.md` del progetto — con **numero dinamico** e **check di idempotenza**:
1. Leggi il `CLAUDE.md`. Se non esiste → non crearlo solo per questa regola (da sola serve a poco senza le altre regole di progetto): segnalalo e chiedi all'utente se crearne uno minimale.
2. Cerca un heading `## <n>. Mappa progetto`.
   - **Presente** → già installata. NON ri-appendere; al più aggiorna il path se hai cambiato location. Segnala "regola già presente".
   - **Assente** → calcola `N` = (massimo numero tra gli heading `## <n>. …`) + 1; prendi `../project-mapper/assets/claude-rule-mappa.md`, sostituisci `{{N}}` con `N` e `{{PMAP}}` col path della location (1.b: `pmap` oppure `.claude/pmap`); appendi in fondo.
3. Chiedi conferma prima di scrivere sul `CLAUDE.md` dell'utente.

(L'heading `## <n>. Mappa progetto` fa da sentinella — zero marker aggiunti. Se il CLAUDE.md non usa numeri, appendi come heading non numerato `## Mappa progetto`.)

## Step 4-bis: hook di guardia (opt-in)

Gli avvisi `PMAP GONFIO` / `SFORATO` / `COPERTURA` / `INDICE` / `VECCHIO` esistono solo se l'hook è installato: senza, le soglie restano una regola scritta. Proponilo **una volta**, in una riga («installo l'hook che controlla la dimensione dei file della mappa? Aggiunge due voci alle impostazioni locali del progetto»).

- Sì → installa seguendo `../project-mapper/references/hook-setup.md` §Installazione (su macOS e Linux: §macOS e Linux).
- No → non insistere; nel report scrivi che si attiva con «allinea project-mapper».
- Sessione non interattiva → non installare.

La stessa regola del consenso vale ovunque (riconfigurazione, migrazione): è scritta in `hook-setup.md` §Consenso.

## Step 5: Conferma con l'utente

**Se l'utente è disponibile** (modalità interattiva):
Mostra la mappa generata e chiedi:
- "Ti sembra corretta? C'è qualcosa di critico che ho perso?"
- "Vuoi che aggiunga sezioni specifiche?"

Lascia che l'utente arricchisca con conoscenza tribale (lessons learned, gotcha specifici, "non toccare X perché Y").

**Sessione non interattiva** (`-p`, subagent, background):
Non fermarti a chiedere. Inferisci dalle evidenze del codice e marca esplicitamente come "speculative":
- Lessons learned (topic 7) → scrivi "**[Inferito dall'analisi]**: ..." prima di ogni entry
- Things to NOT touch (topic 8) → basa sulle complessità rilevate (migrations, generated code, config master)
- Convenzioni → estraile dai pattern di naming osservati nel codice

Aggiungi nel "DA QUI" di `INDEX.md` una nota: *"Topic 7 e 8 generati automaticamente senza input umano. Validare con il team."*
