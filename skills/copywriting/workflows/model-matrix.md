# MODEL MATRIX

> **Version 1.8** | 2026-12-08 | the standing Models answer read from the context's facts

The one source of the model and effort for every task a skill gives an agent; skills and briefs point here and restate none. Read in full at the skill's DESIGN and PLAN steps, beside the design interview and the plan step; the orchestrating session picks each task's row by its difficulty.

| Row | Holds when | Default | Recommended |
|---|---|---|---|
| `complex` work | ANY one: it is judgement, core content or a design; it is a count a decision will rest on; it acts on a live system. For work that is not code, also ANY one: it changes logic where a mistake costs money, exposes or deletes personal data, reaches real people, opens a security boundary or silences an alert; it settles a behaviour by reading a platform's own source; it is a proof with no exact expected answer that would pass silently if misread; it is a first build, with no template to follow | Opus, `high` | |
| `legal` work | writing or reviewing legal text | the `complex` row's when writing, the review line it would otherwise take when reviewing | Fable, `high` |
| `code` work | its deliverable is code, even a first build or code that meets a `complex` trigger for work that is not code; code that is ALSO judgement (its real output is the behaviour it settles, not the code), core content, a design, a count a decision will rest on or a live action is `complex` | Opus, `xhigh` for a new or multi-system build (more than one app, service, site or automation, never a count of files) or code on money, sign-in, customer-data or alert paths, else `high`; its redo: **Code redo** | |
| `code` work | the code is legal-, security- or money-related | Opus, `xhigh` for a new or multi-system build (more than one app, service, site or automation, never a count of files) or code on money, sign-in, customer-data or alert paths, else `high`; its redo: **Code redo** | Fable, `high` |
| `mechanical` work | ALL three: it follows a written or approved source; it changes no logic, workflow, test or tool; and a test or validator would catch a mistake | Sonnet, `high` | |
| review | ALL the reviewed work is `mechanical` work or checks | Opus, `low` | |
| review | the reviewed work touches money or security | Opus, `max` where the surface offers it, else `xhigh` | Fable, `high` |
| review | the reviewed work touches customer data, or an alert that must never be silent | Opus, `max` where the surface offers it, else `xhigh` | |
| review | any other review, such as code | Opus, `high` | |
| check | confirming an exact expected answer: files moved, a count, a hash, a deletion | Sonnet, `high` | |
| research | every run | Sonnet, `high` | |
| test run | a script-run scenario: a written suite run through a check script on local or staged files, with no browser, sign-in or live site | Haiku, `medium` | |
| test run | any other run; `medium` for a read-only scenario, else `high` | Sonnet, `medium` or `high` | |

- **Ties go up:** *IF a unit is legal writing or legal review* → it is `legal` work; *IF a unit could be `complex` and another row, or fits no row* → it is `complex`, and legal-, security- or money-related code keeps that `code` row's Recommended even then; *IF it could be `code` and `mechanical`* → it is `code`; *IF more than one `code` or review line applies* → the line that names a model in Recommended holds, never overridden by a higher effort on another line; the higher effort holds only between lines that differ in effort alone.
- **Code redo:** *IF a `code` unit's own tests or validator fail, or its review finds a P1 or P2* → its fix round goes to a new agent on Opus, `xhigh`, working from the findings, never as a message to the failed agent.
- **Fable refusal:** *IF Fable refuses a review on the money or security line* → that review reruns on the line's Default.
- **Haiku** runs only when the user picks it, except script-run test runs.
- **Levels by surface:** *IF a surface lacks a row's level* → use the next lower level it offers (Claude Code does this itself). Agent and skill frontmatter and the dispatch take `max`.
- **Best fit, the recommended option, in the user's words:** Opus at high effort for judgement, design, core content and live work, and for other risky work that is not code; Opus for code, at extra-high for a new or multi-system build or code on money, sign-in, customer-data or alert paths and at high effort otherwise, redone at extra-high by a new agent when its tests or review fail; Opus reviews at max effort (extra-high where max is not offered) when the work touches money or security, and likewise when it touches customer data or an alert that must never be silent, at low effort only when all it reviews is mechanical work or checks, and at high effort otherwise; Sonnet at high effort for mechanical work, checks, research and other test runs, and at medium effort for read-only tests; Haiku at medium effort for script-run tests.
- **Recommended** is the table's column; Best fit, the Models question's recommended option in the plan step, runs the Default column.
- **Other options:** a single-model option names a model only, so effort stays each agent's own, in **Agent defaults** below; a free-text answer may name both. *IF there is no Models answer* → a dispatch runs on the Default model and effort.
- **Standing answer:** *IF a fact of the business's context carries a `models:` line – among the topics this session has loaded, or in the `processes` tag view, read with `get_context` naming `*:processes` when it is not already loaded this session* → it is the standing Models answer and the Models question is not asked; `models: recommended` takes the Recommended value wherever a row holds one, its Default elsewhere.
- **Agent defaults:** each agent file carries its default below; a handover names model and effort only where the task's row differs from it.

| Agent | Model, effort |
|---|---|
| `worker` | Opus, `high` |
| `reviewer` | Opus, `high` |
| `researcher` | Sonnet, `high` |
| `tester` | Sonnet, `high` |
