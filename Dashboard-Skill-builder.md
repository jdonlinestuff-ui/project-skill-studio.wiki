# Skill builder dashboard

The full tracker shell. Rows are the studio's own skills — roster, class, install state, staleness verdict. Point it at a line tracker instead and the rows become that line's modules.

**Copy [`references/dashboard-reference.html`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/dashboard-reference.html)** and point `TRACKER_SOURCE` at your JSON. Building from the spec text instead is slower and less accurate — the reference *is* the recipe.

![Skill builder dashboard, full page](screenshots/skill-builder-full.png)

## The header says what this tracker is for

Three optional fields — function, purpose, objective — so a dashboard states what it tracks, why, and what "done" looks like for that line. Each column hides when empty; the block hides when all three are.

![Function, purpose and objective block](screenshots/skill-builder-header-purpose.png)

## Rows you have to act on carry three fields, not one

A flat note smears three separate questions together: what is this, why does it matter, what has to happen next. So Decisions, Open Issues and Next Actions can be authored as `issue` / `problem` / `needed` instead.

Each line clamps to one row with a per-row `… expand`:

![Issue rows, clamped](screenshots/skill-builder-issues-collapsed.png)

Expanded:

![Issue rows, expanded](screenshots/skill-builder-issues-expanded.png)

Look at the last three rows in those shots. A row without all three fields **stays a flat note** rather than shipping a padded or guessed triple. Authoring the triple is a deliberate act, not something inferred by splitting a sentence in half.

## Staleness is a verdict, not a hunch

A skill is stale when it claims something your canon has since changed — and the note names *which* claim and *which* canon fact contradicts it.

That's the difference between a dashboard people read and one they learn to ignore.

## Sections

Metrics strip · action key · control bar · Portfolio Roster · People & Allocation · Module Grid (six checks: `TYP UNI GLD MUL SEC PII`) · Asset Proof Queue · Platform Gate Status · Decisions Pending · Open Issues · Risk Register · Budget & Cost · Timeline & Milestones · Next Actions · Feedback & Suggestions · Defect & Task Register · Update Log.

An absent array **omits** its section. An empty array renders `— none —`. So you can always tell empty from missing — in the full-page shot above, Portfolio Roster and People & Allocation are present-but-empty, and say so out loud.

[[Samples]] for the colour schemes · [[Actions and CREATE PROMPT|Actions-and-CREATE-PROMPT]] for the controls
