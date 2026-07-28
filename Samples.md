# Samples

Real screenshots of the reference builds in [`references/`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references), running their real code. Not a separate mockup generator — an earlier SVG-based one was retired because it had drifted to its own scheme names by the time the Feedback section shipped.

Every other screenshot in this wiki is shot in **Slate**. Canon is still the build's default and what RESET returns to — the wiki just reads better in Slate.

## Four schemes, one layout

The same section, same data, same layout. Only the scheme token table changes: `bg` / `panel` / `text` / `muted` / `line` / `accent` and the five mark colours. Text, spacing and component geometry stay fixed.

### Slate — the scheme used throughout this wiki
![Feedback section, Slate scheme](screenshots/feedback-slate.png)

### Canon — the build's default
![Feedback section, Canon scheme](screenshots/feedback-canon.png)

### Dark
![Feedback section, Dark scheme](screenshots/feedback-dark.png)

### Mono
![Feedback section, Mono scheme](screenshots/feedback-mono.png)

Every scheme is verified numerically against WCAG AA. A scheme whose worst pairing falls below the threshold doesn't ship.

## Feedback rows also work for sprint planning

No schema change needed. `timeline` is free text with zero date parsing, so a row holds `"Sprint 14"` exactly as it holds a date. Two things stay deliberately separate: `priority` is priority, not size, and the interest mark is a stakeholder's reaction, not a planner's sprint commitment — often different people making different calls at different times.

Out of scope, named rather than quietly added: capacity, velocity, burndown. That's its own section and its own decision.

## Three archetypes, one shell

| Archetype | Screenshots |
|---|---|
| Single-line tracker | [[Skill builder|Dashboard-Skill-builder]] |
| Pooled review surface | [[Facilitator|Dashboard-Facilitator]] |
| Portfolio and people | [[Resources|Dashboard-Resources]] |

Same file, same CSS, same marks. Different DATA block and a different set of sections present. That's what "swap the data, not the shell" was built for.

## Regenerating these

```bash
python3 docs/samples/shoot.py
```

Playwright against the real `references/dashboard-reference.html`, so there is no second system to keep in sync.
