# Actions and CREATE PROMPT

What started as a tracker became a review tool. The action trio is why.

## The trio

Three buttons on every actionable row, meaning the same thing on every surface:

| | | |
|---|---|---|
| `!` | **EXPLAIN** | tell me more about this before I decide |
| `✓` | **PROCEED** | implement this item as written |
| `+` | **IMPROVE** | opens a text field — your own direction, feedback, priority, whoever should own it |

One selection per row. Pressing again clears it. An untouched row stays pending; there is no HOLD.

Use it alone to sweep decisions you've been putting off, or in a room with the team to assign, prioritise and comment. On the pooled surfaces there's a fourth control, `…` **EXPAND**, which shows the full issue/problem/needed text instead of the one-line clamp.

## Nothing you tap does anything by itself

This is the part worth internalising:

1. Tapping a button only records your choice **inside the page**.
2. Claude cannot see any of it.
3. **CREATE PROMPT** turns your taps into a plain-language message.
4. You paste that into chat.
5. Claude acts on it, updates the tracker, and re-renders the dashboard.

![A compiled prompt](screenshots/facilitator-create-prompt.png)

The compiled block names the revision you were looking at and the scope you had applied, so a write can be re-based if the source moved on while you were reading. There is no Save and no Export, on purpose — one sync action, and it's a hand-off you can read before you send it.

**Worth doing:** edit the compiled prompt before sending. Add a skill to invoke, ask for parallel work, tell it what to do first.

## The rest of the control bar

| Control | Does |
|---|---|
| **CREATE PROMPT** | compiles your marks — the single sync action |
| **RESET** | clears every mark on the page |
| **REFRESH BUILD** | full clean pipeline across all modules, then re-stamp the baseline |
| **CANON SYNC** | re-pull canon versions and re-verify what each row was built against |
| **↻ REFRESH DATA** | re-read the tracker source and re-stamp — no build run |
| **EXPAND ALL** | pooled surfaces: expands every clamped row at once |
| **SCHEME** | Canon, Slate, Dark, Mono — see [[Samples]] |

## The one clickable status chip

Every status mark on a dashboard is evidence-derived and read-only, with a single stated exception: the interest mark on a Feedback row (`~ UNDECIDED` → `✓ INTERESTED` → `✕ NOT INTERESTED`). A person sets it once. There's no tally, because a running count invites gaming and implies a rigour the page can't back — it never verifies who touched it. It stays a separate control from the trio so the trio's meaning is never overloaded.

## Prepare before you generate

In your project chat, before asking for a dashboard:

> update canon · refresh canon backup

Then review what comes back — duplicate files, stale files — and fix that first. A dashboard built over a canon you haven't looked at renders confidently wrong.

> **/project-skill-studio** generate my project tracker dashboard
> **/project-skill-studio** refresh tracker data
