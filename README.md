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
> The skill's instructions are in English; Claude answers in the language you write in. The phrases below have not been tested in a real session.

## How to use it

Open the project and type `/project-mapper-setup`, or:

- "map this codebase"
- "I don't know this project"
- "reconfigure project-mapper"
- "migrate the old PROJECT_MAP.md"

If a map already exists it isn't rebuilt from scratch: reconfiguring and migrating keep its contents.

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
