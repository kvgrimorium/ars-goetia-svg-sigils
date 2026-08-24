# Ars Goetia — 72 Sigils (SVG · PNG) · Public Domain / CC0

Faithful **vector (SVG)** and high-resolution **PNG** versions of the **72 seals (sigils)** of the
**Ars Goetia**, the first part of *The Lesser Key of Solomon* (Lemegeton).

Traced with [potrace](http://potrace.sourceforge.net/) from the public-domain edition by
**S. L. MacGregor Mathers & Aleister Crowley (1904)** — nothing added, nothing removed.

🔎 Full catalogue with rank, legions, office and historical sources (ES / EN / Latin):
**[grimorium.lat](https://grimorium.lat)** · Seal gallery: **[grimorium.lat/sellos-ars-goetia](https://grimorium.lat/sellos-ars-goetia/)**

![Preview of the 72 Ars Goetia sigils](preview.png)

## Contents

| Folder | What |
|---|---|
| `svg/` | 72 vector seals — scalable, editable |
| `png-gold/` | gold on transparent, 1000px (for dark UIs, thumbnails) |
| `png-black/` | black on transparent, 1000px (stencils, tattoos, overlays, print) |
| `sprite/goetia-sigils-sprite.svg` | one `<symbol>` per seal, `fill: currentColor` (for devs) |
| `wallpapers/` | phone (9:16) and desktop (16:9) wallpapers, one per demon (ZIP) |

Files are named `NN-name-sigilo-ars-goetia.*` (e.g. `09-paimon-sigilo-ars-goetia.svg`).

## Using the SVG sprite (web / apps)

```html
<!-- load once (e.g. inline or fetched) -->
<object data="goetia-sigils-sprite.svg"></object>

<!-- then reference any seal; it inherits the text color -->
<svg width="120" height="120" style="color:#c9a253">
  <use href="#sigil-paimon"></use>
</svg>
```

Symbol ids follow `#sigil-<name>` (`sigil-bael`, `sigil-paimon`, `sigil-asmodeo`, …).

## License

The **original seals are in the public domain** (Mathers & Crowley, 1904).
These faithful vectorizations are released under **[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)** —
use them for anything, including commercial work, with no permission needed.

Attribution is **not required** but appreciated:
> Seals via Grimorium — https://grimorium.lat

## Source & method

- Primary source: *The Lesser Key of Solomon (Goetia)*, ed. Mathers & Crowley, 1904 (public domain).
- Scans via Wikimedia Commons (*Category:Ars Goetia sigils*).
- Pipeline: alpha channel → `mkbitmap` → `potrace` (SVG) → `rsvg-convert` (PNG).

Contributions and corrections welcome.
