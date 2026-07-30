# Using the main functions

Everything you do with a studio is one of a handful of actions.

## Run a studio
> **/project-skill-studio** Run project skill studio on my [project] — [one line].

Claude interviews the project, scaffolds the canon root (state file, trackers, decision log), proposes a **roster** for you to approve, authors and packages the skills, then builds the dashboards. You approve twice — the roster, and the hosting question — and save the `.skill` files it hands you.

## Resume a session
> what is my next step

Claude reads `SESSION_STATE.md` and picks up the next step with no preamble — so a new session, or a different Claude, continues the work instead of relearning the project.

## Add or revise a skill
> add a skill for [x]

Claude confirms the class, checks whether an installed skill already covers it, authors it against the studio template, bumps the **suite version**, and marks the changed skills `reinstall` so you know exactly what to re-save. When revising, the skill **keeps its name** — a rename would orphan every reference to it from the other skills.

## Refresh or rebuild a dashboard
> /project-skill-studio refresh tracker data
>
> /project-skill-studio generate my project tracker dashboard

A dashboard is a **view over a tracker, never a copy**. If a number is wrong, fix the tracker and regenerate — never edit the page to correct a fact. And marks you make *inside* a dashboard don't reach Claude until you press **CREATE PROMPT** and paste the result into chat; that paste is the one sync path back.

## Close out
> /consolidate

Decisions are written to the decision-log folder, `SESSION_STATE.md` and the tracker are updated, and the suite version is bumped if any skill changed. Nothing that matters is left only in the chat.
