# Quickstart

Six lines. Everything else in this wiki is detail on them, and [[How it works|How-it-works]] is the same thing in pictures.

## 1. Install it

Upload `project-skill-studio.skill` in Claude.ai, or drop the folder in `~/.claude/skills/` for Claude Code. Install Anthropic's **skill-creator** alongside it. → [[Install]]

## 2. Start a run

> **/project-skill-studio** Run project skill studio on my [project name] — [one-line description].

Or just say *"skill up this project"* and describe it.

## 3. Answer the interview

Short selection prompts, not an essay. What the project is, which delivery lines are real **today**, where canon lives, what your live operation is, and what needs tracking. → [[What the interview asks|Intake-questions]]

## 4. Approve the roster

A table — skill name, class, scope, build order — before anything gets written. Cut what you don't want right here; it's cheaper than cutting it later.

## 5. Take delivery

`.skill` files with Save buttons, plus `SESSION_STATE.md`, one tracker JSON per line, a decision log, and three dashboards. → [[The dashboard set|The-dashboard-set]]

## 6. Answer the hosting question

Per dashboard: hosted, or handed to you as a file. Files are the default, your answer gets logged, and nobody asks again. → [[Hosting and privacy|Hosting-and-privacy]]

---

## Then, in any session

| You want | You say |
|---|---|
| Pick up where you stopped | *"what is my next step"* — it reads `SESSION_STATE.md` |
| Refresh a dashboard's data | **/project-skill-studio** refresh tracker data |
| Rebuild a dashboard | **/project-skill-studio** generate my project tracker dashboard |
| Close out cleanly | `/consolidate` — decisions logged, tracker and state file updated |
| Add a skill | *"add a skill for [x]"* — class confirmed, suite version bumped, changed skills marked `reinstall` |

## The one thing to internalise

Marks you make **inside** a dashboard are invisible to Claude until you press **CREATE PROMPT** and paste the result into chat. That's the whole sync contract, and it's deliberate. → [[Actions and CREATE PROMPT|Actions-and-CREATE-PROMPT]]
