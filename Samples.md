# Samples

Real screenshots of the reference builds in [`references/`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references), running their real code.

There's no separate mockup generator, and there won't be. An SVG-based one was retired for exactly the reason you'd expect: by the time the Feedback section shipped, it had drifted to its own scheme names.

**Dashboard** screenshots in this wiki are shot in **Slate** unless the caption names another scheme. Canon is still the shipped default and what RESET returns to — the wiki just reads better in Slate.

The hero and the four workflow diagrams are a different thing: **authored illustrations**, drawn by hand in a separate marketing palette, not captures of any build. They say so here rather than being passed off as product shots — their source is [`wiki/diagram-source/diagrams.html`](diagram-source/diagrams.html) and `shoot.py` does not touch them.

## Five schemes, one layout

Same section, same data, same layout. Only the token table changes — `bg` / `panel` / `text` / `muted` / `line` / `accent` and the five mark colours. Text, spacing and geometry never move.

### Slate — the scheme used throughout this wiki
![Feedback section, Slate scheme](screenshots/feedback-slate.png)

### Navy
![Feedback section, Navy scheme](screenshots/feedback-navy.png)

### Canon — the build's default
![Feedback section, Canon scheme](screenshots/feedback-canon.png)

### Dark
![Feedback section, Dark scheme](screenshots/feedback-dark.png)

### Mono
![Feedback section, Mono scheme](screenshots/feedback-mono.png)

Every scheme is verified numerically against WCAG AA, and one whose worst pairing misses the floor doesn't ship. Navy went in that way — measured at 4.66:1 before it was allowed in.

## Feedback rows double as sprint planning

No schema change needed. `timeline` is free text with zero date parsing, so a row holds `"Sprint 14"` exactly as happily as a date.

Two things stay deliberately apart: `priority` is priority, not size. And the interest mark is a stakeholder's reaction, not a planner's commitment — often different people, making different calls, at different times.

Out of scope and named rather than quietly bolted on: capacity, velocity, burndown. That's its own section and its own decision.

## Three archetypes, one shell

| Archetype | Screenshots |
|---|---|
| Single-line tracker | [[Skill builder|Dashboard-Skill-builder]] |
| Pooled review surface | [[Facilitator|Dashboard-Facilitator]] |
| Portfolio and people | [[Resources|Dashboard-Resources]] |

Same file, same CSS, same marks. Different DATA block, different sections present. That's what "swap the data, not the shell" buys you.

## Regenerating these

**Dashboard screenshots:**

```bash
python3 docs/samples/shoot.py
```

Playwright against the real `references/dashboard-reference.html`, so there is no second system to keep in sync.

**The authored diagrams** (hero, workflow-*): open `wiki/diagram-source/diagrams.html`, edit, and re-capture its five elements — `#hero`, `#d1`, `#d2`, `#d3`, `#d4` — at 2x. Never hand-edit those PNGs; a wording change with no source is how a diagram starts contradicting the page it sits on.
