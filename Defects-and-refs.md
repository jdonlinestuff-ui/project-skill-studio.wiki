# Defects, issues and refs

## Issue or defect?

* An **issue** is a condition. *"The build was never synced to canon."*
* A **defect** is a numbered, reproducible ticket against a stated version. *"#183 — notes disappear on Crisis, v0.20."*

Both belong on a dashboard. They belong in **different sections** — conflating them is how a register turns into a to-do list nobody trusts.

## The Defect & Task Register

Numbered tickets get a home in the tracker, instead of living in whatever tool the session happened to use and staying invisible to the dashboard.

| Field | Holds |
|---|---|
| `ref` | this programme's id |
| `externalRef` | the id in the system that actually holds the ticket |
| `title` | one line |
| `severity` | rated |
| `mark` | `~ OPEN` / `✓ FIXED` / `■ BLOCKED` / `✕ WONTFIX` / `– N/A` |
| `targetRef` | what it affects |
| `foundIn` / `fixedIn` | versions |
| `note` | evidence |

`foundIn` interlocks with the [[evidence baseline|Trackers-and-canon]]: a defect found in a version **later** than `evidenceBaseline` is proof the baseline has moved. And a `✓ FIXED` row degrades like any other claim of success when baseline and shipping version disagree.

This register and the [[Facilitator dashboard|Dashboard-Facilitator]] shipped together on purpose. **A numbered ticket nobody can see during the session it affects may as well not exist.**

## One prefix registry per programme

`M` · `B` · `R` · `I` · `D` · `AP` · `PG` · `S` · `Q` · `E` · `T` · `F` · `P`

Refs stay unique programme-wide. Two real collisions are documented rather than silently resolved:

* **`P`** is also used for build phases, by projects that numbered phases before a portfolio view existed
* **`E`** covers both registered enhancements and backlog epics

Each gets a stated convention instead of a migration that would break refs already cited in changelogs. A collision found later gets flagged for you to settle, not renumbered underneath you — the reference programme carries one id used for three different things, and the hub says so rather than picking a winner.

## Open questions

Every open question has a **Q id**, an owner-facing flag, and a documented interim assumption. Session close leaves nothing untracked.

An unconfirmed value never becomes a quiet assumption inside a skill.
