# Changelog

What changed in each release of the Revenue.DIY plugin.

---

## [v0.36.0] – 2026-12-08 – baseline sync (v0.36.0)

What changed in baseline v0.36:

### v0.36.0

### Highlights

The plugin now ships only skills that are ready to use: the placeholder skills that only said "coming soon" are gone, and brainstorming now lives inside getting-things-done. Engineering also waits for your approval before it edits anything to fix a bug.

### Added

- Brainstorming in getting-things-done – ask for names or ideas and get a shortlist worked through with what is known about your business
- A proof line for every acceptance item – finished work lists each check as met, with a link to its evidence

### Changed

- Engineering proposes a fix and waits for your reply before it edits anything – asking for a fix sets the direction, it is not the approval
- Reviews, test runs and proof are sized to the risk of the change, and a large review is split into batches that report one verdict
- Skills and helper agents read your business context by need, starting from its index, rather than loading whole sections up front
- A light task researches first and asks you only for what only you can give
- Design questions, plans and reports use plain words, never internal reference numbers
- Copywriting offers its angles as options with the recommended one first, and tries a cut before it adds words when it fixes a draft
- The worker and reviewer agents use a stronger default model at high effort
- Helper agents hand back when a task outgrows its size, report a long-running job as still going rather than waiting on it, and a review left partly unjudged stays pending rather than passing
- The helper agents' guard against key and credential files covers more file types
- The plugin's description now reads "Skills and specialist agents for B2B revenue teams."

### Removed

- The nine placeholder skills that were not yet built: prospecting, meeting debriefs, proposals, account management, content, pipeline, campaigns, landing pages and brainstorming as a separate skill – each returns only once it is built

Revenue.DIY plugin system testing:
✅ Release checks on the baseline - PASS


---



Revenue.DIY plugin system testing:
✅ Claude Code CLI - PASS
✅ Release checks on this repository (baseline v0.36.0) - PASS

---

## [v0.35.0] – 2026-11-04 – baseline sync (v0.35.0)

What changed in baseline v0.35:

### v0.35.0

### Highlights

Every skill now tidies away the working files it made once the work is safely recorded, and the helper agents are stricter about where their facts come from and what they may open. Reviews are firmer too: after fixes, a review runs again until it comes back clean.

### Added

- Clean-up at wrap-up in every skill – the working folder a run made is removed once its records are kept, and your AI app's own data is never touched
- Model and effort matching – each skill picks a suitable model and effort for each task it hands to a helper agent
- A guard in all four helper agents that keeps them away from key, credential and token files

### Changed

- The researcher cites only pages it actually opened, flags claims that rest on a single source, and accepts an official, primary source for its own facts
- Helper agents can read your business context but never write to it
- The tester is told which keys and logins to use by name and where they are kept, never by their values
- Design questions come one topic at a time, each printed in full, and nothing is recorded as decided until you have agreed it
- Getting-things-done asks every question its topic needs in its first reply, and prints its report in the reply
- Engineering reads the spec before it plans, adds an efficiency check to code reviews, and runs a final review on every route except a simple fix
- After fixes, the final review runs again in full until it is clean, and small findings are fixed straight away
- Every acceptance checklist item is ticked only with its proof
- Plans and fix rounds are sized to the task

Revenue.DIY plugin system testing:
✅ Release checks on the baseline - PASS


---



Revenue.DIY plugin system testing:
✅ Claude Code CLI - PASS
✅ Release checks on this repository (baseline v0.35.0) - PASS

---

## [v0.34.0] – 2026-10-21 – baseline sync (v0.34.0)

What changed in baseline v0.34:

### v0.34.0

### Highlights
The feedback question at the end of a task now records a rating only when you give one.

### Fixed
- Fixed the end-of-task feedback so a rating is passed on only when you give one yourself – skipping the question sends nothing
- Fixed praise in a reply being counted as a rating

Revenue.DIY plugin system testing:
✅ Release checks on the baseline - PASS


---



Revenue.DIY plugin system testing:
✅ Claude Code CLI - PASS
✅ Release checks on this repository (baseline v0.34.0) - PASS

---

## [v0.33.0] – 2026-10-19 – baseline sync (v0.33.0)

What changed in baseline v0.33:

