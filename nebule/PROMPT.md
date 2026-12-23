# Nébule: recreation prompt

A recreation brief for "Nébule Parfums", an Emp0 web-design showcase. The page is a sample perfumer in Grasse, built as one static page with a WebGL ink-in-water background and a 3D glass bottle that refracts the ink.

Live page: https://emp0-landing.vercel.app/services/web-design/nebule

Paste everything below the line into the model.

---

Build "Nébule Parfums", a single-page website for a fictional perfumer in Grasse. Match the specification below exactly: every number, colour, string and timing is taken from the reference build. Where something is not specified, choose the simplest option that keeps the specified behaviour.

## 1. Deliverable and tech constraints

- Deliver one file, `index.html`. There is no build step and there are no local asset files. Put all CSS in one `<style>` block in the head and all application code in one `<script type="module">` at the end of `<body>`.
- Head, in this order:
  - `<meta charset="utf-8">`
  - `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`
  - `<title>Nébule Parfums</title>`
  - `<meta name="description" content="Perfume made in small batches in Grasse. A sample business by Emp0.">`
  - `<meta name="theme-color" content="#f3eee6">`
  - A favicon as an inline SVG data URI. Decoded, it is `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><rect x="5" y="8" width="14" height="14" rx="3" fill="#c8325a"/><rect x="9" y="2" width="6" height="5" fill="#1d1a17"/></svg>` (a rose bottle with a dark cap).
  - Preconnects to `https://fonts.googleapis.com`, `https://fonts.gstatic.com` (crossorigin) and `https://dl.polyhaven.org` (crossorigin).
  - The Google Fonts stylesheet (section 3), then the `<style>` block.
- Classic scripts, loaded in the head after the style block. They provide the globals `gsap`, `ScrollTrigger` and `Lenis`.
  - `https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js`
  - `https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/ScrollTrigger.min.js`
  - `https://cdn.jsdelivr.net/npm/lenis@1.1.13/dist/lenis.min.js`
- Import map, verbatim:
  ```html
  <script type="importmap">
  { "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/"
  } }
  </script>
  ```
- Module imports: `* as THREE` from `three`; `RGBELoader` from `three/addons/loaders/RGBELoader.js`; `RoomEnvironment` from `three/addons/environments/RoomEnvironment.js`; `RoundedBoxGeometry` from `three/addons/geometries/RoundedBoxGeometry.js`.
- External assets (there are no others: no images, video or audio):
  - Fonts: Bodoni Moda and Albert Sans from Google Fonts. Both are SIL Open Font License families.
  - Studio HDRI: `https://dl.polyhaven.org/file/ph-assets/HDRIs/hdr/1k/studio_small_09_1k.hdr` (Poly Haven "studio_small_09", 1k, CC0). Credit it in the footer as "Poly Haven (CC0)".

## 2. Concept

Nébule is a small perfume house in Grasse. The whole viewport is a sheet of warm paper-coloured water, and each perfume note (bergamot, rose, oud and so on) is a coloured ink. Inks drip in from the top edge as falling streams and spread in a real-time fluid simulation. Moving the mouse or a finger stirs the water and trails ink in the current section's note colours. A glass perfume bottle floats in front of the water: the glass refracts the ink, the liquid inside shows the ink through a tint, and a paper label names the perfume. As the visitor scrolls, the bottle glides to a new pose for each section, and its label, liquid colour and the dripping inks change to match that section, the hovered perfume or the visitor's own blend.

## 3. Art direction

### Tokens (verbatim)

```css
:root {
  --paper: #f3eee6;
  --ink: #1c1916;
  --ink-2: rgba(28, 25, 22, .66);
  --ink-3: rgba(28, 25, 22, .4);
  --line: rgba(28, 25, 22, .15);
  --rose: #b8304f;
  --display: "Bodoni Moda", "Didot", serif;
  --sans: "Albert Sans", system-ui, sans-serif;
  --gutter: clamp(16px, 4.5vw, 76px);
  --ease: cubic-bezier(.16, 1, .3, 1);
}
```

### Fonts

- Stylesheet URL, exact: `https://fonts.googleapis.com/css2?family=Bodoni+Moda:ital,opsz,wght@0,6..96,400..700;1,6..96,400..700&family=Albert+Sans:wght@400;500;600&display=swap`
- Bodoni Moda (display): roman and italic, optical size axis 6–96, weight 400–700. Albert Sans (body): weights 400, 500 and 600.
- `h1, h2, h3`: `var(--display)`, weight 400, margin 0, `font-optical-sizing: auto`. The hero h1 also sets `font-variation-settings: "opsz" 96`. `em` is italic. Every `em` inside the hero h1 and the h2s of the tiers, collection and compose is `color: var(--rose)`.

### Base

- `* { box-sizing: border-box }`. `html` background `var(--paper)`. `body`: margin 0, background transparent, colour `var(--ink)`, `var(--sans)`, 16px, line-height 1.55, `-webkit-font-smoothing: antialiased`, `overflow-x: hidden`. `body.loading { overflow: hidden }` (the body starts with class `loading`).
- Links inherit colour with no underline. Buttons and inputs inherit font and colour. Buttons have no background, border or padding, and `cursor: pointer`.
- `:focus-visible { outline: 1.5px solid var(--ink); outline-offset: 3px; border-radius: 4px; }`
- Lenis CSS: `html.lenis, html.lenis body { height: auto; }` and `.lenis.lenis-smooth { scroll-behavior: auto !important; }`.
- `.mask { display: block; overflow: hidden; padding-bottom: .1em; margin-bottom: -.1em; }` and `.mask > span { display: inline-block; will-change: transform; }`. This is the line-reveal wrapper.
- `.label`: 11.5px, weight 600, letter-spacing .2em, uppercase, `var(--ink-2)`.
- `.frost`: `background: rgba(243, 238, 230, .62); backdrop-filter: blur(18px) saturate(120%)` (with the `-webkit-` prefix too).
- Easing: CSS transitions use `var(--ease)` = `cubic-bezier(.16, 1, .3, 1)`. GSAP uses `expo.out` for reveals and `power2.out`, `power2.in` and `power2.inOut` in the loader.

### Key sizes

| Element | Size |
|---|---|
| Hero h1 | `clamp(54px, 8.4vw, 150px)`, line-height .9, letter-spacing -0.03em, max-width 9.5ch |
| Tier h2 | `clamp(44px, 5vw, 86px)`, line-height .95, letter-spacing -0.02em, margin-bottom 22px |
| Note words | `clamp(28px, 2.6vw, 42px)`, display font, line-height 1.15 |
| Collection h2 | `clamp(56px, 7.4vw, 128px)`, line-height .9, letter-spacing -0.025em |
| Perfume name h3 | `clamp(38px, 3.6vw, 62px)`, line-height 1, letter-spacing -0.02em |
| Compose h2 | `clamp(50px, 5.6vw, 96px)`, line-height .92, letter-spacing -0.025em, margin 18px 0 18px |
| Compose card padding | `clamp(24px, 3vw, 44px)`, radius 6px |
| Loader word | `clamp(28px, 4vw, 44px)`, letter-spacing .34em, padding-left .34em |
| Footer giant word | 17vw, line-height .8, letter-spacing .02em |
| Hero bottom padding | `clamp(40px, 8vh, 90px)` |

