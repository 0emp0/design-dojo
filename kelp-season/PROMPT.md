# Kelp Season ’27: recreation prompt

A one-page site for Kelp Season ’27, a fictional three-night music festival on a ferry pier. The lineup is a record collection: pick an act and its record slides out of the sleeve, the tonearm drops, and you can grab the vinyl and scratch it. All six tracks are synthesised in the browser. Live page: https://emp0-landing.vercel.app/services/web-design/kelp-season

Paste everything below the line into the model.

---

Build a single-page website for "Kelp Season ’27", a sample music festival site. Every value below comes from the reference build. Use them exactly; do not round, restyle or add features.

## 1. Deliverable and tech constraints

- One static file, `index.html`, with an inline `<style>` and one inline classic `<script>` at the end of `<body>` (not a module). No build step, no npm, no JavaScript libraries, no audio files and no image files.
- The only external request is Google Fonts. Everything you see and hear is made at runtime with CSS, SVG, Canvas 2D and Web Audio.
- `<html lang="en">`. Head, in order:
  - `<meta charset="utf-8">` and `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`.
  - Favicon, an inline SVG data URI: 24×24 viewBox, a circle `cx=12 cy=12 r=11` filled `#16130f` and a circle `cx=12 cy=12 r=4` filled `#ff8466` (a tiny record).
  - `<title>Kelp Season ’27</title>` (with a typographic apostrophe, as everywhere on the page).
  - `<meta name="description" content="Three nights of music on the North Harbour pier, 14 to 16 August 2027. A sample festival by Emp0.">`
  - Preconnects to `https://fonts.googleapis.com` and `https://fonts.gstatic.com` (crossorigin).
  - The font stylesheet (section 3).
- Browser features used: `OfflineAudioContext`, `AudioContext`, `AudioWorklet` (with a fallback), pointer events with capture, `IntersectionObserver`, `ResizeObserver`, conic gradients on canvas, variable fonts through `font-variation-settings`, and `overflow-x: clip`.

## 2. Concept

Kelp Season is three nights of music on an old ferry pier, 14–16 August 2027. The hero is split in two. On the left is the lineup: six act names in huge, condensed, outlined capitals. On the right is a turntable seen from above: a square sleeve, a black record sliding out of it, and a chrome tonearm.

Each act owns a colour, a sleeve motif and a track. Picking an act slides the current record back into its sleeve, changes the colour of the whole page, slides the new record out, drops the needle with a thump, and plays.

The signature interaction is the record itself. It is a physical platter with a speed: grab it and it follows your finger, drag it backwards and the music plays backwards, let go and the motor pulls it back to 33⅓ rpm. The audio's playback rate is the platter's angular velocity, always. While music plays, each letter of the current act's name is a band of the spectrum: it gets wider and heavier with the sound.

The page is flat, printed and warm: one saturated background colour, near-black ink, 1.5px rules and a fine paper grain. The only realistic objects are the record, the sleeve and the tonearm.

## 3. Art direction

### CSS custom properties (exact)

```css
:root {
  --bg: #ff8466;
  --ink: #16130f;
  --ink-2: rgba(22, 19, 15, 0.62);
  --ink-3: rgba(22, 19, 15, 0.38);
  --line: rgba(22, 19, 15, 0.22);
  --paper: #f4efe6;
  --display: "Anybody", "Arial Narrow", sans-serif;
  --sans: "Instrument Sans", system-ui, sans-serif;
}
```

- `--bg` is rewritten on `<html>` by JavaScript when an act is picked. `html` has `background: var(--bg)` with `transition: background-color .9s ease`, so the page changes colour smoothly. The `body` background is transparent.
- `--grain` is also set by JavaScript (see "Paper grain").
- The acts' colours are `#ff8466` (coral), `#a998ff` (violet), `#86d095` (green), `#ffbb3d` (amber), `#b7cdc2` (pale sage) and `#f5b0c2` (pink). The first is the default.

### Fonts

- URL: `https://fonts.googleapis.com/css2?family=Anybody:wdth,wght@50..150,100..900&family=Instrument+Sans:wght@400..600&display=swap`
- **Anybody** is a variable font with a width axis (50–150) and a weight axis (100–900). It is used for the wordmark, the act names, section titles, ticket days and prices. The width axis is what makes the letters breathe with the music, so load the variable range, not static cuts.
- **Instrument Sans** (400–600) is used for everything else.

### Type sizes

| Element | Size | Line height | Variation / weight |
|---|---|---|---|
| Wordmark | 22px, letter-spacing .01em, uppercase | inherited | weight 800, `"wdth" 120` |
| Act names | `clamp(38px, 6.7vw, 118px)`, letter-spacing -.005em, uppercase | .86 | `"wdth" 64, "wght" 760` |
| Section title | `clamp(44px, 7vw, 120px)`, uppercase | .85 | `"wdth" 70, "wght" 800` |
| Ticket day | `clamp(30px, 3.2vw, 52px)`, uppercase | .88 | `"wdth" 72, "wght" 800` |
| Ticket price | `clamp(26px, 2.4vw, 38px)` | 1 | `"wdth" 90, "wght" 700` |
| Body | 16px | 1.5 | 400 |
| Kicker | 15px, `--ink-2`, max-width 420px | 1.5 | 400 |
| Act meta | 13px, `--ink-3` | 1.3 | 400 |
| Dates, pills, hints, sub-lines | 14px | 1.5 | 400 or 500 |
| Footer | 13px, `--ink-2` | 1.5 | 400 |

### Base styles

- `* { box-sizing: border-box }`. `html { overflow-x: clip }`. `body { margin: 0; -webkit-font-smoothing: antialiased }`.
- Links inherit their colour. Buttons inherit font and colour, with no background, border or padding, and a pointer cursor.
- `:focus-visible`: 2px solid `--ink` outline, offset 3px, radius 4px.
- The page gutter is `clamp(16px, 3.6vw, 52px)` everywhere. All horizontal rules are `1.5px solid var(--ink)`.

### Paper grain

Draw a 180×180 canvas in which every pixel is `rgb(20, 20, 20)` with a random alpha from 0 to 30 (out of 255). Set `--grain` on `<html>` to `url(<its data URL>)`. A `body::before` shows it: `position: fixed; inset: 0; pointer-events: none; z-index: 50; background-size: 180px`. It lies over everything, including the record, and does not scroll.

## 4. Page structure (in DOM order)

### 4.1 Nav `header.nav`

- `position: relative` (it scrolls away), z-index 10, flex with space-between, gap 20px, padding `22px clamp(16px, 3.6vw, 52px)`.
- Left: `a.wordmark` "Kelp Season ’27", href `#`, no underline, no wrapping.
- Middle: `span.dates` "14–16 August · North Harbour pier" (14px, `--ink-2`, no wrapping).
- Right: `.nav-right`, flex with a 10px gap:
  - `button.pill.sound#sound` with `aria-pressed="true"`, containing `span.sound-dot#sound-dot` and `span.sound-label` "Sound".
  - `a.pill.solid` "Tickets", href `#tickets`.
- `.pill`: inline-flex, gap 8px, padding 9px 16px, radius 999px, 1.5px solid `--ink` border, 14px weight 500, transition background and colour .2s. On hover it fills with `--ink` and the text becomes `--bg`.
- `.pill.solid` is the reverse: filled by default, transparent with ink text on hover.
- `.sound-dot`: 8px circle in `currentColor` at opacity .35, or 1 when the button is pressed. Transition: opacity .2s, transform .08s. It pulses with the bass (section 6.5).

### 4.2 Hero `div.hero` (inside `<main>`)

- Grid, columns `minmax(0, 1fr) minmax(0, 1.08fr)`, gap `clamp(16px, 3vw, 48px)`, items centred, `min-height: calc(100svh - 84px)`, padding `0 clamp(16px, 3.6vw, 52px) clamp(24px, 5vh, 56px)`.

**Left, `div.lineup-wrap`:**

- `p.kicker`, margin `0 0 18px`: "Three nights of music on the old ferry pier. Pick an act to put their record on."
- `ol.lineup#lineup`, no list style, margin or padding. JavaScript adds one `<li>` per act, each with a `button.act`:
  - `data-i` is the index. `aria-label` is `{name}, {when}, {stage}. Play “{title}”`.
  - `span.name` holds one `<span>` per character of the upper-cased name; a space becomes a non-breaking space.
  - `span.meta` is `{when} · {stage}`.
- `.act`: flex, align start, gap 12px, full width, left-aligned, padding 1px 0.
- `.act .name` is outlined: `color: transparent; -webkit-text-stroke: 1.4px var(--ink)`, no wrapping, transition colour and stroke colour .35s. Each letter span is `inline-block` with `will-change: transform`.
- On hover the name fills with `rgba(22, 19, 15, .14)`. The current act (`.on`) is solid `--ink` with a transparent stroke.
- `.act .meta`: padding-top .5em, no wrapping, `--ink-3`; `--ink-2` when current or hovered (.3s).

