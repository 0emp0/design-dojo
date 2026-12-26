# Bouffant: recreation prompt

A one-page site for Bouffant, a fictional hair salon in Antwerp. A painted woman in profile wears an enormous head of striped hair with the salon's name written along it. You grab the hair and pull it into a new cut, and she opens her eyes and smiles when it gets big. You can change its colour and book it. Live page: https://emp0-landing.vercel.app/services/web-design/bouffant

Paste everything below the line into the model.

---

Build a single-page website for "Bouffant", a sample hair salon site. Every value below comes from the reference build. Use them exactly; do not round, restyle or add features.

## 1. Deliverable and tech constraints

- One static file, `index.html`, with inline `<style>` and one inline `<script type="module">`. No libraries at all: no three.js, no GSAP, no smooth-scroll library. The hair is painted on canvas 2D in plain JavaScript, and the same painter draws the woman on the stage, seven posters and a closing queue of six women.
- Thirty small pictures (for each of six sitters: a face, an ear, and three patches for a half-open eye, an open eye and a smile; all transparent WebP) are embedded as data URIs. Section 6 explains how to make them.
- `<html lang="en">`. Head: `<meta charset="utf-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`, `<title>Bouffant, a hair salon in Antwerp</title>`, `<meta name="description" content="Bouffant, a hair salon in Antwerp. Pull the hair into the cut you want, pick a shade and book it.">`. The favicon is an inline SVG, 32×32: a `#ff8fb8` circle filling the square and an arch of hair, `path d="M6 20a10 10 0 0 1 20 0"`, no fill, stroke `#3d0a1c`, width 6. Preconnects to `https://fonts.googleapis.com` and `https://fonts.gstatic.com` (crossorigin).
- Fonts: `https://fonts.googleapis.com/css2?family=Caprasimo&family=Familjen+Grotesk:wght@500;600;700&display=swap`

## 2. Concept

The salon sells big hair, so the page is one big head of hair. There is no hero section with a picture in it: the hair is the picture, the logo (its name runs along one stripe), the product and the control. Pull the crown for height, the back for width, and the ends for length and flick. The nearest of seven named cuts is always shown with its time and price, so playing with the hair is choosing a service.

She is not a mannequin. Her eyes are closed at rest. She half opens one when you take hold of her hair, looks when you pull far enough, and smiles when the hair gets bigger.

Six dyes change everything at once: the hair's four colours, the background, the sitter, her eye shadow and her clothes. Each dye is a complete poster in flat colour.

The style is a painted salon poster: a flat ground, fat rounded serif type, hair as bold stripes made of separate tapering locks with fine strands and loose flyaways, and a realistic, softly painted face with long lashes. The contrast between the graphic hair and the painted skin is the look, so do not simplify the face to flat shapes.

Below the stage, all seven cuts hang on a wall as posters of different sizes, each with its own crop and lettering. Choosing one puts it on her. The page ends with a queue of six women in ever bigger hair, each looking at the one in front of her.

## 3. Art direction

### Tokens

```css
:root { --disp: 'Caprasimo', 'Cooper Black', Georgia, serif; --bg: #f7b1c8; --ink: #3d0a1c; --on: #fff; }
```

The script writes `--bg`, `--ink`, `--on`, `--cloth`, `--onc` and `--word` for the chosen dye on the page, and again on each poster and queue panel (section 5.1). `--on` is the text colour on `--ink`, and always equals the background colour. `--onc` is the text colour on her clothes: whichever of the ink, the background, `rgb(255, 248, 238)` and `rgb(42, 6, 18)` has the most contrast with the cloth.

Two colours never change with the dye: the closing section's ground `#fff3e2` and its heading `#3d0a1c`.

### Type

- **Caprasimo** (400) for headings, poster lettering, the address, the hours and the word in the hair. Fallbacks Cooper Black, Georgia.
- **Familjen Grotesk** (500, 600, 700) for the rest, fallback system-ui. Body `500 17px/1.4`.
- `h2`: `400 clamp(38px, 3.7vw, 60px)/.95`, `text-wrap: balance`, no focus outline.

### Base

- `* { box-sizing: border-box; margin: 0 }`. `body`: background `--bg`, colour `--ink`, both transitioning over .6s, `overflow-x: clip`.
- `:focus-visible`: 3px solid `--ink`, offset 4px, radius 6px (on the posters the outline is `--on`). `[hidden] { display: none !important }`.
- `button`: font and colour inherited, no background, border or padding, `cursor: pointer`.
- `.btn`: background `--ink`, colour `--on`, weight 700, padding 15px 24px, fully round, no wrapping; `scale(1.04)` on hover (.2s); disabled at opacity .55. `.inv` swaps the colours. `.link`: weight 700, 2px underline, offset 4px, padding 10px 0.
- `.chip`: 44px high, fully round, 2px `--ink` border, weight 700, 16px. Hover: 14% ink tint (`color-mix`). Pressed: filled `--ink` with `--on` text. Disabled: no border, line through, opacity .6.
- No drop shadows or soft gradients in the interface, only in the painting.

## 4. Page structure (in DOM order)

### 4.1 `section#stage` (`aria-label="Pull the hair to choose a cut"`)

Relative, 100svh, min-height 560px, overflow hidden, `touch-action: pan-y`.

1. `h1.sr` "Bouffant, a hair salon in Antwerp" (`.sr`: absolute, `clip-path: inset(50%)`).
2. `canvas#art` (`aria-hidden="true"`): absolute, full size, `touch-action: pan-y`. The script shows a `grab` cursor over the hair; `.drag` on the body makes it `grabbing`.
3. `header`: absolute at the top, z-index 2, padding 24px 34px, flex, gap 28px, weight 700, no pointer events except on the links. "Hair salon, Antwerp"; `#hint` "Grab the hair and pull" pushed right with `margin-left: auto`; then links "Cuts" (`#wall`) and "Visit" (`#visit`), gap 22px, underlined on hover (2px, offset 5px). The hint fades out for good (.4s) after the first pull (`body.pulled`).
4. `div#side`: absolute, z-index 2, right 34px, bottom 32px, 284px wide, column, gap 26px.
   - `p#pull` "Grab the hair and pull": the hint for tall layouts, hidden here.
   - `div#look`: `h2#name` (`aria-live="polite"`, `tabindex="-1"`), the nearest cut; `p#cost` (margin 10px 0 18px, weight 600): "`<span>`Cut and colour, `</span>`60 minutes, €72"; `button.btn#open` "Book this hair".
   - `div#when` (hidden): the booking panel, in place of `#look`.
     - `h2#wh` (`tabindex="-1"`) with the cut's name; label "Day, Antwerp time" and `#days`, four chips in four columns (58px high, 15px, line height 1.1, radius 18px, "Tue`<br>` 29"); label "Start" and `#times`, six chips in three columns; both groups have `role="group"` and are labelled by their labels (weight 700, margin 16px 0 8px; gap 6px).
     - A row (gap 8px 18px, 20px top margin, wraps): `button.btn#go` "Pick a start" (disabled until a time is chosen, then "Book 09:30, €72") and `button.link#back` "Change the hair".
   - `div#dye` (`role="group"`, `aria-label="Hair colour"`): six 38px round swatches, gap 11px, each a striped disc `linear-gradient(90deg, h2 0 25%, h0 0 55%, h1 0 80%, h3 0)` of its four hair colours with a 1.5px ink ring. Hover scales to 1.12 (.25s). The pressed one has rings `0 0 0 3px var(--bg), 0 0 0 6px var(--ink)`. `aria-label` is the dye's name.
5. `div#bill` (`inert` until booked): a confirmation band across the bottom, z-index 3, min-height 170px, background `--ink`, text `--on`, padding 26px 34px 28px, flex, space-between, bottom-aligned, gap 24px. It waits at `translateY(101%)`, hidden, and springs up over .7s `cubic-bezier(.2, 1.1, .3, 1)` when the body gets `.booked`. It leaves over .7s `cubic-bezier(.2, 1.2, .3, 1)` and is hidden after that.
   - `h2#bh` (`tabindex="-1"`, `clamp(40px, 5.7vw, 116px)`, line height .92): "Tue 29 December, 09:30". `p#bt` (14px top margin, 600): "The Bouffant in Tomato, 60 minutes, €72. This is a sample salon, so nothing was booked or sent." `button.btn.inv#again` "Start over".
   - While booked, `#side` (faded over .3s) and the hint are hidden and the hair cannot be pulled.

### 4.2 `section#wall`

`.head` holds h2 "Seven cuts on the wall" and "Pick one and she’ll wear it. Then pull it about until it’s yours." Seven `button.poster` cells follow; the script creates them (section 7).

### 4.3 `section#visit` (verbatim)

```html
<section id="visit"><h2>The bigger<br> the better</h2><div id="queue" aria-hidden="true"></div>
<div class="foot"><p class="addr">Kloosterstraat, Antwerp</p><p class="hours">Tuesday to Saturday,<br> 09:30&nbsp;to&nbsp;18:30</p><div class="fine"><p>Cuts are €46 to €98, depending on how much hair you’re after, and any of the six house shades is included. If it’s your first time with colour, come by for a skin test 48 hours before.</p><button class="btn inv" id="up">Choose your hair</button></div></div><p class="end">Bouffant is a sample business made to show a design. Its address and prices are made up.</p></section></main>
```

- Its styles, and those of the queue, are in section 8.
- The "Choose your hair" button closes any booking, glides to the top and focuses the cut's name.

## 5. The hair painter

Units: the head is about 2 units wide. The ear is near (0, 0), she faces +x, and y points down. Everything is drawn in these units on a canvas scaled by `R` pixels per unit.

### 5.1 Data (verbatim)

A cut is six numbers: `V` height of the crown, `B` width at the back, `L` length, `C` flick at the ends (positive out, negative under), `W` waves, `T` taper. After them come minutes and euros. A dye is: name, background, four hair colours, the word's colour, skin (not used by the page; the skin is in the pictures), clothes and earring, ink. The strips are listed from the skull outwards as thickness and hair colour; the strip marked with a third value carries the salon's name.

```js
const $ = (i) => document.getElementById(i), NS = 'http://www.w3.org/2000/svg', mk = (t, a, p) => { const e = document.createElementNS(NS, t); for (const k in a) e.setAttribute(k, a[k]); p && p.append(e); return e; }, { sin, cos, PI, min, max, hypot, abs } = Math, cl = (v, a = 0, b = 1) => min(b, max(a, v)), mix = (a, b, t) => a + (b - a) * t, ss = (a, b, v) => { v = cl((v - a) / (b - a)); return v * v * (3 - 2 * v); }, still = matchMedia('(prefers-reduced-motion: reduce)').matches;
const KEYS = ['V', 'B', 'L', 'C', 'W', 'T'], LOOKS = [
  ['The Bouffant', { V: 1.0, B: .95, L: 1.5, C: 2.0, W: 0, T: .45 }, 60, 72], ['The Beehive', { V: 1.75, B: .42, L: .8, C: -.95, W: 0, T: .45 }, 75, 88], ['The Bob', { V: .3, B: .4, L: .95, C: -.55, W: 0, T: .05 }, 45, 58], ['The Pageboy', { V: .3, B: .55, L: 1.5, C: -1.5, W: 0, T: .3 }, 50, 62],
  ['The Long One', { V: .45, B: .6, L: 3.1, C: .9, W: .055, T: .42 }, 70, 84], ['The Pixie', { V: .3, B: .08, L: .62, C: -.75, W: 0, T: .5 }, 35, 46], ['The Big Wave', { V: .95, B: 1.0, L: 2.5, C: 1.9, W: .07, T: .4 }, 90, 98]];
const DYES = [['Tomato', '#f7b1c8', ['#d3221c', '#ff7a2f', '#8f0f2c', '#f4481f'], '#ffd9e2', '#c87a4e', '#1f5f4a', '#3d0a1c'], ['Midnight', '#f7a80c', ['#16246b', '#2f63e0', '#0b1238', '#1d3fae'], '#ffe2a0', '#f2c39c', '#c92a1c', '#0b1238'], ['Butter', '#1c7a57', ['#ffcf33', '#f58a1f', '#fff0a8', '#ffb51f'], '#8a3412', '#8b4c2d', '#f7b1c8', '#fff4cf'], ['Conker', '#8ccfe6', ['#8a3213', '#d06a28', '#431309', '#b04a1a'], '#ffe0b8', '#f0b791', '#e23c1e', '#431309'], ['Peony', '#c92a1c', ['#ff8fb8', '#ffd0dc', '#d92e78', '#ffb0cb'], '#8c0f3f', '#5a2a1b', '#f7a80c', '#fff0ea'], ['Silver', '#46329c', ['#e9e4f7', '#a79be6', '#ffffff', '#c9c0f0'], '#46329c', '#dc9b73', '#ff7a2f', '#ffffff']];
// strips from the skull outwards: [thickness, colour index]
const STRIPS = [[1.1, 2], [.7, 0], [.9, 1], [.45, 2], [1.0, 0], [.55, 3], [2.5, 0, 1], [.6, 1], [.9, 3], [.5, 2], [1.0, 1], [.8, 0]], sum = STRIPS.reduce((a, s) => a + s[0], 0), U = [0]; STRIPS.forEach((s) => U.push(U.at(-1) + s[0] / sum));
let mode = 'look', day = 0, time = null, dye = 0, R = 180, cx = 0, cy = 0, t0 = 0, lookI = -1;
```

`U` holds the thirteen edges between the twelve strips, from 0 (skull) to 1 (outside).

Colours are blended as numbers, so the script turns every dye into a palette `PAL`, with two extra tones per dye: `dark` for strands and shadow, `pale` for light. `V` writes the CSS variables on the page, a poster or a queue panel.

