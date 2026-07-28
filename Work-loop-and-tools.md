# The work loop, and the tool rule

Two blocks every generated skill carries, from [`references/skill-baseline.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/skill-baseline.md). There are no one-shot deliverables on anything that touches canon.

## DRAFT → VERIFY → PROOF → REVISE → REGISTER

**DRAFT** — the smallest reviewable unit. One module, one content slice, one page set, one gate report. Not the whole artefact.

**VERIFY** — the skill's own named checks: a canon diff, counts and ranges, tests or golden files, a style gate, a live rule fetch. The skill states which. *"Looks right"* is not a check.

**PROOF** — owner review for content, visual and commercial output, via the dashboard trio, numbered feedback, or a rendered proof. Purely machine-verifiable output (passing tests, format conversions) may skip to REGISTER.

**REVISE** — surgical fixes to the findings only. Never a rebuild for a local fix.

**REGISTER** — the canon write-back: tracker, decision log, version registration.

The loop repeats until the gates pass **and**, where acceptance is required, you have explicitly accepted. It exits nowhere else.

## MCP-first

Connected tools before manual workarounds:

* the canon store's own connector for every canon read and write
* vendor documentation tools for that vendor's platform facts
* web search and fetch for anything that must be live-verified — policies, standard editions, prices, platform rules

If a needed capability has no connected tool, the connector registry gets searched and the connect options surfaced to you. Never a hand-rolled integration, and never an answer from memory on something a connected tool could verify.

## The install boundary

Claude cannot install a skill into your account. A `REINSTALL` status is an instruction to **re-present the packaged file** so you can tap Save — not a state Claude can clear itself, and never a thing it marks installed on your behalf.
