# Sample generated skill

This is what one line skill actually looks like the moment the studio emits it — a real `SKILL.md`, not a description of one. It's the running board-game example: a physical-deck **print** line, prefix `bg-`, canon in a Drive folder, `card_data.py` as the single source. For the section-by-section explainer read [[Anatomy of a generated skill|Anatomy-of-a-generated-skill]]; this page shows a filled one rather than re-teaching the skeleton.

```markdown
---
name: bg-print
description: Prepare, verify and package print-ready output for the Board-Game
  studio's physical deck line — cards, rules card, box wrap. Use whenever the owner
  mentions printing, print-ready files, bleed/trim, per-card renders, a print pack,
  proofing, or sending files to the print house. This is the final gate every
  physical deliverable passes before it reaches the printer.
argument-hint: [render | verify | proof | pack | <card-id>]
---

# bg-print — physical deck print production

## Canon (read first, never re-decide)
- Canon root: Drive folder `bg-canon/` (id `1A7f…kQ9`). SESSION_STATE.md and both
  trackers sit at its root.
- Sources of truth: `card_data.py` (every card's content + id) and
  `print-template-v4.svg` (locked layout). Faces render FROM `card_data.py`
  THROUGH the renderer. Never hand-type card text or invent an id.
- This line's tracker: `DESIGN_TRACKER.json` at canon root — the physical line's JSON.
- Memory tiers: SESSION_STATE.md only. No second tier on this line.
- Locked: art style v6, `print-template-v4.svg`, trim 63×88mm, 3mm bleed, the
  54-card count. Design-controlled (logged decision only): card copy in
  `card_data.py`, back-face colourway.
- Open questions Q-07 (CMYK profile the print house wants) and Q-12 (foil on the box
  wrap — yes/no): flag, don't invent.

## Session loop
- Open: read SESSION_STATE.md at canon root → resume the stated next step. No preamble.
- Close / `/consolidate`: write a decision-log entry → update SESSION_STATE.md and
  DESIGN_TRACKER.json (statuses, evidence baseline, issues, suite_version if skills
  changed). Bump `meta.revision` and append a `log` entry on every tracker write.

## Tool constraints
- Drive connector: uploads over ~25MB fail silently — bundle a full deck render as a
  zip and attach in chat, noting the Drive path. If Drive isn't connected, ask the
  owner to reconnect; never proceed from a remembered card list.
- No hard-delete on canon: supersede an old print pack, never delete it.

## Dependencies
- `task-orchestrator` — standing dependency. Route the per-card render/verify pass
  (54 cards, same subtask each) through it rather than looping serially in one
  context. If not installed, note the gap here.
- `pdf` — imposition and the final print-ready PDF. `bg-canon` — every id and locked
  value is read from it, never re-decided here.

## Canon-first workflow
Search canon before generating anything: read `card_data.py` and DESIGN_TRACKER.json
first, summarise what they already say, treat it as authoritative. Six steps — search,
summarise, identify-missing (→ a Q id), plan citing the assets it rests on, break into
DRAFT-sized tasks, produce only after the plan is approved. Check task-orchestrator and
`bg-canon` before acting. Surface any card_data/template conflict; never invent the
resolution.

## Work loop & MCP use
DRAFT → VERIFY → PROOF → REVISE → REGISTER. No one-shot print packs.
- VERIFY (this skill's named checks): card count = 54; every id in the render exists in
  `card_data.py`; trim 63×88mm + 3mm bleed present; 300dpi minimum; no RGB assets in the
  CMYK pack; TYP/UNI/GLD green on the tracker row.
- PROOF: rendered faces reach the owner as a proof before packaging continues.
- MCP-first: Drive connector for every canon read/write; `pdf` for imposition; live web
  fetch for the print house's current spec sheet — never a remembered profile.

## Tunable vs locked
May change: which cards render this pass, imposition order, the delivered pack's file
layout. May only report on: trim, bleed, template v4, art style v6, card count — if a
render breaks one it REPORTS and stops, it does not silently re-fit.

## Working rules
Canon discipline — no card text or id invented, altered or duplicated. Proof gate on
every render before packaging. Surgical fixes — a bad card is re-rendered alone, never
the whole deck. Source-sync invariant — a pack is canon only once it lands in the Drive
folder; verify the version against the rendered files, not the tracker's word for it.
No floating questions — Q-07 and Q-12 keep their ids and interim assumptions until closed.

## Procedures
1. Render pass: `card_data.py` → renderer → per-card PNG at 300dpi. Dispatch the 54
   cards through task-orchestrator.
2. Verify: run the VERIFY checks above; a wrong count or a missing id fails the pass.
3. Proof: present rendered faces to the owner; take numbered feedback.
4. Revise: re-render only the flagged cards.
5. Pack: impose via `pdf` into the print-ready PDF; zip it if over the Drive limit.
6. Register: write the pack version to DESIGN_TRACKER.json, bump `meta.revision`, log the
   decision.

## Uses these installed skills
- `bg-canon` — the id list, locked values and style system. Read, never duplicated.
- `pdf` — imposition and print-ready PDF assembly.
- `task-orchestrator` — the per-card render/verify fan-out.
- `frontend-design` — only when a proof needs a layout tweak flagged back to `bg-canon`.
```

## How to read it

- **Frontmatter** — the description is pushy on purpose: it names the project, the line, and the trigger phrases (*bleed/trim*, *print pack*, *send to the print house*) so it fires as a slash command. See [[Anatomy of a generated skill|Anatomy-of-a-generated-skill]].
- **Canon** — ids and paths are hard-coded (`card_data.py`, `print-template-v4.svg`, the 54-card count) so nothing gets invented, and unknowns are parked as Q-07 / Q-12 rather than guessed. → [[Canon-first workflow|Canon-first-workflow]]
- **Work loop & MCP use** — the VERIFY line lists *this* skill's own checks by name; "looks right" isn't one of them. → [[The work loop|Work-loop-and-tools]]
- **Tunable vs locked** — one glance tells you it may reorder imposition but may only *report* on trim, bleed and card count. That boundary is the difference between a finished skill and one that fails review. → [[Working rules|Working-rules]]
- **Procedures** — the six numbered steps are the work loop made concrete for one line: data source → render → verify → proof → pack → register.
- **Uses these installed skills** — it calls `pdf`, `bg-canon` and `task-orchestrator`; it never reimplements them. → [[The skill roster and its classes|Skill-roster-and-classes]]

The skeleton governing all of this is `references/generated-skill-template.md` in the repo, and [[Anatomy of a generated skill|Anatomy-of-a-generated-skill]] explains each section.
