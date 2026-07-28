# Reference files

What's in the repo, and which file is the authority on what.

## The authority

[`references/DASHBOARD_SPEC.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/DASHBOARD_SPEC.md) — **v3.4**.

The data contract and load modes, the evidence baseline, the issue/problem/needed triple and header purpose block, status marks, the defect register and ref-prefix registry, controls and the prompt protocol, the schemes, the full type inventory, literal CSS and markup recipes, a conformance checklist, and the pooled-view rules.

Every dashboard the studio emits conforms to it. **This wiki summarises it; where they differ, the spec wins.**

## Copy these, don't rebuild them

| File | For |
|---|---|
| [`dashboard-reference.html`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/dashboard-reference.html) | single-line tracker — the [[Skill builder|Dashboard-Skill-builder]] shell |
| [`facilitator-hub-reference.html`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/facilitator-hub-reference.html) | pooled surfaces — [[Facilitator|Dashboard-Facilitator]] and [[Resources|Dashboard-Resources]] |

Copy the file, point `TRACKER_SOURCE` at your JSON, replace the `EMBEDDED` seed. Faster and far more accurate than building from spec text. → [[Build a dashboard|Build-a-dashboard]]

## The rest

| File | Holds |
|---|---|
| [`SKILL.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/SKILL.md) | the main workflow |
| [`intake.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/intake.md) | the intake question set and phrasing |
| [`session-state-template.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/session-state-template.md) | the `SESSION_STATE.md` template |
| [`memory-tiers.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/memory-tiers.md) | the tiers and the precedence rule |
| [`tracker-schema.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/tracker-schema.md) | both tracker shapes, baseline fields, ref registry |
| [`dashboard-set.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/dashboard-set.md) | the three surfaces and the hosting consent step |
| [`generated-skill-template.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/generated-skill-template.md) | the skeleton every generated skill follows |
| [`working-rules.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/working-rules.md) | the rule set embedded in generated skills |
| [`skill-baseline.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/skill-baseline.md) | work loop, MCP-first rule, new-skill checklist |
| [`canon-first-workflow.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/canon-first-workflow.md) | the search-canon-first sequence |
| [`dashboard-standard.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/dashboard-standard.md) | pointer recording what v3.0 changed from the retired rules |
| [`docs/samples/`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/docs/samples) | worked samples, screenshots, `shoot.py` |

## Requires

Anthropic's **skill-creator**, for authoring test cases and packaging `.skill` files.

## Contributing

CC0, so fork freely. For changes meant to come back: [[Contributing]].

## Licence

[CC0-1.0](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/LICENSE) — public domain. Use it, fork it, adapt it. No attribution needed.
