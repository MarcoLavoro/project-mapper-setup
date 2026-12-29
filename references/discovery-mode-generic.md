# Discovery Mode — detail

Opened only when a project is mapped **from scratch** (no `pmap/INDEX.md` exists). Sessions that use the map, the recurring case, do not need it: that is why it stays out of the body of SKILL.md.

## Step 0: Detect the project type

Run the **project type detection** of the protocol (`../project-mapper/references/discovery-protocol-generic.md` §Phase 0). Identify: language(s), framework, package manager, application type (backend API / frontend SPA / full-stack / library / data pipeline / static site), monorepo vs single-project.

Output: one sentence such as *"Python + Django + Postgres + Celery + Redis, single-project, package manager uv"*.

If you find Unity markers (`Assets/` + `ProjectSettings/` + `Packages/manifest.json`) → stop, use `unity-project-mapper-setup`.

## Step 1: Confirm scope, location and options with the user

Ask the user **all 5 choices below**. The `AskUserQuestion` tool accepts **max 4 questions per call** → split them over **several sequential calls** (e.g. 4 + 1), one choice = one separate question (two distinct choices in one multiSelect get confused). Each has a default and the user can accept them in one go, but all of them must be shown, even just with "default: X" next to them: two of these (rule in `CLAUDE.md`, auto-update) change the user's files and habits.

| # | Choice | Default |
|---|---|---|
| 1.a | Depth (Quick/Standard/Deep) | Standard |
| 1.b | Location of the `pmap/` folder (Root / `.claude`) | Root |
| 1.c | Full or Progressive map | Progressive |
| 1.d | "Project map" rule in CLAUDE.md (yes/no) | Yes |
| 1.e | Map auto-update (end of task / on commit / manual) | Manual |

Detail of each choice:

#### 1.a Depth

| Depth | Output | When |
|---|---|---|
| **Quick** | ~4 topic files, ~10k c in total | Prototypes, scripts, small tools. Only metadata + entry + structure |
| **Standard** | ~7-9 topic files, ~25k c in total | Default. Medium web apps, serious libraries, small monorepos. Adds architecture, critical systems, conventions |
| **Deep** | 9 topics + sub-topics, ~50k+ c in total (every file ≤ ~6000 c) | Large, legacy, mission-critical systems. Adds detail on single modules, complete relationships, lessons |

If they do not say, **propose Standard**.

#### 1.b Location of the `pmap/` folder

Where to save the generated folder (the choice is permanent for this project). All the files (`INDEX`, `map/*.md`, `STATUS`, `STATUS.archive`, `CHANGELOG`) live **inside `pmap/`**.

| Location | Path | Committable? | When |
|---|---|---|---|
| **Root (committed)** | `<ProjectRoot>/pmap/` | ✅ Yes | Recommended default. Shared with the team through git |
| **`.claude/` (local)** | `<ProjectRoot>/.claude/pmap/` | ❌ No (gitignore recommended) | Personal map, to keep the repo clean, or no write permission on the root |

If they do not say, **propose Root**.

#### 1.c Full or progressive map

| Option | Behaviour | Tokens |
|---|---|---|
| **Progressive** (recommended default) | Minimal seed now (metadata + entry points + folder structure), then it grows with the tasks (Grow). Untouched topics = ⬜, no file | Cost spread out, you pay only for what you touch |
| **Full** | Maps everything at once according to depth | Large one-off cost |

If they do not say, **propose Progressive** — in line with "one task per session" and with saving tokens. Exception: if the user explicitly asks for a "complete map / I want to know everything" → Full.

#### 1.d "Project map" rule in CLAUDE.md (yes / no)

Add to the project's `CLAUDE.md` the rule that points to `pmap/INDEX.md` (template `../project-mapper/assets/claude-rule-mappa.md`). It is the only *always-on* hook-up that gets the map read at start, even before the skill activates — so it is the only thing the mapping skill is entitled to write in CLAUDE.md (its interface).

