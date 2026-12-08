# ACCEPTANCE REVIEW

> **Version 1.27** | 2026-12-06

How every skill proves its output meets its acceptance checklist. Read in full at the skill's REVIEW step. That step names this skill's own parts: its checks, any test or eval run and where it runs, the final reviewer's model, rubric and announce noun, and any risk tier. Everything else runs as written here.

Cheaper checks first; never self-certify a fix – re-run the failed check, a P3 fix aside (`§ ROUTE FINDINGS`); never review your own work alone.

---

## THE ACCEPTANCE CHECKLIST

The plan opened with the acceptance checklist – in the brief's `§ PLAN` where the brief is open, otherwise in the reply: `A<n> <criterion> · <check>`, one provable id line each, with no box; the work's acceptance ids live there only; a sub-brief's done ids are its own. A review pass proves it id by id, ONE proof list per pass, one line per id:
- `A<n> – met – <evidence>` – the evidence is an observation (output, a file and line, a link that opens, a quote), never "done";
- `A<n> – at the live act – <the session that proves it>` – a line provable only live, carried to that act and proven there: counted neither met nor open;
- `A<n> – OPEN: <what is missing>`;
- closed by `Verdict: all <n> met`, `Verdict: <k> met, <l> at the live act` or `Verdict: <m> of <n> open`.

**No proof, no pass** – *IF an id not at the live act carries no evidence, or evidence that is not an observation* → it is open, wherever the list is read: rewrite it `A<n> – OPEN: no proof` in your own record and count it in the verdict.

**Where the proof goes** – the dispatch sets it, never the agent: ONE comment per review on the work-log item where the work has one, its first line `**<the work's record> – PROOF**`; the report where not. Where the review is split over several reviewers, you join their proof lists into it and post it once every unit passes. The proof is posted with a passing verdict only (all met, or met and at the live act); a pass that does not pass keeps its findings and its proof list in its report.

The final review writes the proof list, every id, one by one; an id with no proof is open, and a P1; an id at the live act is carried to that act, neither met nor a P1. The final independent review writes it where one runs; *ELSE* your own integrated review writes it.

---

## SELF-CHECK

1. **This skill's checks first** – the ones its REVIEW step names, cheapest first; a scripted check gates on its exit code.
2. **Then, always** – output landed where agreed; references and paths sane; **decision distribution** – every decision → the work item that implemented it or an explicit exclusion, by its D-ID in the brief where one is open, otherwise in plain words, never a decision's ID – the table is built, never assumed; every acceptance line passes with evidence.

*IF a check fails* → trivial → fix and re-run; else → go back to the skill's EXECUTE step, fix, and re-run this review.

**Self-tick path** – *IF this skill is `tier: light`, or its REVIEW step names a simple path this run is on* → prove the acceptance checklist yourself in the form `§ THE ACCEPTANCE CHECKLIST` sets, id by id, and deliver the proof list with the output – the user is the independent check; iterate on their feedback, re-proving the ids that changed. On a simple path with the brief open, also put the proof list in `<worklog>`; a light skill posts no report and no proof comment. Then go to the skill's WRAP-UP step; the rest of this file does not run.

---

## INDEPENDENT REVIEW

*IF the plan's Reviews setting includes the final review* → dispatch `revenue-diy:reviewer` on the INTEGRATED whole, sized to the risk tier the skill's REVIEW step names: *IF it names Low, or names none and the work is internal and reversible* → ONE review with one verdict takes the whole target – the review-unit line of the plan step's unit rule does not cut it; its brief is sized by the plan step's unit rule – its size-by-peak limit, never its review-unit cap, which cuts only the units of the ELSE branch below – and batched past that limit, every part in exactly one batch and every acceptance id `A<n>` given to exactly one batch, each batch writing its own report `review_final_b<n>` (its re-run `review_final_b<n>_<k>`); wherever `§ THE ACCEPTANCE CHECKLIST`, `§ ROUTE FINDINGS` and `§ REVIEW QUALITY GATES` say a unit, a batch is one, and the batch reports read as one proof list and one verdict; *ELSE* → its target is cut into units by the plan step's unit rule like any other work – ONE reviewer per unit, a whole that fits one unit going to ONE reviewer and a diff over that rule's review-unit cap always cut. Each reviewer is announced **`Reviewer (<model>): <the announce noun the skill's REVIEW step names>`** and dispatched with `{brief:[the work-log item, or brief.md], task:[its acceptance checklist – review the integrated whole, or this unit's part and the seams given to it, against the rubric and prove every id given to it, in the form § THE ACCEPTANCE CHECKLIST sets; the proof goes to <the comment on the work-log item, named, where the work has one and ONE reviewer takes the whole, else your report>], target:[the integrated artefacts], rubric:[the rubric the skill's REVIEW step names + the acceptance ids and their proof form as § THE ACCEPTANCE CHECKLIST sets them], review:[a new report in <scratch> named review_final], context_files:[the topics the rubric rests on]}`. **The slot:** a `context_files` entry is a name exactly as the index lists it – a pillar, a full topic path, or a tag view such as `*:documentation`; never a `.md` name. An empty slot means the agent reads the index alone. The model and any effort are the ones the plan set for reviews, else the default the skill's REVIEW step names. A re-run goes back to the same reviewers: *IF a unit's reviewer can still be resumed and has not answered blocked with a hand-off* → resume it; *ELSE* → dispatch one as above. A re-run's report is named `review_final_<k>`. With several units, write the cut – in `§ PLAN` where the brief is open, otherwise in the reply – before any unit goes out: the units together cover the whole target (for a code change, the whole diff), every changed file in exactly one unit; every seam – an interface one unit changes and another reads – is named and given to exactly one unit; every acceptance id `A<n>` is given to exactly one unit. Every unit is a reviewer that did not build the work, on the model and any effort set for reviews. Each unit reviews its part and the seams given to it, proves exactly the ids given to it, and names its report `review_final_u<n>` (its re-run `review_final_u<n>_<k>`). Together the unit reports are the pass's one proof list: an id no unit proved is a P1.

