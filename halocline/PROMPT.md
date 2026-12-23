# Halocline Dive Centre: recreation prompt

A one-page site for Halocline, a sample dive centre on Isla Calma. Scrolling is the dive: a fixed three.js scene goes from the surface to 1,000 m while frosted cards sell the trips. Live at https://emp0-landing.vercel.app/services/web-design/halocline.
Paste everything below the line into the model.

---

Build a single static web page that matches the spec below as exactly as you can. Every number here is taken from the original. Where this prompt gives a formula, use it as written. Do not add sections, copy, effects or libraries that are not listed.

## 1. Deliverable and tech constraints

- One file, `index.html`, `<html lang="en">`. No build step, no bundler, no local asset files. Everything external loads at runtime from the CDNs and URLs below.
- `<head>`:
  - `<meta charset="utf-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`
  - `<title>Halocline Dive Centre</title>`
  - `<meta name="description" content="Dive school and boat trips on Isla Calma. A sample business by Emp0.">`
  - `<meta name="theme-color" content="#0b4a63">`
  - Favicon as an inline SVG data URI: 24×24 viewBox, a circle `cx=12 cy=12 r=11` filled `#0b4a63`, and a wave path `M3 11c3-2 6 2 9 0s6-2 9 0` stroked `#bfefff`, stroke-width 1.6, no fill.
  - Preconnect to `https://fonts.googleapis.com`, `https://fonts.gstatic.com` (crossorigin) and `https://dl.polyhaven.org` (crossorigin).
  - Fonts stylesheet (section 3).
  - All CSS in one inline `<style>`, written in this order so rules of equal specificity resolve the same way: base and canvas → loader → nav → gauge → stops and hero → tag → card, facts, button, hint → final and booking form → footer → `.fps` → `@media (max-width: 860px)` → `@media (max-width: 520px)` → `@media (max-height: 520px) and (orientation: landscape)` → `@media (hover: none)` → `@media (prefers-reduced-motion: reduce)`.
  - Three classic scripts, in this order:
    - `https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js`
    - `https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/ScrollTrigger.min.js`
    - `https://cdn.jsdelivr.net/npm/lenis@1.1.13/dist/lenis.min.js`
  - This import map:
    ```html
    <script type="importmap">
    { "imports": {
      "three": "https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js",
      "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/"
    } }
    </script>
    ```
- One `<script type="module">` at the end of `<body>` imports `* as THREE from 'three'` and, from `three/addons/`: `loaders/GLTFLoader.js`, `postprocessing/EffectComposer.js`, `postprocessing/RenderPass.js`, `postprocessing/UnrealBloomPass.js`, `postprocessing/OutputPass.js`.
- External assets. All are from Poly Haven and licensed CC0. Base: `PH = 'https://dl.polyhaven.org/file/ph-assets/'`.

  | Asset | Kind | Used for |
  |---|---|---|
  | `rock_moss_set_01` | glTF model | instanced reef rocks; its diffuse map also goes on the reef wall |
  | `lambis_shell` | glTF model | one shell near the 12 m stop |
  | `lateral_sea_marker` | glTF model | the buoy at the surface |
  | `coral_ground_02` | texture (`diff`, `nor_gl`) | the 40 m ledge |
  | `coral_stone_wall` | texture (`diff`, `nor_gl`) | the reef wall |
  | `coral_gravel` | texture (`diff`) | the shallow sand |
  | `rusty_metal_02` | texture (`diff`, `nor_gl`) | the wreck |

  - Model URL: `${PH}Models/gltf/1k/${id}/${id}_1k.gltf`
  - Texture URL: `${PH}Textures/jpg/1k/${id}/${id}_${map}_1k.jpg`
- Poly Haven URL rewrite. Poly Haven stores a glTF's buffers and images in different folders from the relative paths written inside the `.gltf`. Load every model through its own `THREE.LoadingManager` whose URL modifier takes the file name (last path segment) and rewrites it:
  ```js
  manager.setURLModifier((url) => {
    const f = url.split('/').pop();
    if (f.endsWith('.bin')) return `${PH}Models/gltf/8k/${id}/${f}`;
    if (f.endsWith('.jpg') || f.endsWith('.png')) return `${PH}Models/jpg/1k/${id}/${f}`;
    return url;
  });
  return new GLTFLoader(manager).loadAsync(`${PH}Models/gltf/1k/${id}/${id}_1k.gltf`);
  ```
  On small touch screens, `LITE = touch && Math.min(innerWidth, innerHeight) < 700`, skip the fine relief maps, which cost megabytes and cannot be seen there. Before the `.jpg`/`.png` line, return a 1×1 GIF for any file whose name includes `_nor_gl_` or `_arm_`, except files that start with `rock_`:
  ```js
  const FLAT = { nor_gl: 'data:image/gif;base64,R0lGODlhAQABAPAAAICA/wAAACH5BAAAAAAALAAAAAABAAEAAAICRAEAOw==',   // flat normal
                 arm: 'data:image/gif;base64,R0lGODlhAQABAPAAAP/IAAAAACH5BAAAAAAALAAAAAABAAEAAAICRAEAOw==' };  // plain AO/roughness/metal
  ```
  The `.bin` URL uses the `8k` folder while the `.gltf` and images use `1k`; keep it that way.
- Texture helper: `TextureLoader.load`, then `wrapS = wrapT = RepeatWrapping`, `repeat.set(...)`, `colorSpace = SRGBColorSpace` for `diff` maps and `NoColorSpace` for normal maps, `anisotropy = 8`. On error resolve `null`. When `LITE`, resolve `null` for every `nor_gl` map without requesting it. A missing asset must never break the page; the scene keeps its flat colours.
- Shared helpers. All "random" placement uses this seeded generator (mulberry32), so layouts are the same on every load:
  ```js
  const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
  const ss = (a, b, v) => { const t = clamp((v - a) / (b - a)); return t * t * (3 - 2 * t); };
  const mix = (a, b, t) => a + (b - a) * t;
  function seeded(a) { return () => { a |= 0; a = a + 0x6D2B79F5 | 0; let t = Math.imul(a ^ a >>> 15, 1 | a);
    t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t; return ((t ^ t >>> 14) >>> 0) / 4294967296; }; }
  const rnd = seeded(7); // shared: light rays, then snow, then plankton, then bubbles at runtime
  ```
  Other seeds: island 3, ledge 5, shallows 9, wall 11, rocks 21, fish 31, jellies 41. Keep the order of calls described in each section, because the order decides the layout.
- Flags: `reduced = matchMedia('(prefers-reduced-motion: reduce)').matches`, `touch = matchMedia('(hover: none)').matches`, `params = new URLSearchParams(location.search)`.

## 2. Concept

Halocline is a sample dive school and boat-trip business at Punta Sal harbour on Isla Calma. The page is one continuous dive. A fixed full-screen WebGL canvas sits behind the content, and scroll position maps to a depth in metres: 0 m at the top and 1,000 m at the booking form. The hero is an over-under shot: the upper part shows the sky, the island and a bobbing buoy, the lower part the water below, split by a moving waterline. As you scroll, the waterline lifts off the top of the screen and you sink past a snorkelling reef (5 m), a reef wall (12 m, 18 m), a manta overhead (30 m), a wreck lit by a diver's torch (40 m), glowing jellyfish in the twilight zone (200 m) and finally the dark, where an anglerfish's lure lights the booking card. The water colour, fog, light, caustics, light shafts and camera angle all follow depth. A dive-computer gauge on the right reads depth, light, water temperature and pressure. Moving the pointer scatters the fish and lights the plankton.

## 3. Art direction

- CSS custom properties on `:root`:
  ```css
  --foam: #eefaff;
  --foam-2: rgba(238, 250, 255, .7);
  --foam-3: rgba(238, 250, 255, .42);
  --line: rgba(238, 250, 255, .18);
  --navy: #06263a;
  --lure: #9ff3ff;
  --display: "Bricolage Grotesque", system-ui, sans-serif;
  --sans: "Onest", system-ui, sans-serif;
  --gutter: clamp(16px, 4vw, 64px);
  --ease: cubic-bezier(.16, 1, .3, 1);
  ```
- Fonts: `https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wdth,wght@12..96,75..100,300..700&family=Onest:wght@400;500;600&display=swap`. Bricolage Grotesque (variable: optical size 12–96, width 75–100, weight 300–700) is the display face, always narrowed with `font-variation-settings: "wdth" …`. Onest 400/500/600 is the body face.
- Base: `* { box-sizing: border-box }`. `html { background: #0b4a63 }`. `body`: margin 0, transparent background, colour `--foam`, `--sans` 16px, line-height 1.55, `-webkit-font-smoothing: antialiased`, `overflow-x: hidden`. `body.loading { overflow: hidden }`. Links inherit colour with no underline. Buttons, inputs and selects inherit font and colour; buttons have no background, border or padding and use `cursor: pointer`. `:focus-visible` is `2px solid var(--lure)`, offset 3px, radius 6px. Add Lenis's CSS: `html.lenis, html.lenis body { height: auto }` and `.lenis.lenis-smooth { scroll-behavior: auto !important }`.
- Display type sizes:

  | Element | Size | Weight | Line-height | Letter-spacing | wdth |
  |---|---|---|---|---|---|
  | Hero `h1` | `clamp(46px, min(7.6vw, 12vh), 132px)`, max-width 12ch, margin `14px 0 0` | 600 | .88 | -0.035em | 78 |
  | Card `h2` | `clamp(36px, 3.6vw, 58px)`, margin `16px 0 16px` | 600 | .95 | -0.03em | 82 |
  | Booking `h2` | `clamp(40px, 4vw, 64px)`, margin `0 0 12px` | 600 | .95 | -0.03em | 82 |
  | Gauge depth | `clamp(46px, 5vw, 76px)`, tabular numbers | 300 | .9 | -0.03em | 80 |
  | Wordmark | 23px | 650 | – | -0.01em | 85 |
  | Loader mark | 22px | 600 | – | .02em | 85 |

