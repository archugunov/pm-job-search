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
  ask — the first was dropped and never picked back up), and again in the
  2026-08-24 manual check 1 close. Rule A in `tone.md` covers it; nothing
  enforces it. Three sightings across two skills and both wording regimes, so it
  is not specific to the unlocked copy — it is wherever a skill has more than
  one thing to say at the end.

- ~~**`/setup` re-run mode skips Step 4 (positioning).**~~ Fixed 2026-08-24.
  Found by manual check 1: the loop ran 1 → 2 → 3 → 5 → 6 → 7 → 8. The spec now
  says positioning is offered as a single keep / update / skip, proof points and
  moat are not offered in either mode, and `## Positioning` is not one of the
  freeform sections the no-touch rule protects — which was the ambiguity behind
  the contradiction. Verified the same day: re-running the loop from the same
  point now offers positioning where it previously jumped to geography
  (`check1b-step4.md`).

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

- **`/today` should arrive as a nudge on the first run, not as a separate
  question.** From `2026-07-11` ("no previous context on /today. Coherence
  violation. It should be a nudge in the first run, not a separate question").
  Reproduced in `2026-08-23b`: coherence flagged turn 12 for asking whether the
  daily brief should run automatically before the user had ever seen one, and
  she had to guess the command at turn 18.

## Open — visible in the spec, but no journey exercises the path

Not "unverified" so much as unverifiable: there is no run that could show these,
because nothing invokes the code. The missing coverage is the more useful
finding, and fixing it is a journey change rather than a product one.

- **"triage" survives at `evaluate-position/SKILL.md:242`** — "suggest
  `/pm-job-search:dashboard` to triage the updated pipeline" — while `TONE.md`
  bans the word as an internal process term and offers a replacement on its own
  vocabulary table. From `2026-06-07/maya-active-loop`. Confirmed present by
  grep; unconfirmable by transcript, because **no journey invokes
  `/evaluate-position`**.

- ~~**Mis-levelled example roles in the CV-derived branch.**~~ Checked and
  closed 2026-08-24 by manual check 4. The CV branch derives level-matched
  options (Lead PM / Group PM / Principal PM / Head of Product for a CV showing
  two Lead PM roles) with an evidence line naming real roles, so it never had
  the defect. But the check found the original list still living in
  `templates/profile.template.md:22`, written verbatim into every profile the
  plugin has produced — the 2026-08-23 fix changed the question and not the
  artefact. Both template comments now describe the field instead of naming
  titles.

## Open — no single place to check

- **Density and skimmability as a standing rule.** From
  `2026-06-07/maya-active-loop` ("very dense paragraph, split into several
  bullets or paragraphs with a clear message and split a call to action. Always
  use formatting optimized to quick skimming"). Addressed case by case — the
  `/job-search` run summary, `/today`'s pipeline state — but never stated as a
  rule applying to every skill's output, so each new surface re-earns it. Tone's
  worked examples currently say the opposite as often as not ("a long turn that
  had to be long" is explicitly not a violation).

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
