# What the interview asks

Have these answers ready and the run takes minutes.

It reads before it asks — this conversation, your project files, then connected tools (Drive search, repo listing, looking for an existing state file or tracker), then past sessions for conventions from an earlier studio. Only then does it ask, in short selection prompts, about three questions at a time.

Source: [`references/intake.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/intake.md).

## Identity

* Project name, and a short lowercase prefix for skill names — two to four letters, and it never changes afterwards
* Sole owner, or a team

## Canon

* **Where canon lives:** a Drive folder, a git repo, a local folder, or "nowhere yet, create it"
* **What the single sources of truth are:** data files, style specs, scoring sheets, brand tokens
* **Which are locked** (never change silently) and which are **design-controlled** (change by logged decision, with affected rows re-marked and the decision id cited)
* Whether a second memory tier already exists, what each tier owns, and which wins on a version-specific fact
* What version vocabulary each line uses — `v0.20`, `v6`, a date. That becomes `evidenceBaseline` / `subjectVersion`
* **Which values are assumptions rather than confirmed facts.** These become the open-questions list instead of quietly hardening into canon

## Lines

* Which delivery lines are **active today**
* Which are aspirational — those go to the backlog with decision gates, not into the roster

## Ops

* **Tracker:** always. One JSON per active line, named for the line
* **Dashboards:** confirm the set of three — and say what your **live operation** actually is. A workshop, a session, a production run, a release procedure. Or none, in which case the Facilitator surface gets dropped rather than invented
* **Hosting:** asked separately, after the set is built, per surface. Files are the default
* Whether you run a QA loop, a playtest or validation loop, a client engagement lifecycle, a tuning cycle

## Tools

Which connectors the project uses, and what quirks you've already learned the hard way. The useful kind: a content-size limit that truncates, binaries that have to go as zips, a connector with no delete, the exact query shape needed to list a folder, a permission check needed before writing.

These get captured per project rather than assumed, because they're the things that silently corrupt output.

## Cadence

Terse and momentum-driven, or discursive. Default is the studio standard: selection prompts, no preamble, surgical fixes.

---

## The two answers that decide how well this goes

**Name only the lines that are real today.** Everything else becomes a skill nobody needed and a tracker nobody updates.

**Say plainly if nothing gets "run".** You get asked what your live operation is precisely so that nobody invents one to justify a page.