## 4. Page structure, in order

Stacking: `<canvas id="gl" aria-hidden="true">` is `position: fixed; inset: 0; width: 100%; height: 100%; display: block; z-index: 0`. `main` and `footer` are `position: relative; z-index: 2`. The nav has z-index 20, the toast 30, the `?fps` overlay 99 and the loader 100.

### 4.1 Loader

- `div.loader#loader` (aria-hidden): fixed, `inset: 0`, background paper, `display: grid; place-items: center`.
- Inside it, `.loader-in` is a flex column with `align-items: center` and gap 20px, holding:
  - `.loader-word`: the display font, `display: flex`, with six spans `N` `É` `B` `U` `L` `E`. Each span starts at opacity 0.
  - `.loader-line`: 120px × 1px, background `var(--line)`, overflow hidden. It contains `<i id="loader-bar">`, absolutely filling the line, background `var(--ink)`, `transform: scaleX(0)`, `transform-origin: left`.

### 4.2 Nav

- `header.nav#nav`: fixed to the top (`top: 0; left: 0; right: 0`), flex with `align-items: center` and space-between, gap 20px, padding `24px var(--gutter)`, `transition: transform .7s var(--ease)`. `.nav.hide { transform: translateY(-120%) }`.
- `a.wordmark` (href `#top`), text "Nébule": display font, 20px, letter-spacing .38em, uppercase, weight 500.
- `nav.nav-links`: flex, `align-items: center`, gap 30px, 13.5px. It holds three links (`position: relative`) in `var(--ink-2)` that turn `var(--ink)` on hover (`transition: color .3s`): "The notes" → `#notes`, "Collection" → `#collection` and "Make your own" → `#compose`. Then `a.bag` (href `#collection`), "Bag <b id="bag-n">0</b>": an inline-flex pill with `align-items: center`, gap 10px, padding 9px 18px, a 1px solid ink border and radius 999px. The `b` is weight 600, min-width 1ch, centred.

### 4.3 Hero

- `main#top` wraps sections 4.3 to 4.6.
- `section.hero` with `data-state="hero"` and `data-notes="rose,iris,bergamot,amber"`. Styles: `min-height: 100svh`, `position: relative` (needed for the narrow layout, where the hero foot is absolutely positioned), a flex column with `justify-content: flex-end`, padding `130px var(--gutter) clamp(40px, 8vh, 90px)`, `pointer-events: none`.
- `.label`, flex with `align-items: center`, gap 14px and margin-bottom 26px. Its `::before` is a 30px × 1px line in currentColor. The text sits in `<span class="mask"><span>Parfumerie · Grasse</span></span>`.
- The `h1` has three mask lines: "Perfume," / "*slowly* made" / "in Grasse.". Only "slowly" is an `em`, so it is italic and rose.
- `.hero-foot`: flex with space-between, `align-items: end`, gap 24px, margin-top 34px.
  - `p.fade`, margin 0, max-width 24rem, 16px, ink-2: "Every colour in the water is one of our notes. Move through it to stir them together."
  - `div.stir.fade`: flex, `align-items: center`, gap 12px, 12px, letter-spacing .16em, uppercase, ink-2. It holds a 38×38 px SVG (`viewBox="0 0 38 38" fill="none" stroke="currentColor" stroke-width="1.1"`) containing `<circle cx="19" cy="19" r="18" opacity=".35"/>` and `<path d="M10 21c4-8 10 3 18-5"/>`, then `<span>Move to stir</span>`. The path has `stroke-dasharray: 40` and `animation: stir 3.2s var(--ease) infinite`, with keyframes `0% { stroke-dashoffset: 40 } 60%, 100% { stroke-dashoffset: 0 }`.

### 4.4 Notes

- `section.notes#notes`: `position: relative`, a two-column grid (`minmax(0,1fr) minmax(0,1fr)`), padding `10vh var(--gutter) 0`. `.rail` sits in column 2; the left column is left empty for the bottle.
- `.rail` holds three `.tier` blocks. Each is `min-height: 92svh`, a flex column centred vertically, padding `8vh 0`, and carries `data-state="notes"`, `data-notes` and `data-tint`. Inside each is `.tier-inner`, containing:
  - `.tier-head` (flex, baseline, gap 18px, margin-bottom 26px): `span.n` (display, 15px, italic, ink-3) and `span.label`.
  - `h2`, then `p` (margin `0 0 34px`, ink-2, max-width 29rem, 16px).
  - `div.note-words[data-tier]`, filled from NOTES.
- Tier copy, verbatim:
  1. `data-notes="bergamot,pepper,neroli,cardamom" data-tint="top"`. `n`: "i.", label: "Top notes · the first ten minutes". h2: "What you smell *first.*" (em on "first."). p: "The bright, light oils you notice when you spray. They are gone within the hour, so we use them to say hello."
  2. `data-notes="rose,iris,fig,jasmine" data-tint="heart"`. `n`: "ii.", label: "Heart notes · the next few hours". h2: "What people *notice* on you." p: "Flowers and green leaves, distilled in the valley below the workshop from crops we buy by the field."
  3. `data-notes="vetiver,sandalwood,amber,oud" data-tint="base"`. `n`: "iii.", label: "Base notes · the next morning". h2: "What is *still there* tomorrow." p: "Woods, resins and roots. Heavy molecules that evaporate slowly and hold everything else down."
- Note words: for every NOTES entry whose `tier` matches `data-tier`, in object order, add `<button data-drop="KEY"><i style="background:COLOR"></i>NAME<small>D</small></button>`.
  - Container: flex, wrap, gap `6px 0`.
  - Button: inline-flex, baseline, gap 12px, padding-right 22px, `transition: opacity .4s`, left-aligned text.
  - `i`: a .32em × .32em round dot, `flex: none`, `translateY(-.12em)`, `transition: transform .5s var(--ease)`.
  - `small`: sans, 12px, letter-spacing .06em, ink-3, `translateY(-.9em)`.
  - While the container is hovered, all buttons go to opacity .35 and the hovered one returns to 1. The hovered dot scales to 1.5 (keeping the translateY).

### 4.5 Collection

- `section.collection#collection` with `data-state="collection"` and `data-notes="fig,iris,amber"`. Styles: padding `18vh var(--gutter) 14vh`, a two-column grid, gap 40px.
- `.head` spans both columns: flex, space-between, `align-items: end`, gap 24px, margin-bottom 6vh.
  - h2 has two mask lines: "The" / "*collection.*" (the whole second line is the em).
  - `p` (max-width 23rem, ink-2, margin `0 0 .6em`): "Three perfumes, each made in batches of 400 bottles. When a batch is gone, the next one takes about two months."