- Tag (`.tag`): inline-flex, gap 10px, baseline-aligned, 12px, letter-spacing .16em, uppercase, `--foam-3`. Its `<b>` is the display face, 600, 15px, letter-spacing .02em, `--foam`.
- Frosted card (`.card`): `width: min(500px, 100%)`, padding `clamp(24px, 2.6vw, 38px)`, radius 18px, background `rgba(3, 28, 44, .28)`, border `1px solid rgba(238, 250, 255, .14)`, `backdrop-filter: blur(14px) saturate(130%)` with the `-webkit-` version too. Body paragraphs (`.card > p`): margin `0 0 22px`, `--foam-2`.
- Facts list (`ul.facts`): flex, wrap, no bullets, margin `0 0 24px`, padding 0, `border-top: 1px solid var(--line)`. Each `li` is `flex: 1 1 33%` with padding `12px 14px 0 0`. The label `span` is block, 11px, letter-spacing .14em, uppercase, `--foam-3`; the value `strong` is 500, 15px.
- Button (`.book-btn`): inline-flex, gap 10px, padding `12px 20px`, radius 999px, background `--foam`, colour `--navy`, 600, 14.5px, transition `transform .4s var(--ease), box-shadow .4s`. On hover it moves up 2px and gets `box-shadow: 0 10px 30px rgba(0, 20, 40, .35)`. It ends in a 14×14 down-arrow SVG (viewBox `0 0 14 14`, path `M7 1v12M2 8l5 5 5-5`, stroke `currentColor`, stroke-width 1.6, no fill).
- Hint (`p.hint`): `.card > p.hint { margin: 14px 0 0; font-size: 13.5px; color: var(--lure) }`. The selector must beat `.card > p`, so the hint renders cyan (`--lure`) with a 14px top margin.
- Booking card (`.booking`): declares `--lx: 80%; --ly: 10%; --glow: 0;`, position relative, `width: min(560px, 100%)`, padding `clamp(26px, 3vw, 42px)`, radius 20px, `border: 1px solid rgba(159, 243, 255, calc(.08 + var(--glow) * .25))`, background `radial-gradient(420px 320px at var(--lx) var(--ly), rgba(120, 235, 255, calc(var(--glow) * .22)), transparent 70%), rgba(2, 10, 18, .55)`, `backdrop-filter: blur(10px)` (plus `-webkit-`). JavaScript drives the three custom properties so the card glows where the lure is (section 6.17).

## 4. Page structure, in DOM order

`<body class="loading">` contains, in this order:

1. `<canvas id="gl">`: `position: fixed; inset: 0; width: 100%; height: 100%; display: block; z-index: 0; touch-action: pan-y`. `aria-label="The water off Isla Calma. Scrolling takes you deeper; moving the pointer scares the fish, and clicking lets out bubbles."`
2. Loader `div.loader#loader` with `aria-hidden="true"`: fixed, inset 0, z-index 100, background `#0b4a63`, content centred with grid. Inside it is a column with gap 16px:
   - `.bubbles`: a 60×70px box holding three `<i>` circles. Each is absolute at bottom 0, round, with border `1.5px solid rgba(238,250,255,.7)`, starts at opacity 0 and runs `rise 2.2s ease-in infinite`. Bubble 1: left 18px, 10×10. Bubble 2: left 32px, 7×7, delay .6s. Bubble 3: left 24px, 13×13, delay 1.2s. Keyframes `rise`: 0% `translateY(0) scale(.6)`, opacity 0; 15% opacity 1; 100% `translateY(-64px) scale(1.15)`, opacity 0.
   - `.loader-mark`: the text "Halocline".
   - `.loader-depth#loader-depth`: display face, 13px, letter-spacing .18em, uppercase, `--foam-3`, tabular numbers. Initial text "Equalising · 0%".
3. Header `header.nav.sky#nav`: fixed to the top, z-index 20, flex with space-between, gap 18px, padding `22px var(--gutter)`, `transition: color .5s, transform .6s var(--ease)`. `.nav.sky` sets the colour to `--navy`. `.nav.hide:not(:has(:focus-visible))` moves it out of view with `transform: translateY(-110%)` (section 7).
   - Wordmark `a.wordmark[href="#top"]`: flex, gap 10px. A 22×22 SVG (viewBox `0 0 24 24`, no fill, stroke `currentColor`, stroke-width 1.6) with `<circle cx="12" cy="12" r="10.5"/>` and `<path d="M2.5 11c3-2 6.3 2 9.5 0s6.5-2 9.5 0"/>`, then the text "Halocline".
   - `nav.nav-links` (flex, gap 28px, 14px): "Trips" → `#s1`, "Courses" → `#s3`, "The wreck" → `#s5`, and the pill "Book a dive" → `#book`. Plain links sit at opacity .8 and go to 1 on hover (transition .3s). `.pill`: padding `10px 18px`, radius 999px, `1px solid currentColor`, 500, transitions on background and colour of .3s. Hover: background `--foam`, colour `--navy`, border `--foam`. Hover while `.sky`: background `--navy`, colour `--foam`, border `--navy`.
4. Gauge `aside.gauge.off#gauge` with `aria-label="Depth"`: fixed, `right: var(--gutter)`, `top: 50%`, `translateY(-50%)`, z-index 15, flex, gap 18px, `pointer-events: none`, `transition: opacity .6s`. `.off` sets opacity 0. Inside is `.gauge-wrap` (flex, gap 18px, height `min(62vh, 520px)`) holding:
   - `.readout`: a column, vertically centred, right-aligned, gap 14px.
     - `.depth`: `<span id="d-m">0.0</span><small>m</small>`. The `small` is .36em, 500, letter-spacing 0, margin-left 4px, `--foam-2`.
     - `.stats`: a two-column grid (`auto auto`), gap `4px 14px`, 12px, letter-spacing .06em, `--foam-3`, tabular numbers. Pairs: `Light` / `<b id="d-light">100%</b>`, `Water` / `<b id="d-temp">26 °C</b>`, `Pressure` / `<b id="d-bar">1.0 bar</b>`. The `b` values are `--foam`, 500, right-aligned.
   - `.track#track`: a vertical 1px line (`--line` background, margin `6px 0`, `pointer-events: auto`) containing `span.dot#track-dot`. The dot is absolute at left -4px, 9×9, round, `--foam`, with `box-shadow: 0 0 0 4px rgba(238,250,255,.16)` and `translateY(-50%)`. JavaScript adds the stop buttons (section 7).
     - Track buttons: absolute at left 12px, `translateY(-50%)`, 11px, letter-spacing .08em, `--foam-3`, no wrapping, colour transition .3s. A `::before` tick 7×1px in `--line` sits at left -15px, top 50%. Hover and `.on` turn the label `--foam`.
5. `main#top` (`position: relative; z-index: 2`) with eight `section.stop` elements. Each carries `data-m`, the depth in metres it stands for. `.stop` is `position: relative; min-height: 135svh; display: flex; align-items: center; padding: 0 var(--gutter)`.

### Stop 0: hero, `section.stop.hero#s0[data-m="0"]`
`.hero` overrides to `min-height: 100svh; display: block; padding: 0`.
- `.hero-sky`: absolute, `left/right: var(--gutter)`, `bottom: 56%`, colour `--navy`. Its tag text is `rgba(6, 38, 58, .66)` and its `b` is `--navy`.
  - Tag: **Isla Calma** Punta Sal harbour
  - `h1`: "Dive school and boat trips on Isla Calma."
- `.hero-sea`: absolute, `left: var(--gutter)`, `top: 50%`, `margin-top: 40px`, `max-width: 27rem`.
  - `p` (margin 0, 17px, `--foam`, `text-shadow: 0 1px 14px rgba(3, 40, 60, .55)`): "Small groups from the harbour at Punta Sal, from a first snorkel to the wreck at 40 metres."
  - `.cue`: margin-top 26px, flex, gap 12px, 12px, letter-spacing .16em, uppercase, `--foam`, `text-shadow: 0 1px 10px rgba(3, 40, 60, .55)`. It holds an `<i>` and the text "Scroll to go under". The `<i>` is 1×36px in `--line` with overflow hidden; its `::after` is a 40%-tall `--foam` bar animating `cue 2.2s var(--ease) infinite` from `translateY(-100%)` to `translateY(260%)`.

### Stops 1–6: one `.card` each
Each card holds a `.tag`, an `h2`, a `p`, a `ul.facts`, then (stops 1–5) a `button.book-btn` with `data-trip` and the arrow SVG, and sometimes a `p.hint`. Every hint has a `data-touch` attribute. When `touch` is true, JavaScript replaces the hint's text with the `data-touch` text at start-up.
Markup patterns: a tag is `<span class="tag"><b>5 m</b> Snorkel</span>`; a fact is `<li><span>Price</span><strong>€45</strong></li>`; a hint is `<p class="hint" data-touch="…">…</p>`. Below, **bold** marks the `<b>` or `<strong>` part.

1. `#s1`, `data-m="5"`
   - Tag: **5 m** Snorkel
   - `h2`: "Snorkel the house reef"
   - `p`: "Two hours over the reef in front of the dive centre, with a guide in the water the whole time. Masks and fins are included."
   - Facts: Price **€45** · Ages **8 and up** · Leaves **09:00, 14:00**
   - Button `data-trip="snorkel"`: "Book this trip"
   - Hint: "Move through the water and the fish will scatter." Touch version: "Touch the water to scare the fish."
2. `#s2`, `data-m="12"`
   - Tag: **12 m** First dive
   - `h2`: "Try diving in one morning"
   - `p`: "A lesson in the shallows, then a guided dive to 12 metres along the reef wall. You don't need a certificate."
   - Facts: Price **€95** · Ages **10 and up** · Takes **4 hours**
   - Button `data-trip="try"`: "Book this dive"
3. `#s3`, `data-m="18"`
   - Tag: **18 m** Course
   - `h2`: "Get certified in four days"
   - `p`: "The Open Water course: two days of skills in the bay, then four dives at sea. Afterwards you can dive to 18 metres anywhere in the world."
   - Facts: Price **€420** · Group **Up to 4** · Starts **Mondays**
   - Button `data-trip="openwater"`: "Book the course"
   - Hint: "Click anywhere in the water to breathe out." Touch version: "Tap the water to breathe out."
4. `#s4`, `data-m="30"`
   - Tag: **30 m** Manta Point
   - `h2`: "Mantas, March to June"
   - `p`: "Manta rays come to a ridge off the north point to be cleaned by small fish. We wait at 30 metres and let them come to us. Look up."
   - Facts: Price **€110 a dive** · Needs **Advanced certificate**
   - Button `data-trip="manta"`: "Book Manta Point"
