# PLAN

> **Version 1.27** | 2026-12-06

The plan step every skill shares. Read in full at the skill's PLAN step, together with the part that step adds on top – its own work-item fields, questions and shortcuts. Both apply; where they differ, the skill's part wins. `<skill-name>` is the calling skill's frontmatter `name`.

Goal: **turn the locked design into an executable plan**. Re-read the brief's `§ DECISIONS` in full first, where the brief is open.

---

## 1. THE ACCEPTANCE CHECKLIST

It comes first, at every tier: the acceptance criteria, numbered, one provable id line each, with no box – `A<n> <criterion> · <check>` – first in the brief's `§ PLAN` where the brief is open, otherwise first in the reply. No vague line: each names what is observed and where, never "works well", "looks right" or "is complete". The work's acceptance ids live in that one list – no second list of the criteria anywhere; a sub-brief's done ids are its own. REVIEW proves them id by id, where and in the form the acceptance review sets.

---

## 2. PICK THE ROUTE

The size of the designed work picks one of two routes. State the route in the plan, with its reason in one clause; the user can switch it at approval.
- **Do it myself** – *IF this skill is `tier: light`* (a light skill never dispatches), *OR* the whole designed work is one piece, or a few small ones, that you can finish in this session without crowding your own context.
- **Agents do it** – *ELSE*: the work splits into several pieces that can be built apart, or a piece is too big to do here without risking a compaction mid-work.

**On "do it myself":**
- *IF this skill is `tier: light`* → from `§ MAP THE WORK`, do the Quality bar, the Tooling check and the Autonomy boundaries; then write the plan as one paragraph under the acceptance checklist – in `§ PLAN` where the brief is open, otherwise in the reply – in plain words, never a decision's ID, ending with **What I assumed** and **Most likely wrong**, one line each, and confirm both in prose. When the user agrees, put the brief, where open, in `<worklog>` – this creates or adopts the work-log item; record its reference in `log:` – and go to the skill's EXECUTE step. A light skill posts no report; nothing else in this file runs, except the sentence in `§ GET APPROVAL` that begins "A hand-back on the plan": on this path too, a hand-back is not agreement, and the plan waits for the user's plain yes.
- *ELSE* → no question box: no work is dispatched, so there is nothing to choose. `§ THE QUESTION BOX` and `§ PHASES, UNITS AND SUB-BRIEFS` do not run, and you do every work item yourself, in sequence. The settings are fixed: Reviews = the independent final review, never your own tick; Testing = Final only where the skill's PLAN step names a test, else none.

---

## 3. THE QUESTION BOX

Agents route only. First, before any work is cut: ONE call to your question tool with these four questions, the recommended option first; each also takes a free-text answer, and there is no separate "customise?" question. Questions the skill's PLAN step adds join this box after the four and count toward the tool's limit of four questions per call: *IF the box holds more than four* → ask the first four in the order built and apply the recommended default to the rest, naming those defaults in the plan summary block. *IF the user does not answer* → the recommended values run.
- *Models:* **Best fit by task complexity (Recommended)** – the model matrix's Best-fit line, in its words · **Opus** · **Sonnet**. Each answer carries any effort the model matrix's options give it. A single-model answer runs every agent on that model, reviewers included; every model stays choosable for the core work, because Sonnet builds well once the task is described.
- *Sequence:* **Parallel, up to 3 agents at a time (Recommended)** · **Parallel, unlimited** – you pick the number of lanes, speed first without giving up quality · **Sequential**.
- *Reviews:* **Brief + per-phase + final (Recommended)** · **Per-phase + final** · **Final only**. Eval and test runs are not reviews.
- *Testing:* **Per-phase + final (Recommended)** · **Final only** · **None**. *IF the skill's PLAN step names no way its work is tested* → leave this question out; no test stage runs.

The answers hold for every agent this run dispatches.

---

## 4. MAP THE WORK

