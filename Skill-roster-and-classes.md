# The skill roster and its classes

Every studio has four parts: canon, the roster, the trackers, the working rules. This page is the roster.

## Three classes

**Canon skill — exactly one.** The locked content and identity skill everything else depends on: data sources, style system, naming, specs, and the never-invent rules. Built first, and referenced by name by every other skill. Its content is mostly the canon block itself, the style system and spec tables. It has no procedures beyond verification.

**Line skills — one per *active* delivery line.** The build and production skill for a real workstream: print production, a Teams app, a marketing line. Each carries procedures, a phase plan, and its own line's tracker section. A line skill for a platform that isn't in scope yet is scope drift; that goes in the tracker backlog behind a decision gate.

**Studio-ops skills — the cross-cutting operations you actually run.** Tracker (always), QA and review, playtesting and validation, client engagement, tuning. Cross-line procedure rather than a delivery pipeline.

**Orchestrator — only when a class grows large enough to need routing.** A routing table: which class member handles what, and in what build order. Nothing else.

## Build order is not negotiable

1. **Canon skill first.** Everything references it, so it exists before anything can reference it.
2. **Tracker skill second** — or as the first task of any new class. Tracking exists before the work it tracks.
3. Then the line skills, then the ops skills.

## Reuse before writing

Installed plugin and public skills get checked first — the engineering and design sets, docx/pptx/xlsx/pdf, frontend-design. A generated skill *calls* those; it doesn't reimplement them. New skills get written only for genuine gaps, and each names which installed skills it orchestrates.

## Naming

A short lowercase prefix per project, two to four letters, followed by the domain: `bg-canon`, `bg-print`, `bg-teams-app`, `bg-tracker`. The prefix comes out of intake and never changes afterwards.

## Versioning the suite

One `suite_version` for the whole studio, recorded once in the programme tracker — not one per line. Any skill change bumps it and marks the changed skills `reinstall` so you know what to re-save.

Keep each generated `SKILL.md` under about 500 lines. Bulk detail belongs in that skill's own `references/` folder.

See also: [[Anatomy of a generated skill|Anatomy-of-a-generated-skill]] · [[Maintaining a studio|Maintaining-a-studio]]
