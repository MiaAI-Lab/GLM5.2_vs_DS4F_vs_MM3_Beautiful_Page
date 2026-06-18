# Aurora

A single-file webpage built to be as beautiful as I could make it. One HTML file, zero dependencies, zero build step — just open it in a browser.

> **File:** [`aurora.html`](./aurora.html)

---

## What it is

`aurora.html` is a self-contained landing page themed around the idea that a webpage can "feel like weather." It pairs a living, drifting color backdrop with glassmorphism, hand-tuned motion, and a small physics toy.

Everything — markup, CSS, and JavaScript — lives in that one file. No frameworks, no CDNs beyond two Google Fonts, no tracking, no build tooling.

---

## Sections

The page is a single scrolling narrative with six regions:

1. **Hero** — full-viewport title *"Pages can feel like weather."* with staggered fade-up entrance and two glassy call-to-action pills.
2. **Manifesto** — a large italic pull-quote whose key phrase is gradient-clipped and hue-cycles slowly.
3. **The Craft** — four glassmorphism cards, each with a mouse-tracking radial spotlight (CSS custom properties `--mx` / `--my`) and a lift-on-hover transform.
4. **Play** — a draggable orb with real pointer physics: it inherits your flick velocity, decays with friction, springs back to center, and its glow scales with speed. Velocity and toss count update live.
5. **Numbers** — count-up statistics that animate from 0 to target when scrolled into view.
6. **Footer** — a quiet gradient signature.

---

## Visual & technical systems

### Atmosphere
- A `<canvas>` backdrop renders five colored blobs drifting on independent sine paths, composited with `lighter` blending, then blurred and saturated via CSS filter. The result is an aurora sky that never quite repeats.
- An inline SVG fractal-noise grain layer and a radial vignette sit above the canvas for film-like depth.

### Typography
- **Fraunces** (display serif, with italics) for headlines and accents.
- **Inter** for body and UI.
- Gradient-clipped italic phrases animate through hue cycles via a `background-position` keyframe.

### Motion
- Hero text staggers in with a `fadeUp` keyframe cascade.
- A single `IntersectionObserver` reveals each `.reveal-on` element as it enters the viewport.
- Easing is hand-tuned throughout: `cubic-bezier(.2, .8, .2, 1)`.
- A `prefers-reduced-motion` media query disables animations for accessibility.

### Interactivity
- **Card spotlight** — `mousemove` updates `--mx`/`--my` CSS variables, driving a `radial-gradient` highlight that follows the cursor.
- **Draggable orb** — `pointerdown`/`pointermove`/`pointerup` capture velocity from pointer delta over time; a `requestAnimationFrame` loop applies friction (`*0.96`), a soft spring back to origin (`*0.985`), and dynamically scales the orb's `box-shadow` glow with speed.
- **Count-up stats** — a second `IntersectionObserver` triggers a cubic-eased number animation per stat.
- **Nav** — shrinks and intensifies its blur/background on scroll.

---

## Robustness notes

- All canvas geometry uses `Math.max(eps, …)` guards so radial gradients can't receive a zero/negative radius on edge-case resizes.
- Canvas resizes on `window resize`.
- Layout is responsive via `clamp()` font sizes, `auto-fit`/`minmax` grids, and a mobile breakpoint that hides the nav links.
- Pointer events with `setPointerCapture` keep the orb drag stable across the whole window.

---

## How to run

No server required. Just:

```bash
# open directly
xdg-open aurora.html      # Linux
open aurora.html          # macOS
start aurora.html         # Windows
```

Or serve it locally if you prefer:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/aurora.html
```

---

## Design priorities

In order, the choices were made to serve:

1. **Atmosphere first** — the page should feel like a place, not a document.
2. **Restraint** — motion exists to guide attention, never to show off. Reduced-motion users get a static version.
3. **Honesty of materials** — one file, no dependencies, no debt. The medium is part of the message.
4. **A small gift** — the draggable orb rewards the curious without demanding anything of the rest.

---

## File listing

```
.
├── aurora.html   # the entire experience
└── README.md     # this file
```
