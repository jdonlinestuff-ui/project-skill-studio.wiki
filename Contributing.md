# Contributing

The licence is [CC0-1.0](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/LICENSE) — public domain, no attribution required. Fork it and change whatever you like. This page is for changes meant to come *back* here.

## What this repo is, so a change lands in the right file

There is one authority per subject, and prose that restates it is a copy that will drift:

| Subject | The authority |
|---|---|
| The workflow — phases, what a run does | [`SKILL.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/SKILL.md) |
| Dashboard rules — data contract, marks, type, controls, sections | [`references/DASHBOARD_SPEC.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/DASHBOARD_SPEC.md) |
| The single-line tracker shell | [`references/dashboard-reference.html`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/dashboard-reference.html) |
| The pooled Facilitator / Resources shell | [`references/facilitator-hub-reference.html`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/facilitator-hub-reference.html) |
| Tracker JSON shapes, refs, baseline fields | [`references/tracker-schema.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/tracker-schema.md) |
| What every generated skill embeds | `generated-skill-template.md` · `working-rules.md` · `skill-baseline.md` |

**A spec change that isn't reflected in the reference build isn't finished, and neither is the reverse.** The spec is what's binding; the build is what people copy. When they disagree, whichever one shipped last is a defect.

## The rules this repo applies to itself

They're the same rules it bakes into generated skills, and a change that breaks one gets rejected on that basis alone:

* **Verify by running, not by reading.** Several bugs in this repo's history were invisible in the diff and obvious on execution: a function defined and never called, a string replace whose anchor had moved, a partial payload that crashed on `undefined.length`. Open the file, exercise the path.
* **Surgical changes.** Re-author the one section or module, don't rebuild the file.
* **Name what you found rather than quietly fixing it.** The changelog carries "found while implementing, not part of the ask" entries for exactly this. A silent fix in a diff nobody reads is a fact nobody learns.
* **Carry known inconsistencies instead of hiding them.** Two constant names for one source, two meanings for one ref prefix — documented with a stated convention beats a migration that breaks refs already cited in changelogs.
* **Evidence beside every claim.** In a changelog too: "checked live before writing anything", "verified by building an instance with three projects derived and a fourth recorded".
* **Reversals are allowed, and get explained.** v1.11.0 reversed v1.10.0's read-only rule and says why in full. A repo that can't reverse itself accumulates rules nobody believes.

## Changing the dashboard spec

1. Change `DASHBOARD_SPEC.md`, and bump its own version and its version-history table.
2. Change the reference build or builds it affects.
3. Run it. Exercise every load path the change touches: live fetch, `EMBEDDED` snapshot, absent array, empty array, and the stale and provisional states.
4. Work through [[Conformance checklist|Conformance-checklist]] against the changed build at 1080px.
5. Add conformance items for anything new that can now drift.
6. Regenerate the sample screenshots.
7. Changelog entry naming what changed and what it supersedes.

New sections are inserted, not appended, when overview has to precede detail — and the spec records each one-time insertion and why it landed where it did, precisely so it isn't read as licence to reorder anything else.

## Regenerating the samples

```bash
cd docs/samples
pip install playwright && playwright install chromium
python3 shoot.py
```

Playwright against the real `references/dashboard-reference.html` in all four schemes. It sanity-checks the DOM before shooting — row count and banner state — so a broken render fails loudly instead of producing four screenshots of nothing.

**Never add a second renderer.** An SVG mockup generator was retired for this: it had its own scheme names, which had drifted from the build's real ones by the time anyone noticed. Screenshot the real thing.

## Changing a skill's behaviour

Behaviour lives in `SKILL.md` and the `references/` files it points at. A change usually touches three places, and leaving one out is how the repo has previously contradicted itself:

* `SKILL.md` — the phase that does the thing
* the reference file that specifies it
* `README.md` — if a described output changed

Then check nothing else still describes the old behaviour. That check is why v1.9.0 exists: three files still mandated a single combined tracker after the spec had moved to one per line.

## Changelog

Every change gets an entry under a version heading, in the existing voice: what changed, what it supersedes, what was verified, and what was found along the way. Sections used here are **Added**, **Changed**, **Fixed**, **Removed**, plus **Reversed** and **Known inconsistency, carried not hidden** where they apply.

Don't write a changelog claim you didn't verify. "Checked before writing this, not assumed" appears in this repo's history because it was true; borrowing the phrasing without doing it is worse than omitting it.

## Contributing to this wiki

A page here should point at the authority rather than restate it, and every screenshot should come from a real reference build rather than a mockup. When the spec moves, the pages that quote it need the same pass — the previous wiki carried a rule that had been reversed a release earlier, which is the failure mode to watch for.

Screenshots are shot in the **Slate** scheme; [[Samples]] is the one page that shows all four.

## Not accepted

* Speculative features for platforms nobody is on
* A parallel renderer, mockup system, or second copy of any authority
* A status advanced without evidence, in a sample or a screenshot
* A dashboard change that removes the freshness stamp, the baseline pair, or the word from a status mark
* Silent resolution of a documented conflict
