# FAQ and troubleshooting

**I tapped the buttons in the dashboard and nothing happened.**
Correct. Taps are recorded in the page only. Press **CREATE PROMPT**, paste the block into chat, and Claude acts on it and re-renders. [[Actions and CREATE PROMPT|Actions-and-CREATE-PROMPT]]

**Claude keeps saying it can't install the skills.**
It can't. It authors and packages them and presents the files; you tap Save. A `REINSTALL` row means "present it again".

**The dashboard shows a red SNAPSHOT banner.**
It couldn't reach the tracker source, so it's rendering its embedded copy and telling you so. Check the path in `TRACKER_SOURCE`, or that the file is where the page can fetch it. Opening from `file://` often blocks the fetch.

**Everything reads green and I don't believe it.**
Check `meta.evidenceBaseline` against `meta.subjectVersion`. If nobody set the pair, the degrade rule has nothing to act on and a tracker written today about a three-version-old build looks fine. Set both and re-render.

**A number on the dashboard is wrong. Can I just fix the HTML?**
No — that's the failure the discipline exists to prevent. Fix the tracker JSON and re-generate.

**Text renders at the wrong size.**
Almost always a `font:` shorthand with no family at the end. That's invalid CSS and silently renders at 16px. It's the single most common cause of drift.

**Can I get a vote count on feedback rows?**
No, by design. A tally invites gaming and implies a rigour the page can't back, since it never verifies who touched it. You get one status per row that a person sets once.

**Can I use the feedback section for sprint planning?**
Yes, with no schema change — `timeline` is free text. Capacity, velocity and burndown are out of scope and get their own section and decision if you need them. [[Samples]]

**My project has nothing that gets "run". Do I have to take a Facilitator page?**
No. Say so and it's dropped rather than invented.

**Do I have to host the dashboards?**
No, and files are the default. "No" is a complete answer and gets no follow-up pitch. [[Hosting and privacy|Hosting-and-privacy]]

**Can I build it in Cowork and embed it on my website?**
Not as stated. A Cowork live artifact is desktop-only, org-share-only, and not web-embeddable. The regular-artifact path is the one that gives you an embed code.

**I already have a studio pattern from another project.**
Say so at the start. Conventions are searched for and carried over explicitly, with a list of what was inherited.

**I have two copies of the same tracker file.**
That's raised as an issue before anything is written, not resolved quietly. Delete or retire one, then re-run.

**Can two lines share one tracker?**
No. One tracker JSON per delivery line. The shell renders any of them unchanged.
