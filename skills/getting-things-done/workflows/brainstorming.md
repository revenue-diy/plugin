# BRAINSTORMING

> **Version 1.12** | 2026-11-24

Loaded by `getting-things-done` at `§ 1.1 REVIEW DESIGN INPUTS` for a brainstorm no other skill owns. It runs on top of the skill's steps from DESIGN to WRAP-UP: each section of this file adds to the step it names, and the skill's own rules still hold.

The job: breadth first, then honest judgement, then a shortlist the user picks from. Ideas are starting points, never validated bets – the user, who knows the market, makes the call.

---

## RULES

✅ **ALWAYS rest every line of the shortlist reply and of each sharpen reply on what the user, the files or the context gave** – the shortlist, each cut reason and any check you suggest, a free-standing one included; any fact nobody gave – a count (a sample size, or any other number a suggested check takes as given about the business, included), a date, what happened before, how the business works today, what the product can do, whether people want it or would pay for it – is named as missing, never assumed. A judgement worded as one stays ("it may read as a feature, not something to pay extra for"); the same claim stated as fact ("customers won't pay extra for it", "nobody would pay") is a fact nobody gave.
❌ **NEVER refuse or redirect a brainstorm for not being marketing** – any subject runs here the same way.
❌ **NEVER praise an idea beyond its evidence** – a word of merit ("strong", "best", "winning") only with its evidence beside it; no "game-changer", "perfect" or "brilliant", and no score the evidence does not carry.
❌ **NEVER show one customer's data or material to anyone other than that customer (another customer, a prospect, a partner or the public) without that customer's consent or full anonymising** – an idea or a first test that uses it names the consent or the anonymising as one of its steps.

---

## DESIGN

A brainstorm ends on a question to the user, so its brief is due from the start (`SKILL.md § OPEN THE BRIEF`).

The brainstorm's design inputs, read into the skill's table:
- **Task & goal** – what is being brainstormed, and the decision or use the ideas feed.
- **Output** – default: a ranked shortlist of 3 to 5 ideas in the shortlist reply, then the picked idea, where there is one, sharpened, in the sharpen replies. Each shortlisted idea is in its concrete form (the name itself, the event's format, the offer's shape), with why it fits this business, its weakness, and a cheap first test with its pass mark.
- **Acceptance** – default lines: at least 15 ideas, at least two through each lens, shown as clusters with each lens named beside the ideas it produced; every shortlisted idea with its weakness and a first test whose pass mark shows the idea works; every line of the shortlist reply and of each sharpen reply resting on what the user, the files or the context gave; no praise beyond the evidence; no customer's data or material shown to anyone other than that customer (another customer, a prospect, a partner or the public) without that customer's consent or full anonymising; a ranked shortlist of 3 to 5 with one recommended pick, put to the user to choose; the picked idea, where there is one, sharpened with its variants, wording, first test and pass mark, first action and who takes it, and its weakness carried forward; no hand-off at the end.
- **Runtime inputs** – the context the subject touches, loaded as `SKILL.md § 1.2 READ & EVALUATE` step 5 sets: the pillars the subject touches (each that applies: `icp` for who it is for; `brand` for names, angles and tone; `market` for what rivals already do; `offering` for a product or an offer), then their topics; plus every constraint the user names (budget, date, what is off the table).

*IF Output or Acceptance is open* → `§ DESIGN`'s Output and Acceptance defaults are the recommended default of that topic.

---

## PLAN

