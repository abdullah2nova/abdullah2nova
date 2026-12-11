# NOVA visual language

The assets behind the profile README. All are hand-written SVG: no external services, no web fonts, no scripts.

| File | Use |
| --- | --- |
| `banner-dark.svg` / `banner-light.svg` | Header. The README picks one with `prefers-color-scheme`. |
| `phishing-guard.svg` | Featured project card (self-contained dark surface, reads on both themes). |
| `divider.svg` | Section divider. Transparent, mid-grey line, works on both themes. |
| `footer.svg` | Sign-off. Transparent, same rules as the divider. |

## Palette

| Role | Dark | Light |
| --- | --- | --- |
| Surface | `#0A0E14` | `#F7F6F2` |
| Grid / hairline | `#1A2230` | `#E6E2D8` |
| Primary text | `#E9EEF5` | `#14171C` |
| Secondary text | `#A9B4C4` | `#4A5160` |
| Muted / mono | `#6B7A90` | `#7A7F88` |
| Nova accent | `#F5A524` | `#C2410C` |
| Rare cool accent | `#7DD3FC` | `#0369A1` |

Theme-agnostic assets (divider, footer) use `#8B949E` for text and `#E8891A` for the mark, which read on both
GitHub's light and dark backgrounds.

## Rules

- **One accent.** Amber is the nova. Everything else stays neutral. The cool blue appears once, as a single star.
- **Text that matters lives in Markdown, not in images.** SVG text shrinks to illegibility on phones, so the SVGs
  carry atmosphere and structure and the README carries the facts.
- **System fonts only.** GitHub serves these SVGs as images, so web fonts and scripts don't load. Stacks:
  `'Segoe UI', Ubuntu, 'Helvetica Neue', Arial, sans-serif` and
  `ui-monospace, SFMono-Regular, Menlo, Consolas, 'Liberation Mono', monospace`. Leave slack for width differences.
- **Motion is a whisper.** One twinkle, one cursor, one pulse, all off under `prefers-reduced-motion`.
- **The mark** is a four-point star (`M0 -70 c5 48 11 60 70 70 c-59 10 -65 22 -70 70 c-5 -48 -11 -60 -70 -70 c59 -10 65 -22 70 -70z`, scaled as needed).
