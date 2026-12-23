# Bouffant: recreation prompt

A one-page site for Bouffant, a fictional hair salon in Antwerp. A painted woman in profile wears an enormous head of striped hair with the salon's name written along it. You grab the hair and pull it into a new cut, change its colour, and book it. Live page: https://emp0-landing.vercel.app/services/web-design/bouffant

Paste everything below the line into the model.

---

Build a single-page website for "Bouffant", a sample hair salon site. Every value below comes from the reference build. Use them exactly; do not round, restyle or add features.

## 1. Deliverable and tech constraints

- One static file, `index.html`, with inline `<style>` and one inline `<script type="module">`. No libraries at all: no three.js, no GSAP. The hair is SVG paths rebuilt every frame in plain JavaScript.
- Twelve small pictures (six faces, six ears, transparent WebP) are embedded as data URIs. Section 6 explains how to make them.
- `<html lang="en">`. Head: `<meta charset="utf-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`, `<title>Bouffant, a hair salon in Antwerp</title>`, `<meta name="description" content="Bouffant, a hair salon in Antwerp. Pull the hair into the cut you want, pick a shade and book it.">`. The favicon is an inline SVG, 32×32: a `#ff8fb8` circle filling the square and an arch of hair, `path d="M6 20a10 10 0 0 1 20 0"`, no fill, stroke `#3d0a1c`, width 6. Preconnects to `https://fonts.googleapis.com` and `https://fonts.gstatic.com` (crossorigin).
- Fonts: `https://fonts.googleapis.com/css2?family=Caprasimo&family=Familjen+Grotesk:wght@500;600;700&display=swap`

## 2. Concept

The salon sells big hair, so the page is one big head of hair. There is no hero section with a picture in it: the hair is the picture, the logo (its name runs along one stripe), the product and the control. Pull the crown up and it becomes a beehive; pull the back out and it becomes a bouffant; pull the ends down and it becomes long. The nearest of seven named cuts is always shown with its time and price, so playing with the hair is choosing a service.

Six dyes change everything at once: the hair's four stripes, the background, the sitter, her eye shadow and her clothes. Each dye is a complete poster in flat colour.

The style is a painted salon poster: a flat ground, fat rounded serif type, hair as bold stripes with fine strand lines, and a realistic, softly painted face with closed eyes and long lashes. The contrast between the graphic hair and the painted skin is the look, so do not simplify the face to flat shapes.

Below the stage, all seven cuts hang as posters on a wall. Choosing one puts it on her. A short visit section ends the page.

## 3. Art direction

### Tokens

```css
:root { --disp: 'Caprasimo', 'Cooper Black', Georgia, serif; --bg: #f7b1c8; --ink: #3d0a1c; --on: #fff; }
```

The other colour variables are set by the script from the chosen dye (section 5.1): `--word`, `--skin`, `--cloth`, `--strand`, `--lip`, and `--h0` to `--h3` for the hair. `--on` is the text colour on `--ink`, and always equals the background colour.

### Type

- **Caprasimo** (400) for headings, poster names and the word in the hair. Fallbacks Cooper Black, Georgia.
- **Familjen Grotesk** (500, 600, 700) for the rest. Body `500 17px/1.4`.
- `h2`: `400 clamp(38px, 3.7vw, 60px)/.95`, `text-wrap: balance`. `h3`: `400 27px/1.1`, 10px bottom margin.

### Base

- `* { box-sizing: border-box; margin: 0 }`. `body`: background `--bg`, colour `--ink`, both transitioning over .6s, `overflow-x: clip`.
- `:focus-visible`: 3px solid `--ink`, offset 4px, radius 6px. `[hidden] { display: none !important }`.
- `.btn`: background `--ink`, colour `--on`, weight 700, padding 15px 24px, fully round, no wrapping; `scale(1.04)` on hover (.2s); disabled at opacity .55. `.inv` swaps the colours. `.link`: weight 700, 2px underline, offset 4px, padding 10px 0.
- `.chip`: 44px high, fully round, 2px `--ink` border, weight 700, 16px. Hover: 14% ink tint (`color-mix`). Pressed: filled `--ink` with `--on` text. Disabled: no border, line through, opacity .6.
- Everything uses the dye's few flat colours. No drop shadows or soft gradients in the interface, only in the painting.

## 4. Page structure (in DOM order)

### 4.1 `section#stage` (`aria-label="Pull the hair to choose a cut"`)

Relative, 100svh, min-height 560px, overflow hidden, `touch-action: pan-y`.

1. `h1.sr` "Bouffant, a hair salon in Antwerp" (`.sr`: absolute, `clip-path: inset(50%)`).
2. `svg#art` (`aria-hidden="true"`): absolute, full size. Its defs are in 5.4. It holds `g#g`, which contains `g#face`, `g#hair` and `g#ear` in that order, so the hair covers the skull and the ear sits on the hair.
   - `#hair`: `cursor: grab` (`grabbing` while `body.drag`), `touch-action: none`. Its text and strand lines ignore the pointer.
   - Paths and circles transition `fill .6s`; images transition `opacity .5s`. So a dye change cross-fades the sitter while the flat colours blend.
3. `header`: absolute at the top, padding 24px 34px, flex, gap 28px, weight 700, no pointer events except on the links. "Hair salon, Antwerp"; `#hint` "Grab the hair and pull" pushed right with `margin-left: auto`; then links "Cuts" (`#wall`) and "Visit" (`#visit`), gap 22px, underlined on hover. The hint fades out for good (.4s) after the first pull (`body.pulled`).
4. `div#side`: absolute, right 34px, bottom 32px, 284px wide, column, gap 26px.
   - `p#pull` "Grab the hair and pull": the hint for tall layouts, hidden here.
   - `div#look`: `h2#name` (`aria-live="polite"`, `tabindex="-1"`), the nearest cut; `p#cost` (margin 10px 0 18px, weight 600): "`<span>`Cut and colour, `</span>`60 minutes, €72"; `button.btn#open` "Book this hair".
   - `div#when` (hidden): the booking panel, in place of `#look`.
     - `h2#wh` with the cut's name; label "Day, Antwerp time" and `#days`, four chips in four columns (58px high, 15px, radius 18px, "Tue`<br>` 29"); label "Start" and `#times`, six chips in three columns; both groups have `role="group"` and are labelled by their labels (weight 700, margin 16px 0 8px; gap 6px).
     - A row (gap 8px 18px, 20px top margin): `button.btn#go` "Pick a start" (disabled until a time is chosen, then "Book 09:30, €72") and `button.link#back` "Change the hair".
   - `div#dye` (`role="group"`, `aria-label="Hair colour"`): six 38px round swatches, gap 11px, each a striped disc `linear-gradient(90deg, h2 0 25%, h0 0 55%, h1 0 80%, h3 0)` of its four hair colours with a 1.5px ink ring. Hover scales to 1.12. The pressed one has rings `0 0 0 3px var(--bg), 0 0 0 6px var(--ink)`. `aria-label` is the dye's name.