**Right, `div.deck-col`:** a flex column with an 18px gap.

- `div.deck#deck`: relative, full width, `aspect-ratio: 1.58`, no text selection, no iOS callout. Children:
  1. `div.sleeve#sleeve`, z-index 2.
  2. `div.record#record`, z-index 1, so it emerges from *behind* the sleeve. It holds `canvas#disc` and `button.drop#drop` (`aria-label="Play"`).
  3. `svg.arm#arm`, `aria-hidden="true"`, z-index 3, `pointer-events: none`, overflow visible, `filter: drop-shadow(0 10px 10px rgba(22,19,15,.35))`.
- `div.now` below the deck: flex, gap 14px, padding-top 14px, a 1.5px ink top border. Children:
  1. `button.play#play` (`aria-label="Play"`): 44px circle, 1.5px ink border, a 14px icon in the middle, fills with ink on hover.
  2. `.now-text`: `#now-title` (weight 600, one line with an ellipsis) and `#now-sub` (14px, `--ink-2`).
  3. `.scratch-hint` "Grab the record to scratch" (14px, `--ink-2`, right-aligned).
- `now-title` is `{name} — “{title}”`, for example `Maré Ondine — “Low Water”`. `now-sub` is `{when} · {stage}`.
- Sleeve style: radius 3px, overflow hidden, background `--ink`, `transform: rotate(-1.2deg)`, and `box-shadow: 0 1px 0 rgba(255,255,255,.08) inset, 0 28px 50px -18px rgba(22,19,15,.55), 0 6px 14px rgba(22,19,15,.25)`. Artwork inside it cross-fades with `transition: opacity .35s ease`.
- Record style: circle, `touch-action: none`, cursor `grab` (`grabbing` while dragged), `box-shadow: 0 34px 60px -20px rgba(22,19,15,.6), 0 10px 18px rgba(22,19,15,.3)`, `transition: transform .55s cubic-bezier(.65,0,.35,1)`.
- `.drop` is the big play button on the label: centred, 30% of the record's width, circular, `--ink` background, `--bg` icon, `box-shadow: 0 6px 18px rgba(0,0,0,.35)`, transition transform .25s and opacity .3s. Its triangle is `viewBox 0 0 10 12`, path `M0 0 L10 6 L0 12 Z`, 34% of the button with a 6% left margin. Hover scales it to 1.06. `.gone` sets opacity 0, no pointer events and scale .8.

### 4.3 Tickets `section#tickets`

- Every `<section>` has padding `clamp(64px, 11vh, 120px) clamp(16px, 3.6vw, 52px)` and a 1.5px ink top border.
- `.sec-head`: flex, space-between, align end, gap 24px, wrapping, 36px bottom margin.
  - h2 "Tickets".
  - p (max-width 380px, `--ink-2`): "Day tickets cover everything on the pier that night. Weekend tickets include re-entry and the Sunday afternoon set."
- `.tickets#ticket-list`: 4 equal columns, gap `clamp(14px, 2vw, 28px)`. JavaScript adds 4 `a.ticket` elements (href `#tickets`, no underline, `aspect-ratio: 1`). Each one is a small record sleeve:

```html
<div class="disc"></div>
<div class="card">
  <svg class="art" viewBox="0 25 100 75" preserveAspectRatio="xMidYMid slice" aria-hidden="true">{motif in currentColor}</svg>
  <div><div class="day">{day}</div><div class="acts">{acts}</div></div>
  <div class="buy"><span class="price">{price}</span><span class="go">Buy</span></div>
</div>
```

- `.disc` sits behind the card: absolute, top and left 4%, 92% × 92%, circular, `background: radial-gradient(circle at 50% 50%, var(--bg) 0 15%, #111 15.5% 16.5%, #1b1b1b 17% 100%)`, `box-shadow: 0 10px 24px rgba(0,0,0,.3)`, `transition: transform .5s cubic-bezier(.3,.7,.2,1)`. Its `::after` draws grooves: `repeating-radial-gradient(circle, rgba(255,255,255,.04) 0 1px, transparent 1px 3px)`.
- On hover or keyboard focus the disc pops out of the top of the card: `translateY(-24%) rotate(50deg)`.
- `.card`: absolute, inset 0, `--ink` background, `--paper` text, radius 3px, padding `clamp(14px, 1.6vw, 22px)`, flex column with space-between, `box-shadow: 0 20px 40px -18px rgba(22,19,15,.6)`. Its direct `div` children are `position: relative`, so they sit over the art.
- `.art`: absolute, left and right 0, top 24%, bottom 20%, 100% wide, 56% high, colour `--bg`, opacity .92. The art and the day name both transition `color .9s`, so they follow the theme.
- `.acts`: 14px, `rgba(244,239,230,.7)`, 8px top margin. `.buy`: flex, space-between, align end. `.go`: 14px, padding 7px 13px, a pill with a 1.5px `rgba(244,239,230,.5)` border; on ticket hover it fills with `--paper` and its text turns `--ink`.

### 4.4 Info (a second `<section>`, no id)

`.info` is 3 equal columns with a `clamp(20px, 3vw, 48px)` gap. Each has an h3 (15px, weight 600, 12px top padding, 1.5px ink top border, 10px bottom margin) and a p (`--ink-2`, max-width 360px):

1. **Where:** "North Harbour, on the old ferry pier. It's a twelve-minute walk from Central station, and there's no parking on site."
2. **When:** "Gates open at 17:00 each day. Music runs until 02:00 on Friday and Saturday, and until 23:30 on Sunday."
3. **Good to know:** "18 and over, with ID checked at the gate. The pier is step-free, and there's a quiet area next to the lighthouse."

### 4.5 Footer

- Flex, space-between, gap 20px, wrapping, padding `26px clamp(16px, 3.6vw, 52px) 36px`, 1.5px ink top border.
- Span: "Kelp Season is a sample festival. Emp0 made this site to show our web design work; the acts and tickets are not real, and the music is generated in your browser."
- Link: "Made by Emp0" to `https://emp0.com`.

### 4.6 Data (verbatim)

```js
const ACTS = [
  { name: 'Maré Ondine', title: 'Low Water', when: 'Fri 23:10', stage: 'Harbour stage', day: 'fri', color: '#ff8466', motif: 'waves', track: 'house' },
  { name: 'Teodora Vale', title: 'Night Ferry', when: 'Fri 21:20', stage: 'Pier tent', day: 'fri', color: '#a998ff', motif: 'grid', track: 'techno' },
  { name: 'Saltmarsh Hi-Fi', title: 'Breakwater', when: 'Sat 22:00', stage: 'Dub yard', day: 'sat', color: '#86d095', motif: 'speakers', track: 'dub' },
  { name: 'Okra Sun', title: 'Copper Coast', when: 'Sat 19:45', stage: 'Harbour stage', day: 'sat', color: '#ffbb3d', motif: 'sun', track: 'afro' },
  { name: 'Hollow Pines', title: 'Fog Signal', when: 'Sun 20:30', stage: 'Lighthouse tent', day: 'sun', color: '#b7cdc2', motif: 'pines', track: 'ambient' },
  { name: 'Static Tern', title: 'Tape Hiss', when: 'Sun 18:00', stage: 'Lighthouse tent', day: 'sun', color: '#f5b0c2', motif: 'lines', track: 'lofi' },
];
const TICKETS = [
  { day: 'Friday', key: 'fri', price: '€48', motif: 'waves' },
  { day: 'Saturday', key: 'sat', price: '€48', motif: 'sun' },
  { day: 'Sunday', key: 'sun', price: '€39', motif: 'pines' },
  { day: 'Weekend', key: 'all', price: '€115', motif: 'speakers' },
];
```

- A day ticket's `.acts` line lists that day's act names joined with ", ". The weekend ticket says "All three nights, every stage".

## 5. Deck, artwork and audio spec

### 5.1 Deck geometry

`layoutDeck()` runs at boot and whenever the deck changes size. All positions follow from the deck's width `W`:

- `H = W / 1.58`, record diameter `D = 0.82 * H`, radius `R = D / 2`, `top = (H - D) / 2`, `dpr = min(devicePixelRatio, 2)`.
- Sleeve: left 0, `top`, D × D. Record: left `0.62 * H`, same `top`, D × D. The sleeve therefore covers the left part of the record. The record's centre is `cx = 0.62*H + R`, `cy = H / 2`.
- The disc canvas has a backing size of `round(D * dpr)` squared.
- Tonearm pivot: `(W - 0.07*H, 0.07*H)`, off the record's top right.
- The stylus lands at 62% of the radius, slightly above the centre line: `pr = 0.62*R`, `pa = -0.18` rad, giving `play = (cx + pr*cos(pa), cy + pr*sin(pa))`.
- With `v = play - pivot`: arm length `L = hypot(v)`, playing angle `armPlay = atan2(-v.x, v.y)` in degrees, parked angle `armPark = armPlay - 26`.
- Then redraw the arm and rebuild the disc.