```js
const V = (e, d) => { const P = PAL[d], best = [P.ink, P.bg, [255, 248, 238], [42, 6, 18]].sort((a, b) => contrast(b, P.cloth) - contrast(a, P.cloth))[0], o = { bg: css(P.bg), ink: css(P.ink), on: css(P.bg), cloth: css(P.cloth), onc: css(best), word: css(P.word) }; for (const k in o) e.style.setProperty("--" + k, o[k]); };
const HASH = (n) => { const s = sin(n * 91.7) * 43758.5; return s - Math.floor(s); }, img = (u) => { const i = new Image(); i.src = u; return i; };
const PIC = { face: [/*FACES*/], ear: [/*EARS*/], half: [/*HALF*/], open: [/*OPEN*/], smile: [/*SMILE*/] }; for (const k in PIC) PIC[k] = PIC[k].map(img);
const picsReady = Promise.all(Object.values(PIC).flat().map((i) => i.decode().catch(() => 0)));
const rgb = (h) => h.match(/\w\w/g).map((v) => parseInt(v, 16)), css = (c, a = 1) => `rgba(${c[0] | 0},${c[1] | 0},${c[2] | 0},${a})`, blend = (a, b, t) => a.map((v, i) => v + (b[i] - v) * t);
const lumi = (c) => { const [r, g, b] = c.map((v) => { v /= 255; return v < .04 ? v / 12.92 : ((v + .055) / 1.055) ** 2.4; }); return .2126 * r + .7152 * g + .0722 * b; }, contrast = (a, b) => { const x = lumi(a) + .05, y = lumi(b) + .05; return max(x, y) / min(x, y); };
const PAL = DYES.map(([, bg, h, word, , cloth, ink], i) => ({ bg: rgb(bg), h: h.map(rgb), word: rgb(word), cloth: rgb(cloth), ink: rgb(ink), dark: rgb(['#4d0618', '#050a28', '#8a3a00', '#260803', '#8c0f4f', '#5a48ac'][i]), pale: rgb(['#ffd0b0', '#a9c8ff', '#fffbe0', '#ffc48a', '#ffffff', '#ffffff'][i]) }));
const palMix = (a, b, t) => t >= 1 ? b : Object.fromEntries(Object.keys(a).map((k) => [k, k === 'h' ? a.h.map((c, i) => blend(c, b.h[i], t)) : blend(a[k], b[k], t)]));
```

In `PIC`, each of the five lists holds the six data URIs in the order of the dyes.

### 5.2 One line of hair (verbatim)

Every strip edge is the same curve at a different `u`. It starts on the hairline `HL`, goes over the crown and down to the back of the head in polar coordinates, then follows a hanging spine that bends by `C` and waves by `W`. It has 61 points, 0 to 60: 0 to 26 go over the head, the rest hang.

```js
const HL = [[.2, .42], [.42, .1], [.6, -.35], [.755, -.625]], hl = (u) => { const f = u * 3, i = min(2, f | 0), t = f - i; return [mix(HL[i][0], HL[i + 1][0], t), mix(HL[i][1], HL[i + 1][1], t)]; }, RIN = .17, A = 26, S = 34;
function line(u, p, wob) {
  const [hx, hy] = hl(u), a0 = Math.atan2(-hy, hx), h = hypot(hx, hy), pts = [], rout = (a) => 1.06 + p.V * ss(.35, 1.45, a) * ss(3.02, 1.7, a) + p.B * ss(1.2, 3, a);
  for (let i = 0; i <= A; i++) { const q = i / A, a = mix(a0, PI, q), r = mix(h, mix(RIN, rout(a), u), ss(0, .5, q)) + wob * u * sin(q * 5) * .5; pts.push([cos(a) * r, -sin(a) * r]); }
  const ro = rout(PI), w0 = (ro - RIN), uo = .5 + .5 * Math.tanh(p.C * 3), sx0 = -(RIN + uo * w0), off = (u - uo) * w0; let x = sx0, y = 0; const ds = p.L / S;
  for (let i = 1; i <= S; i++) { const t = i / S, th = p.C * t * t * (1.15 - .15 * t) + p.W * 5 * sin(t * p.L * 2.1) * ss(0, .3, t) + wob * 1.6 * t; x -= sin(th) * ds; y += cos(th) * ds; const w = off * (1 - p.T * ss(.1, 1, t)); pts.push([x - cos(th) * w, y - sin(th) * w]); }
  return pts; }
```

- `rout(a)` is the outer silhouette: `V` pushes out the crown and `B` the back.
- `uo` puts the spine on the outer edge when the hair flicks out and on the inner edge when it curls under, so the ends always fan the right way.
- `p.T` narrows the length towards the ends. `wob` is the idle breathing.

### 5.3 Locks, fine strands and loose hairs (verbatim)

The strips are not drawn as solid bands. Each is cut into locks, 52 in all. A lock has its own length, a slightly different tone, its own share of shadow at the skull and at the outer edge, and its own spring (`K` stiffness, `D` damping). `FINE` is 202 thin strands that lie inside the locks. `LOOSE` is 44 flyaways, 26 of them on the outer edge, with much softer springs.

```js
const LOCKS = [], FINE = [], LOOSE = [];
STRIPS.forEach((s, i) => { const n = Math.round(1.6 + s[0] * 3.1); for (let k = 0; k < n; k++) { const r = HASH(i * 17 + k * 5 + 1), r2 = HASH(i * 23 + k * 7 + 2), u = U[i] + (U[i + 1] - U[i]) * (k + .5) / n; LOCKS.push({ i, u, a: k / n, b: (k + 1) / n, end: r * 8, r, r2, tone: (r2 - .5) * .22, edge: ss(.82, 1, u) * .26 + ss(.16, 0, u) * .34, K: 48 + 70 * r, D: 4.5 + 4 * r2 }); } });
STRIPS.forEach((s, i) => { const n = Math.round(4 + s[0] * 14); for (let k = 0; k < n; k++) FINE.push([i, (k + HASH(i * 9 + k)) / n, HASH(i * 31 + k), HASH(i * 41 + k * 3)]); });
for (let j = 0; j < 44; j++) { const r = HASH(j * 3 + 400), r2 = HASH(j * 5 + 500); LOOSE.push({ u: j < 26 ? .9 + .1 * r : .05 + .85 * r, r, r2, from: j < 26 ? 20 + r2 * 16 | 0 : 20 + r2 * 18 | 0, lift: (j < 26 ? .02 + .075 * r2 : .03 * r2), K: 16 + 26 * r, D: 2.2 + 2.4 * r2, c: j % 4 }); }
const TORSO = new Path2D('M-1.5 4.8C-1.45 2.9 -1 2.35 -.5 2.16C-.25 2.3 .3 2.3 .56 2.18C1 2.4 1.5 2.9 1.62 4.8V16H-1.5Z'), BAND = new Path2D('M-.45 2.07C-.25 2.19 .3 2.21 .5 2.08C.56 2.14 .6 2.2 .62 2.26C.34 2.5 -.28 2.46 -.58 2.2C-.54 2.15 -.5 2.11 -.45 2.07Z');
const spring = (o, k, tgt, K, D, dt) => { o['v' + k] = (o['v' + k] || 0) + ((tgt - o[k]) * K - (o['v' + k] || 0) * D) * dt; o[k] += o['v' + k] * dt; };
```

### 5.4 The sitter (verbatim)

One class draws a whole woman: clothes, face, patches, hair, word, ear and earring. Use it as it is; the shading depends on these exact numbers and on the order.

