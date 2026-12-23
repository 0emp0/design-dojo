# Lacquer Room: recreation prompt

A one-page site for Lacquer Room, a fictional nail studio in Seongsu, Seoul. It opens on one huge almond nail in cat-eye polish, and your pointer is the magnet that moves the bright line across it. Scroll once and the camera pulls back to a whole hand, where you design five nails, see the price and pick a time. Live page: https://emp0-landing.vercel.app/services/web-design/lacquer-room

Paste everything below the line into the model.

---

Build a single-page website for "Lacquer Room", a sample nail studio site. Every value below comes from the reference build. Use them exactly; do not round, restyle or add features.

## 1. Deliverable and tech constraints

- One static file, `index.html`, with an inline `<style>` and one inline `<script type="module">`. No build step and no npm.
- `<html lang="en">`. Head: `<meta charset="utf-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`, `<title>Lacquer Room, nail studio in Seongsu, Seoul</title>`, `<meta name="description" content="Design a set of five nails in real polish finishes, then book a chair at Lacquer Room in Seongsu, Seoul.">`, `<meta name="theme-color" content="#a9bdb3">`.
- Preconnects to `https://fonts.googleapis.com` and `https://fonts.gstatic.com` (crossorigin), then the font stylesheet (section 3).
- three.js r170 is the only library. Import map, placed after `</main>` and before the module:

```html
<script type="importmap">{"imports":{"three":"https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.min.js"}}</script>
```

- No other library: no GSAP, no smooth scroll, no post-processing, no HDRI, no textures, no models. The hand, nails, light, shadows and all 30 polish swatches are made from the code in section 5.
- **One embedded picture.** `img#poster` is a 1600×1000 JPEG of the opening view, embedded in the reference as a base64 data URI. It is shown only when WebGL is unavailable. It cannot travel with this prompt, so make it from the finished page:
  1. Open the page with `?bare` in the URL. This adds the class `bare` to `<body>`, which hides the header and the hero text.
  2. Screenshot a 1600×1000 window at pixel ratio 1, scrolled to the top, and save it as a JPEG of about 100 KB.
  3. Embed it as the image's `src`.
  - The picture shows a long almond nail in dark wine polish pointing left, a pink cat-eye line running diagonally across it, a thin white light streak along its upper half, a cream finger entering from the right, and a soft shadow on a pale green table.
  - Until you have it, leave the image out. Without WebGL the page should then show the flat table colour behind the headline; nothing else depends on the picture.

## 2. Concept

Lacquer Room does gel nails, by appointment, in five finishes: cat-eye, chrome, jelly, glitter and cream. The site sells the material. Its first screen is one fingertip at an enormous size, lit like a product photograph, with only a headline, one sentence and a button around it.

Cat-eye polish contains iron powder that a manicurist lines up with a magnet. On the page your pointer is the magnet: move across the nail and the bright band follows and tilts.

One screen of scrolling pulls the camera back until the whole hand is on the table, with each finger labelled like a line in an order: Thumb, Index, Middle, Ring, Little. A paper-coloured panel slides in with finishes, shades, shape, length and top coat. Every change is painted on in a wipe from cuticle to tip. The price and the time in the chair update with each choice, and the same panel then becomes a small booking diary.

The hand looks like a plaster cast or a jewellery display hand, not a photograph of skin: smooth, cream and slightly translucent. The nails look wet.

## 3. Art direction

### CSS custom properties (exact)

```css
:root {
  --ink: #35101a; --soft: rgba(53,16,26,.74); --line: rgba(53,16,26,.2);
  --paper: #f3f1ea; --wine: #7d1230; --table: #a9bdb3;
  --serif: 'Hahmlet', 'Times New Roman', serif;
  --pad: clamp(18px, 2.8vw, 44px);
}
```

