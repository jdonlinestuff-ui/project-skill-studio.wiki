# Run a studio

What actually happens, in order, and what it needs from you at each step.

## Start it

> **/project-skill-studio** Run project skill studio on my [project name] — [one-line description].

If you already have a studio pattern from another project, say so. It will search for those conventions and carry them over explicitly, listing what it inherited, instead of starting from scratch.

## Phase 0 — Intake

It pulls what it can from the conversation, your project files, connected tools and past sessions first, then asks only for what it couldn't find. The profile it needs:

| Field | Example |
|---|---|
| Project name + skill prefix | "Cyber Risk Assessment" → `cra-` |
| Canon root + IDs | Drive folder ID, repo URL, or local path |
| Single sources of truth | the one data file all content flows from; a locked style spec |
| Locked vs design-controlled | what may never change silently, vs what changes by logged decision |
| Active delivery lines | only lines that are real **today** |
| Studio-ops needed | tracker (always), QA, playtest, client engagement, tuning |
| Your live operation | the thing that gets *run* — a workshop, a session, a release procedure |
| Tool constraints | connector quirks found on this project (upload limits, no-delete, permissions) |
| Open questions | anything unconfirmed — these get flagged in the skills, never invented |

Two answers that save you the most rework: name only the delivery lines that exist now, and say plainly if nothing about your project gets "run" — the Facilitator dashboard is then dropped rather than invented.

## Phase 1 — Scaffold canon

At your canon root: `SESSION_STATE.md`, one tracker JSON per active line, a decision-log folder. An existing tracker is adopted, never duplicated. Two copies of the same tracker name is an issue raised back to you, not a choice made quietly. See [[Trackers and canon|Trackers-and-canon]].

## Phase 2 — The roster

You get a table (skill name, class, scope, build order) and you confirm it before anything is authored.

* **Canon skill** — exactly one, built first, referenced by name by every other skill.
* **Tracker skill** — built second. Tracking exists before the work it tracks.
* **Line skills** — one per active line. A speculative platform goes in the tracker backlog behind a decision gate, not in the roster.
* **Studio-ops skills** — QA, validation, client engagement, whatever your project actually runs.
* A large class gets an **orchestrator** that routes to its members.

Reuse comes before writing: installed plugin and public skills get checked first, and generated skills call them rather than duplicating them.

## Phase 3 — Author

Every generated skill embeds the same spine: the canon block and its never-invent rule, a session loop (open by reading `SESSION_STATE.md`, close by logging decisions), your project's tool quirks phrased defensively, the working-rule set, decision gates on anything you control, and the canon-first sequence for any generation request.

Each also carries the work loop `DRAFT → VERIFY → PROOF → REVISE → REGISTER`, the MCP-first rule (use connected tools, don't hand-roll or work from memory), and an explicit tunable-vs-locked boundary. A skill missing any of the five checklist points fails creation review and the tracker raises it.

## Phase 4 — The three dashboards

Built in order: Skill builder, then Facilitator, then Resources. The surface tracking the studio's own growth exists before the ones describing the work. Then you're asked, per surface, about hosting.

[[The dashboard set|The-dashboard-set]] · [[Hosting and privacy|Hosting-and-privacy]]

## Phase 5 — Package and deliver

`.skill` files with Save buttons, one `suite_version` for the whole studio recorded in the programme tracker, skill source synced to canon if you store there, and a decision-log entry recording the roster, versions and open questions.

## A worked run, condensed

1. *"Run project skill studio on my board-game studio — physical deck plus a Teams companion app."*
2. Interview: canon lives in a Drive folder; `card_data.py` is the single source for card content; two active lines (print, Teams app); the live operation is a facilitated workshop.
3. Roster proposed: `bg-canon`, `bg-tracker`, `bg-print`, `bg-teams-app`, `bg-workshop`, `bg-qa`. You cut one, approve the rest.
4. Scaffolding written: `SESSION_STATE.md`, `DESIGN_TRACKER.json`, `ONLINE_DEV_TRACKER.json`, decision log.
5. Six `.skill` files presented. You tap Save on each.
6. Three dashboards built. You take Resources hosted, keep the other two as files. Logged as a decision.
7. Next session opens with *"what is my next step"* and picks up from the state file.