```js
class Sitter {
  constructor(look, dye, wild = 1) { this.tgt = { ...look }; this.cur = { ...look }; this.vel = Object.fromEntries(KEYS.map((k) => [k, 0])); this.hist = []; this.dye = this.was = dye; this.fade = 1; this.t = HASH(dye + look.L) * 9; this.wild = wild; this.eye = this.smile = this.lean = 0; this.want = { eye: 0, smile: 0, lean: 0 }; this.off = LOCKS.map(() => ({ x: 0, y: 0 })); this.off2 = LOOSE.map(() => ({ x: 0, y: 0 })); this.blink = 0; }
  colour(d) { if (d === this.dye) return; this.was = this.dye; this.dye = d; this.fade = still ? 1 : 0; }
  settle() { Object.assign(this.cur, this.tgt); KEYS.forEach((k) => this.vel[k] = 0); this.hist = []; this.eye = this.want.eye; this.smile = this.want.smile; this.lean = this.want.lean; this.fade = 1; this.L = null; }
  get busy() { return this.fade < 1 || KEYS.some((k) => abs(this.vel[k]) > .006 || abs(this.tgt[k] - this.cur[k]) > .003) || abs(this.eye - this.want.eye) > .01 || abs(this.smile - this.want.smile) > .01 || abs(this.lean - this.want.lean) > .0008 || abs(this.vlean || 0) > .003 || this.off2.some((o) => abs(o.x) + abs(o.y) > .012); }
  step(dt) { this.t += dt; if (still) { this.settle(); return; } this.fade = min(1, this.fade + dt / .55);
    for (let s = 0; s < 2; s++) { for (const k of KEYS) { this.vel[k] += ((this.tgt[k] - this.cur[k]) * 130 - this.vel[k] * 9) * dt / 2; this.cur[k] += this.vel[k] * dt / 2; } spring(this, 'lean', this.want.lean, 70, 9, dt / 2); }
    this.hist.unshift({ ...this.cur }); if (this.hist.length > 9) this.hist.pop();
    if (this.want.eye > .6 && this.blink <= 0 && HASH(this.t * 7 | 0) > .985) this.blink = .16; this.blink -= dt; const e = this.blink > 0 ? 0 : this.want.eye; this.eye += (e - this.eye) * min(1, dt * 17); this.smile += (this.want.smile - this.smile) * min(1, dt * 9);
    const tip = (o, x, y, K, D, gain) => { if (o.px !== undefined) { o.x = cl(o.x - (x - o.px) * gain, -.9, .9); o.y = cl(o.y - (y - o.py) * gain, -.9, .9); } o.px = x; o.py = y; spring(o, 'x', 0, K, D, dt); spring(o, 'y', 0, K, D, dt); };
    const L = this.guides(); LOCKS.forEach((l, j) => { const f = l.i + (l.a + l.b) / 2, a = L[f | 0][60], b = L[(f | 0) + 1][60], q = f % 1; tip(this.off[j], mix(a[0], b[0], q), mix(a[1], b[1], q), l.K, l.D, .3 + .25 * l.r); }); LOOSE.forEach((l, j) => { const a = this.at(L, l.u, 60); tip(this.off2[j], a[0], a[1], l.K, l.D, .75); }); }
  guides() { const wob = still ? 0 : sin(this.t * 1.3) * .018; return this.L = U.map((u) => line(u, this.hist[min(this.hist.length - 1, (u * 7) | 0)] || this.cur, wob)); }
  at(L, u, k) { let i = 0; while (i < STRIPS.length - 1 && U[i + 1] < u) i++; const f = (u - U[i]) / (U[i + 1] - U[i]), a = L[i][k], b = L[i + 1][k]; return [mix(a[0], b[0], f), mix(a[1], b[1], f)]; }
  outline() { const L = this.L, p = new Path2D(); L[0].forEach((q, k) => k ? p.lineTo(...q) : p.moveTo(...q)); for (let i = 1; i < L.length; i++) p.lineTo(...L[i][60]); [...L.at(-1)].reverse().forEach((q) => p.lineTo(...q)); p.closePath(); return p; }
  // c is already moved to the head and scaled so that 1 = R pixels
  draw(c, { word, body = true, cape, q = 2 } = {}) {
    const L = this.L || this.guides(), P = palMix(PAL[this.was], PAL[this.dye], ss(0, 1, this.fade)), T = this.cur.T;
    if (body) this.clothes(c, P, cape, 0);
    c.save(); c.translate(.05, 1.6); c.rotate(this.lean); c.translate(-.05, -1.6);
    const pic = (n, x, y, w, h, a) => { if (a < .01) return; if (this.fade < 1) { c.globalAlpha = a; c.drawImage(PIC[n][this.was], x, y, w, h); } c.globalAlpha = a * (this.fade < 1 ? this.fade : 1); c.drawImage(PIC[n][this.dye], x, y, w, h); c.globalAlpha = 1; };
    pic('face', -.8, -.85, 2.1, 3.05, 1); pic('half', .45, -.27, .53, .68, ss(.02, .3, this.eye)); pic('open', .45, -.27, .53, .68, ss(.5, .85, this.eye)); pic('smile', .58, .38, .5, .6, this.smile);
    if (body) { c.restore(); this.clothes(c, P, cape, 1); c.save(); c.translate(.05, 1.6); c.rotate(this.lean); c.translate(-.05, -1.6); }
    c.lineCap = c.lineJoin = 'round';
    // the shadow the hair throws on her neck and temple
    c.save(); c.globalAlpha = .055; c.strokeStyle = css(P.dark); for (const w of [.24, .21, .18, .15, .12, .09, .06, .03]) { c.lineWidth = w; c.beginPath(); L[0].slice(2, 52).forEach((p, k) => c[k ? 'lineTo' : 'moveTo'](p[0] + .035, p[1] + .02)); c.globalCompositeOperation = 'source-atop'; c.stroke(); } c.restore();
    const tail = mix(.16, .62, cl(T / .45)), w2 = (k) => { const t = max(0, (k - 14) / 46); return t * t; };
    const strand = (i, f, off, a, b, sp = 0) => { const A = L[i], B = L[i + 1], X = (k) => { const m = w2(k); return mix(A[k][0], B[k][0], f) + off.x * m + sp * m; }, Y = (k) => mix(A[k][1], B[k][1], f) + off.y * w2(k); c.moveTo(X(a), Y(a)); let k = a + 1; for (; k < min(b, 25); k++) c.quadraticCurveTo(X(k), Y(k), (X(k) + X(k + 1)) / 2, (Y(k) + Y(k + 1)) / 2); for (; k < b; k += 2) c.lineTo(X(k), Y(k)); c.lineTo(X(b), Y(b)); };
    // locks, from the skull outwards, each drawn to a point
    LOCKS.forEach((l, j) => { const A = L[l.i], B = L[l.i + 1], o = this.off[j], n = 60 - (l.end * cl(T * 2.4, .25, 1) | 0), k0 = 26 + (n - 26) * (1 - tail), m = (l.a + l.b) / 2, h = (l.b - l.a) / 2, e1 = [], e2 = []; for (let k = 0; k <= n; k++) { const z = cl((k - k0) / (n - k0)), hw = h * 1.12 * (1 - z ** 1.7), q2 = w2(k), sx = o.x * q2 + (l.r2 - .5) * .09 * q2 * z, sy = o.y * q2; const p = (f) => [mix(A[k][0], B[k][0], f) + sx, mix(A[k][1], B[k][1], f) + sy]; e1.push(p(m - hw)); e2.push(p(m + hw)); }
      c.beginPath(); const go = (p, first) => { c[first ? 'moveTo' : 'lineTo'](...p[0]); for (let k = 1; k < p.length - 1; k++) c.quadraticCurveTo(p[k][0], p[k][1], (p[k][0] + p[k + 1][0]) / 2, (p[k][1] + p[k + 1][1]) / 2); c.lineTo(...p.at(-1)); }; go(e1, true); go(e2.reverse()); c.closePath();
      let col = P.h[STRIPS[l.i][1]]; col = blend(col, l.tone > 0 ? P.pale : P.dark, abs(l.tone)); if (l.edge) col = blend(col, P.dark, l.edge); c.fillStyle = c.strokeStyle = css(col); c.fill(); c.lineWidth = .005; c.stroke(); });
    const near = (i, f) => { let best = 0; for (let j = 0; j < LOCKS.length; j++) if (LOCKS[j].i === i && f >= LOCKS[j].a) best = j; return best; }; if (!FINE.o) { FINE.o = 1; FINE.forEach((f) => f.push(near(f[0], f[1]))); }
    const batch = (style, w, fn) => { c.strokeStyle = style; c.lineWidth = w; c.beginPath(); fn(); c.stroke(); };
    const inLock = (f, j) => { const l = LOCKS[j]; return [(f - (l.a + l.b) / 2), (l.a + l.b) / 2]; };
    // strands stay inside their lock: they stop where the lock begins to thin
    const stop = (j, r) => { const l = LOCKS[j], n = 60 - (l.end * cl(T * 2.4, .25, 1) | 0), k0 = 26 + (n - 26) * (1 - tail); return min(n - 1, k0 + (n - k0) * (.2 + .4 * r) | 0); };
    const dens = q > 1 ? 1 : q > 0 ? .62 : .4;
    batch(css(P.dark, .3), .009, () => LOCKS.forEach((l, j) => l.a > 0 && strand(l.i, l.a, this.off[j], 1, stop(j, .4))));
    batch(css(P.dark, .26), .0055, () => FINE.forEach(([i, f, r, r2, j]) => r < .5 * dens && strand(i, f, this.off[j], r2 * 9 | 0, stop(j, r2))));
    batch(css(P.pale, .22), .005, () => FINE.forEach(([i, f, r, r2, j]) => r > 1 - .42 * dens && strand(i, f, this.off[j], 2 + r2 * 16 | 0, stop(j, r))));
    for (const h of [0, 1, 3]) batch(css(P.h[h], .38), .006, () => FINE.forEach(([i, f, r, r2, j]) => (r2 * 97 | 0) % 7 === h && r < dens && strand(i, f, this.off[j], r * 6 | 0, stop(j, r2))));
    // light: one band over the crown and a softer one where the length bends; shade at the parting and behind the ear
    const glow = (style, w, mid, spread, half, pick) => { for (const s of q > 1 ? [1, .66, .34] : [.9, .45]) batch(style, w, () => FINE.forEach(([i, f, r, r2, j]) => { if (!pick(r, U[i])) return; const m = mid + (r2 - .5) * spread, a = max(0, m - half * s * (.6 + r * .7) | 0), b = min(stop(j, .5), m + half * s * (.6 + r * .7) | 0); if (b > a + 1) strand(i, f, this.off[j], a, b); })); };
    glow(css(P.dark, .13), .02, 1.5, 2, 5, (r) => r < .7); glow(css(P.dark, .075), .014, 27, 13, 6, (r) => r < .7);
    glow(css(P.pale, .17), .0125, 12.5, 3, 5.2, (r) => r > .36); glow(css(P.pale, .1), .012, 41, 5, 5.5, (r) => r > .55);
    if (word) this.word(c, L, P, word);
    // loose hairs swing later and further than the rest
    for (let h = 0; h < 4; h++) batch(css(h === 3 ? P.dark : P.h[h], .85), .0062, () => LOOSE.forEach((l, j) => { if (l.c !== h) return; const o = this.off2[j], pts = []; for (let k = l.from; k <= 60; k += 2) { const p = this.at(L, l.u, k), z = (k - l.from) / (60 - l.from), up = l.lift * sin(z * PI * .8) * this.wild, p2 = this.at(L, l.u, max(0, k - 2)), dx = p[0] - p2[0], dy = p[1] - p2[1], d = hypot(dx, dy) || 1, m = w2(k), curl = (l.r - .5) * .16 * z * z * this.wild; pts.push([p[0] + dy / d * (up + curl) + o.x * m, p[1] - dx / d * (up + curl) + o.y * m]); } c.moveTo(...pts[0]); for (let k = 1; k < pts.length - 1; k++) c.quadraticCurveTo(pts[k][0], pts[k][1], (pts[k][0] + pts[k + 1][0]) / 2, (pts[k][1] + pts[k + 1][1]) / 2); }));
    // the hairline
    for (let h = 0; h < 5; h++) { c.strokeStyle = css(P.h[[2, 0, 2, 3, 0][h]], .8); for (let i = h; i < 120; i += 5) { const r = HASH(i + 3), r2 = HASH(i + 77), [x, y] = hl(.02 + .97 * i / 119), an = Math.atan2(-y, x), tx = -sin(an), ty = -cos(an), l = .09 + .11 * r, o = .004 + .02 * r2 * r2; c.lineWidth = .0035 + .005 * HASH(i); c.beginPath(); c.moveTo(x + o, y + o * .5); c.quadraticCurveTo(x + o + tx * l * .5 + .004, y + o * .5 + ty * l * .5, x + o + tx * l - .035 * r, y + o * .5 + ty * l + .01); c.stroke(); } }
    // ear and earring
    pic('ear', -.3, -.25, .5, .75, 1); c.translate(-.01, .37);
    c.rotate(cl(this.vel.B * -9 + this.vel.C * 5 + sin(this.t * 1.7) * 2 - this.lean * 57, -38, 38) * PI / 180); const ball = (y, r) => { const G = c.createRadialGradient(-.2 * r, y - .4 * r, 0, -.2 * r, y - .4 * r, 1.5 * r); c.fillStyle = css(P.cloth); c.beginPath(); c.arc(0, y, r, 0, 7); c.fill(); G.addColorStop(0, 'rgba(255,255,255,.35)'); G.addColorStop(.45, 'rgba(255,255,255,0)'); G.addColorStop(1, 'rgba(0,0,0,.42)'); c.fillStyle = G; c.fill(); }; ball(.02, .05); ball(.27, .2); c.fillStyle = 'rgba(255,255,255,.55)'; c.beginPath(); c.ellipse(-.02, .165, .085, .04, 0, 0, 7); c.fill();
    c.restore(); }
  clothes(c, P, cape, part) { c.save(); c.translate(0, -.42);
    if (!part) { let shape = TORSO; if (cape) { const [x0, x1, y] = cape; shape = new Path2D(`M-.5 2.16C-.25 2.3 .3 2.3 .56 2.18C${mix(.56, x1, .35)} 2.42 ${mix(.56, x1, .75)} 2.5 ${x1} ${y}V12H${x0}V${y}C${mix(-.5, x0, .75)} 2.5 ${mix(-.5, x0, .35)} 2.4 -.5 2.16Z`); }
      c.fillStyle = css(P.cloth); c.fill(shape); c.save(); c.clip(shape); let G = c.createLinearGradient(-1.6, 0, .1, 0); G.addColorStop(0, 'rgba(0,0,0,.3)'); G.addColorStop(1, 'rgba(0,0,0,0)'); if (!cape) { c.fillStyle = G; c.fillRect(-3, 1.9, 3.1, 8); G = c.createLinearGradient(1.7, 0, .7, 0); G.addColorStop(0, 'rgba(0,0,0,.2)'); G.addColorStop(1, 'rgba(0,0,0,0)'); c.fillStyle = G; c.fillRect(.7, 1.9, 2, 8); }
      c.lineCap = 'round'; const folds = cape ? [[-.5, 2.2, -1.75, 3.3, -2.3, 9], [-.25, 2.25, -.95, 3.6, -1.15, 9], [.06, 2.3, .02, 4, -.05, 9], [.35, 2.25, .95, 3.6, 1.15, 9], [.5, 2.15, 1.7, 3.2, 2.3, 9]] : [[-1.0, 2.7, -.74, 3.7, -.8, 14], [1.02, 2.6, 1.14, 3.7, 1.06, 14]];
      for (const [i, w] of [.3, .25, .2, .15, .1, .05].entries()) { c.lineWidth = w; c.strokeStyle = `rgba(0,0,0,${cape ? .017 : .022})`; for (const f of folds) { c.beginPath(); c.moveTo(f[0], f[1]); c.quadraticCurveTo(f[2], f[3], f[4], f[5]); c.stroke(); } if (cape) { c.strokeStyle = 'rgba(255,255,255,.011)'; for (const f of folds) { c.beginPath(); c.moveTo(f[0] + .12, f[1] + .04); c.quadraticCurveTo(f[2] + .2, f[3], f[4] + .24, f[5]); c.stroke(); } } } c.restore(); }
    else { c.fillStyle = css(P.cloth); c.fill(BAND); c.strokeStyle = 'rgba(0,0,0,.22)'; c.lineCap = 'round'; c.lineWidth = .022; c.stroke(new Path2D('M-.58 2.2C-.28 2.46 .34 2.5 .62 2.26')); c.lineWidth = .02; c.stroke(new Path2D('M-.38 2.1C-.2 2.185 .25 2.2 .43 2.115')); }
    c.restore(); }
  word(c, L, P, text) { const k = STRIPS.findIndex((s) => s[2]), a = L[k], b = L[k + 1], p = a.map((q, i) => [mix(q[0], b[i][0], .26), mix(q[1], b[i][1], .26)]).slice(8, 38).reverse(), at = [0]; for (let i = 1; i < p.length; i++) at.push(at[i - 1] + hypot(p[i][0] - p[i - 1][0], p[i][1] - p[i - 1][1])); let th = 9; for (let i = 12; i < 30; i++) th = min(th, hypot(a[i][0] - b[i][0], a[i][1] - b[i][1])); const len = at.at(-1); c.font = "100px Caprasimo, 'Cooper Black', serif"; const full = c.measureText(text).width / 100, fs = min(th * 1.02, len / (full * 1.12)); let x = len * .51 - full * fs / 2; c.fillStyle = css(P.word); c.textAlign = 'center';
    for (let n = 0; n < text.length; n++) { const w = (c.measureText(text.slice(0, n + 1)).width - c.measureText(text.slice(0, n)).width) / 100 * fs, m = cl(x + w / 2, 0, len - .001); let i = 1; while (at[i] < m) i++; const f = (m - at[i - 1]) / (at[i] - at[i - 1]), dx = p[i][0] - p[i - 1][0], dy = p[i][1] - p[i - 1][1]; c.save(); c.translate(mix(p[i - 1][0], p[i][0], f), mix(p[i - 1][1], p[i][1], f)); c.rotate(Math.atan2(dy, dx)); c.scale(fs / 100, fs / 100); c.fillText(text[n], 0, 0); c.restore(); x += w; } c.textAlign = 'left'; }
}
```

What it does, in drawing order:

1. **Clothes**, then the face. Head, hair and earring tilt together by `lean` round the base of the neck (.05, 1.6); the clothes do not. The collar band is drawn after the face, over the neck.
2. **Face patches.** The base face has closed eyes. `half` fades in between eye .02 and .3, `open` between .5 and .85, both by smoothstep, and `smile` fades in directly with its value. They are laid over each other, so a blink or a smile is a quick crossfade of small soft-edged pictures.
3. **Hair shadow** on the temple and neck: eight wide strokes of the dark tone at 5.5% (`.24` down to `.03` wide), drawn `source-atop` so it only lands on her.
4. **Locks**, from the skull outwards. Each is a filled outline that keeps its width and then narrows to a point with `1 - z ** 1.7`. `tail` sets how much of the length thins out, from .16 at taper 0 (the Bob, at .05, is nearly blunt) to .62 at taper .45 and above. Colour: the strip's colour, moved up to 11% towards pale or dark, then towards dark by `edge`.
5. **Strands**, batched into single paths by colour: the gaps between locks, dark hairs, pale hairs, and hairs in the other hair colours, so the stripes mix a little. They stop where their lock starts to thin.
6. **Light and shade**, also made of strands: a dark band at the parting (point 1.5) and a softer one behind the ear (27), a pale band over the crown (12.5) and a softer one low on the length (41). Each is drawn in passes of decreasing length, so it fades at both ends.
7. **The word** (stage only). "Bouffant" is set letter by letter along a line 26% of the way into the marked strip, over the crown from back to front, centred at 51% of the line. The size follows the narrowest part of the strip and the length of the line, so the name always fits.
8. **Loose hairs**, drawn slightly off the surface with a small curl.
9. **The hairline**: 120 short fine hairs that cover the join between the painted skin and the hair. They do not move.
10. **Ear and earring.** The earring swings with the speed of the hair, stays upright when she leans, and is limited to 38° either way.

**Lag.** The last nine shapes are kept in `hist`, and outer strips use older ones, so a pull travels outwards through the hair. On top of that, every lock and loose hair is thrown back by the movement of its own tip and springs home at its own speed. `w2(k)` lets that offset grow from nothing at point 14 to full at the tip, so roots never move.

**Dye changes** crossfade over .55 s (`fade`): the palette is blended, and both sitters' pictures are drawn during the change.

### 5.5 The stage (verbatim)

