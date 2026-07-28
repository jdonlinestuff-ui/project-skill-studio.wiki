# Anatomy of a generated skill

Every skill the studio writes follows one skeleton ([`references/generated-skill-template.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/generated-skill-template.md)). Knowing the sections tells you where to look when a skill misbehaves.

| Section | Holds |
|---|---|
| **Frontmatter** | name and a pushy description naming the project, the line, and the phrases you actually use — so it triggers |
| **Canon** | canon root and ids, the sources of truth, this line's tracker, the memory tiers and their precedence, what's locked vs design-controlled, and the open questions with their Q ids |
| **Session loop** | open by reading `SESSION_STATE.md` and resuming the stated next step, no preamble; close by writing a decision-log entry and updating the state file and tracker |
| **Tool constraints** | your project's discovered connector quirks, phrased defensively |
| **Canon-first workflow** | the six-step sequence, verbatim — see [[Canon-first workflow|Canon-first-workflow]] |
| **Work loop & MCP use** | the loop and the tool rule, with *this* skill's VERIFY checks named explicitly |
| **Tunable vs locked** | what it may change, what it may only report on, and whether it fixes or reports when a gate fails |
| **Working rules** | from [[Working rules|Working-rules]], trimmed to the class |
| **Procedures** | the skill's actual loops as numbered step sequences |
| **Uses these installed skills** | named list with when to invoke each — it orchestrates, it doesn't duplicate |

## The five-point checklist

A new skill ships with all five, and one missing means it **fails creation review** — the tracker raises it as an issue rather than letting it install.

1. Frontmatter with a pushy description and an argument hint, so it's slash-command ready.
2. A canon consistency and write-back section: what it reads first, which gate it passes, what it writes after, with concrete ids and paths.
3. The work loop and MCP sections, with its own checks named.
4. Dashboard integration: its outputs raise decision cards or suggested activities carrying the trio, and it registers itself in the tracker's `skills` list on install.
5. An explicit tunable-vs-locked boundary. A skill that could silently change a locked value is not finished.

## Class differences

* **Canon skill** — canon block, style system, naming, spec tables. Verification only.
* **Line skill** — procedures, phase plan, its tracker section. The first task of a new class is always that class's tracker.
* **Ops skill** — one cross-line procedure: a QA checklist, a playtest protocol, an engagement lifecycle.
* **Orchestrator** — routing table only.