When the deck is resized, keep the arm's offset from its current target angle, so it does not jump.

### 5.2 Tonearm (SVG)

The SVG's viewBox is `0 0 W H`. The arm is drawn hanging straight down from the pivot, and the group `#arm-g` is rotated about the pivot with a CSS transform. `s` is `H`, `L` is the arm length and `INK` is `#16130f`.

```js
const { H, armLen: L, pivot } = G, s = H;
armSvg.setAttribute('viewBox', `0 0 ${G.W} ${G.H}`);
armSvg.innerHTML = `
  <defs>
    <linearGradient id="chrome" x1="0" x2="1" y1="0" y2="0">
      <stop offset="0" stop-color="#8d8b86"/><stop offset=".35" stop-color="#f7f5f0"/><stop offset=".6" stop-color="#c9c6bf"/><stop offset="1" stop-color="#77756f"/>
    </linearGradient>
    <radialGradient id="base" cx=".4" cy=".35" r=".7">
      <stop offset="0" stop-color="#f4f2ec"/><stop offset=".6" stop-color="#b5b2ab"/><stop offset="1" stop-color="#6e6c66"/>
    </radialGradient>
  </defs>
  <circle cx="${pivot.x}" cy="${pivot.y}" r="${0.075 * s}" fill="${INK}" opacity=".9"/>
  <g id="arm-g" style="transform-origin:${pivot.x}px ${pivot.y}px">
    <rect x="${pivot.x - 0.032 * s}" y="${pivot.y - 0.15 * s}" width="${0.064 * s}" height="${0.075 * s}" rx="${0.012 * s}" fill="#24211d"/>
    <rect x="${pivot.x - 0.032 * s}" y="${pivot.y - 0.15 * s}" width="${0.064 * s}" height="${0.012 * s}" rx="${0.006 * s}" fill="#4a4640"/>
    <rect x="${pivot.x - 0.0075 * s}" y="${pivot.y - 0.08 * s}" width="${0.015 * s}" height="${L - 0.02 * s}" rx="${0.0075 * s}" fill="url(#chrome)"/>
    <circle cx="${pivot.x}" cy="${pivot.y}" r="${0.045 * s}" fill="url(#base)"/>
    <circle cx="${pivot.x}" cy="${pivot.y}" r="${0.016 * s}" fill="#3a3732"/>
    <g transform="rotate(18 ${pivot.x} ${pivot.y + L})">
      <rect x="${pivot.x - 0.022 * s}" y="${pivot.y + L - 0.085 * s}" width="${0.044 * s}" height="${0.095 * s}" rx="${0.006 * s}" fill="#24211d"/>
      <rect x="${pivot.x - 0.016 * s}" y="${pivot.y + L - 0.035 * s}" width="${0.032 * s}" height="${0.04 * s}" rx="${0.004 * s}" fill="#efe9dc"/>
      <rect x="${pivot.x + 0.02 * s}" y="${pivot.y + L - 0.08 * s}" width="${0.03 * s}" height="${0.008 * s}" rx="${0.004 * s}" fill="url(#chrome)"/>
    </g>
  </g>`;
G.armG = armSvg.querySelector('#arm-g');
```

### 5.3 The record (two canvases, painted once per act or resize)

`S` is the canvas size, `R = S/2`, and the label radius is `lr = 0.34 * R`. Random numbers come from the seeded generator in 5.6 with seed `actIndex * 13 + 1`.

Paint it on an offscreen canvas, with the origin at the centre:

1. A full disc filled `#0c0c0d`.
2. Fine grooves: circles from `r = lr * 1.12` while `r < R * 0.965`, step `1.15 * dpr`, stroke `rgba(255,255,255, 0.012 + rnd()*0.022)`, line width `0.6 * dpr`.
3. Gaps between songs at 0.55, 0.67, 0.79 and 0.9 of R: a `rgba(0,0,0,0.9)` circle of line width `2.6 * dpr`, then a `rgba(255,255,255,0.05)` circle at `+1.6 * dpr`, line width `0.8 * dpr`.
4. An edge highlight at `0.99 * R`: `rgba(255,255,255,0.08)`, line width `1.5 * dpr`.
5. The label: a disc of radius `lr` in the act's colour, with a `rgba(22,19,15,.25)` ring at `0.97 * lr`, line width `1 * dpr`.
6. Text in ink, centred:
   - The name in capitals, one word per line, `800 {size}px Anybody` with `fontStretch = 'condensed'` where supported. `size` starts at `lr * 0.3` and shrinks so that the widest word fits in `lr * 1.25`. Lines are centred on `y = -0.3 * lr`, spaced `size * 0.92`.
   - `“{title}”` in 500 Instrument Sans at `lr * 0.11`, at `y = 0.22 * lr`.
   - Two lines set around the rim at radius `0.84 * lr`, 600 Instrument Sans at `lr * 0.085`. Top: `KELP SEASON ’27  ·  SIDE A  ·  {WHEN}`. Bottom, reading left to right: `33⅓ RPM  ·  STEREO  ·  {STAGE}`. There are two spaces on each side of the dots.
7. The spindle: a `#e9e4da` disc of radius `0.07 * lr`, then a `#9b978f` disc of `0.045 * lr`.

The rim text places each character by its measured width:

```js
function arcText(x, text, r, bottom) {
  const chars = [...text], ws = chars.map((ch) => x.measureText(ch).width), total = ws.reduce((a, b) => a + b, 0);
  let acc = 0;
  for (let i = 0; i < chars.length; i++) {
    const mid = (acc + ws[i] / 2) / r;
    const a = bottom ? Math.PI / 2 + total / (2 * r) - mid : -Math.PI / 2 - total / (2 * r) + mid;
    x.save(); x.rotate(a); x.translate(r, 0); x.rotate(bottom ? -Math.PI / 2 : Math.PI / 2); x.fillText(chars[i], 0, 0); x.restore();
    acc += ws[i];
  }
}
```

**The light on the grooves** is a second offscreen canvas that never turns: two bright opposite wedges and two faint ones, broken up by the grooves. It is what makes the disc look like vinyl. `rnd` is the same generator, carried on from the grooves above.

```js
const s = document.createElement('canvas'); s.width = s.height = S;
const y = s.getContext('2d');
y.translate(R, R);
const g = y.createConicGradient(-0.85, 0, 0);
const wedge = (at, w, a) => { g.addColorStop(Math.max(0, at - w), 'rgba(255,255,255,0)'); g.addColorStop(at, `rgba(255,255,255,${a})`); g.addColorStop(Math.min(1, at + w), 'rgba(255,255,255,0)'); };
g.addColorStop(0, 'rgba(255,255,255,0)');
wedge(0.06, 0.05, 0.34); wedge(0.56, 0.05, 0.26); wedge(0.31, 0.12, 0.05); wedge(0.81, 0.12, 0.04);
g.addColorStop(1, 'rgba(255,255,255,0)');
y.fillStyle = g;
y.beginPath(); y.arc(0, 0, R * 0.985, 0, Math.PI * 2); y.arc(0, 0, lr * 1.04, 0, Math.PI * 2, true); y.fill();
// the grooves go on a layer of their own first: 'destination-in' keeps only what one drawing covers
const gc = document.createElement('canvas'); gc.width = gc.height = S;
const q = gc.getContext('2d'); q.translate(R, R);
for (let r = lr * 1.04; r < R * 0.985; r += 1.3 * G.dpr) {
  q.beginPath(); q.arc(0, 0, r, 0, Math.PI * 2);
  q.strokeStyle = `rgba(0,0,0,${0.45 + rnd() * 0.55})`; q.lineWidth = 1.3 * G.dpr; q.stroke();
}
y.globalCompositeOperation = 'destination-in'; y.drawImage(gc, -R, -R);
```

Stroke all the grooves on their own canvas and apply it once. `destination-in` clears everything a drawing does not cover, so applying it groove by groove would erase the whole layer.

**Drawing a frame:** clear, draw the rotating layer turned by the platter angle, then draw the light over it unrotated with `globalCompositeOperation = 'lighter'`, and go back to `source-over`.

### 5.4 Sleeve motifs

Each motif is a function from a colour to SVG markup in a 100×100 space. The tickets use the same functions with `currentColor`.