| Option | Behaviour |
|---|---|
| **Yes** (default) | Append the rule as a **new numbered rule** at the end of `CLAUDE.md` (number = highest existing `## <n>.` heading + 1), with the path of the location chosen in 1.b. Idempotent (see Step 4). Ask for confirmation before writing |
| **No** | Do not touch CLAUDE.md. The map can still be consulted but nothing loads it at start: the user will have to say "read `pmap/INDEX.md`" |

If they do not say, **propose Yes**: without this rule nobody reads the map at start. `CLAUDE.md` belongs to the user: write to it only after their confirmation.

> **Optional workflow rules** (anti-correction gate + stop-to-test, `../project-mapper/assets/workflow-rules.md`): they are rules about *how to work*, separate from the mapping. They are not part of the 5 questions and are not proposed: they are installed only if the user asks for them ("add the workflow rules too"). Installation and removal → `reconfigure-protocol.md` §E.

#### 1.e Map auto-update (when to update it)

When to keep the `pmap/` files in sync with the code.

| Option | Behaviour |
|---|---|
| **At end of task** | At the end of every task Claude updates map and status **by itself**, without being asked: topics touched, markers, CHANGELOG row, STATUS. In session, no hook. With a Progressive map it is the choice that makes it grow |
| **On commit** | Git hook that reminds or runs the update at `git commit` (setup → `auto-update-setup.md`) |
| **Manual** (default) | You update when you want, or when Claude notices drift |

The default stays **Manual** because it is the only option that does not change how sessions behave without the user having chosen it. With **At end of task**, once the work is complete, Claude runs Grow/Update (`../project-mapper/references/grow.md` §Auto-update) without asking for confirmation: that is what leaves the map ready for the next session.

Values written in the `Auto-update` field of INDEX: `at end of task` / `on commit` / `manual`.

#### Non-interactive session (`-p`, subagent, background)

You cannot ask questions: use the defaults and touch nothing that needs consent.
- **Depth**: Standard
- **Location**: Root. `.claude/` only if Root is not writable.
- **Mode**: **Progressive** (Seed) — do not spend the full discovery without a mandate.
- **Project map rule**: do not write it in `CLAUDE.md`: it is the user's file. The map can still be consulted from `pmap/INDEX.md`.
- **Auto-update**: Manual. No git hook.
- **Guard hook**: do not install it.

In the final report list what was not done for lack of consent and how to turn it on ("reconfigure project-mapper").

## Step 2: Load the reference for the project type

According to the type found in Step 0:

| Type found | Reference to load |
|---|---|
| Python (Django/FastAPI/Flask/data science) | `../project-mapper/references/python-patterns.md` |
| Node.js / TypeScript | `../project-mapper/references/node-patterns.md` |
| Static web / SPA frontend | `../project-mapper/references/web-static-patterns.md` |
| Go / Rust / Java / Kotlin / other backend | `../project-mapper/references/backend-other-patterns.md` |

**Do not read all the references** — only the applicable one(s). Multi-stack (e.g. Python backend + React frontend in a monorepo) → read both.

## Step 3: Run the discovery protocol (filtered by mode/depth)

`../project-mapper/references/discovery-protocol-generic.md`. **Do not read it whole**: run only the phases your mode/depth requires.

Which phases for which mode (Seed / Full / Grow) and for which depth (Quick / Standard / Deep) is stated by the protocol itself, at the top (§Modes) and in §Depth filtering: those two tables are the only source.

- **Progressive mode** → run only the **Seed**: minimal skeleton, the rest ⬜. It will grow with the tasks (Grow).
- **Full mode** → run phases 1→6 filtered by depth.

The **coverage markers** (⬜/🟡/✅) live **only in `INDEX.md`** (routing table), not in the `map/` files. When a topic is ⬜, 🟡 or ✅ → `../project-mapper/references/grow.md` §The markers.

## Step 4: Generate the `pmap/` folder

Create the `pmap/` folder in the location chosen in Step 1.b and generate the files from the templates:
- Root → `<ProjectRoot>/pmap/`
- `.claude/` → `<ProjectRoot>/.claude/pmap/` (create the folders if missing)