5. `div#bill` (`inert` until booked): a confirmation band across the bottom, z-index 3, min-height 170px, background `--ink`, text `--on`, padding 26px 34px 28px, flex, space-between, bottom-aligned. It waits at `translateY(101%)`, hidden, and springs up over .7s `cubic-bezier(.2, 1.1, .3, 1)` when the body gets `.booked`.
   - `h2#bh` (`clamp(40px, 5.7vw, 116px)`, .92): "Tue 29 December, 09:30". `p#bt` (14px top margin, 600): "The Bouffant in Tomato, 60 minutes, €72. This is a sample salon, so nothing was booked or sent." `button.btn.inv#again` "Start over".
   - While booked, `#side` and the hint are hidden and the hair cannot be pulled.

### 4.2 `section#wall`

- Background `--ink`, colour `--on`, 34px padding, four equal columns, gap 18px. The first cell is `.head` (column, space-between, padding 8px 12px 10px 0): h2 "Seven cuts on the wall" (`clamp(38px, 4.6vw, 78px)`) and "Pick one and she’ll wear it. Then pull it about until it’s yours." (600, max-width 17em).
- Seven `button.poster` cells follow, one per cut: aspect 3 / 4, overflow hidden, background `--bg`, grid rows `minmax(0, 1fr) auto`. Each sets the dye variables on itself, so every poster has its own palette. The drawing is on top; below it a `b` in Caprasimo (`clamp(20px, 2vw, 33px)`, padding 12px 16px 14px) with the cut's name and a `small` (700, 15px, 7px top margin) "60 minutes, €72".
- Hover: odd cells `rotate(-1.6deg) scale(1.03)`, even cells `rotate(1.6deg) scale(1.03)`, .45s `cubic-bezier(.3, 1.7, .5, 1)`.

### 4.3 `section#visit`

- Padding `clamp(60px, 8vw, 120px) 34px 34px`. h2 "The bigger the better" at `clamp(52px, 10.4vw, 190px)`.
- `.cols`: three columns, gap `36px clamp(28px, 5vw, 80px)`, top margin `clamp(36px, 5vw, 76px)`, paragraphs at most 27em:
  - "Cut and colour": "€46 to €98, depending on how much hair you’re after. The price on the poster is the price you pay."
  - "Colour": "Any of the six house shades is included in the cut. If it’s your first time, come by for a skin test 48 hours before."
  - "Visit": "Kloosterstraat, Antwerp. Tuesday to Saturday, 09:30 to 18:30." (non-breaking spaces round "to")
- `p.end` (64px top margin, 15px): "Bouffant is a sample business made to show a design. Its address and prices are made up."

## 5. The hair

Units: the head is about 2 units wide. The ear is near (0, 0), she faces +x, and y points down as in SVG. The whole drawing is scaled by `R` pixels per unit.

### 5.1 Data (verbatim)

A cut is six numbers: `V` height of the crown, `B` width at the back, `L` length, `C` flick at the ends (positive out, negative under), `W` waves, `T` taper. After them come minutes and euros. A dye is: name, background, four hair colours, the word's colour, skin, clothes and earring, ink. The strips are listed from the skull outwards as thickness and hair colour; the strip marked with a third value carries the salon's name.

```js
const KEYS = ['V', 'B', 'L', 'C', 'W', 'T'], LOOKS = [
  ['The Bouffant', { V: 1.0, B: .95, L: 1.5, C: 2.0, W: 0, T: .45 }, 60, 72], ['The Beehive', { V: 1.75, B: .42, L: .8, C: -.95, W: 0, T: .45 }, 75, 88], ['The Bob', { V: .3, B: .4, L: .95, C: -.55, W: 0, T: .05 }, 45, 58], ['The Pageboy', { V: .3, B: .55, L: 1.5, C: -1.5, W: 0, T: .3 }, 50, 62],
  ['The Long One', { V: .45, B: .6, L: 3.1, C: .9, W: .055, T: .42 }, 70, 84], ['The Pixie', { V: .3, B: .08, L: .62, C: -.75, W: 0, T: .5 }, 35, 46], ['The Big Wave', { V: .95, B: 1.0, L: 2.5, C: 1.9, W: .07, T: .4 }, 90, 98]];
const DYES = [['Tomato', '#f7b1c8', ['#d3221c', '#ff7a2f', '#8f0f2c', '#f4481f'], '#ffd9e2', '#c87a4e', '#1f5f4a', '#3d0a1c'], ['Midnight', '#f7a80c', ['#16246b', '#2f63e0', '#0b1238', '#1d3fae'], '#ffe2a0', '#f2c39c', '#c92a1c', '#0b1238'], ['Butter', '#1c7a57', ['#ffcf33', '#f58a1f', '#fff0a8', '#ffb51f'], '#8a3412', '#8b4c2d', '#f7b1c8', '#fff4cf'], ['Conker', '#8ccfe6', ['#8a3213', '#d06a28', '#431309', '#b04a1a'], '#ffe0b8', '#f0b791', '#e23c1e', '#431309'], ['Peony', '#c92a1c', ['#ff8fb8', '#ffd0dc', '#d92e78', '#ffb0cb'], '#8c0f3f', '#5a2a1b', '#f7a80c', '#fff0ea'], ['Silver', '#46329c', ['#e9e4f7', '#a79be6', '#ffffff', '#c9c0f0'], '#46329c', '#dc9b73', '#ff7a2f', '#ffffff']];
// strips from the skull outwards: [thickness, colour index]
const STRIPS = [[1.1, 2], [.7, 0], [.9, 1], [.45, 2], [1.0, 0], [.55, 3], [2.5, 0, 1], [.6, 1], [.9, 3], [.5, 2], [1.0, 1], [.8, 0]], sum = STRIPS.reduce((a, s) => a + s[0], 0), U = [0]; STRIPS.forEach((s) => U.push(U.at(-1) + s[0] / sum));
```

`U` holds the thirteen edges between the twelve strips, from 0 (skull) to 1 (outside). The strand colour and the lip colour per dye come from this function, which writes the variables on the page or on a poster:

