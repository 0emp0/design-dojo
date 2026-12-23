# Barro Ceramics: recreation prompt

A single-page site for Barro, a sample ceramics studio in Alfama, Lisbon, with a three.js potter's wheel you can shape, glaze and fire. Live: https://emp0-landing.vercel.app/services/web-design/barro

Paste everything below the line into the model.

---

Build the "Barro Ceramics" demo page described below. Reproduce it as exactly as you can: every value given here (colours, sizes, timings, formulas, copy) is taken from the original and should be used as written. Where this prompt quotes copy, use it character for character. The apostrophes are straight (`'`). Keep the "·" (U+00B7) separators, the "−" (U+2212) minus sign on the stepper, the "…" (U+2026) in "Firing…", the "×" (U+00D7) in the fps overlay and the ordinary space before "°C".

## 1. Deliverable and tech constraints

- One static file, `index.html`, with all CSS in a `<style>` block and all page logic in one `<script type="module">`. No build step, no npm, no local asset files. Every texture other than the Poly Haven downloads is generated at runtime on `<canvas>`.
- `<html lang="en">`. Head:
  - `<meta charset="utf-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`
  - `<title>Barro Ceramics</title>`
  - `<meta name="description" content="Pottery classes and a small shop in Alfama, Lisbon. A sample business by Emp0.">`
  - `<meta name="theme-color" content="#16110d">`
  - Favicon as an inline SVG data URI: `viewBox="0 0 24 24"`, one path `M7 3h10c0 4 3 6 3 11a8 8 0 0 1-16 0c0-5 3-7 3-11z` filled `#c0643a` (a pot silhouette).
  - Preconnects: `https://fonts.googleapis.com`, `https://fonts.gstatic.com` (crossorigin), `https://dl.polyhaven.org` (crossorigin).
- Classic scripts in the head, in this order:
  - `https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js`
  - `https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/ScrollTrigger.min.js`
  - `https://cdn.jsdelivr.net/npm/lenis@1.1.13/dist/lenis.min.js`
- Import map, exactly:
  ```html
  <script type="importmap">
  { "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/"
  } }
  </script>
  ```
- Module imports, exactly:
  ```js
  import * as THREE from 'three';
  import { RGBELoader } from 'three/addons/loaders/RGBELoader.js';
  import { RoomEnvironment } from 'three/addons/environments/RoomEnvironment.js';
  import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
  import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
  import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';
  import { OutputPass } from 'three/addons/postprocessing/OutputPass.js';
  ```
- External assets (base `const PH = 'https://dl.polyhaven.org/file/ph-assets/'`). All Poly Haven assets are CC0; the footer credits "Lighting: Poly Haven (CC0)".
  - HDRI: `PH + 'HDRIs/hdr/1k/studio_small_09_1k.hdr'` (Poly Haven "studio_small_09", 1k).
  - `PH + 'Textures/jpg/1k/plastered_wall/plastered_wall_diff_1k.jpg'`
  - `PH + 'Textures/jpg/1k/plastered_wall/plastered_wall_nor_gl_1k.jpg'`
  - `PH + 'Textures/jpg/1k/oak_veneer_01/oak_veneer_01_diff_1k.jpg'`
  - `PH + 'Textures/jpg/1k/oak_veneer_01/oak_veneer_01_nor_gl_1k.jpg'`
  - `PH + 'Textures/jpg/1k/oak_veneer_01/oak_veneer_01_rough_1k.jpg'`
  - Fonts from Google Fonts (see section 3). The source file does not state licences for the fonts or libraries; Instrument Serif and Geist are served by Google Fonts under the SIL Open Font License, three.js and Lenis are MIT, GSAP 3.12.5 is under GreenSock's standard no-charge licence.
- Every asset load must fail soft: if the HDRI fails, fall back to `pmrem.fromScene(new RoomEnvironment(), 0.04).texture`; if a texture fails, resolve `null` and keep the flat material colour.

## 2. Concept

Barro is a fictional pottery studio in an old bakery on Rua do Forno, Alfama. The page looks like a dark, warm product-photography studio: a near-black hero with a soft brown light pool behind a potter's wheel, then warm paper-coloured sections, a lit plaster wall with a wooden shelf, and a dark booking section. The signature interaction is the hero: a lump of wet, glossy clay centres itself into a cylinder on a spinning wheel; dragging sideways across the clay pulls the wall in or out at that height (dragging near the rim raises or lowers it), with a boxwood rib following the pointer. You pick one of five glazes and press Fire: the wheel slows, the studio lights dim, the pot glows from dull red to orange with bloom and a counter climbs to 1,260 °C, then it cools to reveal a baked glaze that pools in the throwing-ring troughs, breaks pale on the ridges and stops short of the foot in drips. A product shot of the pot you made then appears in the booking section.

## 3. Art direction

### CSS custom properties (`:root`)

```css
--night: #16110d;   --night-2: #211913;
--paper: #efe7da;   --paper-2: #e5dacb;
--ink: #221a14;     --ink-2: rgba(34, 26, 20, .64);  --ink-3: rgba(34, 26, 20, .38);
--line: rgba(34, 26, 20, .14);
--cream: #f3ead9;   --cream-2: rgba(243, 234, 217, .62);  --cream-3: rgba(243, 234, 217, .34);
--cline: rgba(243, 234, 217, .14);
--terra: #c0643a;
--serif: "Instrument Serif", "Times New Roman", serif;
--sans: "Geist", system-ui, sans-serif;
--gutter: clamp(16px, 4vw, 64px);
--ease: cubic-bezier(.16, 1, .3, 1);
```

Other literal colours used: warm accent `#e7a07a` (hero h1 italic, booking h2 italic, fired tag dot), Fire hover `#d4703f`, tag dot green `#8fc4a0`, hot dot `#ff8a3c`, shelf section background `#d9cdbb`.

### Type

- Stylesheet: `https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Geist:wght@300..600&display=swap`
- Instrument Serif (regular and italic, weight 400 only) for all headings, numbers, prices and the wordmark. Geist (variable 300–600) for everything else.
- `h1, h2, h3`: serif, weight 400, margin 0, `letter-spacing: -0.015em`. `em` is italic.
- Body: `font-size: 16px; line-height: 1.5; -webkit-font-smoothing: antialiased`.
- Key sizes:
  - Hero h1 `clamp(54px, 7.4vw, 128px)`, line-height .92.
  - Section h2 (Classes, On the shelf) `clamp(56px, 8vw, 140px)`, line-height .9.
  - Booking h2 `clamp(64px, 9vw, 160px)`, line-height .88.
  - Manifesto statement `clamp(34px, 4.3vw, 72px)`, line-height 1.04.
  - Fact numbers `clamp(48px, 5vw, 84px)`, line-height 1, `letter-spacing: -0.02em`, tabular numerals.
  - Class row titles `clamp(34px, 3.6vw, 60px)`, line-height 1.
  - Loader mark `clamp(56px, 9vw, 120px)`, line-height 1, `letter-spacing: -0.02em`.
  - Booking done title `clamp(44px, 4.6vw, 72px)`, line-height .95.
  - Footer wordmark `33vw`, line-height .78, `letter-spacing: -0.045em`.
  - Small caps-style labels: 12px, uppercase, letter-spacing .14em (eyebrow, section labels, scroll cue), .12em (form step headers, field labels, visit h4) or .1em (hero tag).

### Surface details

- **Film grain:** at start, fill a 256×256 canvas with random grey pixels (`v = Math.random()*255` for R, G and B, alpha 255) and set `--grain: url(<dataURL>)` on `<html>`. A `.grain` div (`aria-hidden="true"`) is `position: fixed; inset: -50%; width: 200%; height: 200%; pointer-events: none; z-index: 90; opacity: .045; mix-blend-mode: overlay; background-image: var(--grain)`, animated `grain 1.2s steps(6) infinite` with keyframes `0% translate(0,0)`, `20% (-3%,2%)`, `40% (2%,-4%)`, `60% (-4%,-1%)`, `80% (3%,3%)`, `100% (0,0)`.
- **Vignette:** there is no separate vignette layer. The dark falloff in the hero comes from the radial gradient on the 3D backdrop plane (section 5).
- **Radii:** pills `999px`; icon buttons and swatches `50%`; booking option cards `10px`; floating class preview `8px`; thumbnails and the "yours" image `6px`; focus ring `6px`.
- **Focus:** `:focus-visible { outline: 2px solid var(--terra); outline-offset: 3px; border-radius: 6px; }`.
- **Easing:** CSS transitions use `var(--ease)`. GSAP uses `expo.out` (reveals), `expo.inOut` (loader wipe), `power2.in/out`, `power3` (cursor follower).
- **Mask reveal helper:** `.mask { display: block; overflow: hidden; padding-bottom: .06em; margin-bottom: -.06em; } .mask > span { display: inline-block; will-change: transform; }`. Headline lines are each wrapped in `<span class="mask"><span>…</span></span>` and slide up from `yPercent: 110`.
- Global: `* { box-sizing: border-box }`, `html { background: var(--night) }`, `body { margin: 0; background: var(--paper); color: var(--ink); overflow-x: hidden }`, `body.loading { overflow: hidden }` (the body starts with class `loading`). Links inherit colour, no underline. Buttons reset (`background: none; border: 0; padding: 0; cursor: pointer`, inherit font and colour). Lenis CSS: `html.lenis, html.lenis body { height: auto; } .lenis.lenis-smooth { scroll-behavior: auto !important; }`.

## 4. Page structure, in order

### 4.1 Loader (`#loader`, `aria-hidden="true"`)

- `position: fixed; inset: 0; z-index: 200; background: var(--night); color: var(--cream); display: grid; place-items: center`.
- Column, gap 18px: mark "Barro" (in a `.mask`); a 1px line `width: min(240px, 50vw)`, background `var(--cline)`, containing an `<i id="loader-bar">` filled `var(--cream)`, `transform-origin: left; transform: scaleX(0)`; a meta row the same width, `space-between`, 12px uppercase `.08em`, `var(--cream-2)`, tabular numerals: "Centring the clay" on the left, a number (`#loader-n`, starts "0") on the right.

### 4.2 Nav (`header.nav#nav`)

