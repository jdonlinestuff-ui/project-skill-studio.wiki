# What the interview asks

So you can have the answers ready. It pulls what it can before asking: this conversation and your project files first, then connected tools (Drive search, repo listing, looking for an existing state file, trackers or canon folder), then past-chat search for conventions from an earlier studio. Only then does it ask — selection prompts, two to four options, about three questions a turn.

Source: [`references/intake.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/intake.md).

## Identity

* Project name, and a short lowercase prefix for skill names (two to four letters)
* Sole owner or a team

## Canon

* Where canon lives: Drive folder, git repo, local folder, or "nowhere yet, create it"
* What the single sources of truth are: data files, style specs, scoring sheets, brand tokens
* Which of those are **locked** (never change silently) and which are **design-controlled** (change by logged decision, with affected rows re-marked and the decision id cited)
* Whether a second memory tier already exists, what each tier owns, and which wins on a version-specific fact
* What version vocabulary each line uses (`v0.20`, `v6`, a date) — that becomes `evidenceBaseline` / `subjectVersion`
* Any values that are documented assumptions rather than confirmed facts — these become the open-questions list

## Lines

* Which delivery lines are **active today**
* Which are aspirational — those go to backlog with decision gates, not into the roster

## Ops

* Tracker: always. One JSON per active line, named for the line.
* Dashboards: confirm the set of three, and say what your **live operation** actually is — a workshop, a session, a production run, a release procedure, or none, in which case the Facilitator surface is dropped rather than invented
* Hosting: asked separately, after the set is built, per surface. Files are the default
* Whether you run a QA loop, a playtest or validation loop, a client engagement lifecycle, a tuning cycle

## Tools

Which connectors the project uses, and what quirks you've already learned. The kind of thing worth capturing: content-size limits that truncate, binaries that have to be delivered as zips rather than uploaded, a connector with no delete, the query shape needed to list a folder, a permission check needed before writing. These get verified per project rather than assumed.

## Cadence

Terse and momentum-driven, or discursive. The default is the studio standard: selection prompts, no preamble, surgical fixes.

## The two answers that save the most rework

**Name only the lines that are real today.** Everything else becomes a skill nobody needed and a tracker nobody updates.

**Say plainly if nothing gets "run".** You get asked what your live operation is precisely so nobody invents one to fill a page.