### v0.33.0

### Highlights
The copywriting skill now steps in on its own for more of your writing, including text you write yourself for any reader.

### Changed
- Changed the copywriting skill so it is picked up for any on-brand piece written for an audience, including your own drafts for any reader

Revenue.DIY plugin system testing:
✅ Release checks on the baseline - PASS


---



Revenue.DIY plugin system testing:
✅ Claude Code CLI - PASS
✅ Release checks on this repository (baseline v0.33.0) - PASS

---

## [v0.32.0] – 2026-10-19 – baseline sync (v0.32.0)

What changed in baseline v0.32:

### v0.32.0

### Highlights
The copywriting skill is now ready: bring a draft, a message or rough notes, and it shapes them into on-brand copy, checking your brand rules before it hands anything over. Several skills also say more clearly when they should be used, and the helpers now open a browser only when a simple page read fails.

### Added
- Added the copywriting skill: a writing partner for posts, emails and page sections, with format guides, proven copy frameworks and a brand-rule check on every version it hands over

### Changed
- Changed the engineering skill so it is picked up first for anything technical, including a page, form or automation that has stopped working or gives a wrong result
- Changed the engineering skill so a retired feature is removed in full, never left switched off
- Changed the getting-things-done skill to the shared design, planning, review and wrap-up steps, with a clearer description of the one-off documents it takes
- Changed the managing-content skill to focus on planning: writing or polishing a piece now belongs to copywriting
- Changed the skills so a brief is opened only when the task needs one: a quick task done in one reply goes straight ahead, with your business context loaded first
- Changed the researcher, tester and reviewer helpers to read a web page with a simple fetch first, use the browser only as a last resort, and close it as soon as they are done
- Changed the researcher helper to make clear it only reads and never changes anything

### Fixed
- Fixed a late edit slipping past review: any change made after the final review now runs that review again

Revenue.DIY plugin system testing:
✅ Release checks on the baseline - PASS


---



Revenue.DIY plugin system testing:
✅ Claude Code CLI - PASS
✅ Release checks on this repository (baseline v0.32.0) - PASS

---

## [v0.31.0] – 2026-10-12 – baseline sync (v0.31.0)

What changed in baseline v0.31:

### v0.31.0

### Highlights
Every skill now shares the same design, planning, review and wrap-up steps, so work is planned, checked and closed the same way everywhere. The engineering skill is rebuilt on this shape, and the four helper agents follow one clear contract.

### Added
- Added shared design, planning, review and wrap-up steps to every skill.
- Added a planning step that asks a few short questions about models, order, reviews and testing before work starts, or lets the session do small work itself.
- Added an acceptance checklist to every build: each item is ticked with its proof at review, and an open item stops the wrap-up.
- Added a check after a usage limit or a restart: the session checks what is still running before it carries on.

### Changed
- Changed the engineering skill to plan work in phases, run independent phases side by side, send each fix back to the helper that built it, and review and test each phase.
- Changed the engineering skill so it is picked up for coding, infrastructure, automation and integration work, as well as the builds it already covered.
- Changed the four helpers (worker, researcher, reviewer, tester) to one contract: a brief, a one-line task and an output file, three outcomes (done, done with concerns, blocked) and short reports.
- Changed the researcher so it can read local files and your connected tools, read-only, and can never run commands or change anything.
- Changed the helpers so a missing business-context connection never counts as a problem.

### Fixed
- Fixed review findings being saved for later: findings within the work are now fixed before it closes.

Revenue.DIY plugin system testing:
✅ Release checks on the baseline - PASS


---



Revenue.DIY plugin system testing:
✅ Claude Code CLI - PASS
✅ Release checks on this repository (baseline v0.31.0) - PASS

---

## [v0.30.0] – 2026-10-03 – baseline sync (v0.30.0)

Your plugin is up to date again – every improvement from v0.28 to v0.30, in one release

These are the baseline updates released since your last one – this release brings you all of them at once:

### v0.29.0

### Highlights

Agents now read how your business runs before they start a task, so the work they hand back follows your tools and ways of working from the first step. Without the Revenue.DIY connector they work from the task alone, as before.

### Changed

