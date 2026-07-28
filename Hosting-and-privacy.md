# Hosting and privacy

Once the three dashboards are built you get asked whether you want any of them **hosted as live artifacts**, one surface at a time.

**This is a real question with real consequences. It isn't a default and shouldn't be.**

## As delivered, they're files

They open on your machine, they show what the tracker said when they were made, and they can't do anything.

## Hosted, three things change

1. **Anyone with the link can read it.** The contents leave your storage — your bug list, your budget lines, your people rows. A page listing today's breakage isn't always something you want circulating.
2. **It becomes a channel that can act.** Marks you make in the page compile into a prompt that changes canon when pasted. That stays manual: *you* prompt, *you* read the compiled block, *you* approve before anything is written, and nothing ever writes itself. But the channel now exists where it didn't, and that should be your choice made knowingly.
3. **It needs maintaining.** A hosted page you stop regenerating is a stale page with a URL — and that travels further and gets trusted more than a stale file on a disk.

## The question you'll get

> Host these as live artifacts? **(a)** all three, **(b)** tell me which ones, **(c)** no — just give me the files.

Mixing is fine and often right: Resources shared with the team, Facilitator kept local.

Whatever you pick is **written to your decision log** with the date and which pages it covered, so nobody re-asks or guesses next time.

**"No" is a complete answer.** You won't get a follow-up pitch.

## If you do host

A dashboard is a single self-contained HTML file with no dependencies and no build step, which is exactly the shape the regular-artifact path needs: publish or share it, and you get an embed code with an allowed-domains list.

One finding worth knowing before you ask for it: a **Cowork live artifact** is a different feature. It refreshes through Cowork's own connectors, is desktop-only and org-share-only, and **is not web-embeddable at all**. "Build it in Cowork so I can embed it on my site" isn't achievable as stated — the two halves point at different features. Default to the regular-artifact path unless you specifically want Cowork's connector refresh and accept losing the embed.