```js
let fx = 2, dpr = 1, acc = 0; const me = new Sitter(still ? LOOKS[0][1] : LOOKS[5][1], 0), tgt = me.tgt, vel = me.vel, art = $('art'), ink = art.getContext('2d'); Object.assign(tgt, LOOKS[0][1]); me.guides();
function draw() { ink.setTransform(1, 0, 0, 1, 0, 0); ink.clearRect(0, 0, art.width, art.height); ink.setTransform(dpr * R, 0, 0, dpr * R, dpr * cx, dpr * cy); const pt = port ? [(-20 - cx) / R, (W0 + 20 - cx) / R, max(2.55, min(3.5, (H0 - $('side').offsetHeight - 42 - cy) / R + .3))] : null; me.draw(ink, { word: 'Bouffant', cape: pt, q: fx }); }
function paint() { V(document.documentElement, dye); me.colour(dye); [...$('dye').children].forEach((b, i) => b.setAttribute('aria-pressed', i === dye)); }
DYES.forEach((d, i) => { const b = document.createElement('button'); b.setAttribute('aria-label', d[0]); b.style.background = `linear-gradient(90deg, ${d[2][2]} 0 25%, ${d[2][0]} 0 55%, ${d[2][1]} 0 80%, ${d[2][3]} 0)`; b.onclick = () => { dye = i; paint(); mood(.95, 1, 1300); if (!still) { vel.B += 2.5; vel.V += 1.5; } }; $('dye').append(b); });
function name() { let b = 0, bd = 1e9; LOOKS.forEach((l, i) => { const p = l[1], d = ((tgt.V - p.V) / .8) ** 2 + ((tgt.B - p.B) / .6) ** 2 + ((tgt.L - p.L) / 1) ** 2 + ((tgt.C - p.C) / 1.2) ** 2; if (d < bd) { bd = d; b = i; } }); if (b !== lookI) { lookI = b; $('name').textContent = LOOKS[b][0]; $('cost').innerHTML = `<span>Cut and colour, </span>${LOOKS[b][2]} minutes, €${LOOKS[b][3]}`; } }
let port, W0, H0, view = null; const BILL = () => $('bill').offsetHeight;
function want() { const cur = me.cur, booked = mode === 'booked', H = booked ? H0 - BILL() : port ? H0 - $('side').offsetHeight - 42 : H0, z = cl(1.3 - .2 * cur.V - .05 * cur.L - .2 * max(0, cur.B - .95), .84, 1.3), r = (port ? min(W0 * .235, H * .17) : min(H * .235, W0 * .14)) * z; return { r, x: port ? W0 * .56 : booked ? W0 * .54 : min(W0 * .575, W0 - 344 - 1.25 * r), y: port ? cl((1.1 + cur.V) * r + 60, H * .38, H * .64) : cl((1.1 + cur.V) * r + 50, H * .43, H * .6) }; }
function frameUp(q = 1) { const t = want(); if (!view) view = t; for (const k in t) view[k] = mix(view[k], t[k], q); R = view.r; cx = view.x; cy = view.y; }
function size() { W0 = $('stage').clientWidth; H0 = $('stage').clientHeight; port = W0 < 600 || W0 <= H0; dpr = min(devicePixelRatio || 1, fx > 1 ? 2 : fx ? 1.6 : 1.25); art.width = W0 * dpr; art.height = H0 * dpr; panel(); frameUp(); draw(); }
const panel = () => 0;
```

- `want()` returns the scale and the position of the ear. Taller, longer and wider hair makes the whole drawing smaller so that it fits, and she moves with it. `port` is the tall layout (section 11). `mode` is `look`, `when` or `booked`.
- She starts as The Pixie with The Bouffant as her target, so the hair grows into place as the page opens. That is the entrance animation.
- `panel` does nothing; you may leave it and its calls out.

### 5.6 The frame loop (verbatim)

```js
const gov = governor([0, 1, 2], 2, (l) => { fx = l; size(); }); let calmN = 0, odd = 0; // 2: everything; 1: fewer strands, softer canvas; 0: also rests completely when nobody is pulling
function frame(now) { requestAnimationFrame(frame); const raw = now - t0, dt = min(.05, raw / 1000 || 0); t0 = now; drew = 0; glideOn(dt); extras.forEach((x) => x.tick(dt)); if (!g && (scrollY > innerHeight * .9 || (moving() && scrollY > 2))) return; odd ^= 1; acc += dt;
  const busy = g || me.busy || (view && Object.entries(want()).some(([k, v]) => abs(v - view[k]) > .3)); calmN = busy ? 0 : calmN + 1; if (calmN > 12 && (still || !fx || odd)) return; // at rest: half rate, or not at all
  if (busy) gov.tick(raw); const d = min(.05, acc); acc = 0; me.step(d); frameUp(still ? 1 : 1 - Math.exp(-d * 9)); draw(); }
const wear = (i, d) => { Object.assign(tgt, LOOKS[i][1]); if (d != null) { dye = d; paint(); } name(); mood(.95, 1, 1500); };
```

`extras`, `drew` and `Print` are in section 7; `moving` and `glideOn` in section 9; `governor` in section 12. The start-up line is:

```js
paint(); name(); size(); addEventListener('resize', size); Promise.all([picsReady, document.fonts.load('40px Caprasimo').catch(() => 0)]).then(() => { size(); extras.forEach((x) => x.fresh()); document.body.classList.add('ready'); requestAnimationFrame(frame); if (!still) setTimeout(() => { if (!g && mode === 'look') mood(.95, 0, 900); }, 1500); window.READY = 1; }); window.set = wear; if (/[?&]debug/.test(location.search)) window.dbg = { me, extras, get fx() { return fx; } };
```

So nothing starts until the pictures are decoded and Caprasimo has loaded. (`READY`, `set` and `dbg` are only for testing.)

## 6. The painted sitter

The pictures cannot travel with this prompt, but they are drawn entirely in code, so make them once and embed them. The generator is an SVG with a detailed profile outline, blurred shapes for shadow and light, a brow and lashes drawn hair by hair, an eye with a ringed iris, glossy lips and film grain. Do not redraw it by eye; use this file.

### 6.1 The generator, `model.html` (verbatim)

Query: `d` = sitter 0 to 5, `px` = pixels per unit, `part` = `face` or `ear`, `e` = how open the eye is (0 closed, 1 fully open), `s` = smile (0 or 1). The first array gives each sitter's skin, eye shadow, lip and brow colours, in the same order as the dyes; `iris` gives the eye colours. `e` moves the lid line, turns the lashes from down to up, and lifts the lid colour, crease and brow a little. `s` lifts the corner of the mouth, adds a crease beside it and lights the cheek.