```js
const MOTIFS = {
  waves(c) { let p = ''; for (let i = 0; i < 9; i++) { const y = 34 + i * 6.5; p += `<path d="M-5 ${y} Q 7.5 ${y - 5} 20 ${y} T 45 ${y} T 70 ${y} T 95 ${y} T 120 ${y}" fill="none" stroke="${c}" stroke-width="${1.6 - i * 0.1}" opacity="${1 - i * 0.08}"/>`; } return p; },
  grid(c) { let p = ''; for (let i = 0; i < 10; i++) for (let j = 0; j < 10; j++) p += `<circle cx="${8 + i * 9.4}" cy="${30 + j * 7}" r="${0.6 + ((i + j) % 4 === 0 ? 1.4 : 0.3)}" fill="${c}" opacity="${0.35 + (j / 14)}"/>`; return p + `<circle cx="70" cy="40" r="15" fill="none" stroke="${c}" stroke-width="1.6"/><line x1="0" y1="96" x2="100" y2="58" stroke="${c}" stroke-width="1.6"/>`; },
  speakers(c) { let p = ''; for (let i = 0; i < 2; i++) for (let j = 0; j < 3; j++) { const x = 30 + i * 40, y = 32 + j * 22; p += `<circle cx="${x}" cy="${y}" r="10" fill="none" stroke="${c}" stroke-width="1.5"/><circle cx="${x}" cy="${y}" r="5.5" fill="none" stroke="${c}" stroke-width="1"/><circle cx="${x}" cy="${y}" r="2" fill="${c}"/>`; } return p; },
  sun(c) { let p = `<circle cx="50" cy="100" r="30" fill="${c}"/>`; for (let i = 0; i < 19; i++) { const a = Math.PI + (i / 18) * Math.PI; p += `<line x1="${50 + Math.cos(a) * 36}" y1="${100 + Math.sin(a) * 36}" x2="${50 + Math.cos(a) * 70}" y2="${100 + Math.sin(a) * 70}" stroke="${c}" stroke-width="1.4"/>`; } return p; },
  pines(c) { let p = ''; const xs = [12, 26, 40, 54, 68, 82, 94]; xs.forEach((x, i) => { const h = 34 + ((i * 7) % 5) * 6; p += `<path d="M${x} ${96 - h} L${x - 8} 96 L${x + 8} 96 Z" fill="none" stroke="${c}" stroke-width="1.3"/>`; }); for (let i = 0; i < 6; i++) p += `<rect x="0" y="${60 + i * 6}" width="100" height="2.4" fill="#16130f" opacity="${0.5 + i * 0.08}"/>`; return p; },
  lines(c) { let p = ''; for (let i = 0; i < 26; i++) { const y = 30 + i * 2.6, gap = 30 + Math.sin(i * 1.7) * 18; p += `<line x1="0" y1="${y}" x2="${gap}" y2="${y}" stroke="${c}" stroke-width="1"/><line x1="${gap + 6 + (i % 3) * 3}" y1="${y}" x2="100" y2="${y}" stroke="${c}" stroke-width="1"/>`; } return p; },
};
function sleeveSVG(A) {
  return `<svg viewBox="0 0 100 100" preserveAspectRatio="none" class="art">
    <rect width="100" height="100" fill="${INK}"/>
    ${MOTIFS[A.motif](A.color)}
    <circle cx="50" cy="50" r="41" fill="none" stroke="#fff" stroke-opacity=".05" stroke-width="2.5"/>
    <text x="7" y="13" font-family="Anybody" font-weight="800" font-size="8.2" style="font-stretch:70%" fill="${A.color}">${A.name.toUpperCase()}</text>
    <text x="7" y="20" font-family="Instrument Sans" font-size="3.6" fill="#f4efe6" opacity=".75">${A.title}</text>
    <text x="93" y="8.5" text-anchor="end" font-family="Instrument Sans" font-size="2.8" fill="#f4efe6" opacity=".5">KS27–0${ACTS.indexOf(A) + 1}</text>
    <rect x=".4" y=".4" width="99.2" height="99.2" fill="none" stroke="#fff" stroke-opacity=".08" stroke-width=".8"/>
  </svg>`;
}
```

- Note the sleeve's `preserveAspectRatio="none"` and the catalogue numbers `KS27–01` to `KS27–06`.
- When the act changes, insert the new SVG at opacity 0, fade it in and the old one out on the next frame, and remove the old one after 400 ms.

### 5.5 Audio architecture

There are two separate halves:

1. **Rendering.** Each track is a short piece of code that schedules oscillators and noise on an `OfflineAudioContext` (2 channels, 44,100 Hz) and renders one seamless loop of 8 bars. The result is two `Float32Array`s, kept in memory.
2. **Playing.** A live `AudioContext`, created on the first user gesture, plays the loop through a custom worklet whose `rate` can be anything from -12 to 12, including negative.

**Live graph:**

- `ScratchPlayer` worklet → `needle` gain (0 when the needle is up) → `master` gain (0.9, or 0 when muted) → destination.
- `needle` also feeds an `AnalyserNode` (`fftSize` 1024, `smoothingTimeConstant` 0.5). It is tapped before `master`, so the letters still move when the sound is muted.
- Surface noise: a looping 4-second mono buffer of quiet hiss, `(random*2-1) * 0.006`, plus a click with probability 0.00035 per sample, `(random*2-1) * 0.55`. It goes through a 5,200 Hz lowpass and a `crackle` gain into `master`.
- Create the context with `latencyHint: 'interactive'`. If `navigator.audioSession` exists, set its type to `'playback'`, so that it plays with an iPhone's silent switch on.
- `srScale = 44100 / actx.sampleRate`. Multiply the rate by it so pitch is right on any device.
- If anything throws, log a warning and carry on silently. The record still turns.

The worklet, loaded from a Blob URL:

```js
class ScratchPlayer extends AudioWorkletProcessor {
  static get parameterDescriptors() { return [{ name: 'rate', defaultValue: 0, minValue: -12, maxValue: 12, automationRate: 'a-rate' }]; }
  constructor() {
    super(); this.L = null; this.R = null; this.pos = 0; this.n = 0;
    this.port.onmessage = (e) => { const d = e.data; if (d.type === 'load') { this.L = d.L; this.R = d.R; this.n = d.L.length; this.pos = d.pos || 0; } };
  }
  process(_, outputs, params) {
    const out = outputs[0], oL = out[0], oR = out[1] || out[0], rate = params.rate;
    if (!this.L) return true;
    const L = this.L, R = this.R, n = this.n;
    for (let i = 0; i < oL.length; i++) {
      this.pos += rate.length > 1 ? rate[i] : rate[0];
      if (this.pos >= n) this.pos -= n; else if (this.pos < 0) this.pos += n;
      const i0 = this.pos | 0, f = this.pos - i0, i1 = i0 + 1 === n ? 0 : i0 + 1;
      oL[i] = L[i0] + (L[i1] - L[i0]) * f;
      oR[i] = R[i0] + (R[i1] - R[i0]) * f;
    }
    return true;
  }
}
registerProcessor('scratch-player', ScratchPlayer);
```

**Fallback without AudioWorklet** (for example over plain http): put the loop in a looping `AudioBufferSourceNode` connected to `needle`, and set `playbackRate` to `max(0.001, |rate|)`. Scratching then works forwards only.

**Rate:** set with `setTargetAtTime(rate, now, 0.012)`, so a scratch is smooth but immediate.

**Needle drop ("thump"):** a 0.2-second noise burst with envelope `(1 - i/n)^6`, through a 180 Hz lowpass and a gain of 1.4, into `master`.

**Needle gain:** cancel scheduled values, then `setTargetAtTime(1, now, 0.01)` for down or `setTargetAtTime(0, now, 0.02)` for up.

### 5.6 The synth kit

The exact sound depends on these functions, so use them as they are. `T` is a "studio": the offline context plus its master chain, reverb, ping-pong delay, noise buffer and seeded random generator.

