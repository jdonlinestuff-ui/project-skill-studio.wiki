# Working rules

Thirteen rules baked into every generated skill rather than documented separately, so they travel with the skill instead of living in a document nobody re-reads. Source: [`references/working-rules.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/working-rules.md).

1. **Canon discipline.** No canonical value is invented, altered or duplicated. Content flows from the single source through the pipeline. Unconfirmed values are logged as open questions and flagged to you, never silently assumed. Where a derivative diverges from canon, it's either fixed or documented as an explicit additive enhancement.
2. **Decision logging.** Anything design-controlled changes only via a dated decision-log entry. The decision names what it invalidates, and each affected row is re-marked with the decision id cited in its evidence note. A deliberate write by someone who looked at it — not an automatic cascade.
3. **Modular design.** Every concept is an independently re-authorable module with its own contract and tests. Changes are re-authored and tested at module level, never as whole-package rebuilds. Cross-module coupling fails review.
4. **Proof gate on visual output.** Renders, layouts and UI visuals go to you as proofs *before* the build continues. Nothing unapproved ships.
5. **Local-first prototyping.** Local build, typecheck and tests until the product is validated. Hosting and deployment decisions are deferred.
6. **Leverage existing skills first.** Installed plugin and public skills get checked before anything new is written.
7. **Defensive tooling.** If a required connector isn't available, stop and ask for it to be reconnected. Never proceed from memory on canonical content.
8. **Surgical fixes.** Feedback arrives as numbered per-item corrections and gets targeted fixes to exactly those items.
9. **Source-sync invariant.** Canon is authoritative only if the work actually landed there. Work done in another surface can leave canon several versions stale while looking current. Verify a version against the artefacts themselves, and treat an unsynced source as an issue to raise, not a detail to absorb.
10. **Evidence baseline.** Every tracker records the version its marks came from alongside the version now shipping. When they differ, passing marks are provisional and the dashboard says so. Re-deriving needs real evidence; nothing advances on the assumption that a newer version probably fixed it.
11. **Research live.** Platform and framework facts for a new target are verified by live search at decision time, never from memory.
12. **No floating questions.** Every open question has a Q id, an owner-facing flag, and a documented interim assumption. Session close leaves nothing untracked.
13. **Canon-first generation.** Search canon before generating anything, and treat what's found as authoritative. Conflicts get surfaced, not resolved by invention. [[Canon-first workflow|Canon-first-workflow]]

Rule 9 is the one people underestimate. It's why [[Trackers and canon|Trackers-and-canon]] has an evidence baseline at all: a canon folder can be several versions behind reality and look perfectly current.