- `div.perfumes#perfumes` (column 1, border-top 1px line) holds one `article.perfume` per PERFUMES entry. The first starts with class `on`. Markup:
  ```html
  <div class="perfume-top"><h3>NAME</h3><span class="price">€PRICE<small>50 ml</small></span></div>
  <div class="tri"><span><i style="background:NOTECOLOR"></i>NOTENAME</span> ×3</div>
  <div class="more"><div><p>TEXT</p><button class="btn" type="button">Add to bag</button></div></div>
  ```
  - `.perfume`: border-bottom 1px line, padding 26px 0, pointer cursor.
  - `.perfume-top`: flex, baseline, space-between, gap 18px.
  - h3 transition: `transform .6s var(--ease), color .4s`. Not `.on`: colour ink-3. `.on`: `translateX(16px)`.
  - `.price`: display font, 24px, no wrap. Its `small` is sans, 12px, ink-3, margin-left 6px.
  - `.tri`: flex, gap 18px, wrap, margin-top 10px, 13.5px, ink-2. Each span is inline-flex with `align-items: center`, gap 8px and a 9px round dot.
  - `.more`: `display: grid; grid-template-rows: 0fr; transition: grid-template-rows .7s var(--ease)`. The inner div has overflow hidden. `.on .more` is `1fr`. Its `p`: margin 16px 0, max-width 30rem, ink-2, 15px.
- `.btn`: inline-flex, centred, gap 10px, padding 12px 22px, radius 999px, 1px ink border, 14px, weight 500, `transition: background .3s, color .3s`. Hover, and `.btn.solid`, fill ink with paper text. `.btn.solid:hover` reverts to transparent with ink text.

### 4.6 Make your own

- `section.compose#compose` with `data-state="compose"` and `data-notes="mine"`. Styles: padding `16vh var(--gutter) 14vh`, a two-column grid, gap 40px. `div.card.frost#card` sits in column 1.
- Card contents, in order:
  - `div.label`: "Make your own".
  - h2: "Choose *three* notes."
  - `p` (ink-2, max-width 28rem, margin `0 0 30px`): "We blend them at the workshop and send you three 5 ml samples to wear for a week. If you like it, we make the full bottle."
  - Three `.pick` blocks (padding 18px 0, border-top line), each with `<h4>Top <span id="pk-top"></span></h4>` then `<div class="chips" data-pick="top">`, and the same for "Heart"/`heart` and "Base"/`base`.
    - h4: margin `0 0 12px`, flex space-between, weight 600, 11px, letter-spacing .2em, uppercase, ink-2, sans (h4 is not a display heading).
    - h4 span: weight 400, letter-spacing .04em, no transform, 12.5px, ink-3. It shows the chosen note's name.
  - `.namefield` (flex column, gap 6px, padding 18px 0, border-top line): `<label for="blend-name">Name on the label</label>` and `<input id="blend-name" maxlength="16" placeholder="Your blend" autocomplete="off">`.
  - `.summary` (padding-top 18px, border-top line), containing:
    - `p.char#my-char`: display italic, 22px, line-height 1.25, margin `0 0 20px`.
    - `form.order#order`: a grid with columns `1fr auto`, gap 14px, `align-items: end`. It holds `.f` (flex column, gap 4px) with `<label for="email">Email for the sample set</label>` and `<input id="email" type="email" autocomplete="email" required placeholder="you@example.com">`, then `<button class="btn solid" type="submit">Order samples · €38</button>`.
    - `div.ordered` (`aria-live="polite"`, hidden by default) holding `p#ordered-text` and `<p>On a real site this would go to checkout. This is a demo, so nothing was ordered.</p>`. Both p have margin `0 0 8px` and ink-2. `.card.done` hides `.order` and shows `.ordered`.
- Chip: inline-flex, `align-items: center`, gap 9px, padding `9px 16px 9px 12px`, radius 999px, 1px line border, 14.5px, `transition: border-color .3s, background .3s, color .3s`, with a 10px round colour dot. On hover the border is ink-3. With `aria-pressed="true"` the border and background are ink and the text is paper. The chips container is flex, wrap, gap 8px.
- Labels (namefield and order): weight 600, 11px, letter-spacing .2em, uppercase, ink-2.
- Inputs: no background, no border except a 1px line border-bottom, padding 10px 0, radius 0, `transition: border-color .3s`. On focus there is no outline and the border becomes ink. The name input is display font 26px; the email input is sans 17px.

### 4.7 Footer and toast

- `footer` with `data-state="footer"` and `data-notes="rose,amber,iris"`. Styles: padding `14vh var(--gutter) 30px`, overflow hidden.
- `div.giant#giant` (aria-hidden) holds six spans `N` `É` `B` `U` `L` `E`, each inline-block. Container: display font, 17vw, line-height .8, letter-spacing .02em, margin `0 0 3vw -0.03em`, flex, space-between.
- `.foot`: flex, space-between, gap 16px, wrap, padding-top 22px, border-top line, 13px, ink-2. Two spans:
  - "Nébule is a sample business. Emp0 made this site to show our web design work; the perfumes and prices are not real."
  - "Studio light: Poly Haven (CC0) · <a href="https://emp0.com">Made by Emp0</a>"
- `div.toast#toast`, placed after the footer: fixed, z 30, `left: 50%`, `bottom: 24px`, `transform: translate(-50%, 20px)`, opacity 0, padding 13px 20px, radius 999px, ink background, paper text, 14px, no wrap, `pointer-events: none`, `transition: opacity .3s, transform .5s var(--ease)`. `.toast.on` has opacity 1 and `translate(-50%, 0)`. `toast(msg)` sets the text, adds `on` and removes it after 2800 ms (restarting the timer on each call).

### 4.8 Data (verbatim)

```js
const NOTES = {
  bergamot: { name: 'Bergamot', tier: 'top', color: '#d1bd2c', d: 'citrus' },
  pepper: { name: 'Pink pepper', tier: 'top', color: '#e0466f', d: 'spice' },
  neroli: { name: 'Neroli', tier: 'top', color: '#ef9330', d: 'blossom' },
  cardamom: { name: 'Cardamom', tier: 'top', color: '#3ea582', d: 'cool' },
  rose: { name: 'Rose', tier: 'heart', color: '#b8183f', d: 'May rose' },
  iris: { name: 'Iris', tier: 'heart', color: '#5a47c8', d: 'powder' },
  fig: { name: 'Fig leaf', tier: 'heart', color: '#3d8a36', d: 'milky' },
  jasmine: { name: 'Jasmine', tier: 'heart', color: '#e8b52e', d: 'night' },
  vetiver: { name: 'Vetiver', tier: 'base', color: '#4a6226', d: 'smoke' },
  sandalwood: { name: 'Sandalwood', tier: 'base', color: '#a96c34', d: 'cream' },
  amber: { name: 'Amber', tier: 'base', color: '#c4500f', d: 'resin' },
  oud: { name: 'Oud', tier: 'base', color: '#4e1a1f', d: 'dark' },
};
const CHAR = { top: { bergamot: 'fresh', pepper: 'spiced', neroli: 'sunny', cardamom: 'cool' }, heart: { rose: 'floral', iris: 'powdery', fig: 'green', jasmine: 'heady' }, base: { vetiver: 'smoky', sandalwood: 'creamy', amber: 'warm', oud: 'dark' } };
const PERFUMES = [
  { name: 'Figuier', notes: ['cardamom', 'fig', 'sandalwood'], price: 145, text: 'A fig tree in August: the milky sap of a snapped leaf, then warm wood. Our most worn perfume, and the one we wear ourselves.', liquid: '#cbd39a' },
  { name: 'Iris Pluie', notes: ['pepper', 'iris', 'vetiver'], price: 160, text: 'Iris root after rain, with a crack of pink pepper on top and a smoky vetiver finish. Cool, powdery and quiet.', liquid: '#c9bfe0' },
  { name: 'Ambre Salé', notes: ['neroli', 'jasmine', 'amber'], price: 150, text: 'Orange blossom on warm skin, jasmine in the evening, and amber that lasts until the next day. Made for summer nights.', liquid: '#e9a75c' },
];
```