| File | Template | Notes |
|---|---|---|
| `INDEX.md` | `../project-mapper/assets/index_template.md` | Frontmatter (Location, Project type, Depth, Mode, **Auto-update**, Project, Date) + routing with **coverage** ⬜/🟡/✅ per topic + "START HERE" |
| `map/N-topic.md` | `../project-mapper/assets/topic_template.md` | **One file per explored topic**; Progressive leaves unexplored topics ⬜ in INDEX (no file) |
| `STATUS.md` + `STATUS.archive.md` | `../project-mapper/assets/project_status_template.md` | STATUS current task only; backlog and ⬜ topics ("Grow areas") → archive |
| `CHANGELOG.md` | `../project-mapper/assets/changelog_template.md` | First row: "Map generated" |

Coverage and frontmatter live **only in INDEX** (not duplicated in the `map/` files). The `Auto-update` field records choice 1.e so that future sessions respect it without asking again. Topics 5 (Domain Models) and 6 (API Schema) are conditional: if they do not apply to the project mark them `n/a` in INDEX instead of ⬜.
The Rules of `../project-mapper/SKILL.md` apply: one file per topic, never `MAP.md`; limits in characters (topic ~6000 c → sub-topic `map/N.M-….md` + row in INDEX); `file:line` entries + one line, no paragraphs.

If **Step 1.d = Yes**, append the "Project map" rule to the project's `CLAUDE.md` — with a **dynamic number** and an **idempotency check**:
1. Read `CLAUDE.md`. If it does not exist → do not create it just for this rule (on its own it is of little use without the other project rules): report it and ask the user whether to create a minimal one.
2. Look for a heading `## <n>. Project map` or `## <n>. Mappa progetto` (same rule, Italian version).
   - **Present** → already installed. Do NOT append it again; at most update the path if you changed location. Report "rule already present".
   - **Absent** → compute `N` = (highest number among the `## <n>. …` headings) + 1; from `../project-mapper/assets/claude-rule-mappa.md` take **only the block in the language of the `CLAUDE.md`** (English if in doubt), replace `{{N}}` with `N` and `{{PMAP}}` with the path of the location (1.b: `pmap` or `.claude/pmap`); append it at the end.
3. Ask for confirmation before writing to the user's `CLAUDE.md`.

(The heading acts as a sentinel — zero markers added. If the CLAUDE.md does not use numbers, append it as an unnumbered heading: `## Project map` or `## Mappa progetto`.)

## Step 4-bis: guard hook (opt-in)

The `PMAP BLOATED` / `OVERSIZE` / `COVERAGE` / `UNINDEXED` / `LEGACY` warnings exist only if the hook is installed: without it, the limits remain a written rule. Propose it **once**, in one line ("shall I install the hook that checks the size of the map files? It adds two entries to the project's local settings").

- Yes → install following `../project-mapper/references/hook-setup.md` §Installation (on macOS and Linux: §macOS and Linux).
- No → do not insist; in the report write that it is turned on with "align project-mapper".
- Non-interactive session → do not install.

The same consent rule applies everywhere (reconfiguration, migration): it is written in `hook-setup.md` §Consent.

## Step 5: Confirm with the user

**If the user is available** (interactive mode):
Show the generated map and ask:
- "Does it look right to you? Is there anything critical I missed?"
- "Do you want me to add specific sections?"

Let the user enrich it with tribal knowledge (lessons learned, specific gotchas, "don't touch X because Y").

**Non-interactive session** (`-p`, subagent, background):
Do not stop to ask. Infer from the evidence in the code and mark it explicitly as "speculative":
- Lessons learned (topic 7) → write "**[Inferred from the analysis]**: ..." before every entry
- Things to NOT touch (topic 8) → base it on the complexities found (migrations, generated code, master config)
- Conventions → extract them from the naming patterns observed in the code

Add a note to the "START HERE" of `INDEX.md`: *"Topics 7 and 8 generated automatically without human input. Validate them with the team."*