```html
<!doctype html><meta charset="utf-8"><style>body{margin:0;background:transparent}svg{display:block}</style><body><script>
// paints one sitter's head and neck; bake.mjs photographs it to a transparent picture
const Q = new URLSearchParams(location.search), D = +(Q.get('d') || 0), PX = +(Q.get('px') || 480), EO = +(Q.get('e') || 0), SM = +(Q.get('s') || 0); // EO: how open the eye is, SM: smile
const S = [['#c98058', '#1f6b55', '#b3202a', '#3a1a12'], ['#efc2a0', '#c8402c', '#c01f2b', '#2b1a18'], ['#8d5234', '#e58fae', '#a81f33', '#170b08'], ['#eab491', '#d9552f', '#bd2a24', '#3a1c10'], ['#63351f', '#e9a11f', '#d2557f', '#0f0604'], ['#d9a07b', '#ee7a3a', '#b82a2e', '#2a1a1a']][D], [skin, shade, lip, hair] = S;
const hex = (h) => [1, 3, 5].map((i) => parseInt(h.slice(i, i + 2), 16)), rgb = (a) => `rgb(${a.map((v) => Math.max(0, Math.min(255, v)) | 0)})`, mx = (a, b, t) => rgb(hex(a).map((v, i) => v + ((typeof b === 'string' ? hex(b) : b)[i] - v) * t)), lum = hex(skin).reduce((a, b) => a + b) / 765;
const dk = rgb(hex(skin).map((v, i) => v * [.72, .53, .46][i])), dk2 = rgb(hex(skin).map((v, i) => v * [.5, .31, .27][i])), lt = mx(skin, '#ffe9d2', lum > .55 ? .5 : .3), hi = mx(skin, '#fff4e6', lum > .55 ? .8 : .55), red = mx(skin, '#d8402f', .5);
const SK = 'M-.46 -.55 L.6 -.7 C.76 -.62 .885 -.44 .922 -.24 C.936 -.16 .934 -.08 .922 -.02 C.908 .04 .892 .07 .893 .115 C.898 .19 .96 .28 1.02 .365 C1.062 .425 1.118 .465 1.132 .505 C1.142 .548 1.108 .578 1.062 .584 C1.03 .588 .992 .592 .978 .615 C.97 .64 .985 .668 1.004 .69 C1.034 .71 1.062 .735 1.062 .762 C1.062 .785 1.03 .79 1.008 .802 C1.032 .812 1.056 .83 1.052 .86 C1.046 .898 .998 .912 .972 .942 C.952 .97 .968 1.0 .982 1.04 C.998 1.09 .996 1.15 .964 1.2 C.93 1.25 .87 1.274 .8 1.27 C.7 1.262 .58 1.235 .47 1.235 C.41 1.25 .385 1.32 .375 1.42 C.36 1.6 .375 1.85 .5 2.18 L-.46 2.18 C-.32 1.75 -.3 1.35 -.4 .95 C-.5 .7 -.7 .2 -.46 -.55 Z';
const B = (b, inner, o = 1, m = '') => `<g filter="url(#b${b})" opacity="${o}" ${m ? `style="mix-blend-mode:${m}"` : ''}>${inner}</g>`, P = (d, f, x = '') => `<path d="${d}" fill="${f}" ${x}/>`, L = (d, s, w, x = '') => `<path d="${d}" fill="none" stroke="${s}" stroke-width="${w}" stroke-linecap="round" stroke-linejoin="round" ${x}/>`, El = (x, y, a, b, f, r = 0, o = 1) => `<ellipse cx="${x}" cy="${y}" rx="${a}" ry="${b}" fill="${f}" opacity="${o}" transform="rotate(${r} ${x} ${y})"/>`;
let sd = 7; const rnd = () => (sd = (sd * 16807) % 2147483647) / 2147483647, bz = (p, t) => { const u = 1 - t; return [0, 1].map((k) => u * u * u * p[0][k] + 3 * u * u * t * p[1][k] + 3 * u * t * t * p[2][k] + t * t * t * p[3][k]); };
// brow: hair by hair, thick at the nose end, thin at the tail
let brow = ''; for (let i = 0; i < 210; i++) { const t = rnd(), c = bz([[.868, -.085], [.78, -.15], [.67, -.18], [.515, -.07]], t), th = .03 * (1 - t * .8) * (t < .08 ? t / .08 * .6 + .4 : 1), y = c[1] + (rnd() - .5) * 2 * th, l = .05 + .03 * rnd(), an = Math.PI + (t < .2 ? .62 - t * 1.6 : .36 - t * .8) + (rnd() - .5) * .25; brow += L(`M${c[0]} ${y}q${Math.cos(an) * l * .6} ${-Math.sin(an) * l * -.6 - .004} ${Math.cos(an) * l} ${Math.sin(an) * l}`, hair, .0035 + .0035 * rnd(), `opacity="${.3 + .4 * rnd()}"`); }
// lashes sweep out of the closed lid
const m2 = (a, b, t) => a.map((p, i) => p.map((v, k) => +(v + (b[i][k] - v) * t).toFixed(4)));
let lash = ''; const LID0 = [[.6, .197], [.67, .252], [.77, .262], [.832, .206]], LID = m2(LID0, [[.6, .19], [.655, .1], [.76, .05], [.853, .092]], EO), LOW = m2(LID0, [[.6, .19], [.67, .243 - .012 * SM], [.76, .262 - .02 * SM], [.828, .236 - .012 * SM]], Math.min(1, EO * 2)), Cv = (c) => `C${c[1]} ${c[2]} ${c[3]}`.replaceAll(',', ' '); for (let i = 0; i < 34; i++) { const t = (i + rnd() * .5) / 34, [x, y] = bz(LID, t), l = (.05 + .075 * Math.sin(.5 + t * 2.1)) * (1 - EO * .12) * (.85 + .3 * rnd()), an = 2.0 - 1.62 * t - EO * (3.9 - 2.65 * t) + (rnd() - .5) * .16, dx = Math.cos(an) * l, dy = Math.sin(an) * l; lash += `<path d="M${x - .003} ${y}Q${x + dx * (EO ? .62 : .35)} ${y + dy * (EO ? .3 : .95) + .012 * (1 - EO)} ${x + dx} ${y + dy * (EO ? 1 : .72)}Q${x + dx * (EO ? .55 : .35)} ${y + dy * (EO ? .3 : .95) + .004} ${x + .004} ${y + .006 * EO}Z" fill="#120807"/>`; }
let pores = ''; for (let i = 0; i < 90; i++) { const t = rnd(), x = .42 + .5 * rnd(), y = .3 + .25 * rnd() + (rnd() < .2 ? .2 : 0); pores += El(x.toFixed(3), y.toFixed(3), .0025 + .003 * rnd(), .0025 + .002 * rnd(), dk2, 0, .12 + .2 * rnd()); }
const EAR = 'M.1 .09 C.135 -.04 .08 -.16 -.05 -.165 C-.19 -.165 -.245 -.04 -.215 .09 C-.195 .18 -.13 .23 -.105 .3 C-.085 .385 -.04 .42 .01 .405 C.06 .388 .062 .33 .07 .27 C.078 .2 .085 .15 .1 .09 Z';
const CX = .808 - .034 * SM, CY = .806 - .042 * SM;
const lips = `<g>${P(`M${CX} ${CY} C.86 ${.772 - .004 * SM} .93 .712 .99 .69 C1.03 .705 1.066 .735 1.064 .762 C1.062 .785 1.03 .79 1.004 .803 C.94 ${.8 + .008 * SM} .87 ${.8 + .008 * SM} ${CX} ${CY} Z`, mx(lip, '#000000', .16))}${P(`M${CX} ${CY} C.87 ${.803 + .008 * SM} .94 ${.803 + .006 * SM} 1.004 .803 C1.034 .812 1.058 .83 1.054 .86 C1.048 .9 .998 .913 .968 .925 C.91 .925 ${.85 - .012 * SM} ${.86 - .004 * SM} ${CX} ${CY} Z`, lip)}<g clip-path="url(#cs)">${B(1, El(.99, .862, .035, .012, '#fff', -14, .6) + El(1.022, .738, .02, .009, '#fff', 40, .5))}${B(1, L('M.86 .85 C.9 .9 .95 .915 .99 .905', mx(lip, '#000', .5) || '#400', .02), .5)}</g>${B(0, [...Array(13)].map((_, i) => L(`M${.86 + i * .0145} ${.815}q${.004} .03 ${.004 + i * .0008} ${.05 + .035 * Math.sin(i / 4)}`, mx(lip, '#000000', .5), .003)).join(''), .35)}${L(`M${CX + .012} ${CY + .001} C.86 ${.798 + .014 * SM} .93 ${.806 + .006 * SM} 1.004 .803`, mx(lip, '#120204', .75), .0095)}${B(1, El(CX - .018, CY + .002, .022, .016 + .004 * SM, dk2, SM ? -30 : 0, .55 + .25 * SM))}${SM ? B(1, '<rect x=".5" y=".45" width=".55" height=".55" fill="none"/>' + L('M.735 .7 C.712 .74 .71 .79 .728 .83', dk2, .012), .6, 'multiply') + B(2, '<rect x=".5" y=".45" width=".55" height=".55" fill="none"/>' + L('M.7 .7 C.68 .75 .68 .8 .7 .84', hi, .026), .5) + B(2, '<rect x=".5" y=".45" width=".55" height=".55" fill="none"/>' + L('M.86 .6 C.79 .64 .752 .7 .742 .76', dk2, .018), .55, 'multiply') + B(3, El(.66, .455, .12, .06, hi, -24, 1), lum > .5 ? .45 : .2) : ''}</g>`;
const eyeD = `M${LID[0]}${Cv(LID)}C.862 ${.15} .856 .2 ${LOW[3]}C${LOW[2]} ${LOW[1]} ${LOW[0]}Z`.replaceAll(',', ' '), iris = ['#7a4a1e', '#3f7d6b', '#5a3216', '#4f7fa3', '#3a1f10', '#5b6f8f'][D];
const eye = `<clipPath id="ey"><path d="${eyeD}"/></clipPath><g clip-path="url(#ey)">${P(eyeD, '#f3e9e2')}${B(2, P('M.58 .1H.7V.3H.58Z', '#b9806c'), .55, 'multiply')}${El(.822, .152, .036, .074, mx(iris, '#000000', .55))}${El(.824, .152, .031, .067, iris)}${B(1, El(.828, .178, .018, .03, mx(iris, '#ffffff', .45)), .8)}${[...Array(14)].map((_, i) => { const a = i / 14 * 6.28; return L(`M${.829 + Math.cos(a) * .012} ${.152 + Math.sin(a) * .028}L${.825 + Math.cos(a) * .027} ${.152 + Math.sin(a) * .06}`, mx(iris, '#000000', .4), .0022, 'opacity=".6"'); }).join('')}${El(.832, .152, .013, .032, '#0a0505')}${B(2, L(`M.59 .18 L.6 ${LID[0][1]}${Cv(LID)}`, '#1a0a08', .06), .6, 'multiply')}${El(.817, .122, .0085, .014, '#fff')}${El(.838, .182, .004, .007, '#fff', 0, .7)}</g>${B(0, L(`M${LOW[0]}${Cv(LOW)}`.replaceAll(',', ' '), dk2, .007), .9)}${[...Array(9)].map((_, i) => { const t = .3 + i * .075, [x, y] = bz(LOW, t); return L(`M${x.toFixed(3)} ${y.toFixed(3)}q.004 .012 ${(.006 + t * .012).toFixed(3)} ${(.02 + .006 * (i % 3)).toFixed(3)}`, '#1a0c0a', .0032, 'opacity=".75"'); }).join('')}${B(1, L('M.622 .285 C.68 .325 .76 .33 .825 .29', dk2, .012), .25 + .1 * SM, 'multiply')}`;
const face = `
<g clip-path="url(#cs)">${P('M-1 -1H1.4V2.4H-1Z', 'url(#base)')}
${B(5, P('M-.6 -.6 L.42 -.7 C.5 -.4 .5 -.2 .42 .1 C.3 .5 .1 .8 .05 1 L-.6 1.4 Z', dk), .5, 'multiply')}
${B(4, P('M.12 .62 C.3 .66 .5 .7 .66 .82 C.6 .98 .4 1.05 .16 .98 Z', dk), .42, 'multiply')}
${B(3, P('M-.5 .75 C-.1 .86 .1 1.0 .3 1.12 C.5 1.23 .72 1.27 .88 1.275 L.9 1.4 C.6 1.5 .52 1.7 .5 2.2 L-.5 2.3 Z', dk2), .5, 'multiply')}
${B(2, P('M.0 .72 C.12 .98 .34 1.13 .56 1.2 C.7 1.245 .8 1.262 .86 1.27 L.8 1.33 C.55 1.31 .38 1.3 .2 1.2 C.05 1.1 -.04 .95 0 .72 Z', dk2), .5, 'multiply')}
${B(4, P('M-.2 .95 C.0 1.4 .18 1.8 .32 2.2 L.2 2.2 C.02 1.8 -.14 1.4 -.26 1.05 Z', lt), .5)}
${B(3, L('M.36 1.5 C.32 1.75 .38 2 .46 2.2', lt, .07), .4)}
${B(3, P('M.6 -.06 C.7 -.1 .82 -.07 .9 .0 C.88 .06 .88 .1 .87 .16 C.8 .06 .68 .04 .57 .13 Z', dk), .55, 'multiply')}
${B(3, P('M.86 .1 C.88 .2 .93 .32 .965 .4 C.92 .46 .9 .52 .9 .6 C.84 .5 .8 .32 .86 .1 Z', dk), .5, 'multiply')}
${B(3, El(.6, .47, .19, .11, red, -24, 1), lum > .5 ? .6 : .5)}
${B(3, El(.63, .345, .15, .055, hi, -22, 1), .62)}
${B(4, El(.76, -.42, .1, .2, hi, 12, 1), .5)}
${B(2, L('M.905 .12 C.93 .22 .99 .31 1.04 .385 C1.075 .43 1.1 .455 1.108 .49', hi, .03), .75)}${B(1, El(1.098, .497, .016, .02, '#fff', -30, 1), .6)}
${B(2, El(.93, 1.09, .045, .06, hi, 10, 1), .6)}
${B(2, P('M.88 .93 C.92 .955 .95 .955 .975 .94 L.96 1 C.92 1.0 .88 .97 .88 .93 Z', dk2), .5, 'multiply')}
${B(1, P('M.94 .595 C.98 .6 1.03 .592 1.08 .582 L1.0 .635 L.965 .64 Z', dk2), .5, 'multiply')}
${B(2, L('M.9 .6 C.86 .66 .83 .72 .8 .77', dk, .03), .45, 'multiply')}
${B(1, L('M.985 .625 C.975 .65 .985 .67 1 .69', hi, .012), .6)}
${B(1, L('M.925 .45 C.9 .5 .898 .56 .93 .59 C.955 .605 .98 .597 .99 .585', dk2, .017), .7, 'multiply')}
${B(2, El(.965, .505, .035, .04, lt, 0, 1), .55)}
<path d="M.985 .575 C1.005 .55 1.05 .55 1.075 .572 C1.05 .588 1.01 .592 .985 .575 Z" fill="${dk2}" filter="url(#b0)" opacity=".9"/>
</g>
<g clip-path="url(#cs)">
${B(3, P('M.5 .1 C.58 -.06 .76 -.1 .875 .0 C.872 .08 .86 .16 .835 .2 C.74 .25 .64 .24 .56 .2 Z', shade), .78)}
<g transform="translate(0 ${-.075 * EO}) ">${B(1, P('M.6 .195 C.625 .12 .7 .075 .78 .1 C.822 .125 .838 .165 .832 .205 C.77 .262 .67 .252 .6 .195 Z', lt), .42 * (1 - EO))}
${B(2, P('M.585 .19 C.63 .11 .74 .08 .84 .14 L.834 .21 C.77 .27 .66 .25 .585 .19 Z', shade), .75)}
${B(1, L('M.6 .195 C.67 .252 .77 .262 .832 .205', dk2, .03), .6 * (1 - EO), 'multiply')}
${B(2, El(.735, .155, .07, .022, '#fff', 6, 1), .2)}
</g><g transform="translate(${.004 * EO} ${-.052 * EO})">${B(1, L('M.585 .15 C.64 .075 .75 .045 .845 .095', dk2, .011), .7, 'multiply')}</g>
${B(1, L('M.6 .235 C.67 .295 .76 .305 .83 .255', dk2, .014), .35, 'multiply')}${B(2, L('M.62 .3 C.68 .335 .76 .34 .83 .3', hi, .02), .4)}
</g>
${EO ? eye : ''}${L(`M.592 .19 L.6 ${LID[0][1]}${Cv(LID)}`, '#140806', .012 + .005 * EO)}${L('M.592 .19 C.575 .178 .56 .165 .548 .147', '#140806', .008)}${lash}
<g clip-path="url(#cs)">${B(2, L('M.16 .5 C.3 .4 .4 .2 .46 .02 C.54 -.2 .62 -.42 .78 -.66', dk2, .06), .6, 'multiply')}${[1, 3].includes(D) ? pores : ''}<g transform="translate(${.004 * EO} ${-.035 * EO}) rotate(${3 * EO} .7 -.1)">${brow}</g><rect x="-1" y="-1" width="2.6" height="3.4" filter="url(#grain)" opacity=".09" style="mix-blend-mode:soft-light"/></g>${lips}
<g clip-path="url(#cs)">${B(1, L('M.922 -.24 C.936 -.16 .934 -.08 .922 -.02 C.908 .04 .892 .07 .893 .115', hi, .014), .55)}</g>`;
const ear = `<g>${B(2, P(EAR, dk2, 'transform="translate(-.035 .02)"'), .5)}<g mask="url(#me)">${P(EAR, 'url(#ear)')}<g clip-path="url(#ce)">
${B(2, L('M-.2 .0 C-.21 .12 -.13 .22 -.1 .32', dk2, .05), .4, 'multiply')}
${B(2, P('M.05 .1 C.05 .0 .0 -.07 -.06 -.06 C-.13 -.05 -.14 .04 -.115 .11 C-.09 .18 -.05 .21 -.03 .25 C.01 .27 .05 .24 .05 .1 Z', dk2), .38, 'multiply')}
${B(1, P('M.03 .11 C.03 .07 -.01 .055 -.045 .07 C-.075 .09 -.065 .14 -.04 .17 C-.02 .2 .0 .225 .02 .215 C.035 .19 .015 .15 .03 .11 Z', dk2), .85, 'multiply')}
${B(1, L('M.075 .03 C.075 -.07 .02 -.125 -.05 -.12 C-.14 -.115 -.18 -.02 -.165 .08 C-.15 .15 -.11 .2 -.085 .28', hi, .018), .45)}
${B(1, L('M.05 .03 C.045 -.05 .0 -.09 -.05 -.085 C-.115 -.075 -.14 .0 -.128 .07', dk2, .014), .55, 'multiply')}
${B(1, L('M-.09 .12 C-.105 .05 -.085 .0 -.04 -.015 C-.01 -.02 .015 .0 .03 .02', hi, .016), .4)}
${B(1, P('M.085 .1 C.05 .105 .022 .13 .03 .165 C.04 .19 .07 .185 .09 .16 Z', skin), .95)}${B(1, L('M.034 .125 C.024 .145 .028 .17 .045 .182', hi, .008), .5)}
${B(1, El(-.015, .345, .026, .03, hi, 0, 1), .35)}</g></g></g>`;
const W = 2.1, H = 3.05; document.body.innerHTML = `<svg xmlns="http://www.w3.org/2000/svg" width="${W * PX}" height="${H * PX}" viewBox="-.8 -.85 ${W} ${H}"><defs>${[.004, .012, .028, .055, .1, .17].map((s, i) => `<filter id="b${i}" x="-1" y="-1" width="3" height="3" color-interpolation-filters="sRGB"><feGaussianBlur stdDeviation="${s}"/></filter>`).join('')}<linearGradient id="base" gradientUnits="userSpaceOnUse" x1="-.3" y1=".3" x2="1.05" y2=".1"><stop offset="0" stop-color="${mx(skin, dk.match(/\d+/g).map(Number), .5)}"/><stop offset=".45" stop-color="${skin}"/><stop offset=".8" stop-color="${mx(skin, lt.startsWith('rgb') ? lt.match(/\d+/g).map(Number) : lt, .45)}"/><stop offset="1" stop-color="${lt}"/></linearGradient><linearGradient id="ear" x1="0" y1="0" x2="1" y2=".4"><stop offset="0" stop-color="${mx(skin, '#a03424', .3)}"/><stop offset="1" stop-color="${skin}"/></linearGradient><mask id="me" maskUnits="userSpaceOnUse" x="-.4" y="-.4" width="1" height="1.1"><rect x="-.4" y="-.4" width="1" height="1.1" fill="#fff"/><g filter="url(#b2)"><path d="M.12 .0 C.1 .1 .09 .2 .078 .28 C.068 .35 .05 .39 .02 .43 L.2 .5 L.3 0 Z" fill="#000" stroke="#000" stroke-width=".035"/></g></mask><clipPath id="cs"><path d="${SK}"/></clipPath><clipPath id="ce"><path d="${EAR}"/></clipPath>
<filter id="grain" x="0" y="0" width="1" height="1"><feTurbulence type="fractalNoise" baseFrequency=".85" numOctaves="2" seed="4"/><feColorMatrix values="2 0 0 0 -.5  2 0 0 0 -.5  2 0 0 0 -.5  0 0 0 0 1"/></filter></defs>
${Q.get('part') === 'ear' ? '' : face}${Q.get('part') === 'face' ? '' : ear}</svg>`;
</script>
```

