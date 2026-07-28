# Design rules

Not a style guide. A list of the things that have actually broken, and the rules that stop them breaking again.

Full detail in [`DASHBOARD_SPEC.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/DASHBOARD_SPEC.md) §6, §7, §9, §10. Where this page and the spec disagree, the spec wins.

## Five schemes, and you don't get to improvise a sixth

Canon is the default. RESET returns to it. Each scheme is a complete token set — `bg`, `panel`, `ink`, `headerBg`, `headerFg`, `muted`, `line`, `zebra`, `accent`, `onAccent`, `accentText`, `body`, `field`, plus the tested pair and five mark colours with their tints.

| Scheme | bg | panel | ink | accent |
|---|---|---|---|---|
| **Canon** (default) | `#F6ECD6` | `#FFFAEE` | `#101D3D` | `#C9A961` |
| **Slate** | `#EEF0F1` | `#FBFCFC` | `#1B2227` | `#2F7D74` |
| **Navy** | `#EDF1F7` | `#FFFFFF` | `#0E1E3F` | `#2C5BA8` |
| **Dark** | `#14171B` | `#1C2127` | `#E7E4DC` | `#E0A93A` |
| **Mono** | `#F2F2F0` | `#FFFFFF` | `#111111` | `#111111` |

**Switching schemes should be boring.** Text, spacing and component geometry never move — only the token table. If a layout shifts when you change scheme, something is hardcoded that shouldn't be.

Every scheme is measured, not eyeballed. Navy's tightest pairing is **4.66:1** against AA's 4.5 floor, and getting there meant darkening its `pend` value; the borrowed one measured 4.21. A scheme whose worst pairing misses the floor doesn't ship.

Canon's accent **text** is `#A8843C`, not the `#C9A961` you'd expect from the accent itself. Gold on cream fails contrast. That went in the register as a defect rather than being argued about as a preference.

Dashboard screenshots in this wiki are shot in **Slate**; Canon is still what ships. (The hero and workflow images are authored illustrations in their own palette, not dashboard UI — [[Samples]] says which is which.) [[Samples]] also shows one section in all five schemes.

## Six type sizes. Six.

**27 / 26 / 15** for serif titles and metric numbers. **15 / 14 / 13** for control and chip glyphs — glyphs only, never words. **12** for anything containing words. **10** for small-caps chrome.

Not 11px. Not 11.5px. Not 13px *text*. No `rem`, no `em`.

Three families, no exceptions: `Helvetica Neue, Helvetica, Arial, sans-serif` for prose, `IBM Plex Mono, monospace` for ids, labels, chips and buttons, `Libre Baskerville, Georgia, serif` for titles and metric numbers. Weights 400 body, 500 meta, 600 labels and chips, 700 buttons and serif titles. No 300. No 800.

> **Every `font:` shorthand ends with a family.** Leave it off and the shorthand is invalid CSS — the browser silently renders 16px and your careful type scale is gone. This has caused more drift in this spec's history than every other rule combined. In doubt? Write `font-size` and `font-family` separately and stop thinking about it.

Evidence text is mono on purpose. A fabricated value looks wrong in a monospaced column in a way it never does in prose.

## Geometry

* Page: `max-width:1080px`, padding `32px 24px 64px`, centred
* Radii: **4px** containers, **3px** chips, buttons and fields, **2px** badges, **50%** action circles. **Never 8px** — that's the tell of a component built outside the spec
* No borders on individual cells. One `border-top:1px solid var(--line)` between rows, and that's it
* Status chips 24px tall. Action circles 30px, 2px borders, 44px touch target — a facilitator taps these on a tablet mid-session
* Module grid columns `104/92/351/1fr/104`, min-width 848px, and no sideways scroll at 900px
* Control bar sticky, every control carrying `noprint`

## Glyphs are characters you can type

`!` `✓` `+` `↻` `◇` `~` `■` `–` `✕`

No icon font. No SVG. No emoji. Nothing that needs a network request to render a status.

The three row controls are told apart by **fill**, not glyph alone: EXPLAIN pale with an accent ring, PROCEED ink-filled, IMPROVE accent-filled. Someone glancing at a marked row from a metre away should see which state it's in without reading it.

## Print is an output, not an afterthought

Controls hidden. Page paginates cleanly. Every mark still readable in greyscale.

That last one is why a status is glyph **and** word **and** tint, never colour alone. A facilitator page gets printed, projected, or held on a second screen more than anything else this spec produces — and by the time colour has been through a laser printer, the tint is the first thing to go.
