# Canon-first workflow

Mandatory before generating any task, design, code or documentation — for every generated skill and for the studio itself. Source: [`references/canon-first-workflow.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/canon-first-workflow.md).

## The rule

Search the project's connected canon store first — Drive, a git repo, a local canon folder — and treat what's there as authoritative. **Don't assume when canonical information already exists.** If two canonical assets conflict, surface the conflict; never invent a resolution or quietly pick a side.

## The six steps

1. **Search canonical assets** relevant to the request: data files, specs, prior decisions, trackers.
2. **Summarise what canon already says**, in your terms, before proposing anything new.
3. **Identify what's missing.** That becomes an open question with a Q id, not a gap filled from memory.
4. **Produce a plan** citing which canonical assets it rests on and which open questions it carries unresolved.
5. **Break the plan into implementation tasks** — smallest reviewable units, DRAFT-sized.
6. **Produce the deliverable only after the plan is approved.** Generating it earlier is a PROOF-gate violation no matter how confident the plan looks.

Steps 1–5 are the concrete instantiation of the work loop's DRAFT step, and step 6 is its PROOF gate. VERIFY, REVISE and REGISTER carry on once the deliverable exists. See [[The work loop|Work-loop-and-tools]].

## Two checks before acting, every time

* **`task-orchestrator`** — if the request bundles independent pieces of work, repeats a subtask across many items, or asks which skill or model should handle something, decompose and dispatch through it instead of grinding serially.
* **Your project's own installed skills** — its canon skill and whichever line and ops skills apply. A studio skill that rebuilds what an installed project skill already owns is exactly the duplication the reuse rule exists to prevent. project-skill-studio is one of these for scaffolding and tracker duties; it doesn't replace your canon or line skills once they exist.

## Conflict, not invention

When canonical assets disagree — two trackers with different revisions of the same fact, a spec and an implementation that no longer match, a decision entry that contradicts a locked value — name the conflict, cite both sources, and stop short of resolving it unilaterally unless the resolution is itself already canon, such as a dated decision that supersedes an older one.

Resolving silently is worse than flagging. It hides the disagreement instead of letting you settle it.
