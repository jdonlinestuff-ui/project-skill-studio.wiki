# Resources dashboard

For "where do I even start". Someone new joins, or you come back after three weeks. This is the page that orients you.

Same shell as [[Facilitator|Dashboard-Facilitator]], different sections. Worked example, JSON and working HTML: [`docs/samples/resource-tracker/`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/docs/samples/resource-tracker).

![Resource Tracker, full page](screenshots/resources-full.png)

## What's on it

* **Programme index** — every line with its status, people count and task count. Click a row to scope the page.
* **People & allocation** — one row per person *per programme*, with what they're actually holding
* **People summary** — totals, summed at render
* **Resourcing notes** — one per programme, the thing a newcomer needs told

Used for orientation, it also carries what exists by line with versions and state, version skew called out, the tracker and dashboard inventory *including retired ones* (so you don't open a dead one and believe it), open decisions, and where canon and the memory tiers live.

## The rule that keeps the numbers honest

Somebody on three programmes gets **three rows**, never one hand-summed row. Their total is derived at render, marked `calc`, and stored nowhere.

If a programme has roster rows, its people and task counts are derived from them. If it has no roster yet, the counts are recorded directly on its own row. A tracker instance picks one mode per programme, never both — two numbers claiming to describe one fact is exactly the drift this rules out. In the screenshot, P4 has no roster and carries its own numbers; the rest are derived.
