# Facilitator dashboard

Mid-workshop. Mid-session. Mid-production-run. You don't want a tracker right now — you want what happens next and what's broken today.

Reference build: [`references/facilitator-hub-reference.html`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/facilitator-hub-reference.html) — the shell for this surface and [[Resources|Dashboard-Resources]] both.

![Facilitator Hub, full page](screenshots/facilitator-full.png)

## What's on it

* **The dashboard index** — one row per tracker with its decision, issue and action counts, last update, and owner
* **Decisions pending**, pooled from every tracker
* **Open issues**, rated, each stating the issue, why it matters, and what's needed
* **Next actions**, with owners
* **Today's open defects** at the version you're actually running, each with its ticket number
* **A general-update field per tracker**, for the thing that comes up in the room

That defects panel is why this surface and the defect register shipped together. A bug logged three days ago that the facilitator can't see during the session it ruins may as well never have been logged. Now it's on the page with its number, so you can say *"that's #183, known, carry on"* instead of improvising.

## Click a row to scope the page

The index doubles as a filter. Click a tracker and everything below narrows to it. Two dropdowns (tracker, owner) and free-text search compose on top.

![Controls and dashboard index](screenshots/facilitator-controls-index.png)

Scoped to one tracker:

![Scoped to the Digital Dev Tracker](screenshots/facilitator-scoped.png)

## Marking rows compiles a hand-off

Mark as you go, press **CREATE PROMPT**, and you get one plain-language block naming the scope you were in and the rows you marked. Paste it into chat.

![Compiled prompt after marking two issues](screenshots/facilitator-create-prompt.png)

Nothing on the page writes back to canon by itself. → [[Actions and CREATE PROMPT|Actions-and-CREATE-PROMPT]]

## It tells you how old it is

Version, date, and the word `SNAPSHOT` when it isn't live-synced. You're reading this under time pressure and can't go and check, so the page has to say it itself.

## Pooled rows keep their source

Every row names the tracker it came from. The same fact in two trackers appears once, citing the fuller source — deduplicated, not silently dropped. When two trackers **contradict** each other, the hub flags the contradiction rather than quietly picking a winner. Both behaviours are visible in the shots above.
