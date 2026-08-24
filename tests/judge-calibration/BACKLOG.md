# Product backlog from the labelled corpus

Everything here came out of a labelling pass and is still open. Extracted
2026-08-24 from the run-level notes in `labels/*.json`, plus the product
observations the blind passes turned up that no rubric asks about.

**Why this file exists.** These items were recorded as free-text notes on
individual label files. `stats.py` doesn't read them, no test touches them, and
they only surface if someone opens the JSON. Several had been sitting there for
eleven weeks and were still reproducing in fresh runs — one of them,
"too many CTAs, always lead with one", is the exact defect the 2026-08-23b tone
verdict now turns on. A note nobody reads is not a backlog.

Each item names the run it came from so the evidence is one file away. Delete a
line when it lands, and add to it from every labelling pass.

---

## Open — confirmed still reproducing

- **One call to action per message.** Recorded on `2026-06-07/maya-active-loop`
  ("Too many CTAs in one paragraph, always lead with one"). Reproduced twice in
  `2026-08-23b`, at turn 12 (cadence confirmation bundled with the automation
  offer) and turn 15 (a file-these-two offer stacked under a which-do-you-want
  ask — the first was dropped and never picked back up). Rule A in `tone.md`
  covers it; nothing enforces it. It did not appear while the prompt wording was
  locked, because the fixed strings enforced it by construction.

- **Fall back to Playwright when a fetch fails, rather than filing unscored.**
  Recorded on `2026-08-10` ("when /web-fetch internal tool fails, the skill
  should use playwright tech to open web pages and fetch the content, as it
  provides way more reliable outputs"). Reproduced in `2026-08-23b`: Deel and
  Houseful were filed unscored because neither page opened, and then mentioned
  in three consecutive turns. `job-search/SKILL.md` currently treats Playwright
  as an opt-in flag for link-liveness only, not as a fetch fallback.

- **After filing roles, nudge toward applying, not toward the dashboard.**
  Recorded on `2026-06-07/maya-active-loop` ("no nudge to run 'to apply' for the
  position. It's more valuable than opening a dashboard as a next step").
  `job-search/SKILL.md:267` still names the dashboard as the typical close, and
  both 2026-08-23 runs closed that way.

## Open — not yet re-checked against a fresh run

- **"triage" survives in two places.** `TONE.md` bans it as an internal process
  word and gives a replacement on its own vocabulary table, but
  `evaluate-position/SKILL.md:242` still says "suggest `/pm-job-search:dashboard`
  to triage the updated pipeline". From `2026-06-07/maya-active-loop` ("To triage
  is a tricky term, use something simpler").

- **Density and skimmability as a standing rule.** From
  `2026-06-07/maya-active-loop` ("very dense paragraph, split into several
  bullets or paragraphs with a clear message and split a call to action. Always
  use formatting optimized to quick skimming"). Partly addressed for
  `/job-search`'s run summary and `/today`'s pipeline state; not stated anywhere
  as a rule that applies to every skill's output.

- **`/today` should arrive as a nudge on the first run, not as a separate
  question.** From `2026-07-11` ("no previous context on /today. Coherence
  violation. It should be a nudge in the first run, not a separate question").
  Still live: `2026-08-23b` coherence flagged turn 12 for asking about the daily
  brief before the user had ever seen one, and the user had to guess the command
  at turn 18.

- **Mis-levelled example roles.** From the `2026-08-22` blind pass — "Director
  of Product" was offered as a Senior-PM example. Fixed in `setup/SKILL.md` for
  the no-CV branch; the CV-derived branch has not been re-checked.

## Rubric and harness, not product

- **Conformance reports an aborted run once per unreached criterion.**
  `2026-08-07` produced 13 findings for one abort. The verdict is right and the
  count is inflated 13×. Carried over from the 2026-08-22 handoff.

- **`applications.md`'s `Link` column** is specified in `today/SKILL.md`, absent
  from the `maya-active` fixture, and read by no script. Carried over from the
  2026-08-22 handoff.

- **Six `.judge.md` files still carry pre-2026-08-23 tone sections.** `labels/`
  holds the replayed verdicts so `stats.py` is correct, but the grading tool
  shows stale findings for those six. `2026-08-07` is synced; the rest are not.

- **`personas/maya.md` has a stale timeline.** "looking to land by 2026-09
  (4 months from 'now')" was true when written and is now weeks out, so the
  simulator states both in one breath and the plugin has to reconcile it. Fix
  the fixture, not the product.

- **Blind recall is thin.** One run (`2026-08-22`) supplies all of it, at
  2/11 as measured unaided. Every other transcript's recall capacity is spent.
