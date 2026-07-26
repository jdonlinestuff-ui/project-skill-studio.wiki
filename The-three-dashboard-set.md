# You now get three dashboards, not one

**One tracker. Three ways to read it — because the person running your workshop and the
person trying to work out where to start are not looking for the same thing.**

When you run:

> "**/project-skill-studio** Run project skill studio on my [project name] — [one-line description]"

...the standard build now ends with **three** dashboards instead of one.

They all read the **same** tracker files. Nothing is typed twice, and none of them is a
second source of truth — if a number is wrong, you fix the tracker and re-generate, you
never edit the dashboard.

---

## 1. Skill builder — the one you already know

This is the existing tracker dashboard, unchanged. Your skills are the rows: what exists,
what class it is, whether it's installed, and whether it's gone stale.

It's the one with the **Actions** buttons and **CREATE PROMPT** — see
[[The Tracker Dashboard is so MUCH more]] for how those work.

**Stale is a real verdict here, not a guess.** A skill is marked stale when it claims
something your canon has since changed, and the note tells you *which* claim and *which*
canon fact contradicts it. That's the difference between a dashboard that nags and one
that's worth reading.

---

## 2. Facilitator — for when you're actually running the thing

You're mid-workshop. Mid-session. Mid-production-run. You don't want a tracker, you want
the answer to "what happens next" and "what's broken today".

That's this page:

* **The running order** — your rounds, phases, stages, whatever your live run actually is
* **The rules people ask about mid-session** — scoring, thresholds, win/loss
* **The exceptions you can trigger**, and what each one does
* **What you're allowed to do** as the person running it
* **Today's known bugs** — pulled live from your bug list, filtered to the version you're
  actually running, each one with its ticket number

That last one is the point. A bug logged three days ago that the facilitator can't see
during the session it ruins may as well never have been logged. Now it's on the page, with
its number, so you can say "that's #183, known, carry on" instead of improvising.

**It always tells you how old it is.** Version, date, and the words *Not live-synced* if
it's a snapshot. You're reading this under time pressure and can't go check — so it has to
tell you itself.

---

## 3. Resources — for "where do I even start"

Someone new joins. Or you come back after three weeks. This is the page that orients you.

* **Everything that exists**, line by line, with its version and state
* **Anything lagging behind** — flagged, with how far behind it is
* **Every tracker and dashboard**, including retired ones, so you don't open a dead one
  and believe it
* **Decisions waiting on you**
* **Where canon lives**, and which file to read first in a new session

---

## Why two of them look simpler

The Facilitator and Resources pages are **read-only**. No Actions buttons, no CREATE
PROMPT, no colour-scheme switcher. Deliberately.

Nobody should be clicking status buttons while running a live session, and an orientation
page has nothing to sync back.

But they keep every rule that makes a dashboard trustworthy — the status marks with words
(not just colours, so they survive being printed in black and white), no claim without
evidence, every count calculated rather than typed, and the freshness stamp.

> Drop the buttons and you have a briefing card. Drop the honesty rules and you have a
> poster.

---

## The hosting question — you'll be asked, and you should think about it

Once the three are built, you'll get asked whether you want any of them **hosted as live
artifacts**, one surface at a time.

**This is a real question with real consequences. It's not a default and it shouldn't be.**

As delivered, the three are just files. They open on your machine, they show what the
tracker said when they were made, and they can't do anything.

Hosted, three things change:

1. **Anyone with the link can read it.** The contents leave your storage. Your bug list,
   your budget lines, your people rows. A Facilitator page listing today's breakage isn't
   always something you want circulating.
2. **It becomes a channel that can act.** Marks you make in the page compile into a prompt
   that changes your canon when pasted. That stays manual — *you* prompt, *you* read the
   compiled block, *you* explicitly agree before a single thing is written, and nothing
   ever writes itself. But the channel now exists where it didn't, and that should be your
   choice made knowingly, not something that quietly happened.
3. **It needs maintaining.** A hosted page you stop regenerating is a stale page with a
   URL — and that travels further and gets trusted more than a stale file sitting on a
   disk.

You'll be asked something like:

> Host these as live artifacts? **(a)** all three, **(b)** tell me which ones, **(c)** no —
> just give me the files.

You can absolutely mix — Resources shared with the team, Facilitator kept local, is a
perfectly sensible answer.

Whatever you pick gets **written into your decision log** with the date and which pages it
covered, so nobody has to re-ask or guess next time.

**"No" is a complete answer.** You won't get a follow-up pitch.

---

## Don't have a live operation?

Plenty of projects don't. If nothing about your project gets "run" — no workshop, no
session, no release procedure — say so and the Facilitator page gets dropped.

You'll be asked what your live operation actually is, precisely so that nobody invents one
just to fill a page.