```js
const V = (e, d) => { const [, bg, h, word, sk, cloth, ink] = DYES[d], o = { bg, ink, on: bg, word, skin: sk, cloth, strand: ['#3d0a1c', '#050a28', '#8a3a00', '#2a0a04', '#8c0f4f', '#46329c'][d], lip: d === 4 ? '#ff8fb8' : '#c4161c' }; h.forEach((c, i) => o['h' + i] = c); for (const k in o) e.style.setProperty('--' + k, o[k]); };
```

### 5.2 One line of hair (verbatim)

Every strip edge and every strand is the same curve at a different `u`. It starts on the hairline `HL`, goes over the crown and down to the back of the head in polar coordinates, then follows a hanging spine that bends by `C` and waves by `W`.

```js
const HL = [[.2, .42], [.42, .1], [.6, -.35], [.755, -.625]], hl = (u) => { const f = u * 3, i = min(2, f | 0), t = f - i; return [mix(HL[i][0], HL[i + 1][0], t), mix(HL[i][1], HL[i + 1][1], t)]; }, RIN = .17, A = 26, S = 34;
function line(u, p, wob) {
  const [hx, hy] = hl(u), a0 = Math.atan2(-hy, hx), h = hypot(hx, hy), pts = [], rout = (a) => 1.06 + p.V * ss(.35, 1.45, a) * ss(3.02, 1.7, a) + p.B * ss(1.2, 3, a);
  for (let i = 0; i <= A; i++) { const q = i / A, a = mix(a0, PI, q), r = mix(h, mix(RIN, rout(a), u), ss(0, .5, q)) + wob * u * sin(q * 5) * .5; pts.push([cos(a) * r, -sin(a) * r]); }
  const ro = rout(PI), w0 = (ro - RIN), uo = .5 + .5 * Math.tanh(p.C * 3), sx0 = -(RIN + uo * w0), off = (u - uo) * w0; let x = sx0, y = 0; const ds = p.L / S;
  for (let i = 1; i <= S; i++) { const t = i / S, th = p.C * t * t * (1.15 - .15 * t) + p.W * 5 * sin(t * p.L * 2.1) * ss(0, .3, t) + wob * 1.6 * t; x -= sin(th) * ds; y += cos(th) * ds; const w = off * (1 - p.T * ss(.1, 1, t)); pts.push([x - cos(th) * w, y - sin(th) * w]); }
  return pts; }
const smooth = (p) => { let d = `M${p[0][0].toFixed(3)} ${p[0][1].toFixed(3)}`; for (let i = 1; i < p.length - 1; i++) d += `Q${p[i][0].toFixed(3)} ${p[i][1].toFixed(3)} ${((p[i][0] + p[i + 1][0]) / 2).toFixed(3)} ${((p[i][1] + p[i + 1][1]) / 2).toFixed(3)}`; const e = p.at(-1); return d + `L${e[0].toFixed(3)} ${e[1].toFixed(3)}`; };
```

- `mix`, `cl` (clamp, 0 to 1 by default) and `ss(a, b, v)` (smoothstep) are the usual helpers.
- `rout(a)` is the outer silhouette: `V` pushes out the crown and `B` the back.
- `uo` puts the spine on the outer edge when the hair flicks out and on the inner edge when it curls under, so the ends always fan the right way.
- `wob` is the idle breathing.

### 5.3 Strips, strands, shine and the word (verbatim)

Each strip is a closed shape: its inner edge, a round end, and its outer edge back. On top go three single paths that hold hundreds of short strand lines: dark ones, pale ones, and short bright dashes across the crown and the lower curve for shine.

```js
const HASH = (n) => { const s = sin(n * 91.7) * 43758.5; return s - Math.floor(s); }, SUB = []; STRIPS.forEach((s, i) => { const n = Math.round(3 + s[0] * 5); for (let k = 1; k < n; k++) SUB.push([i, (k + HASH(i * 9 + k) * .7 - .35) / n, HASH(i * 31 + k)]); });
function shape(L) {
  const cut = (i, f, a, b, s) => { let d = ''; const A0 = L[i], B0 = L[i + 1]; const q = (k, j) => mix(A0[k][j], B0[k][j], f); d = 'M' + q(a, 0).toFixed(3) + ' ' + q(a, 1).toFixed(3); for (let k = a + 1; k < b; k++) d += 'Q' + q(k, 0).toFixed(3) + ' ' + q(k, 1).toFixed(3) + ' ' + ((q(k, 0) + q(k + 1, 0)) / 2).toFixed(3) + ' ' + ((q(k, 1) + q(k + 1, 1)) / 2).toFixed(3); return d; }; let D = '', W = '', S1 = '';
  if (fx > 1 || odd || !g) for (const [i, f, r] of SUB) { const a = (r * 5) | 0; if (r < .55) D += cut(i, f, a, r < .3 ? 60 : 60 - ((r * 40) % 7 | 0), 1); else W += cut(i, f, a + 2, 60 - ((r * 70) % 8 | 0), 1); const c = 11 + ((r * 97) % 5 | 0); S1 += cut(i, f, c, c + 5 + ((r * 53) % 5 | 0), 1); if (r > .4) S1 += cut(i, f, 37 + ((r * 61) % 5 | 0), 44 + ((r * 41) % 5 | 0), 1); } if (D) { dark.setAttribute('d', D); pale.setAttribute('d', W); shine.setAttribute('d', S1); }

  strips.forEach((el, i) => { const a = L[i], b = L[i + 1], n = a.length - 1, d1 = smooth(a), rb = b.slice().reverse(), r = hypot(a[n][0] - b[n][0], a[n][1] - b[n][1]) / 2; el.setAttribute('d', `${d1}A${r.toFixed(3)} ${r.toFixed(3)} 0 0 1 ${b[n][0].toFixed(3)} ${b[n][1].toFixed(3)}${smooth(rb).slice(1).replace(/^[^Q]*/, '')}Z`); });
  const k = STRIPS.findIndex((s) => s[2]), a = L[k], b = L[k + 1], top = a.map((p, i) => [mix(p[0], b[i][0], .26), mix(p[1], b[i][1], .26)]), sl = top.slice(8, 38); let len = 0; for (let i = 1; i < sl.length; i++) len += hypot(sl[i][0] - sl[i - 1][0], sl[i][1] - sl[i - 1][1]); let th = 9; for (let i = 12; i < 30; i++) th = min(th, hypot(a[i][0] - b[i][0], a[i][1] - b[i][1])); tp.setAttribute('d', smooth(sl.reverse())); txt.setAttribute('font-size', min(th * 1.02, len / 4.9).toFixed(3)); }
```

