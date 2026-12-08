# DEBUGGING WORKFLOW

> **Version 1.7** | 2026-12-06

Loaded by `engineering` when a task IS a bug (`fix` mode – the DESIGN research core) or when a bug is met during a build's own EXECUTE – checks failing mid-build, a REVIEW failure included, whose fix runs as an EXECUTE fix round. Evidence before hypothesis, cheapest tool first.

---

## SKIP GATE

*IF the fix is obvious from the error message alone (typo, missing import, clear one-liner)* → skip the protocol – no protocol for trivial bugs: *IF running as `fix`-mode DESIGN research* → make NO edit here – report the cause and the proposed fix to the user, then WAIT, as the first branch of Fix & Verify below sets; *ELSE (a bug met during a build's own EXECUTE)* → fix directly, note the evidence, and return to the calling step.

---

## THE PROTOCOL

### 1. Capture & Reproduce

- Capture the EXACT error – message, stack trace, screenshot, failing input.
- Establish reproduction: what action, what conditions, how often. **A bug you can't reproduce, you can't prove fixed.**
- Note environment (browser/device/platform, live vs dev) and WHAT CHANGED recently (`git log`/`git diff` when in a repo).

### 2. Isolate

- Narrow the scope: which layer – frontend, backend, data, integration, configuration?
- Bisect: does a minimal case fail? Does disabling the suspect component clear it?
- NEVER touch two variables at once – one change per observation.

### 3. Diagnose – cheapest evidence first

Climb the ladder only as far as needed; resolve tools by capability against the business's tool facts – `get_context` with `{"skill": "engineering", "files": ["*:tools"]}` – the `tools` tag view – when it is not already loaded this session – or from what the user named:

1. **Error output + logs already in hand** – read what you have before generating more.
2. **Code inspection** – read and search the failing path; most bugs are visible in code once isolated.
3. **Runtime observation** – browser console/network via a `testing` / `browser-automation`-tagged tool, its session closed as soon as the check is done; no tooling → guide the user through their browser DevTools (Console, Network) and capture what they see.
4. **Platform/server logs** – locations per the engineering conventions the connector points at; no access → ask the user to pull them. An automation platform's execution log is the primary record for a workflow bug – read the failed execution before the code.
5. **Interactive probing** – targeted debug logging or live probes (REMOVE after; never leave debug artefacts).

Form the hypothesis FROM the evidence, then confirm it with one targeted check. A pattern-matched guess ("this is usually X") is a hypothesis to TEST, never a diagnosis.

### 4. Fix & Verify

- *IF running as `fix`-mode DESIGN research* → STOP here: report root cause + WHY it broke + proposed fix to the user (they may redirect), then WAIT for their reply and make NO edit before it – a request to fix is direction, not approval; the fix lands at the skill's EXECUTE step once they approve it. On the skill's simple path this proposal carries the numbered acceptance checklist and IS the plan, so their approval of it is the plan approval, not a go-ahead given before the plan.
- *ELSE (a bug met during a build's own EXECUTE)* → implement the minimal targeted fix, RE-RUN the exact failing check, then check the blast radius – what else uses this code path?

---

## EXIT GATES

✅ Root cause identified with evidence (not a symptom patched)?
✅ Fix verified by re-running the ORIGINAL failing case (or handed to EXECUTE with the proposal)?
✅ No debug artefacts left behind?
