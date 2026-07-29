# Run a studio

What actually happens, in order, and what it needs from you at each step.

## Kick it off

> **/project-skill-studio** Run project skill studio on my [project name] — [one-line description].

Already have a studio pattern from another project? Say so up front. It'll go looking for those conventions and carry them over explicitly, listing what it inherited, instead of reinventing them.

## Phase 0 — Intake

It reads before it asks: the conversation, your project files, connected tools, past sessions. Then it asks for what's left.

| It needs | Example |
|---|---|
| Project name + skill prefix | "Cyber Risk Assessment" → `cra-` |
| Canon root + ids | a Drive folder id, a repo URL, a local path |
| Single sources of truth | the one data file all content flows from; a locked style spec |
| Locked vs design-controlled | what may never change silently, vs what changes by logged decision |
| Active delivery lines | lines that are real **today** |
| Studio-ops needed | tracker (always), QA, playtest, client engagement, tuning |
| Your live operation | the thing that gets *run* — a workshop, a session, a release procedure |
| Tool constraints | connector quirks you've already hit on this project |
| Open questions | anything unconfirmed — flagged in the skills, never invented |

**Two answers save you the most rework.** Name only the lines that exist now. And say plainly if nothing about your project gets "run" — the Facilitator surface is then dropped rather than invented to fill a page.

→ [[What the interview asks|Intake-questions]]

## Phase 1 — Scaffold canon

`SESSION_STATE.md`, one tracker JSON per active line, a decision-log folder — all at your canon root.

An existing tracker gets **adopted, not duplicated**. Two copies of the same tracker name is an issue raised back to you, not a choice made quietly on your behalf. → [[Trackers and canon|Trackers-and-canon]]

## Phase 2 — The roster

A table you approve before a line is authored.

* **Canon skill** — exactly one, built first, referenced by name by everything else
* **Tracker skill** — second. Tracking exists before the work it tracks
* **Line skills** — one per active line. A speculative platform goes to the backlog behind a decision gate, not into the roster
* **Studio-ops skills** — QA, validation, client engagement, whatever you actually run
* An **orchestrator** if a class grows big enough to need routing

Reuse comes before writing: installed plugin and public skills get checked first, and generated skills call them rather than duplicating them. → [[Skill roster and classes|Skill-roster-and-classes]]

## Phase 3 — Author

Every skill gets the same spine — canon block and its never-invent rule, a session loop, your project's tool quirks phrased defensively, the working rules, decision gates on anything you control, and the canon-first sequence for generation requests.

Plus the work loop `DRAFT → VERIFY → PROOF → REVISE → REGISTER` ([[what each stage means|Work-loop-and-tools]]), the MCP-first rule, and an explicit line between what it may change and what it may only report on.

A skill missing any of the five checklist points **fails creation review** and the tracker raises it. → [[Anatomy of a generated skill|Anatomy-of-a-generated-skill]]

## Phase 4 — The dashboards

Built in order: Skill builder, then Facilitator, then Resources. The surface tracking the studio's own growth exists before the ones describing the work.

Then the hosting question, one surface at a time. → [[The dashboard set|The-dashboard-set]] · [[Hosting and privacy|Hosting-and-privacy]]

## Phase 5 — Package and deliver

`.skill` files with Save buttons. One `suite_version` for the whole studio, recorded once in the programme tracker. Skill source synced to canon if you store there. A decision-log entry naming the roster, the versions and every open question.

---

## A real run, condensed

1. *"Run project skill studio on my board-game studio — physical deck plus a Teams companion app."*
2. **Interview:** canon lives in a Drive folder; `card_data.py` is the single source for card content; two active lines (print, Teams app); the live operation is a facilitated workshop.
3. **Roster proposed:** `bg-canon`, `bg-tracker`, `bg-print`, `bg-teams-app`, `bg-workshop`, `bg-qa`. You cut one, approve the rest.
4. **Scaffolding written:** `SESSION_STATE.md`, `DESIGN_TRACKER.json`, `ONLINE_DEV_TRACKER.json`, decision log.
5. **Six `.skill` files presented.** You tap Save on each.
6. **Three dashboards built.** You take Resources hosted, keep the other two as files. Logged as a decision.
7. **Next session** opens with *"what is my next step"* and picks up from the state file.
