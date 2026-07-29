# Glossary

**Canon** — the project's locked sources of truth, in one canonical location, with the state file and trackers at its root. Content flows from canon through the pipeline. Never hand-typed, never duplicated, never invented; unconfirmed values are flagged as open questions instead.

**Canon skill** — exactly one per studio. The locked content and identity skill everything else references by name. Built first.

**Delivery line** — a real workstream that produces something: a print line, an app, a marketing line. One build skill and one tracker JSON per *active* line. A platform that isn't in scope yet is backlog behind a decision gate, not a line.

**Studio-ops skill** — a cross-cutting operation rather than a delivery line: tracker, QA, playtest, client engagement, tuning.

**Orchestrator** — a routing skill for a class that has grown too large to read directly.

**Suite version** — one version number for the whole studio, recorded once in the programme tracker. Any skill change bumps it and marks the changed skills `reinstall`.

**REINSTALL** — a status meaning "re-present the packaged file so the owner can save it". Claude cannot install skills. → [[Install]]

**Evidence** — the note beside a status saying what was actually run. No note, no claim. Absent evidence, an item is pending — not pass.

**Evidence baseline** — the version a tracker's marks were derived from (`evidenceBaseline`), against the version now shipping (`subjectVersion`). When they differ, every `pass` goes provisional and says why. → [[Trackers and canon|Trackers-and-canon]]

**Staleness** — a verdict, not a hunch: the skill or file claims something canon has since changed, and the note names which claim and which canon fact contradicts it.

**Build state** — `INTEGRATED / TESTED / BUILDING / PROTOTYPE` (plus `PROPOSED / OPEN` for queues). A separate axis from the per-module checks. A row can be TESTED with checks still pending.

**The six checks** — `TYP` typecheck, `UNI` unit, `GLD` golden files, `MUL` multi-client, `SEC` code security, `PII` privacy.

**The trio** — `!` EXPLAIN, `✓` PROCEED, `+` IMPROVE. Marks a row; changes nothing by itself.

**CREATE PROMPT** — compiles your marks into a plain-language message you paste into chat. The only sync path from a dashboard back to Claude. → [[Actions & Prompt Builder|Actions-and-CREATE-PROMPT]]

**Derived, never stored** — totals and counts computed at render from the underlying rows, so they can't drift from what they describe.

**Live artifact** — a hosted dashboard, reachable by anyone with the link. A logged decision, never a default. → [[Hosting and privacy|Hosting-and-privacy]]

**Snapshot** — an embedded copy of tracker data, kept so the file works offline. It must announce itself with a banner and a `SNAPSHOT` stamp; it is never rendered as if it were live.

**Work loop** — `DRAFT → VERIFY → PROOF → REVISE → REGISTER`, carried by every generated skill. → [[The work loop and tools|Work-loop-and-tools]]

**Proof gate** — visual or commercial output needs the owner's approval on a proof before the build continues.

**Issue vs defect** — an issue is a condition; a defect is a numbered ticket against a stated version. Different sections, on purpose. → [[Defects, issues and refs|Defects-and-refs]]
