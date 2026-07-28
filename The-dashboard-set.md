# The dashboard set

**One tracker. Three ways to read it.** The person mid-workshop and the person working out where to start need different pages. They should not need different data.

A standard run ends with three. All read the same tracker files, nothing is typed twice, and none of them is a second source of truth.

| Surface | Rows are | Open it when |
|---|---|---|
| **[[Skill builder|Dashboard-Skill-builder]]** | your skills, or one line's modules | you're building and want to know what's actually evidenced |
| **[[Facilitator|Dashboard-Facilitator]]** | decisions, issues and actions pooled from every tracker | you're mid-session and need what's next and what's broken |
| **[[Resources|Dashboard-Resources]]** | programmes and people | someone joins, or you come back after three weeks |

## All three are interactive

Every surface carries the action trio, **CREATE PROMPT**, and the scheme switcher. The two pooled surfaces add what the single-line shell doesn't have: a click-to-scope index, plus dropdown filters that compose with free-text search.

> This reverses v1.10.0, which made Facilitator and Resources read-only. Building them for real showed the opposite — marking rows pooled from every line and compiling them into one hand-off is exactly what a review meeting is for. Full note in [[What's new|Whats-new]].

## Six rules, and none of them are decoration

**Marks are glyph + word + tint.** `✓ PASS`, `~ PEND`, `✕ FAIL`, `■ BLOCK`, `– N/A`. Never colour alone, so they survive greyscale and colour-blind reading.

**Two axes, never conflated.** Build state (`INTEGRATED / TESTED / BUILDING / PROTOTYPE`) is separate from the six per-module checks. A row can read TESTED while its checks still say PEND — that's the whole reason for splitting them.

**Evidence beside every claim.** No bare status. Absent evidence, an item is pending. Not pass.

**Derived, never stored.** Counts, totals and percentages compute at render. A person's task total is summed from their rows, never kept as a number somebody has to remember to update.

**Freshness is visible.** The stamp shows both fetch time and the tracker's own `generatedAt`. Over 7 days adds `~ STALE`; over 30 escalates to a banner. A snapshot says `SNAPSHOT` in words.

**An evidence baseline, so freshness can't lie.** `meta.evidenceBaseline` records the version the marks came from; `meta.subjectVersion` the version now shipping. When they differ, every `pass` degrades to pending with a `*` and a `~ PROVISIONAL` banner says why. A tracker rewritten this morning about a three-version-old build is fresh by date and wrong in fact.

**Print is a real output.** Controls hidden, legible in greyscale.

> Drop these and you have a poster.

## No live operation? Say so.

Plenty of projects don't have one. If nothing about yours gets *run* — no workshop, no session, no release procedure — the Facilitator surface gets dropped. You're asked what your live operation is precisely so nobody invents one to fill a page.