- The strips are 12 `path`s, filled and stroked (width .012) with `var(--h0)` to `var(--h3)`. After them, in order: dark strands (stroke `var(--strand)`, width .0065, opacity .3), pale strands (white, .0055, .26), shine (white, .009, .24), the wisps group, and the word.
- **The word.** `text` with `textPath` on an invisible path that runs 26% of the way into the marked strip, over the crown from back to front, `startOffset="51%"`, `text-anchor="middle"`, text "Bouffant", fill `var(--word)`. The size follows the narrowest part of the strip and the length of the path, so the name always fits.
- **Wisps.** 120 fine hairs along the hairline cover the join between the painted skin and the strips. They do not move:

```js
for (let i = 0; i < 120; i++) { const u = .02 + .97 * i / 119, r = HASH(i + 3), r2 = HASH(i + 77), [x, y] = hl(u), an = Math.atan2(-y, x), tx = -sin(an), ty = -cos(an), l = .09 + .11 * r, o = .004 + .02 * r2 * r2, sx = x + o, sy = y + o * .5, q = mk('path', { d: `M${sx.toFixed(3)} ${sy.toFixed(3)}q${(tx * l * .5 + .004).toFixed(3)} ${(ty * l * .5).toFixed(3)} ${(tx * l - .035 * r).toFixed(3)} ${(ty * l + .01).toFixed(3)}`, 'stroke-width': .0035 + .005 * HASH(i), opacity: .55 + .4 * r2 }, wisps); q.style.stroke = `var(--h${[2, 0, 2, 3, 0][i % 5]})`; }
```

### 5.4 Clothes, collar, ear and earring (verbatim)

The `svg` has these defs: a `clipPath#torso` with the same outline as the top below; `radialGradient#orb` (cx .4, cy .3, r .75: white at .35, transparent at .45, black at .42) for the earring; `filter#soft` (blur .07); and two horizontal fades, `#fold` (black .34 to 0, left to right) and `#fold2` (black .2 to 0, right to left).

```js
const F = $('face'), LIFT = { class: 'top', transform: 'translate(0 -.42)' }, low = mk('g', LIFT, F), top = mk('path', { d: 'M-1.5 4.8C-1.45 2.9 -1 2.35 -.5 2.16C-.25 2.3 .3 2.3 .56 2.18C1 2.4 1.5 2.9 1.62 4.8V5.4H-1.5Z' }, low), body = mk('g', { class: 'folds', 'clip-path': 'url(#torso)', fill: 'none', 'stroke-linecap': 'round' }, low);
mk('path', { d: 'M-1.6 1.9H.1V5.4H-1.6Z', fill: 'url(#fold)' }, body); mk('path', { d: 'M1.7 1.9H.7V5.4H1.7Z', fill: 'url(#fold2)' }, body); mk('path', { d: 'M-.95 2.9C-.75 3.5 -.72 4.2 -.78 4.9M1.0 2.8C1.1 3.5 1.1 4.2 1.04 4.9M-.35 2.5C-.1 2.72 .35 2.72 .6 2.45', stroke: '#000', 'stroke-width': .13, opacity: .13, filter: 'url(#soft)' }, body);
const IMG = { x: -.8, y: -.85, width: 2.1, height: 3.05 }, faces = SIT.map((h) => mk('image', { href: h, ...IMG }, F)), collar = mk('g', LIFT, F), band = mk('path', { d: 'M-.45 2.07C-.25 2.19 .3 2.21 .5 2.08C.56 2.14 .6 2.2 .62 2.26C.34 2.5 -.28 2.46 -.58 2.2C-.54 2.15 -.5 2.11 -.45 2.07Z' }, collar), ear = mk('g', {}, $('ear')), ears = EARS.map((h) => mk('image', { href: h, x: -.3, y: -.25, width: .5, height: .75 }, null)); $('ear').prepend(...ears); mk('path', { d: 'M-.58 2.2C-.28 2.46 .34 2.5 .62 2.26', fill: 'none', stroke: '#000', 'stroke-width': .022, opacity: .22 }, collar); mk('path', { d: 'M-.38 2.1C-.2 2.185 .25 2.2 .43 2.115', fill: 'none', stroke: '#000', 'stroke-width': .02, 'stroke-linecap': 'round', opacity: .22 }, collar);
const e1 = mk('circle', { cx: 0, cy: .02, r: .05 }, ear), e2 = mk('circle', { cx: 0, cy: .27, r: .2 }, ear); mk('circle', { cx: 0, cy: .27, r: .2, fill: 'url(#orb)' }, ear); mk('circle', { cx: 0, cy: .02, r: .05, fill: 'url(#orb)' }, ear); mk('ellipse', { cx: -.02, cy: .165, rx: .085, ry: .04, fill: '#fff', opacity: .55 }, ear);
```

- `mk(tag, attributes, parent)` creates an SVG element. `SIT` and `EARS` are the twelve pictures. The clothes, collar and both earring discs are filled with `var(--cloth)`.
- `LIFT` moves the clothes up by .42; the baked necks are shortened to match (section 6).
- The drawing order inside `#face` is clothes, the six faces on top of each other (only the chosen one at opacity 1), then the collar over the neck.

### 5.5 Movement (verbatim)

The hair is six springs. `tgt` is where the visitor has pulled it, `cur` is where it is. The last nine frames are kept, and outer strips use older ones, so a pull travels outwards through the hair.

```js
let fx = 2, calmN = 0, odd = 0; const gov = governor([0, 1, 2], 2, (l) => { fx = l; }); // 2: everything; 1: strands redraw every other frame; 0: also rests completely when nobody is pulling
function frame(now) { requestAnimationFrame(frame); const raw = now - t0, dt = min(.05, raw / 1000 || 0); if (scrollY > innerHeight) { t0 = now; return; } odd ^= 1;
  const busy = g || KEYS.some((k) => abs(vel[k]) > .004 || abs(tgt[k] - cur[k]) > .002) || (view && Object.entries(want()).some(([k, v]) => abs(v - view[k]) > .3)); calmN = busy ? 0 : calmN + 1;
  if (calmN > 12 && (still || !fx || odd)) return; // at rest: half rate, or not at all
  t0 = now; if (busy) gov.tick(raw); tick += dt; for (const k of KEYS) { if (still) { cur[k] = tgt[k]; continue; } for (let s = 0; s < 2; s++) { vel[k] += ((tgt[k] - cur[k]) * 130 - vel[k] * 9) * dt / 2; cur[k] += vel[k] * dt / 2; } } hist.unshift({ ...cur }); if (hist.length > 9) hist.pop(); frameUp(still ? 1 : 1 - Math.exp(-dt * 9)); draw(); }
```

