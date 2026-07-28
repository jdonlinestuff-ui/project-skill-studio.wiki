# Quickstart

One screen. Everything else in this wiki is detail on these six lines.

## 1. Install it

Upload `project-skill-studio.skill` in Claude.ai (Settings → Capabilities → Skills), or copy the folder into `~/.claude/skills/` for Claude Code. Also install Anthropic's **skill-creator** — this skill uses it to author and package. Full detail: [[Install]].

## 2. Start a run

> **/project-skill-studio** Run project skill studio on my [project name] — [one-line description].

Or: *"Skill up this project"*, then describe it.

## 3. Answer the interview

Short selection prompts, not an essay. It wants: what the project is, which delivery lines are real *today*, where canon lives, what your live operation is (if any), and what needs tracking.

## 4. Approve the roster

You get a table — skill name, class, scope, build order — before anything is written. Adjust it there.

## 5. Take delivery

`.skill` files with Save buttons, plus `SESSION_STATE.md`, one tracker JSON per line, a decision log, and three dashboards ([[The dashboard set|The-dashboard-set]]).

## 6. Answer the hosting question

Per dashboard: hosted as a live artifact, or handed to you as a file. Files are the default and your answer gets logged as a decision. See [[Hosting and privacy|Hosting-and-privacy]].

---

## Later, in any session

| You want | You say |
|---|---|
| Resume where you stopped | *"what is my next step"* — it reads `SESSION_STATE.md` |
| Refresh a dashboard | **/project-skill-studio** refresh tracker data |
| Rebuild a dashboard | **/project-skill-studio** generate my project tracker dashboard |
| Close out a session | `/consolidate` — decisions logged, tracker and state file updated |
| Add a skill | *"add a skill for [x]"* — class confirmed, suite version bumped, changed skills marked `reinstall` |

Marks you make **inside** a dashboard are invisible to Claude until you press **CREATE PROMPT** and paste the result into chat. That's the whole sync contract: [[Actions and CREATE PROMPT|Actions-and-CREATE-PROMPT]].
