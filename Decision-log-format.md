# Decision log format

Anything design-controlled changes only through a dated decision-log entry. That's working rule 2, and it's the mechanism that stops canon drifting by conversation.

## Where it lives

A **decision-log folder at the canon root**, one dated markdown file per decision, alongside `SESSION_STATE.md` and the tracker JSONs. Not a single append-only file: one decision, one file, so a decision can be cited by name and can't be quietly edited inside a wall of text.

```
canon-root/
├── SESSION_STATE.md
├── DESIGN_TRACKER.json
├── ONLINE_DEV_TRACKER.json
└── decisions/
    ├── 2026-07-27-D13-register-digital-only-mechanics.md
    ├── 2026-07-27-D14-hosting-consent-per-surface.md
    └── 2026-07-28-D15-pivot-digital-source-to-repo.md
```

Filename: `<ISO date>-<D-ref>-<short-slug>.md`. The date first so the folder sorts chronologically, the ref so it can be cited, the slug so you can find it without opening it.

## The entry

Five things have to be recoverable from an entry six months later: what was decided, when and by whom, what it rests on, **what it invalidates**, and what the alternatives were.

```markdown
# D13 — Register digital-only mechanics (E1/E2/E3)
Date: 2026-07-28 · Decided by: Dan · Raised: 2026-07-25

## Decision
Register E1 (difficulty multiplier) in canon. Park E2 (budget economy) behind a
config flag defaulted off. Revert E3 (GM custom crisis).

## Why
E1 has been used in two pilots and its effect is understood. E2 changes scoring in
a way the physical deck can't mirror. E3 has no facilitation material behind it.

## Rests on
- card_data.py v6 (locked)
- Scoring_Matrix v3.0
- Playtest notes 2026-07-12, 2026-07-19

## Invalidates
- ONLINE_DEV_TRACKER.json → modules `scoring`, `timers` — re-mark, cite D13
- DESIGN_TRACKER.json → digital_enhancements E1/E2/E3 status
- Workshop Manual v1.2 §4 — needs an E1 paragraph

## Considered and rejected
Register all three now — rejected: E2 has no physical equivalent, so the two lines
would diverge with nothing recording it.

## Open questions raised
Q11 — does E1 need a facilitator-visible indicator, or is it silent?
```

**"Invalidates" is the section that earns the format.** A decision that names nothing it breaks is usually a decision nobody has thought through. Each row named there gets re-marked in its tracker with `D13` in the evidence note — deliberately, by someone who looked at it. There is no automatic cascade; see [[Working rules|Working-rules]] rule 2.

## What the tracker holds

The log holds the reasoning. The trackers hold the state, in two separate places:

| Field | Holds |
|---|---|
| `decisions_required[]` | `id` · `title` · `note` · `choice` (null until called) · `details` · `raised` · `resolved` |
| `decisions[]` | `date` · `by` · `summary` · `drive_ref` — the pointer to the log file |

An open decision is `choice: null`, and it surfaces on the [[Facilitator dashboard|Dashboard-Facilitator]] and in `SESSION_STATE.md` under *Decisions awaiting owner*. Calling it sets `choice`, fills `resolved`, adds the `decisions[]` row pointing at the log file, and re-marks whatever the entry says it invalidates.

`SESSION_STATE.md` carries only the last three to five decisions, one line each, with the log filename. It is not a history dump — that's what the folder is for.

Schemas: [`tracker-schema.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/tracker-schema.md) · [`session-state-template.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/session-state-template.md).

## What always gets an entry

* Any change to a design-controlled value
* Adding, retiring or parking a skill, and any suite version bump
* A new delivery line, or a line being cancelled
* The **hosting answer**, per surface, with the date and which pages it covered ([[Hosting and privacy|Hosting-and-privacy]])
* A scope decision that unblocks a gated skill
* Choosing between two canonical assets that disagree — with both sources cited ([[Canon-first workflow|Canon-first-workflow]])

## What doesn't

Numbered defects (they live in the register — [[Defects, issues and refs|Defects-and-refs]]), issues, and anything you haven't actually decided yet. A decision entry written for a preference nobody committed to is worse than no entry: it reads as settled.

## Conventions that keep it usable

* **One decision per file.** A file with three decisions in it gets cited for the wrong one.
* **Never edit a called decision.** Supersede it with a new entry that names the old ref, and the older entry keeps a supersession line at the top.
* **Refs are unique programme-wide** — `D` in the one prefix registry. A ref reused for two things is a real defect; the reference programme carries one id used for three, and its hub flags it rather than renumbering underneath the changelogs that already cite it.
* **"No" is a decision.** Declining to host, declining a mechanic, declining a line — logged the same way, with the same date and reasoning.
