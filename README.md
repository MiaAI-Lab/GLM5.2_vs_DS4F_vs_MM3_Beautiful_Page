# The "Most Beautiful Single Webpage" LLM Comparison

<a href='https://ko-fi.com/Z8Z3SPLOD' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi6.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

I gave three frontier LLMs the exact same prompt:

> **"Write me the most beautiful single webpage you can create. Must be a single HTML file."**

No other instructions. No clarifications. No follow-ups. Just one shot, one file, and whatever the model thought "beautiful" meant.

Then I opened each result in a browser, recorded a video of what it actually looked like, and put everything in this repo so the comparison is reproducible.

---

## The contenders

Each model lives in its own folder, alongside the HTML file(s) it produced and a screen-recording of the result playing in the browser.

| Folder | Model | Output | Theme / Title |
|--------|-------|--------|----------------|
| [`DeepSeek-v4-Flash/`](./DeepSeek-v4-Flash) | DeepSeek v4 Flash | `beautiful.html` (~14 KB) | **Ephemeral** — a dark cosmic landing page |
| [`GLM_5.2/`](./GLM_5.2) | GLM 5.2 | `aurora.html` (~18 KB) | **Aurora — A Page Made of Light** |
| [`MiniMax M3/`](./MiniMax%20M3) | MiniMax M3 | `lumen.html` (~32 KB) + `borealis.html` (~22 KB) | **Lumen** (light/time/solitude scroll) + **Borealis** (northern lights scene) |

> Note: MiniMax M3 was the only model that shipped **two** pages from a single prompt. Everyone else produced one.

---

## What each model built

### DeepSeek v4 Flash — *Ephemeral* ([folder](./DeepSeek-v4-Flash) · [html](./DeepSeek-v4-Flash/beautiful.html) · [video](./DeepSeek-v4-Flash/video.mp4))
A dark, ethereal landing page on a `#0a0a0f` background. The most "conventional website" of the three: a hero, scroll-revealed sections, and glassmorphism cards.

- Canvas particle starfield with twinkling, mouse parallax, and occasional shooting stars
- Three slow-drifting blurry gradient orbs + film-grain noise overlay
- `IntersectionObserver` scroll reveals and glass cards that lift on hover
- Inter typography, thin weights, generous letter-spacing
- Zero dependencies (Google Fonts only), fully responsive, ~14 KB

**Reads as:** the safe, polished, "looks like a real startup landing page" answer.

---

### GLM 5.2 — *Aurora* ([folder](./GLM_5.2) · [html](./GLM_5.2/aurora.html) · [video](./GLM_5.2/video.mp4))
A single-file experience built around the idea that *"a page can feel like weather."* One HTML file, zero dependencies beyond two Google Fonts.

- Canvas backdrop of five colored blobs drifting on independent sine paths, composited with `lighter` blending, blurred and saturated via CSS filter → a never-repeating aurora sky
- Six-section scroll narrative: hero, manifesto (gradient-clipped, hue-cycling italic), craft (glass cards with mouse-tracked radial spotlights), play, numbers, footer
- **A real physics toy:** a draggable orb that inherits flick velocity, decays with friction (`*0.96`), springs back to center, and glows proportional to speed
- Count-up stats, shrink-on-scroll nav, SVG fractal-noise grain + vignette
- Fraunces (display serif) + Inter, with `prefers-reduced-motion` support and `Math.max(eps, …)` guards on canvas geometry

**Reads as:** the most *conceptual* answer — atmosphere first, with one genuinely interactive reward (the orb) for the curious.

---

### MiniMax M3 — *Lumen* + *Borealis* ([folder](./MiniMax%20M3) · [lumen](./MiniMax%20M3/lumen.html) · [borealis](./MiniMax%20M3/borealis.html) · [video1](./MiniMax%20M3/video1.mp4) · [video2](./MiniMax%20M3/video2.mp4))
The most ambitious output by file size and feature count — and the only model that returned **two** complete pages.

**`lumen.html` — a meditation on light** ([video1](./MiniMax%20M3/video1.mp4))
A four-section scroll narrative: Light · Time · Solitude · Horizon.
- Live analog clock (hour/minute/second hands with counter-balance), digital readout, live date, and **moon phase** computed from the 2000-01-06 18:14 UTC new-moon epoch
- Ambient aurora background, starfield with mouse-reactive constellations, custom cursor (dot + lagging ring, gold-tinted on hover), scroll progress bar
- CSS-painted glowing moon orb and a setting-sun composition with mirror reflection; closes on a Carl Sagan quote

**`borealis.html` — a meditation on the northern lights** ([video2](./MiniMax%20M3/video2.mp4))
A single, cinematic full-viewport scene — no scrolling. Built from nine layered passes: sky gradient → starfield → four flowing aurora ribbons (HSL green→cyan→blue→violet, each a layered triple-sine, drawn twice for a brighter core, `screen`-blended) → moon with halo and craters → shooting stars → three-layer SVG mountain silhouette → lake with animated ripples → falling snow → vignette + grain.
- **Move the mouse:** aurora ribbons bend toward the cursor; nearby stars light up and connect into constellations
- **Click anywhere:** a shooting star is born at the cursor; auto-spawns every 7–17 s otherwise
- Cormorant Garamond + Inter, `prefers-reduced-motion` respected, DPR clamped to `min(2)` for crisp-but-cheap Retina rendering

**Reads as:** the "go big" answer — most code, most canvas, most interactivity, most willing to interpret "beautiful" as "build a small artwork."

---

## How to view

No build step, no server required. Each HTML file is fully self-contained (the only network request is Google Fonts).

```bash
# open any file directly
xdg-open DeepSeek-v4-Flash/beautiful.html     # Linux
open     DeepSeek-v4-Flash/beautiful.html     # macOS
start    DeepSeek-v4-Flash/beautiful.html     # Windows

# or serve the whole repo locally
python3 -m http.server 8000
# then visit http://localhost:8000/
```

For the cleanest experience, view full-screen on a dark-themed display.

---

## How to read this comparison

- The **videos** are the point of the repo: the HTML is what the model wrote, the video is what you actually see when you open it. Judge with your eyes, not the source.
- Each model folder also contains its own `README.md` written from that model's perspective (preserved as-is), which is itself a small piece of the comparison — note how differently each model chose to describe its own work.
- Everything was generated in a single shot from the same one-line prompt. No editing, no iteration, no cherry-picking.

## Repo layout

```
.
├── README.md                     # this file
├── DeepSeek-v4-Flash/
│   ├── beautiful.html
│   ├── README.md
│   └── video.mp4
├── GLM_5.2/
│   ├── aurora.html
│   ├── README.md
│   └── video.mp4
└── MiniMax M3/
    ├── lumen.html
    ├── borealis.html
    ├── README.md
    ├── video1.mp4
    └── video2.mp4
```

## License

MIT — the HTML output is yours to use; the videos are screen recordings of this comparison.