```js
const SR = 44100;
const mtof = (m) => 440 * Math.pow(2, (m - 69) / 12);
function seeded(a) { return () => { a |= 0; a = a + 0x6D2B79F5 | 0; let t = Math.imul(a ^ a >>> 15, 1 | a); t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t; return ((t ^ t >>> 14) >>> 0) / 4294967296; }; }

function impulse(c, secs) {
  const len = Math.floor(c.sampleRate * secs), b = c.createBuffer(2, len, c.sampleRate);
  for (let ch = 0; ch < 2; ch++) {
    const d = b.getChannelData(ch);
    for (let i = 0; i < len; i++) d[i] = (Math.random() * 2 - 1) * Math.pow(1 - i / len, 3.4) * Math.min(1, i / (c.sampleRate * 0.012));
  }
  return b;
}
function makeStudio(c, o) {
  const noise = c.createBuffer(1, c.sampleRate, c.sampleRate);
  const nd = noise.getChannelData(0);
  for (let i = 0; i < nd.length; i++) nd[i] = Math.random() * 2 - 1;
  const master = c.createGain(); master.gain.value = 0.75;
  const comp = c.createDynamicsCompressor();
  comp.threshold.value = -14; comp.knee.value = 10; comp.ratio.value = 3.5; comp.attack.value = 0.006; comp.release.value = 0.16;
  let tail = master;
  if (o.lowpass) { const lp = c.createBiquadFilter(); lp.type = 'lowpass'; lp.frequency.value = o.lowpass; lp.Q.value = 0.4; master.connect(lp); tail = lp; }
  tail.connect(comp).connect(c.destination);
  const verb = c.createConvolver(); verb.buffer = impulse(c, o.verbTime ?? 2.2);
  const verbIn = c.createGain(); verbIn.gain.value = o.verbLevel ?? 0.9;
  verbIn.connect(verb).connect(master);
  const beat = 60 / o.bpm;
  const dIn = c.createGain(), dhp = c.createBiquadFilter(), dlp = c.createBiquadFilter();
  dhp.type = 'highpass'; dhp.frequency.value = 280; dlp.type = 'lowpass'; dlp.frequency.value = o.delayLP ?? 2600;
  const dL = c.createDelay(4), dR = c.createDelay(4), fb = c.createGain();
  dL.delayTime.value = dR.delayTime.value = (o.delayBeats ?? 0.75) * beat;
  fb.gain.value = o.feedback ?? 0.4;
  dIn.connect(dhp).connect(dL); dL.connect(dlp).connect(dR); dR.connect(fb).connect(dL);
  const pl = c.createStereoPanner(), pr = c.createStereoPanner(); pl.pan.value = -0.65; pr.pan.value = 0.65;
  dL.connect(pl).connect(master); dR.connect(pr).connect(master);
  return { c, noise, master, verb: verbIn, delay: dIn, beat, rnd: seeded(o.seed ?? 7), strips: new Map() };
}
function route(T, node, { gain = 1, pan = 0, verb = 0, delay = 0 } = {}) {
  // one channel strip per gain/pan/send combination, shared by every note that uses it
  const key = `${gain.toFixed(3)}|${pan.toFixed(2)}|${verb.toFixed(2)}|${delay.toFixed(2)}`;
  let strip = T.strips.get(key);
  if (!strip) {
    const c = T.c, g = c.createGain(), p = c.createStereoPanner();
    g.gain.value = gain; p.pan.value = pan;
    g.connect(p).connect(T.master);
    if (verb) { const v = c.createGain(); v.gain.value = verb; p.connect(v).connect(T.verb); }
    if (delay) { const d = c.createGain(); d.gain.value = delay; p.connect(d).connect(T.delay); }
    strip = g; T.strips.set(key, strip);
  }
  node.connect(strip);
}
function kick(T, t, { gain = 0.95, f0 = 150, f1 = 46, dec = 0.42, pt = 0.09, verb = 0 } = {}) {
  const c = T.c, o = c.createOscillator(), g = c.createGain();
  o.frequency.setValueAtTime(f0, t); o.frequency.exponentialRampToValueAtTime(f1, t + pt);
  g.gain.setValueAtTime(0.0001, t); g.gain.linearRampToValueAtTime(1, t + 0.003); g.gain.exponentialRampToValueAtTime(0.0001, t + dec);
  o.connect(g); route(T, g, { gain, verb }); o.start(t); o.stop(t + dec + 0.02);
  noiseHit(T, t, { f: 3500, dec: 0.012, gain: gain * 0.22 });
}
function noiseHit(T, t, { type = 'highpass', f = 8000, q = 0.7, dec = 0.05, gain = 0.2, pan = 0, verb = 0, delay = 0, att = 0.001 } = {}) {
  const c = T.c, n = c.createBufferSource(), fl = c.createBiquadFilter(), g = c.createGain();
  n.buffer = T.noise; fl.type = type; fl.frequency.value = f; fl.Q.value = q;
  g.gain.setValueAtTime(0.0001, t); g.gain.linearRampToValueAtTime(1, t + att); g.gain.exponentialRampToValueAtTime(0.0001, t + att + dec);
  n.connect(fl).connect(g); route(T, g, { gain, pan, verb, delay });
  n.start(t, T.rnd() * 0.7); n.stop(t + att + dec + 0.03);
}
const hat = (T, t, o = {}) => noiseHit(T, t, { f: 8200, dec: 0.032, gain: 0.11, ...o });
const openHat = (T, t, o = {}) => noiseHit(T, t, { f: 7200, dec: 0.2, gain: 0.08, ...o });
const shaker = (T, t, o = {}) => noiseHit(T, t, { type: 'bandpass', f: 6500, q: 1.1, att: 0.014, dec: 0.05, gain: 0.12, ...o });
function clap(T, t, { gain = 0.32, verb = 0.22 } = {}) {
  [[0, 0.6, 0.01], [0.011, 0.8, 0.01], [0.023, 1, 0.17]].forEach(([dt, a, d]) => noiseHit(T, t + dt, { type: 'bandpass', f: 1150, q: 1.2, dec: d, gain: gain * a, verb }));
}
function tone(T, t, f, { dec = 0.1, gain = 0.3, type = 'sine', f1, pan = 0, verb = 0, delay = 0 } = {}) {
  const c = T.c, o = c.createOscillator(), g = c.createGain();
  o.type = type; o.frequency.setValueAtTime(f, t); if (f1) o.frequency.exponentialRampToValueAtTime(f1, t + dec);
  g.gain.setValueAtTime(0.0001, t); g.gain.linearRampToValueAtTime(1, t + 0.002); g.gain.exponentialRampToValueAtTime(0.0001, t + dec);
  o.connect(g); route(T, g, { gain, pan, verb, delay }); o.start(t); o.stop(t + dec + 0.02);
}
function snare(T, t, { gain = 0.3, verb = 0.2 } = {}) { noiseHit(T, t, { type: 'bandpass', f: 1900, q: 0.7, dec: 0.16, gain, verb }); tone(T, t, 190, { f1: 150, dec: 0.09, gain: gain * 0.9 }); }
function rim(T, t, { gain = 0.2, delay = 0, verb = 0 } = {}) { tone(T, t, 1650, { dec: 0.025, gain, delay, verb }); noiseHit(T, t, { type: 'bandpass', f: 2600, q: 3, dec: 0.018, gain: gain * 0.9, delay, verb }); }
function synth(T, t, f, dur, { type = 'sawtooth', cut = 900, env = 1400, q = 1, dec = 0.2, gain = 0.15, att = 0.004, rel = 0.08, sustain = 0.5, detune = 0, pan = 0, verb = 0, delay = 0 } = {}) {
  const c = T.c, o = c.createOscillator(), fl = c.createBiquadFilter(), g = c.createGain();
  o.type = type; o.frequency.value = f; o.detune.value = detune;
  fl.type = 'lowpass'; fl.Q.value = q;
  fl.frequency.setValueAtTime(cut + env, t); fl.frequency.exponentialRampToValueAtTime(Math.max(50, cut), t + att + dec);
  const s = Math.max(0.0001, sustain), hold = Math.max(t + dur, t + att + dec + 0.001);
  g.gain.setValueAtTime(0.0001, t); g.gain.linearRampToValueAtTime(1, t + att);
  g.gain.exponentialRampToValueAtTime(s, t + att + dec); g.gain.setValueAtTime(s, hold); g.gain.exponentialRampToValueAtTime(0.0001, hold + rel);
  o.connect(fl).connect(g); route(T, g, { gain, pan, verb, delay }); o.start(t); o.stop(hold + rel + 0.02);
}
function sub(T, t, f, dur, { gain = 0.45 } = {}) { synth(T, t, f, dur, { type: 'sine', cut: 2000, env: 0, att: 0.008, dec: 0.05, sustain: 0.9, rel: 0.07, gain }); }
function chord(T, t, notes, dur, o) { notes.forEach((m, i) => synth(T, t, mtof(m), dur, { detune: i % 2 ? 7 : -7, pan: (i / Math.max(1, notes.length - 1) - 0.5) * 0.5, ...o })); }
function pad(T, t, notes, dur, { gain = 0.045, cut = 1000, verb = 0.6, att = 1.2, rel = 1.8 } = {}) {
  notes.forEach((m, i) => {
    for (const dt of [-9, 9]) synth(T, t, mtof(m), dur, { detune: dt, cut, env: 0, att, dec: 0.1, sustain: 1, rel, gain, pan: dt > 0 ? 0.35 : -0.35, verb });
  });
}
function fm(T, t, f, { ratio = 2, index = 2, dec = 0.5, idxDec, gain = 0.15, att = 0.002, pan = 0, verb = 0, delay = 0 } = {}) {
  const c = T.c, car = c.createOscillator(), mod = c.createOscillator(), mg = c.createGain(), g = c.createGain();
  car.frequency.value = f; mod.frequency.value = f * ratio;
  mg.gain.setValueAtTime(f * index, t); mg.gain.exponentialRampToValueAtTime(Math.max(0.5, f * index * 0.04), t + (idxDec ?? dec * 0.6));
  mod.connect(mg).connect(car.frequency);
  g.gain.setValueAtTime(0.0001, t); g.gain.linearRampToValueAtTime(1, t + att); g.gain.exponentialRampToValueAtTime(0.0001, t + att + dec);
  car.connect(g); route(T, g, { gain, pan, verb, delay });
  car.start(t); mod.start(t); car.stop(t + att + dec + 0.03); mod.stop(t + att + dec + 0.03);
}
function rhodes(T, t, notes, { dec = 2.4, gain = 0.07, verb = 0.25 } = {}) {
  notes.forEach((m, i) => {
    const f = mtof(m), d = (T.rnd() - 0.5) * 0.012;
    fm(T, t + d + i * 0.006, f, { ratio: 1, index: 1.5, dec, idxDec: 0.35, gain, pan: (T.rnd() - 0.5) * 0.5, verb });
    fm(T, t + d + i * 0.006, f, { ratio: 7.02, index: 0.4, dec: 0.25, gain: gain * 0.22, verb });
  });
}
```

