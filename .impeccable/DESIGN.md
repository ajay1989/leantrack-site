# LeanTrack site: design system

Kept in `.impeccable/` so GitHub Pages does not serve it. Mirrors the iOS app's theme.

## Colour (Restrained: neutrals plus one data colour)
| Token | Value | Use |
|---|---|---|
| canvas | #0e1215 | page ground |
| card | #1a2024 | the privacy panel, support cards |
| card-raised | #262e34 | scrollbar thumb |
| hairline | #2b3339 | rules between list rows, nav and footer borders |
| ink | #f4f6f8 | text, the white capsule button |
| ink-soft | #c5ccd3 | long-form body text on document pages |
| ink-muted | #8e99a5 | secondary text (6.6:1 on canvas) |
| descent | #3ccb7f | data only: the hero weight line, selection tint |

## Type
Archivo variable, self-hosted (`fonts/archivo-latin.woff2`, OFL). Display: width 125%, weight 300 (600 for emphasis), uppercase, +0.04em tracking (+0.02em under 560px), line-height 1, max 6rem. Body: width 100%, 17px, line-height 1.6. Wordmark: width 125%, weight 300, 0.42em tracking.

## Components
- Primary action: white capsule, 56px tall, uppercase 13px bold, 0.08em tracking. Same as the app's Get started.
- Lists are hairline rows (name left, detail right), never card grids.
- Photos: the app's own, 20px radius in chapters, full-bleed in the hero with a bottom fade into the canvas.
- No eyebrows above headings. No emoji or glyph icons; SVG only.

## Motion
One moment: the hero photo settles (scale 1.05 to 1, brightness up) and the green descent line draws once, ease-out cubic-bezier(0.16, 1, 0.3, 1). Both off under prefers-reduced-motion.

## Raster provenance
- img/welcomehero*, weighthero*, bodyhero*, workouthero*, og.jpg: from the LeanTrack app's asset catalog (owner-generated AI images used in the app), resized.
- img/screen-welcome.jpg: iOS Simulator screenshot of LeanTrack 1.4.