```js
function draw() {
  const wob = still ? 0 : sin(tick * 1.3) * .018, at = (u) => hist[min(hist.length - 1, (u * 7) | 0)] || cur, L = U.map((u) => line(u, at(u), wob)); shape(L);
  ear.setAttribute('transform', `translate(-.01 .37) rotate(${(vel.B * -9 + vel.C * 5 + sin(tick * 1.7) * 2).toFixed(2)})`); }
```

- `fx` is the quality level (section 10). The first line of `frame` also decides whether anything is moving; a few frames after everything has settled, the drawing rests.
- `g` is the current pull, or null. `still` is reduced motion.
- The earring swings with the hair's speed. At load, `cur` starts as The Pixie and `tgt` as The Bouffant, so the hair grows into place as the page opens. That is the entrance animation.
- Changing the dye adds 2.5 to `vel.B` and 1.5 to `vel.V`; booking adds 3 and 5. So the hair bounces.

### 5.6 Placing her on the stage (verbatim)

`want()` returns the scale and the position of the ear. Taller, longer and wider hair makes the whole drawing smaller so that it fits, and she moves with it. `port` is the tall layout (section 9). `mode` is `look`, `when` or `booked`.

```js
function want() { const booked = mode === 'booked', H = booked ? H0 - BILL() : port ? H0 - $('side').offsetHeight - 42 : H0, z = cl(1.3 - .2 * cur.V - .05 * cur.L - .2 * max(0, cur.B - .95), .84, 1.3), r = (port ? min(W0 * .235, H * .17) : min(H * .235, W0 * .14)) * z; return { r, x: port ? W0 * .56 : booked ? W0 * .54 : min(W0 * .575, W0 - 344 - 1.25 * r), y: port ? cl((1.1 + cur.V) * r + 60, H * .38, H * .64) : cl((1.1 + cur.V) * r + 50, H * .43, H * .6) }; }
function frameUp(q = 1) { const t = want(); if (!view) view = t; for (const k in t) view[k] = mix(view[k], t[k], q); R = view.r; cx = view.x; cy = view.y; $('g').setAttribute('transform', `translate(${cx.toFixed(2)} ${cy.toFixed(2)}) scale(${R.toFixed(2)})`); }
```

## 6. The painted sitter

The faces and ears cannot travel with this prompt, but they are drawn entirely in code, so make them once and embed them. The generator is an SVG with a detailed profile outline, blurred shapes for shadow and light, a brow and lashes drawn hair by hair, glossy lips and film grain. Do not redraw it by eye; use this file.

### 6.1 The generator, `model.html` (verbatim)

Query: `d` = sitter 0 to 5, `px` = pixels per unit, `part` = `face` or `ear`. The first array gives each sitter's skin, eye shadow, lip and brow colours, in the same order as the dyes.