### 5.7 The six tracks

Times are in beats. Each `write` schedules 8 bars of 4 beats.

```js
const TRACKS = {
  house: { bpm: 122, bars: 8, verbTime: 1.8, feedback: 0.35, delayBeats: 0.75, seed: 3, write(T, t0) {
    const at = (b) => t0 + b * T.beat;
    const prog = [[57, 60, 64, 67], [53, 57, 60, 64], [50, 53, 57, 60, 64], [52, 55, 59, 62]];
    const roots = [45, 41, 38, 40];
    for (let bar = 0; bar < 8; bar++) {
      const k = Math.floor(bar / 2) % 4, b0 = bar * 4;
      for (let i = 0; i < 4; i++) {
        kick(T, at(b0 + i));
        openHat(T, at(b0 + i + 0.5), { gain: 0.07, pan: 0.15 });
        hat(T, at(b0 + i + 0.25), { gain: 0.045, pan: -0.2 });
        hat(T, at(b0 + i + 0.75), { gain: 0.06, pan: -0.2 });
        synth(T, at(b0 + i + 0.5), mtof(roots[k]), 0.22 * T.beat, { cut: 260, env: 900, q: 5, dec: 0.14, gain: 0.32, sustain: 0.3 });
      }
      clap(T, at(b0 + 1)); clap(T, at(b0 + 3));
      for (const s of [0.75, 2.25, 3.5]) chord(T, at(b0 + s), prog[k], 0.12 * T.beat, { cut: 700, env: 2600, q: 2, dec: 0.16, sustain: 0.05, gain: 0.05, delay: 0.32, verb: 0.15 });
      if (bar % 2 === 0) pad(T, at(b0), prog[k].map((m) => m + 12), 8 * T.beat, { gain: 0.012, cut: 1400, verb: 0.5, att: 0.6 });
    }
  } },
  techno: { bpm: 128, bars: 8, verbTime: 2.6, feedback: 0.38, delayBeats: 0.75, seed: 9, write(T, t0) {
    const at = (b) => t0 + b * T.beat;
    const seq = [45, 45, 57, 45, 48, 45, 55, 45, 45, 52, 45, 57, 43, 45, 60, 45];
    const acc = new Set([2, 6, 11, 14]);
    for (let bar = 0; bar < 8; bar++) {
      const b0 = bar * 4;
      for (let i = 0; i < 4; i++) {
        kick(T, at(b0 + i), { f0: 165, f1: 48, dec: 0.34, verb: 0.08 });
        sub(T, at(b0 + i + 0.5), 49, 0.35 * T.beat, { gain: 0.2 });
        openHat(T, at(b0 + i + 0.5), { gain: 0.07, dec: 0.12 });
        for (const q of [0, 0.25, 0.5, 0.75]) hat(T, at(b0 + i + q), { gain: q === 0.5 ? 0.03 : (q === 0.25 || q === 0.75 ? 0.06 : 0.035), pan: 0.25 });
      }
      clap(T, at(b0 + 1), { gain: 0.18, verb: 0.35 }); clap(T, at(b0 + 3), { gain: 0.18, verb: 0.35 });
      for (let s = 0; s < 16; s++) {
        const n = bar * 16 + s, sweep = 0.5 - 0.5 * Math.cos(2 * Math.PI * n / 128);
        synth(T, at(b0 + s * 0.25), mtof(seq[s]), 0.2 * T.beat, { cut: 240 + 1900 * sweep, env: acc.has(s) ? 2400 : 900, q: 13, dec: 0.12, sustain: 0.25, gain: acc.has(s) ? 0.17 : 0.12, delay: acc.has(s) ? 0.12 : 0 });
      }
      if (bar === 3 || bar === 7) chord(T, at(b0 + 3.5), [57, 60, 64, 69], 0.4 * T.beat, { cut: 900, env: 2600, dec: 0.3, sustain: 0.05, gain: 0.05, delay: 0.5, verb: 0.4 });
    }
  } },
  dub: { bpm: 74, bars: 8, verbTime: 2.2, feedback: 0.56, delayBeats: 0.75, delayLP: 2000, seed: 5, write(T, t0) {
    const at = (b) => t0 + b * T.beat;
    const A = [[0, 43, 0.9], [1, 46, 0.45], [1.5, 48, 0.45], [2.5, 50, 0.9], [3.5, 46, 0.45]];
    const B = [[0, 41, 0.9], [1, 43, 0.45], [1.5, 46, 0.45], [2.5, 48, 0.7], [3.25, 46, 0.2], [3.5, 43, 0.45]];
    for (let bar = 0; bar < 8; bar++) {
      const b0 = bar * 4, line = bar % 4 === 2 ? B : A;
      kick(T, at(b0 + 2), { f0: 120, f1: 42, dec: 0.6 });
      rim(T, at(b0 + 2), { gain: 0.18, delay: 0.3 });
      for (let i = 0; i < 8; i++) hat(T, at(b0 + i * 0.5 + (i % 2 ? 0.09 : 0)), { gain: i % 2 ? 0.07 : 0.045, pan: 0.3 });
      if (bar % 2 === 1) openHat(T, at(b0 + 3.5), { gain: 0.06 });
      for (const [b, m, d] of line) { sub(T, at(b0 + b), mtof(m - 12), d * T.beat, { gain: 0.36 }); synth(T, at(b0 + b), mtof(m), d * T.beat, { type: 'triangle', cut: 300, env: 200, dec: 0.2, sustain: 0.6, gain: 0.12 }); }
      const ch = line === B ? [53, 57, 60] : [55, 58, 62];
      for (const s of [1, 3]) chord(T, at(b0 + s), ch, 0.1 * T.beat, { cut: 1600, env: 2200, dec: 0.08, sustain: 0.05, gain: 0.06, delay: 0.55, pan: 0 });
      if (bar === 3 || bar === 7) fm(T, at(b0 + 3.5), mtof(74), { ratio: 1, index: 1.1, dec: 0.9, gain: 0.08, delay: 0.7, verb: 0.3 });
    }
  } },
  afro: { bpm: 108, bars: 8, verbTime: 1.6, feedback: 0.3, delayBeats: 0.75, seed: 11, write(T, t0) {
    const at = (b) => t0 + b * T.beat;
    const congas = [[0.5, 330], [1, 196], [1.75, 330], [2.5, 330], [3, 196], [3.5, 262], [3.75, 330]];
    const bass = [[0, 40, 0.5], [0.75, 40, 0.25], [1.5, 47, 0.5], [2.5, 43, 0.5], [3, 45, 0.4], [3.5, 47, 0.25]];
    const riff = [[[0, 64], [0.5, 67], [1, 71], [1.75, 69], [2.5, 67], [3, 64], [3.5, 62]], [[0, 64], [0.75, 67], [1.5, 69], [2, 71], [2.5, 74], [3.25, 71], [3.5, 69]]];
    for (let bar = 0; bar < 8; bar++) {
      const b0 = bar * 4;
      for (const b of [0, 1.75, 2.5]) kick(T, at(b0 + b), { f0: 130, f1: 50, dec: 0.32, gain: 0.8 });
      for (let s = 0; s < 16; s++) shaker(T, at(b0 + s * 0.25), { gain: s % 2 ? 0.11 : 0.06, pan: 0.35 });
      for (const [b, f] of congas) tone(T, at(b0 + b), f, { f1: f * 0.84, dec: 0.2, gain: 0.22, pan: -0.3 });
      const clave = bar % 2 === 0 ? [0, 1.5, 3] : [1, 2];
      for (const b of clave) fm(T, at(b0 + b), 1250, { ratio: 2.4, index: 1, dec: 0.06, gain: 0.05, pan: 0.2 });
      for (const [b, m, d] of bass) { sub(T, at(b0 + b), mtof(m - 12), d * T.beat, { gain: 0.42 }); synth(T, at(b0 + b), mtof(m), d * T.beat, { cut: 420, env: 700, q: 3, dec: 0.12, sustain: 0.3, gain: 0.1 }); }
      for (const [b, m] of riff[bar % 2]) {
        fm(T, at(b0 + b), mtof(m), { ratio: 4, index: 1.8, dec: 0.42, idxDec: 0.05, gain: 0.14, delay: 0.12, verb: 0.15, pan: 0.1 });
        if (bar >= 4) fm(T, at(b0 + b), mtof(m - 12), { ratio: 4, index: 1.2, dec: 0.35, idxDec: 0.05, gain: 0.06, pan: -0.2 });
      }
      if (bar % 4 === 0) pad(T, at(b0), [52, 55, 59, 62, 66], 16 * T.beat, { gain: 0.014, cut: 1200, verb: 0.4, att: 1.5 });
    }
  } },
  ambient: { bpm: 70, bars: 8, verbTime: 4.6, verbLevel: 1.1, feedback: 0.55, delayBeats: 0.75, seed: 21, write(T, t0) {
    const at = (b) => t0 + b * T.beat;
    const prog = [[50, 57, 61, 64, 66], [47, 54, 57, 62, 64], [43, 50, 54, 57, 61], [45, 52, 54, 57, 62]];
    const scale = [74, 76, 78, 81, 83, 86, 88];
    for (let bar = 0; bar < 8; bar++) {
      const b0 = bar * 4, k = Math.floor(bar / 2) % 4;
      if (bar % 2 === 0) {
        pad(T, at(b0), prog[k], 8.4 * T.beat, { gain: 0.035, cut: 1300, verb: 0.75, att: 1.6, rel: 2.4 });
        sub(T, at(b0), mtof(prog[k][0] - 12), 7.6 * T.beat, { gain: 0.22 });
      }
      kick(T, at(b0), { f0: 90, f1: 40, dec: 0.9, gain: 0.35, verb: 0.2 });
      const count = 3 + Math.floor(T.rnd() * 2);
      for (let n = 0; n < count; n++) {
        const pos = Math.floor(T.rnd() * 8) * 0.5, m = scale[Math.floor(T.rnd() * scale.length)];
        fm(T, at(b0 + pos), mtof(m), { ratio: 2.01, index: 1.1, dec: 1.8, idxDec: 0.25, gain: 0.07, delay: 0.45, verb: 0.65, pan: (T.rnd() - 0.5) * 0.9 });
      }
      noiseHit(T, at(b0 + 2), { type: 'bandpass', f: 900, q: 0.4, att: 1.2, dec: 1.6, gain: 0.03, verb: 0.6, pan: -0.4 });
    }
  } },
  lofi: { bpm: 84, bars: 8, lowpass: 4600, verbTime: 2.0, feedback: 0.3, delayBeats: 0.75, seed: 31, write(T, t0) {
    const at = (b) => t0 + b * T.beat;
    const sw = 0.13;
    const prog = [[53, 57, 60, 64, 67], [52, 55, 59, 62, 66], [50, 53, 57, 60, 64], [48, 52, 55, 59, 62]];
    const roots = [41, 40, 38, 36];
    for (let bar = 0; bar < 8; bar++) {
      const b0 = bar * 4, k = bar % 4;
      kick(T, at(b0), { f0: 110, f1: 44, dec: 0.45, gain: 0.85 });
      kick(T, at(b0 + 2.5 + sw * 0), { f0: 110, f1: 44, dec: 0.4, gain: 0.65 });
      if (bar % 2 === 1) kick(T, at(b0 + 3.5 + sw), { f0: 110, f1: 44, dec: 0.35, gain: 0.45 });
      snare(T, at(b0 + 1 + 0.02), { gain: 0.24, verb: 0.25 }); snare(T, at(b0 + 3 + 0.02), { gain: 0.24, verb: 0.25 });
      for (let i = 0; i < 8; i++) hat(T, at(b0 + i * 0.5 + (i % 2 ? sw : 0)), { gain: i % 2 ? 0.05 : 0.075, dec: 0.028, pan: 0.2 });
      rhodes(T, at(b0), prog[k], { gain: 0.06 });
      rhodes(T, at(b0 + 2.5 + sw), prog[k].slice(1).map((m) => m + 12).slice(0, 3), { gain: 0.03, dec: 1.2 });
      sub(T, at(b0), mtof(roots[k] - 12), 1.6 * T.beat, { gain: 0.42 });
      sub(T, at(b0 + 2.5 + sw), mtof(roots[k] - 5), 0.8 * T.beat, { gain: 0.35 });
    }
  } },
};
```