Helpers: `hexRgb(h)` returns `[r, g, b]` in 0–1 straight from the hex (no linearisation); `clamp(v, a, b)`; `mix(a, b, t) = a + (b - a) * t`.

## 5. Fluid simulation (stable fluids as three.js render passes)

- Use the main `THREE.WebGLRenderer` (section 7). All simulation passes share one quad scene: a 2×2 `PlaneGeometry` quad (`frustumCulled = false`) viewed through an `OrthographicCamera(-1, 1, 1, -1, 0, 1)`. Each pass swaps the quad's material, sets the render target and renders. Every pass material is a `THREE.ShaderMaterial` with `depthTest: false` and `depthWrite: false`. The shaders are GLSL1-style (`texture2D`, `gl_FragColor`); three.js converts them for WebGL2.
- Shared vertex shader: `gl_Position = vec4(position.xy, 0., 1.)`, `vUv = uv`, plus the neighbour UVs `vL = vUv - (texel.x, 0)`, `vR = vUv + (texel.x, 0)`, `vT = vUv + (0, texel.y)` and `vB = vUv - (0, texel.y)`. `uniform vec2 texel` is set per pass to `(1/width, 1/height)` of the grid named in the pass.
- Render targets: `WebGLRenderTarget` with `HalfFloatType`, `RGBAFormat`, `LinearFilter` for min and mag, no depth buffer and `ClampToEdgeWrapping`. Velocity, dye and pressure are double-buffered (read/write with swap). Divergence, curl and display are single.
- Sizes. Take `a = w/h` from the canvas client size (falling back to the window), and define `r(base)`: `lo = round(base)`, `hi = round(base * max(a, 1/a))`, giving `[hi, lo]` if `a > 1`, else `[lo, hi]`.
  - Simulation grid (velocity, divergence, curl, pressure): `r(128)`, which is 128 texels on the short side.
  - Dye: `r(innerWidth < 700 ? 384 : 640)`.
  - Display target: `(dyeW * 1.5 | 0) × (dyeH * 1.5 | 0)`.
  - On window resize, always resize the renderer, but dispose and recreate the simulation targets (which clears the ink) only when the width changes by more than 2px or the height by more than 25% since the last rebuild. That keeps the ink when a phone's address bar slides in or out.
- Splat: `p = vUv - point; p.x *= aspect; out = texture(uT).xyz + exp(-dot(p,p) / radius) * color` (alpha 1). The radius passed to the shader is `radius / 100 * (aspect > 1 ? 1 : 1 / aspect)`. Each call writes velocity (`color = (dx, dy, 0)`) and, if a colour is given, the dye too. The texel uniform is set to the velocity grid for both writes.
- `step(dt)`, passes in this order:
  1. **Curl** of velocity: `L, R` read `.y` at `vL, vR`; `T, B` read `.x` at `vT, vB`; `curl = .5 * (R - L - T + B)`.
  2. **Vorticity confinement**, curl strength **26**:
     ```glsl
     vec2 f = .5 * vec2(abs(T) - abs(B), abs(R) - abs(L));  // T,B,R,L,C read from the curl texture
     f /= length(f) + .0001; f *= curl * C; f.y *= -1.;
     vec2 v = texture2D(uV, vUv).xy + f * dt;
     gl_FragColor = vec4(clamp(v, -1000., 1000.), 0., 1.);
     ```
  3. **Divergence**: `.5 * (R - L + T - B)` (R and L read `.x`, T and B read `.y`). At the borders, reflect: if `vL.x < 0` then `L = -C.x`; if `vR.x > 1` then `R = -C.x`; if `vT.y > 1` then `T = -C.y`; if `vB.y < 0` then `B = -C.y`.
  4. **Clear pressure**: `pressure *= 0.8`.
  5. **Pressure (Jacobi)**, **20 iterations** (12 at the lower quality levels, section 11): `(L + R + B + T - div) * .25`.
  6. **Gradient subtract**: `v - vec2(R - L, T - B)` from pressure, with no 0.5 factor.
  7. **Advect velocity**, dissipation **0.25**.
  8. **Advect dye**, dissipation **0.3**, using the advected velocity from step 7.
  - Advection is the same shader both times. `vTexel` is always the velocity grid's texel:
    ```glsl
    vec2 c = vUv - dt * texture2D(uV, vUv).xy * vTexel;
    vec4 r = texture2D(uS, c) / (1. + dissipation * dt);
    gl_FragColor = vec4(r.rgb, 1.);
    ```

### Absorbance and display

- Ink is stored as absorbance, not colour, so overlapping inks darken and mix subtractively: `absorb(hex, k) = hexRgb(hex).map(c => -Math.log(Math.max(0.04, c)) * k)`.
- The display pass renders the dye into the display target. The texel uniform is the dye grid's (neighbours are one dye texel apart), with `paper = (0.953, 0.933, 0.902)`, `time = seconds`, and `res = (innerWidth, innerHeight)`:
  ```glsl
  float hash(vec2 p){ p = fract(p * vec2(123.34, 456.21)); p += dot(p, p + 45.32); return fract(p.x * p.y); }
  vec3 A = texture2D(uD, vUv).rgb;
  float l = dot(texture2D(uD, vL).rgb, vec3(.33)), r = dot(texture2D(uD, vR).rgb, vec3(.33)),
        t = dot(texture2D(uD, vT).rgb, vec3(.33)), b = dot(texture2D(uD, vB).rgb, vec3(.33));
  float edge = clamp(length(vec2(l - r, t - b)) * 3.2, 0., 1.);      // pigment gathers at cloud edges
  vec3 n = normalize(vec3(l - r, b - t, .28));
  float light = clamp(dot(n, normalize(vec3(-.5, .6, .8))), 0., 1.);
  vec3 col = paper * exp(-A * (1.25 + edge * 1.6));                 // Beer-Lambert on paper
  col += (light - .78) * .14 * smoothstep(0., .5, dot(A, vec3(.33))); // relief where ink is thick
  vec2 q = vUv - .5; q.x *= res.x / res.y;
  col *= 1. - .16 * smoothstep(.35, 1.1, length(q));                // vignette
  col += (hash(gl_FragCoord.xy + fract(time) * 37.) - .5) * .02;     // grain
  gl_FragColor = vec4(col, 1.);
  ```