```html
<!doctype html><meta charset="utf-8"><style>body{margin:0;background:transparent}svg{display:block}</style><body><script>
// paints one sitter's head and neck; bake.mjs photographs it to a transparent picture
const Q = new URLSearchParams(location.search), D = +(Q.get('d') || 0), PX = +(Q.get('px') || 480);
const S = [['#c98058', '#1f6b55', '#b3202a', '#3a1a12'], ['#efc2a0', '#c8402c', '#c01f2b', '#2b1a18'], ['#8d5234', '#e58fae', '#a81f33', '#170b08'], ['#eab491', '#d9552f', '#bd2a24', '#3a1c10'], ['#63351f', '#e9a11f', '#d2557f', '#0f0604'], ['#d9a07b', '#ee7a3a', '#b82a2e', '#2a1a1a']][D], [skin, shade, lip, hair] = S;
const hex = (h) => [1, 3, 5].map((i) => parseInt(h.slice(i, i + 2), 16)), rgb = (a) => `rgb(${a.map((v) => Math.max(0, Math.min(255, v)) | 0)})`, mx = (a, b, t) => rgb(hex(a).map((v, i) => v + ((typeof b === 'string' ? hex(b) : b)[i] - v) * t)), lum = hex(skin).reduce((a, b) => a + b) / 765;
const dk = rgb(hex(skin).map((v, i) => v * [.72, .53, .46][i])), dk2 = rgb(hex(skin).map((v, i) => v * [.5, .31, .27][i])), lt = mx(skin, '#ffe9d2', lum > .55 ? .5 : .3), hi = mx(skin, '#fff4e6', lum > .55 ? .8 : .55), red = mx(skin, '#d8402f', .5);
const SK = 'M-.46 -.55 L.6 -.7 C.76 -.62 .885 -.44 .922 -.24 C.936 -.16 .934 -.08 .922 -.02 C.908 .04 .892 .07 .893 .115 C.898 .19 .96 .28 1.02 .365 C1.062 .425 1.118 .465 1.132 .505 C1.142 .548 1.108 .578 1.062 .584 C1.03 .588 .992 .592 .978 .615 C.97 .64 .985 .668 1.004 .69 C1.034 .71 1.062 .735 1.062 .762 C1.062 .785 1.03 .79 1.008 .802 C1.032 .812 1.056 .83 1.052 .86 C1.046 .898 .998 .912 .972 .942 C.952 .97 .968 1.0 .982 1.04 C.998 1.09 .996 1.15 .964 1.2 C.93 1.25 .87 1.274 .8 1.27 C.7 1.262 .58 1.235 .47 1.235 C.41 1.25 .385 1.32 .375 1.42 C.36 1.6 .375 1.85 .5 2.18 L-.46 2.18 C-.32 1.75 -.3 1.35 -.4 .95 C-.5 .7 -.7 .2 -.46 -.55 Z';
const B = (b, inner, o = 1, m = '') => `<g filter="url(#b${b})" opacity="${o}" ${m ? `style="mix-blend-mode:${m}"` : ''}>${inner}</g>`, P = (d, f, x = '') => `<path d="${d}" fill="${f}" ${x}/>`, L = (d, s, w, x = '') => `<path d="${d}" fill="none" stroke="${s}" stroke-width="${w}" stroke-linecap="round" stroke-linejoin="round" ${x}/>`, El = (x, y, a, b, f, r = 0, o = 1) => `<ellipse cx="${x}" cy="${y}" rx="${a}" ry="${b}" fill="${f}" opacity="${o}" transform="rotate(${r} ${x} ${y})"/>`;
let sd = 7; const rnd = () => (sd = (sd * 16807) % 2147483647) / 2147483647, bz = (p, t) => { const u = 1 - t; return [0, 1].map((k) => u * u * u * p[0][k] + 3 * u * u * t * p[1][k] + 3 * u * t * t * p[2][k] + t * t * t * p[3][k]); };
// brow: hair by hair, thick at the nose end, thin at the tail
let brow = ''; for (let i = 0; i < 210; i++) { const t = rnd(), c = bz([[.868, -.085], [.78, -.15], [.67, -.18], [.515, -.07]], t), th = .03 * (1 - t * .8) * (t < .08 ? t / .08 * .6 + .4 : 1), y = c[1] + (rnd() - .5) * 2 * th, l = .05 + .03 * rnd(), an = Math.PI + (t < .2 ? .62 - t * 1.6 : .36 - t * .8) + (rnd() - .5) * .25; brow += L(`M${c[0]} ${y}q${Math.cos(an) * l * .6} ${-Math.sin(an) * l * -.6 - .004} ${Math.cos(an) * l} ${Math.sin(an) * l}`, hair, .0035 + .0035 * rnd(), `opacity="${.3 + .4 * rnd()}"`); }
// lashes sweep out of the closed lid
let lash = ''; const LID = [[.6, .197], [.67, .252], [.77, .262], [.832, .206]]; for (let i = 0; i < 34; i++) { const t = (i + rnd() * .5) / 34, [x, y] = bz(LID, t), l = (.05 + .075 * Math.sin(.5 + t * 2.1)) * (.85 + .3 * rnd()), an = 2.0 - 1.62 * t + (rnd() - .5) * .16, dx = Math.cos(an) * l, dy = Math.sin(an) * l; lash += `<path d="M${x - .003} ${y}Q${x + dx * .35} ${y + dy * .95 + .012} ${x + dx} ${y + dy * .72}Q${x + dx * .35} ${y + dy * .95 + .004} ${x + .004} ${y}Z" fill="#120807"/>`; }
let pores = ''; for (let i = 0; i < 90; i++) { const t = rnd(), x = .42 + .5 * rnd(), y = .3 + .25 * rnd() + (rnd() < .2 ? .2 : 0); pores += El(x.toFixed(3), y.toFixed(3), .0025 + .003 * rnd(), .0025 + .002 * rnd(), dk2, 0, .12 + .2 * rnd()); }
const EAR = 'M.1 .09 C.135 -.04 .08 -.16 -.05 -.165 C-.19 -.165 -.245 -.04 -.215 .09 C-.195 .18 -.13 .23 -.105 .3 C-.085 .385 -.04 .42 .01 .405 C.06 .388 .062 .33 .07 .27 C.078 .2 .085 .15 .1 .09 Z';
const lips = `<g>${P('M.808 .806 C.86 .772 .93 .712 .99 .69 C1.03 .705 1.066 .735 1.064 .762 C1.062 .785 1.03 .79 1.004 .803 C.94 .8 .87 .8 .808 .806 Z', mx(lip, '#000000', .16))}${P('M.808 .806 C.87 .803 .94 .803 1.004 .803 C1.034 .812 1.058 .83 1.054 .86 C1.048 .9 .998 .913 .968 .925 C.91 .925 .85 .86 .808 .806 Z', lip)}<g clip-path="url(#cs)">${B(1, El(.99, .862, .035, .012, '#fff', -14, .6) + El(1.022, .738, .02, .009, '#fff', 40, .5))}${B(1, L('M.86 .85 C.9 .9 .95 .915 .99 .905', mx(lip, '#000', .5) || '#400', .02), .5)}</g>${B(0, [...Array(13)].map((_, i) => L(`M${.86 + i * .0145} ${.815}q${.004} .03 ${.004 + i * .0008} ${.05 + .035 * Math.sin(i / 4)}`, mx(lip, '#000000', .5), .003)).join(''), .35)}${L('M.822 .806 C.86 .798 .93 .806 1.004 .803', mx(lip, '#120204', .75), .0095)}${B(1, El(.79, .808, .022, .016, dk2, 0, .55))}</g>`;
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
${B(1, P('M.6 .195 C.625 .12 .7 .075 .78 .1 C.822 .125 .838 .165 .832 .205 C.77 .262 .67 .252 .6 .195 Z', lt), .42)}
${B(2, P('M.585 .19 C.63 .11 .74 .08 .84 .14 L.834 .21 C.77 .27 .66 .25 .585 .19 Z', shade), .75)}
${B(1, L('M.6 .195 C.67 .252 .77 .262 .832 .205', dk2, .03), .6, 'multiply')}
${B(2, El(.735, .155, .07, .022, '#fff', 6, 1), .2)}
${B(1, L('M.585 .15 C.64 .075 .75 .045 .845 .095', dk2, .011), .7, 'multiply')}
${B(1, L('M.6 .235 C.67 .295 .76 .305 .83 .255', dk2, .014), .35, 'multiply')}${B(2, L('M.62 .3 C.68 .335 .76 .34 .83 .3', hi, .02), .4)}
</g>
${L('M.592 .19 C.67 .252 .77 .262 .834 .204', '#140806', .012)}${L('M.592 .19 C.575 .178 .56 .165 .548 .147', '#140806', .008)}${lash}
<g clip-path="url(#cs)">${B(2, L('M.16 .5 C.3 .4 .4 .2 .46 .02 C.54 -.2 .62 -.42 .78 -.66', dk2, .06), .6, 'multiply')}${[1, 3].includes(D) ? pores : ''}${brow}<rect x="-1" y="-1" width="2.6" height="3.4" filter="url(#grain)" opacity=".09" style="mix-blend-mode:soft-light"/></g>${lips}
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

### 6.2 Baking

For each of the six sitters, photograph the page twice on a transparent background with a headless browser, at 480 pixels per unit and a 1008×1464 viewport:

- **face**: the whole 1008×1464 picture, which covers x -.8 to 1.3 and y -.85 to 2.2.
- **ear**: the crop x 240, y 288, width 240, height 360, which covers x -.3 to .2 and y -.25 to .5.

The face is painted with a long neck. Everything below the chin (y 1.27) is then squeezed row by row (hardly at all at the chin, most about two thirds of the way down), so the clothes can sit .42 higher. Run this in the page with the screenshot as `src`, `face` true or false and `P = 480`; it returns the finished WebP:

```js
async (src, face, P) => {
  const im = new Image(); im.src = 'data:image/png;base64,' + src; await im.decode(); const c = document.createElement('canvas'); c.width = im.width; c.height = im.height; const g = c.getContext('2d'), chin = (1.27 + .85) * P, len = .93 * P, f = (t) => t - .9 * t * t + .45 * t * t * t;
    if (!face) g.drawImage(im, 0, 0); else { g.drawImage(im, 0, 0, im.width, chin, 0, 0, im.width, chin); let t = 0; for (let y = Math.floor(chin); y < chin + len * f(1); y++) { while (f(t) * len < y - chin) t += .0005; const s = Math.min(im.height - 2, chin + t * len); g.drawImage(im, 0, s, im.width, 1, 0, y, im.width, 1); } } return c.toDataURL('image/webp', .86);
}
```

With Puppeteer: `setViewport({ width: 1008, height: 1464 })`, open `model.html?d=0&px=480&part=face`, `screenshot({ encoding: 'base64', type: 'png', omitBackground: true, clip })`, then `page.evaluate` the function above. The faces come out at 23 to 28 KB each and the ears at 16 to 21 KB. Put them in two arrays, `SIT` and `EARS`, as `data:image/webp;base64,…` strings.

### 6.3 If you cannot run a browser script

In order of preference (neither is in the reference):

1. Bake at load in the page itself. Put the generator in a function that returns the SVG text for a sitter and part, load it as an image from a Blob URL, draw it to a canvas at 480 pixels per unit, apply the squeeze above, and use the result as the `href`. Do the first sitter first and the other five when the browser is idle.
2. Leave the picture arrays empty and draw a plain profile in `#face` instead of the images: the generator's outline `SK` filled with `var(--skin)`, its two lip shapes filled with `var(--lip)`, and its closed-lid line in `#140806`. The two variables exist for each dye. Everything else on the page works without the pictures, but this is only a stand-in.