Loop lengths are 32 beats: about 15.7 s (house), 15.0 s (techno), 25.9 s (dub), 17.8 s (afro), 27.4 s (ambient) and 22.9 s (lofi).

### 5.8 Making the loop seamless

`renderTrack(key)` caches finished tracks and shares pending promises. For a loop of `Ls = round(bars * 4 * 60/bpm * 44100)` samples:

1. Render `Ls + tail` samples, where `tail = round(44100 * min(4, verbTime + 0.6))`.
2. Keep the first `Ls` samples and add the tail onto the start, so echoes that ring past the end wrap round to the beginning.
3. Match loudness. Measure the peak and the RMS over both channels, then multiply by `min(0.95 / peak, 0.17 / rms)`.

## 6. Interactions

### 6.1 State

`S = { angle, omega, motor, dragging, dragAccum, armAngle, armTarget: 'park' | 'play', swapping, started, progress, needleDown }`. `W0 = (100/3) / 60 * 2π` rad/s, which is 33⅓ rpm.

### 6.2 Starting

The first play can come from the big button on the label, the round play button, the current act's name, the space bar, or grabbing the record. `start()`:

1. Mark as started, hide the label button (`.gone`), and send the arm to `play`.
2. Create or resume the audio context, then load the current track into the player (waiting for it to render if needed).
3. Wait until the arm is within 0.4° of its target.
4. Thump, needle down, motor on, and switch the play icon to pause.

### 6.3 Changing the record: `select(i)`

- Ignored while a swap is running. Clicking the act that is already on starts it, or turns the motor back on; it never pauses.
- Otherwise, in order:
  1. Set `swapping`, remember whether it was playing, create the audio context if needed, and start rendering the new track straight away.
  2. Needle up, arm to `park`, motor off. Wait 260 ms.
  3. Slide the record left behind the sleeve: `translateX(-0.62 * H px)`. Wait 560 ms.
  4. Switch to the new act: page colour, `.on` row, now-playing text, sleeve art, disc. Reset `angle = -0.4`, `omega = 0`, `progress = 0`.
  5. Load the new track, then clear the transform so the record slides back out. Wait 560 ms.
  6. If it was playing, or the user clicked: arm to `play`, wait for it to land, thump, needle down, motor on.
  7. Only now clear `swapping`. A second pick, the play button, the space bar and grabbing the record do nothing until then, so nothing can cut in while the arm is travelling.
- Protect the first start in the same way. If another act is picked while `start()` is still loading or waiting for the arm, that earlier call must not drop the needle or start the motor during the swap.

### 6.4 Play, pause, sound, keyboard

- The round button toggles the motor. Pausing does not lift the needle: the platter runs down and the pitch falls with it, like switching off a real deck. The button's icon swaps between a triangle (`M1 0 L11 6 L1 12 Z` in a 12×12 box) and two bars (3.6 × 12 at x 1 and 7.4), and its label between "Play" and "Pause".
- The Sound button toggles `aria-pressed` and moves the master gain to 0.9 or 0 with a time constant of 0.03. It does not stop the record.
- Space toggles play, unless focus is on a button or a link.

### 6.5 Scratching and the frame loop

**Pointer:** on `pointerdown` on the record (not on the label button, and not during a swap), prevent default, capture the pointer, set `dragging`, and store the pointer's angle about the record's centre. On `pointermove`, take the change in angle, wrapped to ±π, and add it to both `angle` and `dragAccum`. On `pointerup` or `pointercancel`, stop dragging and, if the motor was off, turn it on. If the record had never been started, grabbing it also creates the audio, loads the track and drops the needle.

**Each frame**, with `dt = min(0.05, seconds since the last frame)`:

```js
// platter
if (S.dragging) {
  const inst = S.dragAccum / Math.max(dt, 1 / 240);
  S.dragAccum = 0;
  S.omega += (inst - S.omega) * 0.55;
} else {
  const target = S.motor ? W0 : 0;
  S.omega += (target - S.omega) * (1 - Math.exp(-dt * (S.motor ? 5.5 : 1.9)));
  S.angle += S.omega * dt;
}
if (S.motor && S.needleDown) S.progress = Math.min(1, S.progress + dt / 600);

// audio follows the platter
if (audioOk) {
  const rate = Math.max(-12, Math.min(12, (S.omega / W0) * srScale));
  setRate(rate);
  crackle.gain.setTargetAtTime(S.needleDown ? Math.min(1, Math.abs(S.omega / W0)) * 0.6 : 0, actx.currentTime, 0.03);
}

// tonearm
const armTarget = S.armTarget === 'play' ? G.armPlay + S.progress * 4 : G.armPark;
S.armAngle += (armTarget - S.armAngle) * (1 - Math.exp(-dt * (reduced ? 30 : 5)));
if (G.armG) G.armG.style.transform = `rotate(${S.armAngle}deg)`;
```

