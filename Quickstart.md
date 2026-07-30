# Quick start

Six steps from nothing to a working studio.

## 1. Install
Install this skill, plus Anthropic's **skill-creator** (it packages the `.skill` files) and **task-orchestrator**. In Claude Code, drop them in `~/.claude/skills/`; in Claude.ai, upload the `.skill` files under Settings → Capabilities → Skills.

## 2. Start a run
> **/project-skill-studio** Run project skill studio on my [project] — [one-line description].

Or just say *"skill up this project"* and describe it.

## 3. Answer the interview
Short selection prompts, not an essay: what the project is, where its **canon** (sources of truth) lives, which delivery lines are real **today**, and what needs tracking. → [[Using the main functions|Main-functions]]

## 4. Approve the roster
Claude proposes a table — skill name, class, scope, build order — before writing anything. Cut what you don't want right here; it's cheaper than cutting it later.

## 5. Take delivery
You get `.skill` files (tap **Save** on each — Claude can't install them into your account for you), plus `SESSION_STATE.md`, one tracker per line, a decision log, and three dashboards.

## 6. Answer the hosting question
Per dashboard: hosted as a live page, or handed to you as a file. Files are the default, and your answer is logged so nobody asks again.

## Then, in any later session
- **Resume:** *"what is my next step"*
- **Close out cleanly:** `/consolidate`