## 7. Interactions

### 7.1 Pulling the hair

- On `pointerdown` on `#hair`: work out where it was grabbed, in drawing units, and store the start position, the scale and a copy of `tgt`. Below y .1 it is the `tail`; above y -.55, or in front of x -.3, the `top`; otherwise the `back`. Capture the pointer, add `.drag` and `.pulled` to the body, and prevent the default. A one-finger `touchstart` on the hair is also prevented, so pulling never scrolls the page.
- On `pointermove`, with limits (verbatim):

```js
const LIM = { V: [.12, 2.05], B: [.05, 1.6], L: [.25, 3.4], C: [-1.7, 2.1] };
const dx = (e.clientX - g.px) / g.R, dy = (e.clientY - g.py) / g.R, s = g.s, set = (k, v) => tgt[k] = cl(v, ...LIM[k]); if (g.z === 'top') { set('V', s.V - dy * 1.7); set('B', s.B - dx * .45); } else if (g.z === 'back') { set('B', s.B - dx); set('V', s.V - dy * .7); } else { set('L', s.L + dy * 1.4 + abs(min(0, dx)) * .35); set('C', s.C - dx * .8); } tgt.T = .35 - .25 * ss(.7, .2, abs(tgt.C)); tgt.W = .055 * ss(2, 3, tgt.L); name();
```

- So the top moves the height, the back moves the width, and the ends move the length and the flick. Taper and waves follow from those.
- `name()` finds the nearest cut and updates the heading and price only when it changes:

```js
function name() { let b = 0, bd = 1e9; LOOKS.forEach((l, i) => { const p = l[1], d = ((tgt.V - p.V) / .8) ** 2 + ((tgt.B - p.B) / .6) ** 2 + ((tgt.L - p.L) / 1) ** 2 + ((tgt.C - p.C) / 1.2) ** 2; if (d < bd) { bd = d; b = i; } }); if (b !== lookI) { lookI = b; $('name').textContent = LOOKS[b][0]; $('cost').innerHTML = `<span>Cut and colour, </span>${LOOKS[b][2]} minutes, €${LOOKS[b][3]}`; } }
```

- Pulling the hair while the booking panel is open goes back to `look`, since the cut may change.

### 7.2 Posters

- Drawing a poster: set its palette, shape the hair to that cut with no wobble, and clone `#g`. Remove its transform, the clothes and collar (class `top`), all pictures except its own sitter's face and ear, and every `id`; give the word's path a new id (`tp0` to `tp6`) and point the text at it.
- The sitters are `WALL = [1, 2, 3, 4, 5, 0, 2]`, in the order of the cuts.
- `viewBox` is `-1.62 ${-top - .22} 3.06 ${top + 1.8}` with `top = 1.06 + V`. `preserveAspectRatio` is `xMaxYMid meet` for posters 0, 4 and 6 and `xMidYMid meet` for the rest; the svg has `overflow: visible`, so long hair runs off the poster.
- Give the earring its resting position, `translate(-.01 .37)`, when you create it. The posters are cloned before the first frame, so without it their earrings would hang from the middle of the ear.
- Clicking a poster closes any booking, puts the cut and its dye on the sitter, scrolls to the top (smooth unless reduced motion) and focuses the cut's name.

### 7.3 Booking

- Days: the first four open days starting three days from now, in `Europe/Brussels`, skipping Sunday, Monday, 25 December and 1 January.
- Starts: 09:30, 11:00, 12:30, 14:30, 16:00, 17:30 (570, 660, 750, 870, 960, 1050 minutes). A start is disabled if the cut would end after 18:30 (`aria-label` "{time}, too late for this cut") or if `(day of month + index * 2) % 5 === 0` ("{time}, taken"). Choosing a day clears the time.
- After each choice the chips are rebuilt and focus returns to the same chip. Day chips have an `aria-label` such as "Tue 29 December".
- "Book this hair" opens the panel and focuses its heading. "Change the hair" goes back and focuses the name. Booking fills the band, switches to `booked` and focuses the date. "Start over" clears the time and returns to The Bouffant, keeping the colour.

## 8. Motion summary

- The hair is live: springs of stiffness 130 and damping 9, in two half-steps per frame; idle breathing `sin(1.3 t) * .018`; an earring sway of `±2°`.
- The view eases to its place by `1 - exp(-9 dt)`.
- Colours blend over .6s and sitters over .5s. The band springs up in .7s. Posters tilt with an overshoot.
- There is no scroll-driven motion and no loader.

## 9. Responsive behaviour