THEN, always: review the INTEGRATED whole yourself against the brief – seams, consistency, decision distribution. *IF per-phase or per-item reviews ran* → your pass is about the seams rather than the pieces. *IF no independent review ran* → say so at WRAP-UP, so the user knows what the output was and was not judged by.

---

## ROUTE FINDINGS

P1 blocks · P2 should fix · P3 nice.

**Class every finding SURFACE or TOOLING.** SURFACE is the thing being shipped; TOOLING is what helped build or prove it – test harnesses, proving scripts and test helpers. A TOOLING finding is P3 by default; a tooling defect that hides a surface defect makes the hidden surface defect the finding, classed SURFACE at its own severity, and a surface defect is never down-rated because the tooling found it. Weak evidence that a check ran – a bare "checked by hand", no screenshot or log, a check script that crashed – is TOOLING, P3, when the shipped surface is verified correct; it is SURFACE only when it leaves a surface defect unfound.

- **Wrong or missing runtime inputs** → fix, re-run.
- **Impeaches a locked input** → STOP and report to the user.
- **P1 / P2** → fixed per the skill's Execution rules; *IF this skill's REVIEW step names a Low risk tier* → ONE narrow re-check, defined below, and a P1 or P2 it still finds goes to the user, named with what was tried – never a follow-up on your own say – and no further round runs without the user's answer; *ELSE* → the final review re-runs in full, as `§ INDEPENDENT REVIEW` sets.
- **P3** → fixed straight away, with no re-review.
- **Outside this work's acceptance** → a follow-up, named in the report and put in `<worklog>`, never left only in a review report.

**The narrow re-check** – every unit of the last pass re-checks its part of the fix diff, routed as `§ INDEPENDENT REVIEW` routes a re-run. Its task is to confirm each finding is closed and no new P1 or P2 appears, re-prove the ids given to it that the fix touched, and carry its other ids, with their proofs, from the last pass, whose report(s) it is given. The units' parts cover the whole fix diff, every changed file in exactly one; their proof lists, in the form `§ THE ACCEPTANCE CHECKLIST` sets, are together the run's last pass – one proof list, every id exactly once – each report named as a re-run's.

**An edit after the final review re-runs it** – any change to the output after the final review but a P3 fix, by a worker or by you, re-runs it before the report: *IF this skill's REVIEW step names a Low risk tier* → ONE narrow re-check of the edit, and a P1 or P2 it still finds goes to the user, as `P1 / P2` above sets; *ELSE* → in full, round after round while it finds a P1 or P2. A P3 or a point the final review raises may be fixed by you rather than its agent.

Log every review with `F<n>` IDs, classes and verdicts – in the brief's `§ REVIEW RESULTS` where the brief is open, otherwise in the reply – there in plain words, never a decision's ID.

---

## RECORD THE REVIEW

When the routing closes, write your own integrated review – with the proof list where you wrote it – and put it in `<worklog>`, then every final review report, the last pass last: here, where they are written, not at WRAP-UP.

---

## REVIEW QUALITY GATES

✅ Self-checks pass, decision table built, your own integrated review done?
✅ Every finding fixed – a P1 or P2 re-reviewed – or named as a follow-up; all logged as `F<n>`; every review report in `<worklog>`?
✅ The last pass's proof list – across all its unit reports where the review was cut – covers every acceptance id exactly once, each with its proof, carried to the live act, or named as open, and no edit to the output but a P3 fix came after it?
