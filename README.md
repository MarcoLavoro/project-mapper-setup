<p align="center"><img src=".github/banner.svg" alt="project-mapper-setup: Crea la mappa di un progetto" width="100%"></p>

# project-mapper-setup

**Crea la mappa di un progetto che Claude non conosce ancora.** Riconosce linguaggio e framework, ti fa cinque domande e genera la cartella `pmap/`. Si usa una volta per progetto.

> **In English:** the one-time wizard that creates the `pmap/` architecture map used by `project-mapper`. It also reconfigures or migrates an existing map. The skill is written in Italian.

> [!IMPORTANT]
> Funziona solo insieme a [`project-mapper`](https://github.com/MarcoLavoro/project-mapper), installata nella cartella accanto: usa i suoi modelli. Per Unity c'è [`unity-project-mapper-setup`](https://github.com/MarcoLavoro/unity-project-mapper-setup).

## Perché è separata

La configurazione serve una volta, l'uso della mappa a ogni sessione. Tenendole divise, le sessioni normali non caricano istruzioni che non servono più.

```mermaid
flowchart LR
    A[Progetto senza mappa] --> B[Riconosce il tipo]
    B --> C[5 domande]
    C --> D[Genera pmap/]
    D --> E[Da qui in poi: project-mapper]
```

## Le cinque domande

Ognuna ha una risposta consigliata. Puoi accettarle tutte insieme.

| Domanda | Scelte | Consigliata |
|---|---|---|
| Quanto in profondità? | Quick, Standard, Deep | Standard |
| Dove metto la mappa? | Nella radice (condivisa con il team) o in `.claude/` (solo tua) | Radice |
| Tutta subito? | Full o Progressive | Progressive: cresce mentre lavori |
| Aggiungo la regola al `CLAUDE.md`? | Sì o no | Sì: così la mappa viene letta all'avvio |
| Quando si aggiorna? | A fine lavoro, a ogni commit, a mano | A mano |

Alla fine ti dice cosa ha mappato e cosa resta da esplorare. Il controllo automatico delle dimensioni te lo propone una volta sola e lo installa solo se accetti.

## Installazione

Servono tutte e due le skill, una accanto all'altra. I comandi sono gli stessi su Windows (PowerShell), macOS e Linux:

```bash
git clone https://github.com/MarcoLavoro/project-mapper-setup "$HOME/.claude/skills/project-mapper-setup"
git clone https://github.com/MarcoLavoro/project-mapper "$HOME/.claude/skills/project-mapper"
```

Poi apri una sessione nuova di Claude Code. Per averla in un solo progetto, usa `.claude/skills/` dentro il progetto al posto di `$HOME/.claude/skills/`.

Per aggiornarla: `git -C "$HOME/.claude/skills/project-mapper-setup" pull`. Il nome della cartella deve restare `project-mapper-setup`.

## Come si usa

Apri il progetto e scrivi `/project-mapper-setup`, oppure:

- «mappa questo codebase»
- «non conosco questo progetto»
- «riconfigura project-mapper»
- «migra il vecchio PROJECT_MAP.md»

Se una mappa c'è già, non la rifà da capo: riconfigurazione e migrazione conservano i contenuti.

## Cosa c'è dentro

| File | A cosa serve |
|---|---|
| [`SKILL.md`](SKILL.md) | Il percorso da seguire |
| [`references/discovery-mode-generic.md`](references/discovery-mode-generic.md) | Le cinque scelte nel dettaglio |
| [`references/reconfigure-protocol.md`](references/reconfigure-protocol.md) | Spostare, riconfigurare o migrare una mappa |
| [`references/auto-update-setup.md`](references/auto-update-setup.md) | L'aggiornamento a ogni commit |

## Requisiti e limiti

- Richiede `project-mapper` nella cartella accanto. Se manca, si ferma e te lo dice.
- L'aggiornamento a ogni commit richiede git e una shell POSIX: su Windows basta Git Bash.
- Linguaggi previsti: Python, Node.js, web statico, Go, Rust, Java e Kotlin.
- Provata su Windows, non ancora su macOS e Linux.

## Le altre skill

| Skill | Cosa fa |
|---|---|
| [`cleanup-discipline`](https://github.com/MarcoLavoro/cleanup-discipline) | Pulizia di fine lavoro e controllo dei segreti nei commit |
| [`precision`](https://github.com/MarcoLavoro/precision) | Una fonte per ogni dato, niente «funziona» senza averlo eseguito |
| [`project-mapper`](https://github.com/MarcoLavoro/project-mapper) | Usa e aggiorna la mappa di un progetto |
| [`unity-project-mapper`](https://github.com/MarcoLavoro/unity-project-mapper) | Usa e aggiorna la mappa di un progetto Unity |
| [`unity-project-mapper-setup`](https://github.com/MarcoLavoro/unity-project-mapper-setup) | Crea la mappa di un progetto Unity |
| [`doc-distiller`](https://github.com/MarcoLavoro/doc-distiller) | Da PDF, Word, Excel e immagini a specifiche con le fonti |
| [`workflow-audit`](https://github.com/MarcoLavoro/workflow-audit) | Misura dove finiscono i token nelle sessioni |
| [`workflow-principles`](https://github.com/MarcoLavoro/workflow-principles) | Dodici regole per impostare il lavoro |

## Licenza

Copyright (c) 2026 MarcoLavoro. [PolyForm Strict 1.0.0](LICENSE.md): puoi usare la skill per scopi non commerciali. Non puoi ridistribuirla, modificarla né crearne opere derivate.
