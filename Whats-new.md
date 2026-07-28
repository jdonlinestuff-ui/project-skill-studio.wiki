# What's new

Current: **v1.11.0** (2026-07-28) · dashboard spec **v3.4**. Full history in [`CHANGELOG.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/CHANGELOG.md).

## Unreleased

**A fifth colour scheme, Navy.** Added to both reference builds with the full 20-token set and verified numerically before going in — worst pairing 4.66:1 against AA's 4.5. Switcher order is Canon, Slate, Navy, Dark, Mono. Needs the matching `DASHBOARD_SPEC.md` §6 edit to become binding.

## v1.11.0

**Facilitator and Resources are interactive again. This reverses last release.** v1.10.0 had made both read-only, exempt from the action trio, CREATE PROMPT and the scheme switcher, reasoning that a surface with no write-back loop didn't need the machinery that serves one. Building them for real showed the opposite: marking rows pooled from every line and compiling them into one hand-off is exactly what a review meeting is for, and a read-only briefing card removed the one thing that made opening either page mid-meeting worth it.

Both now carry the trio, CREATE PROMPT and the scheme switcher, plus a click-to-scope index and dropdown/search filtering the single-line shell doesn't have. The honesty rules were never the part the controls protected, and are unchanged.

**The ISSUE · PROBLEM · NEEDED triple.** Rows you have to act on can be authored as three fields instead of one flat note — because a flat note smears together what this is, why it matters, and what has to happen next. One-line clamp per field with a per-row expand toggle and EXPAND ALL in the bar. A row missing any of the three stays a flat note rather than shipping a guessed triple.

**A header function/purpose/objective block**, so a dashboard states what it tracks, why, and what "done" means for that line. Hides column by column when empty, so older trackers render unchanged.

**Empty sections keep a lone `(+)`**, so a facilitator can direct what belongs in an empty section instead of hitting a dead end.

## v1.10.0

Three dashboards instead of one, and hosting became a real question: asked per surface, answer logged as a decision. Intake started asking what the project's live operation actually is, and to drop the Facilitator surface for a project that has none.

## v1.9.0

One tracker JSON per delivery line, replacing the single-tracker mandate. The **evidence baseline** pair and the degrade rule. The **Defect & Task Register** with the programme-wide ref-prefix registry. **Memory tiers** and the precedence rule between them.

## Earlier

* **v1.8.0** — the Resource Tracker archetype: portfolio roster, people and allocation, and the derive-if-roster-exists rule
* **v1.7.x** — Feedback & Suggestions; real Playwright screenshots of the reference build replacing an SVG mockup generator that had drifted; the Cowork-vs-regular-artifact finding
* **v1.4.0** — static bake out, live fetch in. A dashboard became a view over a JSON source, because the moment a status is typed into markup it starts lying

What's deferred, ruled out or still open: [[Roadmap]].

---

## If you read the old wiki

Four things it told you that are no longer true:

1. **"Facilitator and Resources are read-only — no Actions, no CREATE PROMPT, no scheme switcher."** Reversed in v1.11.0. All three surfaces are interactive.
2. **"Drop the buttons and you have a briefing card."** That framing went with the exemption.
3. The spec was cited at v1.7.0-era numbering. The authority is now `DASHBOARD_SPEC.md` **v3.4**.
4. Screenshots predated the triple format, the header purpose block, and the pooled-surface index and filters. Every image in this wiki was taken from the current reference builds.