5. `#s5`, `data-m="40"`
   - Tag: **40 m** Wreck
   - `h2`: "The Santa Brígida"
   - `p`: "A cargo steamer that sank in a storm in 1931 and still sits upright on a ledge at 40 metres. If you need it, deep-dive training is included."
   - Facts: Price **€160** · Needs **Deep certificate or our course**
   - Button `data-trip="wreck"`: "Book the wreck"
6. `#s6`, `data-m="200"`
   - Tag: **200 m** Twilight zone
   - `h2`: "This is where daylight runs out"
   - `p`: "We don't dive this deep, but plenty lives here, and most of it makes its own light."
   - Hint: "Move through the water and the plankton will light up." Touch version: "Drag through the water to light up the plankton."
   - No facts and no button.

### Stop 7: the bottom, `section.stop.final#book[data-m="1000"]`
`.final`: `min-height: 120svh; flex-direction: column; justify-content: center; align-items: flex-start`.
- `div.booking#booking` contains `form#form[novalidate]`:
  - Tag: **1,000 m** As deep as it gets
  - `h2` with inline `style="margin-top:14px"`: "Book a dive"
  - `p`: "Tell us what you'd like to do and when. We'll reply within a day with a time and what to bring." (`.booking > form > p` and `.sent p` use `--foam-2` with margin `0 0 22px`.)
  - `div.trips#trips`: a grid of two equal columns (`repeat(2, minmax(0, 1fr))`), gap 8px, margin-bottom 16px. JavaScript fills it from this table, first item checked:

    | id | label | price |
    |---|---|---|
    | snorkel | House reef snorkel | €45 |
    | try | Try diving | €95 |
    | openwater | Open Water course | €420 |
    | manta | Manta Point | €110 |
    | wreck | Santa Brígida wreck | €160 |

    Markup per item: `<div class="trip"><input type="radio" name="trip" id="t-${id}" value="${id}"><label for="t-${id}">${name}<b>${price}</b></label></div>`. The input is visually hidden (absolute, opacity 0, `pointer-events: none`). The label is flex with space-between, gap 8px, padding `12px 14px`, radius 12px, `1px solid var(--line)`, 14px, `cursor: pointer`, with transitions of .3s on border colour and background. Its `b` is 500 in `--foam-2`. Checked: border `--lure`, background `rgba(159, 243, 255, .08)`. Keyboard focus: `outline: 2px solid var(--lure); outline-offset: 2px` on the label.
  - Two `.row`s (grid `1fr 1fr`, gap 16px), each with two `.field`s (a column, gap 6px, margin-bottom 16px). The labels are 11px, letter-spacing .14em, uppercase, `--foam-3`. The inputs have background `rgba(238,250,255,.04)`, `1px solid var(--line)`, radius 12px, padding `12px 14px`, 16px text, `color-scheme: dark`, and a .3s border transition. On focus there is no outline and the border becomes `--lure`.
    - "Date": `input#date[type=date][required]`. "People": `input#people[type=number][min=1][max=8][value=2][required]`.
    - "Name": `input#name[autocomplete=name][required]`. "Email": `input#email[type=email][autocomplete=email][required]`.
  - `button.book-btn.submit[type=submit]`: "Send booking request". It has width 100%, centred content, padding 16px, margin-top 6px and background `--lure`.
- `div.sent[aria-live="polite"]` (hidden until `.booking.done`; then the form hides). It contains `h2` "Request ready" (margin-bottom 14px), `p#sent-text`, `p` "On a real site this would go to the dive centre's inbox. This is a demo, so nothing was sent." and `button.book-btn#again[type=button]` "Start again".
- `footer`: margin-top 12vh, width 100%, flex with space-between, gap 18px, wrapping, 12.5px, `--foam-3`, padding-bottom 30px. Links are `--foam-2`. Two spans:
  - "Halocline is a sample business. Emp0 made this site to show our web design work; the trips, prices and wreck are not real."
  - "Rocks, shell, buoy and textures: Poly Haven (CC0) · " followed by `<a href="https://emp0.com">Made by Emp0</a>`

## 5. Depth model

```js
const STOPS = [0, 5, 12, 18, 30, 40, 200, 1000];
const COLS = [[0.30, 0.80, 0.84], [0.10, 0.62, 0.74], [0.04, 0.45, 0.62], [0.03, 0.34, 0.52],
              [0.02, 0.22, 0.38], [0.015, 0.15, 0.29], [0.005, 0.045, 0.10], [0.0, 0.008, 0.022]];
function waterAt(m, out) { // linear blend between neighbouring stops; red is lost first, then green
  let i = 0; while (i < STOPS.length - 2 && m > STOPS[i + 1]) i++;
  const t = clamp((m - STOPS[i]) / (STOPS[i + 1] - STOPS[i])), a = COLS[i], b = COLS[i + 1];
  return out.setRGB(mix(a[0], b[0], t), mix(a[1], b[1], t), mix(a[2], b[2], t), THREE.SRGBColorSpace);
}
const yOf = (m) => (m <= 45 ? -m : -45 - (m - 45) * (55 / 955)); // first 45 m 1:1, then 955 m in 55 units
const lightAt = (m) => Math.exp(-m / 22);
```
The COLS values are sRGB and are converted to linear by `setRGB(..., SRGBColorSpace)`. World y = 0 is the sea surface; 1,000 m is y = -100.

Scroll to depth. `stops = [...document.querySelectorAll('.stop')]`. `measure()` runs at boot and on every resize. It builds one anchor per stop, eight in all:
```js
anchors = stops.map((s, i) => { const r = s.getBoundingClientRect(), top = r.top + scrollY;
  return { y: i === 0 ? 0 : top + r.height * 0.5 - innerHeight * 0.5, m: +s.dataset.m }; });
anchors[anchors.length - 1].y = Math.min(anchors[anchors.length - 1].y, document.documentElement.scrollHeight - innerHeight);
function depthFromScroll(y) {
  if (y <= anchors[0].y) return 0;
  for (let i = 0; i < anchors.length - 1; i++) { const a = anchors[i], b = anchors[i + 1];
    if (y <= b.y) { const t = (y - a.y) / (b.y - a.y); return mix(a.m, b.m, ss(0, 1, t) * 0.6 + t * 0.4); } }
  return anchors[anchors.length - 1].m;
}
```
So each stop's depth is reached exactly when its section is centred in the viewport, and the last one at the bottom of the page. Each frame: `depthTarget = depthFromScroll(scrollY)`, then `depthM += (depthTarget - depthM) * (1 - Math.exp(-dt * 5))`, with `dt = min(0.05, frame seconds)`. Use `m = depthM` everywhere below. `light = lightAt(m)`.

Gauge read-outs (written only when the string `${depth text}|${Math.round(light * 100)}` changes):
- Depth: `m < 10 ? m.toFixed(1) : Math.round(m).toLocaleString()`.
- Light: `${Math.max(0, Math.round(light * 100))}%`.
- Water: `` `${Math.round(m < 40 ? 26 - m * 0.12 : m < 200 ? 21 - (m - 40) * 0.06 : Math.max(4, 11.4 - (m - 200) * 0.009))} °C` ``.
- Pressure: `` `${(1 + m / 10).toFixed(1)} bar` ``.
- Track position, as a fraction of the track height (also used for the button positions): `m <= 45 ? (m / 45) * 0.62 : 0.62 + (Math.log10(m / 45) / Math.log10(1000 / 45)) * 0.38`. The dot's `top` is that fraction × 100%. The button closest to the current depth in track space gets `.on`, but only when `m > 2`.
- The gauge has `.off` while `m < 0.8`. The nav has `.sky` while `m < 0.4`.

## 6. 3D spec

### 6.1 Renderer and cameras
- `new THREE.WebGLRenderer({ canvas, antialias: true, powerPreference: 'high-performance' })` inside try/catch. WebGL is usable only if the renderer exists and `renderer.capabilities.isWebGL2`. Otherwise add `fallback` to `<html>` (section 11).
- `toneMapping = ACESFilmicToneMapping`, `toneMappingExposure = 1.0`. The output colour space stays three's default (sRGB).
- `scene`. `camera = PerspectiveCamera(50, 1, 0.1, 900)` underwater. `camA = PerspectiveCamera(50, 1, 0.1, 2000)` above the surface, used only for the over-under hero.
- On resize, for both cameras: aspect = w/h, and `fov = w < h ? 64 : 50`.
- Shared uniforms: `U = { time: { value: 0 }, caus: { value: 1 }, depth: { value: 0 } }`. Each frame `t = now / 1000`, where `now` is the requestAnimationFrame timestamp, and `U.time = t`. `U.depth = m` is set but no shader reads it.

### 6.2 Camera motion, every frame
```js
const portrait = innerWidth < innerHeight, y = yOf(m);
const look = -0.1 - 0.12 * ss(2, 12, m) + 0.62 * ss(24, 29, m) * (1 - ss(33, 38, m))
           - 0.3 * ss(36, 42, m) * (1 - ss(46, 70, m));                 // pitch: down, up for the manta, down at the wreck
const yaw = -0.22 + 0.18 * ss(36, 44, m) * (1 - ss(50, 80, m)) + (pointerOn && !touch ? ndc.x * -0.03 : 0);
camera.position.set(portrait ? 1.2 : 0.6, y - 0.6, 7);                       // y = yOf(m), so no jump near the surface
camera.rotation.set(look + (pointerOn && !touch ? ndc.y * 0.02 : 0), yaw, 0, 'YXZ');
camA.position.set(camera.position.x, 1.1, 7); camA.rotation.set(-0.13, yaw, 0, 'YXZ');
```
The reef wall is to the right of the camera; the camera hangs off it looking out. The y position jumps from -0.6 to y - 0.6 when `m` reaches 0.5. That is in the original.

