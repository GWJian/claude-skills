---
name: spec-docs
description: Drive the Spec-Driven Development doc workflow (2-4 docs) for a new feature - research the codebase, interview the user to lock decisions, then generate docs/<feature>/ containing 01 feature spec (with LOCKED decision table), 02 implementation plan, 03 user journey (optional - multi-role features only), 04 phase tracker. Use when the user invokes /spec-docs, says "spec 流程", "四文档", "spec-driven", or asks to write requirement/design docs before coding a feature, or hands over a Design canvas link to turn into docs.
argument-hint: "[feature name] [canvas link, optional]"
---

Drive the Spec-Driven Development (SDD) workflow: docs first, lock them, then code follows the docs. The deliverable is a `docs/<feature_name>/` folder with numbered documents containing **complete content — never empty skeletons**.

## Step 1 — SETUP

- Take the feature name from the arguments (convert to snake_case). If missing, ask for it.
- If no canvas link was given, ask once (together with any other setup question): "Already planned this on a Design canvas? Paste the link, or say no." A link → the **Canvas exists** path below. Ask before research, since a canvas changes what gets asked.
- Decide the document set by feature size (ask if unclear):
  - **Large** (cross-repo / cross-system / multi-role / schema changes) → 01 + 02 + 04. Add 03 **only if** the feature has ≥2 distinct user roles whose journeys differ meaningfully (e.g. admin configures, customer consumes, and the flows interact) — otherwise skip 03 and cover per-role steps in 01's Flow section.
  - **Medium** (single-repo feature that still has decisions to lock) → 01 + 04 only. With no 02, 04 points to 01 (Decisions, Acceptance criteria) instead of 02 §, and 01's **Plan (02)** row says `n/a (medium)`.
  - **Trivial** (done within a day, no decisions) → say so and recommend skipping this workflow; just do the change.
  - **Already documented** (a spec or hand-off doc for this feature already exists in `docs/`) → do **not** regenerate or re-interview. Read it, map its sections onto the templates below, report the gaps in one short table, and stop. If the user wants them filled, edit that doc with a Rev note at the top. A different file layout alone is not a gap.
  - **Canvas exists** (the user gives a claude.ai Design canvas link with the UI and a DECISIONS note) → proceed from it. Read it read-only with the Artifact tool: `project/canvas.json` (sticky notes + board titles), then the `.dc.html` of the non-UI boards (DB, flows). Pick the document set by size as above. More than one canvas (e.g. a counter-proposal) → ask which one was chosen. The canvas cannot be read (no Artifact tool, or no access to the link) → say so, ask the user to paste its DECISIONS note, pre-fill the decisions from it in Step 4, and treat everything else as if there were no canvas.

## Step 2 — BACKLOG

`docs/backlog.md` is the project's one planning doc: what is built, what comes next, what was left out on purpose. Skip this step on the **Trivial** and **Already documented** paths.

- **Missing** → create it from the Backlog template below, with this feature as the first row of Next features. Tell the user it was created. Fill Built so far only with what the user or git history confirms; never guess.
- **Exists** → read it, do not edit it. It is research input: what is built, what earlier features decided (Left out on purpose), known issues near this feature, and this feature's own row in Next features if it has one. A different layout is fine; do not reshape it to the template.

## Step 3 — RESEARCH (before writing anything)

- Read the relevant code, check the real database schema (use MCP tools when available), and inventory what already exists to reuse: tables, services, components, patterns.
- When a decision hinges on data that can differ per environment (existing rows and their ids, flags, deployed function versions), verify it read-only on the environment the feature ships to as well, not only on dev.
- Record findings as **verified facts** — they become 02's current-state inventory. Never design from assumptions.
- Any question answerable from the codebase must be answered by exploring it, not by asking the user.
- Facts on a canvas ("exists", "verified", row ids, function names) are claims: verify each before it goes into 02 §3.

## Step 4 — INTERVIEW (lock the decisions)

