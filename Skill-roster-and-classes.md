# The skill roster and its classes

A studio has four parts: canon, the roster, the trackers, the working rules. This page is the roster.

## Three classes

**Canon skill — exactly one.** The locked content and identity skill everything else depends on: data sources, style system, naming, specs, never-invent rules. Built first, referenced by name by every other skill. Mostly it *is* the canon block, the style system and the spec tables — it has no procedures beyond verification.

**Line skills — one per *active* delivery line.** The build and production skill for a real workstream: print production, a Teams app, a marketing line. Procedures, a phase plan, its own tracker section.

A line skill for a platform that isn't in scope yet is scope drift. That goes in the tracker backlog behind a decision gate.

**Studio-ops skills — the cross-cutting things you actually run.** Tracker (always), QA and review, playtesting and validation, client engagement, tuning. Cross-line procedure, not a delivery pipeline.

**Orchestrator — only when a class outgrows being read directly.** A routing table: which member handles what, in what order. Nothing else.

## Build order isn't negotiable

1. **Canon skill first.** Everything references it, so it exists before anything can reference it.
2. **Tracker skill second** — or as the first task of any new class. Tracking exists before the work it tracks.
3. Then line skills, then ops skills.

## Reuse before writing

Installed plugin and public skills get checked first — the engineering and design sets, docx/pptx/xlsx/pdf, frontend-design. A generated skill **calls** those; it doesn't reimplement them. New skills get written for genuine gaps only, and each names which installed skills it orchestrates.

## Naming

A short lowercase prefix per project, two to four letters, then the domain: `bg-canon`, `bg-print`, `bg-teams-app`, `bg-tracker`. The prefix comes out of intake and never changes.

## Versioning

**One `suite_version` for the whole studio**, recorded once in the programme tracker. Not one per line. Any skill change bumps it and marks the changed skills `reinstall`, so you know exactly what to re-save.

Keep each generated `SKILL.md` under about 500 lines. Bulk detail belongs in that skill's own `references/` folder.

→ [[Anatomy of a generated skill|Anatomy-of-a-generated-skill]] · [[Maintaining a studio|Maintaining-a-studio]]
