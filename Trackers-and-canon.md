# Trackers and canon

The four parts of a studio: canon, the roster, the trackers, the working rules. This is the third one.

## One tracker per delivery line

Not one combined project tracker. `DESIGN_TRACKER.json`, `ONLINE_DEV_TRACKER.json`, and so on. A second line means a second JSON; the shell renders any of them unchanged.

Two shapes exist in practice:

* **Line tracker** — positional arrays, feeds the dashboard directly
* **Programme tracker** — object-keyed (`canon_versions`, `pipeline`, `assets`, `open_questions`, `decisions_required`, `backlog_epics`…). This is where `suite_version` lives, once, for the whole studio

Schemas: [`references/tracker-schema.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/tracker-schema.md).

## Memory files

`SESSION_STATE.md` at the canon root is the default and holds the next step — session open reads it first.

Real projects grow up to two more tiers: a coding agent's project-memory file (conventionally `CLAUDE.md`) and a condensed per-line state file. **A tier gets added when a real second reader exists**, not speculatively.

**Precedence:** for version-specific facts, the most version-specific file wins. For locked facts the order inverts and the locked-architecture tier wins — a state file contradicting it is reporting drift, not announcing a change.

Every tier names the others and states the rule. Superseded content carries a supersession header. No tier duplicates another's owned fact. One copy of each file.

Detail: [`references/memory-tiers.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/memory-tiers.md).

## Issues vs defects

* An **issue** is a condition. *"The build was never synced to canon."*
* A **defect** is a numbered, reproducible ticket against a stated version. *"#183 — notes disappear on Crisis, v0.20."*

Defects live in the Defect & Task Register with `foundIn` / `fixedIn` versions and an `externalRef` for tickets held elsewhere. A defect found in a version **later** than the evidence baseline is proof the baseline has moved.

Refs follow one programme-wide prefix registry: `M B R I D AP PG S Q E T F P`. Two real collisions are documented rather than silently resolved — `P` is also used for build phases by projects that numbered phases before a portfolio view existed, and `E` covers both registered enhancements and backlog epics. → [[Defects, issues and refs|Defects-and-refs]]

## The evidence baseline

The pair that catches what a date stamp cannot:

* `meta.evidenceBaseline` — the version the marks were derived from
* `meta.subjectVersion` — the version now shipping
* `meta.baselinedAt` — when the baseline was last taken

When the first two differ, a `~ PROVISIONAL` banner renders and every `pass` degrades to the pending tint with a `*` and a footnote naming both versions. `pending`, `blocked`, `fail` and `na` are untouched — degrading applies only to **claims of success**, and the rule never advances a mark or guesses what the newer version does.

Without it, a tracker rewritten this morning about a build from three versions ago reads green on every signal it has.

## Write discipline

* **A dashboard is a view.** Fix the tracker, re-generate. Never edit the page to correct a fact
* Reasoning lives in the decision log, state lives in the tracker, and neither duplicates the other → [[Decision log format|Decision-log-format]]
* An existing tracker is **adopted, not duplicated**. Two copies of one tracker name is an issue to raise before writing anything
* A logged decision names what it invalidates, and affected rows are re-marked deliberately by someone who looked at them. There is no automatic staleness cascade — nothing ever used one honestly
* `pending` is the default, and no note means no claim. **Never mark `pass` on a code review, an intention, or "it should work"**