- `progress` creeps from 0 to 1 over 600 seconds of play, which moves the arm 4° inwards.
- The disc is redrawn only while it is moving or after a change, and only while the deck is on screen.

**Letters as a spectrum analyser** (only when audio works and reduced motion is off):

```js
// letters play the spectrum
const row = letters[cur];
if (audioOk && !reduced) {
  analyser.getByteFrequencyData(freq);
  const n = row.length;
  let bass = 0; for (let k = 1; k < 6; k++) bass += freq[k]; bass /= 5 * 255;
  for (let j = 0; j < n; j++) {
    const b = Math.round(2 * Math.pow(150 / 2, j / Math.max(1, n - 1)));
    const tilt = 1 + (j / Math.max(1, n - 1)) * 0.9; // highs carry less energy, so lift them
    const raw = (freq[b - 1] + freq[b] + freq[b + 1]) / (3 * 255) * tilt;
    const v = Math.max(0, Math.min(1, (raw - 0.3) / 0.55));
    const L = row[j];
    L.v += (v - L.v) * (v > L.v ? 0.6 : 0.22);
    L.el.style.fontVariationSettings = `"wdth" ${64 + L.v * WIDEN()}, "wght" ${640 + L.v * 260}`;
    L.el.style.transform = `translateY(${-L.v * 0.06}em)`;
  }
  soundDot.style.transform = `scale(${1 + bass * 0.9})`;
}
for (let r = 0; r < letters.length; r++) {
  if (r === cur && audioOk && !reduced) continue;
  for (const L of letters[r]) if (L.v > 0.001) { L.v *= 0.85; L.el.style.fontVariationSettings = `"wdth" ${64 + L.v * WIDEN()}, "wght" ${640 + L.v * 260}`; L.el.style.transform = `translateY(${-L.v * 0.06}em)`; }
}
```

- `WIDEN()` returns 34, or 12 when the window is narrower than 600px.
- So a quiet letter is `"wdth" 64, "wght" 640`, and a loud one is up to `"wdth" 98, "wght" 900` and lifted by .06em. The attack (0.6) is faster than the release (0.22). Letters of rows that are no longer current fall back by ×0.85 a frame. Because this is an inline style, a name that has been played rests at weight 640 instead of its original 760.
- The bass, the mean of bins 1–5, scales the dot in the Sound button up to 1.9×.

## 7. Motion

| What | How |
|---|---|
| Page colour | `background-color .9s ease` on `html`; the ticket art and day names follow with `color .9s` |
| Record in and out of the sleeve | `transform .55s cubic-bezier(.65,0,.35,1)` |
| Sleeve art | opacity cross-fade, .35s ease |
| Tonearm | exponential approach, `1 - exp(-dt * 5)` per frame |
| Platter spin-up | exponential, rate 5.5 |
| Platter run-down | exponential, rate 1.9 |
| Platter while dragged | `omega` moves 55% of the way to the pointer's speed each frame |
| Ticket disc | `.5s cubic-bezier(.3,.7,.2,1)` |
| Pills, play button | .2s on background and colour |
| Act names | .35s on fill and stroke colour |

There is no scroll animation, no loader and no smooth-scroll library.

**Boot order:** draw the grain; wait for `document.fonts.load('800 40px Anybody')`, or 2.5 s at most, then for `document.fonts.ready`; apply the first act's theme; lay out the deck; park the arm; start observing the deck's size; start the frame loop; then render all six tracks in the background, the current one first, with a 50 ms pause between them.

## 8. Responsive behaviour

- **981–1200px:** still two columns, but each act stacks its name over its meta (no gap, meta padding `0 0 6px`), so long names do not run into the deck.
- **≤980px:**
  - The hero is one column with no minimum height, 8px top padding and a 28px gap. The deck comes first (`order: -1`), above the lineup.
  - Act names are `clamp(36px, 12.4vw, 84px)`.
  - Tickets are 2 columns. Info is 1 column. The dates in the nav are hidden.
- **600–980px wide, ≤520px high, landscape** (a phone on its side): back to two equal columns, aligned to the top, with a 24px gap: lineup on the left, deck on the right (`order: 0`). Act names are `clamp(30px, 6vw, 56px)`, stacked over their meta as at 981–1200px.
- **≤520px:**
  - Nav padding is 16px, the wordmark 18px, and pills have 7px 12px padding at 13px. The word "Sound" is hidden, leaving its dot.
  - Each act stacks its name over its meta (padding `2px 0 8px`, no gap).
  - The "Grab the record to scratch" hint is hidden.
  - Tickets are 1 column with `aspect-ratio: 1.55`, and their art has top 30% and height 46%.
- **Touch (`hover: none`):** the Sound button is at least 38px high.
- **<600px (JavaScript):** letters widen by at most 12 units instead of 34, so long names stay on screen.
- The deck keeps its 1.58 proportion at every width, so the geometry in 5.1 needs no breakpoints. The record has `touch-action: none`, so a finger on it scratches instead of scrolling; the rest of the page scrolls normally.

## 9. Performance

- The record and the light on it are painted once into two offscreen canvases. A frame is one rotated `drawImage` and one unrotated `drawImage` in `lighter` mode.
- The disc's pixel ratio is capped at 2.
- An `IntersectionObserver` on the deck stops canvas drawing while it is off screen, and the disc is not redrawn while it stands still. The `requestAnimationFrame` loop itself keeps running for the physics, the audio rate and the letters.
- Tracks are rendered offline, one after another with a pause between them, so nothing is synthesised live. Playback only reads an array.
- Channel strips are shared. `route()` makes one gain and panner per combination of gain, pan and sends, not one per note.
- `dt` is capped at 0.05 s, so returning to a background tab does not make the record leap.

## 10. Accessibility and honesty

- Every act is a real button with a full spoken label, because its visible text is split into single letters. The play buttons have an `aria-label`, and the main one changes between "Play" and "Pause". The Sound button uses `aria-pressed`. Decorative SVGs have `aria-hidden="true"`.
- Everything except scratching works from the keyboard. Focus outlines are visible, and tickets show their disc on keyboard focus too.
- No sound plays until the visitor asks for it.
- `prefers-reduced-motion: reduce`: the waits in the record change drop to 0, the arm moves at rate 30 instead of 5, and the letters do not react to the music. The record still turns while it plays, and the CSS transitions remain.
- The footer states that the festival, acts and tickets are not real. The "Buy" links only point to the tickets section; nothing is sold and nothing is sent. The meta description says "A sample festival by Emp0."

## 11. Acceptance checklist

1. The page opens on coral `#ff8466` with a visible fine grain. "MARÉ ONDINE" is solid black; the five other names are outlines.
2. On a wide screen the lineup is on the left and the deck on the right. The sleeve is tilted by about 1°, and the record emerges from behind its right side, with a play button on its label. The arm is parked, off the record.
3. Nothing makes a sound until you press something. Pressing play swings the arm over; when it lands there is a soft thump, and the house track starts as the record spins up.
4. The track loops without a click or a gap.
5. Dragging the record moves it with the pointer. Dragging backwards plays the music backwards, fast drags raise the pitch, and holding still silences it. On release it returns to normal speed within about half a second.
6. While music plays, each letter of the current name changes width and weight on its own. The Sound dot pulses with the kick.
7. Choosing "OKRA SUN" lifts the arm, slides the record into the sleeve, turns the page amber, changes the sleeve to a rising sun, slides out a record with an amber label, and plays an afro track. The whole change takes a little over two seconds.
8. All six acts have a different colour, sleeve motif, label and track. The now-playing line and the ticket art follow the colour.
9. Pause makes the pitch drop as the record slows to a stop. Play picks it up again.
10. The Sound button silences the page while the record and the letters carry on.
11. The four tickets show Friday €48, Saturday €48, Sunday €39 and Weekend €115. Hovering one lifts a record out of the top of its sleeve.
12. The vinyl shows two bright, opposite wedges of light broken into fine grooves. They stay still while the label and its rim text turn.
13. At 375px wide the deck is above the lineup, no name overflows the screen while it plays, each time and stage sits under its act's name, and touching the record scratches it without scrolling the page.
14. With reduced motion on, letters stay still and records change without the waits.
15. The console is free of errors, the network panel shows only the font requests, and the footer disclaimer is visible.
