# Skills & dashboards

## The skills a studio is made of

A studio is a small roster, built in a fixed order. Every generated skill carries the same spine: the canon rules and their never-invent discipline, a session loop that resumes from the state file, your project's tool quirks, and a work loop that never ships unverified work.

| Skill | How many | Core purpose |
|---|---|---|
| **Canon skill** | exactly one | The locked identity and sources of truth — data files, style specs, naming, never-invent rules. Built **first**; every other skill references it by name. |
| **Line skill** | one per active delivery line | The build/production skill for a real workstream (a print line, an app, a marketing line…) — its procedures, phase plan, and tracker section. |
| **Tracker skill** | one (studio-ops) | Maintains the trackers the dashboards read. Built **second** — tracking exists before the work it tracks. |
| **Other studio-ops skills** | as needed | Cross-cutting operations you actually run: QA / review, playtesting / validation, client engagement, tuning. |
| **Orchestrator** | only when a class grows large | A routing table for a class too big to read directly — which member handles what, and in what order. |

Two standing dependencies sit **alongside** the roster, not inside it: **skill-creator** (authors and packages the `.skill` files) and **task-orchestrator** (decomposes bundled or repeated work).

## The three dashboards

All three are views over the same trackers — nothing is typed twice, and none is a second source of truth.

| Dashboard | Open it when… | Rows are |
|---|---|---|
| **Skill builder** | you're building and want to know what's actually evidenced | your skills, or one line's modules |
| **Facilitator** | you're mid-session and need what's next and what's broken | decisions, issues and actions pooled from every tracker |
| **Resources** | someone joins, or you come back after a break | programmes and people |

Every status carries the evidence it came from, or it reads **pending** — no note, no claim. That discipline is the whole point: a dashboard you can still trust six sessions later.

## What they look like

*(Sample data — a fictional "Acme Notes" project.)*

**Skill builder** — the single-line tracker: build state, six per-module checks, and the evidence behind each mark.

![Skill builder dashboard](screenshots/skill-builder.png)

**Facilitator** — decisions, issues and next actions pooled across every tracker, each stated as ISSUE · PROBLEM · ASK.

![Facilitator hub](screenshots/facilitator.png)

**Resources** — who's allocated to which line, and how many open tasks each carries, summed live from the trackers.

![Resources dashboard](screenshots/resources.png)

Running the board *is* your project management — see [[Your project studio|Your-project-studio]].
