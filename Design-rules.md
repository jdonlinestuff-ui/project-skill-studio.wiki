# Design rules

The parts of the spec that actually drift. Full detail in [`DASHBOARD_SPEC.md`](https://github.com/jdonlinestuff-ui/project-skill-studio/blob/main/references/DASHBOARD_SPEC.md) §6, §7, §9, §10.

## Four schemes, exact tokens

Canon is the default and RESET returns to it. Each is a complete token set — `bg`, `panel`, `ink`, `headerBg`, `headerFg`, `muted`, `line`, `zebra`, `accent`, `onAccent`, `accentText`, `body`, `field`, plus the tested pair.

| Scheme | bg | panel | ink | accent |
|---|---|---|---|---|
| **Canon** (default) | `#F6ECD6` | `#FFFAEE` | `#101D3D` | `#C9A961` |
| **Slate** | `#EEF0F1` | `#FBFCFC` | `#1B2227` | `#2F7D74` |
| **Dark** | `#14171B` | `#1C2127` | `#E7E4DC` | `#E0A93A` |
| **Mono** | `#F2F2F0` | `#FFFFFF` | `#111111` | `#111111` |

Five mark colours move with the scheme, each as a colour and a tint. On Canon, accent **text** is `#A8843C`, not `#C9A961` — gold on cream fails contrast, and that was logged as a real defect rather than left as a preference.

The screenshots in this wiki are all shot in **Slate**; Canon remains the shipped default. Switching schemes should change almost nothing. Text, spacing and component geometry stay fixed; only the token table moves. [[Samples]] shows the same section in all four.

## Six type sizes, px only

**27 / 26 / 15** for serif titles and metric numbers, **15 / 14 / 13** for control and chip glyphs only, **12** for anything containing words, **10** for small-caps chrome. No 11px, no 11.5px, no 13px *text*, no `rem`, no `em`.

Three families: `Helvetica Neue, Helvetica, Arial, sans-serif` for prose; `IBM Plex Mono, monospace` for ids, labels, chips and buttons; `Libre Baskerville, Georgia, serif` for titles and metric numbers. Weights 400 body, 500 meta, 600 labels and chips, 700 buttons and serif titles. No 300, no 800.

> **Every `font:` shorthand must end with a family.** A family-less shorthand is invalid CSS and silently renders at 16px. This is the single biggest cause of drift in this spec's history. When in doubt write `font-size` and `font-family` separately.

Mono on evidence text is deliberate: it makes a fabricated value visually obvious.

## Geometry

* Page: `max-width:1080px`, padding `32px 24px 64px`, centred
* Radii: **4px** containers, **3px** chips, buttons and fields, **2px** badges, **50%** action circles. Never 8px
* No borders on individual cells. Rows are separated by one `border-top:1px solid var(--line)`
* Status chips 24px tall; action circles 30px with 2px borders and a 44px touch target
* Module grid columns `104/92/351/1fr/104`, min-width 848px, no sideways scroll at 900px
* Control bar is sticky, and every control carries `noprint`

## Glyphs are literal characters

`!` `✓` `+` `↻` `◇` `~` `■` `–` `✕`. No icon font, no SVG, no emoji. The three row controls are distinguished by *fill*, not just glyph: EXPLAIN pale with an accent ring, PROCEED ink-filled, IMPROVE accent-filled.

## Print is a first-class output

Controls hidden, page paginates cleanly, every mark still readable in greyscale. That last one is why marks are glyph + word + tint and never colour alone — a facilitator surface gets printed or held on a second screen more than any other page this spec produces.