### 6.3 Water and sky dome
- `SphereGeometry(500, 48, 24)`, `ShaderMaterial` with `side: BackSide`, `depthWrite: false`, `fog: false`. `frustumCulled = false`, `renderOrder = -10`. Each frame its position is set to the active camera's.
- Vertex shader: `vDir = normalize(position)`, `gl_Position = p.xyww` so it sits on the far plane.
- Uniforms: `uUp`, `uDown`, `uLight`, `uAbove`, `uTime`, and `uSun = normalize(0.3, 0.75, -0.6)`, which the surface shader shares. Each frame: `water = waterAt(max(m, 0.5))`, `uUp = water × 1.7`, `uDown = water × 0.35`, `uLight = light`.
- Fragment shader, which ends with `#include <tonemapping_fragment>` and `#include <colorspace_fragment>`:
  ```glsl
  vec3 d = normalize(vDir); vec3 col;
  if (uAbove > .5) {                                   // sky over the island
    vec3 hz = vec3(.86, .93, .95), zen = vec3(.22, .5, .78);
    col = mix(hz, zen, pow(clamp(d.y, 0., 1.), .55));
    float s = max(dot(d, uSun), 0.);
    col += vec3(1., .95, .85) * (pow(s, 900.) * 6. + pow(s, 12.) * .25);
    col = mix(col, vec3(.55, .72, .76), smoothstep(.02, -.05, d.y));
  } else {                                             // water gradient + Snell's window overhead
    col = mix(uDown, uUp, smoothstep(-.75, .95, d.y));
    float win = smoothstep(.6, .86, d.y);
    float ripple = .5 + .5 * sin(d.x * 40. + uTime * 1.3) * sin(d.z * 37. - uTime * 1.1);
    col += uUp * win * (1.1 + ripple * .25) * uLight;
  }
  gl_FragColor = vec4(col, 1.);
  ```

### 6.4 Sea surface
- `PlaneGeometry(1200, 1200, 1, 1).rotateX(-Math.PI / 2)` at y = 0. `ShaderMaterial` with `side: DoubleSide` and `fog: false`. The vertex shader passes the world position `vW`. Uniforms: `uTime`, `uCam` (camera position, set before each render), `uSun`, `uUnder` (= `water` each frame) and `uLight` (= `0.6 + 0.4 * light`).
- Analytic wave normal from a sum of four cosines:
  ```glsl
  vec2 grad(vec2 p, float t){ vec2 g = vec2(0.);
    g += vec2(cos(p.x * .9 + t * 1.2), cos(p.y * .7 + t * .9)) * .09;
    g += vec2(cos(dot(p, vec2(1.9, 1.3)) + t * 1.9)) * vec2(1.9, 1.3) * .03;
    g += vec2(cos(dot(p, vec2(-3.1, 2.3)) - t * 2.6)) * vec2(-3.1, 2.3) * .012;
    g += vec2(cos(dot(p, vec2(6.3, -5.1)) + t * 3.7)) * vec2(6.3, -5.1) * .004;
    return g; }
  // main: g = grad(vW.xz, uTime); n = normalize(vec3(-g.x, 1., -g.y)); v = normalize(vW - uCam); dist = length(vW - uCam);
  if (gl_FrontFacing) {                     // from above
    float fres = .03 + .97 * pow(1. - max(dot(-v, n), 0.), 5.);
    vec3 r = reflect(v, n);
    vec3 sky = mix(vec3(.82, .9, .93), vec3(.26, .52, .78), pow(clamp(r.y, 0., 1.), .6));
    col = mix(vec3(.03, .26, .33), sky, fres);
    col += vec3(1., .96, .88) * pow(max(dot(r, uSun), 0.), 420.) * 9.;
    col = mix(col, vec3(.6, .76, .8), smoothstep(40., 260., dist));
  } else {                                  // from below: sky inside Snell's window, the deep outside it
    vec3 nb = -n;
    float win = smoothstep(.62, .7, v.y + dot(nb.xz, nb.xz) * .8);
    vec3 inside = vec3(.75, .95, 1.) * (1.2 + .4 * pow(max(dot(normalize(v + vec3(g.x, 0., g.y) * 2.), uSun), 0.), 30.));
    col = mix(uUnder * .7, inside, win) * uLight;
    col = mix(col, uUnder, smoothstep(10., 60., dist));
  }
  ```
  End with the tonemapping and colorspace includes, as in the dome.

### 6.5 Island on the horizon (seen only from above)
`PlaneGeometry(520, 40, 160, 1)` with `r = seeded(3)` and seven bumps `[r()*6.28, 0.5 + r()*3, r()]` (phase, frequency, amplitude). Every top-row vertex (y > 0) gets, with `x = px / 520`: `h = Σ sin(x·f·6.28 + ph)·a`, then `y = 6 + max(0, h*6 + 10*exp(-((x+0.12)/0.12)²) + 5*exp(-((x-0.22)/0.08)²))`. Bottom-row vertices go to y = -2. `MeshBasicMaterial({ color: new THREE.Color(0.47, 0.6, 0.62), fog: false })`, position `(-40, 0, -330)`.

### 6.6 Lights and fog
- `sun = DirectionalLight(0xfff4e0, 2.4)` at `(6, 30, 8)`; add its target to the scene. Each frame: `intensity = 2.6 * light`, colour `setRGB(1, mix(0.96, 1, ss(0, 30, m)), mix(0.88, 1.05, ss(0, 30, m)))`.
- `hemi = HemisphereLight(0x9fe6ff, 0x0a2230, 1.0)`. Each frame: `intensity = 0.25 + 0.9 * light`, sky colour `= up`, ground colour `= down`.
- `scene.fog = FogExp2(0x0b4a63, 0.03)`. Each frame: colour `= water`, `density = 0.022 + 0.022 * ss(0, 45, m) + 0.025 * ss(45, 200, m)`. The over-under pass overrides this (6.19).
- `U.caus = Math.exp(-m / 14) * 1.1`.

### 6.7 Caustics on every real surface
`underwater(mat, causticScale = 1)` sets `mat.onBeforeCompile`. Apply it to the wall, ledge, shallows, every rock material (cloned), the shell's materials and the wreck. Do not apply it to the fish, manta, buoy or mooring line.
```glsl
// vertex: after #include <common> add `varying vec3 vCw;`; after #include <project_vertex>:
vec4 cw0 = vec4(transformed, 1.);
#ifdef USE_INSTANCING
  cw0 = instanceMatrix * cw0;
#endif
vCw = (modelMatrix * cw0).xyz;
// fragment: after #include <common>
varying vec3 vCw; uniform float uTime, uCaus;
float causticBand(vec2 p, float t){ vec2 q = p; float c = 0.;
  for (int i = 0; i < 4; i++) { float fi = float(i);
    q += vec2(sin(q.y * 1.3 + t * .7 + fi), cos(q.x * 1.1 - t * .6 + fi * 1.7)) * .5; c += sin(q.x + q.y); }
  return pow(.5 + .5 * sin(c * 1.4), 7.); }
// fragment: after #include <lights_fragment_end>
vec3 upV = normalize((viewMatrix * vec4(0., 1., 0., 0.)).xyz);
float facing = clamp(dot(normal, upV) * .8 + .25, 0., 1.);
vec2 cp = vCw.xz * K + vCw.y * .05;        // K = (0.42 * causticScale).toFixed(3), baked into the source
float cst = causticBand(cp, uTime) * .7 + causticBand(cp * 1.7 + 3.1, uTime * 1.2) * .5;
reflectedLight.directDiffuse += diffuseColor.rgb * cst * facing * uCaus * 2.2;
```
Hook `uTime` and `uCaus` to the shared uniforms. Caustic scales: wall 1, ledge 0.8, shallows 1, rocks 1, shell 1, wreck 0.5.

### 6.8 Reef wall, seabeds and rocks
- Wall: `PlaneGeometry(120, 120, 60, 70)`. Displace z by twelve sine terms from `seeded(11)`, each `[r()*0.2, r()*0.2, r()*6.28, 0.6 + r()*2.2]` = (a, b, phase, amp): `z = Σ sin(x*a + y*b + ph) * amp`. Recompute normals. `rotation.y = -π/2 + 0.12`, position `(11.5, -62, -20)`. Material: `MeshStandardMaterial({ color: 0x8a9a8c, roughness: 0.95 })`, caustic scale 1.
- Seabed builder: a heightfield that is flat (with bumps) inside a rectangle and falls away steeply outside it, so it never shows an edge:
  ```js
  function seabed(cx, cz, size, rect /* [xMin, xMax, zMin, zMax] */, base, drop, mat, seed) {
    const g = new THREE.PlaneGeometry(size, size, 90, 90).rotateX(-Math.PI / 2), p = g.attributes.position, r = seeded(seed);
    for (let i = 0; i < p.count; i++) {
      const x = p.getX(i) + cx, z = p.getZ(i) + cz;
      const dx = Math.max(rect[0] - x, 0, x - rect[1]), dz = Math.max(rect[2] - z, 0, z - rect[3]), out = Math.hypot(dx, dz);
      const bump = Math.sin(x * 0.21 + 1) * 0.7 + Math.sin(z * 0.17) * 0.9 + Math.sin((x + z) * 0.6) * 0.25 + (r() - 0.5) * 0.25;
      p.setY(i, base + bump - drop * ss(0, 12, out) - out * 0.15);
    }
    g.computeVertexNormals(); const m = new THREE.Mesh(g, mat); m.position.set(cx, 0, cz); return m;
  }
  ```
  - Ledge (40 m): `seabed(-25, -40, 150, [-60, 6, -100, -7], -52, 70, ledgeMat, 5)`. `ledgeMat = MeshStandardMaterial({ color: 0x9a9a88, roughness: 1 })`, caustic scale 0.8.
  - Shallows: `seabed(-40, -40, 120, [-80, -18, -85, -22], -15, 55, shallowMat, 9)`. `shallowMat = MeshStandardMaterial({ color: 0xc8c0a8, roughness: 1 })`, caustic scale 1.
- Surface textures, loaded in parallel:
  - Ledge: `coral_ground_02` diff + nor_gl, repeat 7×7, colour `0xd0cbb8`.
  - Shallows: `coral_gravel` diff, repeat 8×6, colour `0xe4dccb`.
  - Wall: `coral_stone_wall` diff + nor_gl, repeat 6×7, colour `0xb0b6a6`, but only if the wall has no map yet; otherwise it takes only the normal map.
