# Atlas · Interactive Case Study Globe

An open-source portfolio component:
**5 fanned cards × a half-dome globe that rotates to the active case's longitude**.

Built end-to-end in one evening with [Claude](https://claude.ai) — pure **vanilla JavaScript + SVG + CSS**, **0 framework dependency**, single HTML file.

> [Live demo →](https://hiamberhuang.github.io/atlas-experience-demo/)
> Used in production at [amberhuang.world](https://amberhuang.world) · Experience section.

## Demo

<p align="center">
  <video src="demo.mov" autoplay loop muted playsinline width="720" controls>
    Your browser does not support inline video — <a href="demo.mov">download the demo</a>.
  </video>
</p>

> **Heads-up for GitHub viewers:** if the video doesn't auto-play inline on github.com, click [demo.mov](demo.mov) to download. Most modern browsers (Chrome / Safari / Firefox) play QuickTime `.mov` natively; some Linux setups may need to download.

---

## What it does

- **Fanned cards** — 5 case cards arranged in a perspective fan; the active card scales up; click side cards to bring them center; click the active card to flip and reveal full project details.
- **Half-dome globe** — projects cities onto an ellipsoidal half-dome view. When you switch cases, the dome **smoothly rotates** so the active city sits front-center.
- **Live equator readout** — longitude ticks redraw every frame; cities on the back side fade gracefully.
- **Keyboard nav** — `←` `→` to switch, `space` to flip.

## Why I built it

I needed a portfolio Experience section that didn't feel like another timeline. Most "I worked in 5 cities" sections are 5 boring boxes. I wanted the **rotation of the dome** to literally show me crossing oceans between cases — and the **fanned cards** to give that "tarot reveal" quality when you tap one.

The whole thing is **one HTML file**:
- ~600 lines including 5 cards × full case data + a full ellipsoidal projection + animation loop
- No build step, no npm, no framework
- Renders on any browser, including the cheap shared hosting `amberhuang.world` runs on

## How it was built

Drafted the entire architecture with **Claude** in a single conversation:

1. **Concept** — described the visual ("5 fanned cards + a half-globe that rotates to the active city").
2. **Math** — Claude derived the ellipsoidal projection formulas (cosine-of-latitude × sine-of-Δlongitude, back-face culling via `cos × cos`).
3. **DOM choreography** — slot positions, fan transforms, flip animation.
4. **SVG redraw loop** — meridians, equator ticks, city fades — all recomputed each frame on the `centerLon` state.
5. **Polish** — keyboard nav, halo pulse animation, font system, color palette.

Total time: **one evening**. The cost of the iteration was lower than the cost of "should I use D3 or globe.gl?" deliberation.

## How to use it

Just open `index.html` in any browser. To embed in your own site:

```html
<iframe src="https://hiamberhuang.github.io/atlas-experience-demo/" width="100%" height="800" frameborder="0"></iframe>
```

Or copy the file and replace the `cities` array with your own data:

```js
const cities = [
  { id: 'sf', place: 'San Francisco', country: 'USA',
    lat: 37.77, lon: -122.42,
    tag: 'A · Where it began',
    proj: 'Project Name', sub: 'One-line subhead',
    role: 'Your role', year: '2024 · 6 wk', team: '4 designers',
    kpi: '+38% retail signups',
    body: 'Long-form description of the case.' },
  // ...add more
];
```

## Customization knobs

In the CSS `:root`:
```css
--violet: #5B21B6;   /* accent color */
--bg: #FAF9F7;       /* paper background */
--ink: #0F1419;      /* text */
```

In the JS:
```js
const RX = 420;  // horizontal radius of the half-dome
const RY = 230;  // vertical radius (flatter = wider dome)
```

Animation timings live in the `transition:` declarations of `.card`, `.card-flip`, `.face`, and the `rotateTo` function's `dur` calculation.

## License

MIT — clone it, fork it, ship it. Just don't repackage and resell as-is.

If you build something with it, I'd love to see — drop a note at [hi@amberhuang.world](mailto:hi@amberhuang.world) or [@hiamberhuang on GitHub](https://github.com/hiamberhuang).

---

**Built by [Amber Huang](https://amberhuang.world)** · Brand × Creator × AI · Shanghai 2026
