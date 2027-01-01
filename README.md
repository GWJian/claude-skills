# claude-skills

Personal [Claude Code](https://claude.com/claude-code) skills marketplace. Each skill is its own plugin — install only what you need.

| Plugin | What it does | Changes app code? |
|--------|--------------|-------------------|
| [ui-redesign](#ui-redesign) | Redesign proposal for one messy screen: a design doc plus a mockup | No, docs only |
| [spec-docs](#spec-docs) | Spec docs for a feature, with the decisions locked before coding | No, docs only |
| [multi-agent](#multi-agent) | Runs one coding task with up to 4 parallel worker subagents | Yes |

## Install

```
claude plugin marketplace add GWJian/claude-skills
claude plugin install ui-redesign@gwj-skills
claude plugin install spec-docs@gwj-skills
claude plugin install multi-agent@gwj-skills
```

Install any of them, or none — each plugin is independent.

In the slash menu a skill shows under its full name, `/<plugin>:<skill>`: `/ui-redesign:ui-redesign`, `/spec-docs:spec-docs`, `/multi-agent:multi-agent`. Type the short name (`/spec-docs`) and pick it from the menu.

## ui-redesign

Research-driven redesign of ONE messy screen. Docs only — it never touches app code and never commits.

It interviews you to lock scope, analyzes the screen's code, screenshots the live app (when running), researches design patterns, and confirms the diagnosis and direction with you. Then it delivers a `docs/<target>_redesign/` folder with a design doc, plus a mockup you can open and judge: a self-contained HTML file or a Design canvas, your choice.

| Output | What it is |
|--------|------------|
| `01-<target>-redesign.md` | The design doc — diagnosis with evidence, design principles, the new layout with a fate for every current section, ASCII wireframes, where each action moves, notes for the later coding task, research sources |
| `mockup.html` | BEFORE and AFTER phone frames side by side, in the project's real theme colors. Self-contained, opens offline |
| Design canvas *(in place of `mockup.html`)* | The same frames as boards on claude.ai, editable afterwards and shared by link. The design doc links to it. Offered only when the session can create one |

It reorganizes what one screen shows, where, and how loud. Theme, colors and typography stay as they are, and so do state management and the API layer. One screen per run. Coding the design is a separate task you ask for after approving it.

The doc is written in English; the chat stays in your language. A later design change is added as a dated Rev note at the top of the doc.

**Use it when** a core screen is genuinely cluttered and you need a proposal (doc + mockup) to show others before touching code. For small tweaks — like moving one button — just edit the code directly; the full pipeline is slower than the change itself.

Trigger with `/ui-redesign`, or just complain that a screen is messy.

## spec-docs

Docs first, code second. Before coding a feature, it researches your codebase (and the real database schema, when a tool can read it), interviews you to lock decisions (scope, core behavior, edge cases, ownership), then generates a `docs/<feature>/` folder you build from:

| Doc | What it is |
|-----|------------|
| `01` feature spec | The ticket — summary, flow, edge cases, numbered acceptance criteria (AC1, AC2 …), and a LOCKED decision table |
| `02` implementation plan | The blueprint — verified current-state inventory + schema/UI design |
| `03` user journey | Per-role walkthrough of the whole feature, plus FAQ *(optional — only when ≥2 roles have meaningfully different journeys)* |
| `04` phase tracker | Checkbox construction schedule — the single source of truth for progress. A task names the files it changes, `[P]` marks the tasks that can be built in parallel, and each phase's "Done when" names the acceptance criteria it proves. Ends with Build notes, filled in while building: what differs from the plan, what was tried and did not work, what was found but not fixed |
| `docs/backlog.md` | The project's one planning doc, outside the feature folder — see [The backlog](#the-backlog) |

Scales by feature size: large features get `01` + `02` + `04` (plus `03` only for genuinely multi-role features), medium get `01` + `04`, trivial ones skip the workflow entirely.

Already have a spec or hand-off doc for the feature? It isn't regenerated: the doc is read, compared with the templates, and only the gaps are reported.

Each `01` opens with a "read this first" status table, so a new chat can pick the feature up. Later requirement changes are added as dated Rev notes; locked decisions are never edited silently.

Before it reports, it checks the docs against each other: every § that `04` points to exists, every locked decision and every numbered acceptance criterion is covered, no two parallel tasks share a file, and no template placeholder is left. For a large feature, a fresh subagent that has not seen the chat then reads the docs and lists what it would still have to ask; those gaps are fixed in the docs or reported as open points.

**Use it when** a feature has real decisions to lock (cross-system, schema changes, multiple roles).

Already planned on a Design canvas (UI + a DECISIONS note)? Pass the link; it's copied into the docs and only the gaps are asked. Without a link, it asks once during setup. If the canvas cannot be read, it says so and asks you to paste the DECISIONS note.

It draws no wireframes. If the feature has a UI and no design yet, `01` says so and suggests `/ui-redesign` or a Design canvas.

The docs are written in English; the chat stays in your language.

Trigger with `/spec-docs <feature-name>`, or just ask for spec-driven docs before coding ("spec 流程" and "四文档" work too).

### The backlog

spec-docs keeps one planning doc per project, `docs/backlog.md`, with four sections: Built so far, Next features, Known issues, Left out on purpose.

| When | What happens to `docs/backlog.md` |
|------|-----------------------------------|
| First run, file missing | Created from a template, with this feature as the first row of Next features |
| Later runs | Read only, as research input: what is built, what earlier features decided |
| While the feature is being built | Not touched — `docs/<feature>/` is the truth |
| After the feature is committed, when you ask | The feature's docs are folded in (a Built so far row pointing at the commit, deferred decisions, unfixed issues), then `docs/<feature>/` is deleted; it stays readable in git |

## multi-agent

Runs one coding task with up to 4 parallel worker subagents. The main chat splits the task, gives each worker its own files, reads every worker's real diff, and runs the full check once. A change to a screen, or to something that runs without one (an API route, a script, a CLI command), is then opened or run by checker subagents. The run ends with one fresh code review that also checks the change against the spec, and a token table per agent.

**Use it when** a coding task has 2+ parts that do not depend on each other. Small or tightly linked tasks are done without workers. Files you had already changed before the run are left alone.

Trigger with `/multi-agent <task>`; Claude never starts it on its own. With no task, it runs the task already agreed in the chat.

The [plugin README](plugins/multi-agent/README.md) has the flow as a diagram, who runs on which model, and who can change which files. The full rules are in the [skill file](plugins/multi-agent/skills/multi-agent/SKILL.md).

### Setup (optional)

It runs without setup: the first run asks once which model the workers get, and every other value has a default. To set them yourself, add a "Multi-agent" section to the project's `CLAUDE.md` or `CLAUDE.local.md`:

```
## Multi-agent
- Shared files (main chat only): `src/i18n/*.json`, `src/App.tsx`, docs
- Worker check: `npm run lint`
- Final check: `npm run build`, then `npm run lint`
- Spec references: 01/02 § of `docs/<feature>/`
- Worker model: per part
- Code map: graphify
- Review command: /ponytail-review
```

The last three lines are personal (your plan, the tools you installed) and go in `CLAUDE.local.md`. What each line does, its default when missing, and examples for Node, Flutter and Python are in the plugin README, under [Project values](plugins/multi-agent/README.md#project-values-optional).

## Working on this repo

```
.claude-plugin/marketplace.json            the marketplace: one entry per plugin
plugins/<name>/.claude-plugin/plugin.json  the plugin: name, description, author
plugins/<name>/skills/<name>/SKILL.md      the skill: the instructions Claude follows
plugins/multi-agent/README.md              multi-agent's own page (the other two are documented here)
```

- **Try a change before pushing**: `claude --plugin-dir plugins/<name>` loads that folder for one session.
- **Check the manifests**: `claude plugin validate .` It warns that no `plugin.json` sets a `version`; that is the current state, not an error.
- **Changed a skill?** Update its README text in the same commit: this file, and for multi-agent also `plugins/multi-agent/README.md`.
- **New plugin?** Add its folder with a `plugin.json`, an entry in `marketplace.json`, an install line and a section in this file.

## Update (after a push)

```
claude plugin marketplace update gwj-skills
```

If an installed plugin still runs the old version, run `claude plugin update <name>@gwj-skills` and restart Claude Code.
