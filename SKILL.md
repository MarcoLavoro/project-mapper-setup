---
name: project-mapper-setup
description: >-
  Genera da ZERO la mappa architetturale `pmap/` di un progetto software non-Unity (Python, Node.js, web statico, Go, Rust, Java/Kotlin), oppure riconfigura o migra una mappa esistente. Usala solo quando `pmap/INDEX.md` NON esiste ancora o su richiesta esplicita: progetto con package manager (package.json, pyproject.toml, Cargo.toml, go.mod…) non ancora mappato, «mappa questo codebase», «non conosco questo progetto», «riconfigura project-mapper», «sposta il project map», «migra il vecchio PROJECT_MAP.md», «allinea project-mapper», avviso «PMAP VECCHIO». Mappa già presente da consultare o aggiornare → `project-mapper`. Progetto Unity → `unity-project-mapper-setup`.
compatibility: Richiede la skill project-mapper installata nella cartella accanto (ne legge references/ e assets/). Hook di guardia opzionali - Windows PowerShell 5.1 oppure bash (macOS, Linux, Git Bash).
---

# Project Mapper (Polyglot) — setup

Prima configurazione, riconfigurazione e migrazione. Sta separata dalla skill d'uso perché il wizard serve **una volta sola** per progetto: le sessioni di manutenzione, che sono il caso ricorrente, non devono pagarlo in contesto.

## Prima di tutto

**La skill gemella c'è?** Protocollo, pattern, template e script stanno in `../project-mapper/` (cartella accanto a questa). Se `../project-mapper/SKILL.md` non esiste, fermati e dillo all'utente: «manca la skill `project-mapper`: va installata nella stessa cartella di `project-mapper-setup`». Non improvvisare la mappa senza i template.

**Serve davvero?**

```
Esiste <ProjectRoot>/pmap/INDEX.md o <ProjectRoot>/.claude/pmap/INDEX.md?
├── Sì, e l'utente chiede di riconfigurare / spostare / allineare / rifare le domande → §Riconfigurazione
├── Sì, nient'altro → fermati, questa skill non serve → `project-mapper`
├── No, ma esiste un PROJECT_MAP.md monolite (o MAP+STATUS sciolti), o è arrivato «PMAP VECCHIO» → §Migrazione
└── No, niente → Discovery, qui sotto
```

Marker Unity (`Assets/` + `ProjectSettings/` + `Packages/manifest.json`) → fermati, usa `unity-project-mapper-setup`.

## Discovery — Step 0: rileva il tipo di progetto

Esegui il project type detection (`../project-mapper/references/discovery-protocol-generic.md` §Phase 0). Output: una sentenza tipo *"Python + Django + Postgres + Celery, single-project, package manager uv"*.

## Discovery — Step 1: le 5 scelte di configurazione

Depth · Location · Full o Progressive · regola «Mappa progetto» nel `CLAUDE.md` · Auto-update. Mostrale tutte e 5, anche quelle col default ovvio: regola nel `CLAUDE.md` e auto-update cambiano file e abitudini dell'utente, quindi non si decidono in silenzio. `AskUserQuestion` accetta **max 4 domande per chiamata** → spezzale su chiamate sequenziali (4 + 1), una scelta = una domanda. L'utente può accettare i default in blocco.

Tabella delle scelte con i default, dettaglio di ognuna e cosa fare in una sessione non interattiva (`-p`, subagent, background) → `references/discovery-mode-generic.md`.

## Discovery — Step 2-5

2. Carica la reference per tipo (`../project-mapper/references/python-patterns.md` · `node-patterns.md` · `web-static-patterns.md` · `backend-other-patterns.md`) ed esegui le fasi di `../project-mapper/references/discovery-protocol-generic.md` pertinenti a depth/mode.
3. Genera la cartella `pmap/` dai template in `../project-mapper/assets/` (`INDEX.md` + un `map/N-topic.md` per topic esplorato + `STATUS.md` + `STATUS.archive.md` + `CHANGELOG.md`), con copertura e frontmatter in INDEX, seguendo le Regole di `project-mapper` (mai `MAP.md` unico, soglie in caratteri, stile `file:riga`).
4. Se la scelta sulla regola è sì → appendi `../project-mapper/assets/claude-rule-mappa.md` al `CLAUDE.md`. Poi proponi, una volta sola, l'installazione opt-in dell'hook (`../project-mapper/assets/pmap-guard-hook.json` + `housekeeping-check.ps1`): è la parte che rende deterministico ciò che altrimenti resta prosa. Come si installa e quando serve il consenso → `../project-mapper/references/hook-setup.md`. Le workflow rules (`../project-mapper/assets/workflow-rules.md`) non si propongono: si installano solo se l'utente le chiede (`references/reconfigure-protocol.md` §E).
5. Conferma con l'utente cosa è stato generato e cosa è rimasto ⬜.

Dettaglio completo degli step → `references/discovery-mode-generic.md`.

## Riconfigurazione

Spostare i file, cambiare depth/mode/auto-update, rifare le domande, installare o togliere le workflow rules, riallineare regola e hook dopo un aggiornamento della skill («allinea project-mapper» → solo §F) → `references/reconfigure-protocol.md`. I contenuti già mappati si preservano.

## Migrazione dal layout vecchio

`PROJECT_MAP.md` monolite, oppure `PROJECT_MAP.md` + `PROJECT_STATUS.md` sciolti, senza `pmap/`: è una mappa di una versione precedente. Non si rigenera da zero: si spezza nel nuovo layout preservando i contenuti. Procedura → `references/reconfigure-protocol.md` §Migrazione, che chiude con §F: regola nel `CLAUDE.md` e hook `SessionStart` + `PostToolUse` allineati in automatico (un hook mai installato si propone, non si installa da solo).

## Auto-update on commit

Se l'utente sceglie «on commit», il setup dell'hook git è in `references/auto-update-setup.md`. Richiede `git` e una shell POSIX (su Windows: Git Bash, che arriva con Git).

## File di riferimento

- `references/discovery-mode-generic.md` — le 5 scelte con i default, Step 0-5 completi, sessione non interattiva. Si apre solo in Discovery
- `references/reconfigure-protocol.md` — riconfigurazione (§A–§E), allineamento (§F) e migrazione dal layout vecchio
- `references/auto-update-setup.md` — hook git per l'auto-update on commit. Solo se scelto
- Protocollo, pattern, template e hook stanno nella skill d'uso: `../project-mapper/references/` e `../project-mapper/assets/` — non sono duplicati qui apposta, per non farli driftare.