- The page is a pale celadon table (`--table`, also the 3D table's colour and the `html` background) with dark wine ink. Paper is a warm off-white. Bright wine is the hover and focus colour.
- Colours used directly: hovered option `#e8e6dc`; selected option `#dfe5de` with `inset 0 0 0 1.5px var(--ink)`; segmented control track `#e4e3d9`.
- The 3D skin colour is `#f1e6d8`.

### Fonts

- URL: `https://fonts.googleapis.com/css2?family=Gothic+A1:wght@400;500;600;700&family=Hahmlet:wght@300;400;500&display=swap`
- **Hahmlet** (300, 400, 500), a Korean serif, for the logo, headlines, shade names, prices and dates, always with tight negative tracking.
- **Gothic A1** (400–700), a Korean sans, for everything else.

### Type sizes

| Element | Style |
|---|---|
| Body | 500 15px/1.5 Gothic A1, `--ink`, antialiased |
| Logo | 500 21px/1 Hahmlet, -.02em |
| h1 | 300 `clamp(44px, 6.9vw, 116px)`/1.02 Hahmlet, -.055em |
| Hero sentence | 17px/1.5, max-width 27em |
| Finger rows | name 13px `--soft`; shade 400 `clamp(21px, 1.95vw, 30px)`/1.15 Hahmlet, -.035em; finish 13px `--soft` |
| Panel h2 | 400 32px/1.1 Hahmlet, -.045em |
| Panel labels | 14px 700, with a 500 `--soft` value on the right |
| Price | 400 28px/1.15 Hahmlet, -.045em, tabular numerals |
| Info h2 | 300 `clamp(38px, 5vw, 76px)`/1.04 Hahmlet, -.05em, max-width 12em, balanced |

### Base styles

- `* { box-sizing: border-box; margin: 0 }`. `[hidden] { display: none !important }`. `body { overflow-x: clip }`.
- Buttons have no background, border or padding, inherit their font, align text left, and use `touch-action: manipulation`.
- `:focus-visible`: 2px solid `--wine` outline, offset 3px, radius 4px. An `h2` that receives focus from code shows no outline.
- `.btn`: inline-flex, centred, min-height 52px, padding `2px 26px 0`, radius 26px, `--ink` background, `--paper` text, 600 16px, no wrapping. The background turns `--wine` on hover (.25s).
- `.link`: 600 14px, underlined 1px at an offset of 4px, 10px vertical padding, `--wine` on hover.

## 4. Page structure (in DOM order)

### 4.1 Header

- Fixed to the top, z-index 5, padding `22px var(--pad)`, flex, space-between, baseline. The header itself ignores the pointer; its children do not.
- `a.logo` "Lacquer Room" (`#top`).
- `nav`, gap 28px, 600 weight, underlined on hover (1px, offset 5px): "Prices" (`#prices`) and "Design a set" (`#studio`, `data-go`).

### 4.2 The track and the stage

- `<main id="top">` holds `div#track`, height 215svh (with a `vh` fallback), which holds `div#stage`: sticky at the top, 100svh high, overflow hidden. The visitor scrolls one screen to go from the close-up to the hand, then has a little rest before the stage scrolls away.
- `canvas#gl` fills the stage, `aria-hidden="true"`, `touch-action: pan-y`. `img#poster` follows it, `object-fit: cover; object-position: 60% 50%`, hidden by default, alt "A long almond nail in dark wine polish with a bright cat-eye line across it".
- `div.hero`: inset 0, padding `92px var(--pad) 40px`, flex column with space-between, `pointer-events: none` (only its button takes the pointer), `will-change: opacity`.
  - `h1`: "Lacquer, held " / "to the light." with a `<br>` between the lines.
  - `.foot` (flex, space-between, align end, gap 32px): the sentence "Cat-eye polish is full of iron dust. Move across the nail: you’re holding the magnet." and `a.btn` "Design your five" (`#studio`, `data-go`).

### 4.3 The order `ol#rows`

- `aria-label="Your set, finger by finger"`, inset 0, `pointer-events: none`. JavaScript adds one `li` per finger; its position, width and height follow the 3D fingertip (section 5.6).
- Each `li` holds a full-size button (a grid with centred content) with: `small` finger name; `b` shade name, no wrapping; `small.f` finish name; and an empty `<i>`.
- The `<i>` is the row's rule: 1px `--line` along the bottom. Its `::after` is a 2px `--wine` line that grows from the left (`scaleX(0)` to full, `.5s cubic-bezier(.2,.8,.2,1)`) when the row is selected (`aria-pressed="true"`). The shade name turns `--wine` when selected or hovered.

### 4.4 The panel `section#panel` (`aria-label="Nail designer"`)

- Absolute, z-index 3, right 0, full height, width `clamp(350px, 29vw, 430px)`, `--paper`, flex column, `will-change: transform`. It starts off screen to the right.
- `.view` is the scrolling part: flex 1, top margin 66px (clear of the header), padding `12px 28px 14px`, flex column with a gap of `clamp(14px, 3.3vh, 38px)`, hidden scrollbar. There are three views, one visible at a time.

**View 1, `#design`** (`data-tab="colour"`):

- `.top`: h2 `#who` (the finger's name) and `button.link#all` "Use on all five".
- `.tabs.seg`: "Polish" (`data-tab="colour"`) and "Shape" (`data-tab="shape"`). Only shown on small screens.
- **Finish** (`.t-colour`): label "Finish" with `#finp` (its price, or "Included"). `#fin` is 5 columns with a 4px gap. Each button holds a 40×73px swatch over the finish name (600 13px), padding `10px 0 8px`, radius 14px. Order: Cat-eye, Chrome, Jelly, Glitter, Cream.
- **Shade** (`.t-colour`): label "Shade" with `#shn` (its name). `#sh` is 6 columns with a 4px gap; each button is a 33×60px swatch, with the name as `title` and `aria-label`.
- **Shape** (`.t-shape`): label "Shape" with "All five match". `#shp` is 5 columns; each button is an outline drawing over its name: Round, Square, Almond, Coffin, Stiletto.
- **Length and top coat** (`.two.t-shape`, columns 1.2fr 1fr, gap `clamp(14px, 1.6vw, 24px)`):
  - `#lenn` (the length's name), `#lenv` (its price or "Included"), and `input#len`, a range from 0 to 3, `aria-label="Length"`. The track is a 1.5px ink line. The thumb is a 26px ink circle with a 5px paper border and a 1.5px ink ring.
  - "Top coat" and `#coat`, a segmented control: "Gloss" and "Matte". It is 36px high, radius 18px, padding 3px; the pressed half is ink with paper text.

**View 2, `#book`** (hidden): h2 "Pick a time" and a link "Back to the set". Label "Day" with `#mon`, then `#days` (6 columns, each a weekday over a 24px Hahmlet date). Label "Start" and `#times` (3 columns, gap 8px, 46px pills with a 1px `--line` border; taken times are struck through and disabled). Then a `.bill`. The selected day and time are ink with paper text.

**View 3, `#done`** (hidden): h2 `#dt` (the chosen date and time), a `.bill`, the note "Lacquer Room is a sample studio, so nothing was booked or sent.", and a link "Change the set".

**`.bill`** (filled by JavaScript): `.five`, five columns, each with a 36×65px swatch, the shade name and the finger name in small `--soft`; then `ul.sum`, a ruled list of cost lines with the amount on the right.

**`.pay`**, always at the bottom: 1px `--line` top border, padding `16px 28px calc(20px + env(safe-area-inset-bottom))`. On the left (`aria-live="polite"`) `strong#won` is the total and `small#mins` the time. On the right is `button.btn.go#go`.

### 4.5 Info `section#info`

- Relative, z-index 6 (it slides over the fixed header), `--ink` background, `--paper` text, padding `clamp(64px, 9vw, 130px) var(--pad) 40px`. An empty `div#prices` at its top is the anchor for "Prices".
- h2: "Both hands, dry when you leave."
- `.cols`: 1.4fr / 1fr, gap `clamp(40px, 8vw, 130px)`, top margin `clamp(40px, 6vw, 84px)`.
- Left: the price table, rows ruled with `rgba(243,241,234,.22)`. Names are 400 21px Hahmlet in a 34% column; descriptions are `rgba(243,241,234,.78)`; prices are right-aligned.

| Name | Description | Price |
|---|---|---|
| Gel set | Shape, cuticles, one cream colour, gloss or matte. Finishes below are priced per finger and cover both hands. | ₩50,000 |
| Cat-eye | Iron flakes drawn into a line with a magnet | +₩5,000 per finger |
| Chrome | Mirror powder, rubbed in by hand | +₩5,000 per finger |
| Jelly | Sheer, so the nail shows through | +₩2,000 per finger |
| Glitter | Three sizes of flake, sealed flat | +₩3,000 per finger |
| Extensions | Long or extra long, built in gel | +₩15,000 or ₩25,000 |

- Right, h3s (700 16px) and paragraphs (max-width 34em, 22px bottom margin):
  - **Visit:** "Second floor, above the shoe workshops in Seongsu-dong (성수동), Seoul. Five chairs, by appointment."
  - **Hours:** "Tuesday to Sunday, 11:00 to 20:00. Closed on Mondays."
  - **Taking it off:** "Come back within four weeks and we soak off our own gel for free. Please don’t peel it."
  - A `.btn` in reversed colours (paper background, ink text), "Design your five" (`data-go`).
- Last line, 14px, `rgba(243,241,234,.72)`, 70px top margin: "Lacquer Room is a sample business made to show a design. Its address, prices and shades are made up."

### 4.6 Data (verbatim)

`p` is the price per finger, `m` the minutes per finger, `d` the description. Each shade is `[name, polish colour, base colour]`.

```js
const FIN = { cateye: { n: 'Cat-eye', p: 5000, m: 4, d: 'Iron flakes drawn into a line with a magnet' }, chrome: { n: 'Chrome', p: 5000, m: 4, d: 'Mirror powder, rubbed in by hand' }, jelly: { n: 'Jelly', p: 2000, m: 2, d: 'Sheer, so the nail shows through' }, glitter: { n: 'Glitter', p: 3000, m: 2, d: 'Three sizes of flake, sealed flat' }, cream: { n: 'Cream', p: 0, m: 0, d: 'One solid, even colour' } };
const SHADE = { // name, polish, base
  cateye: [['Wine', '#d2345a', '#2a040f'], ['Pine', '#3fae86', '#03170f'], ['Harbour', '#4c82e0', '#040c24'], ['Fig', '#a86be0', '#150624'], ['Amber', '#e59a3c', '#240f03'], ['Slate', '#c3ccd6', '#0c1014']],
  chrome: [['Moon jar', '#eceae6', '#222222'], ['Rose', '#eeb4aa', '#222222'], ['Brass', '#e6bd6c', '#222222'], ['Ice', '#aecbe6', '#222222'], ['Lilac', '#c9b4e8', '#222222'], ['Gunmetal', '#7d838c', '#222222']],
  jelly: [['Omija', '#e2506a', '#1a0308'], ['Peach', '#f7a183', '#1a0308'], ['Plum', '#8f3a78', '#1a0308'], ['Yuzu', '#f0c23e', '#1a0308'], ['Lagoon', '#45b3b0', '#1a0308'], ['Tea', '#a8663a', '#1a0308']],
  glitter: [['Brass', '#ffd27a', '#b0752a'], ['Frost', '#f2f6fa', '#97a3b0'], ['Ember', '#ff8a5e', '#a5301a'], ['Kelp', '#86d6a4', '#1c6a4a'], ['Orchid', '#ee9ad0', '#8f2c70'], ['Night', '#8fb0f5', '#1a2a70']],
  cream: [['Persimmon', '#d63f1c', '#000000'], ['Camellia', '#a3122c', '#000000'], ['Milk', '#efe9dd', '#000000'], ['Ink', '#1b1a20', '#000000'], ['Cobalt', '#1f3fb0', '#000000'], ['Butter', '#efcf77', '#000000']] };
```

```js
const NAMES = ['Thumb', 'Index', 'Middle', 'Ring', 'Little'];
const LEN = [['Short', .55], ['Medium', 1.05], ['Long', 1.6], ['Extra long', 2.2]]; // name, free-edge length in nail units
const LP = [0, 0, 15000, 25000];  // price of each length
const LM = [0, 0, 20, 30];        // extra minutes for each length
const slots = ['11:00', '12:30', '14:00', '15:30', '17:00', '18:00'];
```

- Starting set, thumb to little finger, always the first shade: cream (Persimmon), jelly (Omija), cat-eye (Wine), chrome (Moon jar), glitter (Brass). Shape almond, length Long, gloss. The middle finger is selected.
- Total: `50000 + Σ finish price + length price`. Time: `60 + Σ finish minutes + length minutes`. The starting set is ₩80,000 and "Both hands, 92 min".

## 5. 3D spec

### 5.1 Overview

- One `WebGLRenderer` (`antialias: true, alpha: true, powerPreference: 'high-performance'`, clear alpha 0), pixel ratio `min(devicePixelRatio, 2)` at the start and then set by the quality governor (section 9), sized to the stage.
- `PerspectiveCamera(20)`: a long lens, so the hand looks like a still life.
- Custom `ShaderMaterial`s only. There are no three.js lights, environment maps or shadow maps. The table, the skin and the lacquer each have a fragment shader that knows where the lights are.
- Finger space: +x towards the tip, y across, z up from the table. x = 0 is where the nail leaves the finger. One unit is about 8 mm.
- The scene has a 160×160 table plane at z = 0 and five separate fingers, each a skin mesh and a nail mesh in a group. There is no palm; the fingers run off the right edge of the picture.

### 5.2 Engine (verbatim)

This is the whole hand engine: finger geometry, nail shapes, light, skin, lacquer and table. It is the look of the site, so use it as it is.

```js
const { sqrt, abs, min, max, exp, cos, PI } = Math;
const cl = (v, a = 0, b = 1) => min(b, max(a, v)), ss = (a, b, v) => { v = cl((v - a) / (b - a)); return v * v * (3 - 2 * v); };
const lut = (pts) => (x) => { let i = 1; while (i < pts.length - 1 && x > pts[i][0]) i++; const [a, p] = pts[i - 1], [b, q] = pts[i]; return p + (q - p) * ss(a, b, x); };
const BACK = -15, CUT = -1.78, HALF = .75, R = .95;
const girth = lut([[-15, 1.24], [-9.6, 1.13], [-7.3, 1.2], [-5.2, 1.03], [-3.1, 1.06], [-1.5, 1.0], [-.8, .99]]);
const W = (x) => girth(x) * (x > -.95 ? Math.pow(max(0, 1 - Math.pow((x + .95) / 1.33, 2.3)), .5) : 1);
const Hh = (x) => W(x) * lut([[-9, .92], [-3, .86], [-1, .74], [.4, .7]])(x);
const CZ = lut([[-9, 1.12], [-3, .95], [-.6, .8], [.4, .78]]);
const spine = (x) => 1.66 - .055 * (x + 1.78) - .034 * (x + 1.1) ** 2 + .05 * exp(-((x + .5) ** 2) / .8);
const plate = (x, y) => spine(x) - (R - sqrt(max(.02, R * R - y * y)));
const bed = (x, y) => { const r = .62, qx = CUT + r - x, qy = abs(y) - (HALF - r); return Math.hypot(max(qx, 0), max(qy, 0)) + min(max(qx, qy), 0) - r; };

function fingerGeometry(thumb) {
  const NX = 460, NA = 200, pos = new Float32Array((NX + 1) * (NA + 1) * 3), info = new Float32Array((NX + 1) * (NA + 1) * 2), idx = [];
  for (let i = 0, k = 0; i <= NX; i++) {
    const t = i / NX, x = .38 - (.38 - BACK) * (t < .45 ? .24 * (1 - cos(t / .45 * PI / 2)) : .24 + .76 * ((t - .45) / .55) ** 1.25);
    for (let j = 0; j <= NA; j++, k++) {
      const a = j / NA * PI * 2 - PI / 2, w = W(x), h = Hh(x);
      let y = cos(a) * w, z = CZ(x) + Math.sin(a) * h;
      const up = ss(-.1, .5, Math.sin(a)), d = bed(x, y);
      // knuckle creases
      const cr = (c, s, n) => { let v = 0; for (let m = -n; m <= n; m++) v += exp(-(((x - c - m * s + .1 * y * y * Math.sign(m || .4)) / .055) ** 2)) * (1 - .22 * abs(m)); return v; };
      z -= up * (.022 * cr(-3.15, .2, 2) + .04 * cr(-7.3, .3, 3) * (thumb ? 0 : 1)) * ss(1, .55, abs(y));
      z += (thumb ? 0 : 1) * up * .05 * exp(-(((x + 7.3) / .8) ** 2));
      // seat the nail: the skin meets the plate at its edge and rolls up around it
      const wt = up * (1 - ss(-.12, .22, x)) * (1 - ss(.02, .5, d)) * (1 - ss(.78, .96, abs(y) / max(w, .01)));
      const yy = cl(y, -.9, .9), roll = d < 0 ? -.1 * ss(0, .1, -d) : .06 * exp(-(((d - .13) / .13) ** 2)) - .03 * exp(-((d / .035) ** 2));
      z += (plate(x, yy) + roll - z) * wt;
      pos.set([x, y, z], k * 3); info.set([d, up], k * 2);
      if (i < NX && j < NA) { const p = k, q = k + NA + 1; idx.push(p, q, p + 1, q, q + 1, p + 1); }
    }
  }
  const S = NA + 1; for (let it = 0; it < 14; it++) { const q = pos.slice(); for (let i = 1; i < NX; i++) for (let j = 1; j < NA; j++) { const k = i * S + j, x = q[k * 3], m = .8 * ss(.1, .24, info[k * 2]) * ss(-3, -2.4, x) * ss(-.4, .1, info[k * 2 + 1] + .2); if (m > 0) for (let c = 1; c < 3; c++) pos[k * 3 + c] = q[k * 3 + c] * (1 - m) + m * .25 * (q[(k - 1) * 3 + c] + q[(k + 1) * 3 + c] + q[(k - S) * 3 + c] + q[(k + S) * 3 + c]); } }
  const g = new THREE.BufferGeometry(); g.setAttribute('position', new THREE.BufferAttribute(pos, 3)); g.setAttribute('info', new THREE.BufferAttribute(info, 2)); g.setIndex(idx); g.computeVertexNormals(); return g;
}

// free-edge outlines: half width at t (0 where the nail leaves the finger, 1 at the tip)
const SHAPES = {
  round: (t, L) => sqrt(max(0, 1 - (max(0, (t * L - L + .72) / .72)) ** 2)),
  square: (t, L) => { const c = .15, q = (t * L - L + c) / c; return (1 - .04 * t) * (q > 0 ? 1 - .2 * (1 - sqrt(max(0, 1 - q * q))) - (q > .985 ? ss(.985, 1, q) * .8 : 0) : 1); },
  almond: (t) => (1 - .3 * t * t) * sqrt(max(0, 1 - t ** 3.4)),
  coffin: (t, L) => { const c = .1, q = (t * L - L + c) / c; return (1 - .46 * ss(0, 1.1, t)) * (q > 0 ? 1 - .22 * (1 - sqrt(max(0, 1 - q * q))) - (q > .985 ? ss(.985, 1, q) * .78 : 0) : 1); },
  stiletto: (t) => (1 - t ** 1.45) ** .82,
};
const NU = 150, NV = 56;
function nailGeometry() {
  const n = (NU + 1) * (NV + 3), g = new THREE.BufferGeometry(), idx = [];
  for (const [k, s] of [['position', 3], ['normal', 3], ['edge', 1]]) g.setAttribute(k, new THREE.BufferAttribute(new Float32Array(n * s), s));
  for (let i = 0; i < NU; i++) for (let j = 0; j < NV + 2; j++) { const p = i * (NV + 3) + j, q = p + NV + 3; idx.push(p, p + 1, q, q, p + 1, q + 1); }
  g.setIndex(idx); return g;
}
function shapeNail(g, mixes, L) { // mixes: { almond: 1 } or a blend of two
  const x0 = CUT + .045, H = HALF - .03, M = Object.entries(mixes).filter((m) => m[1] > 0);
  const w = (x) => { const c = .66, q = (x0 + c - x) / c, a = q > 0 ? sqrt(max(0, 1 - q ** 2.2)) : 1; if (x <= 0) return H * a; let v = 0; for (const [k, m] of M) v += m * SHAPES[k](cl(x / L), L); return H * v; };
  const P = g.attributes.position.array, N = g.attributes.normal.array, E = g.attributes.edge.array, e = .2, th = .085;
  const Z = (x, y, ww, dw) => { const d = max(0, (ww - abs(y)) / sqrt(1 + dw * dw)), q = 1 - min(d / e, 1); return plate(x, y) + .012 - th * (1 - sqrt(max(0, 1 - q * q))); };
  for (let i = 0, k = 0; i <= NU; i++) {
    const t = (1 - cos(PI * i / NU)) / 2, x = x0 + (L - x0) * t, h = 1e-3, W0 = w(x), dw = cl((w(min(L, x + h)) - w(max(x0, x - h))) / (2 * h), -40, 40);
    for (let j = 0; j < NV + 3; j++, k++) {
      const s = cl((j - 1) / NV), sk = j === 0 || j === NV + 2, y = Math.sin((s - .5) * PI) * W0, z = Z(x, y, W0, dw);
      P[k * 3] = x; P[k * 3 + 1] = y; P[k * 3 + 2] = z - (sk ? .09 : 0);
      const f = (X, Y) => { const ww = w(X); return Z(X, Y, ww, cl((w(min(L, X + h)) - w(max(x0, X - h))) / (2 * h), -40, 40)); }, o = .006;
      let nx = -(f(cl(x + o, x0, L), y) - f(cl(x - o, x0, L), y)) / (2 * o), ny = -(f(x, y + o) - f(x, y - o)) / (2 * o);
      const m = Math.hypot(nx, ny), c = m > 5 ? 5 / m : 1; nx *= c; ny *= c; const l = 1 / Math.hypot(nx, ny, 1);
      N[k * 3] = nx * l; N[k * 3 + 1] = ny * l; N[k * 3 + 2] = l; E[k] = max(0, (W0 - abs(y)) / sqrt(1 + dw * dw));
    }
  }
  for (const k of ['position', 'normal', 'edge']) g.attributes[k].needsUpdate = true;
}

const FINISH = { cream: 0, jelly: 1, chrome: 2, glitter: 3, cateye: 4 };
const LIGHT = /* glsl */`
precision highp float;
uniform vec3 uO, uCam, uWorld; uniform mat4 uCaps; uniform vec4 uCapsB;
float hash(vec2 p) { vec3 q = fract(p.xyx * vec3(.1031, .1030, .0973)); q += dot(q, q.yzx + 33.33); return fract((q.x + q.y) * q.z); }
vec3 hash3(vec2 p) { vec3 q = fract(p.xyx * vec3(.1031, .1030, .0973)); q += dot(q, q.yxz + 33.33); return fract((q.xxy + q.yzz) * q.zyx); }
float noise(vec2 p) { vec2 i = floor(p), f = fract(p); f = f * f * (3. - 2. * f); return mix(mix(hash(i), hash(i + vec2(1, 0)), f.x), mix(hash(i + vec2(0, 1)), hash(i + 1.), f.x), f.y); }
float panel(vec3 p, vec3 r, vec3 c, vec2 h, float s) { if (r.z < .02) return 0.; vec2 q = abs(p.xy + r.xy * (c.z - p.z) / r.z - c.xy) - h; return smoothstep(s, -s, q.x) * smoothstep(s, -s, q.y); }
// the studio: one long strip beside the finger, a window with a glazing bar opposite, a dim ceiling
vec3 studio(vec3 p, vec3 r, float s) {
  p -= vec3(uO.xy * .94, 0.);
  if (r.z < .02) return mix(uWorld * .32, uWorld * .13, .1);
  // a tube behind silk: bright along the middle, falling off to its sides and ends
  vec2 q = p.xy + r.xy * (11. - p.z) / r.z - vec3(3., 8.2, 11.).xy; float ay = abs(q.y), ends = smoothstep(13.5, 6., abs(q.x));
  float a = ends * (smoothstep(1.35 + s, .75 - .5 * s, ay) * .8 + .2 * smoothstep(3.6 + s, .6, ay));
  q = p.xy + r.xy * (10. - p.z) / r.z - vec2(6.5, -10.6); float w = smoothstep(3. + s, .4, abs(q.y)) * smoothstep(-11., 5., q.x) * smoothstep(14., 7., q.x) * .75;
  vec3 room = mix(uWorld * .32, uWorld * .13, smoothstep(-.1, .55, r.z)) + uWorld * .22 * smoothstep(.75, 1., r.z);
  return room + vec3(1., .985, .95) * 16. * a + vec3(.86, .95, 1.) * 3.4 * w;
}
vec3 tone(vec3 c) { float m = max(c.r, max(c.g, c.b)); float k = m > .72 ? (.72 + .28 * (1. - exp(-(m - .72) / .28))) / m : 1.; c *= k; c = mix(c, vec3(min(1., m)), smoothstep(1., 5., m) * .9); return mix(12.92 * c, 1.055 * pow(max(c, 0.), vec3(1. / 2.4)) - .055, step(.0031308, c)); }
`;
const VS = /* glsl */`
attribute vec2 info; attribute float edge; varying vec3 vP, vN, vL; varying vec2 vI; varying float vE;
void main() { vL = position; vI = info; vE = edge; vec4 w = modelMatrix * vec4(position, 1.); vP = w.xyz; vN = mat3(modelMatrix) * normal; gl_Position = projectionMatrix * viewMatrix * w; }`;
const SKIN = LIGHT + /* glsl */`
varying vec3 vP, vN, vL; varying vec2 vI; uniform vec3 uSkin;
void main() {
  vec3 n = normalize(vN); vec2 q = vL.xy * 26.;
  float e = .6, g = noise(q) + .5 * noise(q * 2.3); n = normalize(n + .035 * vec3(noise(q + vec2(e, 0.)) - noise(q - vec2(e, 0.)), noise(q + vec2(0., e)) - noise(q - vec2(0., e)), 0.));
  vec3 k = normalize(vec3(.25, .62, .74)), f = normalize(vec3(.3, -.75, .5));
  float key = max(0., (dot(n, k) + .22) / 1.22), fil = max(0., (dot(n, f) + .4) / 1.4), sky = .5 + .5 * n.z;
  float ao = mix(.3, 1., smoothstep(-.02, .13, abs(vI.x - .0) + .015)) ; ao = mix(1., ao, smoothstep(.3, -.1, vL.x) * vI.y);
  ao *= mix(.35, 1., smoothstep(.0, 1.15, vP.z));
  vec3 c = uSkin * (key * vec3(.86, .84, .8) + fil * .16 * vec3(.85, .95, 1.) + sky * vec3(.235, .245, .235)) * ao;
  c += uSkin * uSkin * vec3(.13, .085, .06) * (1. - key) * ao;                                   // light carried through the cast
  vec3 v = normalize(uCam - vP); c += .035 * pow(max(0., dot(n, normalize(k + v))), 14.) * ao;
  gl_FragColor = vec4(tone(c * (.985 + .03 * g)), 1.);
}`;
const NAIL = LIGHT + /* glsl */`
varying vec3 vP, vN, vL; varying float vE; uniform int uFinA, uFinB; uniform vec3 uColA, uColA2, uColB, uColB2, uSkin; uniform float uWipe; int uFin; vec3 uCol, uCol2; uniform vec4 uMag; uniform float uMatte, uLen, uPx;
vec3 fr(vec3 f0, float c) { return f0 + (1. - f0) * pow(1. - c, 5.); }
vec3 flakes(vec2 p, float sc, float dens, vec3 n, vec3 v, float spread, vec3 tint) {
  vec2 g = p * sc, id = floor(g); vec3 o = vec3(0.);
  for (int j = -1; j <= 1; j++) for (int i = -1; i <= 1; i++) {
    vec2 c = id + vec2(i, j); vec3 h = hash3(c); if (h.z > dens) continue;
    vec2 d = g - c - .5 - (h.xy - .5) * .8; float a = h.x * 6.28; d = mat2(cos(a), -sin(a), sin(a), cos(a)) * d;
    float hx = max(abs(d.x) * .866 + abs(d.y) * .5, abs(d.y)), m = smoothstep(.0, -.09 - sc * uPx, hx - .3 - .22 * h.y);
    vec3 h2 = hash3(c + 71.7), fn = normalize(n + spread * (h2 * 2. - 1.));
    vec3 e = studio(vP, reflect(-v, fn), .8); o = mix(o, tint * mix(vec3(1.), .55 + .9 * hash3(c + 9.1), .16) * (dot(e, vec3(.333)) * 1.25 + .3 + .55 * h2.x * h2.x), m);
  }
  return o;
}
void main() {
  vec3 n = normalize(vN), v = normalize(uCam - vP), r = reflect(-v, n); float nv = max(0., dot(n, v));
  float wd = uWipe + .16 * (noise(vec2(vL.y * 5., 2.)) - .5) - .3 * vL.y * vL.y - vL.x; bool nw = wd > 0.; uFin = nw ? uFinA : uFinB; uCol = nw ? uColA : uColB; uCol2 = nw ? uColA2 : uColB2;
  n = normalize(n + vec3(.8, 0., 0.) * exp(-pow((wd - .03) / .035, 2.))); r = reflect(-v, n);
  vec3 k = normalize(vec3(.25, .62, .74)); float key = max(0., (dot(n, k) + .25) / 1.25), sky = .5 + .5 * n.z, dif = key * .82 + sky * .26;
  float rim = smoothstep(0., .1, vE), free = smoothstep(-.1, .12, vL.x + .28 * vL.y * vL.y);
  // what lies under the lacquer: the bed, its half moon, and the paler free edge
  vec3 under = mix(mix(uSkin * vec3(1.06, .93, .9), vec3(.86, .85, .8), .25), vec3(.8, .8, .75), free * .95);
  under = mix(under, vec3(1., .97, .92), .8 * smoothstep(.56, .44, length((vL.xy - vec2(-1.62, 0.)) * vec2(1.1, .95))));
  vec3 c; vec3 f0 = vec3(.045); float coat = 1.;
  if (uFin == 0) { c = uCol * dif * 1.02 + uCol * uCol * .1; }
  else if (uFin == 1) { float d = (1. + .55 * exp(-vE * 7.)) / max(.35, nv); vec3 T = pow(max(uCol, .004), vec3(d * .5)); c = under * T * (dif * 1.1 + .1) + uCol * .03 * dif; }
  else if (uFin == 2) { vec3 e = min(studio(vP, r, .3 + uMatte * 3.), 2.6); float el = r.y * .85 + r.x * .22 + .04;
    float g = .1 + .95 * smoothstep(-.1, .5, el) * smoothstep(1.15, .5, el) + .55 * smoothstep(-.35, -.8, el) + .3 * exp(-pow((el + .2) / .07, 2.));
    c = uCol * (g * mix(.95, .75, uMatte) + e * .42) + pow(1. - nv, 4.) * .35 * uCol; coat = .3; }
  else if (uFin == 3) {
    vec2 par = -v.xy / max(.3, v.z) * .05; c = uCol2 * dif * .9;
    vec3 a = flakes(vL.xy + par * 1.7, 34., .8, n, v, .5, uCol), b = flakes(vL.xy + par, 21., .62, n, v, .42, uCol), s = flakes(vL.xy, 11., .2, n, v, .34, mix(uCol, vec3(1.), .25));
    c = mix(c, a * .72, step(.001, a.g + a.r)); c = mix(c, b, step(.001, b.g + b.r)); c = mix(c, s * 1.1, step(.001, s.g + s.r));
  } else {
    // iron flakes lie across the magnet's field; the band is wherever that leaves them facing the light
    vec2 ax = vec2(cos(uMag.z), sin(uMag.z)), d = vL.xy - uMag.xy; float s = dot(d, vec2(-ax.y, ax.x)), al = dot(d, ax);
    s += .1 * al * al * .35; vec2 gp = mat2(.8, -.6, .6, .8) * vL.xy; float g = noise(gp * 62.) - .5, g2 = (noise(gp * 190.) + noise(gp.yx * 131. + 7.)) * .62 - .62, g3 = noise(vL.xy * 9.) - .5;
    float tilt = atan(s + g3 * .035, uMag.w) * 1.7 + g * .16 + g2 * .3 * smoothstep(.03, .004, uPx);
    vec3 fn = normalize(vec3(vec2(-ax.y, ax.x) * -sin(tilt), cos(tilt))); fn = normalize(fn + vec3(n.xy * .3, 0.));
    vec3 hv = normalize(v + normalize(vec3(.02, .1, 1.))); float a = max(0., dot(fn, hv)), core = pow(a, 60.), wide = pow(a, 9.);
    c = uCol2 * (.28 + .5 * dif) * (.6 + .4 * rim) + uCol * wide * .55 + mix(uCol, vec3(1.), .16) * core * (1.05 + 1.1 * g2 + .5 * g);
    c *= mix(.72, 1., nv);
  }
  c *= mix(.55, 1., rim);
  float so = uMatte * 5.; vec3 e = studio(vP, r, .02 + so); vec3 F = fr(f0, nv);
  c = c * (1. - F * coat) + e * F * coat * mix(1., .34, uMatte) * mix(.6, 1., rim);
  gl_FragColor = vec4(tone(c), 1.);
}`;
const TABLE = LIGHT + /* glsl */`
varying vec3 vP; uniform vec4 uCA[10]; uniform vec4 uCB[10]; uniform vec3 uTable;
float capSh(vec3 ro, vec3 rd, vec3 a, vec3 b, float r, float k) {
  vec3 ba = b - a, oa = ro - a; float oad = dot(oa, rd), dba = dot(rd, ba), baba = dot(ba, ba), oaba = dot(oa, ba);
  vec2 th = vec2(-oad * baba + dba * oaba, oaba - oad * dba) / (baba - dba * dba); th.x = max(th.x, .0001); th.y = clamp(th.y, 0., 1.);
  float d = length(a + ba * th.y - ro - rd * th.x) - r, s = clamp(k * d / th.x + .5, 0., 1.); return s * s * (3. - 2. * s);
}
float capAO(vec3 p, vec3 a, vec3 b, float r) { vec3 ba = b - a, pa = p - a; float h = clamp(dot(pa, ba) / dot(ba, ba), 0., 1.); vec3 d = pa - h * ba; float l = length(d); return 1. - clamp(d.z * -1. / l, 0., 1.) * min(1., r * r / (l * l)) ; }
void main() {
  vec3 k = normalize(vec3(.25, .62, .74)), k2 = normalize(vec3(.3, -.7, .7)); float s = 1., s2 = 1., o = 1.;
  for (int i = 0; i < 10; i++) { if (uCA[i].w <= 0.) continue; s = min(s, capSh(vP, k, uCA[i].xyz, uCB[i].xyz, uCA[i].w, 1.15)); s2 = min(s2, capSh(vP, k2, uCA[i].xyz, uCB[i].xyz, uCA[i].w, 1.)); o *= mix(1., capAO(vP, uCA[i].xyz, uCB[i].xyz, uCA[i].w), uCB[i].w); }
  float g = noise(vP.xy * 40.) + noise(vP.xy * 91.);
  vec3 c = uTable * (vec3(.7, .69, .67) * mix(.24, 1., s) + .1 * s2 + .27 * uWorld / .6) * mix(.3, 1., o);
  gl_FragColor = vec4(tone(c * (.99 + .012 * g)), 1.);
}`;

const lin = (h) => { const c = new THREE.Color(h); return new THREE.Vector3(c.r, c.g, c.b); }; // three converts hex to linear
function createHand(canvas, { table = '#a9bdb3', skin = '#f1e6d8' } = {}) {
  const gl = new THREE.WebGLRenderer({ canvas, antialias: true, alpha: true, powerPreference: 'high-performance' });
  const scene = new THREE.Scene(), cam = new THREE.PerspectiveCamera(20, 1, 1, 200);
  const base = { uCam: { value: cam.position }, uWorld: { value: lin(table) }, uSkin: { value: lin(skin) } };
  const fg = fingerGeometry(), CA = Array.from({ length: 10 }, () => new THREE.Vector4()), CB = Array.from({ length: 10 }, () => new THREE.Vector4());
  const plane = new THREE.Mesh(new THREE.PlaneGeometry(160, 160), new THREE.ShaderMaterial({ vertexShader: VS, fragmentShader: TABLE, uniforms: { ...base, uO: { value: new THREE.Vector3() }, uTable: { value: lin(table) }, uCA: { value: CA }, uCB: { value: CB } } })); scene.add(plane);
  const fingers = [];
  function add({ x, y, rot, scale, wide = 1 }) {
    const i = fingers.length, g = new THREE.Group(), o = { value: new THREE.Vector3(x, y, 0) }, ng = nailGeometry();
    const u = { ...base, uO: o, uFinA: { value: 0 }, uColA: { value: lin('#7a1026') }, uColA2: { value: lin('#1a0308') }, uFinB: { value: 0 }, uColB: { value: lin('#7a1026') }, uColB2: { value: lin('#1a0308') }, uWipe: { value: 9 }, uMag: { value: new THREE.Vector4(-.4, .05, .35, .42) }, uMatte: { value: 0 }, uLen: { value: 1.4 }, uPx: { value: .005 } };
    const nail = new THREE.Mesh(ng, new THREE.ShaderMaterial({ vertexShader: VS, fragmentShader: NAIL, uniforms: u, side: THREE.DoubleSide })), body = new THREE.Mesh(wide > 1 ? fingerGeometry(true) : fg, new THREE.ShaderMaterial({ vertexShader: VS, fragmentShader: SKIN, uniforms: { ...base, uO: o } }));
    g.add(body, nail); g.position.set(x, y, 0); g.rotation.z = rot; g.scale.set(scale, scale * wide, scale); scene.add(g);
    const f = { g, nail, body, u, scale, shape(m, L) { shapeNail(ng, m, L); f.L = L; f.caps(); }, caps() { g.updateMatrixWorld(); const P = (x, z) => new THREE.Vector3(x, 0, z).applyMatrix4(g.matrixWorld); let a = P(-15, 1.12), b = P(-.72, .9); CA[i].set(a.x, a.y, a.z, .86 * g.scale.x); CB[i].set(b.x, b.y, b.z, .8); a = P(-1.6, 1.1); b = P(max(.05, f.L - .7), 1.1); CA[i + 5].set(a.x, a.y, a.z, .66 * g.scale.x); CB[i + 5].set(b.x, b.y, b.z, .25); } };
    f.shape({ almond: 1 }, 1.5); fingers.push(f); return f;
  }
  return { gl, scene, cam, add, fingers, base, plane };
}
```

How it fits together:

- **Finger.** A tube of 461 × 201 vertices with more rings near the tip. The width and height profiles come from small lookup tables. Creases are added at two knuckles (one on the thumb). The skin is then pulled onto the underside of the nail plate, given a rolled fold around it, and smoothed 14 times near the nail only. `info` stores the distance from the nail bed and how far the vertex faces up.
- **Nail.** A 151 × 59 grid rebuilt whenever shape or length changes. The free edge follows one of the `SHAPES` outlines, or a blend of two while morphing. Edges round over within .2 units and a hidden skirt closes the sides. Normals are computed from the height function, not from triangles, so reflections stay clean. `edge` stores the distance to the rim.
- **Light.** `studio()` returns what a reflected ray sees: a long softbox tube, a dim window opposite, and a room tinted with the table colour. It gives the white streaks. The `s` argument blurs them, which is how matte works. Diffuse light uses the same key direction, `normalize(.25, .62, .74)`, in all three shaders.
- **Tone.** `tone()` compresses highlights above .72 towards white and converts to sRGB. Leave three.js's own output conversion out.
- **Table shadow.** Each finger and each free edge is a capsule (`uCA`, `uCB`; ten in all). The table shader computes soft shadows and contact darkening from those capsules analytically.
- `smoothstep` is sometimes called with its edges reversed. This works on real GPUs; keep it.
- `panel()`, `uCaps`, `uCapsB` and `uLen` are left over and unused. You may drop them.

### 5.3 The five finishes

`uFin` selects a branch in the lacquer shader. `uCol` is the polish and `uCol2` the base.

| Finish | How it is made |
|---|---|
| Cream (0) | flat diffuse colour under a clear coat |
| Jelly (1) | the bare nail (pink bed, pale half moon, white free edge) seen through coloured, view-dependent absorption |
| Chrome (2) | the studio reflected in the polish colour, with a drawn horizon line |
| Glitter (3) | three layers of hexagonal flakes at scales 34, 21 and 11, each flake with its own tilt and tint, the lower layers shifted by parallax |
| Cat-eye (4) | flakes tilted by the magnet; the bright band is where they face the light |

All five share a clear coat with Fresnel reflection. `uMag` is the magnet: x and y position on the nail, angle, and width (.42).

### 5.4 The hand

```js
const POSE = [[4.6, 6.95, .27, 1.06, 1.2], [.55, 3.25, .05, .97], [-1, 0, 0, 1], [.25, -3.15, -.05, .96], [2.9, -5.95, -.13, .82]];
```

Each entry is `[x, y, tilt, scale, widening]`. Add each finger with `rot = π - tilt`, so the fingertips point left. The thumb is at the top of the picture and the little finger at the bottom. Only the thumb has a widening (1.2), which also gives it the thumb geometry.

The free edge is not the same on every finger: multiply the length by `.86, .97, 1, .96, .9`, thumb to little.

### 5.5 Swatches

Every swatch in the interface is the real lacquer, rendered once at start-up:

1. Hide the table, all skin and all nails except the middle finger's. Give that nail an almond shape of length 1.3 and move it to the origin.
2. Set the renderer to 200×110 at pixel ratio 1. Camera at `(.24, -1.05, 6.35)` looking at `(.24, -.02, 1.25)`. Magnet `(-.25, 0, .5, .42)`, `uPx` .017.
3. For each of the 30 shades, render and copy the canvas into a 110×200 canvas turned by 90°, so the nail points up. The background is transparent.
4. Restore everything. Interface swatches are copies of these canvases.

### 5.6 Camera and layout

The camera is described by framing, not by position. `shot(0)` is the close-up and `shot(1)` the hand. Each returns `s` (pixels per world unit), a world point `(wx, wy)`, the pixel `(X, Y)` where that point must sit, and a roll. On small screens the close-up is rolled by 90°, so the nail points up. `place(t)` blends the two at scroll progress `t` and then positions everything that follows the camera.

```js
let W, HH, port, last = 0, u = 0, moved = 0; const D2R = Math.PI / 180, hero = document.querySelector('.hero'), panel = $('panel'), V = new THREE.Vector3(), ease = (t) => t * t * t * (t * (6 * t - 15) + 10), mix = (a, b, t) => a + (b - a) * t;
function shot(k) { // where the camera must be for this framing: pixels per unit, and which world point sits at which pixel
  if (!k && port) { const h = hero.firstElementChild, a = h.offsetTop + h.offsetHeight + 16, b = hero.lastElementChild.offsetTop - 14; return { s: Math.min(W / 2.3, (b - a) / 3.4), wx: -.9, wy: 0, X: W * .5, Y: (a + b) / 2, roll: Math.PI / 2 }; }
  if (!k) return { s: Math.min(W / 5.7, HH / 3.35), wx: -.7, wy: 0, X: W * (HH < 520 ? .66 : .53), Y: HH * .575, roll: 0 };
  if (port) { const h = HH - panel.offsetHeight - 78, s = Math.min(h / 15.6, (W - 92) / 12.6); return { s, wx: -1 - L, wy: .4, X: Math.max(120, W - (11 + L) * s), Y: 76 + h / 2, roll: 0 }; }
  const px = W - panel.offsetWidth, s = Math.min((HH - 96) / 16.2, (px - 215) / 13.4); const over = Math.max(0, W * .028 + 168 - (px - (12 + L) * s)); return { s, wx: 11, wy: .35, X: px + over, Y: 62 + (HH - 62) / 2, roll: 0 };
}
function place(t) {
  const a = shot(0), b = shot(1), k = ease(t), s = Math.exp(mix(Math.log(a.s), Math.log(b.s), k)), roll = mix(a.roll, b.roll, k), q = (o) => { const dx = -(o.X - W / 2) / o.s, dy = (o.Y - HH / 2) / o.s, c = Math.cos(o.roll), n = Math.sin(o.roll); return [o.wx + dx * c - dy * n, o.wy + dx * n + dy * c]; };
  const A = q(a), B = q(b), z = (1 / s - 1 / a.s) / (1 / b.s - 1 / a.s) , tx = mix(A[0], B[0], z), ty = mix(A[1], B[1], z), D = HH / s / (2 * Math.tan(10 * D2R)), til = .2;
  cam.up.set(-Math.sin(roll), Math.cos(roll), 0); cam.position.set(tx + Math.sin(roll) * D * til, ty - Math.cos(roll) * D * til, 1.3 + D); cam.near = D * .4; cam.far = D * 3; cam.lookAt(tx, ty, 1.3); cam.updateProjectionMatrix(); cam.updateMatrixWorld(); H.fingers.forEach((f) => f.u.uPx.value = 1 / s / f.scale / gl.getPixelRatio());
  H.fingers.forEach((f, i) => { const y = POSE[i][1] + Math.sign(POSE[i][1]) * 2.6 * (1 - k), yy = f.g.position.y; if (Math.abs(y - yy) > 1e-4) { f.g.position.y = y; f.u.uO.value.y = y; f.caps(); } });
  hero.style.opacity = Math.max(0, 1 - t * 2.6); hero.style.visibility = t > .4 ? 'hidden' : ''; const p = ease(Math.min(1, Math.max(0, (t - .2) / .62))); panel.style.transform = port ? `translateY(${(1 - p) * 102}%)` : `translateX(${(1 - p) * 102}%)`; panel.style.visibility = p < .01 ? 'hidden' : '';
  $('rows').style.opacity = Math.max(0, (t - .6) / .3); $('rows').style.visibility = t < .61 ? 'hidden' : '';
  if (t > .6) { const Y = H.fingers.map((f) => { V.set(f.L, 0, 1.3).applyMatrix4(f.g.matrixWorld).project(cam); return [(V.x + 1) * W / 2, (1 - V.y) * HH / 2]; }), pad = port ? 18 : Math.max(18, Math.min(44, W * .028)), gap = port || HH < 520 ? 46 : 84; rows.forEach((r, i) => { const li = r.parentNode, h = Math.min(gap, b.s * 3.05), w = Math.max(70, Y[i][0] - pad - (port ? 6 : 14)); li.style.cssText = `transform:translateY(${Y[i][1] - h}px);height:${h}px;width:${w}px`; }); }
}
```

- The zoom is interpolated on a log scale and the pan is tied to the zoom, so the movement feels like one pull-back.
- The four other fingers start 2.6 units further from the middle finger and close in as the camera pulls back.
- The camera is tilted slightly (`til = .2`): it looks from a little below the picture.
- The hero text is gone by `t ≈ .4`. The panel slides in between `t = .2` and `.82`. The order rows fade in from `t = .6` to `.9`.
- Each order row runs from the left gutter to its fingertip, so its rule seems to end at the nail.
- `size()` runs on resize and after every quality change. It sets the renderer's pixel ratio and size, updates `port` and the camera, and calls `place()`.
- On a very short window in the narrow layout, almost no height is left between the headline and the sentence. Keep `s` positive there, because `place()` takes its logarithm: give the free height a lower limit or shrink the headline.
- `uPx` is the size of one screen pixel in nail units, so it depends on the current pixel ratio. The shader uses it to fade detail that would shimmer.

## 6. Interactions

### 6.1 The magnet

- On `pointermove` and `pointerdown` over the stage, cast a ray onto the plane z = 1.5 and convert the point to each finger's space. A finger is hit if `|y| < 1.35` and `-12 < x < L + .5`.
- If the hit is on the nail end (`x ≥ -2.8`), set that finger's magnet target: x clamped to [-1.9, L], y to [-.85, .85], angle `.12 + .5 * (x + .4)`, width .42. The magnet approaches its target with `1 - exp(-dt * 7)`.
- Until the visitor first does this, and while the close-up is showing, the middle finger's magnet drifts by itself: `x = -.35 + .3 sin(now/2300)`, `y = .48 sin(now/1500)`, `angle = .34 + .16 sin(now/2900)` (now in ms).
- Every finger starts with its magnet at `(-.35, .02, .34, .42)`. Magnets act on any nail, but only cat-eye shows it.

### 6.2 Designing

- Choose a finger by clicking its row, or by clicking the finger itself once the hand is in view (progress ≥ .8).
- Choosing a finish applies its first shade. Choosing a shade changes the current finger.
- A new polish is painted on: the old one moves to the `B` uniforms, the new one goes in `A`, and `uWipe` runs from -2.1 at 6.5 units a second. The front is a wavy line with a small raised ridge, moving from cuticle to tip.
- "Use on all five" copies the polish to every finger, 110 ms apart for each step away from the current one.
- Shape and length apply to all five nails. They morph over about .38 s (rate 2.6 per second, eased): the outline blends from the old shape to the new one while the length changes.
- Gloss and matte cross-fade at rate 9.
- The shape buttons' icons are drawn from the same outline functions: a 22×34 viewBox, 61 points on each side, half width `9.4 * SHAPES[k](t, 1.4)`, `y = 21 - 19.5t`, with `t = (1 - cos(πj/60))/2`, closed at the bottom with `V25C20.4 30 16 32.6 11 32.6S1.6 30 1.6 25Z`. They are 34px high strokes of width 1.4.

### 6.3 Booking

- The main button reads "Pick a time" in the designer and opens the diary. In the diary it reads "Choose a start", disabled at opacity .55, until a time is chosen, then "Book {time}". It is hidden in the last view.
- Days are the next six days from tomorrow in Seoul's calendar, whatever the visitor's time zone, leaving out Mondays. Use `Intl.DateTimeFormat('en-GB', { timeZone: 'Asia/Seoul', … })`. The first day is chosen.
- `#mon` shows the month or months covered, joined with " and ", followed by ", Seoul time".
- A start is taken when `(dayOfMonth * 7 + slotIndex * 5) % 11 < 4`. Taken buttons are disabled and labelled "{time}, taken". Changing the day clears the time.
- Booking shows `{weekday} {day} {month}, {time}` as the heading of the last view, for example "Sat 2 January, 12:30".
- The bill's lines are `Gel set, {shape}, {gloss or matte}` at ₩50,000, then one line per priced finish (`Cat-eye, 2 fingers` when there is more than one), then `{length} extensions` if they cost anything.
- Changing views moves focus to the new view's heading without scrolling. The back links return to the designer and focus its heading. Clicking a finger from any view goes back to the designer.

### 6.4 "Design a set" links

Every `data-go` link prevents the default and scrolls to `innerHeight`, smoothly unless motion is reduced. The page has no element with the id `studio`, so the script must handle these links. If the link was used from the keyboard (`event.detail` is 0), move focus to the current finger's row once the hand has arrived (progress > .95).

## 7. Motion

- Scroll progress is `t = clamp(scrollY / stageHeight)`. The displayed value follows with `1 - exp(-dt * 14)`, so the camera lags slightly behind the scroll. Nothing hijacks the scroll.
- `ease` is `t³(t(6t - 15) + 10)`, used for the camera, the panel and the morph.
- The frame loop is one `requestAnimationFrame` chain with `dt` capped at .05 s. Each frame it updates the scroll, idle magnet, magnets, wipes, matte and morph, and renders only if something changed (a `dirty` flag).
- CSS transitions: button background .25s, option background .2s, shade name colour .2s, the row's rule .5s `cubic-bezier(.2,.8,.2,1)`.
- There is no loader and there are no scroll reveals.

## 8. Responsive behaviour

The **narrow** layout below is for phones held upright: `(max-width: 599px), (max-width: 760px) and (max-aspect-ratio: 1/1)`. Everything else, including any phone on its side from 600px wide, is **wide**: `(min-width: 761px), (min-width: 600px) and (min-aspect-ratio: 1001/1000)`.

- **Wide, up to 1100px:** 20px side padding in the panel's views and pay bar. Up to 1000px the info columns also stack.
- **Narrow** (also `port` in the script, through `matchMedia`):
  - Header top padding 18px, and the "Prices" link is hidden. Hero padding `74px 18px 26px`, h1 `clamp(42px, 12.6vw, 60px)`. The sentence (16px, max-width 21em) and a full-width button stack with an 18px gap.
  - In the close-up the camera rolls by 90°, so the nail points up between the headline and the sentence. Its scale is `min(W / 2.3, freeHeight / 3.4)`.
  - The panel becomes a bottom sheet: full width, 52% high, with 22px top corners. It slides up instead of in from the right. Its views have no top margin, `14px 18px 6px` padding and a 12px gap. h2 is 25px, the price 23px, buttons 48px high.
  - The Polish / Shape tabs appear (40px high), and only one of the two groups shows at a time.
  - Finish swatches are 26×47px and shade swatches 24×43px.
  - Order rows show the finger and shade only (17px, wrapping allowed), without the finish. They are at least 70px wide.
  - The info columns stack, and each price row becomes a small grid: name and price on the first line, description below.
- **Narrow and ≤720px high:** the panel is 54%, with tighter gaps (7px), h2 21px, tabs 34px, swatches 20×36px, time buttons 40px.
- **Wide and ≤780px high:** view margin 58px and a smaller gap, `clamp(8px, 1.9vh, 14px)`; h2 27px; finish swatches 27×49px; shade swatches 24×44px; smaller paddings.
- **Wide and ≤520px high** (a phone on its side): hero padding `62px var(--pad) 20px`, h1 44px, sentence 15px and 19em; the nail sits further right (66% of the width instead of 53%); order rows are at most 46px high, show 18px names and hide the finish.
- **≥600px and ≤520px high:** the header is `position: absolute`, so it scrolls away with the page instead of covering a short screen, and segmented controls are 40px high.
- **Touch (`hover: none`):** text links and header links get 12px vertical padding for an easier target.
- The stage uses `svh` units with `vh` fallbacks.

## 9. Performance

- Render on demand: the `dirty` flag skips the GPU when nothing moves. In the close-up the idle magnet keeps it rendering until the visitor first moves across a nail. After that, and in the hand view, a still page costs nothing.
- When the stage is well past (`scrollY > 2.2 × stage height`) the frame loop returns early.
- No textures, no shadow maps and no post-processing, so memory use is small. Shadows and reflections are formulas.
- Four fingers share one skin geometry. The thumb has its own.
- Swatches are rendered once and copied, never re-rendered.
- **Quality governor.** Measure real frame times and move between quality levels, lowest first. Here a level is only a pixel ratio: .75, 1, 1.25, 1.5, 1.75 and 2. Leave out levels above the device's own ratio, but always keep .75 and 1. Start at the highest one left.
  - Count a frame only if the frame before it was drawn; a still page says nothing about speed. Skip the first 30 frames, 12 frames after each change, and any gap over 150 ms. Then average every 40 frames.
  - Average over 20.5 ms: go down one level, and rule out the level that was too slow, apart from the one second chance below, so the picture does not bounce between two levels. Under 12.5 ms: go up one level, if that is still allowed.
  - Second chance: stutter while the page loads can cost a level the device could really hold, and on a 60 Hz screen the average never gets under 12.5 ms. So after four averages in a row under 17.6 ms, go up one level, never above the starting one. Each level gets this once; if it is too slow again, it stays ruled out.
  - Some phones lock to 30 fps to save battery, and a lower level cannot help them. A step down that leaves the average above 93% of what it was counts as useless. After two useless steps in a row, with the average between 30 and 36 ms, go back to the starting level and stop adjusting.
  - `?q=N` in the URL holds one level for inspection (0 is the lowest; numbers above the top level give the top level).
- A morph rebuilds all five nails on the CPU each frame, for under half a second.

## 10. Accessibility and honesty

- The canvas is `aria-hidden`; everything it can do is also available from real controls. Fingers, finishes, shades, shapes, coat, days and times are buttons with `aria-pressed`. Shades have an `aria-label`. The range has `aria-label="Length"` and an `aria-valuetext` such as "Long".
- The total and the time are in an `aria-live="polite"` region.
- Focus moves with the view (6.3), and keyboard users are taken to the finger list by the "Design" links (6.4).
- Elements that are faded or slid away also get `visibility: hidden`, so they cannot be reached with the keyboard.
- `prefers-reduced-motion: reduce`: all CSS transitions are off. The camera has only two positions and jumps between them halfway. Wipes, morphs and matte are instant, "Use on all five" has no stagger, the idle magnet is still, and scrolling to the studio is not animated.
- **Without WebGL:** if creating the renderer throws, add `nogl` to `<body>`. This shows the poster, shortens the track to one screen, and hides the rows, the panel and every "Design" link. The hero sentence becomes "A nail studio in Seongsu, Seoul. The designer needs WebGL, which this browser has turned off, but the prices are below." The price table is filled in either way.
- Honesty: the last view says that nothing was booked or sent, and the footer line says that the business, its address, prices and shades are made up. No data leaves the page.

## 11. Acceptance checklist

1. The page opens on one large almond nail pointing left, on a pale green table, with "Lacquer, held / to the light." at the top left, a sentence at the bottom left and a wine button at the bottom right.
2. The nail is nearly black wine with a grainy pink band and a crisp white streak along its upper half. The finger is smooth and cream, with a soft fold around the nail and a soft shadow on the table.
3. The band drifts slowly by itself. When the pointer crosses the nail, it follows and tilts, and stays where you leave it.
4. Scrolling one screen pulls back smoothly to five fingers, thumb at the top. The panel slides in from the right, and five ruled rows appear, each ending at a fingertip.
5. The first state reads Thumb Persimmon, Index Omija, Middle Wine, Ring Moon jar, Little Brass, with Middle selected, ₩80,000 and "Both hands, 92 min".
6. The five finishes are clearly different: flat, sheer with a visible half moon, mirror-like, sparkling, and a moving line.
7. Choosing a shade wipes it on from cuticle to tip, and the row's name, the price and the time update.
8. "Use on all five" spreads out from the selected finger.
9. Shape and length morph smoothly on all five nails. Long adds ₩15,000 and Extra long ₩25,000.
10. Matte softens the reflections on every nail; Gloss brings them back.
11. Every swatch looks like the nail it stands for.
12. "Pick a time" shows six days without a Monday, some starts struck through, and a bill with five small nails. Booking one shows its date and time and the note that nothing was booked.
13. The dark price section slides over the header. Its table has six rows.
14. At 390×844 the picture stays smooth on a mid-range phone. The nail points up in the first screen. In the second, the hand is above a bottom sheet with Polish and Shape tabs, and the row labels do not cover the nails.
15. On an 844×390 phone on its side, the nail is right of the headline, the header scrolls away with the page, and the panel is a column on the right.
16. With WebGL off, the headline, the poster (or the plain table colour) and the prices are still there, with no dead buttons.
17. `?q=0` shows a softer picture with the same layout and colours.
18. The console is free of errors.
