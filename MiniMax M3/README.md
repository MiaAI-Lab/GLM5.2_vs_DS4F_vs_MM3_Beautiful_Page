# Beautiful Single-Page Webpages

Two self-contained, single-file HTML pages — each a complete visual experience with no build step and no external dependencies beyond Google Fonts.

## Files

| File | Concept | Format |
|------|---------|--------|
| [`lumen.html`](./lumen.html) | A vertical scroll meditation through *Light · Time · Solitude · Horizon* | ~32 KB |
| [`borealis.html`](./borealis.html) | A single full-viewport scene of the northern lights over a mountain lake | ~22 KB |

Open either file directly in a modern browser — no server, no install.

---

## `lumen.html` — *A meditation on light*

A four-section scroll narrative bound together by a live, ambient backdrop.

**Structure**
- **Hero** — massive gradient-letterform title with shimmer animation and staggered entrance
- **On Light** — a single poem
- **On Time** — a fully-built analog clock (with hour, minute, second hands and a counter-balance tail) alongside a digital readout, the live date, and the current moon phase as both emoji and name
- **On Solitude** — poem paired with a CSS-painted glowing moon orb
- **On Horizon** — poem paired with a setting-sun composition (sun, horizon line, mirror reflection)
- **Footer** — Carl Sagan quote

**Ambient layer**
- Animated aurora background — five drifting radial-gradient blobs blended with `screen`
- Starfield with mouse-reactive constellations — moving the cursor near a cluster of stars lights them up and draws lines between them
- Subtle film grain and vignette

**Interactions**
- Custom cursor (dot + lagging ring) that expands and tints gold on hover
- Scroll progress bar across the top
- Real-time clock with smooth second-hand motion
- Moon phase computed from a known new-moon epoch (2000-01-06 18:14 UTC)
- IntersectionObserver-driven reveal of each section
- Parallax fade on the hero

---

## `borealis.html` — *A meditation on the northern lights*

A single, cinematic full-viewport scene. No scrolling. Move the mouse, watch the sky, click to wish.

**Scene composition (back to front)**
1. Radial sky gradient
2. Starfield with mouse constellations
3. Four flowing aurora ribbons (HSL-colored, drawn as thick strokes with a brighter core)
4. Glowing moon with halo and craters
5. Shooting-star layer
6. Three-layer SVG mountain silhouette (distant → mid → front)
7. Lake gradient with animated horizontal ripple lines
8. Falling snow particles
9. Vignette and grain overlays

**Interactions**
- **Move the mouse** — the aurora ribbons bend toward the cursor; nearby stars light up and connect into constellations
- **Click anywhere** — a shooting star is born at the cursor and streaks across the sky; the *“click anywhere · make a wish”* hint fades out
- **Wait** — shooting stars auto-spawn every 7–17 seconds
- Live time in the top-right nav
- Custom cursor (dot + lagging ring) that expands and tints green-mint on hover

**Aurora details**
- Four ribbons, each a layered combination of three sine waves at different frequencies and speeds
- Colors progress through the spectrum: green (140°) → cyan (170°) → blue (210°) → violet (280°)
- Each ribbon is drawn twice — once at full width with the base hue, once at 30% width with a brighter core
- `globalCompositeOperation: 'screen'` makes overlapping ribbons additively glow
- Ribbons in the upper sky respond to the mouse more than those lower down

---

## Technical notes

**No frameworks. No build tools. No external assets.**
- The only network request is to Google Fonts (Cormorant Garamond + Inter)
- All visuals are generated at runtime via `<canvas>` or pure CSS

**Performance**
- Canvas resolution clamped to `min(devicePixelRatio, 2)` for crisp rendering without 4× pixel cost on Retina/4K
- Star count scales with viewport area (`~one star per 3,800 px²`)
- All animation loops use `requestAnimationFrame` and are passive-event-driven where possible
- The aurora is drawn at 5-pixel horizontal steps — the path is smooth, the cost is low
- `prefers-reduced-motion` is respected (animations collapse to 0.01ms)

**Typography**
- *Cormorant Garamond* (300/400/500, italic) — the humanist italic serif for the poetry and titles
- *Inter* (200/300/400) — the geometric sans for nav, labels, and meta
- Both loaded from Google Fonts with `display=swap` so the page paints immediately with fallbacks

**Color palettes**

Lumen:
- Ink `#f4ede0` (warm white)
- Gold accent `#e8c474`
- Background `#0a0a14` → `#060610`
- Aurora blobs in gold, violet, azure, rose

Borealis:
- Ink `#e8e4d8`
- Gold accent `#d4b876`
- Background `#03020a` → `#0e0e30`
- Aurora ribbons in green → cyan → blue → violet (HSL)
- Mountains `#1a1830` → `#0c0a1c` → `#04030c`

---

## Browser support

Both pages target evergreen browsers (Chrome / Edge / Firefox / Safari, current two majors). They use:
- `aspect-ratio`, `backdrop-filter`, `clamp()`, CSS custom properties
- `IntersectionObserver`, `requestAnimationFrame`
- Canvas 2D `createRadialGradient`, `createLinearGradient`, `globalCompositeOperation`

Older browsers degrade gracefully — the page remains readable, just without the animations and blur effects.

---

## How to view

```bash
# macOS
open lumen.html
open borealis.html

# Linux
xdg-open lumen.html
xdg-open borealis.html

# Or just drag the file into any browser window
```

For the cleanest experience, view full-screen on a dark-themed display.

---

## Credits

- Poetry in `lumen.html` is original to this page
- The footer quote in `lumen.html` is from Carl Sagan — *Cosmos* (1980)
- Fonts: Cormorant Garamond (Catharsis Fonts) and Inter (Rasmus Andersson) via Google Fonts
