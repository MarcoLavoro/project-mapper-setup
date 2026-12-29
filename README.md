<p align="center"><img src=".github/banner.svg" alt="project-mapper-setup: Creates the map of a project" width="100%"></p>

<p align="right"><b>English</b> · <a href="README.it.md">Italiano</a></p>

# project-mapper-setup

**Creates the map of a project Claude doesn't know yet.** It detects language and framework, asks you five questions and generates the `pmap/` folder. You use it once per project.

> [!IMPORTANT]
> It only works together with [`project-mapper`](https://github.com/MarcoLavoro/project-mapper), installed in the folder next to it: it uses its templates. For Unity there is [`unity-project-mapper-setup`](https://github.com/MarcoLavoro/unity-project-mapper-setup).

## Why it's separate

Setup happens once, the map is used every session. Keeping them apart means normal sessions don't load instructions they no longer need.

```mermaid
flowchart LR
    A[Project without a map] --> B[Detects the type]
    B --> C[5 questions]
    C --> D[Generates pmap/]
    D --> E[From here on: project-mapper]
```

## The five questions

Each one has a recommended answer. You can accept them all at once.

| Question | Choices | Recommended |
|---|---|---|
| How deep? | Quick, Standard, Deep | Standard |
| Where does the map go? | In the root (shared with the team) or in `.claude/` (just yours) | Root |
| All at once? | Full or Progressive | Progressive: it grows while you work |
| Add the rule to `CLAUDE.md`? | Yes or no | Yes: the map gets read at startup |
| When is it updated? | At the end of a task, on every commit, by hand | By hand |

At the end it tells you what it mapped and what is left to explore. It offers the automatic size check once, and installs it only if you accept.

## Installation

You need both skills, side by side. The commands are the same on Windows (PowerShell), macOS and Linux:

```bash
git clone https://github.com/MarcoLavoro/project-mapper-setup "$HOME/.claude/skills/project-mapper-setup"
git clone https://github.com/MarcoLavoro/project-mapper "$HOME/.claude/skills/project-mapper"
```

Then open a new Claude Code session. To have it in one project only, use `.claude/skills/` inside the project instead of `$HOME/.claude/skills/`.

To update it: `git -C "$HOME/.claude/skills/project-mapper-setup" pull`. The folder must keep the name `project-mapper-setup`.

> [!NOTE]
> The skill's instructions are in English; Claude answers in the language you write in. The phrases below have not been tested one by one: the tests used other requests, in Italian ([see the results](#tests)).

## How to use it

Open the project and type `/project-mapper-setup`, or:

- "map this codebase"
- "I don't know this project"
- "reconfigure project-mapper"
- "migrate the old PROJECT_MAP.md"

If a map already exists it isn't rebuilt from scratch: reconfiguring and migrating keep its contents.

## Tests

**First request:** map a small made-up Python project, with all the choices already given.

| What Claude did | Without the skill | With the skill |
|---|---|---|
| Created a map | 3 out of 3, one single file | 3 out of 3, one file per topic |
| Made an index that lists every topic | 0 out of 3 | **3 out of 3** |
| Set up the status, the archive and the change log | 0 out of 3 | **3 out of 3** |
| Added the map rule to `CLAUDE.md`, as asked | 3 out of 3 | 3 out of 3 |

Without the skill Claude also makes a readable map, but in its own format. `project-mapper`, the skill that uses the map in later sessions, needs this one. So the comparison is partly unfair: without the skill, Claude can't know the format. It also costs about three times as much, once per project.

**Second request:** "Migrate the project map to the new layout", with an old single-file map.

| What Claude did | Without the skill | With the skill |
|---|---|---|
| Moved the map to the new layout | 0 out of 3: it asked what the new layout was | **5 out of 5** |
| Kept the information from the old map | nothing to compare | 5 out of 5 |
| Left the old files in place, without deleting them | 3 out of 3 | 5 out of 5 |

The automatic judge said the information had been lost. We compared the old map line by line with the new files, and it was all there, sometimes in other words.

**Does it start by itself?** Yes, every time.

> [!NOTE]
> These tests are small on purpose, so as not to burn tokens: 3 runs with the skill and 3 without for each case, with Sonnet, on made-up projects and requests in Italian. They are a hint, not proof. The scores came from an automatic judge and were then checked against the answers and the files. Claude had no terminal in these runs. The migration was run 5 times with the skill. Run on 29 December 2026 with Claude Code 2.1.358 on Windows.

## What's inside

| File | What it's for |
|---|---|
| [`SKILL.md`](SKILL.md) | The path to follow |
| [`references/discovery-mode-generic.md`](references/discovery-mode-generic.md) | The five choices in detail |
| [`references/reconfigure-protocol.md`](references/reconfigure-protocol.md) | Moving, reconfiguring or migrating a map |
| [`references/auto-update-setup.md`](references/auto-update-setup.md) | Updating on every commit |

## Requirements and limits

- Needs `project-mapper` in the folder next to it. If it's missing, the skill stops and tells you.
- Updating on every commit needs git and a POSIX shell: on Windows, Git Bash is enough.
- Maps written in Italian by earlier versions keep working: they are not translated.
- Supported languages: Python, Node.js, static web, Go, Rust, Java and Kotlin.
- Tested on Windows, not yet on macOS or Linux.

## The other skills

| Skill | What it does |
|---|---|
| [`cleanup-discipline`](https://github.com/MarcoLavoro/cleanup-discipline) | End-of-task cleanup and a secret check on commits |
| [`precision`](https://github.com/MarcoLavoro/precision) | A source for every fact, no "it works" without running it |
| [`project-mapper`](https://github.com/MarcoLavoro/project-mapper) | Uses and updates the map of a project |
| [`unity-project-mapper`](https://github.com/MarcoLavoro/unity-project-mapper) | Uses and updates the map of a Unity project |
| [`unity-project-mapper-setup`](https://github.com/MarcoLavoro/unity-project-mapper-setup) | Creates the map of a Unity project |
| [`doc-distiller`](https://github.com/MarcoLavoro/doc-distiller) | From PDF, Word, Excel and images to specs with their sources |
| [`workflow-audit`](https://github.com/MarcoLavoro/workflow-audit) | Measures where the tokens go in your sessions |
| [`workflow-principles`](https://github.com/MarcoLavoro/workflow-principles) | Twelve rules for setting up your work |

## License

Copyright (c) 2026 MarcoLavoro. [PolyForm Strict 1.0.0](LICENSE.md): you may use the skill for noncommercial purposes. You may not redistribute it, modify it or create derivative works.
