# Project-Skill-Studio

Turn any project into a repeatable **Skills Studio** and turn itself into your project **Management Studio**.

## Why 
You spend time telling Claude exactly what to do, tweak, adjust, modify untill it is just right for you... Then you open a new project and repeat yourself.  That is how myu side **Project --> Skill ==> Management** came into existance. 

I asked why not convert all that into a small suite of project-specific skills plus a tracking discipline, so every project me or my team build is repeatable, canon-compliant, and resumable across sessions and across different Claude instances.

## How
Every project builds up its own working knowledge: where the real files live, what must never change silently, what "done" means for each part. Normally that lives in one person's head or a chat transcript and is gone by the next session — so each time, Claude relearns the project from scratch.

Project Skill Studio captures that knowledge **once**, as installed skills and trackers, so Claude picks your project up the same way every time. One run interviews the project, designs the skills it actually needs, writes and packages them, and installs the tracking — a state file, per-line trackers, a decision log, and three dashboards — that keeps everything honest over time.

## The manual

- **[[Quick start|Quickstart]]** — from zero to a working studio in a few steps.
- **[[Using the main functions|Main-functions]]** — run a studio, resume, add a skill, refresh a dashboard, close out.
- **[[Skills & dashboards|Skills]]** — what a studio is made of, and what each part is for.
- **[[Manage your project studio|Your-project-studio]]** - convert itself into an simple project managment tool

## What one run leaves you with

- A **skill suite** — one canon skill, one build skill per active delivery line, plus studio-ops skills — as installable `.skill` files.
- **Memory that survives** — `SESSION_STATE.md`, one tracker per line, and a decision log, so sessions resume instead of restarting.
- **Three dashboards** — one for building, one for running a live session, one for orienting someone new — all reading the same trackers.

Requires Anthropic's **skill-creator** (authors and packages the skills) and **task-orchestrator** (a standing dependency of every generated skill).