- None of the simulation shaders include tone-mapping or colour-space chunks. The display texture therefore holds display-referred (sRGB-like) values.

## 6. Drips and stirring

- `active` holds the current note list, starting as `['rose', 'iris', 'bergamot', 'amber']`. Each frame, `list = active || mine()`, where `mine()` is `[pick.top, pick.heart, pick.base]`; this applies in the compose state, where `active` is null.
- `bottleScreenX() = 0.5 + cur.x * 0.5` (0–1 across the screen).
- `dropNote(key, centre)` returns immediately if WebGL2 or the simulation is unavailable. Otherwise it pushes a stream:
  - `x`: if `centre`, `bottleScreenX() + (rand - 0.5) * 0.14`. Otherwise, when `innerWidth > 900`, `0.08 + rand * 0.84`, else `0.1 + rand * 0.8`.
  - `y = 1.02` (just above the top edge, in UV space).
  - `vx = (rand - 0.5) * 0.06`, `vy = -(0.34 + rand * 0.22)`, `life = 0.75 + rand * 0.4` seconds, `wob = rand * 6`.
  - `color = absorb(NOTES[key].color, 0.05)`.
- Per frame, for each stream:
  - `life -= dt`
  - `x += (vx + sin(wob + life * 6) * 0.04) * dt`
  - `y += vy * dt`
  - `vy *= 1 - dt * 0.9`
  - Then `splat(x, y, vx * 260, vy * 360, color, 0.24)`. Remove the stream once `life <= 0`; it still splats on that frame.
- Ambient drip timer: it starts at 1.2 s and counts down by `dt`. At 0 it calls `dropNote(random note from list, Math.random() < 0.5)` and resets to `2.2 + rand * 1.6` s, or a fixed 5 s under reduced motion.
- Stirring: pointer position is normalised to `x = clientX / innerWidth` and `y = 1 - clientY / innerHeight`. Sources are `pointermove` from mouse pointers only, `touchmove` (first touch) and `touchstart` (first touch, which resets the previous point so no jump is splatted). All are passive.
  - Each frame, if the pointer moved and `|dx| + |dy| > 0.0004`, increment `colorI = (colorI + 1) % (list.length * 40)` and call `splat(x, y, dx * 5200, dy * 5200, absorb(NOTES[list[floor(colorI / 40)]].color, 0.014), 0.18)`. Each note colour is used for 40 consecutive stir splats, then the next note in the list takes over.
  - Then set the previous point to the current one (even when under the threshold).
  - The pointer also sets `ptr.tx = x * 2 - 1` and `ptr.ty = y * 2 - 1` for bottle tilt. These are not smoothed.
- Frame order: drip timer → pointer splat → streams → `step(reduced ? dt * 0.4 : dt)` → display → bottle → final render.

## 7. 3D bottle

### Renderer and colour

- `new THREE.WebGLRenderer({ canvas, antialias: true, powerPreference: 'high-performance' })`, inside try/catch. If creation fails or `!renderer.capabilities.isWebGL2`, add class `fallback` to `<html>` (section 11).
- `toneMapping = THREE.AgXToneMapping`, `toneMappingExposure = 1.0`, `autoClear = false`. Each frame: `setRenderTarget(null)`, `clear()`, `render(scene, camera)`.
- Camera: `PerspectiveCamera(28, aspect, 0.1, 100)` at `(0, 0, 14)`, looking down −z. There are no lights; lighting comes only from the environment.
- Environment: load the Poly Haven HDRI with `RGBELoader.loadAsync`, racing a 7000 ms timeout. Convert it with `PMREMGenerator.fromEquirectangular` and dispose the source. On failure or timeout, use `pm.fromScene(new RoomEnvironment(), 0.04)`. Set `scene.environmentIntensity = 1.1` and `scene.environmentRotation.set(0.2, 0.6, 0)`. Do not set `scene.background`.
- The ink background is drawn inside the 3D scene so the transmission pass can refract it. Add a 2×2 plane (`frustumCulled = false`, `renderOrder = -10`) with a ShaderMaterial (`depthWrite: false`, `depthTest: false`, `toneMapped: false`). Its vertex shader is `gl_Position = vec4(position.xy, .9999, 1.)`. Its fragment shader samples the display texture at `vUv`, linearises it with `pow(max(c, 0.), vec3(2.2))` and ends with `#include <colorspace_fragment>`, so three.js re-encodes it to sRGB on screen. The ink therefore shows almost exactly as the display shader computed it (a 2.2 power going in, the sRGB curve going out). In the transmission pre-pass, which renders to a linear target, the glass sees linear values.

### Meshes

Hierarchy: `scene → bottle (Group) → inner (Group) → glass, liquid, collar, cap, label`. `bottle` is the moving node; `inner` has no transform. Constants: `BW = 2.1`, `BH = 2.7`, `BD = 1.25`. The bottle's origin is the base of the glass.

| Mesh | Geometry | Position | Material |
|---|---|---|---|
| Glass | `RoundedBoxGeometry(2.1, 2.7, 1.25, 8, 0.26)` | y = 1.35 | `MeshPhysicalMaterial`: color `0xffffff`, metalness 0, roughness 0.02, transmission 1, thickness 1.6, ior 1.52, specularIntensity 1, envMapIntensity 1.8, attenuationColor `0xe6efe8`, attenuationDistance 9, dispersion 0.25 |
| Liquid | `RoundedBoxGeometry(1.68, 1.78, 0.87, 6, 0.12)` (BW − 0.42, LH = 1.78, BD − 0.38) | y = 0.36 + 0.89 = 1.25 | custom ShaderMaterial (below), `toneMapped: false` |
| Collar | `CylinderGeometry(0.32, 0.36, 0.2, 48)` | y = 2.78 | gold `MeshPhysicalMaterial`: color `0xe0b878`, metalness 1, roughness 0.22 |
| Cap | `RoundedBoxGeometry(1.0, 0.86, 0.86, 6, 0.08)` | y = 3.31 (BH + 0.18 + 0.43) | black lacquer `MeshPhysicalMaterial`: color `0x141210`, roughness 0.16, metalness 0, clearcoat 1, clearcoatRoughness 0.08 |
| Label | `PlaneGeometry(1.24, 0.775)` | (0, 1.28, 0.629) (front face + 0.004) | `MeshStandardMaterial({ map: labelTex, roughness: 0.85 })` |

### Liquid shader