**`(max-width: 599px), (max-aspect-ratio: 1/1)`** (the script's `port` is `width < 600 || width <= height` of the stage)

- She stands above a panel instead of beside it. The panel is `#stage::before`, a block of `--bg` as high as `#side` plus 42px. The script writes that to `--panel` (fallback 186px) whenever the size or mode changes, and the height animates over .5s. It hides the lower part of the drawing so the text stays readable.
- Header padding 18px, and its hint is hidden; `#pull` shows above the name instead, and is hidden while booking.
- `#side`: left and right 18px, bottom 20px, full width, gap 22px. `#look` is a grid `1fr auto` with the button on the right across both rows. Names are 34px. The price drops "Cut and colour, ".
- Swatches are 42px and spread across the width; they are hidden while booking.
- Booking: heading 28px; days 44px high on one line ("Tue 29"); times in six columns, gap 4px, 14px text, 1.5px borders; tighter margins (labels 11px 0 6px, row 14px).
- `#bill`: column, left-aligned, padding 22px 18px 20px, min-height 258px, heading 13.6vw.
- `#wall`: 18px padding, gap 10px, two columns, the heading across both (13vw). Posters are 3 / 4.5; the last one spans both columns and is square. Names are `clamp(18px, 5vw, 33px)`.
- `#visit`: padding 56px 18px 24px, one column.

**`(min-aspect-ratio: 1/1) and (max-height: 720px)`** (short, wide windows): tighter booking panel (labels 10px 0 5px, day chips 48px, chips 38px, row 12px), `#side` gap 16px and bottom 22px, buttons 12px 20px, h2 40px, the band's heading `min(5.7vw, 80px)`.

**`(max-height: 520px) and (min-aspect-ratio: 1/1)`** (a phone on its side)

- Stage min-height 300px. Header padding 14px 24px, and the hint is hidden. `#side`: right 24px, bottom 16px, gap 14px. h2 34px, the booking heading 24px, the price margin 6px 0 12px.
- Booking: labels 6px 0 4px, chips 34px high at 15px, day chips 40px, row 8px, buttons 10px 18px, links 6px 0.
- The band: min-height 120px, padding 16px 24px. The wall: four columns, gap 10px, 20px padding, posters 3 / 4 with 12.5px small text.

**`(hover: none)`**: the header links get 10px of extra touch area above and below (padding 10px 0, margin -10px 0).

On resize, and again when the fonts are ready, recompute the panel, the view and the drawing.

## 10. Performance

- The hair is geometry, not many elements: 12 strip paths, 3 strand paths and one text path are rewritten per drawn frame. Hundreds of strands share three `d` strings.
- Curves have 61 points each, and coordinates are written with three decimals. Strands interpolate between two strip edges, so no extra curves are computed.
- The frame loop does nothing once `scrollY > innerHeight`. Its time step is capped at .05 s.
- **Resting.** The hair is busy while it is being pulled, a spring is moving (velocity over .004 or more than .002 from its target) or the view is more than .3px from its place. After 12 quiet frames only the idle breathing is left, and it is drawn at half the frame rate. With reduced motion nothing is drawn at rest.
- **Quality governor.** Three levels, starting at the top. 2: everything. 1: while the hair is being pulled, the strand paths are redrawn only every other frame. 0: the same, and at rest nothing is drawn at all, so the breathing stops. Only busy frames are counted.
  - Measure the real time between frames. Skip the first 30 frames, any frame over 150 ms, and 12 frames after each change of level. Judge the average of every 40 frames.
  - Over 20.5 ms: go down one level, and rule out the level that was too slow and any above it, apart from the one second chance below.
  - Under 12.5 ms a level may go back up, but only to one that has not been too slow. Since this page starts at the top level, in practice this never happens.
  - Second chance: stutter while the page loads can cost a level the device could really hold, and on a 60 Hz screen the average never gets under 12.5 ms. So after four averages in a row under 17.6 ms, go up one level, never above the starting one. Each level gets this once; if it is too slow again, it stays ruled out.
  - Phones locked to 30 fps to save battery: if two steps down in a row each fail to make frames more than 7% shorter, and the average is between 30 and 36 ms, go back to the starting level and stop adjusting.
  - `?q=N` in the address holds level N (0 is the lowest; higher numbers are capped at the top level) and turns the governor off.
- Wisps, clothes and pictures are static. Posters are drawn once at load and never updated.
- The painting's blurs are baked into the pictures. Live SVG filters are used only for one fold in the clothes.
- The whole page is one file of about 390 KB.
- For testing, the reference sets `window.READY = 1` and `window.set = wear`, where `wear(cut, dye)` changes the hair.

## 11. Accessibility and honesty

- The drawing is `aria-hidden`; the cut's name and price are live text (`aria-live="polite"`).
- Pulling needs a pointer. The seven posters are buttons, so every cut can also be chosen from the keyboard, and the six dyes, the days and the times are buttons with `aria-pressed`.
- Focus moves with each step, the closed confirmation is `inert`, and hidden panels use `hidden`.
- `prefers-reduced-motion: reduce`: all CSS transitions are off, the hair jumps to its new shape without springs, breathing, bounce or entrance, the drawing rests once it has settled, and scrolling to the top is instant.
- Honesty: "This is a sample salon, so nothing was booked or sent." and the last line of the page stay. No data leaves the page, and no name or email is asked for.

## 12. Acceptance checklist

1. The page opens on flat pink with a woman in profile, eyes closed, facing right. Her hair springs up from a pixie into a huge red and orange bouffant with "Bouffant" written along one stripe.
2. The face is softly painted: green eye shadow, separate lashes, a brow of single hairs, glossy red lips, a detailed ear with a large round earring, and a green top with a collar.
3. The hair has twelve bold stripes in four colours with fine strands and a shine across the crown, and each stripe has a rounded end.
4. Pulling the crown up, the back out and the ends down each change the right part. The inner stripes react first and the outer ones follow, and it settles with a wobble.
5. The heading changes as you pull ("The Beehive", "The Long One", "The Pixie" …) with the right minutes and price.
6. The word stays on its stripe, readable and inside its edges, in every cut.
7. Each swatch changes hair, background, sitter, clothes and buttons together, with a small bounce. Text stays readable in all six.
8. However large the hair gets, it stays on the stage and clear of the panel on the right.
9. "Book this hair" shows four days and six starts, some of them struck through. The button reads "Book 11:00, €72" once a start is chosen.
10. Booking slides up a band with the date in large type and the demo notice, and the hair bounces. "Start over" returns to the start.
11. Seven posters in different colours hang on a dark wall, each with its own cut and sitter. They tilt on hover, and clicking one puts that cut and colour on her at the top.
12. On a 390px wide phone she stands above a flat panel with the name, price, button and swatches; the hair can be pulled without scrolling the page, and nothing overflows sideways.
13. In a 1280×700 window the booking panel fits without covering her face.
14. With reduced motion the hair changes shape at once and nothing bounces.
15. Left alone, the hair breathes gently, and the page uses little processing power while it does.
16. There are no console errors and no requests other than Google Fonts.
