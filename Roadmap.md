# Roadmap

**There is no dated roadmap in the repo, and this page doesn't invent one.** What follows is what the project has *explicitly* deferred, ruled out, or left carried — each traceable to a file or a changelog entry — plus a clearly-marked set of unowned ideas.

That distinction matters more than it sounds. A roadmap of guesses reads as commitment, and this project's own rules treat an unconfirmed value as an open question rather than a plan.

| Section | What it means |
|---|---|
| **Open now** | Real, known, currently unresolved |
| **Deferred by decision** | Wanted, understood, deliberately not built yet |
| **Ruled out** | Named as out of scope so it isn't quietly added |
| **Carried, not hidden** | Known inconsistencies with a stated convention instead of a fix |
| **Ideas, no decision** | Nobody has committed to these. Includes suggestions from this wiki pass |

---

## Open now

**Two reference-build defects, patched but not yet upstream.** `triple()` in `dashboard-reference.html` has no flat-note path, so any row whose triple field is a plain string renders `ISSUE undefined` across seven sections; and the feedback interest chip wraps mid-word. Both fixed in this project's working copies, with a write-up and ready-to-drop files, awaiting a commit. See [[Contributing]].

**The header purpose block ships unexercised.** v1.11.0 added `trackerFunction` / `trackerPurpose` / `trackerOutcome` but left them empty in the `EMBEDDED` seed, so nothing in the reference build demonstrates the feature.

**`resource-tracker_v1.html` is superseded but still present**, kept deliberately for history. It predates the index and filter pattern, and anyone copying the wrong one gets a surface without them.

---

## Deferred by decision

**Export beyond the page.** Email, spreadsheet, one-click CSV. Named explicitly as deferred rather than silently built: CREATE PROMPT's plain-text output already pastes into either, and a real integration is its own decision needing its own connector.

**Cowork live artifacts.** Checked live before being written up, and the finding was that "build it in Cowork so it can be embedded on a website" isn't achievable as stated — a Cowork artifact is desktop-only, org-share-only, and not web-embeddable. A genuine one has to be built inside a Cowork session with its connectors named up front, which can't be produced by authoring a static file outside it. The regular-artifact path is the default until someone specifically wants connector-refresh in exchange for the embed. [[Hosting and privacy|Hosting-and-privacy]]

**Plugin packaging for teams.** Intake asks sole owner or team, and notes plugin packaging as a later consideration for teams. `.skill` files are what ships today.

**Deployment and hosting work generally**, by the local-first rule: local build, typecheck and tests until the product is validated. Planning is fine anytime; provisioning waits.

---

## Ruled out

Named so they aren't added by accident rather than by decision:

* **Capacity, velocity and burndown**, and a dedicated Sprint view. Feedback rows take a free-text `timeline` and can hold `Sprint 14`, which covers lightweight planning. Anything more is a different section and its own decision, not a quiet extension.
* **A vote tally on feedback.** A running count invites gaming and implies a rigour the page can't back, since it never verifies who touched it. One status, set once by a person.
* **A second renderer** of any kind — mockup generator, parallel shell, SVG approximation. One was retired for drifting from the build it claimed to depict.
* **Automatic staleness cascade.** Retired in v1.9.0 along with `depends_on`. A decision names what it invalidates and affected rows are re-marked by someone who looked at them.
* **Sizing folded into `priority`**, and the interest mark doubling as a sprint commitment. Two different decisions, often by different people, kept in separate fields.

---

## Carried, not hidden

Documented conventions rather than migrations, because a migration here would break refs already cited in changelogs and decision entries:

* **`TRACKER_SOURCE` vs `DASHBOARD_SOURCE`.** The spec names the first, the upstream skill body named the second. The reference defines `TRACKER_SOURCE` and aliases the other, so either works — pick one per project.
* **Ref prefix `P`** means portfolio projects, and also build phases in projects that numbered phases before a portfolio view existed.
* **Ref prefix `E`** covers registered enhancements and backlog epics both.

---

## Ideas, no decision

Nobody has committed to any of these. Some come out of the wiki rebuild that produced these pages. They belong here rather than in a plan, and each would need its own decision:

* Move the chip `white-space:nowrap` rule into `DASHBOARD_SPEC.md` §10.6, so the wrap defect can't recur per project
* Add the decision-log **entry format** to `references/` — the repo defines the folder, the rule and the tracker fields, but the entry layout in [[Decision log format|Decision-log-format]] is convention, not spec
* Ship a starter `EMBEDDED` seed that exercises every section and both row shapes, so a copy of the reference demonstrates the whole spec
* A conformance script that automates the checks already expressible as DOM queries — the type-size audit in [[Conformance checklist|Conformance-checklist]] is one line of JavaScript today
* Extend `shoot.py` to cover `facilitator-hub-reference.html` and the resource-tracker instance, not just the single-line shell
* A worked second-project example, so the "carry conventions over from another studio" path has something to point at

---

## How to add to this page properly

Don't add a wish. Add either a logged decision ([[Decision log format|Decision-log-format]]) or a numbered entry in the register ([[Defects, issues and refs|Defects-and-refs]]), then reflect it here with its ref. An item on a roadmap with no ref behind it is the same failure as a status with no evidence.

Version history and what actually shipped: [[What's new|Whats-new]] · [`CHANGELOG.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/CHANGELOG.md).
