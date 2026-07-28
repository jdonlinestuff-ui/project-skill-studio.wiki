# Build a dashboard

For pointing the shell at a new tracker, or asking for a new surface.

## Copy the reference. Don't rebuild from the spec text.

| Surface | Copy |
|---|---|
| Single-line tracker | [`references/dashboard-reference.html`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/dashboard-reference.html) |
| Facilitator or Resources | [`references/facilitator-hub-reference.html`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/facilitator-hub-reference.html) |

Then three edits: point `TRACKER_SOURCE` at the line's JSON, replace the `EMBEDDED` seed with a current snapshot, fill `meta`.

Copying is faster and far more accurate than reconstructing 1000 lines of spec prose. The reference is the recipe.

## Three load modes

1. **Live fetch** with `{cache:'no-store'}` — the default. The HTML holds no status data at all.
2. **Claude re-issue** for anything structural. A browser fetch can only re-render what the JSON already says.
3. **`EMBEDDED` snapshot** so the file works offline. It must announce itself with a full-width banner and a `SNAPSHOT` stamp. Snapshot data is never rendered as though it were live.

## `meta` drives the page — so a second line needs a new JSON, not new HTML

`title` · `eyebrow` · `sourceLabel` · `checkNames` and `checkAbbr` · `currency` · `revision` · `generatedAt` · `maintainer` · `evidenceBaseline` · `subjectVersion` · `baselinedAt` · plus the optional `trackerFunction` / `trackerPurpose` / `trackerOutcome` header block.

**Name the tracker file in `sourceLabel`, not a build folder.** A label like `05_TEAMS_APP_v0.6_SOURCE` goes stale the moment that build is superseded. The build version belongs in `evidenceBaseline`, where the degrade rule can act on it.

## Pick your six checks per line

Fewer than six is fine — drop columns rather than invent gates nobody runs.

| A row is | Checks |
|---|---|
| an app module | `TYP UNI GLD MUL SEC PII` |
| a delivery line | `CANON DRAFT REVIEW QA PRINT SHIP` |
| a card set | `DATA ART TYPE PROOF WEBP CANON` |
| an artefact heading to the printer | `BLEED TRIM COLOUR FONTS RENDER PACKAGED` |
| a publisher, channel or proof round | `TEMPLATE UPLOAD PROOF APPROVAL FULFIL CONTRACT` |
| a booked engagement | `SCOPED QUOTED BOOKED PREPPED DELIVERED REPORTED` |
| a platform being submitted | `POLICY READ MANIFEST A11Y PRIVACY TEST SUBMITTED` |
| a playtest session | `PLANNED RUN CAPTURED ANALYSED FED BACK CLOSED` |

A gated line shows the gate — not a build grid pretending work is underway.

## Sections are opt-in by data

An absent array **omits** its section. An empty array renders `— none —`.

That's how you tell empty from missing, and it's why one shell serves a module tracker, a portfolio roster and a pooled review surface without a fork.

## Then check it

[[Conformance checklist|Conformance-checklist]] before you ship it. [[Design rules|Design-rules]] for the tokens and type.