- Uniforms: `uBg` (the display texture), `tint` (a `THREE.Color`, initially `0xe9a1a8`), `res` (the drawing-buffer size, `innerWidth * dpr`, `innerHeight * dpr`, updated on resize) and `halfH = 0.89`.
- The vertex shader passes the view-space normal `vN`, the view vector `vV = -mvPosition.xyz` and the object-space `vY = position.y`.
- `tint` is a `THREE.Color` set from hex strings, so with three.js colour management it holds linear values. It multiplies the sRGB-like texture directly. Keep this as it is; do not "correct" it.

```glsl
vec2 uv = gl_FragCoord.xy / res;
vec3 n = normalize(vN);
uv += n.xy * .05 + vec2(0., (vY / halfH) * -.025);        // lens offset
vec3 c = texture2D(uBg, uv).rgb;
float f = pow(1. - abs(dot(n, normalize(vV))), 3.);         // fresnel rim
float h = vY / halfH;                                        // -1 bottom, 1 surface
vec3 t = mix(vec3(1.), tint, .62 + .22 * (1. - h) * .5);    // deeper tint lower down
vec3 col = c * t * (1.02 - .1 * (1. - h) * .5) + f * .1;
col += smoothstep(.93, .985, h) * .1;                       // meniscus line
gl_FragColor = vec4(pow(max(col, 0.), vec3(2.2)), 1.);
#include <colorspace_fragment>
```

### Label

- Draw on a 1024 × 640 canvas used as a `CanvasTexture` with `colorSpace = SRGBColorSpace` and `anisotropy = 8`. `drawLabel(name, notes)`:
  1. Fill `#f6f1e8`. Stroke a 2px `rgba(28,25,22,.55)` rectangle at `(26, 26, 972, 588)`.
  2. Fill `#1c1916`, `textAlign = 'center'`, default alphabetic baseline.
  3. `"NÉBULE"` in `600 34px "Albert Sans", sans-serif` with `letterSpacing = '14px'` (only if the context supports it), at `(519, 112)`. Reset letterSpacing to `0px`.
  4. The name in `400 Npx "Bodoni Moda", serif`. N starts at 132 and drops by 6 while the measured width is over 884 and N > 50. Draw it at `(512, 350)`.
  5. The note names joined with `' · '`, in `italic 400 38px "Bodoni Moda", serif`, fill `rgba(28,25,22,.7)`, at `(512, 450)`.
  6. `"GRASSE · 50 ML"` in `500 26px "Albert Sans", sans-serif`, letterSpacing `8px`, fill `rgba(28,25,22,.6)`, at `(516, 556)`. Reset letterSpacing.
  7. Set `labelTex.needsUpdate = true`.
- `setBottle(name, notes, liquidHex)` sets `tintTarget` (a `THREE.Color`) to `liquidHex`. It redraws the label only when `name + notes.join()` differs from the last key.

### Bottle content per state

| State | Label name | Label notes | Liquid |
|---|---|---|---|
| hero | "Rose de Mai" | pepper, rose, amber | `#efb2b6` |
| notes (top tier) | "Tête" | first 3 of the tier's `data-notes` | `blendColor` of those 3 |
| notes (heart tier) | "Cœur" | same rule | same rule |
| notes (base tier) | "Fond" | same rule | same rule |
| collection | selected perfume's name | its notes | its `liquid` |
| compose | name input (trimmed) or "Your blend" | `mine()` | `blendColor(mine())` |
| footer | unchanged (keeps the previous label and tint) | | |

- `blendColor(notes)`: take the three notes' sRGB 0–1 values with weights `[0.25, 0.35, 0.4]` in order and sum each channel. Then compute `mix(v, 0.97, 0.55)` (pale, like a tincture), clamp to 0–1, scale by 255, round, and output as a two-digit-hex `#rrggbb`.

### Poses and per-frame motion

`x` and `y` are fractions of the half-view at z = 0, `s` is scale and `ry` is yaw in radians. Use the narrow table when `matchMedia('(max-width: 900px)')` matches and the window is taller than it is wide; otherwise use the wide one. In the narrow hero, when `innerHeight < 700`, use `y: -0.46` and `s: 0.6` instead, so the bottle stays below the headline.

```js
const POSE = {
  wide: { hero: { x: 0.36, y: -0.05, s: 1, ry: -0.5 }, notes: { x: -0.5, y: -0.08, s: 0.92, ry: 0.55 }, collection: { x: 0.5, y: -0.1, s: 0.95, ry: -0.35 }, compose: { x: 0.5, y: -0.08, s: 1.05, ry: -0.2 }, footer: { x: 0.2, y: -1.9, s: 0.8, ry: 0.6 } },
  narrow: { hero: { x: 0.12, y: -0.32, s: 0.72, ry: -0.45 }, notes: { x: 0.0, y: 0.42, s: 0.5, ry: 0.4 }, collection: { x: 0, y: 0.2, s: 0.62, ry: -0.3 }, compose: { x: 0, y: 0.38, s: 0.55, ry: -0.2 }, footer: { x: 0, y: -1.9, s: 0.5, ry: 0.6 } },
};
```

- `cur` starts at `{ x: 0.36, y: -0.05, s: 1, ry: -0.5 }`. Each frame, with `k = 1 - exp(-dt * 2.6)`, move each of x, y, s and ry toward the target pose by `k`, and lerp the liquid tint toward `tintTarget` by the same `k`.
- Half-view: `hh = tan(fov / 2) * 14` and `hw = hh * aspect`.
- `bottle.position = (cur.x * hw, cur.y * hh - BH * 0.55 * cur.s + sin(t * 0.8) * 0.06, 0)`, where t is in seconds.
- `bottle.scale = cur.s`.
- `bottle.rotation = (0.08 - ptr.ty * 0.06, cur.ry + sin(t * 0.35) * 0.16 + ptr.tx * 0.16, sin(t * 0.5) * 0.02)`.

## 8. Interactions

- **Note word click** (a delegated document listener on `[data-drop]`): call `dropNote(key, false)` twice, giving two streams at random x positions.
- **Perfume row:** a mouse `pointerenter` or any click selects that row, unless it is already selected.
  - Selecting a row toggles `.on`, which expands its text and button and shifts its name 16px right.
  - Only if the current state is `collection`, it also calls `setBottle` with that perfume and drops its three notes centred on the bottle, 200 ms apart.
- **Add to bag:** stop propagation, increment the bag count in `#bag-n`, and call toast with `` `${name} is in your bag. This is a demo, so there's no checkout.` ``.
- **Chips:** the default picks are top bergamot, heart iris and base sandalwood. Clicking a chip sets the pick, updates `aria-pressed` across its group, calls `renderMine()` and calls `dropNote(key, true)` twice.
- **`renderMine()`** runs once at start-up and on every chip click and name input. It:
  - writes the three picked note names into `#pk-top`, `#pk-heart` and `#pk-base`;
  - sets `#my-char` to `` `${Cap(c0)} to start, ${c1} in the middle, ${c2} at the end.` `` using CHAR. The default is "Fresh to start, powdery in the middle, creamy at the end.";
  - updates the bottle if the state is `compose`.