- Rocks (`rock_moss_set_01`): collect every mesh in the glTF. For each mesh, call `geometry.center()`, compute its bounding sphere and set `base = 1 / radius`. Clone its material, wrap the clone with `underwater()`, and set its colour to `0xb9c8bb`. With `r = seeded(21)` and `per = touch ? 12 : 18`:
  - An `InstancedMesh` of `per` rocks along the wall. Each rock uses, in this order of `r()` calls: `y = 2 - r()**0.9 * 50`; `z = 6 - r() * 52`; `near = y > -4`; `sc = (near ? 1.4 : 2.2) + r() * (near ? 1.6 : 3.4)`; position `(5.6 + r()*3.8 + max(0, -y - 30)*0.08, min(y, -1.4 - sc*0.75), z)`; rotation Euler `(r()*6.28, r()*6.28, r()*6.28)`; uniform scale `sc * base`.
  - A second `InstancedMesh` of 5 rocks on the ledge around the wreck: position `(-26 + r()*22, -52, -34 - r()*36)`, Euler `(r(), r()*6.28, r())`, scale `(1.4 + r()*2.6) * base`.
  - One `seeded(21)` generator is shared in loop order: mesh 1's wall rocks, mesh 1's ledge rocks, mesh 2's wall rocks, and so on. Both instanced meshes of a source mesh share its cloned material.
  - The rocks are detailed scans, so draw only the ones in view. Set `frustumCulled = false` on each instanced mesh and keep a copy of all its matrices. `cullRocks(cam)` builds the camera's frustum, tests each instance's bounding sphere (the geometry's sphere transformed by that instance's matrix), packs the visible matrices at the front of `instanceMatrix` and sets `count`; hide the mesh when none are visible. Skip the upload when the visible set is the same as last time.
  - Add all of them to a `rockGroup`. Then, if the first mesh's material has a `map`, clone it with RepeatWrapping and repeat 10×12, use it as the wall's `map`, and set the wall colour to `0x9aa99c`. The rock map therefore ends up on the wall whichever load finishes first; the coral_stone_wall normal map is kept.

### 6.9 Shell, buoy and mooring line
- Shell (`lambis_shell`): scale so its largest bounding-box side is 0.55. Wrap every mesh material with `underwater()`. Position `(-9, -13.7, -12)`, rotation `(0.1, 2.2, 0.05)`.
- Buoy (`lateral_sea_marker`): `k = 3.2 / size.y`, scale k. `base = -box.min.y * k - 3.2 * 0.42`, so about 40% of it is under water. Position `(3.2, base, -13)`. Keep its glTF materials. Each frame: `y = base + sin(t*0.9)*0.12`, rotation `(sin(t*0.7)*0.06, 0.6, sin(t*0.8 + 1)*0.07)`.
- Mooring line: `CylinderGeometry(0.025, 0.025, 30, 6)`, `MeshStandardMaterial({ color: 0x3b3a33, roughness: 0.9 })`, position `(3.2, -15.5, -13)`, `rotation.z = 0.06`. Add it when the buoy loads.

### 6.10 Wreck and torch
- `rustMat = underwater(MeshStandardMaterial({ color: 0x6b4a36, roughness: 0.9, metalness: 0.2 }), 0.5)`. When `rusty_metal_02` diff + nor_gl load (repeat 4×2), set them and change the colour to `0xb7a08c`. This load runs on its own and is not part of the loader progress.
- Hull: `L = 34, B = 7.5, Hh = 6.5`. Side profile `Shape`: `moveTo(-L/2, 0)`, `lineTo(L/2 - 4, 0)`, `quadraticCurveTo(L/2 + 1.2, 0.4, L/2 + 2.2, Hh)`, `lineTo(-L/2 - 0.6, Hh)`, `quadraticCurveTo(-L/2 - 1.2, 2.4, -L/2, 0)`. `ExtrudeGeometry` with depth B, bevel on, bevelThickness 0.6, bevelSize 0.6, bevelSegments 3, curveSegments 16. Translate z by -B/2.
- Deckhouse: `BoxGeometry(7, 3.6, 5.5)` at `(-5, Hh + 1.8, 0)`.
- Funnel: open `CylinderGeometry(0.9, 1.05, 4.2, 18, 1, true)` at `(-2, Hh + 4.6, 0)`, `rotation.z = -0.1`.
- Mast: `CylinderGeometry(0.16, 0.22, 12, 8)` at `(8, Hh + 5, 0)`, `rotation.z = 0.32`.
- Rail: nine posts `CylinderGeometry(0.05, 0.05, 1.1, 5)` at `(2 + i*1.4, Hh + 0.55, B/2 - 0.1)`.
- Group transform: position `(2.5, -52.6, -18)`, rotation `(0.04, -0.62, 0.1)`, scale 0.85.
- Torch: `SpotLight(0xfff1d6, 0, 60, 0.3, 0.6, 1.2)` (intensity, distance, angle, penumbra, decay) at `(-5, -43, -2)`; add its target. Each frame: `on = ss(32, 39, m) * (1 - ss(60, 110, m))`, `intensity = 520 * on`, target `(2.5 + sin(t*0.35)*6*0.8, -49, -18)`.
- Beam cone: `CylinderGeometry(0.06, 5.5, 26, 32, 1, true).translate(0, -13, 0).rotateX(-π/2)`. Each frame, place it at the torch and `lookAt` the target. Its `ShaderMaterial` is transparent, additive, `depthWrite: false`, `DoubleSide`, `fog: false`, with `uO = on`. The vertex shader passes `vY = uv.y` (1 at the torch end), the view normal and the view direction. Fragment: `e = pow(abs(dot(vN, vV)), 2.)`, `gl_FragColor = vec4(vec3(1., .95, .82) * uO * e * pow(vY, 2.) * .22, 1.)`.

### 6.11 Light shafts
Nine open cones from `rnd`, in this order per ray: `CylinderGeometry(0.4 + rnd()*1.2, 3 + rnd()*5, 60, 24, 1, true).translate(0, -30, 0)`, position `(-22 + rnd()*24, 0, -22 - rnd()*30)`, rotation `(0.1 + rnd()*0.06, 0, -0.22 + rnd()*0.1)`, then `userData.ph = rnd()*6.28`. All nine share one `ShaderMaterial` (transparent, additive, `depthWrite: false`, `DoubleSide`, `fog: false`) with `uCol = Color(0.7, 0.95, 1)`. The vertex shader passes `vUv`, the view normal, the view direction and `vD = -mv.z`. Fragment:
```glsl
float e = pow(abs(dot(vN, vV)), 3.);
float flick = .7 + .3 * sin(vUv.x * 40. + uTime * .8) * sin(vUv.x * 17. - uTime * .5);
gl_FragColor = vec4(uCol * uO * e * pow(vUv.y, 1.6) * flick * .09 * smoothstep(6., 18., vD), 1.);
```
Each frame: `uO = Math.exp(-m / 16)`. Each ray's `rotation.z = -0.25 + sin(t*0.15 + ph)*0.05`.

### 6.12 Fish
- Geometry, built in code: 18 segments × 12-vertex rings, running from tail z = -0.5 to head z = +0.5.
  ```js
  const t = i / 18, z = -0.5 + t;
  const r = Math.pow(Math.sin(Math.PI * Math.min(1, t * 1.08)), 0.75) * 0.5 * (t < 0.12 ? 0.55 + t * 3.7 : 1);
  // ring vertex k: a = k/12*2π; y = sin(a)*r*0.36; x = cos(a)*r*0.11
  // vertex colour (countershading): light 0xe6eef0 lerped to dark 0x2e4656 by ss(-0.04, 0.12, y)
  // faces per quad: (a, a+12, b, b, a+12, b+12), where b is the next vertex round the ring
  ```
  Add two flat fins as double-wound quads (both windings, triangles `0,1,2` and `0,2,3`). The forked tail is `[0,0,-0.44], [0,0.2,-0.7], [0,0.03,-0.58], [0,-0.2,-0.7]` in `0x5a6f7c`. The dorsal fin is `[0,0.17,0.08], [0,0.28,-0.12], [0,0.15,-0.22], [0,0.17,0.08]` in `0x3a5262`; its 4th point repeats the 1st, so it is effectively one triangle. Compute vertex normals.
- Material: `MeshStandardMaterial({ vertexColors: true, metalness: 0.45, roughness: 0.32, side: DoubleSide })`. Per-instance attributes are `aPhase` and `aSpeed`. The body wave in the vertex shader:
  ```glsl
  float tailw = smoothstep(.45, -.55, position.z);
  transformed.x += sin(position.z * 7. - uTime * (8. + aSpeed * 10.) + aPhase) * .09 * tailw;
  ```
- One `InstancedMesh` holds all 148 fish. Its matrices use `DynamicDrawUsage`, and `frustumCulled = false`. The schools:

  | n | y | spread (x,y,z) | tint | size | path [rad, ph, zc] | speed |
  |---|---|---|---|---|---|---|
  | 70 | -7 | 6, 2.2, 5 | 0xffffff | 0.35–0.5 | 6, 0.35, -8 | 0.16 |
  | 34 | -16 | 4, 2.8, 4 | 0xffe089 | 0.45–0.7 | 4.5, 0.25, -5 | 0.12 |
  | 44 | -31 | 6, 3, 6 | 0xc8dcff | 0.4–0.6 | 7, 0.2, -8 | 0.1 |

