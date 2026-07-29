# FAQ and troubleshooting

## Things that look broken but aren't

**I tapped the buttons and nothing happened.**
Working as designed. Taps are recorded in the page only. Press **CREATE PROMPT**, paste the block into chat, and Claude acts on it and re-renders. → [[Actions and CREATE PROMPT|Actions-and-CREATE-PROMPT]]

**Claude keeps saying it can't install the skills.**
Because it can't — it authors, packages and presents the files; you tap Save. A `REINSTALL` row means "present it again", not "Claude forgot". → [[Install]]

**A red SNAPSHOT banner.**
It couldn't reach the tracker source, so it's rendering its embedded copy — and saying so, which is the point. Check the path in `TRACKER_SOURCE` and that the page can actually fetch it. Opening from `file://` blocks the fetch more often than not.

## Things that are broken

**Everything reads green and I don't believe it.**
Check `meta.evidenceBaseline` against `meta.subjectVersion`. If nobody set the pair, the degrade rule has nothing to act on — and a tracker written today about a three-version-old build looks perfect. Set both and re-render. → [[Trackers and canon|Trackers-and-canon]]

**Text renders at the wrong size.**
Almost always a `font:` shorthand with no family at the end. Invalid CSS, silently renders at 16px, and it's the single most common cause of drift in this spec's history.

**A number on the dashboard is wrong. Can I just fix the HTML?**
No. That's the exact failure the discipline exists to prevent. Fix the tracker JSON and re-generate.

**I have two copies of the same tracker file.**
That gets raised as an issue before anything is written, not resolved quietly. Delete or retire one, then re-run.

## When the interview or the roster goes sideways

**It started writing skills without interviewing me.**
Something didn't load. A working install answers a run with the **interview** — short questions about your project. If it dives straight into authoring, check that both the skill and Anthropic's skill-creator installed. → [[Install]]

**The proposed roster has skills I don't want.**
Cut them at the approval step — the roster is a table you approve *before* anything is written, and cutting there is cheaper than cutting later. → [[Skill roster and classes|Skill-roster-and-classes]]

**It's asking me to name a platform I haven't built yet.**
Name only the lines that are real **today**. An aspirational line becomes a skill nobody needed and a tracker nobody updates; it belongs in the backlog behind a decision gate instead. → [[What the interview asks|Intake-questions]]

**It couldn't find my canon, or it assumed a value I didn't confirm.**
"Nowhere yet, create it" is a valid answer for canon location. And unconfirmed values don't harden into fact — they become open questions with a Q id and a flagged interim assumption, never a silent guess. → [[Canon-first workflow|Canon-first-workflow]]

**It didn't pick up the tracker I already have.**
An existing tracker is adopted, not duplicated — but two copies of one tracker name get raised as an issue before anything is written. Point it at the real one and re-run. → [[Trackers and canon|Trackers-and-canon]]

## Things people ask for

**A vote count on feedback rows?**
No, by design — one status per row, set once by a person. Why a tally is ruled out: [[Actions & Prompt Builder|Actions-and-CREATE-PROMPT]].

**Can I use the feedback section for sprint planning?**
Yes, no schema change needed — `timeline` is free text. Capacity, velocity and burndown are out of scope and get their own section and their own decision. → [[Samples]]

**Can two lines share one tracker?**
No. One JSON per delivery line. The shell renders any of them unchanged.

**Can I build it in Cowork and embed it on my website?**
Not as stated. A Cowork live artifact is desktop-only, org-share-only and not web-embeddable. The regular-artifact path is the one that gives you an embed code. → [[Hosting and privacy|Hosting-and-privacy]]

## Things you can say no to

**My project has nothing that gets "run". Do I have to take a Facilitator page?**
No. Say so and it's dropped rather than invented.

**Do I have to host the dashboards?**
No, and files are the default. "No" is a complete answer and gets no follow-up pitch. → [[Hosting and privacy|Hosting-and-privacy]]

## Starting from something

**I already have a studio pattern from another project.**
Say so at the start. Its conventions get searched for and carried over explicitly, with a list of what was inherited.