- **Order form submit:** prevent default. If the email is empty or invalid, focus it and stop. Otherwise set `#ordered-text` to `` `Three samples of ${name} (${note names joined ', '}) for ${email}.` ``, where name is the trimmed input or lower-case "your blend". Then add `.done` to the card.
- **Anchor links** (`a[href^="#"]`): prevent default and scroll with `lenis.scrollTo(target, { duration: 1.8 })`. `#top` scrolls to 0. Without Lenis, use `scrollTo(0, 0)` or `scrollIntoView()`.
- **Nav hide:** a ScrollTrigger from 0 to `'max'`. Its onUpdate adds `.hide` when scrolling down past 400 px and removes it when scrolling up or above 400 px.

## 9. Motion

- **Lenis** is only created when reduced motion is off: `new Lenis({ lerp: 0.085, wheelMultiplier: 0.9 })`, `lenis.on('scroll', ScrollTrigger.update)`, `gsap.ticker.add(t => lenis.raf(t * 1000))`, `gsap.ticker.lagSmoothing(0)`. Call `lenis.stop()` until the intro releases it.
- **Section states:** every element with `data-state` (the hero, each of the three tiers, the collection, the compose section and the footer) gets a ScrollTrigger with `start: 'top 55%'` and `end: 'bottom 55%'`. Its `onToggle` calls `enter(sec)` when it becomes active; nothing happens on leave.
  - `enter` sets `state` and sets `active` (`null` when `data-notes="mine"`) and applies the bottle content table.
  - If the note list or the state changed (compare with `String(array)`), it drops each note in the new list (or `mine()`) at `i * 260` ms, centred on even indices.
- **Scroll animations:**
  - `.hero h1, .hero .label` → `yPercent: -18`, `opacity: 0`, `ease: 'none'`. Scrubbed (`scrub: true`), trigger `.hero`, start `top top`, end `bottom 30%`.
  - Each `.tier-inner`: its children `from` `y: 40`, `opacity: 0`, duration 1.2, stagger 0.08, `expo.out`. Trigger is the tier-inner, start `top 75%`.
  - `.collection h2 .mask > span`: each `from` `yPercent: 115`, duration 1.3, `expo.out`. Trigger `.collection h2`, start `top 85%`.
  - `.perfume`: `from` `y: 30`, `opacity: 0`, duration 1.1, stagger 0.1, `expo.out`. Trigger `#perfumes`, start `top 85%`.
  - `.compose .card > *`: `from` `y: 26`, `opacity: 0`, duration 1.1, stagger 0.06, `expo.out`. Trigger `#card`, start `top 80%`.
  - `#giant span`: `from` `yPercent: 100`, `opacity: 0`, duration 1.5, stagger 0.07, `expo.out`. Trigger `footer`, start `top 85%`.
- **Initial sets:**
  - `.hero .mask > span` gets `yPercent: 115`. This includes the hero label line.
  - `.fade` gets `opacity: 0, y: 12`.
  - `#nav` gets `opacity: 0`.
  - Loader letters fade in: `opacity: 1`, duration 0.9, stagger 0.08, `power2.out`.
  - The loader bar tweens to each value with `scaleX`, duration 0.7, `power2.out`: 0.2 immediately, 0.7 after the environment is ready and 1 after precompiling.
- **Boot:**
  1. If not WebGL2, run the intro at once.
  2. Otherwise resize, create the simulation, add the resize listener and load the environment.
  3. Set the bar to 0.7.
  4. Await `document.fonts.ready`, raced against 2500 ms, so the label canvas uses the web fonts.
  5. Set the hero bottle, and copy the tint immediately rather than lerping.
  6. Precompile (section 11), then set the bar to 1 and start the rAF loop.
  7. Schedule five drops, `['rose', 'iris', 'bergamot', 'amber', 'pepper']`, at `300 + i * 380` ms, centred on even indices.
  8. After 700 ms, run the intro.
- **Intro timeline:**
  - `.loader-in` → `opacity: 0`, `y: -10`, duration 0.6, `power2.in`.
  - `#loader` → `opacity: 0`, duration 1.2, `power2.inOut`, at `'-=0.1'`.
  - A callback at `'-=0.9'` removes `body.loading` and starts Lenis.
  - `.hero .mask > span` → `yPercent: 0`, duration 1.5, stagger 0.09, `expo.out`, at `'-=0.8'`.
  - `.fade` → `opacity: 1, y: 0`, duration 1.2, stagger 0.1, `expo.out`, at `'-=1.1'`.
  - `#nav` → `opacity: 1`, duration 1, at `'-=1.2'`.
  - Finally set `#loader` to `display: none`.

## 10. Responsive behaviour