### 6.2 Baking the faces and ears

For each of the six sitters, photograph the page twice, with `e` and `s` left out, on a transparent background with a headless browser, at 480 pixels per unit and a 1008×1464 viewport:

- **face**: the whole 1008×1464 picture, which covers x -.8 to 1.3 and y -.85 to 2.2.
- **ear**: the crop x 240, y 288, width 240, height 360, which covers x -.3 to .2 and y -.25 to .5.

The face is painted with a long neck. Everything below the chin (y 1.27) is then squeezed row by row (hardly at all at the chin, most about two thirds of the way down), so the clothes can sit .42 higher. Run this in the page with the screenshot as `src`, `face` true or false and `P = 480`; it returns the finished WebP:

```js
async (src, face, P) => { const im = new Image(); im.src = 'data:image/png;base64,' + src; await im.decode(); const c = document.createElement('canvas'); c.width = im.width; c.height = im.height; const g = c.getContext('2d'), chin = (1.27 + .85) * P, len = .93 * P, f = (t) => t - .9 * t * t + .45 * t * t * t;
    if (!face) g.drawImage(im, 0, 0); else { g.drawImage(im, 0, 0, im.width, chin, 0, 0, im.width, chin); let t = 0; for (let y = Math.floor(chin); y < chin + len * f(1); y++) { while (f(t) * len < y - chin) t += .0005; const s = Math.min(im.height - 2, chin + t * len); g.drawImage(im, 0, s, im.width, 1, 0, y, im.width, 1); } } return c.toDataURL('image/webp', .86); }
```

With Puppeteer: `setViewport({ width: 1008, height: 1464 })`, open `model.html?d=0&px=480&part=face`, `screenshot({ encoding: 'base64', type: 'png', omitBackground: true, clip })`, then `page.evaluate` the function above.

### 6.3 Baking the three patches

The patches are crops of the same face with the expression changed. Boxes in head units, as x, y, width, height:

```js
const BOX = { half: [.45, -.27, .53, .68], open: [.45, -.27, .53, .68], smile: [.58, .38, .5, .6] };
```

| Patch | `e` | `s` | Pixels |
|---|---|---|---|
| `half` | .45 | 0 | 254×327 |
| `open` | .85 | 0 | 254×327 |
| `smile` | 0 | 1 | 240×288 |

The crop in pixels is `{ x: (x + .8) * 480, y: (y + .85) * 480, width: w * 480, height: h * 480 }`, with `part=face`. All three boxes lie above the chin, so they need no squeeze. Then fade the outer 10% of each edge to transparent, so no seam shows when a patch is laid over the face. The one exception is the right edge of `smile`, which runs past the profile and stays hard. In the page, with `n` the patch's name:

```js
async (src, n) => { const im = new Image(); im.src = 'data:image/png;base64,' + src; await im.decode(); const c = document.createElement('canvas'), W = c.width = im.width, H = c.height = im.height, g = c.getContext('2d'); g.drawImage(im, 0, 0); g.globalCompositeOperation = 'destination-in';
    for (const [x0, y0, x1, y1] of [[0, 0, W, 0], [0, 0, 0, H]]) { const G = g.createLinearGradient(x0, y0, x1, y1), f = .1; G.addColorStop(0, 'transparent'); G.addColorStop(f, '#000'); G.addColorStop(1 - f, '#000'); G.addColorStop(1, x1 ? (n === 'smile' ? '#000' : 'transparent') : 'transparent'); g.fillStyle = G; g.fillRect(0, 0, W, H); } return c.toDataURL('image/webp', .86); }
```

The patches must be drawn in the page at exactly the same boxes (they are the numbers in `draw`), or the features will jump. Sizes in the reference: faces 23 to 28 KB each, ears 16 to 21, half-open eyes 7 to 9, open eyes 9 to 10, smiles 5 to 6. Put them in the five lists of `PIC` as `data:image/webp;base64,…` strings.

### 6.4 If you cannot run a browser script

In order of preference (neither is in the reference):

1. Bake at load in the page itself. Put the generator in a function that returns the SVG text for a sitter, part, `e` and `s`, load it as an image from a Blob URL, draw it to a canvas at 480 pixels per unit, apply the squeeze or the soft edges above, and use the canvases in `PIC`. Do the first sitter first and the others when the browser is idle.
2. Draw a plain profile on a canvas instead: the generator's outline `SK` filled with the sitter's skin colour, its two lip shapes and its closed-lid line in `#140806`, and leave the patches empty. Everything else on the page works without the pictures, but this is only a stand-in.

## 7. The posters

### 7.1 Wall styles (verbatim)

The wall is a grid of unequal cells. `--ph` is the height of one row; the Beehive and the Long One are two rows high. Each poster is a size container, so its lettering is measured in shares of the sheet (`cqw`, `cqh`). Posters have square corners.

```css
#wall { background: var(--ink); color: var(--on); padding: 34px; display: grid; grid-template: "head bou bou bee" "lon bob pag bee" "lon wav wav pix" / 1fr 1fr 1fr 1fr; gap: 18px; transition: background .6s, color .6s; } .head { grid-area: head; display: flex; flex-direction: column; justify-content: space-between; padding: 8px 12px 10px 0; } .head h2 { font-size: clamp(38px, 4.6vw, 78px); } .head p { font-weight: 600; max-width: 17em; }
.poster { position: relative; overflow: hidden; background: var(--bg); color: var(--ink); --ph: 31vw; height: var(--ph); container-type: size; transition: transform .45s cubic-bezier(.3, 1.7, .5, 1); } .poster:hover { transform: rotate(-1.1deg) scale(1.015); z-index: 1; } .poster:nth-child(even):hover { transform: rotate(1.1deg) scale(1.015); } .poster canvas { position: absolute; inset: 0; width: 100%; height: 100%; } .poster b { position: absolute; font: 400 30cqw/.8 var(--disp); text-align: left; letter-spacing: -.02em; } .poster small { position: absolute; z-index: 1; font: 700 16px/1.25 'Familjen Grotesk', sans-serif; text-align: left; left: 18px; bottom: 16px; } .moving #wall, .moving #queue { pointer-events: none; } #wall:focus, #visit:focus { outline: none; } #wall .poster:focus-visible { outline-color: var(--on); }
.bou { grid-area: bou; } .bou b { left: 4cqw; top: 8cqh; font-size: 23.5cqh; line-height: .84; } .bee, .lon { height: calc(var(--ph) * 2 + 18px); } .bee { grid-area: bee; } .bee b { inset: 3.5cqh 0 auto; font-size: 45cqw; line-height: .78; text-align: center; } .bee b span { display: block; } .bee b span + span { font-size: .84em; }
.bob { grid-area: bob; } .bob b { left: 0; right: 0; bottom: 4cqh; text-align: center; font-size: 50cqw; z-index: 1; line-height: .7; } .pag { grid-area: pag; } .pag b { left: 6cqw; top: 4cqh; font-size: 28cqw; }
.lon { grid-area: lon; } .lon b { z-index: 1; color: var(--bg); right: 8cqw; bottom: 3cqh; font-size: min(52cqw, 17.6cqh); writing-mode: vertical-rl; line-height: .8; } .pix { grid-area: pix; } .pix b { inset: 7cqh 0 auto; text-align: center; font-size: 37cqw; }
.wav { grid-area: wav; } .wav b { z-index: 1; color: var(--word); left: 37.5cqw; top: 22cqh; font-size: 19.5cqh; line-height: .92; white-space: nowrap; } .wav i { display: inline-block; font-style: normal; transform: translateY(calc(sin(var(--n) * 1.1) * .1em)) rotate(calc(cos(var(--n) * 1.1) * 9deg)); }
.bou small, .bob small, .lon small, .wav small { inset: 16px 18px auto auto; text-align: right; } .bee small, .pix small { inset: calc(3.5cqh + 77cqw) 0 auto; text-align: center; } .pix small { top: calc(7cqh + 41cqw); }
```

### 7.2 What is on each

| Poster | Dye | Lettering | Her place on the sheet |
|---|---|---|---|
| The Bouffant | Midnight | "Bouf / fant", two lines, top left | right, wide sheet, whole head |
| The Beehive | Butter | "Bee / hive", huge, centred at the top, second line at .84em | low in a tall sheet, under the word and price |
| The Bob | Conker | "Bob", half the sheet's width in size, along the bottom in front of her | close crop, hair cut off by the left edge, tilted -.05 rad |
| The Pageboy | Peony | "Page / boy", top left | mirrored, facing left |
| The Long One | Silver | "Long", vertical, up the right edge over her clothes, in the background colour | high in a tall sheet, hair lengthened to `L: 4.4` |
| The Pixie | Tomato | "Pixie", one line at the top | small and centred, with a lot of empty ground |
| The Big Wave | Butter | "Big / Wave" in the word colour, letters riding a wave across her hair | mirrored, large, tilted .06 rad |

### 7.3 Code (verbatim)

`Print` is a small canvas with its own `Sitter`. `nudge` wakes her and `rest` puts her back.

```js
// ---- small pictures that only paint while something moves: the wall and the closing queue
const extras = []; let drew = 0; // at most one early drawing per frame
 class Print { constructor(box, look, dye, place, o = {}) { this.c = document.createElement('canvas'); this.g = this.c.getContext('2d'); box.append(this.c); this.s = new Sitter(look, dye); this.home = { ...look }; this.place = place; this.o = o; this.s.want.eye = o.eye || 0; this.s.want.smile = o.smile || 0; this.s.settle(); this.on = false; this.idle = 0; this.dirty = true; new IntersectionObserver(([e]) => { this.on = e.isIntersecting; this.wake = matchMedia('(hover: none)').matches && e.intersectionRatio > .7 && !this.met; }, { rootMargin: '80px', threshold: [0, .72] }).observe(this.c); new ResizeObserver(() => { this.dirty = true; }).observe(this.c); extras.push(this); }
  nudge() { const s = this.s; s.want.eye = .95; s.want.smile = 1; s.want.lean = -.05; Object.assign(s.tgt, this.home, { V: this.home.V + .22, B: this.home.B + .12, L: this.home.L * 1.06 }); if (!still) { s.vel.V += 3.4; s.vel.B += 2.6; s.vel.C += 2.2; } }
  rest() { const s = this.s; s.want.eye = this.o.eye || 0; s.want.smile = this.o.smile || 0; s.want.lean = 0; Object.assign(s.tgt, this.home); }
  fresh() { this.dirty = true; } tick(dt) { if (moving() && !this.dirty) return; if (this.wake && !this.met) { this.met = 1; this.nudge(); setTimeout(() => this.rest(), 1500); } if (this.dirty && !this.on && !moving()) { if (drew) return; drew = 1; this.paint(); return; } if (!this.on || !(this.dirty || this.s.busy)) return; if (this.s.busy) this.s.step(dt); if (still) this.s.settle(); this.paint(); }
  paint() { const w = this.c.clientWidth, h = this.c.clientHeight, d = min(devicePixelRatio || 1, 2), g = this.g; if (!w) return; if (this.dirty || this.c.width !== Math.round(w * d)) { this.c.width = Math.round(w * d); this.c.height = Math.round(h * d); this.dirty = false; } const p = this.place(w, h), f = p.flip ? -1 : 1; g.setTransform(1, 0, 0, 1, 0, 0); g.clearRect(0, 0, this.c.width, this.c.height); g.setTransform(d, 0, 0, d, d * p.x, d * p.y); g.rotate(p.a || 0); g.scale(p.r * f, p.r); this.s.L ||= this.s.guides(); this.s.draw(g, { q: p.r > 150 ? 2 : 1 }); } }
const wave = (t) => [...t].map((ch, i) => `<i style="--n:${i}">${ch}</i>`).join('');
// each poster: shade, area on the wall, lettering, and where she sits (x, y, size as shares of the sheet)
const SHEETS = [
  [1, 'bou', 'Bouf<br>fant', (w, h) => ({ x: w * .725, y: h * .54, r: h * .22 })],
  [2, 'bee', '<span>Bee</span><span>hive</span>', (w, h) => ({ x: w * .5, y: h * .75, r: min(w * .3, h * .17) })],
  [3, 'bob', 'Bob', (w, h) => ({ x: w * .4, y: h * .4, r: min(w * .36, h * .27), a: -.05 })],
  [4, 'pag', 'Page<br>boy', (w, h) => ({ x: w * (w < 260 ? .58 : .5), y: h - 58 - w * (w < 260 ? .36 : .3), r: w * .235, flip: 1 })],
  [5, 'lon', '<span>Long</span>', (w, h) => ({ x: w * .64, y: h * .305, r: min(w * .3, h * .15) })],
  [0, 'pix', 'Pixie', (w, h) => ({ x: w * .5, y: h * .75, r: min(w * .16, h * .13) })],
  [2, 'wav', wave('Big') + '<br>' + wave('Wave'), (w, h) => ({ x: w * .3, y: h * .62, r: h * .3, flip: 1, a: .06 })]];
LOOKS.forEach((l, i) => { const [d, cls, name, place] = SHEETS[i], w = document.createElement('button'); w.className = 'poster ' + cls; V(w, d); w.setAttribute('aria-label', `${l[0]}, ${l[2]} minutes, €${l[3]}`); w.innerHTML = `<b aria-hidden="true">${name}</b>`; const p = new Print(w, { ...l[1], ...(i === 4 ? { L: 4.4 } : {}) }, d, place); w.insertAdjacentHTML('beforeend', `<small aria-hidden="true">${l[2]} minutes<br>€${l[3]}</small>`);
  w.onpointerenter = (e) => e.pointerType === 'mouse' && p.nudge(); w.onpointerleave = (e) => e.pointerType === 'mouse' && p.rest(); w.onfocus = () => w.matches(':focus-visible') && p.nudge(); w.onblur = () => p.rest(); w.onclick = () => { show('look'); wear(i, d); glide(0); $('name').focus({ preventScroll: true }); }; $('wall').append(w); });
```

