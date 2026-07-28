# Hosting and privacy

Once the three dashboards exist you get asked whether you want any of them **hosted as live artifacts**, one surface at a time.

**Real question, real consequences. Not a default, and it shouldn't be one.**

## As delivered, they're files

They open on your machine, they show what the tracker said when they were made, and they can't do anything.

## Hosted, three things change

**1. Anyone with the link can read it.** The contents leave your storage — your bug list, your budget lines, your people rows. A page listing today's breakage isn't always something you want circulating.

**2. It becomes a channel that can act.** Marks made in the page compile into a prompt that changes canon when pasted. That stays manual — *you* prompt, *you* read the compiled block, *you* approve, and nothing ever writes itself. But the channel now exists where it didn't, and that should be a choice you made knowingly.

**3. It needs maintaining.** A hosted page you stop regenerating is a stale page with a URL. That travels further and gets trusted more than a stale file on a disk.

## The question you'll get

> Host these as live artifacts? **(a)** all three, **(b)** tell me which, **(c)** no — just the files.

Mixing is fine and often right: Resources shared with the team, Facilitator kept local.

Whatever you pick gets **written to your decision log** with the date and which pages it covered, so nobody re-asks or guesses next time.

**"No" is a complete answer.** You won't get a follow-up pitch.

## If you do host

A dashboard is a single self-contained HTML file — no dependencies, no build step — which is exactly the shape the regular-artifact path wants. Publish or share it and you get an embed code with an allowed-domains list.

One finding worth knowing before you ask: a **Cowork live artifact** is a different feature. It refreshes through Cowork's own connectors, is desktop-only and org-share-only, and **is not web-embeddable at all**. So "build it in Cowork so I can embed it on my site" isn't achievable as stated — the two halves of that sentence point at different features. Default to the regular-artifact path unless you specifically want Cowork's connector refresh and accept losing the embed.
