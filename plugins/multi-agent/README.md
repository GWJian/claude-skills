# multi-agent

Runs one coding task with up to 4 parallel worker subagents. This page shows the flow as a picture. The full rules are in the [skill file](skills/multi-agent/SKILL.md).

## Install and run

```
claude plugin marketplace add GWJian/claude-skills
claude plugin install multi-agent@gwj-skills
```

- **Start it**: `/multi-agent <task>` (in the slash menu: `/multi-agent:multi-agent`). With no task, it runs the task already agreed in the chat.
- **Only you start it**: Claude never starts it on its own (`disable-model-invocation: true` in the skill file).
- **It needs** a git repository: the snapshot and the diffs use git. The token table at the end needs Python 3; without it the run still finishes and says the table failed.
- **Setup is optional**: the first run asks once which model the workers get. Every other value has a default, see [Project values](#project-values-optional).

## How it works

Three lanes: the helper on the left, the main chat in the middle, and the subagents it starts on the right.

```
HELPER (read only)        MAIN CHAT                         WORKERS AND REVIEWER
haiku · high              your session model                (subagents)

                              /multi-agent <task>
                                       ▼
                          ┌──────────────────────────┐
                          │ 1  VALUES + PREFLIGHT    │
                          │    git status, snapshot  │
                          └────────────┬─────────────┘
                                       ▼
┌──────────────────┐      ┌──────────────────────────┐
│ files, callers,  │<────>│ 2  SPLIT OR NOT          │─────> small or linked task:
│ git history      │      │    independent parts?    │       no workers. The main chat
└──────────────────┘      └────────────┬─────────────┘       does it, then goes to 6.
                                       ▼  2+ independent parts
                          ┌──────────────────────────┐
                          │ 3  ANNOUNCE              │
                          │    who, files, models    │
                          └────────────┬─────────────┘
                                       ▼
┌──────────────────┐      ┌──────────────────────────┐      ┌──────────────────────────┐
│ boards, old code │<────>│ 4  BRIEF + START WORKERS │─────>│ W1  W2  W3  W4   (max 4) │
│ pattern example  │      │    shared names first    │      │ hard part: opus · high   │
└──────────────────┘      └────────────┬─────────────┘      │ simple:    sonnet · high │
                                       │                    │ self-check, then report  │
                                       │                    └────────────┬─────────────┘
                                       │                                 │ reports
                                       ▼                                 │
┌──────────────────┐      ┌──────────────────────────┐                   │
│ errors in a long │<────>│ 5  AFTER THE WORKERS     │<──────────────────┘
│ log, by file     │      │    wait for every worker │
└──────────────────┘      │    read source diffs     │
                          │    merge shared files    │      ┌──────────────────────────┐
                          │    final check x1        │      │ RETRY, one step up:      │
                          │    fail -> retry, max 2  │─────>│ sonnet · high            │
                          │    UI check, run check   │─┐    │  -> opus · medium        │
                          └────────────┬─────────────┘ │    │  -> opus · high          │
                                       │               │    │  -> fable · medium       │
                                       │               │    │ then the main chat       │
                                       │               │    └──────────────────────────┘
                                       │               │    ┌──────────────────────────┐
                                       │               └───>│ CHECKERS sonnet · high   │
                                       │                    │ 1-2 screens each, max 3  │
                                       │                    │ no screen: 1 runs it     │
                                       │                    │ pass/fail with evidence  │
                                       │                    └──────────────────────────┘
                                       ▼
                          ┌──────────────────────────┐      ┌──────────────────────────┐
                          │ 6  REVIEW                │─────>│ REVIEWER, fresh subagent │
                          │    fix confirmed bugs    │<─────│ 1st: opus · high         │
                          │    final check again     │      │ 2nd: opus · medium       │
                          └────────────┬─────────────┘      │   only if a fix changed  │
                                       ▼                    │   behavior; never a 3rd  │
                          ┌──────────────────────────┐      └──────────────────────────┘
                          │ 7  REPORT + token table  │
                          │    then wait "go"        │
                          └──────────────────────────┘
```

### The steps

1. **Values and preflight.** The main chat reads the "Multi-agent" section of the project's `CLAUDE.md` and `CLAUDE.local.md`. `git status` lists the files you already changed: they are left alone. `git stash create` takes a snapshot. It changes no file, and step 5 compares against it to see exactly what the run changed. A file git does not track is stored in git too, so it can be put back if a worker overwrote it. A file git ignores (such as `.env` or `CLAUDE.local.md`) gets a fingerprint: step 5 sees a change to it and tells you, but cannot put it back.
2. **Split or not.** A small task, or parts that depend on each other: no workers start. The main chat does the task itself, runs the final check and, when they apply, the UI check and the run check, and goes straight to step 6. 2+ independent parts: one worker per part, 4 at most. More than 4 parts are joined until 4 are left, unless you ask for more workers in that run. With the optional `graphify` code map, the main chat first looks for links the file names do not show.
3. **Announce.** Before any worker starts, the main chat says how many workers, what each one does, which files it owns, and its model and effort. You can switch any worker to opus before it starts.
4. **Brief and start the workers.** A helper first reads the long reference material (design boards, old code) and returns a short digest. The main chat then settles what the parts share (names, interfaces), checks each decision against real data, and names which part owns each shared concern. All workers start in one message, so they run in parallel. The rules that are the same for every worker are in [worker-rules.md](skills/multi-agent/worker-rules.md), so each brief holds only its own parts. Each worker edits only its own files, runs only the worker check, checks its work against the finish line and the spec, and writes a short report to the scratchpad. The report also says which decisions the worker made itself, and why.
5. **After the workers.** The main chat waits until every worker has replied. It then compares against the snapshot to see whether a worker left its files, reads every real source diff and not only the report, merges the shared files, and runs the final check (build, lint, tests) once. A part that fails is retried twice at most. A restart goes to a new worker one step up the ladder, and its brief starts with a handoff: what was wrong, the last worker's report, and the files as they were left. When the task changes a screen, checker subagents (one per 1 or 2 screens, 3 at most) open them and check the finish line before the review. The rules that are the same for every checker are in [checker-rules.md](skills/multi-agent/checker-rules.md). Checkers read the page as text and take a screenshot only for how something looks. They use the session's browser tools by default; a line those cannot run (a real touch, a middle click, a really hidden tab, "reduce motion", screenshots saved as files) goes to a checker with its own headless Chrome, not to "not run". A retry goes to a fresh checker with only the failed lines. The main chat never drives the browser itself. When the task changes something that runs but has no screen (an API route, a script, a CLI command), one checker starts it and checks the finish line the same way. Without a test target named in its instructions, it runs nothing that writes real data or sends something out.
6. **Review.** A fresh subagent runs `/code-review high`, or the command set in `Review command` (for example `/ponytail-review`), and gets the spec too. When the task changed a button, a form handler or a store, it also lists each changed handler's calls in order, to find one that undoes another. The reviewer changes no project file, and writes its findings, with those of any agent its review command starts, to one file in the scratchpad. The main chat fixes only the bugs it confirms in this task's change; small suggestions, and bugs that were there before, go in the report for you to decide. If a fix changed behavior, one smaller second review looks at the fixes only, and traces a fixed handler's calls the same way. There is never a third.
7. **Report.** If the spec has a progress tracker (for example the `04` file from spec-docs), the main chat first ticks the items the task finished. It then reports what happened, adds a token table per agent from [run_stats.py](skills/multi-agent/run_stats.py), and stops: nothing else starts, not the next task and not the next phase of a plan, until you say "go".

### Three rules that hold in every step

1. **A check that did not run has not passed.** A check with no pasted output and exit code is reported as "not run" or "unverified", never as "passed". A worker's "done" is a claim until the main chat sees the output.
2. **Only the main chat edits a shared file.** Every other file has exactly one owner, see [Who can change which files](#who-can-change-which-files).
3. **The spec decides what gets built.** A write-less rule or a review finding ("lean", "unused") never removes or shrinks something the spec asks for. Such a finding is listed in the report, not applied.

### Why the main chat stays small

Every main-chat turn re-sends the whole chat, so its cost grows with each turn. In past runs the main chat used about 65% of all tokens. So long reading goes to helpers, browser checks go to small checkers, and the main chat decides, merges, fixes and checks.

### Who runs on which model

| Who | Model | What it does |
|---|---|---|
| Main chat | The model of your session | Runs the steps. Only it edits shared files and runs the final check. |
| Helper | haiku · high | Read-only lookups with a lot to read and a short answer: a digest of design boards or old code before the briefs, files across many folders, the errors in a long log. It returns pointers, and the main chat reads the real file or log lines itself. Renames and every other file change stay with the main chat or the worker that owns the file. |
| Workers | The `Worker model` line in `CLAUDE.local.md`: all opus · high, per part (as drawn), or all sonnet · high | Build their own files. A worker that left listable work undone is resumed. Any other failed part is started again one step up the ladder: sonnet · high → opus · medium → opus · high → fable · medium. After two retries, or past the top of the ladder, the main chat fixes the part or takes it to you. |
| Checker | sonnet · high | When a task changes a screen: one per 1 or 2 screens, 3 at most. Opens them before the review and returns pass or fail for each line of the finish line, with evidence. It uses the session's browser tools, or its own headless Chrome for what those cannot do. When a task changes something that runs but has no screen: one checker starts it and checks the same lines. Changes no file. |
| Reviewer | opus · high. Second review: opus · medium | Reviews the whole task's change, then only the fixes. |

## Who can change which files

All workers share one project folder. File ownership keeps them apart:

```
┌──────────┬──────────┬──────────┬──────────┬────────────────┬──────────────┐
│ W1 files │ W2 files │ W3 files │ W4 files │ SHARED FILES   │ YOUR EDITS   │
│ W1 only  │ W2 only  │ W3 only  │ W4 only  │ main chat only │ left alone   │
└──────────┴──────────┴──────────┴──────────┴────────────────┴──────────────┘

 worker ──> scratchpad data file ──> main chat ──> shared file
```

- **W1–W4 files**: every file has exactly one owner. A worker creates or edits only its own files.
- **Shared files**: translation files, the route file, docs, the package file and its lock file. A worker that needs to add to one writes a data file in the scratchpad, and the main chat merges it.
- **Your edits**: files you had already changed before the run. No worker gets them. If the task must change one, the main chat tells you before starting.

## Project values (optional)

Copy these into your project's `CLAUDE.md` (shared with the team) or `CLAUDE.local.md` (only you). Fill in the `<...>` parts. Every line is optional: a missing line falls back to the default in the table below.

```markdown
## Multi-agent

- Shared files (main chat only): <files only the main chat edits: translations, routes, package and lock files, docs>
- Worker check: <one fast check each worker runs on its own files>
- Final check: <commands the main chat runs once at the end, in order>
- Spec references: <where the requirements live>
- Worker model: <all opus · high | per part | all sonnet · high>
- Code map: <graphify | false>
- Review command: <a review slash command | false>
```

| Line | What it does | Where it goes | If the line is missing |
|---|---|---|---|
| `Shared files` | Files only the main chat edits | Either file | Any file that 2+ parts would change |
| `Worker check` | The one command each worker runs on its own files | Either file | Taken from `package.json` or the project's build file |
| `Final check` | The commands the main chat runs once at the end | Either file | Taken from `package.json` or the build file: build, lint, and the tests if the project has them |
| `Spec references` | Where the briefs and the review find the requirements | Either file | The requirements agreed in the chat are written into each brief and into the review instructions |
| `Worker model` | Which model the workers get. Per part: opus · high for hard parts (business rules, money, stock, orders, sign-in, data writes), sonnet · high for simple parts that follow a clear pattern | `CLAUDE.local.md` only: it is personal (cost, plan limits) | Asked once on the first run, then saved there. A new `CLAUDE.local.md` that `.gitignore` does not cover is added to it |
| `Code map` | Splits the task with [graphify](https://github.com/Graphify-Labs/graphify)'s code graph, to find links between parts that file names hide | `CLAUDE.local.md`: it depends on the tools on your computer. `CLAUDE.md` if the whole team has them | No code map |
| `Review command` | Runs another review command, for example [ponytail](https://github.com/DietrichGebert/ponytail)'s `/ponytail-review` | The same as `Code map` | `/code-review high`, then `/code-review medium` for the second review |

The main chat says in chat which values it filled in itself. A tool that is named but not installed falls back to the default, and the chat says so.

Examples by stack:

| Value | Node / React | Flutter | Python |
|---|---|---|---|
| Shared files | `src/i18n/*.json`, `package.json`, `package-lock.json`, docs | `lib/l10n/*.arb`, `pubspec.yaml`, `pubspec.lock`, docs | `pyproject.toml`, the lock file, docs |
| Worker check | `npm run lint` | `dart analyze` | `ruff check` |
| Final check | `npm run build`, then `npm run lint`, then `npm test` | `flutter analyze`, then `flutter test` | `ruff check`, then `pytest` |
| Spec references | `01/02 § of docs/<feature>/` | same | same |

### Code graph (graphify)

Only with `Code map: graphify`. Needs the `graphify` command and a built graph (`/graphify .` in the repo it maps).

```markdown
## Code graph (graphify)

- Graph: <path to graph.json>
- Query: graphify query "<question>" --graph <graph path>
  (the same --graph for graphify explain "<symbol>" and graphify path "A" "B")
- Refresh after a pull, in the repo it maps: <refresh command>
- Maps code only: docs, images and SQL are not in the graph.
```

- `Graph`: this repo's graph is `graphify-out/graph.json`, and that is the default when the line is missing. It can also point to another repo, for example the old app a rewrite ports: use its absolute path.
- Refresh command: for example `GRAPHIFY_BACKEND=none graphify update .` (code only, no AI call).
- The skill reads only the `Graph:` line, under any heading, and passes `--graph` to every graphify command, its workers' too.

## Files in this plugin

| File | What it is |
|---|---|
| [.claude-plugin/plugin.json](.claude-plugin/plugin.json) | The plugin's name, description and author |
| [skills/multi-agent/SKILL.md](skills/multi-agent/SKILL.md) | The rules the main chat follows, step by step. Change the behavior here, and update this page in the same commit |
| [skills/multi-agent/worker-rules.md](skills/multi-agent/worker-rules.md) | The rules that are the same for every worker. The main chat copies it to the scratchpad once, and every brief points to it |
| [skills/multi-agent/checker-rules.md](skills/multi-agent/checker-rules.md) | The rules that are the same for every checker, for the UI check and the run check. Copied to the scratchpad the same way, and every checker's instructions point to it |
| [skills/multi-agent/run_stats.py](skills/multi-agent/run_stats.py) | Prints the token table of step 7 from the session's transcripts. Read only, Python 3, nothing to install |

The token table can also be run by hand, from this folder:

```
python skills/multi-agent/run_stats.py <transcript folder> [start time]
python skills/multi-agent/run_stats.py --selftest
```

- `<transcript folder>` is `~/.claude/projects/<project folder>`, where the project folder is the project's full path with every character that is not a letter or a digit turned into `-` (`D:\work\my_app` becomes `D--work-my-app`). The newest session in it is used; pass a session's `.jsonl` file to pick an older one.
- `[start time]` is an ISO time, for example `2026-11-23T11:09:00`. Only lines from then on count.
- The table has one row per agent: model and effort, busy time, turns, tool calls, tokens processed, output tokens and peak context. "Processed" is every input token sent to the model (new, cache write and cache read). The last line is the main chat's share of it.
- `--selftest` checks the counting on a made-up session. Run it after changing the script.