- `place` returns her position and size in CSS pixels; `flip` mirrors her, `a` turns her.
- **Desktop.** Hovering with a mouse, or reaching a poster with the keyboard, wakes her: eyes open, a smile, a small lean back, the hair 0.22 taller, .12 wider and 6% longer with a kick, so it bounces. The sheet tilts 1.1° (odd cells left, even cells right) and grows to 1.015 over .45s with an overshoot. Leaving puts everything back.
- **Phones** (`hover: none`). Each poster wakes once by itself, when more than 70% of it is on the screen and the page has stopped moving, and settles after 1.5 s.
- **Clicking** a poster closes any booking, puts the cut and its dye on the sitter (she looks and smiles for 1.5 s), glides to the top and focuses the cut's name.
- The lettering and price are `aria-hidden`; the button's `aria-label` is "The Bouffant, 60 minutes, €72".

## 8. The closing queue and footer

A cream section. The heading "The bigger the better" runs across the full width, and under it six flat colour panels stand edge to edge, each a little wider than the last. In each is a woman in bigger hair than the one before. Everyone's eyes are open, looking at the hair in front of her; the last has her eyes closed and smiles. Each canvas is 2.4 times as wide as its panel and 18% taller, anchored bottom right, so the hair spills over the panel behind and the last beehive rises above the panels into the cream.

```css
#visit { padding-top: clamp(48px, 6vw, 96px); overflow: clip; background: #fff3e2; } #visit h2 { font-size: clamp(52px, 13.2vw, 250px); line-height: .9; text-align: center; letter-spacing: -.02em; color: #3d0a1c; } #visit h2 br { display: none; }
#queue { display: flex; height: clamp(300px, 34vw, 600px); margin-top: clamp(28px, 4vw, 64px); } #queue div { position: relative; flex: 1 1 0; background: var(--bg); } #queue canvas { position: absolute; bottom: 0; right: 0; width: 240%; height: 118%; pointer-events: none; }
.foot { position: relative; z-index: 1; background: var(--ink); color: var(--on); padding: clamp(36px, 4.6vw, 72px) 34px 40px; display: grid; grid-template-columns: 1.55fr 1fr 1.1fr; gap: 28px clamp(28px, 4vw, 64px); transition: background .6s, color .6s; } .addr { font: 400 clamp(44px, 6.4vw, 118px)/.88 var(--disp); text-wrap: balance; } .hours { font: 400 clamp(26px, 2.35vw, 42px)/1.08 var(--disp); } .fine p { max-width: 27em; margin-bottom: 22px; } .end { position: relative; z-index: 1; background: var(--ink); color: var(--on); padding: 0 34px 28px; font-size: 15px; transition: background .6s, color .6s; }
```

```js
// the closing queue: everyone looks at the bigger hair in front of her, except the last, who has no need to
[[5, 0, {}, .8], [2, 1, {}, .92], [3, 5, { L: 1.3 }, 1], [0, 3, { B: .6, L: 1.0, C: 1.2 }, 1.1], [6, 4, { V: 1.45, L: 1.4, B: .7, C: 1.0 }, 1.16], [1, 2, { V: 2.9, B: .55 }, 1.24]].forEach(([k, d, more, flex], i, all) => { const el = document.createElement('div'), last = i === all.length - 1; el.style.flexGrow = flex; V(el, d); $('queue').append(el); const p = new Print(el, { ...LOOKS[k][1], ...more }, d, (w, h) => { const pw = w / 2.4, r = min(h * (innerWidth < 600 ? .15 : .172), pw * (innerWidth < 600 ? .42 : .335)); return { x: w - r * (last ? 1.45 : 1.24), y: h - r * 1.62, r }; }, last ? { smile: 1 } : { eye: .95 }); el.onpointerenter = () => p.nudge(); el.onpointerleave = () => p.rest(); });
```

- The list gives: cut, dye, changes to the cut, and how wide the panel is (`flex-grow`).
- Hovering a panel wakes her in the same way as a poster.
- The footer is `--ink` with `--on` text, so it follows the dye on the stage. Three columns: the address at poster size, the hours in Caprasimo, and the price note with the button. The sample notice is the last line.

## 9. Scrolling

The page should glide, never jump or stutter. Rules:

- The mouse wheel and all links (the two header links, the posters, "Choose your hair") share one glide, driven from the frame loop.
- **Wheel:** the wheel moves a target; each frame the page covers `1 - exp(-11 dt)` of what is left, and lands when under .4px remains. Line-based wheels count 32px a line, page-based ones 90% of the window. With Ctrl, Cmd or Shift, or when the movement is mostly sideways, the wheel is left to the browser.
- **Links:** a timed trip with cubic ease in and out, `.55 + distance / 4200` seconds, between .6 and 1.25.
- **Touch, the keyboard and the scrollbar stay the browser's own.** A touch or key press cancels the glide, and so does any scroll that puts the page more than 3px from where the glide left it (dragging the scrollbar, for example). A new wheel movement cancels a trip.
- **Nothing repaints while the page moves.** For 160 ms after each scroll event the stage does not draw (unless you are pulling the hair) and the posters and queue do not animate. The body also has `.moving`, which switches off pointer events on the wall and queue so posters passing under the mouse do not wake; it goes 170 ms after the last scroll event.
- **Posters are drawn once, in the quiet after loading.** All thirteen small canvases start out `dirty`. While they are off screen and the page is still, one is painted per frame, so by the time you scroll they are finished pictures. Only a poster that has never been drawn, or was resized, and is already on screen may paint during a scroll.
- The stage also stops drawing once you have scrolled past 90% of the window height.
- With reduced motion there is no wheel handling, and links jump.

```js
let lastMove = -1e4, aim = null, at = 0, trip = null; const moving = () => performance.now() - lastMove < 160, limit = () => document.documentElement.scrollHeight - innerHeight;
let calmT = 0; addEventListener('scroll', () => { if (!moving()) document.body.classList.add('moving'); lastMove = performance.now(); clearTimeout(calmT); calmT = setTimeout(() => document.body.classList.remove('moving'), 170); if ((aim !== null || trip) && abs(scrollY - at) > 3) { aim = null; trip = null; } }, { passive: true });
const go2 = (y) => { at = cl(y, 0, limit()); scrollTo({ top: at, behavior: 'instant' }); };
function glideOn(dt) { if (trip) { trip.t = min(1, trip.t + dt / trip.d); const e = trip.t < .5 ? 4 * trip.t ** 3 : 1 - (2 - 2 * trip.t) ** 3 / 2; go2(mix(trip.a, trip.b, e)); if (trip.t >= 1) trip = null; } else if (aim !== null) { const left = aim - at; if (abs(left) < .4) { go2(aim); aim = null; } else go2(at + left * (1 - Math.exp(-dt * 11))); } }
const glide = (y) => { y = cl(y, 0, limit()); if (still) return scrollTo(0, y); aim = null; at = scrollY; trip = { a: scrollY, b: y, t: 0, d: cl(.55 + abs(y - scrollY) / 4200, .6, 1.25) }; };
if (!still) addEventListener('wheel', (e) => { if (e.ctrlKey || e.metaKey || e.shiftKey || abs(e.deltaX) > abs(e.deltaY)) return; e.preventDefault(); trip = null; if (aim === null) { aim = at = scrollY; } aim = cl(aim + e.deltaY * (e.deltaMode === 1 ? 32 : e.deltaMode === 2 ? innerHeight * .9 : 1), 0, limit()); }, { passive: false });
addEventListener('touchstart', () => { aim = trip = null; }, { passive: true }); addEventListener('keydown', () => { aim = trip = null; });
document.querySelectorAll('header a').forEach((a) => a.addEventListener('click', (e) => { e.preventDefault(); const t = document.querySelector(a.hash); glide(t.getBoundingClientRect().top + scrollY); t.tabIndex = -1; t.focus({ preventScroll: true }); history.replaceState(null, '', a.hash); }));
```

`scrollTo` uses `behavior: 'instant'`; do not set `scroll-behavior: smooth` anywhere, or the two will fight.

## 10. Interactions

### 10.1 Pulling the hair and her reactions (verbatim)

```js
let g = null; const LIM = { V: [.12, 2.05], B: [.05, 1.6], L: [.25, 3.4], C: [-1.7, 2.1] };
// is the pointer on the hair? (with a finger's width of grace)
const onHair = (e) => { if (mode === 'booked' || !me.L) return false; const x = e.clientX, y = e.clientY - $('stage').getBoundingClientRect().top; if ($('side').contains(e.target) || e.target.closest?.('header a')) return false; ink.setTransform(1, 0, 0, 1, 0, 0); ink.translate(cx, cy); ink.scale(R, R); ink.lineWidth = .16; const o = me.outline(); const yes = ink.isPointInPath(o, x, y) || ink.isPointInStroke(o, x, y); const fx0 = (x - cx) / R, fy = (y - cy) / R; return yes && !(fx0 > .45 && fy > .0) && !(hypot(fx0, fy - .1) < .22); };
art.addEventListener('touchstart', (e) => { if (e.touches.length === 1 && onHair({ clientX: e.touches[0].clientX, clientY: e.touches[0].clientY, target: art })) e.preventDefault(); }, { passive: false }); // the pull must not scroll the page
let calm = 0; const mood = (eye, smile, ms) => { me.want.eye = eye; me.want.smile = smile; clearTimeout(calm); if (ms) calm = setTimeout(() => { me.want.eye = 0; calm = setTimeout(() => { if (mode !== 'booked') me.want.smile = 0; }, 900); }, ms); };
art.addEventListener('pointerdown', (e) => { if (!onHair(e)) return; const x = (e.clientX - cx) / R, y = (e.clientY - $('stage').getBoundingClientRect().top - cy) / R; g = { px: e.clientX, py: e.clientY, R, s: { ...tgt }, z: y > .1 ? 'tail' : y < -.55 || x > -.3 ? 'top' : 'back' }; art.setPointerCapture(e.pointerId); document.body.classList.add('drag', 'pulled'); mood(.42, 0); e.preventDefault(); });
art.addEventListener('pointermove', (e) => { if (!g) { if (e.pointerType === 'mouse') art.style.cursor = onHair(e) ? 'grab' : ''; return; } if (mode === 'when') show('look'); const dx = (e.clientX - g.px) / g.R, dy = (e.clientY - g.py) / g.R, s = g.s, set = (k, v) => tgt[k] = cl(v, ...LIM[k]); if (g.z === 'top') { set('V', s.V - dy * 1.7); set('B', s.B - dx * .45); } else if (g.z === 'back') { set('B', s.B - dx); set('V', s.V - dy * .7); } else { set('L', s.L + dy * 1.4 + abs(min(0, dx)) * .35); set('C', s.C - dx * .8); } tgt.T = .35 - .25 * ss(.7, .2, abs(tgt.C)); tgt.W = .055 * ss(2, 3, tgt.L); me.want.lean = cl(dx * .07 + (g.z === 'tail' ? -dy * .03 : 0), -.085, .06); const far = hypot(dx, dy); if (far > .22) mood(.95, tgt.V + tgt.B * .6 > s.V + s.B * .6 + .12 || tgt.V > 1.2 ? 1 : 0); name(); });
const end = () => { if (!g) return; g = null; me.want.lean = 0; mood(me.want.eye > .6 ? .95 : 0, me.want.eye > .6 ? 1 : 0, 1700); document.body.classList.remove('drag'); }; addEventListener('pointerup', end); addEventListener('pointercancel', end);
```

- **Where you can grab.** Anywhere inside the outline of the hair, plus a little grace (a stroke .16 wide) round it. Not her face (in front of x .45 and below y 0), not her ear (.22 round (0, .1)), not the side panel or header links, and not while booked. A one-finger `touchstart` on the hair is prevented, so pulling never scrolls the page; anywhere else it scrolls as usual.
- **What each part does.** Below y .1 is the tail: down makes it longer, left or right changes the flick. Above y -.55, or in front of x -.3, is the top: up makes it higher, back makes it wider. The rest is the back: out makes it wider, up a little higher. Taper and waves follow from those: hair with a strong flick or curl tapers (.35) and straight hair is blunt (.10); past length 2 it starts to wave.
- **Which cut it becomes.** `name()` (section 5.5) measures the distance to each of the seven cuts over height, width, length and flick, divided by .8, .6, 1 and 1.2, and shows the nearest one with its price. The text only changes when the cut does. The hair keeps the shape you gave it; it does not snap to the cut. Because flick counts too, one pull is not always a new cut: from the opening Bouffant, raising the crown alone is still The Bouffant (The Beehive also needs the ends curled under), while pulling the ends well down gives The Big Wave.
- **Her face.** `mood(eye, smile, ms)` sets the expression. After `ms` she closes her eyes, and .9 s later she stops smiling.

| When | Eyes | Smile | For |
|---|---|---|---|
| Hair grabbed | .42 (half open) | 0 | while held |
| Pulled more than .22 units | .95 | 1 if the hair is getting bigger or is over 1.2 high, otherwise 0 | while held |
| Let go after a real pull | .95 | 1 | 1.7 s |
| Let go after a small one | 0 | 0 | |
| New dye | .95 | 1 | 1.3 s |
| New cut from a poster, or "Start over" | .95 | 1 | 1.5 s |
| Booked | .95 | 1 | until you start over |
| 1.5 s after the page is ready | .95 | 0 | .9 s, one look at the visitor |

- Her eyes follow at a rate of 17 per second and the smile at 9, so eyes are quick and the smile spreads. With open eyes she sometimes blinks (.16 s). Her head leans up to -.085 or .06 rad with the pull and swings back.
- Changing the dye adds 2.5 to the speed of `B` and 1.5 to `V`; booking adds 3 and 5. So the hair bounces.
- Pulling the hair while the booking panel is open goes back to `look`, since the cut may change.

### 10.2 Booking (verbatim)

