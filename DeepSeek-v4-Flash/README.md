# Ephemeral — A Beautiful Single-Page Webpage

A single HTML file that creates an immersive, poetic web experience with a dark cosmic theme, animated particle starfield, and scroll-triggered reveal animations.

## Features

- **Dark cosmic theme** — deep `#0a0a0f` background with warm, ethereal typography
- **Animated gradient orbs** — three large blurry spheres that drift slowly in the background
- **Particle starfield** — canvas-rendered stars with twinkling, subtle mouse parallax, and occasional shooting stars
- **Film-grain noise overlay** — subtle texture for depth
- **Scroll-triggered reveals** — sections fade and slide up as they enter the viewport (IntersectionObserver)
- **Glass-morphism cards** — semi-transparent cards with backdrop blur that lift on hover
- **Fully responsive** — adapts to mobile and desktop viewports
- **Zero dependencies** — no frameworks, no external libraries (Google Fonts loaded from CDN with local fallbacks)

## File

```
beautiful.html   — single self-contained HTML file (~14 KB)
```

## How to View

Open `beautiful.html` in any modern browser:

```bash
open beautiful.html     # macOS
xdg-open beautiful.html # Linux
start beautiful.html    # Windows
```

Or serve it locally:

```bash
npx serve .
```

## Design Notes

- **Typography**: Inter (Google Fonts) with system font fallbacks; generous letter-spacing and thin font weights for an airy feel
- **Color palette**: Deep charcoal background, warm off-white text, purple/pink/blue gradient accents
- **Animations**: CSS transitions for reveals and hover effects; `requestAnimationFrame` for the canvas starfield
- **Performance**: Particle count scales with viewport size; CSS `will-change` and `transform`/`opacity`-only animations for GPU acceleration

## License

MIT — do whatever you like with it.
