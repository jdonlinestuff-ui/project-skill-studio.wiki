# Conformance checklist

The gate before a dashboard ships. Compare against the reference at 1080px wide. All of it has to be true — this is a gate, not a suggestion.

Authority: [`DASHBOARD_SPEC.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/DASHBOARD_SPEC.md) §11.

## Data and freshness

* The HTML contains **no status data** — it fetches `TRACKER_SOURCE` and renders the response
* A failed fetch shows the snapshot banner and a `SNAPSHOT` stamp. Never silent stale data
* The header stamp shows fetch time plus `generatedAt` and revision; over 7 days adds `~ STALE`
* Title, source label, check names and currency come from `meta`, not from the HTML
* ↻ REFRESH DATA re-fetches live and re-renders with no page reload
* `evidenceBaseline`, `subjectVersion` and `baselinedAt` all present ([[what the baseline is|Trackers-and-canon]]). A tracker whose subject is itself sets baseline and subject **equal** rather than omitting them
* With baseline ≠ subject: the `~ PROVISIONAL` banner renders, the stamp carries the chip, and every `pass` degrades to the pending tint with a `*`
* The degrade rule leaves `pending`, `blocked`, `fail` and `na` untouched, and advances nothing

## Type and geometry

* Every rendered size appears in the §7 table. **Audit it, don't eyeball it:**
  ```js
  [...new Set([...document.querySelectorAll('*')]
    .filter(e => e.children.length === 0 && e.textContent.trim())
    .map(e => getComputedStyle(e).fontSize))]
  ```
* No `rem` or `em` font sizes. Every `font:` shorthand ends with a family
* All table text 12px, chrome 10px, titles 27/15/26px serif. No 11px, no 13px text
* Containers 4px, chips and buttons 3px, badges 2px. No 8px radii
* No borders on individual cells; one 1px line between rows
* Module grid columns `104/92/351/1fr/104`, min-width 848px, no sideways scroll at 900px

## Marks and controls

* Status marks are glyph + word + tint, 24px tall, radius 3px. No bare glyphs
* Action buttons are 30px circles with 2px borders, three per actionable row, outline until selected then ink-filled
* Tapping inverts, tapping again clears, selecting another moves the fill. **Verify on touch**, with no hover involved
* Selection survives a re-render, and the marked count matches what's filled on screen
* The key panel shows all six controls with the exact circle fills of §10.3
* The scheme switcher is five swatch buttons, not a `<select>`
* Canon is the default scheme on first load and after RESET, and its button renders active on open
* The IMPROVE field spans the full row and survives a re-render with its text intact
* CREATE PROMPT copies the exact §5 format
* The feedback interest mark is the **only** clickable status chip — verify no other section lets a click change a mark

## Empty and partial data

* Feedback rows render with `raisedBy` and `targetRef` blank without breaking layout; an empty array omits the section
* Defect rows render with `externalRef`, `targetRef` and `fixedIn` blank without breaking layout
* A person on several People & Allocation rows shows a total **summed at render** — verify by editing one row's `tasks` and watching the total move with no second edit
* Portfolio counts come from the roster when one exists for that project, and from the row's own fields when it doesn't. **Never both for the same project**

## Refs and print

* Every ref matches the §4h prefix registry, and no two registers in the programme issue the same ref
* Print preview: controls hidden, every mark readable in greyscale