- `position: fixed; top: 0; left: 0; right: 0; z-index: 50; padding: 22px var(--gutter)`, flex, space-between, colour `var(--cream)`, transitions `transform .6s var(--ease), color .4s`.
- Left: wordmark link "Barro" to `#top`, serif 30px, line-height 1, `letter-spacing: -0.02em`.
- Right (`nav.nav-links`, gap 34px, 14px): "Classes" → `#classes`, "Shop" → `#shelf`, "Visit" → `#visit`, then a pill button "Book a wheel" → `#visit`.
  - Text links: `opacity: .78`, 1 on hover; a 1px underline at `bottom: -4px` scales from `scaleX(0)` (origin right) to `scaleX(1)` (origin left) over `.5s var(--ease)`.
  - `.btn`: `inline-flex; align-items: center; gap: 10px; padding: 11px 20px; border-radius: 999px; border: 1px solid currentColor; font-size: 14px; font-weight: 500; opacity: 1 !important` (so it does not inherit the links' .78), transitions on background, colour, border-colour `.3s`. Hover on dark: background cream, text night. Hover when `.on-paper`: background ink, text paper.
- `::before` backdrop: `linear-gradient(var(--bgc, rgba(22,17,13,.55)), transparent)`, `opacity: 0` → 1 when `.scrolled` (`.4s`). `.on-paper` sets `color: var(--ink)` and `--bgc: rgba(239,231,218,.85)`. `.hide` sets `transform: translateY(-110%)`.

### 4.3 Hero (`section.hero#hero` inside `<main id="top">`)

- `position: relative; height: 100svh; min-height: 640px; background: var(--night); color: var(--cream); overflow: hidden`.
- `<canvas id="wheel">` fills it (`position: absolute; inset: 0; width/height 100%; display: block; touch-action: pan-y`). `aria-label="A lump of wet clay turning on a potter's wheel. Drag sideways across the clay to shape it, or drag the rim up or down."` Cursor `grab` with `.can-shape`, `grabbing` with `.shaping`.
- **Copy** (`.hero-copy`, `pointer-events: none`): `position: absolute; left: var(--gutter); bottom: clamp(110px, 16vh, 170px); max-width: min(46vw, 720px)`.
  - Eyebrow (12px, uppercase, `.14em`, `var(--cream-2)`, a 28px × 1px line before it, gap 12px, margin-bottom 22px): "Ceramics studio · Alfama, Lisbon"
  - h1, three mask lines: "Made slowly," / "*by hand,* on" / "Rua do Forno." The words "by hand," are an `<em>` coloured `#e7a07a`.
  - Lead (`margin: 26px 0 0; max-width: 25rem; font-size: 16px; line-height: 1.55; color: var(--cream-2)`), one mask line: "Classes and a small shop in an old bakery. **Try the wheel first:** drag across the clay to shape it, choose a glaze, then fire it." The bold part is a `<b>` in `var(--cream)`, weight 500.
- **Status tag** (`#tag`): `position: absolute; top: calc(50% - 26vh); right: calc(var(--gutter) + 2vw)`; column, right-aligned, gap 4px, 12px uppercase `.1em`, `var(--cream-2)`, no pointer events. Line 1: a 6px round dot (`#8fc4a0`, `box-shadow: 0 0 10px #8fc4a0`, margin-right 8px) + `#tag-state` "On the wheel". Line 2: `<b id="tag-glaze">` serif 26px, no uppercase, `var(--cream)`, text "Wet clay". Classes: `.hot` dot `#ff8a3c` with `0 0 12px` glow; `.fired` dot `#e7a07a`, no glow (`.4s` transitions).
- **Hint** (`#hint`): an inline SVG double arrow (`viewBox="0 0 34 18"`, stroke 1.2, path `M1 9h32M5 5 1 9l4 4M29 5l4 4-4 4`, drawn 34×18px) + "Drag across the clay". 13px, `var(--cream-2)`, gap 10px, `white-space: nowrap`, no pointer events. CSS default `left: 50%; bottom: 50%`; JavaScript positions it beside the clay (section 6). `.gone` = opacity 0.
- **Scroll cue**: bottom-left (`left: var(--gutter); bottom: 34px`), 12px uppercase `.14em`, `var(--cream-3)`: a 1px × 34px track (`var(--cline)`) whose `::after` (40% tall, cream) runs `cue 2.2s var(--ease) infinite` from `translateY(-100%)` to `translateY(260%)`, then the word "Scroll".
- **Control bar** (`#bar`): `position: absolute; right: var(--gutter); bottom: 32px`; flex, gap 6px, padding 6px, pill, `background: rgba(28, 21, 16, .62); border: 1px solid var(--cline); backdrop-filter: blur(18px) saturate(140%)` (with `-webkit-` prefix). Three parts:
  1. `.seg` group `aria-label="Start from a shape"`: four 40px round icon buttons (`.shape-btn`, `var(--cream-2)`, hover cream on `rgba(243,234,217,.08)`, pressed = cream background, night icon). Each has `data-shape`, `aria-pressed`, `aria-label` and `title`. SVGs are `viewBox="0 0 20 20"`, stroke 1.3, no fill, drawn 20px:
     - Cylinder (pressed initially): `M5.5 3.5h9v13h-9z`
     - Bowl: `M2.5 6.5h15c0 5-3.4 8-7.5 8s-7.5-3-7.5-8z`
     - Vase: `M7.5 2.5h5M8 2.5c0 3-3.5 4-3.5 8s2.5 7 5.5 7 5.5-3 5.5-7-3.5-5-3.5-8`
     - Bottle: `M8.5 2.5h3v5c2.5 1 4 2.5 4 5v5h-11v-5c0-2.5 1.5-4 4-5z`
  2. `.seg#swatches` `aria-label="Glaze"`, filled from the GLAZES data: one 26px round `.swatch` button per glaze (margin 0 4px), `background: radial-gradient(circle at 35% 30%, ${brk}, ${swatch} 45%, ${pool})`, `box-shadow: inset 0 -5px 8px rgba(0,0,0,.35), inset 0 3px 5px rgba(255,255,255,.35)`, `aria-label="<Name> glaze"`, `title="<Name>"`, `aria-pressed`. Hover `scale(1.12)` (`.4s var(--ease)`). Pressed: an `::after` ring at `inset: -5px`, 1px `var(--cream)` border. Celadon is pressed initially.
  3. Fire button `#fire`: `margin-left: 4px; height: 40px; padding: 0 20px`, pill, `background: var(--terra); color: #fff`, 14px weight 500, gap 8px, nowrap; hover `#d4703f`; `[disabled]` opacity .6, `cursor: progress`. Contents: a 14px flame SVG (`viewBox="0 0 14 14"`, fill currentColor, path `M7 .5c.6 2.4 4.5 4 4.5 8a4.5 4.5 0 0 1-9 0c0-1.8 1-3 1.8-3.6 0 1.4.7 2.3 1.5 2.3C6 5.3 5.6 2.6 7 .5z`) and `<span>Fire<span class="long"> it</span></span>`.
  - `.seg` has `padding: 0 6px; gap: 2px`; `.seg + .seg` has a 1px `var(--cline)` left border.

### 4.4 Manifesto (`section.manifesto`)

- `padding: clamp(110px, 18vh, 200px) var(--gutter) clamp(90px, 14vh, 160px)`; 12-column grid (`repeat(12, minmax(0, 1fr))`), `gap: 0 24px`.
- `.label` "The studio" in columns 1–3 (`grid-column: 1 / 4; margin-top: .9em`): 12px uppercase `.14em`, `var(--ink-3)`, with a 28px × 1px line before it.
- `p.statement#statement` in columns 4–12 (`4 / 13`): "Every pot here starts the same way: a kilo of red Alentejo clay and two wet hands. We teach you to centre it, open it and pull the walls up, and then we *glaze and fire* whatever you make, wobbles included." The words "glaze and fire" are an `<em>` coloured `var(--terra)`. Every word is later wrapped in `span.w` at `opacity: .14` (section 8).
- `.facts` in columns 4–12: three equal columns, gap 24px, `margin-top: clamp(64px, 10vh, 110px)`, 1px `var(--line)` top border. Each `.fact` has `padding-top: 22px`, a serif number `<b data-count>` (initial text "0") and a `<span>` (14.5px, `var(--ink-2)`, `margin-top: 10px`, `max-width: 16rem`):
  - `1260` — "degrees in the kiln, on Thursdays. Stoneware comes out ringing."
  - `6` — "wheels, so a class never has more people than that."
  - `14` — "days from the wheel to your table: trim, bisque, glaze, fire."

### 4.5 Classes (`section.classes#classes`)

- `padding: clamp(60px, 10vh, 120px) var(--gutter) clamp(100px, 16vh, 180px); position: relative`.
- `.sec-top` (flex, `align-items: end`, space-between, gap 24px, `margin-bottom: clamp(36px, 6vh, 64px)`): h2 "Classes" (one mask line) and a `p` (`max-width: 22rem`, 15px, `var(--ink-2)`, `margin: 0 0 .6em`): "Aprons and clay are included. Everything you make is glazed and fired for you, ready to collect two weeks later."
- `#rows` (1px `var(--line)` top border) is built from CLASSES. Each row `.crow` is a grid `70px minmax(0, 1.3fr) minmax(0, 1fr) 130px 120px`, `align-items: center; gap: 24px; padding: 30px 0`, 1px `var(--line)` bottom border, `position: relative`. Row markup:
  ```html
  <span class="n">0${i+1}</span><img class="thumb" alt=""><div><h3>${name}</h3></div>
  <p>${body}<br><span style="color:var(--ink-3)">${meta}</span></p>
  <span class="price">€${price}<small>${unit}</small></span>
  <a class="go" href="#visit" data-class="${id}" aria-label="Book the ${plain}">→ svg</a>
  ```
  - `.n` 13px `var(--ink-3)` tabular. `h3` em is `var(--terra)`. `p` 14.5px `var(--ink-2)`, `max-width: 24rem`. `.price` serif 34px, line-height 1; its `small` is block, sans 12px, `var(--ink-3)`, `margin-top: 6px`, `letter-spacing: .02em`. `.thumb` is `display: none` above 860px.
  - `.go`: 52px circle, `justify-self: end`, 1px `var(--line)` border, arrow SVG 18px (`viewBox="0 0 18 18"`, stroke 1.4, path `M3 9h12M10 4l5 5-5 5`).
  - Hover: `::before` (`position: absolute; inset: 0 calc(var(--gutter) * -1); background: var(--paper-2); z-index: -1`) scales `scaleY(0)` → `scaleY(1)` from the bottom (`.6s var(--ease)`); h3 `translateX(14px)` (`.6s var(--ease)`); `.go` fills ink with paper icon and rotates `-45deg` (colours `.4s`, transform `.6s var(--ease)`). The GSAP from-tween on `.crow` leaves an inline transform, which makes each row its own stacking context so the `z-index: -1` fill sits behind the row content, not behind the page.
- **Floating preview** `#float` (`aria-hidden`, after `#rows`): `position: fixed; left: 0; top: 0; width: 300px; height: 340px; pointer-events: none; z-index: 40; opacity: 0; transform: translate(-50%, -50%) scale(.8)`. Inner `div#float-in` (`inset: 0; border-radius: 8px; overflow: hidden; background: radial-gradient(90% 70% at 50% 35%, #3a2c22, #16110d)`) holds one `<img alt="">` per class (`object-fit: contain`, opacity 0, `.on` = 1, `transition: opacity .35s`).
- CLASSES data, verbatim:
  ```js
  const CLASSES = [
    { id: 'taster', name: 'Taster <em>evening</em>', plain: 'Taster evening', body: 'Two hours at the wheel with a glass of vinho verde. You leave with two pieces to be glazed and fired.', price: 48, unit: 'per person', shape: 'bowl', glaze: 'celadon', meta: '2 hours · Fri & Sat' },
    { id: 'course', name: 'Six-week <em>course</em>', plain: 'Six-week course', body: 'One evening a week: centring, pulling walls, trimming and glazing, until you can throw a set of mugs.', price: 260, unit: 'six classes', shape: 'cylinder', glaze: 'shino', meta: 'Tuesdays · 19:00' },
    { id: 'open', name: 'Open <em>studio</em>', plain: 'Open studio', body: 'For people who already throw. A wheel, clay, glazes and kiln space for three hours.', price: 25, unit: 'per session', shape: 'vase', glaze: 'tenmoku', meta: '3 hours · daily' },
  ];
  ```

### 4.6 Shelf (`section.shelf#shelf-sec`)

- `position: relative; background: #d9cdbb`.
- `.shelf-head` overlays the top of the 3D stage: `position: absolute; top: clamp(60px, 10vh, 110px); left/right: var(--gutter)`; flex, space-between, `align-items: start`, gap 24px, `z-index: 2`, no pointer events. h2 `id="shelf"` "On the shelf" (one mask line). `p` (`max-width: 21rem; margin: 1em 0 0`, 15px, `var(--ink-2)`): "Pieces thrown by Inês and Tomás between classes. Each one is a little different. <span id="shelf-tip">Hover one to turn it.</span>" On touch devices (`(hover: none)`) the tip text becomes "Tap one to turn it."
- `.shelf-stage#shelf-stage`: `position: relative; height: max(110svh, 760px)`, containing `<canvas id="shelf-canvas" aria-label="A wooden shelf against a plaster wall with four glazed pots on it">` (absolute, fills) and `<div id="plabels">`.
- One `.plabel` per shelf pot, positioned by JavaScript: `position: absolute; transform: translate(-50%, 0); text-align: center; pointer-events: none; white-space: nowrap`. Markup: `<b>${name}</b><span>${glazeName} · €${price}</span><br><button class="add" type="button">Add to bag</button>`. `b` serif 24px, line-height 1.1, block; `span` 13px `var(--ink-2)`. `.add`: inline-block, `margin-top: 10px`, `pointer-events: auto`, 13px weight 500, `padding: 7px 14px`, pill, 1px `var(--ink)` border, `opacity: 0; transform: translateY(6px)`; visible (`opacity: 1; transform: none`) when the label has `.on` or the button is `:focus-visible`; hover and `.added` = ink background, paper text. Clicking it adds `.added` and changes the text to "In your bag".
- SHELF data, verbatim:
  ```js
  const SHELF = [
    { name: 'Tall bottle', glaze: 'cobalt', shape: 'bottle', price: 68, scale: 1 },
    { name: 'Breakfast bowl', glaze: 'ash', shape: 'bowl', price: 34, scale: 1.08 },
    { name: 'Bud vase', glaze: 'celadon', shape: 'vase', price: 42, scale: 0.9 },
    { name: 'Tumbler', glaze: 'tenmoku', shape: 'cylinder', price: 26, scale: 0.82 },
  ];
  ```

### 4.7 Booking (`section.book#visit`)

- `background: var(--night); color: var(--cream); padding: clamp(100px, 16vh, 180px) var(--gutter) clamp(80px, 12vh, 140px)`; two columns `minmax(0, 1fr) minmax(0, 1fr)`, `gap: clamp(40px, 6vw, 110px)`; children `min-width: 0`.
- **Left `.intro`:**
  - `.label` "Book" (`var(--cream-3)`, `margin-bottom: 30px`).
  - h2, two mask lines: "Hold a" / "*wheel.*" (`<em>` coloured `#e7a07a`).
  - `p` (`var(--cream-2)`, `max-width: 26rem`, `margin: 30px 0 0`): "Pick a class and a day. We keep a wheel and an apron for you and you pay at the studio."
  - `.yours#yours` (hidden until the visitor fires a pot): `margin-top: 48px`, flex, gap 22px, `max-width: 30rem`, `opacity: 0; transform: translateY(16px)`, `.on` = visible (`.8s`, transform `.8s var(--ease)`). `<img id="yours-img" alt="The pot you made on the wheel at the top of the page">` 132×150px, `object-fit: contain`, radius 6px, `background: radial-gradient(90% 70% at 50% 35%, #33271e, #1c1611)`. Then `<p><b>The pot you made up there</b>Bring the shape along and we'll help you throw it for real.</p>` (p 14.5px `var(--cream-2)`; b is block, serif 26px, line-height 1.1, `var(--cream)`, margin-bottom 6px).
  - `.visit`: `margin-top: 56px`, two columns, gap 24px, `max-width: 30rem`, 14.5px `var(--cream-2)`. Each block has an h4 (12px uppercase `.12em`, weight 500, `var(--cream-3)`, `margin: 0 0 6px`):
    - "Studio": "Rua do Forno 14" / "Alfama, 1100-251 Lisbon"
    - "Open": "Tuesday to Sunday" / "10:00 to 21:00"
- **Right: `<form id="form" novalidate>`** (`align-self: start`), with `div.fields` containing four `.step` blocks (`padding: 26px 0`, 1px `var(--cline)` top border; the last one also has a bottom border). Each step header `.step-h` is flex, space-between, baseline, `margin-bottom: 16px`, 12px uppercase `.12em`, `var(--cream-3)`.
  1. "01 · Class": `#cls-opts`, three-column grid, gap 8px. One `.opt` per class: `<input type="radio" name="cls" id="cls-${id}" value="${id}">` (first checked) + `<label for><b>${plain}</b><span>€${price} ${unit}</span></label>`. The input is visually hidden (`position: absolute; opacity: 0; pointer-events: none`). The label is a card: flex column, gap 4px, `padding: 14px 16px`, 1px `var(--cline)` border, radius 10px, full height; `b` weight 500 14.5px; `span` 13px `var(--cream-2)`; hover border `var(--cream-3)`; checked border `var(--cream)` and background `rgba(243,234,217,.06)`; keyboard focus puts a 2px terra outline (offset 2px) on the label.
  2. "02 · Day" with `<span id="month">` on the right: `#dates`, a horizontal flex row (gap 8px, `overflow-x: auto`, hidden scrollbar, `padding-bottom: 2px`). Build the next 10 days starting tomorrow, skipping Mondays (`getDay() !== 1`). Each chip is an `.opt` radio (`name="day"`, `id="d-${i}"`, `value = date.toISOString().slice(0, 10)`, first checked) whose label holds `<span>` (weekday, `toLocaleDateString(undefined, { weekday: 'short' })`, 11.5px uppercase `.08em`) above `<b>` (day of month, serif 30px, line-height 1). Chip label: centred, `min-width: 74px`, `padding: 12px 10px`. The month span shows `days[0].toLocaleDateString(undefined, { month: 'long' })`.
  3. "03 · People": `.stepper` (inline-flex, gap 18px): button "−" (`aria-label="One person fewer"`), `<output id="people" aria-live="polite">1</output>` (serif 34px, `min-width: 1ch`, centred), button "+" (`aria-label="One person more"`). Buttons are 36px circles, 1px `var(--cline)` border (hover cream), 18px.
  4. A two-column `.inline` grid (gap 24px) of `.field`s (column, gap 6px): `<label for="name">Name</label><input id="name" autocomplete="name" required>` and `<label for="email">Email</label><input id="email" type="email" autocomplete="email" required>`. Labels 12px uppercase `.12em` `var(--cream-3)`. Inputs: no background or border except a 1px `var(--cline)` bottom border, `padding: 10px 0`, 18px, `var(--cream)`, radius 0; on focus no outline and a cream bottom border.
  - Submit `button.submit`: `margin-top: 30px; width: 100%`, flex space-between, `padding: 22px 28px`, pill, `background: var(--cream); color: var(--night)`, 17px weight 500, hover `#fff`. Contents: "Hold my wheel" and `<span class="tot" id="total">€48</span>` (serif 26px, weight 400).
  - `.done-msg` (`aria-live="polite"`, hidden until `form.done`, which also hides `.fields`; `padding-top: 10px`): h3 "See you at<br>the wheel." (margin-bottom 22px); `<p id="done-text">` (filled by JavaScript); `<p>On a real site this would reach the studio and send you a confirmation. This is a demo, so nothing was sent.</p>` (paragraphs `var(--cream-2)`, `max-width: 28rem`, `margin: 0 0 14px`); `<button type="button" id="again">Book another</button>` (`margin-top: 18px; padding: 12px 22px`, pill, 1px `var(--cream-3)` border, 14px).

### 4.8 Footer

- `background: var(--night); color: var(--cream-2); padding: 0 var(--gutter) 28px; overflow: hidden`.
- `.giant#giant` (`aria-hidden="true"`): `<span>B</span><span>a</span><span>r</span><span>r</span><span>o</span>`, serif 33vw, line-height .78, `letter-spacing: -0.045em`, `var(--cream)`, `margin: 0 0 0 -0.04em`, `white-space: nowrap; display: flex`; spans inline-block.
- `.foot`: flex, space-between, gap 16px, wrap, `padding-top: 26px`, 1px `var(--cline)` top border, 13px. Left: "Barro is a sample business. Emp0 made this site to show our web design work; the studio, classes and pieces are not real." Right: "Lighting: Poly Haven (CC0) · " followed by `<a href="https://emp0.com">Made by Emp0</a>` (link colour `var(--cream)`).

## 5. 3D and canvas spec

### Helpers (use exactly; the seeded PRNG keeps every bake reproducible)

```js
const clamp = (v, a, b) => Math.min(b, Math.max(a, v));
const smoothstep = (a, b, v) => { const t = clamp((v - a) / (b - a), 0, 1); return t * t * (3 - 2 * t); }; // reversed edges allowed
const mix = (a, b, t) => a + (b - a) * t;
function seeded(a) { return () => { a |= 0; a = a + 0x6D2B79F5 | 0; let t = Math.imul(a ^ a >>> 15, 1 | a); t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t; return ((t ^ t >>> 14) >>> 0) / 4294967296; }; }
```

Draw random numbers in the order the formulas below list them. `reduced = matchMedia('(prefers-reduced-motion: reduce)').matches`, `touch = matchMedia('(hover: none)').matches`.

The pot textures (grain normal, wet clay, AO, glaze colour and glaze data) go through one helper `tex(canvas, isColour, wrapT = ClampToEdgeWrapping)`: `CanvasTexture`, `flipY = false`, `wrapS = RepeatWrapping`, `wrapT` as given, `SRGBColorSpace` for colour maps and `NoColorSpace` for data maps, `anisotropy = 8`. With `flipY = false`, canvas row y = 0 is v = 0 (the centre of the pot's base). The other canvas textures do not use the helper: they are plain `new THREE.CanvasTexture(c)` with three's defaults (`flipY` true, clamped wrapping). Only the backdrop (sRGB) and the wheel-head map (sRGB, anisotropy 8) set a colour space. The kiln glow and contact shadow leave the colour space at the default; do not make them sRGB.

### Glazes (verbatim)

```js
const GLAZES = {
  celadon: { name: 'Celadon', base: '#7fa892', pool: '#3f6e5a', brk: '#c9dccb', swatch: '#86ae98' },
  shino: { name: 'Shino', base: '#e8dccb', pool: '#c8b294', brk: '#d0814f', swatch: '#e6d8c2', iron: 0.006 },
  tenmoku: { name: 'Tenmoku', base: '#26160e', pool: '#0c0604', brk: '#a65427', swatch: '#3b2419', iron: 0 },
  cobalt: { name: 'Cobalt', base: '#23439a', pool: '#0f2160', brk: '#8ea6e0', swatch: '#2c4ea6' },
  ash: { name: 'Wood ash', base: '#b4a06c', pool: '#6f5a2c', brk: '#e3d6a5', swatch: '#b8a46f', iron: 0.004 },
};
```

### Pot profile

Constants: `N = 36` radius samples, `T_WALL = 0.07`, `FLOOR = 0.1`, `MIN_R = 0.13`, `MAX_R = 1.1`. A pot state is `{ R: Float32Array(N), H }`, where `R[i]` is the outer radius at height fraction `f = i/(N-1)`.

```js
function preset(name) { const R = new Float32Array(N); let H;
  for (let i = 0; i < N; i++) { const f = i / (N - 1);
    if (name === 'bowl') { H = 0.74; R[i] = 0.42 + 0.64 * Math.pow(Math.sin(f * Math.PI / 2), 0.75); }
    else if (name === 'vase') { H = 1.72; R[i] = 0.4 + 0.36 * Math.exp(-(((f - 0.34) / 0.22) ** 2)) - 0.17 * Math.exp(-(((f - 0.84) / 0.11) ** 2)) + 0.06 * smoothstep(0.9, 1, f); }
    else if (name === 'bottle') { H = 1.8; R[i] = mix(0.6, 0.16, smoothstep(0.46, 0.74, f)) + 0.04 * Math.sin(f * Math.PI) + 0.035 * smoothstep(0.94, 1, f); }
    else if (name === 'lump') { H = 0.62; R[i] = 0.82 - 0.36 * f * f; }
    else { H = 1.3; R[i] = 0.58 + 0.04 * f - 0.025 * Math.sin(f * Math.PI); } } // cylinder
  return { R, H }; }
```

Throwing rings are geometry, from a seeded ridge function of height y:

```js
function makeRidge(seed) { const r = seeded(seed);
  const waves = Array.from({ length: 5 }, () => [0.5 + r() * 3.4, r() * 6.28, 0.14 + r() * 0.3]);
  const amp = Array.from({ length: 3 }, () => [1 + r() * 3, r() * 6.28]);
  return (y) => {
    let ph = y * 8.6; for (const [f, p, a] of waves) ph += Math.sin(y * f + p) * a;
    let A = 1; for (const [f, p] of amp) A *= 0.7 + 0.3 * Math.sin(y * f + p);
    const s = ph * Math.PI * 2;
    return A * (Math.sin(s) + 0.3 * Math.sin(2 * s + 0.8) + 0.18 * Math.sin(y * 61 + 1.3)); }; }
```

The 2D profile (`OUT_ROWS = 150`, `IN_ROWS = 64`) is a list of (x, y) points, each with a texture coordinate v. `rad(f)` linearly interpolates R at `clamp(f,0,1)*(N-1)`; `add(x, y, v)` stores `max(0, x)`.

```js
const r0 = R[0];
add(0, 0, 0); add(r0 * 0.6, 0, 0.03); add(r0 * 0.86, 0.004, 0.06); add(r0 * 0.95, 0.018, 0.085);   // base
for (let j = 0; j <= OUT_ROWS; j++) { const f = j / OUT_ROWS, y = 0.03 + f * (H - 0.03);            // outer wall
  const zone = smoothstep(0.03, 0.16, f) * (1 - 0.6 * smoothstep(0.9, 1, f));
  add(rad(f) + ridge(y) * 0.0048 * amp * zone, y, 0.1 + 0.6 * f); }
const rt = rad(1);                                                                                   // rounded rim
[[0.22, 0.34], [0.5, 0.46], [0.8, 0.34], [1.0, 0.1]].forEach(([a, b], k) => add(rt - T_WALL * a, H + T_WALL * b, 0.705 + k * 0.012));
const yBot = FLOOR + 0.06;
for (let j = 0; j <= IN_ROWS; j++) { const f = 1 - j / IN_ROWS, y = yBot + f * (H - 0.02 - yBot), fo = (y - 0.03) / (H - 0.03);  // inner wall, rim down
  add(Math.max(0.02, rad(fo) - T_WALL) + ridge(y + 0.37) * 0.006 * amp * smoothstep(0.1, 0.5, f), y, 0.75 + 0.22 * (1 - f)); }
const rIn = Math.max(0.02, rad((yBot - 0.03) / (H - 0.03)) - T_WALL);                                // inside floor
add(rIn * 0.9, FLOOR + 0.02, 0.975); add(rIn * 0.55, FLOOR + 0.002, 0.985); add(rIn * 0.2, FLOOR, 0.995); add(0, FLOOR, 1);
```

So v bands are: 0–0.085 base, 0.1–0.7 outer wall (foot to rim), 0.705–0.741 rim (0.705 + 3 × 0.012), 0.75–0.97 inner wall, 0.975–1 inside floor. The point count is fixed: `P = 4 + 151 + 4 + 65 + 4 = 228`.

### Pot mesh (class `Pot(seed, segs = 160)`)

- A hand-built lathe with reusable buffers: `(segs + 1) * P` vertices, `position` and `normal` as `DynamicDrawUsage`, plus `uv`. Index: for each segment `i < segs` and point `j < P - 1`, `a = i*P + j, b = a + P, c = a + P + 1, d = a + 1`, triangles `(a, b, d)` and `(c, d, b)`.
- `amp` (ring depth multiplier) defaults to 1. `ridge = makeRidge(seed)`. Out-of-round wobble: `r = seeded(seed * 7 + 3)`, `wob = [r()*6.28, r()*6.28, 0.0035 + r()*0.002]` = `[p1, p2, wa]`.
- `set(R, H)` rebuilds the profile, then:
  - 2D normals per profile point from the central difference of neighbours (clamped at the ends): `nx = dy/l, ny = -dx/l`.
  - For `i = 0..segs`: `u = i/segs`, `phi = u * 2π`. Per point: `w = 1 + wa * (sin(phi + p1 + y*1.4) + 0.6*sin(2*phi + p2 - y*2.1)) * smoothstep(0.05, 0.4, y)`; `x = px * w`; position `(x sin phi, y, x cos phi)`; normal `(nx sin phi, ny, nx cos phi)` (not corrected for the wobble); uv `(u, v)`.
  - Flag the attributes for upload and call `computeBoundingSphere()`.

### Generated textures

- **Clay grain normal map** (shared): 256×256, `seeded(9)`. Three octaves of value noise with cell sizes `[4, 9, 23]` and amplitudes `[0.55, 0.3, 0.15]`; each octave fills a grid of `gw = ceil(256/cell) + 1` squared random values (`Array.from({length: gw*gw}, r)`), sampled with smoothstep interpolation and wrapping indices modulo `gw - 1`. Normals from central differences of the wrapped height field scaled ×3: `dx, dy`, `l = hypot(dx, dy, 1)`, RGB = `(-dx/l, dy/l, 1/l) * .5 + .5`. Wrap both axes, `repeat (10, 14)`, NoColorSpace.
- **Wet clay map** (512×1024, `seeded(12)`, sRGB): vertical gradient `0 #5c3a2b, 0.1 #6d4434, 0.68 #7a4c39, 0.72 #8a5a45, 0.76 #5e3b2d, 1 #40271d`. Then:
  - 260 pale slip smears: `y = 1024*(0.1 + r*0.6)`, `w = 20 + r*160`, fill `rgba(178 + r*30, 136 + r*24, 108 + r*20, 0.05 + r*0.12)`, ellipse at `(r*512, y)` with radii `(w, 0.8 + r*2.6)`.
  - 60 dark wet streaks: fill `rgba(40,20,12, 0.06 + r*0.1)`, ellipse at `(r*512, 1024*(0.1 + r*0.62))`, radii `(30 + r*120, 1 + r*2)`.
  - 4000 specks: `rgba(30,16,10, r*0.16)` squares of 1.4px at random positions.
  - The smears wrap around the pot horizontally, which is what makes the spin visible.
- **AO strip** `aoTexture(R, H)` (4×256, NoColorSpace, rebuilt when the shape changes): `open = R[N-1]`, `depth = H - FLOOR`, `narrow = clamp(depth / (open*2.2), 0.2, 2.4)`. For `v = y/255`:
  - `v < 0.1`: `0.55 + 0.45*smoothstep(0, 0.1, v)`
  - `v < 0.7`: `0.78 + 0.22*smoothstep(0.1, 0.2, v)`
  - `v < 0.75`: `1`
  - otherwise: `max(0.12, 1 - ((v - 0.75)/0.25) * 0.42 * narrow)`. Deep, narrow interiors go darker.
- **Glaze bake** `glazeMaps(key, pot, seed = 1, W = 512, H = 1024)`. "Small" bakes are 256×512. It produces a colour map (sRGB) and a data map (`rm`). Fixed colours: clay `#c99a74`, flash `#a8673f`, iron `#4a2c1c`, rust `#6b3b1f`, grit `#5a3522`. PRNG: `seeded(seed*131 + key.length)`. First draw 22 drips `[du = r, w = 0.004 + r*0.016, d = 0.01 + r*0.06]`, then a noise row of W values `r()`. Then:
  ```js
  // per column, u = x / W
  edge = 0.07 + Math.sin(u*6.283*7 + 2)*0.006 + Math.sin(u*6.283*19)*0.003; dh = 0;
  for (const [du, w, d] of drips) { const dd = Math.min(Math.abs(u-du), 1-Math.abs(u-du)), e = Math.exp(-((dd/w)**2)); edge -= d*e; dh = Math.max(dh, e*d*14); }
  dripU = Math.min(dh, 0.4); footU = 0.25 + 0.35*Math.sin(u*12.6 + 1)*Math.sin(u*5.1);
  // per row, v = y / (H - 1), f = height fraction on the outer wall
  f = (v - 0.1) / 0.6;
  rv = (v >= 0.09 && v < 0.705) ? pot.ridge(0.03 + f*(pot.H - 0.03)) * smoothstep(0.03, 0.16, f) : 0;
  thickRow = clamp(0.55 - rv*0.5, 0, 1); poolRow = clamp(thickRow*0.8 - 0.15, 0, 1);
  brkRow = clamp(rv, 0, 1)*0.5 + smoothstep(0.93, 1, f)*0.6;
  inPool = smoothstep(0.85, 1, v)*0.9; inBrk = smoothstep(0.79, 0.75, v)*0.6;
  // per pixel (glazed = true, thick = 1 unless set)
  if (v < 0.09) { c = mix(clay, flash, footU); glazed = false; }                       // unglazed foot
  else if (v < 0.705) {
    if (f < edge) { c = mix(clay, flash, 0.2 + 0.3*smoothstep(edge - 0.06, edge, f)); glazed = false; }
    else { thick = thickRow; c = mix(base, pool, poolRow);                               // pools in troughs
           c = mix(c, pool, smoothstep(0.05, 0, f - edge)*0.85 + dripU*smoothstep(0.25, 0, f - edge)); // bead + drips
           c = mix(c, brk, brkRow); } }                                                  // breaks on ridges and near rim
  else if (v < 0.75) c = mix(brk, base, 0.2);                                            // rim
  else { c = mix(base, pool, inPool); c = mix(c, brk, inBrk); }                          // inside
  ```
  - Speckles, in this order, drawing `r()` only when the earlier conditions hold: if glazed and the glaze has a truthy `iron` and `r() < iron`, mix toward iron by `0.7 + r*0.3`; else if the glaze is tenmoku, glazed and `r() < 0.03`, mix toward rust by 0.4; else if unglazed and `r() < 0.012`, mix toward grit by 0.6.
  - Brightness: multiply RGB by `n = 1 + (noiseRow[(x + y*7) % W] - 0.5)*0.04 + (r() - 0.5)*0.02`.
  - `rm` pixel: red = glazed ? 255 : 0 (clearcoat), green = `(glazed ? 0.06 + (1 - thick)*0.08 : 0.82) * 255` (roughness), blue 0, alpha 255.
- **Glazed material** `glazedMaterial(key, pot, ao, seed, small)`: `MeshPhysicalMaterial({ map, roughnessMap: rm, roughness: 1, metalness: 0, clearcoat: 1, clearcoatMap: rm, clearcoatRoughness: 0.04, normalMap: grainNormal, normalScale: (0.06, 0.06), aoMap: ao, aoMapIntensity: 1, envMapIntensity: 1, emissive: black, emissiveIntensity: 1 })`. Glazed areas shine; the foot stays dry and matte.

### Hero renderer, camera, environment

- `WebGLRenderer({ canvas: #wheel, antialias: true, powerPreference: 'high-performance' })`. `dprMax = min(devicePixelRatio, touch ? 2 : 1.75)`, start at `dpr = dprMax`; the quality governor (section 9) changes it later. `AgXToneMapping`, `toneMappingExposure = 1.15`, shadows on, `VSMShadowMap`. `scene.background = 0x0e0a08`.
- Environment: `loadEnv(renderer)` creates a `PMREMGenerator` for that renderer, loads the HDRI with `RGBELoader().loadAsync`, returns `pmrem.fromEquirectangular(hdr).texture` and disposes the source. On failure it returns `pmrem.fromScene(new RoomEnvironment(), 0.04).texture`. It is called separately for each of the three renderers (hero, shelf, shots), so the HDRI is fetched and PMREM-filtered three times. A PMREM texture belongs to one WebGL context and cannot be shared. Hero: `scene.environment = env; scene.environmentIntensity = 0.38; scene.environmentRotation.y = -0.9`.
- Camera: `PerspectiveCamera(24, 1, 0.1, 60)`, re-laid out on every `ResizeObserver` tick of the hero:
  - `narrow = width < 860 && width < height * 1.3`, so a phone on its side gets the wide framing. `fov = narrow ? 28 : 20`.
  - `dist = narrow ? 8.6 + max(0, 0.75 - w/h)*5 : 9.2`; `camBaseY = dist*0.27`; position `(0, camBaseY, dist)`.
  - View offset: wide `camera.setViewOffset(w, h, -w*0.17, h*0.04, w, h)`, which moves the pot right of centre and slightly up; narrow `camera.setViewOffset(w, h, 0, -h*0.2, w, h)`, which moves the pot down to leave room for the copy above it.
  - Every frame: `camera.position.y = camBaseY + scrollP*1.2`; `lookAt(0, (narrow ? 0.3 : 0.7) + scrollP*0.5, 0)`, where `scrollP` is hero scroll progress (0 to 1). Scrolling away lifts the camera.
  - Renderer and composer: `setSize(w, h, false)`, `composer.setPixelRatio(dpr)`.
- **Backdrop** (the painted seamless studio background): 1024×640 canvas, `createRadialGradient(470, 250, 10, 520, 300, 620)` with stops `0 #5b4334, 0.35 #3a2a20, 0.7 #1d1510, 1 #0d0a08` (sRGB). A `PlaneGeometry(36, 22.5)` with `MeshBasicMaterial({ map, toneMapped: false })` at `(0.6, 2.2, -9)`.
- **Kiln glow**: 256² radial gradient `0 rgba(255,140,60,1), 0.4 rgba(255,90,30,.45), 1 rgba(255,60,20,0)`, on a `PlaneGeometry(9, 9)` at `(0, 1, -8.8)`, `MeshBasicMaterial({ transparent: true, opacity: 0, blending: AdditiveBlending, depthWrite: false, toneMapped: false })`.
- **Lights:**
  - Key: `DirectionalLight(0xffe2c4, 4.2)` at `(-4.2, 5.4, 3.2)`. Casts shadows: map 2048², shadow camera `left -2.6, right 2.6, top 3.2, bottom -1.2, near 2, far 16`, `radius 6`, `blurSamples 16`, `bias -0.0006`, `normalBias 0.015`. The lower quality levels use a 1024² map and 8 blur samples (section 9).
  - Rim: `DirectionalLight(0xd6e2ff, 3.2)` at `(3.2, 2.6, -3.8)`.
  - Kick: `DirectionalLight(0xffc49a, 0.35)` at `(4.5, 1.2, 2.5)`.
  - Kiln: `PointLight(0xff6a1c, 0, 6, 1.6)` at `(0, 0.9, 0.4)`; intensity 0 except while firing.
- **Wheel** (a `spin` group rotates about Y; the pot, wheel head and contact shadow are inside it):
  - Wheel head: `CylinderGeometry(1.36, 1.33, 0.1, 128)` at `y = -0.05`, receives shadows. Three materials: side `MeshStandardMaterial(0x8b8782, metalness 0.85, roughness 0.32)`; top `MeshPhysicalMaterial({ map: headMap, roughness 0.6, metalness 0.05, clearcoat 0.7, clearcoatRoughness 0.32, envMapIntensity 0.3 })`; bottom `MeshStandardMaterial(0x2b2724)`.
  - headMap: 1024², `seeded(33)`, centred radial gradient (radius 512) `0 #4d3a2f, 0.55 #45342a, 0.93 #3a2c24, 0.95 #77726c, 1 #5d5853` (a grey aluminium edge). Then 90 slip arcs around the centre: `a = r*6.28`, `rr = 150 + r*330`, `len = 0.15 + r*1.4` rad, stroke `rgba(120 + r*50, 84 + r*34, 64 + r*26, 0.15 + r*0.4)`, `lineWidth = 2 + r*14`, round caps, `arc(512, 512, rr, a, a + len)`. Then 40 full circles, stroke `rgba(0,0,0, 0.04 + r*0.05)`, width 1, radius `60 + k*11`. sRGB, anisotropy 8.
  - Splash pan (static, not spinning): `LatheGeometry` of points `(1.42,-0.5), (1.5,-0.24), (1.66,-0.03), (1.85,0.12), (1.9,0.14)`, 128 segments, `MeshStandardMaterial(0x120d0a, roughness 0.7, envMapIntensity 0.12, DoubleSide)`. Pan floor: `CircleGeometry(1.43, 96)` rotated flat at `y = -0.48`, `MeshPhysicalMaterial(0x241a14, roughness 0.4, clearcoat 1, clearcoatRoughness 0.15, envMapIntensity 0.3)`.
  - Contact shadow: 256² radial gradient `0 rgba(0,0,0,.85), 0.55 rgba(0,0,0,.55), 1 rgba(0,0,0,0)` on a flat `PlaneGeometry(1, 1)` at `y = 0.002`, transparent, `depthWrite: false`; scaled to `R[0]*2.5` whenever the pot updates.
- **The pot**: `Pot(5)` (160 segments), starting from `preset('lump')`, casting and receiving shadows. Wet clay material: `MeshPhysicalMaterial({ map: wetClayMap, roughness: 0.5, metalness: 0, normalMap: grainNormal, normalScale: (0.3, 0.3), clearcoat: 1, clearcoatRoughness: 0.09, sheen: 0.5, sheenColor: 0xb07a5c, sheenRoughness: 0.45, aoMap: ao, envMapIntensity: 1.6, emissive: black })`.
- **Rib** (boxwood tool): `Shape` ellipse `absellipse(0, 0, 0.12, 0.25)` with a hole `absellipse(0.02, 0.1, 0.032, 0.046, 0, 2π, true)`, `ExtrudeGeometry({ depth: 0.022, bevelEnabled: true, bevelThickness: 0.008, bevelSize: 0.008, bevelSegments: 3, curveSegments: 40 })`, `MeshPhysicalMaterial({ color: 0xc89463, roughness: 0.45, clearcoat: 0.6, clearcoatRoughness: 0.3 })`, casts shadows, starts invisible, added to the scene (not the spin group).
- **Bloom** (only while firing): `EffectComposer(renderer, new WebGLRenderTarget(1, 1, { type: HalfFloatType, samples: 4 }))` with `RenderPass`, `UnrealBloomPass(new Vector2(1, 1), 0.9, 0.6, 0.82)` and `OutputPass`. The lower quality levels set `samples` to 0. Render through the composer only while `firing`; otherwise call `renderer.render` directly.

### Shelf scene (second renderer on `#shelf-canvas`)

- `WebGLRenderer({ antialias: true, powerPreference: 'high-performance' })`, pixel ratio `min(devicePixelRatio, 1.75)`, AgX, exposure 1.2, VSM shadows. `background = 0xcbbba6`. Environment: the same HDRI, `environmentIntensity 0.5`, `environmentRotation.y = 0.6`.
- Camera `PerspectiveCamera(26, aspect, 0.1, 80)`.
- Wall: `PlaneGeometry(60, 40)` at `z = -1.1`, receives shadows, `MeshStandardMaterial(0xe3d6c4, roughness 0.95)`. When the plaster textures load: map = diffuse (repeat 6×4) and colour `0xf6e6d2`; normal map (repeat 6×4), `normalScale (0.8, 0.8)`.
- Planks (two, the second used only on narrow screens): `BoxGeometry(1, 0.09, 1.2)` scaled on x to the plank width, `MeshStandardMaterial(0xc49a6c, roughness 0.6)`; with oak textures (repeat 4×0.4): map with colour `0xffffff`, normal map, roughness map with `roughness 1`. Each plank has two brackets `BoxGeometry(0.04, 0.34, 0.42)`, `MeshStandardMaterial(0x2a2522, metalness 0.6, roughness 0.45)`. Everything casts and receives shadows (brackets cast only).
- Lights: sun `DirectionalLight(0xfff0dc, 4.2)` at `(-5, 6.5, 5)`, target `(0, 0, -0.8)`, shadow map 2048², `radius 10`, `blurSamples 20`, `bias -0.0005`, `normalBias 0.02`, shadow frustum fitted to the view (`left = -visW/2 - 1`, `right = visW/2 + 1`, `top = visH/2`, `bottom = -visH/2 - 1`). `HemisphereLight(0xfff3e2, 0x8a6a4f, 0.7)`.
- Pots: for SHELF item i, `Pot(20 + i*3, 128)` with `amp = 0.62`, its preset shape, its own AO. Placeholder material `MeshStandardMaterial({ color: glaze.swatch, roughness: 0.3 })`, replaced in an idle job by `glazedMaterial(glaze, pot, ao, 20 + i, small)`. Mesh scale `0.5 * item.scale`, initial `rotation.y = i*1.7`, inside a group.
- Layout (on `ResizeObserver`): `narrow = stageWidth < 860`; `tanH = tan(fov/2)`; `shelfDist = max(9, (narrow ? 3.0 : 6.2) / (2*tanH*aspect))`; `visH = 2*shelfDist*tanH`, `visW = visH*aspect`.
  - Rows: wide one row `[0,1,2,3]` at `y = -0.6`; narrow two rows `[0,1]` at `y = 0.55` and `[2,3]` at `y = -1.85`, with `shelfCamY = -0.9` (0 on wide).
  - `plankW = min(visW*0.88, narrow ? 3.2 : 7.4)`; plank at `(0, rowY - 0.045, -0.5)`; brackets at `x = ±plankW*(row has more than 2 pots ? 0.25 : 0.44)`, `y = rowY - 0.26`, `z = -0.88`.
  - Pot k of n in a row: `x = (k - (n-1)/2) * (plankW/n) * 0.98`, group at `(x, rowY, -0.5)`.
- Camera each frame: position `(parX*0.35, 0.35 + parY*0.18 + shelfCamY + shelfScroll, shelfDist - shelfScroll*0.6)`, `lookAt(0, 0.1 + shelfCamY + shelfScroll*0.6, 0)`. `parX/parY` ease toward the pointer's NDC with `k = 1 - exp(-dt*4)` and return to 0 on leave. `shelfScroll = (0.5 - progress)*0.9` over a ScrollTrigger on the stage from `top bottom` to `bottom top`.
- Labels: each frame project `(group.x, rowY - 0.12, group.z)` and set `left = (x*0.5 + 0.5)*stageW` px, `top = (-y*0.5 + 0.5)*stageH + 34` px.

### Product shots (offscreen third renderer)

- `WebGLRenderer({ antialias: true, alpha: true, preserveDrawingBuffer: true })`, pixel ratio 1, AgX, exposure 1.2, VSM shadows. Scene environment: the HDRI, intensity 0.6 (no rotation). Transparent background.
- Camera `PerspectiveCamera(24, 300/340, 0.1, 50)`. Key `DirectionalLight(0xffe6cc, 3.2)` at `(-4, 5, 3.5)`, casts shadows (1024², `radius 6`, `blurSamples 12`, frustum `left -2, right 2, top 3, bottom -1`). Rim `DirectionalLight(0xc8dcff, 2)` at `(3.5, 3, -3.5)`. Floor `PlaneGeometry(10, 10)` flat, `ShadowMaterial({ opacity: 0.5 })`, receives shadows.
- `shot(R, H, glazeKey, seed, w = 600, h = 680, potObj)`: size the renderer to w×h; use `potObj` or a new `Pot(seed, 128)` with `amp = 0.62`; small glazed material; mesh `rotation.y = seed*0.9`. `d = 2.2 + max(H*2.7, maxR*4.4)`; camera at `(0, H*0.5 + d*0.3, d)`, `lookAt(0, H*0.44, 0)`. Render, read `toDataURL('image/png')`, then remove and dispose the temporary mesh, maps, material and AO.
- Class thumbnails: `shot(preset(c.shape).R, .H, c.glaze, 40 + i)` at 600×680; the same URL goes to the floating preview image and the row's `.thumb`.
- "Yours": `shot(copy of hero R, hero H, current glaze, 5, 264, 300, heroPot)`; set `#yours-img.src` and add `.on` to `#yours`.

## 6. Interactions

### Shaping the clay (hero)

- Pointer to clay coordinates: raycast from the camera through the pointer onto the vertical plane through the origin whose normal is the camera's horizontal direction `normalize(cam.x, 0, cam.z)`. `right = up × normal`. `finger.x = hit·right`, `finger.y = hit.y`.
- `radiusAt(y)` interpolates R at `clamp((y - 0.03)/(H - 0.03), 0, 1)`. "Near the clay" means `finger.y > -0.05 && finger.y < H + 0.35 && |x| < radiusAt(y) + 0.5 && |x| > 0.04`.
- `pointerdown`: ignore if firing, not ready (before the intro finishes) or no hit. If the pot is fired, clicking near it returns to the wheel (`backToWheel`) and nothing else happens. Otherwise, if near: capture the pointer, set `down = on = true`, `side = sign(x) || 1`, and mode `'rim'` if `y > H - 0.16 && | |x| - R[N-1] | < 0.34`, else `'wall'`. Add `.shaping`, fade the hint to 0 (0.5 s), and un-press all shape buttons (the shape is now custom and any morph is cancelled).
- `pointermove`: toggle `.can-shape` when near and the pot is neither fired nor firing and the page is ready; `finger.on = down || (pointerType === 'mouse' && near)`. So a mouse shows the rib on hover, while touch shows it only while dragging. `pointerleave` clears `on` when not dragging. `pointerup` and `pointercancel` end the drag and remove `.shaping`.
- `touch-action: pan-y` on the canvas lets vertical swipes scroll the page on touch screens; horizontal drags shape.
- Each frame while dragging:
  ```js
  const R = state.R, k = 1 - Math.exp(-dt * 7);
  if (mode === 'rim') {
    state.H = clamp(mix(state.H, finger.y, k), 0.45, 2.15);
    const target = clamp(Math.abs(finger.x), MIN_R, MAX_R);
    for (let i = N - 8; i < N; i++) { const w = (i - (N - 8)) / 7; R[i] += (target - R[i]) * w * w * k * 0.6; }
  } else {
    const ax = Math.abs(finger.x), h = clamp((finger.y - 0.03) / (state.H - 0.03), 0, 1);
    if (ax > radiusAt(finger.y) + 0.5) return;
    const target = clamp(ax, MIN_R, MAX_R), sig = 0.085 + 0.12 / Math.max(1, state.H);
    for (let i = 0; i < N; i++) { const f = i / (N - 1), w = Math.exp(-(((f - h) / sig) ** 2)); R[i] += (target - R[i]) * w * k; }
  }
  const S = Float32Array.from(R);
  for (let i = 1; i < N - 1; i++) R[i] = S[i] * 0.86 + (S[i - 1] + S[i + 1]) * 0.07;
  R[0] = Math.min(R[0], 0.95);
  for (let i = 0; i < N; i++) R[i] = clamp(R[i], MIN_R, MAX_R);
  // then rebuild the pot, rescale the contact shadow, mark AO dirty
  ```
- The AO texture is rebuilt only when it is dirty and there is no drag or morph in progress.
- **Rib**: target visibility `want = on && !fired && !firing`; `ribOpacity` eases toward it with `k = 1 - exp(-dt*10)`. The rib is visible while `ribOpacity > 0.02`, and its scale is `0.6 + 0.4*ribOpacity` (the material is not transparent; "opacity" only drives scale and visibility). Position: `side = down ? finger.side : sign(x) || 1`; `y = clamp(finger.y, 0.15, H + 0.1)`; `edge = (down && mode === 'wall') ? max(radiusAt(y), |x|) : |x|`; target `right*side*(edge + 0.03) + (0, y, 0) + normal*0.25`. It snaps on first show, then lerps with `k = 1 - exp(-dt*20)`. Orientation: `lookAt(position + normal)`, then `rotateZ(side*0.12)`.

### Shape presets

- Clicking a shape button (only once ready, and never while firing) presses it, returns a fired pot to the wheel, and sets a morph target `preset(shape)`. Each frame, every R and H moves toward the target by `k = 1 - exp(-dt*8)` (`dt*2.6` for the intro morph from lump to cylinder). The morph ends when the summed absolute change falls below 0.0008.

### Spin

- `spinSpeed` eases toward `spinTarget` with `k = 1 - exp(-dt*1.4)`; `spin.rotation.y += spinSpeed*dt*(reduced ? 0.4 : 1)`. Targets: 3.6 rad/s on the wheel, 0.4 while firing, 0.3 once fired.

### Glaze and firing

- Clicking a swatch selects that glaze and updates `aria-pressed`. While the pot is firing, swatch clicks are ignored (the glaze is already baked). Before firing, the tag's second line reads "<Name>, when fired" (it reads "Wet clay" on load even though Celadon is preselected). If the pot is already fired, rebuild the full-size glazed material with the new glaze at once, set the tag to "<Name> glaze" and re-render the "yours" shot in an idle callback.
- **Fire** (click when not fired; when fired the same button reads "Back to the wheel" and calls `backToWheel`). Ignored while firing or before ready.
  - Set `firing`, timer `fireT = 0`, `spinTarget = 0.4`.
  - Set `pot.amp = 0.62` and rebuild: the glaze partly fills the rings, hidden by the glow.
  - Dispose any previous fired material and bake `glazedMaterial(glaze, pot, ao, 5)` at full 512×1024. Then, because the rebuild marked the AO dirty, rebuild the AO texture for the current shape and assign it to both the wet and the fired material, disposing the old one.
  - Disable the button, label "Firing…" (replacing the inner spans). Tag gets `.hot`, state "In the kiln", second line "1,260 °C". Fade out the hint.
- Firing timeline, run each frame while `fireT >= 0`:
  ```js
  fireT += dt;
  const T1 = reduced ? 0.3 : 1.4, T2 = reduced ? 0.6 : 2.4, T3 = reduced ? 1 : 4.4;
  const heat = fireT < T1 ? smoothstep(0, T1, fireT) : 1 - smoothstep(T2, T3, fireT);
  if (fireT >= T1 && mesh.material === wetMat) mesh.material = firedMat;   // swap at peak glow
  const flick = 1 + 0.06 * Math.sin(fireT * 31) * Math.sin(fireT * 7.3), h = heat * flick;
  mat.emissive.setRGB(clamp(h * 1.5, 0, 1), clamp(h * 1.5 - 0.5, 0, 1) * 0.34, clamp(h * 2 - 1.5, 0, 1) * 0.06);
  mat.emissiveIntensity = 1.15 * heat;
  const dim = 1 - heat * 0.82;            // key, rim and kick lights x dim
  kilnLight.intensity = 14 * heat * flick; kilnGlow.material.opacity = heat * 0.32 * flick;
  bloom.strength = 0.55 * heat;
  tag text = `${(Math.round(heat * 1260 / 10) * 10).toLocaleString()} °C`;
  ```
- At `fireT >= T3`: zero the emissive, kiln light and glow; restore the base light intensities (4.2, 3.2, 0.35). Set fired. Enable the button with the label "Back to the wheel". Tag: remove `.hot`, add `.fired`, state "Fired", second line "<Name> glaze". Set `spinTarget = 0.3` and render the "yours" shot in an idle callback.
- `backToWheel()`: clear fired and firing, `pot.amp = 1` and rebuild, restore the wet material, `spinTarget = 3.6`. Button innerHTML `Fire<span class="long"> it</span>`. Tag: remove `.fired`, state "On the wheel", second line "Wet clay".

### Hint placement

When the intro sets `ready`, and on every window resize after that: project the point `right*(radiusAt(0.7) + 0.35) + (0, 0.7, 0)` with the hero camera; set the hint's `left = (x*0.5 + 0.5)*heroWidth + 14` px (capped at `heroWidth - 200`) and `bottom = (y*0.5 + 0.5)*heroHeight` px. At 860px and below, CSS overrides this with `left: 50% !important; bottom: 86px !important; transform: translateX(-50%)`. On a phone on its side the hint is hidden.

### Classes list

- Row `pointerenter`: show only that class's image in `#float-in` (`.on`), and tween `#float` to `opacity: 1, scale: 1` (0.5 s, `expo.out`). Row `pointerleave`, and leaving `#rows`: tween to `opacity: 0, scale: 0.8` (0.4 s, `power2.out`).
- On `#rows` `pointermove`, using `gsap.quickTo`: `x → clientX + 40` and `y → clientY` (0.7 s, `power3`); `rotation → clamp((clientX - lastX)*0.4, -8, 8)` degrees (0.9 s, `power3`). The preview stays centred on that point (GSAP keeps the `-50%` translate as `xPercent/yPercent`).
- On window scroll (passive), if `#rows` is not `:hover`, fade the preview out (`opacity: 0, scale: 0.8`, 0.3 s).
- The row's `.go` link (`data-class`) checks that class in the booking form and updates the total; all `#` links scroll smoothly (section 7).

### Shelf

- `pointermove` on the stage stores the pointer NDC (for raycast and parallax) and marks the scene dirty; `pointerleave` moves it off-screen (`9, 9`) and resets parallax.
- Each visible frame, raycast the pot meshes. The hovered index sets the canvas cursor to `pointer` and adds `.on` to that pot's label, revealing "Add to bag". Per pot, `hover` eases toward 0 or 1 with `k = 1 - exp(-dt*6)`; while `hover > 0.01` the pot turns `rotation.y += dt*1.3*hover` and lifts `y = 0.02*hover`.
- On touch devices a `click` on the stage raycasts from the tap position itself (not the last hover) and adds 2 rad to the pot it hits, consumed at `k = 1 - exp(-dt*3)` per frame.

### Booking form

- People stepper: 1 to 6. Total = `€${classPrice * people}`, updated on any form `change` and on stepper clicks. The output shows the count.
- Submit (`preventDefault`): if the trimmed name is empty, focus Name; if the email is empty or fails `checkValidity()`, focus Email. Otherwise format the chosen day as `new Date(value + 'T12:00').toLocaleDateString(undefined, { weekday: 'long', day: 'numeric', month: 'long' })` and set `#done-text` to `` `${plain} on ${day}. ${people === 1 ? 'One wheel' : people + ' wheels'} held for ${name}.` `` Add `.done` to the form. "Book another" removes `.done`; field values are kept.
- Nothing is sent anywhere.

## 7. Motion

### Lenis and anchors

- If not reduced motion: `new Lenis({ lerp: 0.09, wheelMultiplier: 0.9 })`, `lenis.on('scroll', ScrollTrigger.update)`, drive it from `gsap.ticker.add((t) => lenis.raf(t * 1000))`, `gsap.ticker.lagSmoothing(0)`, and `lenis.stop()` until the intro.
- Every `a[href^="#"]`: prevent default and `lenis.scrollTo(target, { duration: 1.6, offset: 0 })` (`#top` → 0). Without Lenis, use `scrollTo(0, 0)` or `scrollIntoView()`.

### Loader and intro

- Progress: `setProg(p)` ignores any `p` at or below the highest value already requested, so the bar only moves forwards. Otherwise it tweens one shared value to `p` over 0.6 s `power2.out`; on each update it sets `#loader-bar` to `scaleX(v/100)` and `#loader-n` to the rounded value. Calls: `setProg(18)` at script start; `setProg(62)` when the hero environment is ready (after the precompile); `setProg(84)` when the five shelf textures settle; `setProg(100)` when `Promise.race([Promise.all([heroEnv, document.fonts.ready]), 7000 ms timeout])` resolves. These are independent promise callbacks, so they can arrive in any order; late lower values are dropped.
- At boot: set hero copy and eyebrow mask spans to `yPercent: 110`; `.bar, .tag, .hint, .scroll-cue` to `opacity: 0, y: 16`; the loader mark to `yPercent: 110`, then tween it to 0 (1.1 s, `expo.out`, delay 0.1 s). Start both render loops.
- 650 ms after progress reaches 100, run the intro timeline:
  1. `.loader-inner` → `opacity: 0, y: -20`, 0.5 s `power2.in`.
  2. `#loader` → `clipPath: 'inset(0 0 100% 0)'`, 1.1 s `expo.inOut`, at `-=0.1` (the panel retracts upward).
  3. At `-=0.7`: remove `body.loading`, start Lenis, start the morph from lump to cylinder (slow intro rate).
  4. Eyebrow mask span → `yPercent: 0`, 1.1 s `expo.out`, at `-=0.5`.
  5. h1 mask spans → `yPercent: 0`, 1.3 s, stagger 0.09, `expo.out`, at `-=0.95`.
  6. Lead mask span → `yPercent: 0`, 1.2 s `expo.out`, at `-=1.0`.
  7. `.tag, .bar, .scroll-cue` → `opacity: 1, y: 0`, 1 s, stagger 0.08, `expo.out`, at `-=0.9`.
  8. At `-=0.4`: `ready = true` and place the hint.
  9. `.hint` → `opacity: 1, y: 0`, 0.8 s `expo.out`, at `+=0.6`.
  10. Then `#loader { display: none }` and start the idle bake jobs.

### ScrollTriggers

- Nav (`start: 0, end: 'max'`): add `.hide` when scrolling down and `y > 200`, remove it when scrolling up; `.scrolled` when `y > 40`. A second trigger toggles `.on-paper` when the manifesto, classes or shelf section spans the line 40px from the top of the viewport.
- Hero progress: trigger the hero, `start: 'top top', end: 'bottom top'`, writes `scrollP`.
- Hero copy: `yPercent: -30, opacity: 0, ease: 'none'`, scrub true, `start: 'top top', end: '70% top'`.
- Manifesto: wrap every word of the statement (recursing into the `<em>`, keeping whitespace as text) in `span.w` (`opacity: .14`). Tween to `opacity: 1`, stagger 0.05, `ease: 'none'`, scrub true, trigger the statement, `start: 'top 78%', end: 'bottom 45%'`.
- Fact counters: each `[data-count]`, `start: 'top 85%'`, once: tween 0 → value over 2 s `expo.out`, text `Math.round(v).toLocaleString()` (so "1,260").
- h2 mask lines in Classes, Shelf and Booking: from `yPercent: 110`, 1.2 s `expo.out`, triggered by the h2 at `top 85%` (plays once).
- `.crow`: from `y: 40, opacity: 0`, 1 s, stagger 0.1, `expo.out`, trigger `#rows` at `top 85%`.
- Shelf parallax: stage `top bottom` → `bottom top`, `shelfScroll = (0.5 - progress)*0.9`.
- Footer letters: `#giant span` from `yPercent: 100`, 1.4 s, stagger 0.06, `expo.out`, trigger footer at `top 90%`.
- Form: `.step, .submit` from `y: 24, opacity: 0`, 0.9 s, stagger 0.08, `expo.out`, trigger `#form` at `top 80%`.

### Hover and CSS motion summary

- Nav link underline 0.5 s; nav hide/show 0.6 s; nav colour and backdrop 0.4 s.
- Class row fill and title shift 0.6 s; arrow circle colours 0.4 s, rotation 0.6 s.
- Swatch scale 0.4 s; shape and Fire buttons 0.3 s.
- Shelf "Add to bag" opacity 0.4 s, transform 0.5 s.
- "Yours" card fade-in 0.8 s.
- Hint fade 0.6 s.
- All of these use `var(--ease)` where a curve is named.

## 8. Responsive behaviour

- **≤1100px:** class rows become `50px minmax(0, 1fr) 110px 60px`, and the description `p` is hidden.
- **≤860px (CSS):**
  - Nav text links are hidden; only the wordmark and "Book a wheel" remain.
  - Hero copy moves to the top: `top: 96px; bottom: auto; right: var(--gutter); max-width: none`. h1 becomes `clamp(46px, 12.5vw, 80px)`; lead 15px, `max-width: 21rem`.
  - The tag and scroll cue are hidden.
  - Control bar spans the width: `left: 10px; right: 10px; bottom: max(14px, env(safe-area-inset-bottom))`, `justify-content: space-between; gap: 0; padding: 5px`. `.seg` gets `padding: 0 3px; gap: 0`. Shape buttons are 32px with 18px icons; swatches 20px with `margin: 0 2px` and an invisible `::before` at `inset: -9px -2px` that enlarges the touch area. Fire is `padding: 0 12px; height: 36px; margin-left: 2px`, and its " it" is hidden.
  - The hint is centred at `bottom: 86px`.
  - Manifesto becomes one column; the label gets `margin-bottom: 26px`. Facts stack as rows: each `.fact` is flex, baseline-aligned, gap 18px, `padding: 18px 0`, with a bottom border; the number is 46px with `min-width: 2.6em`, and the text has no margin.
  - `.sec-top` stacks (column, start-aligned).
  - Class rows become a card grid `96px minmax(0, 1fr) auto` with areas `"thumb title price" "thumb body body"`, `gap: 8px 16px; padding: 20px 0; align-items: start`. `.n` and `.go` are hidden. The `div` holding the h3 takes the title area. `.thumb` shows at 96×110px, radius 6px, `object-fit: contain`, background `radial-gradient(90% 70% at 50% 35%, #3a2c22, #16110d)`. h3 is 28px with no hover shift; `p` is shown at 13.5px in the body area; price is 24px, right-aligned, with `small` margin-top 2px. The floating preview is hidden.
  - Shelf head stacks with gap 0; the stage becomes `max(125svh, 960px)` tall.
  - Booking becomes one column; class options and the name/email fields become one column.
- **≤860px wide and ≤720px high, portrait** (small phones): hero `min-height: 540px`; copy `top: 78px`; eyebrow `margin-bottom: 12px`; h1 `clamp(40px, 11.5vw, 56px)`; lead 14px/1.45, `margin-top: 12px`.
- The name and email fields and their inputs need `min-width: 0`. Without it they widen the page on a phone held sideways.
- **≤520px high, landscape** (a phone on its side): words on the left, pot on the right, controls along the bottom.
  - Hero `min-height: 300px`. Nav vertical padding 12px. Copy `top: 62px; bottom: auto; right: auto; max-width: 46vw`; eyebrow `margin-bottom: 10px`; h1 `clamp(34px, 13.5vh, 58px)`; lead 13.5px/1.45, `max-width: 17rem; margin-top: 12px`.
  - Control bar `left: auto; right: var(--gutter); bottom: 12px; justify-content: flex-end`. The tag, scroll cue and hint are hidden.
- **JavaScript at <860px** (measured on the hero and shelf elements; the hero must also be narrower than 1.3 times its height): the hero camera uses fov 28, a distance that grows on tall screens, the narrow view offset and look-at height 0.3 (0.2 in layout). The shelf uses two rows of two pots and a shorter plank.
- **Touch (`hover: none`):** the control bar has no backdrop blur and a more solid background, `rgba(28, 21, 16, .88)`; hero pixel-ratio cap 2 instead of 1.75; the shelf tip says "Tap one to turn it."; tapping spins a pot; the rib appears only while dragging.

## 9. Performance

- **Quality governor.** Measure real frame times and move between quality levels, lowest first. Each level is a pixel ratio and an effects switch: 0.75, 1 and 1.25 with effects low; 1.5, 1.75 and 2 with effects full. Leave out levels above `dprMax`, but always keep 0.75 and 1. Start at the highest one left. It controls the hero only.
  - Count frames only once the page is ready and while the hero is visible. Skip the first 30 frames, 12 frames after each change, and any gap over 150 ms. Then average every 40 frames.
  - Average over 20.5 ms: go down one level, and rule out the level that was too slow, apart from the one second chance below, so the picture does not bounce between two levels. Under 12.5 ms: go up one level, if that is still allowed.
  - Second chance: stutter while the page loads can cost a level the device could really hold, and on a 60 Hz screen the average never gets under 12.5 ms. So after four averages in a row under 17.6 ms, go up one level, never above the starting one. Each level gets this once; if it is too slow again, it stays ruled out.
  - Some phones lock to 30 fps to save battery, and a lower level cannot help them. A step down that leaves the average above 93% of what it was counts as useless. After two useless steps in a row, with the average between 30 and 36 ms, go back to the starting level and stop adjusting.
  - `?q=N` in the URL holds one level for inspection (0 is the lowest; numbers above the top level give the top level).
  - **Effects full:** the key light's shadow map is 2048² with 16 blur samples, and the composer's targets have 4 samples. **Effects low:** 1024², 8 blur samples and 0 samples. Effects are full when the page opens; the switch takes effect from the first change of level. Dispose of the old shadow maps and targets when this changes, then set the pixel ratio and re-run the layout.
- `ftAvg = mix(ftAvg, dt*1000, 0.05)`, with `dt` capped at 50 ms, is kept only for the `?fps` overlay.
- **Shader precompile behind the loader:** once the hero environment loads, add a throwaway mesh using the pot geometry with a small celadon glazed material, scaled 0.01, to the spin group. Call `renderer.compile(scene, camera)` and `composer.render()`, then remove it and dispose its maps and material. The first firing then has no shader-compile hitch.
- **Idle bakes:** `idle(fn)` = `requestIdleCallback(fn, { timeout: 600 })`, or `setTimeout(fn, 30)` where unsupported. After the intro, once the shot environment and shelf textures are ready, run the jobs one at a time, each followed by `setTimeout(() => idle(next), 60)`. The jobs are the four shelf glaze bakes, then the three class thumbnails. The "yours" shot after firing or a glaze change also runs in `idle`.
- **Visibility pausing:** the hero loop returns early, after scheduling the next frame, when an IntersectionObserver (`rootMargin: '80px'`) says the hero is off-screen. The shelf has its own `requestAnimationFrame` loop that only works while its stage is visible (`rootMargin: '120px'`) and only calls `render` when something moved (parallax still easing, hover easing, pot turning) or the scene is marked dirty (resize, scroll, pointer, texture or material swap).
- Shaping reuses the vertex buffers (no per-frame allocation of geometry). Delta time is capped at 0.05 s in both loops.
- **`?fps` overlay:** with `?fps` in the URL, append `div.fps` (`position: fixed; left: 10px; bottom: 10px; z-index: 300; font: 12px/1.3 ui-monospace, monospace; color: #9f9; background: rgba(0,0,0,.7); padding: 6px 8px; border-radius: 6px; white-space: pre`) showing `` `${(1000/ftAvg).toFixed(0)} fps  ${ftAvg.toFixed(1)} ms\ndpr ${dpr}  ${canvas.width}×${canvas.height}` ``. Also record long tasks into `window.__long` as `[startTime, duration]` pairs with a `PerformanceObserver({ type: 'longtask', buffered: true })` inside try/catch.

## 10. Accessibility and honesty

- The aria labels quoted above go on the hero canvas, shelf canvas, shape group ("Start from a shape"), glaze group ("Glaze"), each shape button, each swatch ("<Name> glaze"), class arrows ("Book the <plain name>"), stepper buttons and the "yours" image. The loader, grain, floating preview and giant footer wordmark are `aria-hidden="true"`. The people output and the done message are `aria-live="polite"`. Shape buttons and swatches use `aria-pressed`. The form labels use `for`. Radio inputs stay keyboard-focusable and show the terra outline on their card.
- Reduced motion (`prefers-reduced-motion: reduce`):
  - CSS stops the grain and scroll-cue animations.
  - JavaScript skips Lenis (native scrolling), slows the wheel spin to 0.4×, and shortens firing to 0.3 / 0.6 / 1 s.
  - The GSAP reveals still run.
- Honesty: the footer disclaimer says Barro is a sample business and nothing is real. The booking success message says "This is a demo, so nothing was sent." "Add to bag" only changes its label. No network requests are made other than the CDN scripts, fonts and Poly Haven assets.

## 11. Acceptance checklist

1. The loader shows "Barro" rising into a mask, a 1px bar and a counter that reaches 100, then wipes upward, and the hero copy slides up line by line.
2. During the intro the lump of clay visibly morphs into the cylinder preset while spinning at about 3.6 rad/s on a wheel head with slip arcs and a grey metal rim, inside a dark splash pan.
3. On a wide screen the pot sits right of centre, with the copy bottom-left, the status tag above right, the control bar bottom-right and a brown light pool behind the wheel. At 860px and below, in portrait, the copy is at the top, the pot is lower and the bar spans the width. On a phone on its side the copy is on the left, the pot on the right and the bar at the bottom right.
4. The wet clay is visibly glossy (clearcoat highlights) with irregular horizontal throwing ridges in the geometry, visible in silhouette, and pale slip streaks that show the rotation.
5. Hovering near the clay with a mouse shows a wooden rib with a hole; dragging sideways pulls the wall in or out locally; dragging near the rim changes the height (0.45–2.15) and flares or narrows the lip. All shape buttons un-press on the first drag.
6. Clicking a shape button morphs the pot to that preset within about a second.
7. Selecting a swatch shows a cream ring on it and changes the tag to "<Name>, when fired".
8. Pressing Fire disables the button ("Firing…"), slows the wheel, dims the studio, makes the pot glow red to orange with bloom and a warm backdrop glow, and counts the tag up to about 1,260 °C and back down over about 4.4 s. The pot ends glazed, and the tag reads "Fired" with "<Name> glaze".
9. The fired glaze is darker in the ring troughs and paler on the ridges and rim, stops above an unglazed, flashed clay foot with uneven drips running down, and the foot is matte while the glaze is glossy.
10. After firing, the booking section shows "The pot you made up there" with a transparent-background render of your pot in its glaze. Changing the glaze after firing updates both the pot and this render.
11. Hovering a class row fills it with `--paper-2` from the bottom, shifts the title, rotates the arrow, and shows a 300×340 rendered pot that follows the cursor with lag and tilt. Thumbnails appear in the rows on mobile.
12. The shelf shows four glazed pots on an oak plank with metal brackets in front of a plaster wall with soft shadows. Hovering a pot turns and lifts it and reveals "Add to bag", and the camera parallaxes with the pointer and scroll. On narrow screens there are two planks of two pots.
13. The manifesto words brighten from .14 to full opacity as you scroll; the fact counters run up to 1,260, 6 and 14.
14. The booking form computes €48 × people (1–6) for the selected class, lists 10 upcoming days with no Mondays, validates name and email by focusing the empty or invalid field, and shows the "See you at<br>the wheel." message with the correct sentence. Nothing is sent.
15. The footer's giant "Barro" letters rise in a stagger. `?fps` shows the overlay, the pixel ratio steps down on a slow device and does not bounce back, and `?q=0` holds the lowest quality.