- From a canvas: pre-fill the decisions from its DECISIONS note and interview only the checklist items below that it does not answer.
- Interview the user one decision at a time, numbered (1/, 2/, 3/ …), each with a recommended answer and the reason, options labeled (a, b, c).
- Cover at least: scope (what's in / out / deferred), core behavior rules, eligibility & validation, edge cases & failure handling, abuse/fraud concerns, what must be configurable without a deploy, limits/caps, **notifications** (who is told what, when, through which channel and in which language; "nobody" is a valid answer), **finding it again** (after the main flow, how each role gets back to the result: history list, menu entry, deep link, admin filter), and which repo/service owns each part.
- Compile everything into a **Decisions (LOCKED)** table and show it for final confirmation before generating any document.

## Step 5 — GENERATE

Create `docs/<feature_name>/` and write the documents with full content following the templates below. Then run the self-check and, for a Large feature, the fresh reader (both at the end of this step), report a short summary and point to Phase 1 of 04 as the next step.

Write only the numbered documents here. Do not put this feature's content into `docs/backlog.md`: while the feature is being built, `docs/<feature_name>/` is the truth.

**From a canvas** — copy its text into the docs, link its screens by board title (never transcribe a mockup):

| Canvas | Goes to |
|---|---|
| DECISIONS note | 01 Decisions (LOCKED) |
| Flow / per-role notes, rows of screens | 01 Flow (03 if multi-role), screens linked by board title |
| Small details: resolved ones / open ones | 01 Decisions / 01 Edge cases |
| Model / reuse notes | 02 §3, after verifying |
| Behavior-rule notes (capacity, refund, check-in …) | 02 §4.4; any rule the user chose also in 01 Decisions |
| DB boards (tables, RPCs, triggers, flows) | 02 §4, incl. the functions table with error codes |
| Phasing (v1.5, v2 …) | 02 §8 Deferred |
| "Not taken, and why" (from another canvas) | 02 §7 |

Then add what a canvas lacks: acceptance criteria, 02 §4.5 manual steps (collect any per-environment URL or secret the boards mention), 02 §6 verification, and 04.

**Self-check** — before the summary, read the documents against each other and fix what fails:

- Every `§` that 04 points to exists in 02. With no 02 (medium): every section of 01 that 04 names exists.
- Every locked decision that needs building is covered by 02 (§4 or §5) and by a task in 04; a deferred one is in 02 §8. With no 02: by a task in 04.
- Every acceptance criterion in 01 has a number (AC1, AC2 …), and each number appears in a **Done when** in 04 or a check in 02 §6.
- Every **[P]** task in 04 names its files, and no two **[P]** tasks in one phase name the same file.
- No template placeholder is left (`<...>`, `…`, `YYYY-MM-DD`). **Priority: TBD** may stay.

What cannot be fixed without an answer from the user goes in the summary as an open point.

**Fresh reader** (Large only) — the self-check is done by the chat that wrote the docs. It remembers the interview, so a gap in the docs reads as filled. After the self-check, start one subagent that has seen none of this chat (the Agent tool, `model: sonnet`). Give it only this, with the real folder name:

```text
Read every file in docs/<feature_name>/. You are picking this feature up in a new chat: you have the docs and the code, not the conversation that produced them. Could you start Phase 1 of the 04 file from these docs alone? List each thing you would have to ask someone or guess, with the file and the line. A design the docs link to and you cannot open is not a gap. Change no file. Reply with the list only, or "nothing".
```

- What this chat or the research already answers: fix it in the docs.
- What only the user can answer: an open point in the summary.
- Once only. Do not send the fixed docs to a second reader: a reader nearly always finds something.
- No Agent tool: skip it, and say so in the summary.

## Standing rules

- Documents are written in **English**; converse with the user in their language.
- A requirement change later = add a **Rev note** at the top of 01/02 (`**Rev YYYY-MM-DD (a):** what changed and why`) and update the body to match — never rewrite from scratch, never silently edit locked decisions. One line per rev, newest first, directly under the status table; the **Last updated** cell names only the latest rev. The Design artifacts sync log keeps the same order.
- 04 is the single source of truth for progress: during implementation, tick its checkboxes and update the status table as items complete.
- Slice phases so each is independently verifiable; backend before UI; verification as its own phase; every phase ends with a one-line objective **Done when** that names the acceptance criteria it proves (AC1, AC4); the manual steps from 02 §4.5 appear as their own checkbox items so they are not lost at promotion.
- Acceptance criteria in 01 are numbered AC1, AC2 … in order. A number is never reused or renumbered, so 04 and a Rev note can point to it.
- In 04, a task names the file or files it changes (from 02 §5 or the research) when they are known; do not guess a path. Mark a task **[P]** when it changes no file that another task in its phase changes and needs none of them finished first: those tasks can be built in parallel, for example by /multi-agent.
- In 04, reference 02's sections by § number instead of duplicating content.
- The backlog is updated at the end, not the start. Once the feature is committed and the user asks to fold its docs in: add a row to Built so far (what it does, the commit, `git show <commit>:docs/<feature_name>/01-<feature_name>.md`), remove its row from Next features, move its deferred and out-of-scope decisions to Left out on purpose, add any issues found but not fixed to Known issues, then delete `docs/<feature_name>/` (it stays readable in git). Never fold in or delete docs unasked.
- spec-docs does not draw wireframes. If the feature has a UI and no design exists yet, say so in 01 "Design artifacts" and suggest /ui-redesign or a Design canvas.

## Templates

### Backlog — `docs/backlog.md` (only when it does not exist yet)

```markdown
# Backlog

What is built, what comes next, and what was left out on purpose. This is the only planning doc in the repo; a feature's spec, plan and tracker are written under `docs/<feature>/` while it is being built and removed once it is committed (they stay readable in git, see "Built so far").

Last updated: YYYY-MM-DD.

## Built so far

| What | Commit | Its docs, in git |
|---|---|---|

## Next features

Each needs its own spec first: run `/spec-docs` with its name.

| # | Feature | Why this rank | What it needs, from the code | Size |
|---|---|---|---|---|
| 1 | <this feature> | … | … | Trivial / Medium / Large |

## Known issues, small

## Left out on purpose
```

### 01 — `01-<feature_name>.md` (feature spec ≈ a ClickUp ticket in its complete form)

```markdown
# <Feature name>

**Type:** Feature
**Priority:** TBD

> **Read this first if you pick this feature up in a new chat.**

| | |
|---|---|
| **Design (mockups)** | ⬜ none / ✅ canvas or 2D docs, see Design artifacts |
| **Plan (02)** | Draft / Decisions locked |
| **Implementation** | ❌ **NOT STARTED** until code lands, then "see 04" |
| **Last updated** | YYYY-MM-DD, one line on the latest rev |
<!-- On requirement changes add a Rev note here: **Rev YYYY-MM-DD (a):** what changed and why -->

## Summary
One paragraph: what, for whom, to what effect.

## User story
As a <role>, I want <action> so <benefit>.

## Flow
1. Step one
2. Step two

## Design artifacts
<!-- Only when the feature has a UI. Backend-only features omit this section. -->
- **Where the design lives:** a Claude Design canvas (URL with share key), a `docs/<target>_redesign/` folder (ASCII wireframes in its 01 doc + `mockup.html`, from /ui-redesign), or 2D ASCII wireframes inline here. Write "none yet" if nothing exists.
- **How to edit it:** for a canvas, the Artifact tool steps (read the URL, then `project/canvas.json` and `project/<Name>.dc.html`, republish to the same URL). For local files, the paths.
- **Sync log:** one line per sync, `YYYY-MM-DD (rev N): what changed on the design`, so the design and the spec never drift silently. Docs built from a canvas start it with `YYYY-MM-DD (rev N): imported into docs from version <id>`; a later canvas change = a Rev note in 01/02 plus a sync-log line. spec-docs never writes to the canvas.
- All values on mockups are sample values.

## Decisions (LOCKED)
| # | Decision | Answer |
|---|----------|--------|
| 1 | Scope | … |

## Edge cases
- Edge case one

## Acceptance criteria
- [ ] AC1 Acceptance point one

## Related paths and tools
- Absolute repo paths, and who owns each part
- MCP tool per environment, and the target environment
- Deployed-only artefacts (edge functions, DB functions) and the tool that reads them
```

### 02 — `02-<feature_name>_implementation_plan.md` (the blueprint)

```markdown
# <Feature name> — Implementation Plan

> Companion to 01 (the feature spec). This document is the **agreed design**, ready to build from.
> Current-state facts verified read-only against <environment>.

## 1. Context
Two or three sentences: background + what this document delivers.

## 2. Locked decisions
(Copy the decision table from 01, or reference it)

## 3. Current-state inventory (verified facts)
- Existing tables / functions / components to reuse. Each item names its source (`path:line`, DB object name, deployed edge-function name + version, or the query used) and the date verified.
- Also list what was checked and found **not** to need change, with the reason and source, so nobody re-investigates it.

## 4. Schema / backend design
### 4.1 Tables
### 4.2 Permissions (RLS etc.)
### 4.3 Config
### 4.4 Core functions / engine
One row per RPC, trigger or edge function:

| Function | Caller | Does | Error codes |
|---|---|---|---|

### 4.5 Manual steps per environment (not in migrations)
Secrets / vault entries, function env vars, hard-coded URLs or ids that differ between environments, third-party dashboard settings. One line each: what, where, who runs it, and what changes when promoting to the next environment. Write "none" if there are none.

## 5. Frontend / UI design
**Existing files to modify**
| File | Change (with ~line refs) |
|---|---|

**New files**
| File | Purpose, and the existing component it copies |
|---|---|

## 6. Verification plan
- Open with the test environment's constraints (payment sandbox behaviour, email sandbox recipients, test accounts and roles needed) so a failing check is not mistaken for a bug
- Group by layer: database first, then each repo
- Include at least one race, one permission-denied, and one wrong-state transition
- Each check names the acceptance criteria it proves (AC1, AC4)
- Each phase in 04 points here for its "Done when"

## 7. Risks & notes

## 8. Deferred (explicitly not doing / doing later)
```

### 03 — `03-<feature_name>_journey.md` (walk it through, per role)

> **Optional** — only for multi-role features (see Step 1). If skipped, per-role steps live in 01's Flow section.

```markdown
# <Feature name> — Complete Journey

> Walk the whole feature through, per role. Companion to 01 (spec) and 02 (plan).

**One-liner:** the entire feature in one sentence.

## 👨‍💼 Role A's journey (e.g. Admin)
### Step 0 — …

## 🛒 Role B's journey (e.g. Customer)
### Step 1 — …

## ⚙️ System / engine view
- Event → what fires → result

## FAQ (from the roles' point of view)
| Question | Answer |
|---|---|
```

### 04 — `04-<feature_name>_phases.md` (the construction schedule)

```markdown
# <Feature name> — Coding Phase Tracker

> The construction schedule for 02 (the implementation plan); all § references point there.
> Update the checkboxes and status table as work progresses.

**Legend:** ⬜ Not started · 🔄 In progress · ✅ Done · **[P]** can be built in parallel with the other [P] tasks of its phase

## Status summary
| Phase | What | Status |
|---|---|---|
| 1 | Backend / schema | ⬜ |
| 2 | Backend verification | ⬜ |
| 3 | Service layer | ⬜ |
| 4 | UI | ⬜ |
| 5 | UI verification | ⬜ |

**Current phase:** not started

## Phase 1 — <name> — §4
- [ ] [P] Task one — `path/to/file`
- [ ] [P] Task two — `path/to/other_file`
- [ ] Task three, needs the two above — `path/to/third_file`

**Done when:** an objective, verifiable completion criterion. Proves AC1, AC2.

## Phase 2 — …

## Build notes
<!-- Added while building and after. One dated line each. Use this heading, not a new one. -->
- **Differs from the plan:** what, and why
- **Tried, did not work (do not repeat):** what, and why
- [ ] **Found, not fixed yet:** what, and where
```