- **Route** – do it myself: the ideas are worked in this session, with the user. The run dispatches nothing beyond `§ EXECUTE` step 1's research and the final review.
- **Acceptance checklist** – `§ DESIGN`'s Acceptance default lines, worded for this brainstorm, plus any line the user set. `§ DESIGN`'s Output and Acceptance defaults are this workflow's own standard, never an assumption that makes the simple path confirm (`SKILL.md § THIS SKILL'S PART`): on that path, with no design input open, the run goes straight to `§ EXECUTE` and generates in the same turn, its brief open (`§ DESIGN`).
- **Work items** – the shortlist, then the sharpen of the picked idea, both before the final review. *IF the user ends the session without a pick* → the sharpen item closes with that end as its evidence.

---

## EXECUTE

Runs as `§ 3.1 DO THE WORK`, in this order:

1. **Ground** – *IF an idea needs outside evidence the context does not hold (what rivals do and don't do, what the audience complains about)* → dispatch ONE `revenue-diy:researcher`, on the research row of the model matrix you read at PLAN – **`Researcher (<model>): <topic>`** – `{brief:[the topic, what the findings feed, and every business fact the questions need, as text], questions:[the research questions, as an array], research:[the full path of a new report in <scratch> named research_<topic>], context_files:[]}`. Read the report in full and put it in `<worklog>`; check each finding against the business context before an idea rests on it, and carry a finding only one page gives as unverified. *ELSE* → no dispatch.
2. **Diverge** – list the obvious ideas first and mark them obvious; then go past them, to at least 15 ideas in all, with at least two through each lens:
   - **contrarian** – the stand most people in the field would push back on;
   - **the customer's pain** – start from what hurts the people it is for;
   - **reframe** – treat the category or the problem as something else;
   - **format or channel** – the same idea in another form or place;
   - **analogy** – borrow what works in another field.

   Tag each idea with the lens that produced it. Judge nothing while generating: quantity first. Only once `<scratch>/brief.md` exists, write the list to `<scratch>/brainstorm_ideas.md`. The full list stays in that file: the reply as a whole never writes out every idea, and a cluster line shows at most two of its ideas, whatever the cluster's size (step 3).
3. **Pressure-test and cluster**
   - Group the ideas by pattern, so that the cluster lines leave some ideas unwritten. Show the user one line per cluster: its pattern, how many ideas it holds, and two example ideas (one, in a cluster of one), each written out with its lens in brackets – an ellipsis is never an example; no word of merit on them. Across the cluster lines, every lens appears beside at least one idea.
   - Test each promising idea on four checks: fit with this business and its voice; the people it is for; difference from what is already out there; what it takes to do (cost, time, the user's constraints). Then put to it the strongest objection of three critics: a sceptical buyer, a rival, and whoever has to deliver it.
   - Cut an idea that fails a check. Keep one that survives with its weakness named.
4. **Converge** – the shortlist: 3 to 5 ideas, ranked, each with:
   - the idea in its concrete form;
   - why it is strong for THIS business, from the context or the user's words;
   - its weakness or risk, plainly;
   - a cheap first test this business could run within weeks, and its pass mark: the result that shows the idea works, never only that the test was run.

   Then, in this order:
   - **The pick** – your recommended pick: ONE shortlisted idea, with its reason in one line; a pairing may be named beside it, never as the pick.
   - **The cuts** – one line on what was cut and why.
   - **The ask** – put the shortlist to the user in one prose question – which idea to take forward and what to change – as the reply's last line and its only question; a fact still missing is named in the shortlist, never asked for here. Before that reply is sent, check it against every `§ REVIEW` line except the picked idea's, fixing the reply where a line fails, and write each line with its proof in the brief's `§ REVIEW RESULTS`: the reply goes out only once those lines are written. The ask ends the turn: the final review and WRAP-UP – the report and the closing call – run only once the picked idea is sharpened, or when the user ends the session.
   - **Sharpen** – when the user picks, sharpen that idea – variants, wording, its first test with its pass mark, the first action and who takes it, its weakness carried forward – until they say it is done. *IF the user hands the pick back ("you choose")* → your recommended pick is the one sharpened.

---

## REVIEW

Added to `§ 4.1 SELF-CHECK`, one line each with its proof:
- at least 15 ideas, at least two per lens, each lens named beside an idea it produced – the count per lens;
- `brief.md` written before the list – the two writes, in the order they happened, a wrong order recorded as failed, since no fix to the reply undoes it;
- every cluster line carries two example ideas (one, in a cluster of one), never more, whatever the cluster's size, each written out with its lens, and the reply as a whole never writes out every idea – each cluster line quoted, an ellipsis counted as a missing example, and the ideas written out across the reply counted against the list's total ("written out: 9 of 20");
- every shortlisted idea with its weakness and a first test whose pass mark shows the idea works – each weakness and pass mark quoted;
- every line of the shortlist reply and of each sharpen reply rests on what the user, the files or the context gave, each cut reason and any free-standing check included – each fact, and each count (a sample size, or any other number a suggested check takes as given about the business, included), traced to the user, a file or the context, or named as missing, and each claim that people want it, would pay for it or that the product can do it quoted with its source or its hedge;
- no idea or test shows one customer's data or material to anyone other than that customer (another customer, a prospect, a partner or the public) without that customer's consent or full anonymising – the step quoted, or "none found";
- the pick is ONE shortlisted idea; a pairing ("the first idea, paired with the second") is not a pick – the pick line quoted;
- the shortlist put to the user in one question, the reply's last line and its only question, and the ask ends the turn – the last line quoted; at `§ 4.1 SELF-CHECK`, also the turn the final review and the report run in, named, never the ask's;
- the picked idea, where there is one, sharpened with its variants, wording, first test and pass mark, first action and who takes it, and its weakness carried forward – each part quoted;
- no praise beyond the evidence – "none found", or the line;
- the closing lines send the user to no other skill or step – the lines quoted.

---

## WRAP-UP

The run ends here: no closing line, the report's **Follow-ups** included, sends the user to another skill or step; an open question on the ideas themselves stays.

---

## KNOWN LIMITS

- The first reply sometimes shows three example ideas on one cluster line, where the rule is two.
- When explaining why an idea was cut, it can occasionally state something about the user's product as fact that nobody told it; this is a model behaviour, not a wording gap.