- Initial state with `seeded(31)`, in this order per fish: offset `((r()-0.5)*2*spread.x, …y, …z)`, `orb = r()*6.28`, `orbR = 0.4 + r()*1.2`, `scale = mix(size0, size1, r())`, `aPhase = r()*6.28`, then the instance colour is the tint lerped to white by `r()*0.3`. `aSpeed` starts at 0.
- School centre: `a = t*speed + ph*10`, centre `(-2 + cos(a)*rad, y + sin(2a)*1.2, zc + sin(a)*rad*0.7)`.
- Update, only while `m < 60` (otherwise hide the mesh):
  ```js
  f.orb += dt * 0.5;
  tmp.set(c.x + f.off.x + Math.cos(f.orb) * f.orbR, c.y + f.off.y + Math.sin(f.orb * 1.3) * f.orbR * 0.4, c.z + f.off.z + Math.sin(f.orb) * f.orbR);
  if (f.pos.lengthSq() === 0) f.pos.copy(tmp);
  v3.copy(tmp).sub(f.pos).multiplyScalar(1.2);                       // steer to its slot
  if (pointerOn) { const w = f.pos.clone().sub(rayO), along = Math.max(0, w.dot(rayD));
    const close = w.sub(rayD.clone().multiplyScalar(along)), d = close.length();
    if (d < 3.2 && along > 1) { v3.addScaledVector(close.normalize(), (3.2 - d) * 9); f.scare = 1; } }
  f.scare = Math.max(0, f.scare - dt * 0.8);
  f.vel.lerp(v3, 1 - Math.exp(-dt * 3));
  const sp = f.vel.length(), maxS = 2.2 + f.scare * 6; if (sp > maxS) f.vel.multiplyScalar(maxS / sp);
  f.pos.addScaledVector(f.vel, dt);
  speedAttr[i] = mix(speedAttr[i], clamp(sp / 4), 0.1);
  if (sp > 0.05) { m4.lookAt(origin, -f.vel, UP); f.q.setFromRotationMatrix(m4); }  // +z (head) along velocity
  fishMesh.setMatrixAt(i, m4.compose(f.pos, f.q, scale3(f.scale)));
  ```
  `rayO` and `rayD` come from the pointer ray (section 7). Each fish keeps its own quaternion `f.q` (created in its `FISH` record), so a fish that is nearly still holds its last heading. Mark the instance matrix and `aSpeed` as needing an update.

### 6.13 Manta
- Outline `Shape`: `moveTo(0, 1.1)`; `bezierCurveTo(0.6, 1.05, 1.3, 0.6, 2.4, -0.15)`; `bezierCurveTo(1.6, -0.25, 0.9, -0.55, 0.35, -0.85)`; `lineTo(0.08, -0.9)`; `lineTo(0.03, -2.6)`; `lineTo(-0.03, -2.6)`; `lineTo(-0.08, -0.9)`; `lineTo(-0.35, -0.85)`; `bezierCurveTo(-0.9, -0.55, -1.6, -0.25, -2.4, -0.15)`; `bezierCurveTo(-1.3, 0.6, -0.6, 1.05, 0, 1.1)`.
- `ExtrudeGeometry` with depth 0.08, bevel on, bevelThickness 0.12, bevelSize 0.1, bevelSegments 3, curveSegments 24. Then `translate(0, 0, -0.04)` and `rotateX(-π/2)` so it lies flat.
- Vertex colours: dark `[0.09, 0.12, 0.14]` where `normal.y > 0.2`, white `[0.86, 0.9, 0.9]` elsewhere. `MeshStandardMaterial({ vertexColors: true, roughness: 0.7 })`. Mesh scale 1.7.
- Wing flap in the vertex shader: `float ax = abs(position.x); transformed.y += sin(uTime * 1.3 - ax * .7) * .55 * pow(ax / 2.4, 1.5);`
- Each frame: `a = t*0.11`, position `(1.8 + cos(a)*2.2, -22.8 + sin(2a)*0.6, -9 + sin(a)*2)`, rotation `(0.1, -a + π, -0.35 + sin(2a)*0.15, 'YXZ')`. Visible only while `23 < m < 37`.

### 6.14 Jellyfish
- Eleven jellies, `r = seeded(41)`, all sharing a bell geometry `SphereGeometry(1, 36, 14, 0, 2π, 0, π*0.55)`. Per jelly, in this order:
  - Hue: `r() < 0.5 ? Color(0.55, 0.85, 1) : Color(1, 0.55, 0.85)`.
  - `uPh = r()*6.28`.
  - Scale `s = (0.7 + r()*1.0) * (touch ? 0.7 : 1)`, applied to the bell only.
  - Group position `(-2 + r()*14, -59 + (r()-0.5)*14, -3 - r()*22)`.
  - `ph = r()*6.28`, `drift = r()*6.28`.
- Bell `ShaderMaterial`: transparent, additive, `depthWrite: false`, `DoubleSide`, `fog: false`.
  ```glsl
  // vertex
  vec3 p = position; float pulse = sin(uTime * 1.8 + uPh);
  p.xz *= 1. + .16 * pulse * (1. - p.y); p.y *= .75 - .12 * pulse; vY = position.y;   // + view normal, view dir
  // fragment
  float f = pow(1. - abs(dot(vN, vV)), 2.); float rim = smoothstep(.18, 0., vY) * .7;
  gl_FragColor = vec4(uCol * (f * 2. + .14 + rim) * uO, 1.);
  ```
- Tentacles: `LineSegments` with 7 strands × 15 segments, `LineBasicMaterial({ color: hue, transparent: true, opacity: 0, blending: Additive, depthWrite: false, fog: false })`. Rebuild them each frame in group space:
  ```js
  for (let a = 0; a < 7; a++) { const ang = a / 7 * 6.28, rr = s * 0.7;
    let px = Math.cos(ang) * rr, py = -0.1, pz = Math.sin(ang) * rr;
    for (let k = 1; k < 16; k++) {
      const nx = Math.cos(ang) * rr * (1 - k / 16 * 0.5) + Math.sin(t * 1.4 + k * 0.5 + a) * 0.12 * k / 16 * 3;
      const ny = -k * 0.32 * s, nz = Math.sin(ang) * rr * (1 - k / 16 * 0.5) + Math.cos(t * 1.2 + k * 0.4 + a) * 0.1 * k / 16 * 3;
      /* segment (px,py,pz) → (nx,ny,nz) */ px = nx; py = ny; pz = nz; } }
  ```
- Update only while `m > 55`, when the group is visible. `o = ss(60, 140, m)`; `drift += dt*0.05`; `y += sin(t*1.8 + ph)*0.004 + 0.002` per frame (not scaled by dt); if `y > -50`, set `y = -68`; `x += sin(drift)*0.003` per frame. Bell `uO = o`, tentacle opacity `o * 0.75`.

### 6.15 Marine snow and plankton
`points(n, size, color)`: `n` positions spread uniformly in a 40-unit cube, each axis `(rnd()-0.5)*40`, then `aSeed = rnd()`. The `ShaderMaterial` is transparent, additive, `depthWrite: false`, `fog: false`. Set `frustumCulled = false`.
```glsl
// vertex
vec3 p = position + vec3(sin(uTime * .3 + aSeed * 30.) * .4, -uTime * (.15 + aSeed * .25), cos(uTime * .25 + aSeed * 20.) * .4);
p = mod(p - uCam + 20., 40.) - 20. + uCam;                 // wrap round the camera
vec4 mv = modelViewMatrix * vec4(p, 1.);
vec3 w = p - uRayO; float along = max(dot(w, uRayD), 0.); float d = length(w - uRayD * along);
float glow = uGlow * exp(-d * d * .35) * step(.5, along);
vA = (.35 + .65 * aSeed) * smoothstep(40., 6., -mv.z) + glow * 3.;
gl_PointSize = uSize * (.6 + aSeed) * (1. + glow * 2.) * uPR / -mv.z;
// fragment
float d = length(gl_PointCoord - .5); float a = smoothstep(.5, 0., d); gl_FragColor = vec4(uCol * a * vA * uO, 1.);
```
- Snow: `n = touch ? 900 : 1600`, size 26, colour `0x9fc8d4`. Created first.
- Plankton: `n = touch ? 900 : 1500`, size 22, colour `0x6ff5ff`, `uO` starts at 0.
- `uPR = innerHeight * dpr / 900`, set on resize. The bubbles use the same `uPR`.
- Each frame: `uCam` = camera position, and `uRayO`/`uRayD` = the pointer ray for both. Snow `uO = 0.25 + 0.5 * ss(3, 30, m) * (1 - ss(120, 400, m) * 0.6)`. Plankton `uO = ss(60, 160, m) * 0.9` and `uGlow = pointerOn ? 1 : glowT`. Snow's `uGlow` stays 0.

### 6.16 Bubbles
- A pool of 160. `Points` with attributes `position` and `aSize` and a `ShaderMaterial` that is transparent, normally blended, `depthWrite: false`, `fog: false`, and has `frustumCulled = false`.
  ```glsl
  // vertex: gl_PointSize = aSize * 300. * uPR / -mv.z;
  vec2 q = gl_PointCoord - .5; float d = length(q); if (d > .5) discard;
  float ring = smoothstep(.36, .48, d) * smoothstep(.5, .46, d);
  float spec = smoothstep(.12, 0., length(q - vec2(-.15, -.17)));
  gl_FragColor = vec4(vec3(.9, 1., 1.), ring * .8 + spec * .9 + .05);
  ```
- `breathe(origin)`: take free bubbles until 23 have been used. Each gets `p = origin + ((rnd()-0.5)*0.3, …, …)`, `v = 0.6 + rnd()*0.6`, `s = 0.012 + rnd()*0.03`, `w = rnd()*6.28`, `delay = n*0.03` s.
- Per frame, after the delay: `y += v*dt`; `v = min(v + dt*0.8, 3)`; `w += dt*6`; `x += sin(w)*dt*0.25`; `s *= 1 + dt*0.25 / (1 + max(0.1, -y)*0.1)`, so bubbles grow faster near the surface. A bubble dies when `y > -0.05` or `y > camera.y + 14`. Dead or waiting bubbles are drawn at y = -9999.

### 6.17 Anglerfish lure
- `Sprite` with an additive `SpriteMaterial` (`depthWrite: false`, transparent, `fog: false`, opacity 0) and scale 0.7. Its map is a 128×128 canvas radial gradient: 0 `rgba(255,255,255,1)`, 0.15 `rgba(170,250,255,.9)`, 0.45 `rgba(80,220,255,.25)`, 1 `rgba(0,120,255,0)`.
- `PointLight(0x8ff0ff, 0, 3, 2)` at the lure.
- Stalk: a 20-point `Line` in `0x0b1820`, transparent, opacity 0.
- Each frame:
  ```js
  const o = ss(400, 900, m), r = booking.getBoundingClientRect(), narrowL = innerWidth < 860;
  const lx = narrowL ? r.right - 40 : Math.min(innerWidth - 220, r.right + 110);
  const ly = clamp(narrowL ? r.top - 40 : r.top + r.height * 0.28, 110, innerHeight - 120) + Math.sin(t * 1.1) * 14;
  const sx = lx / innerWidth * 2 - 1, sy = -(ly / innerHeight) * 2 + 1;
  v3.set(sx, sy, 0.5).unproject(camera).sub(camera.position).normalize();
  lure.position.copy(camera.position).addScaledVector(v3, 6);
  lureLight.position.copy(lure.position); lureLight.intensity = 3 * o;
  lureMat.opacity = o * (0.85 + 0.15 * Math.sin(t * 3.1));
  // stalk base: 7 units from the camera through NDC (sx + 0.35, sy - 0.7, 0.5)
  // point i of 20: k = i / 19, lerp(base, lure.position, k), then y += sin(k*π)*0.6
  stalk.material.opacity = o * 0.9;
  booking.style.setProperty('--glow', o.toFixed(3));
  booking.style.setProperty('--lx', `${lx - r.left}px`); booking.style.setProperty('--ly', `${ly - r.top}px`);
  ```
  On desktop the lure hangs to the right of the booking card, 28% of the way down it. Below 860px wide it sits just above the card's top-right corner.

