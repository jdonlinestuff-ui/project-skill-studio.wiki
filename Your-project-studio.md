# Your project studio

Once a studio is running, the three dashboards stop being reports you *read* and become the place you *run the project from*. You track status, discuss what's open, decide, assign the work, and deliver every update back to canon — and it all leaves the dashboard as **one prompt**.

![Facilitator hub](screenshots/facilitator.png)

## Track — always current, never guessed

Every dashboard is a **view over your trackers**, recomputed each time it opens. Totals, counts and percentages are derived at render, and every status carries the evidence it came from — or it reads *pending*. Nothing is a number someone typed in and forgot to update, so what you're looking at is the real state of the project, not a stale snapshot.

- **Skill builder** — where each line's modules actually stand, check by check.
- **Facilitator** — decisions, issues and next actions pooled from every tracker, for when you're mid-session.
- **Resources** — who's carrying what, across every line.

## Discuss & decide — right on the row

Every actionable row carries the same three controls:

| | | |
|---|---|---|
| `!` | **EXPLAIN** | ask Claude to walk through it before you commit |
| `✓` | **PROCEED** | do it as written |
| `+` | **IMPROVE** | open a field and add your own direction — a decision, an owner, a priority, a correction |

Mark a decision as called, hand an action to a person, flag an issue, or type a fresh instruction — straight onto the row it belongs to. Rows you have to act on are stated as **ISSUE · PROBLEM · ASK**, so what's wrong, why it matters, and what's needed never blur together.

## Deliver — the whole update in a single prompt

Here's the part that makes it a project-management tool rather than a status page. Nothing you mark writes to canon by itself. When you've been through the board, you press **CREATE PROMPT** once, and every mark you made — decisions called, actions assigned, statuses changed, feedback added — compiles into **one plain-language prompt**. You paste it into chat, and Claude applies the whole batch to canon in a single pass: it updates the trackers, writes the decision-log entries, bumps versions, and re-issues the dashboards. Then you refresh, and the board reflects it.

> One board, one prompt. No separate tracker tool, no copy-pasting statuses, no "I'll update it later."

## The loop

```
open the board  →  mark rows (decide · assign · flag · direct)  →  CREATE PROMPT
      ↑                                                                  │
      └──────────────  refresh: the board shows the new state  ←  paste into chat
                                                                   (Claude writes it all to canon)
```

That's the whole management cadence: open, mark, compile, paste, refresh. The dashboard is where you think; the prompt is how it lands.

## It's the same board, your way

The surfaces adapt to how you work — five colour schemes, switchable in place (Navy is the default), all print-safe and contrast-checked. → [[Skills & dashboards|Skills]]

![The five colour schemes](screenshots/facilitator-schemes.png)