```js
const pt = (d) => Object.fromEntries(new Intl.DateTimeFormat('en-GB', { timeZone: 'Europe/Brussels', weekday: 'short', day: 'numeric', month: 'long' }).formatToParts(d).map((q) => [q.type, q.value])), DAYS = []; for (let i = 3; DAYS.length < 4; i++) { const d = pt(new Date(Date.now() + i * 864e5)); if (!/Sun|Mon/.test(d.weekday) && !(d.month === 'December' && d.day === '25') && !(d.month === 'January' && d.day === '1')) DAYS.push(d); }
const hm = (m) => `${String(m / 60 | 0).padStart(2, '0')}:${String(m % 60).padStart(2, '0')}`, chip = (html, on, fn) => { const b = document.createElement('button'); b.className = 'chip'; b.innerHTML = html; b.setAttribute('aria-pressed', on); b.onclick = fn; return b; };
function diary(f) { const l = LOOKS[lookI]; $('wh').textContent = l[0]; $('days').replaceChildren(...DAYS.map((d, i) => { const b = chip(`${d.weekday}<br> ${d.day}`, i === day, () => { day = i; time = null; diary(['days', i]); }); b.setAttribute('aria-label', `${d.weekday} ${d.day} ${d.month}`); return b; })); $('times').replaceChildren(...[570, 660, 750, 870, 960, 1050].map((m, k) => { const late = m + l[2] > 1110, b = chip(hm(m), time === m, () => { time = m; diary(['times', k]); }); b.disabled = late || (+DAYS[day].day + k * 2) % 5 === 0; if (b.disabled) { b.setAttribute('aria-label', `${hm(m)}, ${late ? 'too late for this cut' : 'taken'}`); if (time === m) time = null; } return b; })); $('go').disabled = !time; $('go').textContent = time ? `Book ${hm(time)}, €${l[3]}` : 'Pick a start'; if (f) $(f[0]).children[f[1]].focus({ preventScroll: true }); }
function show(m, focus) { if (mode === m) return; mode = m; document.body.classList.toggle('booking', m === 'when'); document.body.classList.toggle('booked', m === 'booked'); $('look').hidden = m !== 'look'; $('when').hidden = m !== 'when'; $('bill').inert = m !== 'booked'; if (m === 'when') diary(); panel(); if (focus) $(focus).focus({ preventScroll: true }); }
$('open').onclick = () => show('when', 'wh'); $('back').onclick = () => show('look', 'name'); $('up').onclick = () => { show('look'); glide(0); $('name').focus({ preventScroll: true }); }; $('again').onclick = () => { time = null; show('look', 'name'); wear(0, 0); };
$('go').onclick = () => { const l = LOOKS[lookI], d = DAYS[day]; $('bh').textContent = `${d.weekday} ${d.day} ${d.month}, ${hm(time)}`; $('bt').textContent = `${l[0]} in ${DYES[dye][0]}, ${l[2]} minutes, €${l[3]}. This is a sample salon, so nothing was booked or sent.`; show('booked', 'bh'); mood(.95, 1); if (!still) { vel.V += 5; vel.B += 3; } };
```

- Days: the first four open days starting three days from now, in `Europe/Brussels`, skipping Sunday, Monday, 25 December and 1 January.
- Starts: 09:30, 11:00, 12:30, 14:30, 16:00, 17:30. A start is disabled if the cut would end after 18:30 (`aria-label` "{time}, too late for this cut") or if `(day of month + index * 2) % 5 === 0` ("{time}, taken"). Choosing a day clears the time.
- After each choice the chips are rebuilt and focus returns to the same chip. Day chips have an `aria-label` such as "Tue 29 December".
- "Book this hair" opens the panel and focuses its heading. "Change the hair" goes back and focuses the name. Booking fills the band, switches to `booked` and focuses the date. "Start over" clears the time and returns to The Bouffant in Tomato.

## 11. Responsive behaviour

**`(max-width: 599px), (max-aspect-ratio: 1/1)`** (the script's `port` is `width < 600 || width <= height` of the stage)

- **The cape.** She wears a salon cape instead of a top. It falls from her collar past both edges of the screen and fills the bottom of the stage, and the controls lie on it. There is no separate panel. `draw` passes `cape` as the left and right edges (20px outside the screen) and the height of the shoulders, in head units, between 2.55 and 3.5; `clothes` draws it with five soft folds, each a stack of wide faint strokes with a pale line beside it.
- So everything in `#side` uses the cape's colours: text, borders and rings in `--onc`; buttons and pressed chips filled `--onc` with `--cloth` text; the pressed swatch's inner ring in `--cloth`; focus outlines in `--onc`.
- Header padding 18px, and its hint is hidden; `#pull` shows above the name instead (bottom margin -12px), and is hidden while booking.
- `#side`: left and right 18px, bottom 20px, full width, gap 22px. `#look` is a grid `1fr auto` (gap 0 12px, bottom-aligned) with the button on the right across both rows. h2 34px. The price drops "Cut and colour, " and has a 6px top margin.
- Swatches are 42px and spread across the width (padding 0 6px); they are hidden while booking.
- Booking: heading 28px; days 44px high on one line ("Tue 29"); times in six columns, gap 4px, 14px text, 1.5px borders; labels 11px 0 6px, row 14px.
- `#bill`: column, left-aligned, padding 22px 18px 20px, min-height 258px, heading 13.6vw.
- Wall, queue and footer (verbatim, from the same media query):

```css
#wall { padding: 18px; gap: 10px; grid-template: "head head" "bou bou" "bee bob" "bee pag" "wav wav" "lon pix" / 1fr 1fr; } .head { gap: 10px; padding: 16px 0; } .head h2 { font-size: 13vw; } .poster { --ph: 62vw; } .bob, .pag { --ph: 70vw; } .bee { height: calc(140vw + 10px); } .lon, .pix { height: 104vw; } .poster small { font-size: 15px; left: 12px; bottom: 11px; } .pag small { font-size: 13px; } .wav b { left: 35.5cqw; font-size: 18cqh; } .bou small, .bob small, .lon small, .wav small { inset: 11px 12px auto auto; } #visit h2 { font-size: 17.6vw; white-space: nowrap; } #visit h2 br { display: inline; } #queue { height: 112vw; } #queue div:not(:first-child, :last-child) { display: none; } .foot { grid-template-columns: 1fr; padding: 34px 18px 30px; gap: 24px; } .addr { font-size: 11.6vw; } .end { padding: 0 18px 24px; }
```

  The queue shows only the first and last woman, the smallest hair and the biggest.

**`(min-aspect-ratio: 1/1) and (max-height: 720px)`** (short, wide windows): tighter booking panel (labels 10px 0 5px, day chips 48px, chips 38px, row 12px), `#side` gap 16px and bottom 22px, buttons 12px 20px, h2 40px, the band's heading `min(5.7vw, 80px)`.

**`(max-height: 520px) and (min-aspect-ratio: 1/1)`** (a phone on its side)

- Stage min-height 300px. Header padding 14px 24px, and the hint is hidden. `#side`: right 24px, bottom 16px, gap 14px. h2 34px, the booking heading 24px, the price margin 6px 0 12px.
- Booking: labels 6px 0 4px, chips 34px high at 15px, day chips 40px, row 8px, buttons 10px 18px, links 6px 0.
- The band: min-height 120px, padding 16px 24px. The wall: gap 10px, 20px padding, prices 13px at left 12px, bottom 10px.

**`(hover: none)`**: the header links get 10px of extra touch area above and below (padding 10px 0, margin -10px 0).

On resize, and again when the fonts are ready, the canvas is resized and redrawn. Each small canvas watches its own size and repaints when it changes.

## 12. Performance

- Only 13 curves of 61 points are computed per drawn frame. Locks and strands are interpolated between two strip edges, and strands of one colour are stroked as one path.
- The time step is capped at .05 s.
- **Resting.** After 12 quiet frames only the idle breathing (`sin(1.3 t) * .018`) is left, and it is drawn at half the frame rate. With reduced motion, or at quality level 0, nothing is drawn at rest. `busy` in the class says what counts as moving; the view must also be within .3px of its place.
- **Quality levels** for the stage, starting at the top. The posters are not affected; they use a pixel ratio of up to 2, and the full detail only where she is drawn larger than 150 pixels per unit.

| Level | Canvas pixel ratio, at most | Strands | Light and shade | At rest |
|---|---|---|---|---|
| 2 | 2 | all | 3 passes | breathes |
| 1 | 1.6 | 62% | 2 passes | breathes |
| 0 | 1.25 | 40% | 2 passes | stops |

- **Governor** (verbatim). Only busy frames are counted:

```js
/* ================= quality governor =================
   Watches real frame times and moves between quality levels (lowest first). It steps down within about a
   second when frames run long, gives a level that was too slow one second chance, and if stepping down
   changes nothing (a phone locked to 30 fps to save battery) it goes back to where it began and stays.
   Add ?q=0 (or 1, 2, ...) to the address to hold one level and look at it. */
function governor(levels, start, apply) {
  let i = start, cap = levels.length - 1, n = 0, sum = 0, skip = 30, before = 0, useless = 0, good = 0, off = false, held = new URLSearchParams(location.search).get('q');
  const tried = {}, go = (k) => { i = k; skip = 12; apply(levels[i]); };
  return { get level() { return levels[i]; }, tick(ms) {
    if (held !== null) { const k = Math.min(cap, Math.max(0, +held || 0)); held = null; off = true; go(k); return; }
    if (off || ms > 150) return;
    if (skip > 0) { skip--; return; }
    sum += ms; if (++n < 40) return;
    const avg = sum / n; n = 0; sum = 0;
    if (before) { useless = avg > before * 0.93 ? useless + 1 : 0; before = 0; if (useless >= 2 && avg > 30 && avg < 36) { off = true; go(start); return; } }
    if (avg > 20.5 && i > 0) { good = 0; before = avg; cap = i - 1; go(i - 1); }
    else if (avg < 12.5 && i < cap) go(i + 1);
    else if (avg < 17.6 && i < start && !tried[i + 1]) { if (++good >= 4) { good = 0; tried[i + 1] = 1; cap = i + 1; go(i + 1); } } // stutter while loading isn't the level's fault: one second chance each
    else good = 0;
  } };
}
```

- In words: it judges averages of 40 frames. Over 20.5 ms it goes down a level and rules out the one that was too slow. Four averages in a row under 17.6 ms give a level one second chance, since stutter while loading isn't the level's fault. If two steps down in a row do not help and frames take 30 to 36 ms, the phone is locked to 30 fps, so it goes back to the top level and stops. `?q=N` in the address holds level N.
- All blur is baked into the pictures. There are no live filters and no `shadowBlur`.
- The whole page is one file of about 582 KB, most of it the pictures.

## 13. Accessibility and honesty

- The big canvas and the queue are `aria-hidden`; the cut's name and price are text, and the name is announced (`aria-live="polite"`).
- Pulling needs a pointer. The seven posters are buttons, so every cut can also be chosen from the keyboard, and the six dyes, the days and the times are buttons with `aria-pressed`. A poster wakes on keyboard focus as it does on hover.
- Focus moves with each step, always with `preventScroll` so it does not break the glide. The header links also move focus to their section (`tabindex="-1"`, no outline) and update the address. The closed confirmation is `inert`, and hidden panels use `hidden`.
- `prefers-reduced-motion: reduce`: all CSS transitions are off; the hair jumps to its new shape without springs, breathing, bounce or entrance; her expression changes at once and she does not blink or look up after loading; the wheel is native and links jump.
- Honesty: "This is a sample salon, so nothing was booked or sent." and the last line of the page stay. No data leaves the page, and no name or email is asked for.

## 14. Acceptance checklist

1. The page opens on flat pink with a woman in profile, eyes closed, facing right. Her hair springs up from a pixie into a huge red and orange bouffant with "Bouffant" written along one stripe. Soon after, she opens her eyes for a moment.
2. The face is softly painted: green eye shadow, separate lashes, a brow of single hairs, glossy red lips, a detailed ear with a large round earring, and a green top with a collar.
3. The hair is made of separate locks in four colours that thin out to points of different lengths, with fine strands, a shine over the crown, shadow near the skull and a few loose hairs. It never looks like solid bands with round ends.
4. Pulling the crown up, the back out and the ends down each change the right part. The inner hair reacts first, the outer hair follows, and the tips and loose hairs swing last.
5. She half opens her eye when you grab the hair, opens it when you pull, smiles when it gets bigger, and closes it again after you let go. No seam shows round the eye or mouth at any point.
6. The heading changes as you pull (the ends well down for "The Big Wave", for example) with the right minutes and price, and the hair stays where you left it.
7. The word stays on its stripe, readable and inside its edges, in every cut.
8. Each swatch changes hair, background, sitter, clothes and buttons together, with a small bounce. Text stays readable in all six.
9. In every named cut her face and the crown of her hair stay on the stage, clear of the panel on the right. Long ends may run off the bottom.
10. "Book this hair" shows four days and six starts, some of them struck through. The button reads "Book 11:00, €72" once a start is chosen.
11. Booking slides up a band with the date in large type and the demo notice, the hair bounces and she smiles. "Start over" returns to the red Bouffant.
12. Seven posters of different sizes hang on a dark wall. No two share a layout: a wide one, two tall ones, one cropped close, two facing left, one small in empty space, and one with wavy letters. They tilt and she wakes on hover; clicking one puts that cut and colour on her at the top.
13. The page ends with "The bigger the better", six women in ever bigger hair on six colours, the last with closed eyes and a smile, and a footer with a very large address.
14. The wheel and the links glide smoothly and end softly. Flinging on a phone, the arrow keys and dragging the scrollbar feel native. No poster is blank when it scrolls into view, and nothing stutters on the way.
15. On a 390px wide phone she wears a cape that fills the bottom of the screen, with the name, price, button and swatches readable on it. The hair can be pulled without scrolling the page, posters wake as they come into view, and nothing overflows sideways.
16. In a 1280×700 window the booking panel fits without covering her face.
17. With reduced motion the hair changes shape at once and nothing bounces.
18. Left alone, the hair breathes gently, and the page uses little processing power while it does.
19. There are no console errors and no requests other than Google Fonts.