1. **Quality bar** – what each acceptance line needs to pass.
2. **Tooling check** – for every capability the task needs: resolve the tool (*IF the connector is present* → by capability against the business's tool facts – ONE `get_context` call with `{"skill": "<skill-name>", "files": ["*:tools"]}` – the `tools` tag view – when it is not already loaded this session; *ELSE* → from what the user named), run a safe read-only probe at this step – never deferred to EXECUTE – and record each result as a row of a `| capability | tool | status |` table, status `reachable`, `missing` or `no access` on every capability row (the "none required" row takes none) – a capability the task does not need gets no row – in `§ PLAN` where the brief is open, otherwise in the reply. The table is written even when no capability resolves to a tool – a "none required" row, never prose or a `D<n>` line. *IF a must-have tool is missing* → tell the user what to connect BEFORE approval; the plan states the degradation if they go ahead without it.
3. **Work items** – a flat list; each names the work, the D-IDs it implements, 1–3 acceptance lines, and every field the skill's PLAN step adds. Sequence by FILE COLLISION: two items touching one file never run at the same time.
4. **Autonomy boundaries** – what runs without asking, and where you stop.

---

## 5. PHASES, UNITS AND SUB-BRIEFS

Agents route only.

1. **Phases** – group the work items into phases, each one deliverable that can be built, reviewed and tested on its own; order them by file collision and by what each needs from the one before.
2. **Class** – each work item takes its row in the model matrix; the Models answer turns its row into a model and any effort the answer carries, written beside it. Every dispatch – a work item, a reviewer, a tester, a researcher – sets on the agent tool the model and any effort the Models answer gives it (the effort where the tool takes one).
3. **Units** – every agent the plan sends out, reviewers and testers included, is a unit: one piece of work for one agent, which carries it to the end; anything new goes to a new agent, never as a message to a live one. Cut each phase into units, each sized to peak – reading in plus the work – under 67% of the context at which its agent auto-compacts (on a 1M window, which auto-compacts at about 670k: 450k tokens, about 110 tool calls or 75 file reads); the rest is room for an estimate that runs over and for a fix round, and an agent past about 500k hands its next round to a fresh one. Never so small that reading in costs more than the work. *IF a unit's estimate passes that 67% or about 90 minutes of work, or it changes more than 8 files* → split it; a phase too big for one unit goes out as several, in sequence. A proof or suite run longer than about 45 minutes is started in the background and never awaited inside any agent's turn (a shorter one is held as the agent files set it); the session that started it reads the file the run writes when it ends. Tests run in one order: each unit runs its quick tests as it is built, then its review – which also judges whether the tests prove the lines – then the fixes, re-run on the quick tests; the whole work's suite runs ONCE, where the work has one, as the final step, after every unit is reviewed and approved; a line provable only live is proven at the live act. A review unit covers at most about 1,500 changed lines or 15 files. A synced copy counts as its source in file and line counts. The size cuts the work, never the brief. Write each unit's estimate, in tokens, tool calls and minutes, and its split point in the plan AND as an `estimate:` line in its brief – a size for the plan, never a stop for the agent. **At every dispatch, not only at PLAN** – READ this item again, unless read since your last compaction, and cut the piece by it; the agent takes its model and effort from its row in the model matrix the skill reads at PLAN – again after a compaction – as item 2 turns it by the Models answer: no effort where that answer gives none, never `xhigh` or `max` by habit.
4. **Sub-briefs** – one per phase, self-contained: it is all its agents are handed.
    - **Top** – the task, stated as the behaviour to achieve, with every piece of context the agents need, the risk tier the skill's REVIEW step names, if any, every D-ID the phase implements as its decision line stands in the brief – the id, its summary and the quote where the brief holds one – and its agents' `context_files` – what they load after the index, the same value their dispatch carries, since they load before they read the brief. **The slot:** a `context_files` entry is a name exactly as the index lists it – a pillar, a full topic path, or a tag view such as `*:documentation`; never a `.md` name. An empty slot means the agent reads the index alone.
    - **Execution** – the to-do, and the done criteria as `A<n> <criterion> · <check>` id lines with no box, self-review included – its own check before it hands over, never proof.
    - **Review** – only when the Reviews answer includes per-phase review: the target and the rubric the reviewer checks it against, and its done criteria.
    - **Testing** – only when the Testing answer includes per-phase tests: the testing method and the scenarios the tester runs, in item 3's order of tests, and its done criteria.

    Put each sub-brief in `<worklog>` beside the brief – locally, one file per phase next to it. The brief links each sub-brief and never repeats it. No agent edits a sub-brief or the brief: agents only write their own reports.

---

## 6. WRITE THE PLAN

Fill the brief where it is open, otherwise state the plan in the reply: `§ PLAN` (the acceptance checklist, then the tooling table, then the route and its reason, the work items with their D-IDs and acceptance lines – plus class, model, any effort, phase and unit estimates on the agents route, and the model and any effort of each reviewer, tester and researcher – and the box answers), `§ WHAT-NOT-TO-DO` (exclusions with D-IDs, closing with: anything not covered by a decision or this plan is out of scope – raise it, don't build it), and one `progress:` key per work item. A plan stated in the reply says what each item implements in plain words, never a decision's ID. When the brief opens later than STEP 0 – at the first question, plan approval included – it opens with everything already stated in the reply written in, each decision with its ID: the `D<n> (design clear)` line, the checklist, the plan, the tooling table and the Route line, with its `steps` set to where the run is, never `setup`.

---

## 7. GET APPROVAL

1. **Draft the plan summary block** in plain words, never a decision's ID – six headed paragraphs, always: **Plan overview** (the route, the items or phases in order, what each produces, its model and any effort, and the decisions each implements) · **Autonomy boundaries** · **Review and test approach** (on the do-it-myself route, the independent final review, never your own tick) · **Runs** (*IF the plan includes eval or test runs* → the run count as prompts × runs per prompt × tiers × rosters, and the per-run estimate from the last measured batch; the measured cost is reported with the results) · **What I assumed** (every assumption the plan rests on that the user did not state) · **Most likely wrong** (the one or two points most likely to be wrong, and what each would change). Never skip to the question.
2. *IF the Reviews answer includes the brief review* → dispatch `revenue-diy:reviewer` – **`Reviewer (<model>): brief vs decisions`**, the model and any effort per the Models answer – with `{brief:[the brief – its link in <worklog>, or its path], task:[check the plan against the decisions], target:[§ PLAN + § WHAT-NOT-TO-DO + the summary block, written to a new file in <scratch> named plan_summary], rubric:[the summary reproduces § PLAN's items, the decisions each implements and the boundaries with nothing added or omitted, in plain words, never a decision's ID, and ends with What I assumed and Most likely wrong; every acceptance line provable, none vague; every § AGENDA row LOCKED with a D-ID and no detailed row locked before its structural parent; every D-ID mapped to a work item or an explicit exclusion; no omission, duplication or contradiction], review:[a new report in <scratch> named review_brief], context_files:[]}`. FIX the findings in the brief and the block.
3. **Print the block once, then link the brief** – as message text, after item 2's fixes where the brief review ran.
4. **Ask with your question tool:** *Plan approval: do you approve the plan as briefed?* – **Approve** · **Adjust** – tell me what to change.
5. **On Approve** – put the brief, and every research report not yet there, in `<worklog>`, and record the work-log item's reference in `log:`.

A go-ahead given BEFORE the plan existed is direction, not approval. A hand-back on the plan ("what would you suggest?", "your call", "not sure") is not approval or agreement either, on any route: ask again in the form this step names – the question tool's **Approve**, or the plain yes that a prose-confirmed plan (the light path, a skill's simple path) waits for. Loop until **Approve** (or an explicit post-plan yes via Other). *IF Adjust touches design inputs* → go back to the skill's DESIGN step.

---

## PLAN QUALITY GATES

✅ Route stated with its reason; on the agents route, the box answered (or its recommended values applied), every phase with its sub-brief and every unit, reviewers and testers included, with its estimate inside § 5 item 3's limits, its split point and its `estimate:` line?
✅ Tooling table in the brief where it is open, otherwise in the reply; every missing tool surfaced before approval?
✅ The acceptance checklist comes first (in `§ PLAN` where the brief is open, otherwise in the reply), every item provable; work items sequenced with `progress:` keys; `§ WHAT-NOT-TO-DO` present (light: the checklist and the one-paragraph plan confirmed in prose); every `§ AGENDA` D-ID present in `§ PLAN` or `§ WHAT-NOT-TO-DO`?
✅ The summary block, in plain words, never a decision's ID, ending with What I assumed and Most likely wrong, printed once as message text, after the brief review passed where it was set and BEFORE the approval question, and approval given on the block (light: confirmed in prose)?