### 6.18 Visibility by depth
- Reef wall, rock group and ledge: `m < 260`. The rock group is also left out of the above-water render. Shallows, shell, buoy and mooring line are always on.
- Wreck: `20 < m < 200`.
- Fish: `m < 60`. Manta: `23 < m < 37`. Jellies: `m > 55`.
- Surface: on in the over-under pass, then `m < 30`. Island: only in the above-water render.

### 6.19 Render paths
```js
const lineY = mix(0.47, -0.12, ss(0, 1.6, m));   // waterline, as a fraction from the top of the screen
```
- Over-under, while `lineY > -0.1` (derived from the formula: until m ≈ 1.42):
  1. Show the surface and the island. Set fog density 0.0009 and fog colour `(0.72, 0.84, 0.88)`. Set dome `uAbove = 1`, surface `uCam` = camA's position, and move the dome to camA. Hide the rock group, which the water covers from up here. Render `scene` with `camA` into `rtA`.
  2. Show the rock group again and cull it for `camera` (section 6.8). Restore the water fog colour with density 0.028. Set `uAbove = 0`, surface `uCam` = the camera's position, move the dome to the camera, and hide the island. Render with `camera` into `rtB`.
  3. Render a full-screen quad to the screen (`OrthographicCamera(-1, 1, 1, -1, 0, 1)`, `PlaneGeometry(2, 2)`, `gl_Position = vec4(position.xy, 0., 1.)`) with `uLine = 1 - lineY` and `uAspect = w/h`:
  ```glsl
  float w = .006 * sin(vUv.x * 9. * uAspect + uTime * 1.6) + .004 * sin(vUv.x * 23. * uAspect - uTime * 2.3) + .002 * sin(vUv.x * 61. + uTime * 4.);
  float d = vUv.y - (uLine + w);
  vec2 uvB = vUv + vec2(0., -.03 * exp(-max(-d, 0.) * 30.) * step(d, 0.));   // dome-port bend just under the line
  vec3 col = d > 0. ? texture2D(tA, vUv).rgb : texture2D(tB, uvB).rgb;
  col += vec3(.85, .97, 1.) * (exp(-abs(d) * 420.) * .9 + exp(-abs(d) * 60.) * .12);   // meniscus
  col *= 1. - .25 * exp(-max(-d, 0.) * 40.) * step(d, 0.);                            // shadow band under it
  gl_FragColor = vec4(col, 1.);  // then the tonemapping and colorspace includes
  ```
  `rtA` and `rtB` are created as `WebGLRenderTarget(1, 1, { type: HalfFloatType, samples: 4 })` (0 samples at the low quality levels, section 10) and resized to `w*dpr × h*dpr`. The quad has `frustumCulled = false`. They hold linear HDR, because three applies tone mapping and sRGB only when drawing to the screen, so the composite applies them.
- Once the waterline has left the screen, call `cullRocks(camera)` before rendering, while the rock group is visible. Then use one of the two paths below.
- Plain underwater, `m ≤ 50`: hide the island, show the surface while `m < 30`, set `uAbove = 0`, and render `scene` with `camera` straight to the screen.
- Bloom, `m > 50`: use an `EffectComposer` (its own render target is HalfFloat with 4 samples, or 0 at the low quality levels) with `RenderPass(scene, camera)`, `UnrealBloomPass(Vector2(1,1), 0.9, 0.6, 0.15)` and `OutputPass`. Each frame: `bloom.strength = 0.55 * ss(50, 160, m)`, `bloom.threshold = mix(0.15, 0.5, ss(300, 900, m))`.

## 7. Interactions

- Pointer: a `pointermove` listener on `window` (passive) sets `ndc` from the client position, `pointerOn = true` and `glowT = 1`. `mouseleave` on `document.documentElement` sets `pointerOn = false`, as do `pointerup` for non-mouse pointers and `pointercancel` (both on `window`, passive), so the plankton glow fades when the pointer leaves or a finger lifts. `ndc` starts at `(9, 9)`. Each frame the raycaster is set from `camera` through `pointerOn ? ndc : (9, 9)`, and its origin and direction become `rayO` and `rayD`. `glowT` decays by `dt*0.6` per frame.
- Fish flee: fish within 3.2 units of the ray, and more than 1 unit along it, are pushed straight away from it (section 6.12). The parallax on the camera from the pointer applies only when not `touch`.
- Plankton glow: points near the ray grow to 3× size and brighten (section 6.15). Plankton only shows below 60 m.
- Bubbles: a `pointerdown` listener on `window` (the canvas sits under `main`, so it would never receive the press). It ignores anything but the primary button and presses whose target is inside `a, button, input, select, textarea, label, .card, .booking, .gauge, .nav, footer`. Otherwise it sets `ndc`, `pointerOn` and `glowT`, and if `depthM ≥ 0.6` calls `breathe(ray.at(3.2))` from the camera through the pointer.
- Nav: a passive `scroll` listener ignores moves under 6px. Scrolling down past 40% of the window height adds `.hide`; scrolling up, or being above that point, removes it. Keyboard focus inside the nav keeps it visible.
- Gauge track: one button per stop after the surface (`5 m`, `12 m`, `18 m`, `30 m`, `40 m`, `200 m`, `1,000 m`), placed at `top: trackPos(m)*100%`. A click calls `go()` on the matching section.
- `go(target)`: with Lenis, `lenis.scrollTo(target, { duration: 2.2, easing: (x) => 1 - Math.pow(1 - x, 4) })`; without it, `scrollTo({ top: target })` when `target` is a number and `target.scrollIntoView()` otherwise. Every `a[href^="#"]` link prevents the default and calls `go()`. `#top` calls `go(0)`.
- Trip buttons: a click on `[data-trip]` checks the radio `#t-${id}` and calls `go(#book)`.
- Form:
  - The date defaults to today + 7 days and its `min` is today, both as `toISOString().slice(0, 10)`.
  - On submit, prevent the default. If the trimmed name is empty, focus it. If the email is empty or `!checkValidity()`, focus it.
  - Otherwise set `#sent-text` to `` `${tripName} on ${when}, for ${n === 1 ? 'one person' : n + ' people'}. We'll write to ${email} within a day.` ``, where `when = new Date(date + 'T12:00').toLocaleDateString(undefined, { weekday: 'long', day: 'numeric', month: 'long' })`. Then add `.done` to `#booking`.
  - "Start again" removes `.done`.

## 8. Motion

- Loader and boot:
  - Show the loader with the CSS bubbles. `bump(v)` keeps the maximum value and writes `Equalising · ${Math.round(pct)}%`.
  - Boot: create the composer, run `resize()` and listen for resize, then `bump(10)`.
  - Start the four loads (rocks, surface textures, shell, buoy). Each success does `bump(loadPct + 20)`; failures are swallowed.
  - Wait for all four or 9,000 ms, whichever is first. Then wait for `document.fonts.ready` or 2,000 ms.
  - Make the jellies, manta and fish visible, then call `renderer.compile(scene, camera)` and `renderer.compile(scene, camA)`.
  - `bump(100)`, `measure()`, start the frame loop, and call `reveal()` after 400 ms.
- `reveal()`:
  - Fade the loader to opacity 0 over 1.1 s (`power2.inOut`), then `display: none`.
  - Remove `body.loading` and start Lenis.
  - `gsap.from('.hero-sky > *', { y: 30, opacity: 0, duration: 1.4, stagger: 0.12, ease: 'expo.out', delay: 0.3 })`.
  - `gsap.from('.hero-sea > *', { y: -20, opacity: 0, duration: 1.4, stagger: 0.12, ease: 'expo.out', delay: 0.6 })`.
- Cards surface out of the blue. For every `.stop:not(.hero) .card` and `.booking`:
  - In: `gsap.fromTo(c, { opacity: 0, y: 60, filter: 'blur(14px)' }, { opacity: 1, y: 0, filter: 'blur(0px)', ease: 'none', scrollTrigger: { trigger: c, start: 'top 102%', end: 'top 84%', scrub: true } })`.
  - Out: `gsap.to(c, { opacity: 0, y: -50, filter: 'blur(10px)', ease: 'none', scrollTrigger: { trigger: c, start: 'bottom 22%', end: 'bottom -5%', scrub: true } })`.
- Hero fade: `gsap.to('.hero-sky, .hero-sea', { opacity: 0, ease: 'none', scrollTrigger: { trigger: '#s0', start: 'top top', end: '45% top', scrub: true } })`.
- Do not use a slide-up masked headline, a word-by-word statement or a giant footer wordmark. This page deliberately avoids them.
- Lenis (only when not `reduced`): `new Lenis({ lerp: 0.075, wheelMultiplier: 0.85 })`, `lenis.on('scroll', ScrollTrigger.update)`, `gsap.ticker.add((tt) => lenis.raf(tt * 1000))`, `gsap.ticker.lagSmoothing(0)`. Call `lenis.stop()` until `reveal()`. Register ScrollTrigger with `gsap.registerPlugin`.
- The scene animates continuously: depth easing, the buoy, fish, manta, torch sweep, jellies, rays, particles and the surface.

## 9. Responsive behaviour