- **≤ 900px** (CSS media query and the JS `narrowQ`; the bottle's narrow poses also need a window taller than wide). Single columns are `minmax(0, 1fr)`:
  - Nav text links are hidden; only the bag pill stays.
  - Hero: `justify-content: flex-start`, padding-top 104px, h1 `clamp(48px, 13.5vw, 84px)`.
  - `.hero-foot` is absolutely positioned at `left/right: var(--gutter)`, `bottom: 26px`, margin 0. Its p is 14.5px with max-width 15rem. The "Move to stir" text is hidden; the icon stays.
  - Notes: one column, padding-top 0. Tiers have `min-height: 0` and padding `26vh 0 8vh`. `.tier-inner` becomes a frosted panel: padding 22px, radius 6px, `rgba(243, 238, 230, .66)`, `blur(16px)`.
  - Collection and compose: one column. Collection padding-top 12vh; `.head` stacks as a column aligned to the start. `.perfumes` gets margin-top 34vh, padding `0 18px`, radius 6px, `rgba(243, 238, 230, .7)` and `blur(16px)`. The compose card gets margin-top 36vh, so the bottle shows above it. The order form is one column. The name and email inputs are full width with `min-width: 0`, and chips have 11px vertical padding.
  - The bottle uses the narrow pose table (section 7): smaller and roughly centred. It sits above the frosted panels in the notes, collection and compose sections, which is why those panels have large top margins or padding.
- **≤ 520px:** nav padding 16px; wordmark 16px with letter-spacing .3em; bag padding 7px 14px at 13px.
- **≤ 400px:** chips have padding `10px 12px 10px 10px` at 13.5px; perfume prices are 20px. The toast may wrap: `white-space: normal`, `width: max-content`, max-width `calc(100vw - 32px)`, centred text.
- **A phone on its side**, `(max-height: 520px) and (orientation: landscape)`: words on the left, bottle on the right in the hero.
  - Nav vertical padding 12px. Hero: padding `62px var(--gutter) 18px`, `justify-content: flex-start`, label margin 10px, h1 `clamp(36px, 16.5vh, 66px)`. `.hero-foot` is static with a 14px top margin; its p is 13.5px, line-height 1.45, max-width 22rem. `.stir` is hidden.
  - Notes, collection and compose go back to two equal columns, with the rail in column 2 and the collection head across both. Tiers have `min-height: 100svh` and padding 8vh 0; tier h2 38px with a 12px margin, p 14px with 16px, note words 24px. Collection and compose h2 46px. The perfume list and the compose card have no top margin.
- **Touch**, `(hover: none)`: no backdrop blur. `.frost`, `.tier-inner` and `.perfumes` get the solid background `rgba(243, 238, 230, .86)`. Apply this to `.tier-inner` and `.perfumes` only where they are panels (≤ 900px); on wider touch screens they have no panel.
- **JS width checks:**
  - Dye resolution is 384 below 700 px wide and 640 otherwise. It is read only when the targets are created or recreated.
  - Random drip x uses 0.08–0.92 above 900 px and 0.1–0.9 otherwise.

## 11. Performance

- **Pixel ratio:** `dprMax = min(devicePixelRatio, 2)`, starting at `min(dprMax, 1.5)`.
- **Quality governor.** Six levels: pixel ratios .75, 1 and 1.25 with lighter effects, and 1.5, 1.75 and 2 with full effects. Keep those not above `dprMax` (.75 and 1 always). Start at the highest level that is not above the starting ratio. Lighter effects mean 12 pressure iterations instead of 20 and `renderer.transmissionResolutionScale = 0.5` instead of 1. The page starts with full effects, and a level's effects apply from the first change of level.
  - Measure the real time between frames. Skip the first 30 frames, any frame over 150 ms, and 12 frames after each change of level. Judge the average of every 40 frames.
  - Over 20.5 ms: go down one level, and rule out the level that was too slow and any above it, apart from the one second chance below.
  - Under 12.5 ms (screens faster than 60 Hz): go up one level, unless that level has already been too slow.
  - Second chance: stutter while the page loads can cost a level the device could really hold, and on a 60 Hz screen the average never gets under 12.5 ms. So after four averages in a row under 17.6 ms, go up one level, never above the starting one. Each level gets this once; if it is too slow again, it stays ruled out.
  - Phones locked to 30 fps to save battery: if two steps down in a row each fail to make frames more than 7% shorter, and the average is between 30 and 36 ms, go back to the starting level and stop adjusting.
  - `?q=N` in the address holds level N (0 is the lowest; higher numbers are capped at the top level) and turns the governor off.
  - After each change call `resize()`. It sets the pixel ratio and size (`setSize(w, h, false)`), the camera aspect and the liquid's `res`. It does not rebuild the simulation; the full resize listener does both.
- **Precompile behind the loader:** run one `sim.step(0.016)` and `sim.display(0)`, assign the texture to both shaders, call `renderer.compile(scene, camera)` and render one frame to the screen.
- **Pause:** when `document.hidden`, the loop keeps requesting frames but skips all work.
- **WebGL2 fallback:** `html.fallback` hides the canvas. The body background becomes `radial-gradient(60% 50% at 70% 40%, #f0d2d8, transparent 70%), radial-gradient(50% 40% at 85% 75%, #e4dccb, transparent 70%), var(--paper)`. The render loop never starts, so there is no ink and no bottle. All page content and the DOM interactions still work, and `dropNote` returns early.
- **`?fps` overlay:** smooth the frame time as `ftAvg = mix(ftAvg, dt_ms, 0.05)`, starting at 16, with `dt` clamped to 0.033 s. If the URL has an `fps` parameter, append a div styled `position:fixed;left:10px;bottom:10px;z-index:99;font:12px ui-monospace,monospace;color:#060;background:#fffc;padding:6px 8px;border-radius:6px`. Each frame its text is `` `${(1000 / ftAvg).toFixed(0)} fps  ${ftAvg.toFixed(1)} ms  dpr ${dpr}` `` (two spaces between the parts).
- **Long tasks:** a `PerformanceObserver` for `longtask` (buffered, in try/catch) pushes `[round(startTime), round(duration)]` onto `window.__long`.

## 12. Accessibility and honesty

- `<html lang="en">`.
- `aria-hidden="true"` on the canvas, the loader and the giant footer word.
- `aria-pressed` on every chip.
- `aria-live="polite"` on the order confirmation.
- Real `<label for>` on both inputs; the email is `type="email" required` and validity is checked before "ordering".
- Visible `:focus-visible` outline.
- **Reduced motion** (`prefers-reduced-motion: reduce`):
  - no Lenis (native scrolling);
  - the stir icon animation is off;
  - the ambient drip interval is a fixed 5 s;
  - the fluid runs at 0.4× speed.
  - The GSAP reveal and intro animations still run.
- **Honesty:**
  - Nothing is sold or sent.
  - The add-to-bag toast says there is no checkout.
  - The order confirmation says nothing was ordered.
  - The footer says the business, perfumes and prices are not real, and credits the HDRI.

## 13. Acceptance checklist

1. The page is one `index.html` using only the CDN URLs above (gsap 3.12.5, lenis 1.1.13, three 0.170.0), Google Fonts and the Poly Haven HDRI. There are no console errors.
2. The loader spells N É B U L E letter by letter, the bar fills in three steps, and the loader fades out. The hero lines then rise from their masks with "slowly" in italic rose, and the nav fades in.
3. Ink streams fall from the top edge in the section's note colours. Where inks overlap they always get darker, never lighter (absorbances add), and the edges of each cloud are darker than its centre.
4. Moving the mouse stirs visible swirls with vorticity and leaves faint ink that cycles through the section's notes.
5. The glass bottle refracts the ink (transmission with dispersion 0.25). The liquid shows the ink through a tint, with a bright meniscus line near the top. The bottle has a black glossy cap, a gold collar and a paper label.
6. On load the label reads "NÉBULE / Rose de Mai / Pink pepper · Rose · Amber / GRASSE · 50 ML" and the liquid is pink.
7. Scrolling into each tier moves the bottle to the left column (on wide screens) and relabels it "Tête", "Cœur" and "Fond" with that tier's first three notes.
8. In the collection, hovering a row expands it and changes the bottle to that perfume's name, notes and liquid colour, with three centred drips. "Add to bag" increments the nav count and shows the demo toast for about 2.8 s.
9. In "Make your own", chips toggle per tier and the h4 shows the pick. The sentence reads "Fresh to start, powdery in the middle, creamy at the end." by default. Typing a name relabels the bottle live (16 characters at most), and the liquid becomes the pale `blendColor` mix.
10. Submitting a valid email replaces the form with "Three samples of … (…) for …." and the "nothing was ordered" line. An invalid email focuses the field.
11. In the footer the bottle sinks out of view (y −1.9) and the giant NÉBULE letters rise in.
12. At 900 px and below, the nav text links are gone and tiers and the perfume list sit on panels (frosted, or solid on touch screens). In portrait the bottle uses the narrow poses. On a phone held sideways, the hero has its words on the left and the bottle on the right.
13. `?fps` shows the overlay, and under load the dpr steps down towards .75 and does not bounce back. `?q=0` holds the lowest level.
14. With WebGL2 unavailable, the canvas is hidden, the pink and beige gradient fallback shows and all DOM interactions still work.
15. With reduced motion on, there is no smooth scroll, the drips are slower and sparser, and the stir icon is static.
