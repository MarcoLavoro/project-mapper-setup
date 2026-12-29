---
name: project-mapper-setup
description: >-
  Creates from SCRATCH the `pmap/` architecture map of a non-Unity software project (Python, Node.js, static web, Go, Rust, Java/Kotlin), or reconfigures or migrates an existing one. Use it only when `pmap/INDEX.md` does NOT exist yet or on explicit request: "map this codebase", "I don't know this project", "reconfigure project-mapper", "move the project map", "migrate the old PROJECT_MAP.md", "align project-mapper", «mappa questo codebase», «riconfigura project-mapper», «sposta la mappa», «allinea project-mapper», or the "PMAP LEGACY" warning. Map already there, to read or update → `project-mapper`. Unity project → `unity-project-mapper-setup`.
compatibility: Requires the project-mapper skill installed in the folder next to this one (it reads its references/ and assets/). Optional guard hooks - Windows PowerShell 5.1 or bash (macOS, Linux, Git Bash).
---

# Project Mapper (Polyglot) — setup

First configuration, reconfiguration and migration. It is separate from the skill for daily use because the wizard is needed **once** per project: maintenance sessions, the recurring case, must not pay for it in context.

Talk to the user, and write the map entries, in the language they use. An existing Italian map keeps its Italian headings.

## Before anything else

**Is the twin skill there?** Protocol, patterns, templates and scripts live in `../project-mapper/` (the folder next to this one). If `../project-mapper/SKILL.md` does not exist, stop and tell the user: "the `project-mapper` skill is missing: install it in the same folder as `project-mapper-setup`". Do not improvise the map without the templates.

**Is it really needed?**

```
Does <ProjectRoot>/pmap/INDEX.md or <ProjectRoot>/.claude/pmap/INDEX.md exist?
├── Yes, and the user asks to reconfigure / move / align / redo the questions → §Reconfiguration
├── Yes, nothing else → stop, this skill is not needed → `project-mapper`
├── No, but there is a monolithic PROJECT_MAP.md (or loose MAP+STATUS), or "PMAP LEGACY" came up → §Migration
└── No, nothing → Discovery, below
```

Unity markers (`Assets/` + `ProjectSettings/` + `Packages/manifest.json`) → stop, use `unity-project-mapper-setup`.

## Discovery — Step 0: detect the project type

Run the project type detection (`../project-mapper/references/discovery-protocol-generic.md` §Phase 0). Output: one sentence such as *"Python + Django + Postgres + Celery, single-project, package manager uv"*.

## Discovery — Step 1: the 5 configuration choices

Depth · Location · Full or Progressive · "Project map" rule in `CLAUDE.md` · Auto-update. Show all 5, including those with an obvious default: the `CLAUDE.md` rule and auto-update change the user's files and habits, so they are not decided silently. `AskUserQuestion` accepts **max 4 questions per call** → split them over sequential calls (4 + 1), one choice = one question. The user can accept the defaults in one go.

Table of the choices with their defaults, detail of each and what to do in a non-interactive session (`-p`, subagent, background) → `references/discovery-mode-generic.md`.

## Discovery — Steps 2-5

2. Load the reference for the type (`../project-mapper/references/python-patterns.md` · `node-patterns.md` · `web-static-patterns.md` · `backend-other-patterns.md`) and run the phases of `../project-mapper/references/discovery-protocol-generic.md` relevant to depth/mode.
3. Generate the `pmap/` folder from the templates in `../project-mapper/assets/` (`INDEX.md` + one `map/N-topic.md` per explored topic + `STATUS.md` + `STATUS.archive.md` + `CHANGELOG.md`), with coverage and frontmatter in INDEX, following the Rules of `project-mapper` (never a single `MAP.md`, limits in characters, `file:line` style).
4. If the answer on the rule is yes → append `../project-mapper/assets/claude-rule-mappa.md` to `CLAUDE.md` (only the block in the file's language). Then propose, once, the opt-in installation of the hook (`../project-mapper/assets/pmap-guard-hook.json` + `housekeeping-check.ps1`): it is the part that makes deterministic what would otherwise stay prose. How to install it and when consent is needed → `../project-mapper/references/hook-setup.md`. The workflow rules (`../project-mapper/assets/workflow-rules.md`) are not proposed: they are installed only if the user asks for them (`references/reconfigure-protocol.md` §E).
5. Confirm with the user what was generated and what stayed ⬜.

Full detail of the steps → `references/discovery-mode-generic.md`.

## Reconfiguration

Moving the files, changing depth/mode/auto-update, redoing the questions, installing or removing the workflow rules, realigning rule and hook after a skill update ("align project-mapper" → §F only) → `references/reconfigure-protocol.md`. Content already mapped is preserved.

## Migration from the old layout

A monolithic `PROJECT_MAP.md`, or loose `PROJECT_MAP.md` + `PROJECT_STATUS.md`, with no `pmap/`: it is a map from an earlier version. It is not regenerated from scratch: it is split into the new layout, preserving the content. Procedure → `references/reconfigure-protocol.md` §Migration, which closes with §F: rule in `CLAUDE.md` and `SessionStart` + `PostToolUse` hooks aligned automatically (a hook never installed is proposed, it does not install itself).

## Auto-update on commit

If the user chooses "on commit", the setup of the git hook is in `references/auto-update-setup.md`. It needs `git` and a POSIX shell (on Windows: Git Bash, which comes with Git).

## Reference files

- `references/discovery-mode-generic.md` — the 5 choices with their defaults, full Steps 0-5, non-interactive session. Opened only in Discovery
- `references/reconfigure-protocol.md` — reconfiguration (§A–§E), alignment (§F) and migration from the old layout
- `references/auto-update-setup.md` — git hook for auto-update on commit. Only if chosen
- Protocol, patterns, templates and hooks live in the skill for daily use: `../project-mapper/references/` and `../project-mapper/assets/` — not duplicated here on purpose, so they do not drift.