- `max-width: 860px`:
  - Nav links other than the pill are hidden.
  - Gauge: `top: auto; bottom: max(16px, env(safe-area-inset-bottom)); right: 16px; transform: none`; `.gauge-wrap` height auto. The track and stats are hidden, and the depth number is 34px.
  - `.stop`: `align-items: flex-end; padding-bottom: 14vh`, so cards sit low. `.stop.final { align-items: flex-start }` follows it, so the booking card and footer stay left-aligned (`.final` is a column). `.hero` also gets the 14vh bottom padding, which has no visible effect.
  - Hero: `.hero-sky { top: 88px; bottom: auto }`, `h1` `clamp(40px, 11.5vw, 64px)`, `.hero-sea { top: 44%; margin-top: 30px; right: var(--gutter) }`, hero `p` 15px.
  - `.card` padding 22px. `.row` and `.trips` become one column.
  - JavaScript: the lure moves above the card's top-right corner.
- `max-width: 520px`: nav padding 16px, wordmark 20px, pill padding `8px 14px` at 13px.
- A phone on its side, `(max-height: 520px) and (orientation: landscape)`:
  - Nav padding 12px above and below.
  - `.hero-sky { top: auto; bottom: 55% }`, `h1` `clamp(30px, 12.5vh, 50px)`, margin-top 6px, no max-width. `.hero-sea { top: 54%; margin-top: 26px; max-width: 27rem; right: auto }`, its `p` 14.5px/1.45. Cue margin-top 12px, with a 22px bar.
  - `.card { width: min(440px, 58vw); padding: 18px 20px }`, `h2` 30px with margin `10px 0`, paragraphs 14px with 14px below, facts with 14px below.
  - `.booking { width: min(560px, 72vw) }`; `.trips` and `.row` go back to two columns.
- `hover: none`: `.card` and `.booking` lose their `backdrop-filter`, and `.card` gets the more solid `rgba(3, 28, 44, .62)`.
- Portrait (`innerWidth < innerHeight`): both cameras use fov 64, and the camera x is 1.2 instead of 0.6.
- `touch` (`hover: none`):
  - Hint texts swap to their touch versions.
  - DPR cap 1.75.
  - 12 rocks per wall mesh instead of 18, 900 snow and 900 plankton, jellies scaled ×0.7.
  - No pointer parallax on the camera.
  - Below 700px on the shorter side (`LITE`), models and textures load without their fine relief maps, except the rocks (section 1).

## 10. Performance

- DPR: `dprMax = Math.min(devicePixelRatio, touch ? 1.75 : 2)`, start `dpr = Math.min(dprMax, 1.5)`.
- **Quality governor.** One function takes the raw time between frames, before anything is drawn (so a resize never shows as a blank frame), and moves between six levels, lowest first: pixel ratio .75, 1 and 1.25 with `fx` 0, then 1.5, 1.75 and 2 with `fx` 1. Leave out levels above the device's maximum ratio, but always keep .75 and 1. `fx` is 1 until the first level change, so a 1× screen begins with the full effects too. Start at the highest level that does not exceed the starting `dpr`. After each change, set `dpr` and call `resize()`.
  - Ignore frames longer than 150 ms, the first 30 frames, and 12 frames after every change. Then average 40 frames at a time.
  - Average above 20.5 ms: go down one level, and stay at or below that lower level, apart from the one second chance below, so the picture cannot bounce between two settings. Average below 12.5 ms: go up one level, if that is still allowed.
  - Second chance: stutter while the page loads can cost a level the device could really hold, and on a 60 Hz screen the average never gets under 12.5 ms. So after four averages in a row under 17.6 ms, go up one level, never above the starting one. Each level gets this once; if it is too slow again, it stays ruled out.
  - Phones locked to 30 fps: if two steps down in a row each improve the average by less than 7% and it sits between 30 and 36 ms, fewer pixels will not help. Go back to the starting level and stop adjusting.
  - `?q=N` holds level N (0 is the lowest) and switches the governor off.
  - When `fx` changes, set `samples` to 4 (`fx` 1) or 0 (`fx` 0) on `rtA`, `rtB` and the composer's `renderTarget1` and `renderTarget2`, and dispose them so they are rebuilt. With `fx` 0 the bloom also runs at half resolution.
- `ftAvg = mix(ftAvg, dt*1000, 0.05)`, starting at 16, is only for the `?fps` read-out.
- `resize()`:
  - `renderer.setPixelRatio(dpr)` and `setSize(w, h, false)`.
  - Camera aspect and fov.
  - `rtA`/`rtB` to `w*dpr × h*dpr`.
  - `composer.setPixelRatio(dpr)` and `setSize(w, h)`; then, with `fx` 0, `bloom.setSize(w*dpr/2, h*dpr/2)`.
  - Composite `uAspect`, the points' `uPR`, then `measure()`.
- Precompile every material behind the loader (section 8). Load timeouts are 9 s for assets and 2 s for fonts.
- Instancing for fish and rocks. Rocks outside the view are not drawn (section 6.8). The fish are not simulated below 60 m. Gauge DOM writes happen only when the displayed string changes.
- `?fps` in the URL adds `div.fps` (fixed at left 10px, bottom 10px, z-index 99, `12px ui-monospace, monospace`, colour `#9f9`, background `rgba(0,0,0,.6)`, padding `6px 8px`, radius 6px). It shows `` `${(1000/ftAvg).toFixed(0)} fps  ${ftAvg.toFixed(1)} ms  dpr ${dpr}` ``.
- Long-task probe: `window.__long = []`, plus a `PerformanceObserver` on `{ type: 'longtask', buffered: true }` that pushes `[Math.round(startTime), Math.round(duration)]`. Wrap it in try/catch.

## 11. Accessibility and honesty

- `aria-label` on the canvas (section 4) and `aria-label="Depth"` on the gauge. The loader has `aria-hidden="true"`. The sent message is `aria-live="polite"`. Form labels use `for`. All buttons are real `<button>`s. `:focus-visible` rings use `--lure`.
- Reduced motion:
  - Lenis is not created, so the page uses native scrolling and `go()` jumps with `scrollTo` / `scrollIntoView()`.
  - CSS stops the `.cue` and loader bubble animations.
  - The WebGL scene and the GSAP effects still run; the original does not gate them.
- WebGL fallback (no renderer or no WebGL2):
  - `html.fallback` hides the canvas and sets `body` to `linear-gradient(#9fdcef, #0b4a63 30%, #03172a 70%, #000 100%)`.
  - Boot calls `reveal()` at once and the frame loop never starts. The nav stays `.sky` (navy) and the gauge stays hidden. The card ScrollTriggers still work.
- Demo disclaimers stay visible: the footer line, the "nothing was sent" line in the confirmation, "A sample business by Emp0." in the meta description, and the Poly Haven (CC0) credit.

## 12. Notes on how the original behaves

- The canvas has `z-index: 0` and `main` has `z-index: 2`, and the sections fill the page, so the canvas never receives pointer events. Every pointer listener that affects the water (bubbles, plankton, fish) is therefore on `window` or the document, as described in section 7.
- Clicks on interactive elements and on the cards, booking card, gauge, nav and footer do not release bubbles.

## 13. Acceptance checklist

1. With no query string, the page loads only the listed CDN scripts, fonts and Poly Haven URLs. The `.bin` files come from `Models/gltf/8k/<id>/` and the glTF images from `Models/jpg/1k/<id>/`.
2. The loader shows three rising bubble rings, "Halocline" and "Equalising · N%". It reads 10%, rises by 20 as each of the four asset groups loads, and ends at 100%. It fades after boot and the hero text staggers in (sky lines up from below, sea lines down from above).
3. At 0 m the top 47% of the screen is the view from above the water: a sky that is pale at the horizon and blue higher up, a flat grey-green island silhouette on the horizon, the reflective sea surface and the Poly Haven lateral marker buoy bobbing. Below a wavy, bright meniscus line, with a darker band just under it, is the underwater view in turquoise. The nav is navy and the gauge is hidden.
4. The navy `h1` "Dive school and boat trips on Isla Calma." sits above the waterline, and the paragraph plus the "Scroll to go under" cue sit below it. Both fade out by the time 45% of the hero has scrolled.
5. As the depth passes about 1.4 m, the waterline has lifted off the top of the screen. The nav has turned pale (from 0.4 m) and the gauge has faded in (from 0.8 m).
6. With the 5 m card centred, the gauge settles at `5.0 m`, `1.5 bar` and `25 °C`, and that card has blurred in from below. At 12 m and 18 m the textured reef wall and mossy rocks are on the right, with moving caustic light on the rocks and the sand.
7. Moving the pointer through a school makes those fish dart away faster, and their tails beat faster.
8. Near 30 m the camera pitches up and a manta, dark on top and white underneath, flaps slowly overhead. It is gone by 37 m.
9. Near 40 m the camera pitches down to the wreck on the ledge, with a deckhouse, funnel, leaning mast and rail posts, in rusty texture. A warm spotlight and a visible additive beam sweep it.
10. Between 40 m and 200 m the water darkens to a very dark blue, and it is close to black by 1,000 m. The fish are gone below 60 m, bloom fades in after 50 m, and the jellies (cyan or pink fresnel bells with swaying line tentacles) fade in from 60 m.
11. At 200 m and below, moving the pointer lights up cyan plankton along the pointer ray.
12. At 1,000 m the gauge reads `1,000 m` (in an English locale, since it uses `toLocaleString()`), `0%`, `4 °C`, `101.0 bar`. A blue-white lure on a dark stalk bobs to the right of the booking card (above its top-right corner below 860px). The card's border brightens, and a radial glow centred on the lure's screen position lights the side of the card nearest it.
13. Clicking a track label (desktop) or a trip button scrolls there over 2.2 s with a quartic ease-out. A trip button preselects that trip in the form.
13b. Below 0.6 m, clicking open water (not a card, button, the gauge or the nav) releases a small cluster of bubbles that wobble, speed up and grow as they rise.
14. Submitting with a valid name and email replaces the form with "Request ready" and a sentence naming the trip, the date as weekday + day + month, the number of people and the email.
15. At 860px and below the gauge shows only the depth number, in the bottom-right; cards sit low; the trips and fields stack. On touch devices the hints read "Touch the water to scare the fish.", "Tap the water to breathe out." and "Drag through the water to light up the plankton."
15b. Scrolling down hides the nav and scrolling up brings it back. On a phone held sideways, the heading and paragraph fit on the first screen without overlapping.
16. `?fps` shows the green FPS/ms/DPR read-out. With WebGL2 unavailable, a static blue gradient replaces the scene and all content stays readable.