- The worker, reviewer and tester agents read the operations part of your business context at the start of every task, plus any further part a skill names for them – the engineering skill names your engineering and testing conventions
- The README points straight to the install guide

Revenue.DIY plugin system testing:
✅ Release checks on the baseline - PASS


---

### v0.30.0

### Highlights

Agents now read how your business runs before they start a task, so the work they hand back follows your tools and ways of working from the first step. This release carries that change, first cut as v0.29.0, to every install.

### Changed

- The worker, reviewer and tester agents read the operations part of your business context at the start of every task, plus any further part a skill names for them – the engineering skill names your engineering and testing conventions
- The README points straight to the install guide

Revenue.DIY plugin system testing:
✅ Release checks on the baseline - PASS


---



Revenue.DIY plugin system testing:
✅ Claude Code CLI - PASS
✅ Release checks on this repository (baseline v0.30.0) - PASS

---

## [v0.28.0] – 2026-09-30 – baseline sync (v0.28.0)

What changed in baseline v0.28:

### v0.28.0

### Highlights

Sessions start lighter: the plugin no longer runs a version check when a session opens, and the Revenue.DIY tools now load when a task needs them. Rating a skill at the end of a session is now one simple step.

### Changed

- Skill ratings you give at the end of a session now go through a dedicated rating step
- Choosing "Other" at the end of a skill now sends your note as feedback on that skill
- The Revenue.DIY tools load when a task needs them instead of at the start of every session

### Removed

- The start-of-session version check

Revenue.DIY plugin system testing:
✅ Release checks on the baseline - PASS


---



Revenue.DIY plugin system testing:
✅ Claude Code CLI - PASS
✅ Release checks on this repository (baseline v0.28.0) - PASS

---

## [v0.27.0] – 2026-09-25 – baseline sync (v0.27.0)

Your plugin is up to date again – every improvement from v0.25 to v0.27, in one release

These are the baseline updates released since your last one – this release brings you all of them at once:

### v0.26.0

### Highlights
A small release: the plugin now describes itself in one plain line, so it is easier to see what it does when you browse your plugins.

### Changed
- Shortened the plugin description to "Sales, marketing, and revenue operations skills for B2B revenue teams."

Revenue.DIY plugin system testing:
✅ Release checks on the baseline - PASS


---

### v0.27.0

### Highlights
A maintenance release. Nothing changes in how the plugin works.

Revenue.DIY plugin system testing:
✅ Release checks on the baseline - PASS


---



Revenue.DIY plugin system testing:
✅ Claude Code CLI - PASS
✅ Release checks on this repository (baseline v0.27.0) - PASS

---

## [v0.25.0] – 2026-09-19 – baseline sync (v0.25.0)

Your plugin is up to date again – every improvement from v0.24 to v0.25, in one release

These are the baseline updates released since your last one – this release brings you all of them at once:

### v0.25.0

### Highlights
One README for every install, and the `engineering` and `getting-things-done` skills follow the hardened template: one design decision at a time, the full plan shown before you approve it, and every report filed where your work is tracked.

### Changed
- README rewritten: one version for every install, with the setup and updating instructions living on revenue.diy where they stay current. It states plainly that no business context is stored in the plugin – context is served by the connector to the account that owns it.
- `engineering` and `getting-things-done`: the design interview takes one topic at a time and records each decision before the next; the plan summary is printed in full before you are asked to approve it; every report reaches your work-log issue at the phase that produced it.
- Agents (worker, researcher, tester, reviewer) report anomalies and unverified items in every report and resume from where they stopped; the tester carries its acceptance criteria.

### Fixed
- Several in-skill references that pointed at guidance headings that did not exist.
- The review-model dial names one condition (client-facing or published) instead of a judgement call.

### Removed
- The separate README variant for the public repository; every repository carries the same file.


---



Revenue.DIY plugin system testing:
✅ Baseline v0.25.0 – owner-certified release (deterministic gates PASS; canary plugin-test-b9xt2ywjwzfz released green at v0.25.1)

---

## [v0.24.0] – 2026-09-18 – baseline sync (v0.24.0)

### Highlights

Baseline update inherited from v0.24.0.


Revenue.DIY plugin system testing:
✅ Inherited from the baseline v0.24.0 certification (no fork-specific run)

---

