# Maintaining a studio

The run is the easy part. This is the rest of it.

## Every session

**Open:** *"what is my next step"*. It reads `SESSION_STATE.md` and resumes the stated next step without preamble.

**Close:** `/consolidate`. Decisions go to the decision log, then the state file and affected tracker get updated, `meta.revision` bumps, and a `log` entry is appended. Every tracker write does those last two.

## Add a skill

Confirm the class, check whether an installed skill already does it, author it against the template, bump the suite version, mark it `reinstall`. Then re-present the file so you can save it.

## Revise a skill

**Keep the name.** Copy to a writable location, edit, repackage, bump the version. A rename orphans every reference to it in the other skills.

## Add a delivery line

A logged decision first, then the line skill. If the class is new, its tracker is the first task — tracking exists before the work it tracks.

## Retire or park

Mark it parked in the tracker with the gating decision cited. **Don't delete the skill file from canon.** A parked skill with a reason is recoverable; a deleted one is a question nobody can answer in six months.

## When canon changes

The decision names what it invalidates. Affected rows are then re-marked deliberately, by someone who looked at them, with the decision id in the evidence note.

There's no automatic staleness cascade. A declared dependency graph that re-marks rows nobody inspected produces confident nonsense.

## Refresh the dashboards

```
update canon · refresh canon backup
```

**Read what comes back first** — duplicate files, stale files, two copies of one tracker — and fix that before generating anything. Then:

> **/project-skill-studio** refresh tracker data
> **/project-skill-studio** generate my project tracker dashboard

Never edit a dashboard to correct a fact. Fix the tracker and re-emit.

## Keep the baseline honest

When a line ships a new version, update `subjectVersion`. That puts every unre-verified `pass` on that line into provisional and tells you exactly where to look.

Re-baselining means **re-deriving marks from real evidence** — never advancing them on the assumption that a newer version probably fixed it.
