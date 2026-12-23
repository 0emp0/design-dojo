# Brickfield & Sons: recreation prompt

A one-page site for Brickfield & Sons, a fictional family builder in Hertford. The left side is a site diary; the right side is a live three.js building plot. Scrolling moves through 26 weeks and a brick house goes up brick by brick, from string lines to lit windows at dusk. Live page: https://emp0-landing.vercel.app/services/web-design/brickfield

Paste everything below the line into the model.

---

Build a single-page website for "Brickfield & Sons", a sample house builder's site. Every value below comes from the reference build. Use them exactly; do not round, restyle or add features.

## 1. Deliverable and tech constraints

- One static file, `index.html`, with an inline `<style>` and one inline `<script type="module">`. No build step, no npm, no local assets.
- `<html lang="en-GB" class="lock">`, `<body class="loading">`. Head: `<meta charset="utf-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`, `<title>Brickfield &amp; Sons · Builders in Hertfordshire</title>`, `<meta name="description" content="Family builders in Hertfordshire since 1961. Watch a four-bedroom house go up, brick by brick, in 26 weeks for a fixed price. A sample business by Emp0.">`, `<meta name="theme-color" content="#eee7d8">`.
- Preconnects: `https://fonts.googleapis.com`, `https://fonts.gstatic.com` (crossorigin), `https://dl.polyhaven.org` (crossorigin).
- Import map (`three` r170 and its addons) and Lenis as a classic script:

```html
<script type="importmap">
{ "imports": {
  "three": "https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js",
  "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/"
} }
</script>
<script src="https://cdn.jsdelivr.net/npm/lenis@1.1.13/dist/lenis.min.js"></script>
```

- Addons: `RGBELoader`, `GLTFLoader`, `EffectComposer`, `RenderPass`, `UnrealBloomPass`, `OutputPass`, and from `lines/`: `Line2`, `LineMaterial`, `LineGeometry`, `LineSegments2`, `LineSegmentsGeometry`. No GSAP.
- Every asset comes from Poly Haven (CC0) at run time. `PH = https://dl.polyhaven.org/file/ph-assets`.

| Kind | URL pattern | Names |
|---|---|---|
| Skies | `{PH}/HDRIs/hdr/{res}/{id}_{res}.hdr` | `kloppenheim_06_puresky` at 2k, or 1k on phones (day), `qwantani_dusk_2_puresky` at 1k (dusk) |
| Textures | `{PH}/Textures/jpg/1k/{id}/{id}_{kind}_1k.jpg` | first: `leafy_grass`, `brown_mud_dry` and `excavated_soil_wall` (`diff` and `nor_gl`), `brushed_concrete` (`diff`), `concrete_floor_02` (`nor_gl`). Later: `hinoki_planks`, `plywood`, `gravel` (`diff`), `brick_pavement_02` (`diff` and `nor_gl`) |
| Models | `{PH}/Models/gltf/1k/{id}/{id}_1k.gltf` | `cement_bag`, `wooden_ladder`, `rusted_spade_01` |

- For the models, a `LoadingManager` URL modifier sends `.bin` files to `{PH}/Models/gltf/4k/{id}/{file}` and images to `{PH}/Models/jpg/1k/{id}/{file}`.
- **Phones** (touch, and the shorter side of the window under 700px; call it `LITE`) skip the fine relief maps, which cost megabytes and cannot be seen on a small screen. Every `nor_gl` map, for textures and models, is replaced by a 1×1 flat normal, `data:image/gif;base64,R0lGODlhAQABAPAAAICA/wAAACH5BAAAAAAALAAAAAABAAEAAAICRAEAOw==`, and every model `arm` map by `data:image/gif;base64,R0lGODlhAQABAPAAAP/IAAAAACH5BAAAAAAALAAAAAABAAEAAAICRAEAOw==`.
- `diff` maps are sRGB. All maps repeat, with anisotropy 8.
- There are no images in the file. The house, scaffold, fence, skip and board are procedural.

## 2. Concept

Brickfield & Sons has built houses in Hertfordshire since 1961. The page answers the two things people fear about building: how long and how much. It takes one finished house, Plot 1, Orchard Lane, and builds it again as you scroll: 26 weeks, seven payments, one fixed price.

The page is a split screen. On the left is a paper site diary, one entry per stage, with dates, trades and quantities. On the right is the plot, fixed in place, with a dark programme bar along the bottom showing the week, the date, the trade on site and the money paid so far.

One number drives everything: the week, `w`, from 0 to 26. Scroll position maps to `w`. Every brick, tile, pole and board has a week in which it arrives, and some have a week in which they leave. Scrolling back takes the house apart again. Visitors can also choose the brick, tile and frame colour; the house, the price and the payment table all follow.

It should feel like a real building job seen by someone who knows the trade: stretcher bond, soldier courses, a block inner leaf a course ahead of the brick, scaffold lifts just ahead of the walls.

## 3. Art direction

### CSS custom properties (exact)

```css
:root {
  --paper: #eee7d8; --paper-2: #e5dcc9; --paper-3: #d8cdb6;
  --ink: #1d1a15; --ink-2: #4f483e; --ink-3: #85796a; --rule: rgba(29, 26, 21, .14);
  --brick: #a3402a; --brick-2: #c25a3b; --lime: #dcff4a; --night: #161411;
  --panel: clamp(420px, 38vw, 620px); --stage-h: 100vh;
  --sans: 'Archivo', ui-sans-serif, system-ui, sans-serif; --mono: 'JetBrains Mono', ui-monospace, monospace;
  --ease: cubic-bezier(.2, .7, .1, 1);
}
```

- The palette is cream paper, dark brown ink, brick red, and one high-visibility accent, `--lime`, used only for the programme bar, the site's string lines and a mark on the site board.
- `--night` is declared but unused. HUD and label backgrounds are `rgba(22, 20, 17, .9)` and `.86`.

### Fonts

- URL: `https://fonts.googleapis.com/css2?family=Archivo:wdth,wght@62..125,100..900&family=JetBrains+Mono:wght@400;500;600&display=swap`
- **Archivo** (variable width and weight) for text and headings. Headings are set wide with `font-variation-settings`.
- **JetBrains Mono** (400–600) for everything measured: dates, weeks, money, labels.

### Type sizes

| Element | Style |
|---|---|
| Body | 400 16px/1.55 Archivo |
| Brand | 720 14px, `'wdth' 125`, .07em, uppercase |
| Hero h1 | 680 `clamp(44px, 4.3vw, 74px)`/.95, `'wdth' 118`, -.03em, balanced |
| Entry h2 | 640 `clamp(30px, 2.55vw, 42px)`/1.02, `'wdth' 114`, -.022em, balanced |
| Sheet h2 | 650 `clamp(32px, 2.9vw, 48px)`/1, `'wdth' 116`, -.025em, balanced |
| Entry text | 16.5px, max-width 46ch, `--ink-2` (17.5px in the hero) |
| Stamps | 500 11.5px mono, .06em, uppercase, `--ink-3`; the week in 600 `--brick` |
| Fact, ledger and HUD labels | 500 11px mono, .08em, uppercase, `--ink-3` |
| Fact values | 600 17px/1.2, tabular numerals |
| Hero stats | 650 `clamp(19px, 1.75vw, 26px)`/1, `'wdth' 112`; label 13px `--ink-3` |
| HUD week | 600 34px/.9 mono, -.04em |
| HUD money | 600 22px/1 mono, -.03em |

### Base styles

- `* { box-sizing: border-box }`. Antialiased text. Links and buttons inherit their colour.
- `:focus-visible`: 2px solid `--brick`, offset 3px.
- While loading, `html.lock` and `body.loading` have `overflow: hidden`.
- Lenis CSS: `html.lenis, html.lenis body { height: auto }`, `.lenis.lenis-smooth { scroll-behavior: auto !important }`.

## 4. Page structure (in DOM order)

### 4.1 Loader `#loader` (`aria-hidden`)

- Fixed, z-index 50, `--paper`, content centred. An SVG wall (132×66, `viewBox="0 0 132 66"`) over the line "Brickfield & Sons · **{n}**%" (500 11.5px mono, .12em, uppercase, `--ink-3`, the number in `--ink` 600).
- The wall is 17 bricks in three courses of stretcher bond, each 20×18 with radius 1.5: x = 0, 22 … 110 in rows 1 and 3 and x = 11, 33 … 99 in row 2; y = 0, 22, 44.
- Bricks start `--paper-3` and turn `--brick` one at a time (.35s) as loading advances: the first `round(p * 17)` are on. Progress never goes backwards.
- `.out`: opacity 0 and `visibility: hidden` over .9s `--ease`.

### 4.2 Stage `#stage`

- Fixed, top right, `width: calc(100% - var(--panel))`, height `--stage-h`, z-index 1, background `#b9c4cc`.
- `canvas#gl` fills it, `touch-action: pan-y`, `aria-label="A building plot in Hertfordshire. As you scroll, a brick house is built on it, week by week, from setting out to handing over the keys."`
- `#notes` (`aria-hidden`, no pointer events) holds an SVG for leader lines and HTML labels (section 5.12).
- `a.visit` (href `#start`): top 18px, right 20px, 42px high pill on `--paper`, 600 14px, a 7px `--brick` dot and "Book a site visit". Shadow `0 6px 24px rgba(0,0,0,.18)`. Rises 2px on hover.
- `div.hud#hud`: 18px from the left, right and bottom, grid `auto minmax(0, 1fr) auto` with a 26px gap, padding `14px 20px 15px`, `rgba(22, 20, 17, .9)`, text `#f1ece2`, radius 14px, shadow `0 12px 40px rgba(0,0,0,.22)`.
  - **Week:** label "Week", `b#h-wk` (two digits), "/26".
  - **Programme:** a row with `#h-date` (`Mon, 5 Jan 2026` in en-GB format) and `#h-trade` in `--lime`; then `#prog`, 32px high:
    - `role="slider"`, `tabindex="0"`, `aria-label="Build programme, week"`, `aria-valuemin="0"`, `aria-valuemax="26"`, `aria-valuenow`.
    - `#segs`: the stage names at widths proportional to their weeks, 500 11px mono, each with a 1px left rule. The current one is white, the others 38% cream. A name that does not fit becomes transparent, leaving its rule.
    - A track 8px high, ruled into 26 weeks with `repeating-linear-gradient(90deg, rgba(241,236,226,.14) 0 1px, transparent 1px calc(100% / 26))`, over `rgba(241,236,226,.08)`.
    - `#fill`: `linear-gradient(90deg, rgba(220,255,74,.35), rgba(220,255,74,.8))`. `#head`: a 3×26px lime marker with a `0 0 0 4px rgba(220,255,74,.14)` halo.
  - **Money:** label "Paid so far", `b#h-paid`, "of {total} fixed".

### 4.3 Diary `<main id="top">`

- Relative, z-index 2, width `--panel`, `--paper`, a 1px `--rule` right border. Background lines every 32px: `repeating-linear-gradient(to bottom, transparent 0 31px, rgba(29,26,21,.05) 31px 32px)`. A vertical margin line at left 46px, 1px, `rgba(163,64,42,.32)`.
- `header.top`: sticky, 70px high, z-index 5, padding `0 26px 0 70px`, bottom rule. Brand (href `#top`) with a five-brick mark, and links "The build" (`#build`) and "Prices" (`#price`). A third link, "Book a visit" (`#start`, class `m`), shows on phones only.
- The brick mark: 25×16 viewBox, five 11.5×4.6 rects with radius .7, at (0,0), (13.5,0), (6.75,5.7), (0,11.4), (13.5,11.4), `--brick`.
- Each entry is `section.entry` with `data-w0`, `data-w1` and `--len`: `min-height: calc(var(--len) * 1vh)`, padding `0 34px 0 70px`. Its `.in` is sticky at top 70px with padding `54px 0 56px`, so the text holds still while its weeks go by. The hero's `.in` is not sticky; its padding is `clamp(56px, 12vh, 128px) 0 48px`.

**Hero** (weeks 0–0.5, len 100):

- Stamp: "Week 00", "Plot 1, Orchard Lane, Hertford".
- h1: "From an empty field to your front door, in *26 weeks.*" (the `em` is upright, in `--brick`, with a non-breaking space).
- p: "We're Brickfield & Sons, family builders in Hertfordshire since 1961. This is a four-bedroom house we finished this summer. Scroll, and we'll build it again for you, one week at a time."
- Three stats under a 1.5px ink rule: "26 weeks / from the first peg to the keys", "£348,600 / fixed price, paid in seven stages" (`#stat-price`, live), "Week 26 / the week we said we'd finish".
- Cue: a 26×40 mouse outline with a brick-red dot that falls 14px and fades every 1.8s, and "Scroll to start the build".

**Entries** (copy is verbatim; the date after each week is filled in from 5.2):

| Weeks (`w0`–`w1`), len | Stamp | Heading and text |
|---|---|---|
| 0.5–1.8, 110 (`#build`) | Week 01 · 12 Jan · Site manager | **Setting out.** Before anyone digs, Mark pegs out the house with profile boards and string lines, then checks every corner against the drawings twice. |
| 1.8–3.7, 150 | Weeks 02–03 · 19 Jan · Groundworkers | **Trenches and footings.** The topsoil comes off and the trenches go in, 600 mm wide and a metre deep into firm clay. Building control inspects them the same afternoon, and the concrete arrives the next morning. |
| 3.7–6.0, 150 | Weeks 04–05 · 2 Feb · Bricklayers, groundworkers | **Up to damp course, then the slab.** Two leaves of blockwork bring the walls up out of the ground. Inside them go hardcore, a damp-proof membrane, 100 mm of insulation and a concrete floor slab. |
| 6.0–10.5, 260 | Weeks 06–10 · 16 Feb · Bricklayers, scaffolders | **The ground floor walls.** Two bricklayers and a labourer lay about a thousand bricks a day. The corners go up first, then each course is run between them on a line. The block inner leaf stays a course ahead. |
| 10.5–11.6, 100 | Week 11 · 23 Mar · Carpenters | **The first floor.** Engineered joists at 400 mm centres span from the front wall to the back. Once they're boarded, the bricklayers have a floor to work from, and the house has its second storey. |
| 11.6–17.4, 260 | Weeks 12–17 · 30 Mar · Bricklayers, scaffolders | **Upstairs walls and the gables.** The scaffold goes up one lift at a time, just ahead of the brickwork. Over every window, a row of bricks stood on end hides a steel lintel. At the top, the two gable ends are cut to the 40° roof pitch. |
| 17.4–21.4, 240 | Weeks 18–21 · 11 May · Carpenters, roofers | **The roof.** Fifteen trusses arrive on one lorry and are lifted onto the wall plates. Then come the membrane and battens, and the clay tiles, laid from the eaves up. By the end of week 21 the house is watertight. |
| 21.4–22.6, 110 | Week 22 · 8 Jun · Window fitters | **Windows and the front door.** The windows and doors go in. Inside, where you can't see from here, the electricians, plumbers and plasterers start their weeks of work. |
| 22.6–24.6, 150 | Weeks 23–24 · 15 Jun · Scaffolders, landscapers | **Scaffold down, garden in.** The scaffold comes down, top lift first. The drive is laid in block paving, and the lawn is turfed one roll at a time. The site fence is the last thing to go. |
| 24.6–26, 150 | Weeks 25–26 · 29 Jun · Decorators, then you | **Lights on, keys over.** We snag the house twice, the second time with you. On Friday 3 July 2026, the end of week 26, we handed over the keys, a folder of certificates and a ten-year structural warranty. |

**Facts**, a three-column `dl` under each entry (24px top margin, top rule, max-width 520px). Values in braces are live:

1. Footprint 9.00 × 7.20 m; Floor area 130 m²; Diagonals within 3 mm
2. Trench 31 m long; Concrete {footing} m³; Inspection passed, day 11
3. Slab 55 m²; Concrete {slab} m³; Stage payment 2 of 7
4. Bricks laid {bricks}; Of {total bricks}; Mortar 1 : 5, by hand
5. Joists 21; Centres 400 mm; Stage payment 3 of 7
6. Bricks laid {bricks}; Scaffold lifts 4; To the ridge 8.70 m
7. Tiles laid {tiles}; Of {total tiles}; Pitch 40°
8. (none)
9. Drive 34 m²; Turf 190 m²; Stage payment 6 of 7
10. Started 5 Jan 2026; Keys 3 Jul 2026; Days late 0

**Pickers** sit above the facts in entries 4 (brick), 7 (tile) and 8 (frame): a header line ("Choose the brick", "Choose the tile", "Choose the frames", with the chosen name on the right) and three buttons in a row (gap 10px). A button has a 46px swatch, the name (620 13.5px) and "included" or "+£2,400" (mono 11.5px). The pressed one has an ink border and a lighter fill. Brick and tile swatches are small canvases drawn in bond from the real palette and mortar colour; frame swatches are a CSS gradient of frame and dark glass.

### 4.4 Price `section.sheet#price`

- Padding `90px 34px 40px 70px`, a 1.5px ink top border. Eyebrow "The price" (mono, `--brick`). h2 "One fixed price, paid in seven stages".
- p: "You pay when a stage is finished and you've seen it, never in advance of the work. The total only changes if you change the house, and every change is priced in writing before we start it."
- `table#ledger`: Stage, Week, Share, Amount; one row per payment (`Wk 05`, `15%`, amount); if paid options are chosen, a row "Included above: {name} (+£…), …"; and a footer "Fixed price" with the total.
- A dashed box (`rgba(163,64,42,.55)`, radius 12px): "**If we finish late, you don't pay for it.** Our contract takes £250 off the last payment for every working day past the agreed handover date."

### 4.5 Booking `section.sheet#start`

- Eyebrow "Start yours". h2 "Tell us about your plot, and we'll come and see it". p: "Bring your drawings if you have them. If not, we work with two local architects who can draw the house with you."
- "How many bedrooms?" Three radio cards: Three / about 105 m², **Four** / about 130 m² (checked), Five / about 165 m².
- A first guide and build time: 3 beds £270k – £315k, 24 weeks; 4 beds £320k – £370k, 26 weeks; 5 beds £405k – £470k, 30 weeks.
- Form `#book` (`novalidate`): "Book a site visit" with three day cards (the next three weekdays from tomorrow, "Thu 8 Jan" style, each "9–11 am"), then Your name, Email, Phone (optional) and Plot postcode in two columns (48px inputs, radius 10px), and a pill button "Ask for the visit →" that turns `--brick` on hover.
- On submit: focus the name if empty, or the email if it fails `/^\S+@\S+\.\S+$/`. Otherwise hide the form and show, on ink, "Visit requested", then: `Thanks, {first name}. Mark would come out on {Thursday 8 January} in the morning to look at {the plot at POSTCODE | your plot} and talk through a {n}-bedroom house. He'd confirm by email at {email}.` and in small print "This is a sample site, so nothing was sent anywhere."

### 4.6 Footer

- `--ink` background, padding `70px 34px 40px 70px`. Brand, then "Builders in Hertford since 1961. New houses, extensions and the occasional garden wall."
- Fine print (400 12px mono, 45% cream, top rule): "Brickfield & Sons is a sample business, made up by Emp0 to show what a builder's website can do. The people, the house, the prices and the dates are invented." and, on a new line, "Textures and sky: Poly Haven (CC0). Cement bags, ladder and spade: Poly Haven (CC0)."

## 5. 3D spec

Units are metres. +y is up, the front of the house faces +z, and the lane is beyond it. The ground is y = 0 and the top of the slab is y = 0.15.

### 5.1 Programme data (verbatim)

```js
const STAGES = [
  { name: 'Groundworks', w0: 0, w1: 6.0 },
  { name: 'Brickwork', w0: 6.0, w1: 17.4 },
  { name: 'Roof', w0: 17.4, w1: 21.4 },
  { name: 'Windows', w0: 21.4, w1: 22.6 },
  { name: 'Outside', w0: 22.6, w1: 24.6 },
  { name: 'Keys', w0: 24.6, w1: 26 },
];
const TRADES = [
  [0, 'Site set-up'], [0.5, 'Site manager, setting out'], [1.8, 'Groundworkers'], [3.6, 'Bricklayers, groundworkers'],
  [6.0, 'Bricklayers, scaffolders'], [10.5, 'Carpenters'], [11.6, 'Bricklayers, scaffolders'], [17.4, 'Carpenters'],
  [18.6, 'Roofers'], [21.4, 'Window fitters, electricians'], [22.6, 'Scaffolders, landscapers'], [24.6, 'Decorators, snagging'], [25.9, 'Handover'],
];
const BASE_PRICE = 348600;
const PAYMENTS = [
  { w: 0, label: 'Deposit, on signing', pct: 10 },
  { w: 5.9, label: 'Slab poured', pct: 15 },
  { w: 11.6, label: 'First floor on', pct: 15 },
  { w: 17.4, label: 'Walls up to the wall plate', pct: 15 },
  { w: 21.4, label: 'Roof on, watertight', pct: 15 },
  { w: 24.6, label: 'Scaffold down, outside finished', pct: 15 },
  { w: 26, label: 'Keys', pct: 15 },
];
const OPTIONS = {
  brick: [
    { name: 'Red multi', price: 0, pal: 'brick_4', mortar: '#b7ae9f', flash: 0.35 },
    { name: 'Reclaimed multi', price: 2400, pal: 'brick_wall_02', mortar: '#d6cbb2', flash: 0.45 },
    { name: 'Smoked brown', price: 3100, pal: 'red_brick_03', mortar: '#8c877f', flash: 0.25 },
  ],
  tile: [
    { name: 'Orange clay', price: 0, pal: 'clay_roof_tiles_02' },
    { name: 'Brindle clay', price: 1200, pal: 'roof_tiles' },
    { name: 'Weathered grey', price: 1800, pal: 'grey_roof_tiles' },
  ],
  frame: [
    { name: 'Chalk white', price: 0, color: '#ebe7dd' },
    { name: 'Anthracite', price: 1900, color: '#34383b' },
    { name: 'Sage green', price: 2300, color: '#8d9a83' },
  ],
};
const choice = { brick: 0, tile: 0, frame: 0 };
```

- `price = 348600 + the three chosen options`. Paid so far is the total of all `pct` with `p.w ≤ w`.
- The bricks' and tiles' colours were sampled from Poly Haven textures. Each brick or tile takes one at random:

```js
const PALETTES = {"brick_4":["#965d3f","#8c5b38","#8f6246","#9b593d","#a6793e","#976149","#7e4c2e","#885841","#945b49","#8e5842","#6d4923","#8b613f","#965d44","#9c624a","#8d5945","#955d43","#81553f","#9a634c","#925d4c","#9c604b","#875843","#895f43","#84503c","#894d37","#966049","#9b5c41","#845639","#795338","#98593e","#9a6953","#8d503c","#80442b","#714c32","#9b6640","#9b684b","#975b43","#885a41","#8d5734","#87593a","#8a4a2d"],"grey_roof_tiles":["#605e5b","#5f5b52","#5b5a56","#605e58","#4e4d4a","#575752","#4f4e48","#67655b","#59584c","#4b4945","#63625c","#676358","#737363","#66635b","#5c5b57","#6c695e","#6f6b61","#605e53","#5d5950","#666158","#656159","#595854","#5d5a53","#63615e","#625f5d","#56514a","#646055","#645f53","#5e5b57","#565453","#68685c","#6b655d","#55514c","#6a6655","#68665d","#6c6657","#5c5a52","#6d695d","#605d55","#66635b"],"brick_wall_02":["#45413b","#825e48","#5a473b","#765d4b","#765743","#5d4e41","#735d4e","#8d654b","#88624a","#786455","#936e4f","#635445","#625448","#705849","#5c4d41","#8f6642","#7d5c3f","#75634c","#6c5545","#53514b","#665546","#58483b","#604f42","#52463b","#4c453f","#795642","#685d50","#4d463d","#71624d","#655344","#53463c","#785c46","#796655","#55463c","#7b6c5a","#66554b","#6f5441","#7a5a3c","#71614c","#615144"],"red_brick_03":["#603f37","#67483f","#644139","#634036","#644239","#69453b","#3d3431","#56392f","#4a3531","#61453e","#522e22","#483d39","#5e433d","#492a1d","#603c33","#4c3c37","#653828","#46322c","#594234","#5c423d","#66473c","#5c3c35","#533c32","#61463d","#614a40","#5c3e38","#57423d","#5c423c","#5f483e","#4e3831","#62423b","#5d3d36","#4c413f","#58382f","#5d3d36","#553f32","#53342a","#644139","#3f2b26","#66433a"],"red_brick":["#985a41","#9f5e40","#9e6042","#995a40","#a15f41","#815941","#995b40","#9d5b3e","#9c6348","#945d44","#9d644a","#94654a","#915a43","#a06044","#925c47","#9b6448","#966245","#845a40","#a15b3b","#975f46","#996144","#a3613f","#995c41","#9a6548","#a25e40","#a8633e","#9f5c3e","#955e44","#996045","#97583d","#935a3f","#975e42","#976346","#93563b","#91513a","#8d5a43","#96583f","#905c46","#985b40","#986147"],"clay_roof_tiles_02":["#c16831","#9a5e3b","#8c5032","#9f4e27","#815235","#975230","#af5e2c","#b6683d","#9b5934","#855236","#c46832","#b45c25","#aa4e25","#b66735","#bf6730","#944d25","#874e31","#b25f36","#8c5437","#824f33","#a75024","#8d4d2e","#ae653d","#824d33","#ad6032","#bf662d","#925836","#b75929","#82482d","#884a2b","#be6029","#9b532f","#a25b32","#a4562a","#87502e","#8b5637","#aa552c","#ab5e32","#b95223","#b3683e"],"roof_tiles":["#9f8368","#a98e70","#9b8365","#ab8a69","#a98766","#bba082","#ae8f6f","#9a8970","#a1896b","#b5997c","#907b62","#b49a7b","#b49472","#ab8f6e","#ca9d73","#b08e6d","#b3845d","#bf9774","#ae9272","#967d61","#806f5b","#a18466","#79644f","#be9974","#b28861","#b79c7d","#ce996d","#9e8064","#b0997c","#be9973","#bd9d7c","#bf9972","#87725a","#c49568","#ab8868","#8f7c63","#9c8367","#ab9171","#ac8c6c","#c7a27c"]};
```

### 5.2 Weeks, dates and scroll

- Week 0 starts on Monday 5 January 2026. The date shown for week `w` is `start + floor(clamp(w, 0, 25.999)) * 7` days, plus 4 days at `w = 26`, so that the bar ends on the handover, Friday 3 July 2026. The HUD week is `floor(w)`.
- Each diary entry's top edge is an anchor for its `w0`; between anchors the week is linear in scroll. `narrowQ` is `matchMedia('(max-width: 599px), (max-width: 899px) and (orientation: portrait)')`, the same condition as the stacked layout in section 8:

```js
function measure() {
  const narrow = narrowQ.matches, H = innerHeight;
  const ref = narrow ? $('stage').offsetHeight + H * 0.04 : H * 0.12;
  const es = [...document.querySelectorAll('.entry')];
  anchors = es.map((e) => ({ y: e.getBoundingClientRect().top + scrollY - ref, w: +e.dataset.w0 }));
  const last = es[es.length - 1];
  anchors.push({ y: last.getBoundingClientRect().top + scrollY + last.offsetHeight - H * (narrow ? 0.75 : 0.85), w: +last.dataset.w1 });
  anchors[0].y = 0;
  for (let i = 1; i < anchors.length; i++) anchors[i].y = Math.max(anchors[i].y, anchors[i - 1].y + 1);
}
function weekAt(y) {
  const A = anchors; if (!A.length) return 0;
  if (y <= A[0].y) return A[0].w;
  for (let i = 1; i < A.length; i++) if (y <= A[i].y) return mix(A[i - 1].w, A[i].w, (y - A[i - 1].y) / (A[i].y - A[i - 1].y));
  return A[A.length - 1].w;
}
```

- `scrollFor(w)` is the inverse, used by the programme bar.
- Re-measure on resize and when the fonts are ready.

### 5.3 Renderer, light and sky

- `WebGLRenderer({ antialias: true, powerPreference: 'high-performance' })`, ACES filmic tone mapping, `PCFSoftShadowMap` with `autoUpdate = false`. Require WebGL 2.
- `PerspectiveCamera(30, aspect, 0.1, 2000)`. `setViewOffset(W, H + off, 0, off, W, H)` with `off` 104 (60 when `narrowQ` matches) shifts the picture up, clear of the HUD.
- **Sun:** scan the top half of the HDRI for its brightest pixel to find the sun's azimuth, elevation and colour, and average a strip just above the horizon (47.5–49.5% down) for the haze colour. Rotate the sky and the environment so that the sun is at azimuth `atan2(0.86, -0.5)`, front left of the house. Elevation is at least 27°. The light's colour is the sampled one, normalised and mixed halfway to `(1, 0.96, 0.9)`.
- `DirectionalLight` intensity 4.2, 40 m from its target `(0, 2, 1)`. Shadow camera ±13, near 1, far 90, map 4096 (2048 on touch; 1024 at the lower quality levels, section 9), bias -0.00025, normalBias 0.018.
- `scene.environment` is the day HDRI through PMREM.
- **Porch:** `PointLight(0xffb066, 0, 7, 1.8)` at `(0.75, 2.2, 3.85)` and a small black lamp box (0.14 × 0.24 × 0.12, emissive `0xffc27a`) at `(0.75, 2.05, 3.67)`.
- **Sky:** a 1500 m sphere drawn at infinity that blends the day and dusk skies and melts into the haze at the horizon:

```js
const sky = new THREE.Mesh(new THREE.SphereGeometry(1500, 64, 32), new THREE.ShaderMaterial({
  uniforms: skyU, side: THREE.BackSide, depthWrite: false,
  vertexShader: 'varying vec3 vDir; void main(){ vDir = position; vec4 p = projectionMatrix * modelViewMatrix * vec4(position, 1.0); gl_Position = p.xyww; }',
  fragmentShader: `uniform sampler2D tDay, tDusk; uniform float uDusk, uRotD, uRotN, uDuskGain; uniform vec3 uHaze; varying vec3 vDir;
    vec2 eq(vec3 d){ return vec2(atan(d.z, d.x) * 0.15915494 + 0.5, asin(clamp(d.y, -1.0, 1.0)) * 0.31830989 + 0.5); }
    vec3 ry(vec3 d, float a){ float c = cos(a), s = sin(a); return vec3(d.x * c + d.z * s, d.y, -d.x * s + d.z * c); }
    void main(){
      vec3 d = normalize(vDir);
      vec3 c = texture2D(tDay, eq(ry(d, uRotD))).rgb;
      vec3 n = texture2D(tDusk, eq(ry(d, uRotN))).rgb * uDuskGain;
      c = mix(c, n, uDusk);
      c = mix(c, uHaze, smoothstep(0.035, -0.02, d.y));
      gl_FragColor = vec4(c, 1.0);
      #include <tonemapping_fragment>
      #include <colorspace_fragment>
    }` }));
sky.frustumCulled = false; sky.renderOrder = -10;
```

- **Dusk sky** (loaded in the background): `viewAz = atan2(0.3 - 15, 0 - 9)`, `glowAz = viewAz + 0.42`, `uRotN = glowAz - sunAzimuth(dusk sky)`. The dusk sun direction is `normalize(0.95 cos(glowAz), 0.16, 0.95 sin(glowAz))`. Scale the sky by `0.17 / horizonLuminance`, and use its scaled horizon colour as the dusk haze.
- **Bloom:** `UnrealBloomPass` strength 0.55, radius 0.4, threshold 1.25, in a composer with `RenderPass` and `OutputPass`. Use the composer only at dusk, once the dusk sky has loaded; otherwise render directly.
- **If the day HDRI fails** (or takes over 14 s), make a 256×128 half-float equirectangular sky in code: a blue-grey gradient with a small bright sun, darker below the horizon.

### 5.4 The build shader

This is the core technique. Every repeated part is an `InstancedMesh`, and every instance carries its own arrival week `aT`, departure week `aOut` (999 for never), arrival offset `aDrop` and duration `aDur`. The CPU changes only one uniform, `uWeek`.

```js
const DROP = [0, 0.32, 0];
const PV = THREE.ShaderChunk.project_vertex.replace('mvPosition = instanceMatrix * mvPosition;', 'mvPosition = instanceMatrix * mvPosition; mvPosition.xyz += bOff;');
const WV = THREE.ShaderChunk.worldpos_vertex.replace('worldPosition = instanceMatrix * worldPosition;', 'worldPosition = instanceMatrix * worldPosition; worldPosition.xyz += bOff;');
const BHEAD = `attribute float aT; attribute float aOut; attribute vec3 aDrop; attribute float aDur; uniform float uWeek;`;
const BBODY = `
  float bDur = abs(aDur), oDur = aDur < 0.0 ? 0.05 : 0.16;
  float kIn = clamp((uWeek - aT) / bDur, 0.0, 1.0);
  float kOut = clamp((uWeek - aOut) / oDur, 0.0, 1.0);
  float bVis = step(aT, uWeek) * (1.0 - step(aOut + oDur, uWeek));
  float eIn = 1.0 - (1.0 - kIn) * (1.0 - kIn) * (1.0 - kIn);
  vec3 bOff = aDrop * (1.0 - eIn) + vec3(0.0, (aDur < 0.0 ? 0.0 : 2.6) * kOut * kOut, 0.0);
  transformed *= bVis * (aDur < 0.0 ? 1.0 - kOut : 1.0);`;
function buildify(mat, key, extra) {
  const patch = (s, full) => {
    s.uniforms.uWeek = WEEK;
    s.vertexShader = s.vertexShader.replace('#include <common>', '#include <common>\n' + BHEAD)
      .replace('#include <begin_vertex>', '#include <begin_vertex>\n' + BBODY)
      .replace('#include <project_vertex>', PV).replace('#include <worldpos_vertex>', WV);
    if (full && extra) extra(s);
  };
  mat.onBeforeCompile = (s) => patch(s, true);
  mat.customProgramCacheKey = () => 'build-' + key;
  const depth = new THREE.MeshDepthMaterial({ depthPacking: THREE.RGBADepthPacking });
  depth.onBeforeCompile = (s) => patch(s, false);
  depth.customProgramCacheKey = () => 'build-depth';
  mat.userData.depth = depth;
  return mat;
}
```

- A part flies in from `aDrop` with a cubic ease-out over `aDur` weeks, and leaves by rising 2.6 m. A negative duration means it shrinks away in place in 0.05 weeks instead (used for bricks taken from a pack).
- The same patch goes on a depth material, so shadows match (`customDepthMaterial`).
- Write a small `Batch` class: `add(matrix, week, out = 999, drop = [0, 0.32, 0], dur = 0.1, color)` and `build()`. Meshes cast and receive shadows and are not frustum culled.
- The noise functions used by the materials below:

```glsl
float h13(vec3 p){ p = fract(p * 0.1031); p += dot(p, p.zyx + 31.32); return fract((p.x + p.y) * p.z); }
float vn3(vec3 p){ vec3 i = floor(p), f = fract(p); f = f * f * (3.0 - 2.0 * f);
  return mix(mix(mix(h13(i), h13(i + vec3(1,0,0)), f.x), mix(h13(i + vec3(0,1,0)), h13(i + vec3(1,1,0)), f.x), f.y),
             mix(mix(h13(i + vec3(0,0,1)), h13(i + vec3(1,0,1)), f.x), mix(h13(i + vec3(0,1,1)), h13(i + vec3(1,1,1)), f.x), f.y), f.z); }
float fb3(vec3 p){ return 0.5 * vn3(p) + 0.25 * vn3(p * 2.03) + 0.125 * vn3(p * 4.01) + 0.0625 * vn3(p * 8.1); }
float h12(vec2 p){ vec3 p3 = fract(vec3(p.xyx) * 0.1031); p3 += dot(p3, p3.yzx + 33.33); return fract((p3.x + p3.y) * p3.z); }
float vn2(vec2 p){ vec2 i = floor(p), f = fract(p); f = f * f * (3.0 - 2.0 * f);
  return mix(mix(h12(i), h12(i + vec2(1,0)), f.x), mix(h12(i + vec2(0,1)), h12(i + vec2(1,1)), f.x), f.y); }
float fb2(vec2 p){ return 0.5 * vn2(p) + 0.25 * vn2(p * 2.03) + 0.125 * vn2(p * 4.01) + 0.0625 * vn2(p * 8.1); }
float sdBox(vec2 p, vec2 b){ vec2 d = abs(p) - b; return length(max(d, 0.0)) + min(max(d.x, d.y), 0.0); }
```

### 5.5 House geometry (verbatim)

```js
const BW = 0.215, BH = 0.065, BD = 0.1025, J = 0.01, PITCH = BW + J, COURSE = BH + J;
const HX = 4.5, HZ = 3.6, Y0 = 0.15, CAV = 0.1;
const LEAF_O = { ins: 0, th: BD }, LEAF_I = { ins: BD + CAV, th: 0.1 };
const ALPHA = THREE.MathUtils.degToRad(40), TA = Math.tan(ALPHA), CA = Math.cos(ALPHA), SA = Math.sin(ALPHA);
const PLATE = 5.65; // top of the wall plate
const yUnder = (az) => PLATE + (3.35 - az) * TA; // underside of the rafters at |z|
const yTile = (az) => PLATE + 0.236 + (3.35 - az) * TA; // top of the tiles at |z|
const EAVE_Z = 3.9, VERGE_X = HX + 0.25;
const SIDES = ['F', 'R', 'B', 'L'];
const isFB = (s) => s === 'F' || s === 'B';
const ROT = { F: 0, R: Math.PI / 2, B: Math.PI, L: -Math.PI / 2 };
const NORM = { F: new THREE.Vector3(0, 0, 1), R: new THREE.Vector3(1, 0, 0), B: new THREE.Vector3(0, 0, -1), L: new THREE.Vector3(-1, 0, 0) };
// openings: along-axis world range (x for front/back, z for the sides), brick courses [c0, c1)
const OPEN = [
  { side: 'F', a0: -3.6, a1: -1.8, c0: 12, c1: 28, kind: 'win' },
  { side: 'F', a0: -0.45, a1: 0.45, c0: 0, c1: 28, kind: 'door' },
  { side: 'F', a0: 1.8, a1: 3.6, c0: 12, c1: 28, kind: 'win' },
  { side: 'F', a0: -3.6, a1: -1.8, c0: 48, c1: 64, kind: 'win' },
  { side: 'F', a0: -0.5625, a1: 0.5625, c0: 52, c1: 64, kind: 'win' },
  { side: 'F', a0: 1.8, a1: 3.6, c0: 48, c1: 64, kind: 'win' },
  { side: 'R', a0: -0.9, a1: 0.9, c0: 12, c1: 28, kind: 'win' },
  { side: 'R', a0: -0.675, a1: 0.675, c0: 48, c1: 64, kind: 'win' },
  { side: 'B', a0: -3.15, a1: -0.9, c0: 0, c1: 28, kind: 'patio' },
  { side: 'B', a0: 1.575, a1: 3.15, c0: 12, c1: 28, kind: 'win' },
  { side: 'B', a0: -3.15, a1: -1.575, c0: 48, c1: 64, kind: 'win' },
  { side: 'B', a0: -0.3375, a1: 0.3375, c0: 52, c1: 64, kind: 'win' },
  { side: 'B', a0: 1.575, a1: 3.15, c0: 48, c1: 64, kind: 'win' },
  { side: 'L', a0: -0.9, a1: 0.9, c0: 12, c1: 28, kind: 'win' },
  { side: 'L', a0: -0.45, a1: 0.45, c0: 52, c1: 64, kind: 'win' },
];
const courseTime = (c) => c < 36 ? 6.0 + (c / 36) * 4.4 : c < 72 ? 11.6 + ((c - 36) / 36) * 4.4 : 16.0 + ((c - 72) / 38) * 1.35;
const courseDur = (c) => c < 72 ? 4.4 / 36 : 1.35 / 38;
const brickTime = (c, along, half) => courseTime(c) + (Math.min(along + half, half - along) / half) * Math.min(0.26, 2.2 * courseDur(c));
```

- So courses 0–35 are laid in weeks 6–10.4, 36–71 in 11.6–16, and the gables after that. Within a course the corners go first and the middle last.
- Seeded random numbers (Park–Miller): `seed = 20260105`, `seed = seed * 16807 % 2147483647`, `rnd = seed / 2147483647`.

**A brick** is a bevelled 215 × 65 × 102.5 mm block (bevel 3.5 mm) merged with a slightly larger, 9 mm recessed box, 10 mm wider and higher, that is its mortar joint. An attribute `aMortar` tells the shader which is which. Blocks are the same at 440 × 215 × 100 mm (bevel 4, recess 8).

**Laying the walls:**

```js
const halfOf = (s) => isFB(s) ? HX : HZ;
const subtract = (ints, a, b) => { const out = []; for (const [p, q] of ints) { if (b <= p || a >= q) { out.push([p, q]); continue; } if (a > p) out.push([p, a]); if (b < q) out.push([b, q]); } return out; };
function layCourse(side, leaf, c, unit, pitch, yC, timeOf, skips) {
  const half = halfOf(side) - leaf.ins, wins = (c % 2 === 0) === isFB(side);
  const a = wins ? -half : -half + leaf.th + J, b = -a;
  let ints = [[a, b]];
  for (const [s0, s1] of skips) ints = subtract(ints, s0, s1);
  const out = [];
  for (let p = a; p < b - 0.02; p += pitch) {
    const q = Math.min(p + unit, b);
    for (const [i0, i1] of ints) {
      const p0 = Math.max(p, i0), p1 = Math.min(q, i1);
      if (p1 - p0 > 0.035) out.push([p0, p1]);
    }
  }
  return out.map(([p0, p1]) => ({ along: (p0 + p1) / 2, len: p1 - p0, t: timeOf((p0 + p1) / 2, halfOf(side)) }));
}
const sillsDone = new Set();
for (const side of SIDES) {
  const mine = OPEN.filter((o) => o.side === side);
  // outer leaf: facing brick, ground floor to eaves, then the gables on the sides
  for (let c = 0; c < 112; c++) {
    const yTop = Y0 + (c + 1) * COURSE;
    if (c >= 72 && isFB(side)) break;
    const skips = [];
    if (c >= 72) { const hw = 3.35 - (yTop - PLATE) / TA + 0.02; if (hw < 0.12) break; skips.push([-9, -hw], [hw, 9]); }
    for (const o of mine) {
      if (c >= o.c0 && c < o.c1 + 3) skips.push([o.a0, o.a1]);
      if (o.kind === 'win' && c === o.c0 - 1) skips.push([o.a0 - 0.1125, o.a1 + 0.1125]);
    }
    for (const p of layCourse(side, LEAF_O, c, BW, PITCH, 0, (al, h) => brickTime(c, al, h), skips)) {
      brickR.push(rnd());
      bricks.add(onWall(side, p.along, Y0 + c * COURSE + COURSE / 2, BD / 2, p.len / BW, 1, 1), p.t);
    }
  }
  // soldier courses over the openings, and stone sills under the windows
  for (const o of mine) {
    const n = Math.floor((o.a1 - o.a0 + J) / (BH + J)), step = (o.a1 - o.a0) / n;
    for (let k = 0; k < n; k++) {
      const al = o.a0 + step * (k + 0.5), m = onWall(side, al, Y0 + o.c1 * COURSE + 0.1125, BD / 2, 1, 1, 1);
      m.multiply(new THREE.Matrix4().makeRotationZ(Math.PI / 2));
      brickR.push(rnd()); bricks.add(m, brickTime(o.c1 + 1, al, halfOf(side)) + k * 0.002);
    }
    if (o.kind === 'win') stone.add(onWall(side, (o.a0 + o.a1) / 2, Y0 + (o.c0 - 1) * COURSE + 0.036, BD / 2 - 0.03, o.a1 - o.a0 + 0.22, 0.07, BD + 0.06), brickTime(o.c0 - 1, o.a0, halfOf(side)), 999, DROP, 0.1, new THREE.Color('#d9d3c6'));
  }
  // inner leaf: lightweight block, a course ahead of the brick
  for (let b = 0; b < 40; b++) {
    const yTop = Y0 + (b + 1) * 0.225, c = b * 3;
    const skips = [];
    if (yTop > 5.56) { if (isFB(side)) break; const hw = 3.35 - (yTop - PLATE) / TA - 0.1; if (hw < 0.2) break; skips.push([-9, -hw], [hw, 9]); }
    for (const o of mine) { const lo = o.kind === 'win' ? o.c0 - 1 : 0; if (c < o.c1 + 3 && c + 3 > lo) skips.push([o.a0, o.a1]); }
    for (const p of layCourse(side, LEAF_I, b, 0.44, 0.45, 0, (al, h) => brickTime(Math.min(c, 108), al, h) - 0.16, skips)) {
      blocks.add(onWall(side, p.along, Y0 + b * 0.225 + 0.1125, LEAF_I.ins + 0.05, p.len / 0.44, 1, 1), p.t, 999, DROP, 0.1, new THREE.Color().setHSL(0.09, 0.04, 0.47 + rnd() * 0.06));
    }
  }
  // below ground: two leaves of dense block on the footings
  for (const leaf of [LEAF_O, { ins: LEAF_I.ins, th: 0.1 }]) for (let b = 0; b < 2; b++) {
    for (const p of layCourse(side, leaf, b, 0.44, 0.45, 0, () => 0, [])) {
      const s = perimOf(side, p.along);
      blocks.add(onWall(side, p.along, -0.3 + b * 0.225 + 0.1125, leaf.ins + 0.05, p.len / 0.44, 1, 1), 3.65 + s * 0.55 + b * 0.18 + (leaf === LEAF_O ? 0 : 0.06), 999, DROP, 0.1, new THREE.Color().setHSL(0.08, 0.03, 0.27 + rnd() * 0.05));
    }
  }
}
```

- `onWall(side, along, y, inset, sx, sy, sz)` returns a matrix for a box on that wall: `along` the wall, at height `y`, `inset` metres in from the outer face, turned by `ROT[side]`.
- `perimOf(side, along)` is the position round the trench centre line (8.7 × 6.9 m), from 0 to 1. It starts at the front-left corner and runs along the front, back along the right side, along the rear and forward along the left side; the GLSL version is `perim()` in 5.8.
- This gives 9,765 bricks and 1,848 blocks. The brick total shown in the diary is 9,765.

**Chimney:** a hollow brick stack, x 3.3–4.2, z ±0.3375, from y 7.4 to just below `yTile(0) + 1.15`, one course every 0.012 weeks from week 17.05, bonded like the walls. A `#c9c3b6` cap 80 mm thick (6 cm overhang), two `#a4583a` pots (radius 0.1 to 0.125, 0.46 high, at x ±0.2) and `#7d8388` flashing at the tiles.

### 5.6 Everything else on the house

Boxes unless noted. "Drop" is the arrival offset.

| Part | Geometry | Week |
|---|---|---|
| Joists | 21, 47 × 220 mm, x from -4 every 0.4 m, top just under y 2.85, wall to wall | 10.55 + 0.022 i, drop 1.4 up |
| Floor boards | plywood, 11 staggered rows of 2.4 × 0.6 m at y 2.85 | 11.0 + 0.04 per row |
| Wall plates | two, 47 × 100 mm, just under y 5.65 | 17.42 |
| Trusses | 15, x from -4.2 every 0.6 m: two rafters 150 mm deep from the eaves (\|z\| 3.9) to the ridge, a 100 mm tie at y 5.7, four 75 mm webs from \|z\| 1.15 up to 2.25 and 0.55, and steel nail plates `#9aa0a4` | 17.5 + 0.05 i, drop 2.4 up |
| Fascia, soffit, barge boards | `#eeebe4`; fascia 200 × 24 mm at \|z\| 3.9 | 18.4–18.45 |
| Membrane | one plane per slope, `0x7f909c`, revealed from the eaves up by `uv.y`, faint print lines | 18.5–18.78 |
| Battens | 25 × 50 mm, one per tile row | 18.75 + 0.28 r / rows |
| Tiles | 49 rows a side; tile 165 × 12 × 265 mm, 167 mm apart, 100 mm gauge, alternate rows offset 83.5 mm, laid 0.11 rad flatter than the roof with a small random twist, skipping the chimney | 19.05 + 1.85 r / rows + a left-to-right sweep |
| Ridge | 22 half-round tiles, radius 0.13, 0.45 long, every 0.445 m, in the average tile colour × 0.92 | 21.05 + 0.012 i |
| Gutters, downpipes | black tubes, radius 0.06 and 0.034, at both eaves and all four corners | 21.38, 21.42 |
| Windows | see below | 21.55 + 0.055 per opening |
| Porch canopy | a `#5d4a3e` roof 1.7 × 0.78 m tilted -0.42 rad over the door, two white brackets and a fascia | 22.3 |

The tile count is 5,474.

**Windows:** frames 70 mm wide and 75 mm deep, set 90 mm into the wall, flying in 0.9 m from outside. Openings of 1.5 m or more have 3 lights, 0.9 m or more have 2, others 1. Windows at least 1.1 m high have a transom 0.36 m below the head. The patio doors have none. Panes are 8 mm thick. Each window has one lighting-up week, `24.95 + rnd() * 0.75`; about 18% stay dark. **The front door** arrives 0.6 weeks later than its turn, in `#2f4a3f` with four raised panels and brass (`#b8924a`) handle, letter plate and knocker.

**Glass** is `0x0b1115`, roughness 0.04, `envMapIntensity` 1.6. At dusk it glows from inside:

```js
    .replace('#include <emissivemap_fragment>', `#include <emissivemap_fragment>
      float lit = smoothstep(vLitT, vLitT + 0.06, uWeek) * uDusk;
      vec3 warm = vec3(1.0, 0.62, 0.3) * (0.55 + 0.6 * (1.0 - vGUv.y)) * (0.8 + 0.4 * fract(vLitT * 17.0));
      totalEmissiveRadiance += warm * lit * 2.6;`);
});
```

### 5.7 Materials

All solid parts use one patched `MeshStandardMaterial`. It gives each instance its own noise, darkened brick ends (fire flash), specks and mortar:

```js
function solidMat({ key, rough = 0.85, normalMap = null, nScale = 0.5, nRepeat = 4, flash = 0, speck = 0, grain = 0.4, mortar = '#b7ae9f', metal = 0, lap = 0 }) {
  const m = new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: rough, metalness: metal });
  if (normalMap) { m.normalMap = normalMap.clone(); m.normalMap.repeat.set(nRepeat, nRepeat); m.normalScale.set(nScale, nScale); }
  const U = { uMortar: { value: new THREE.Color(mortar) }, uFlash: { value: flash }, uSpeck: { value: speck }, uGrain: { value: grain }, uRough: { value: rough }, uLap: { value: lap } };
  m.userData.U = U;
  return buildify(m, key, (s) => {
    Object.assign(s.uniforms, U);
    s.vertexShader = s.vertexShader.replace('#include <common>', '#include <common>\nattribute float aMortar; varying float vMortar; varying vec3 vLocal; varying float vSeed;')
      .replace('#include <begin_vertex>', '#include <begin_vertex>\nvMortar = aMortar; vLocal = position; vSeed = float(gl_InstanceID);')
      .replace('#include <uv_vertex>', '#include <uv_vertex>\n#ifdef USE_NORMALMAP\nvNormalMapUv += vec2(fract(float(gl_InstanceID) * 0.6180339), fract(float(gl_InstanceID) * 0.3819660));\n#endif');
    s.fragmentShader = s.fragmentShader.replace('#include <common>', '#include <common>\nuniform vec3 uMortar; uniform float uFlash, uSpeck, uGrain, uRough, uLap; varying float vMortar; varying vec3 vLocal; varying float vSeed;\n' + NOISE)
      .replace('#include <color_fragment>', `#include <color_fragment>
        vec3 lp = vLocal; float sd = vSeed;
        float n1 = fb3(lp * vec3(26.0, 38.0, 38.0) + sd * 1.71);
        vec3 bc = diffuseColor.rgb * (1.0 - uGrain * 0.5 + uGrain * n1);
        float ends = smoothstep(0.065, 0.108, abs(lp.x));
        bc *= 1.0 - uFlash * ends * (0.35 + 0.65 * fract(sd * 0.731));
        float sp = smoothstep(0.74, 0.9, vn3(lp * 230.0 + sd * 3.1));
        bc *= 1.0 - uSpeck * sp;
        bc *= 1.0 - uLap * (0.55 * smoothstep(0.07, 0.034, lp.z) + 0.25 * smoothstep(0.11, 0.1325, lp.z));
        vec3 mc = uMortar * (0.86 + 0.28 * vn3(lp * 380.0 + sd));
        diffuseColor.rgb = mix(bc, mc, vMortar);`)
      .replace('#include <roughnessmap_fragment>', `#include <roughnessmap_fragment>
        roughnessFactor = mix(clamp(uRough - 0.08 * fract(vSeed * 0.37), 0.04, 1.0), 0.97, vMortar);`);
  });
```

| Material | Settings |
|---|---|
| Brick | `nRepeat 5, nScale 0.55, flash 0.35, speck 0.32, grain 0.42` |
| Block | `nRepeat 3, nScale 0.35, grain 0.22, mortar #a8a39a, rough 0.92` |
| Stone | `nRepeat 2, nScale 0.3, grain 0.18, rough 0.8` |
| Tile | `nRepeat 2, nScale 0.45, grain 0.24, speck 0.12, rough 0.72, lap 1` |
| Paint | `grain 0.04, rough 0.5` |
| Metal | `grain 0.12, rough 0.42, metal 0.85` |
| Plastic | `grain 0.05, rough 0.38` |

- The first four use the `concrete_floor_02` normal map. `lap` darkens a tile where the row above covers it.
- **Timber** maps the plank texture in metres along each piece (one repeat per 1.2 m; plywood 2.4 m), offset per instance.
- **Scaffold tube** is `0xa3a9ad`, metalness 0.75, roughness 0.45.

### 5.8 Ground

One 900 × 900 m plane. The fragment shader paints the field, the stripped plot, wheel ruts, turf by the roll, gravel margin, block-paved drive and path, footpath, kerb and lane, cuts the trenches with `discard`, and fades into the haze.

```js
const PERIM = /* glsl */`
  float perim(vec2 p) {
    const vec2 C = vec2(4.35, 3.45); const float W = 8.7, D = 6.9, P = 31.2;
    float dF = abs(p.y - C.y), dB = abs(p.y + C.y), dR = abs(p.x - C.x), dL = abs(p.x + C.x);
    float m = min(min(dF, dB), min(dR, dL));
    float s = m == dF ? p.x + C.x : m == dR ? W + C.y - p.y : m == dB ? W + D + C.x - p.x : 2.0 * W + D + p.y + C.y;
    return s / P;
  }`;
```

In the shader, `P` is world xz. This replaces `#include <map_fragment>`:

```glsl
vec2 P = vGW.xz; vec2 T = vec2(P.x, -P.y);
// field grass, two scales so it doesn't tile
vec3 gA = texture2D(tGrass, T * 0.42).rgb, gB = texture2D(tGrass, T * 0.093 + 0.37).rgb;
float macro = fb2(P * 0.045);
vec3 grass = mix(gA, gB, 0.4) * (0.78 + 0.42 * macro);
grass = mix(grass, grass * vec3(1.12, 1.02, 0.74), smoothstep(0.35, 0.75, fb2(P * 0.018 + 5.0)));
// the plot, and the site track in from the lane, stripped to soil
float edgeN = (fb2(P * 0.5) - 0.5) * 1.6;
float dPlot = min(sdBox(P - vec2(0.0, 0.8), vec2(7.8, 6.6)), sdBox(P - vec2(2.95, 10.6), vec2(1.75, 4.0))) + edgeN;
float mud = 1.0 - smoothstep(-0.25, 0.25, dPlot + (1.0 - uStrip) * 15.0);
vec3 mudC = texture2D(tMud, T * 0.33).rgb * (0.8 + 0.4 * fb2(P * 0.27 + 9.0));
float rut = smoothstep(0.16, 0.02, abs(abs(P.x - 2.95) - 0.85)) * step(5.0, P.y) * step(P.y, 14.6);
mudC *= 1.0 - 0.28 * rut * uStrip;
vec3 col = mix(grass, mudC, mud);
float gMud = mud, gPave = 0.0, gFlat = 0.0;
// the house footprint, a gravel margin, the drive and the path
float dHouse = sdBox(P, vec2(4.5, 3.6));
bool drive = P.x > 1.2 && P.x < 4.6 && P.y > 4.15 && P.y < 13.85;
bool path = P.x > -0.7 && P.x < 1.2 && P.y > 4.15 && P.y < 5.45;
bool margin = dHouse < 0.55 && dHouse > -0.01;
// turf, a roll at a time
if (mud > 0.5 && !drive && !path && dHouse > 0.55) {
  float i = floor((P.y + 9.0) / 0.6);
  float k = clamp((uTurf * 2.4 - i * 0.04) * 1.6, 0.0, 1.0);
  if (P.x < -11.0 + 22.0 * k) {
    vec3 turf = mix(gA, texture2D(tGrass, T * 0.21 + 0.6).rgb, 0.35) * vec3(0.92, 1.07, 0.84) * (0.9 + 0.2 * h12(vec2(i, 3.0)));
    float seam = smoothstep(0.035, 0.0, abs(fract((P.y + 9.0) / 0.6) - 0.5) - 0.465);
    turf *= 1.0 - 0.32 * seam;
    col = turf; gMud = 0.0;
  }
}
if (margin && uGravel > 0.0 && fb2(P * 3.0) < uGravel * 1.4) { col = texture2D(tGravel, T * 0.8).rgb * vec3(0.95, 0.93, 0.9); gMud = 0.0; gFlat = 0.6; }
if ((drive || path) && P.y < 4.15 + uPave * 10.0) {
  vec3 pv = texture2D(tPave, T * 0.55).rgb * vec3(1.05, 0.98, 0.92);
  float edge = (drive && (P.x < 1.32 || P.x > 4.48)) || (path && (P.y < 4.27 || P.y > 5.33)) ? 1.0 : 0.0;
  col = mix(pv, pv * vec3(0.62, 0.6, 0.6), edge); gMud = 0.0; gPave = 1.0;
}
// the footpath, kerb and lane
if (P.y > 13.9 && P.y < 15.4) { vec3 cc = texture2D(tConc, T * 0.3).rgb * 0.92; float gl = max(smoothstep(0.02, 0.0, abs(fract(P.x / 0.9) - 0.5) - 0.48), smoothstep(0.02, 0.0, abs(fract((P.y - 13.9) / 0.75) - 0.5) - 0.48)); col = cc * (1.0 - 0.3 * gl); gMud = 0.0; gFlat = 1.0; }
if (P.y >= 15.4 && P.y < 15.55) { col = texture2D(tConc, T * 0.5).rgb * 1.05; gMud = 0.0; gFlat = 1.0; }
if (P.y >= 15.55 && P.y < 21.6) {
  float an = fb2(P * 1.7) * 0.5 + 0.5 * vn2(P * 31.0);
  col = vec3(0.045, 0.046, 0.048) * (0.75 + 0.5 * an);
  float mark = step(abs(P.y - 18.57), 0.05) * step(fract(P.x / 9.0), 0.33);
  col = mix(col, vec3(0.62), mark * 0.85);
  col *= 0.9 + 0.2 * fb2(P * 0.2);
  gMud = 0.0; gFlat = 1.0;
}
// contact shadow along the walls once they're up
col *= 1.0 - 0.42 * uWalls * smoothstep(0.7, 0.0, dHouse) * step(0.0, dHouse);
// open trenches
float dC = sdBox(P, vec2(4.35, 3.45));
if (abs(dC) < 0.3) { float s = perim(P); if (s < uDig && s >= uBack) discard; }
vec4 diffuseColor_ = vec4(col, 1.0);
diffuseColor *= diffuseColor_;
```

- Roughness is `mix(0.96, 0.9, gMud) - 0.12 * gPave - 0.06 * gFlat`. Normals mix the grass, mud and paving maps by `gMud` and `gPave`, flat where `gFlat`, with xy scaled by 0.85, turned to face up.
- Haze, added before `#include <opaque_fragment>`: `hz = 1 - exp(-pow(distance * uHazeK, 1.5))` with `uHazeK = 1/340`, and `outgoingLight = mix(outgoingLight, uHaze, hz)`.

**Under it:**

- **Trench walls and floor:** quads at ±0.3 m from the centre line, 1 m deep, textured with the soil wall and mud, darker with depth, discarded where `perim < uBack` or `perim ≥ uDig`.
- **Footings:** a concrete strip in the trench. `vFill = clamp((uPour * 1.15 - perim) / 0.12, 0, 1)` and `y = -1 + 0.7 * vFill`, so concrete runs round the trench. Fresh concrete is darker (×0.6) and shiny (roughness 0.1), drying over 0.7 weeks.
- **Floor layers,** each swept from front to back with a wavy edge:

| Layer | y | Weeks |
|---|---|---|
| Hardcore (gravel) | 0.012 | 4.7–4.95 |
| Membrane `0x1c2733` | 0.02 | 4.95–5.1 |
| Insulation `0xc9ccd0`, metalness 0.55, jointed at 1.2 × 2.4 m | 0.06 | 5.1–5.3 |
| Slab (concrete, wet at first) | 0.15 | 5.32–5.85 |

### 5.9 The site

- **Setting out:** at each corner, 1.6 m outside the walls, two profile boards (1.3 × 0.15 m at y 0.62) on pegs, from week 0.62, gone at 6.2. Four `#dcff4a` string lines (`Line2`, 1.6 px, y 0.7) are drawn from one end to the other along the wall faces, 0.28 weeks each, starting at 0.95, 1.05, 1.15 and 1.25, gone at week 2.
- **Scaffold:** lifts at 1.5, 2.85, 4.2 and 5.55 m, arriving at weeks 7.85, 10.25, 13.45 and 15.8. Tubes have a 24.2 mm radius. Two rows of uprights stand 0.32 and 1.32 m from the wall, at most 2.1 m apart, each on a sole board. Every lift has ledgers (one inside; three outside at -0.06, +0.5 and +0.98 m, as rails), a transom at each pair of uprights, four boards 225 mm wide in lengths of up to 3 m, and a 150 mm toe board. The front and back have diagonal braces. It comes down from the top: a part at height `y` leaves at `22.65 + (1 - y/7) * 0.65`.
- **Fence:** the plot is x ±11, z -8.5 to 13.4, with a gate at x 1.0–4.9 in the front. Steel panels up to 3.45 m long and 2 m high, with a mesh drawn in the shader (50 × 100 mm, anti-aliased with `fwidth`, fading to 30% opacity at a distance), on dark plastic feet. Panels leave one by one from week 24.25.
- **Board:** 2.4 × 1.2 m at `(7.4, 1.55, 13.52)`, a 1200×600 canvas: `#1f2a24` with brick-red bands, the brick mark, "BRICKFIELD & SONS", "BUILDERS IN HERTFORD SINCE 1961", "A new four-bedroom home", "Plot 1, Orchard Lane · Ready July 2026" and "Considerate builders on site" beside a lime bar. Redraw it when the fonts are ready. Hidden from week 24.42.
- **Brick packs:** six pallets of 180 bricks at x 6.9, 8.1, 9.3 and z 6.2 (delivered week 5.6), 7.5 (week 11.3). They empty from the top, brick by brick, over weeks 6–8.2, 8.2–10.4, 10.4–11.6, 11.6–13.6, 13.6–15.6 and 15.6–17.4.
- **Spoil heap:** a lumpy half sphere in mud at `(8.0, -0.05, -5.8)`, growing as the trench is dug, shrinking at backfill, gone by 23.5.
- **Skip:** yellow `0xd99a17`, a tapered box 3.5 m long at the top, with rubble, at `(-8.3, 0, -5.6)`, weeks 1.95–23.7.
- **Props** (loaded late, no harm if they fail): nine cement bags 0.62 m long, stacked on a pallet near `(-6.4, 0.13, 4.9)`, weeks 3.45–22.1; a 3.4 m ladder leaning on the front scaffold, 7.85–22.75; a spade in the spoil heap, 2.3–23.0.
- **Distance:** two rings of hedges and trees, radius 300 and 520 m, jagged silhouettes from 1-D noise, mixed 50% and 72% into the haze. Two street lamps at x -15 and 24, z 15.15, 5.6 m high.

### 5.10 The drawing

Over the empty field the finished house is drawn in white lines: walls, gables, roof edges, all openings and the chimney (`LineSegments2`, 1.35 px, opacity 0.92). At the start one long dash runs along the whole length, so the drawing draws itself in 2.6 s with a cubic ease-out, starting 0.45 s after the loader leaves. It fades between weeks 0.35 and 1.5.

### 5.11 Camera

Position, target and field of view at key weeks:

```js
const KEYS = [
  [0.0, [15.8, 5.0, 26.0], [0.3, 3.5, 0.6], 34],
  [0.6, [9.5, 9.5, 19], [0, 0.2, 1.2], 32],
  [1.7, [3.5, 15, 13.5], [0, -0.2, 0.8], 34],
  [2.6, [-8.8, 4.2, 9.6], [-3.6, -0.6, 3.0], 34],
  [3.6, [-6.2, 3.2, 7.6], [-2.6, -0.5, 3.1], 32],
  [5.0, [8.8, 7.8, 11.5], [0.4, 0.0, 0.0], 32],
  [6.4, [7.0, 2.3, 7.9], [3.0, 0.7, 3.2], 34],
  [8.6, [8.4, 3.0, 10.4], [1.8, 1.2, 2.0], 32],
  [10.3, [-9.5, 5.0, 12.0], [0, 1.9, 0.6], 32],
  [11.2, [-6.5, 10.5, 6.5], [0, 2.4, 0], 34],
  [14.0, [-15.0, 6.0, -5.0], [0, 3.4, 0], 32],
  [16.6, [-11.0, 7.4, 13.0], [0, 4.4, 0], 32],
  [18.0, [10.5, 14.0, 12.5], [0, 5.6, 0], 32],
  [20.2, [13.5, 9.0, 10.5], [0, 5.3, 0], 32],
  [21.9, [6.8, 3.6, 14.0], [0.2, 2.9, 2.6], 32],
  [23.6, [-12.0, 6.8, 18.0], [0.6, 2.4, 2.4], 32],
  [25.0, [13.8, 2.6, 20.0], [0.2, 3.7, 0.6], 32],
  [26.0, [11.8, 2.2, 19.0], [0, 3.9, 0.3], 32],
];
const posCurve = new THREE.CatmullRomCurve3(KEYS.map((k) => V(...k[1])), false, 'centripetal');
const tgtCurve = new THREE.CatmullRomCurve3(KEYS.map((k) => V(...k[2])), false, 'centripetal');
const keyParam = (w) => { // week → 0..1 along the key list, eased at each key
  if (w <= KEYS[0][0]) return 0;
  for (let i = 1; i < KEYS.length; i++) if (w <= KEYS[i][0]) { const f = (w - KEYS[i - 1][0]) / (KEYS[i][0] - KEYS[i - 1][0]); const e = f * f * (3 - 2 * f); return (i - 1 + mix(f, e, 0.55)) / (KEYS.length - 1); }
  return 1;
};
const fovAt = (w) => { for (let i = 1; i < KEYS.length; i++) if (w <= KEYS[i][0]) return mix(KEYS[i - 1][3], KEYS[i][3], ss(KEYS[i - 1][0], KEYS[i][0], w)); return KEYS[KEYS.length - 1][3]; };
```

Then each frame:

- Past the last diary entry, turn the camera slowly round the house: `min(screens scrolled, 3) * 0.32` radians.
- If the aspect is below 1.15, move back by `clamp(1.15 / aspect, 1, 2.1) ^ 0.8`. If it is below 1, add 6° to the field of view.
- A phone on its side uses the wide framing; nothing extra is needed for it.
- A mouse shifts the camera by up to 0.5 m sideways and 0.25 m vertically, smoothed at rate 3.

### 5.12 Labels

HTML labels follow 3D points with SVG leader lines. `dim` notes are dimension lines with end ticks; `call` notes are a dark tag beside a dot. Each fades in over 0.15 weeks and out over the last 0.15.

```js
const NOTES = [
  { kind: 'dim', a: V(-HX, 0.72, HZ + 1.15), b: V(HX, 0.72, HZ + 1.15), text: '9.00 m', w0: 1.0, w1: 2.1 },
  { kind: 'dim', a: V(HX + 1.15, 0.72, HZ), b: V(HX + 1.15, 0.72, -HZ), text: '7.20 m', w0: 1.1, w1: 2.1 },
  { kind: 'call', p: V(-4.35, -0.5, 3.45), text: 'Trench', sub: '600 × 1,000 mm, into clay', w0: 2.35, w1: 3.05 },
  { kind: 'call', p: V(-2.0, -0.3, 3.45), text: 'Footings', sub: 'C25 concrete, 13.1 m³', w0: 3.15, w1: 3.85 },
  { kind: 'call', p: V(0.8, 0.2, -0.4), text: 'Slab', sub: '100 mm concrete on 100 mm insulation', w0: 5.35, w1: 6.05 },
  { kind: 'call', p: V(3.1, 0.9, HZ), text: () => OPTIONS.brick[choice.brick].name, sub: 'facing brick, stretcher bond', w0: 6.9, w1: 9.6 },
  { kind: 'call', p: V(1.0, 2.85, -1.0), text: 'Joists', sub: '220 mm deep, at 400 mm', w0: 10.75, w1: 11.45 },
  { kind: 'call', p: V(-HX, 6.4, 0.6), text: 'Gable', sub: 'cut to a 40° pitch', w0: 16.4, w1: 17.4 },
  { kind: 'call', p: V(0.3, 7.2, 1.2), text: 'Trusses', sub: '15, at 600 mm centres', w0: 17.75, w1: 18.6 },
  { kind: 'call', p: V(-1.5, 7.1, 1.9), text: () => OPTIONS.tile[choice.tile].name, sub: 'plain tiles, nailed every fourth course', w0: 19.4, w1: 21.1 },
  { kind: 'call', p: V(2.7, 1.5, HZ), text: 'Windows', sub: () => `A-rated, ${OPTIONS.frame[choice.frame].name.toLowerCase()}`, w0: 21.9, w1: 22.7 },
];
```

A tag sits 46 px right of its point (or 30 px to the left if the point is past 62% of the width) and 74 px above it, at least 64 px from the top, and stays inside the stage.

### 5.13 What each week does

```js
function setWeek(w) {
  WEEK.value = w;
  G.uStrip.value = ss(1.6, 2.05, w) * (1 - 0);
  G.uDig.value = lin(2.05, 2.95, w) * 1.001;
  POUR.uPour.value = lin(3.0, 3.55, w);
  G.uBack.value = lin(4.45, 4.7, w) * 1.001;
  for (const [U, t0, t1] of SLAB) U.uP.value = lin(t0, t1, w);
  MEM.value = lin(18.5, 18.78, w);
  G.uWalls.value = ss(6.0, 7.5, w);
  G.uTurf.value = lin(23.0, 24.2, w);
  G.uPave.value = lin(23.15, 23.75, w);
  G.uGravel.value = lin(22.95, 23.2, w);
  // strings
  strings.forEach((s, i) => {
    const k = ss(s.t0, s.t0 + 0.28, w) * (1 - step(2.0, w)), l = stringObjs[i];
    l.visible = k > 0.002;
    if (l.visible) { const e = s.a.clone().lerp(s.b, k); l.geometry.setPositions([s.a.x, s.a.y, s.a.z, e.x, e.y, e.z]); }
  });
  ghostMat.opacity = 0.92 * (1 - ss(0.35, 1.5, w)); ghost.visible = ghostMat.opacity > 0.003;
  // heap, skip, props
  const hh = 1.25 * ss(2.05, 2.95, w) * (1 - 0.3 * ss(4.45, 4.7, w)) * (1 - ss(23.0, 23.5, w));
  heap.visible = hh > 0.01; heap.scale.set(2.7 * (0.6 + 0.4 * Math.min(1, hh / 0.5)), Math.max(hh, 0.001), 2.1 * (0.6 + 0.4 * Math.min(1, hh / 0.5)));
  skip.visible = w > 1.95 && w < 23.7; skip.position.y = 1.4 * (1 - ss(1.95, 2.15, w)) + 1.4 * ss(23.5, 23.7, w);
  props.bags.forEach((b, i) => { b.visible = w > 3.45 && w < 22.1 - i * 0.04; b.position.y = b.userData.y + 1.2 * (1 - ss(3.45, 3.6, w)); });
  if (props.ladder) props.ladder.visible = w > liftT[0] && w < 22.75;
  if (props.spade) { props.spade.visible = w > 2.3 && w < 23.0; props.spade.position.y = 0.9 + 0.35 * hh - 0.45; }
  board.visible = boardBack.visible = w < 24.42;
  // dusk
  dusk = ss(24.75, 25.7, w);
  DUSK.value = dusk;
  renderer.toneMappingExposure = mix(0.9, 1.05, dusk);
  scene.environmentIntensity = mix(0.72, 0.11, dusk);
  sun.intensity = mix(4.2, 0.55, dusk);
  sun.color.copy(sunColDay).lerp(new THREE.Color(1.0, 0.5, 0.28), dusk);
  sun.position.copy(sunDirDay).lerp(sunDirDusk, dusk).normalize().multiplyScalar(40).add(sun.target.position);
  skyU.uDusk.value = dusk;
  G.uHaze.value.copy(hazeDay).lerp(hazeDusk, dusk);
  porch.intensity = 5 * ss(25.1, 25.3, w);
  porchLamp.material.emissiveIntensity = 2.2 * ss(25.1, 25.3, w); porchLamp.visible = w > 22.3;
  lampHeads.forEach((m, i) => { m.emissiveIntensity = 3.5 * ss(25.0 + i * 0.1, 25.15 + i * 0.1, w); });
  updateLive(w);
}
```

- `ss` is smoothstep, `lin` a clamped 0–1 ramp, `mix` a lerp, and `step(a, x)` is 1 when `x ≥ a`.
- The live diary numbers count arrivals: bricks and tiles with `aT ≤ w` (binary search in a sorted copy), footing concrete `13.1 * lin(3.0, 3.55, w)` and slab `5.5 * lin(5.32, 5.85, w)`, one decimal.

## 6. Interactions

- **Scroll** moves the weeks, both ways.
- **Programme bar:** press to glide to that week (1.4 s), drag to scrub at once, left and right arrow keys for one week. It works by scrolling the page, so the diary and the house always agree.
- **Pickers:** choosing an option sets `aria-pressed`, the name, the ledger, the HUD, the hero price and the instance colours. Each brick keeps its own random number, so a new palette keeps its pattern. Bricks also change mortar and flash; packs and chimney follow. All frames take the frame colour.
- **Anchor links** scroll with Lenis (1.6 s, ease `1 - (1 - x)^4`).
- Bedrooms and the form are described in 4.5.

URL switches: `?w=12.5` holds the scene at one week, `?fps` shows a frame counter, `?q=N` holds a quality level (section 9).

## 7. Motion

- Lenis `{ duration: 1.15, easing: x => 1 - (1 - x)^3.2, smoothWheel: true }` with its own `requestAnimationFrame` loop, stopped until loading ends.
- CSS ease: `cubic-bezier(.2, .7, .1, 1)`. Hover lifts are 2px over .4s; borders and backgrounds .25–.3s.
- Loading: 4% at the start, up to 35% with the day sky, up to 70% with the first textures, 42% once the sky is processed, 78% when all are in, 100% after the first render. The bar only moves forward. Then wait 350 ms, remove `loading` and `lock`, fade the loader, start Lenis and play the drawing.
- There are no scroll reveals in the diary. The house is the motion.

## 8. Responsive behaviour

- **≤599px, or ≤899px in portrait:** the house is on top and the diary runs below it.
  - `--stage-h` is 52svh. The stage is full width and fixed at the top, z-index 3, with a hairline shadow. `main` is full width, padded down by the stage height.
  - The header is fixed over the house, 58px high, on a dark-to-clear gradient, with a white brand (12.5px). Only the "Book a visit" pill remains; `.visit` is hidden.
  - Entries are 20% shorter (`--len * .8vh`), padding `0 18px 0 40px`; their text sticks just below the stage. h2 30px, text 16px, h1 `clamp(38px, 10.5vw, 52px)`. The margin line is at 22px.
  - Facts are hidden in entries that have a picker. Swatches are 34px high.
  - HUD: 10px insets, 14px gap. It keeps the week (26px), the date, the track and the money (16px); labels, stage names and trade are hidden. No text in it is smaller than 11px.
  - Form fields are one column.
- **The same layout at ≤780px high:** the stage is 45svh, h2 26px, text 15px, swatches 28px, tighter padding, and stamps show only the week and date.
- **A phone on its side** (≥600px wide, ≤520px high, landscape): the split screen stays, diary on the left and house on the right.
  - `--panel` is 46vw and `--stage-h` 100svh. The header is 48px high with one text link, "Book a visit" (`a.m`), on a single line; `.visit` is hidden. Diary padding is 34px left and 16px right, with the margin line at 20px.
  - h1 34px, h2 24px, text 14.5px/1.45, 14px above and below each entry. The scroll cue is hidden. Swatches are 26px high.
  - HUD: 10px insets, 12px gap; week 24px, date 11px, money 15px without the "of" line; labels, stage names and trade are hidden. Form fields are one column.
- Other landscape windows from 600px wide keep the desktop layout.
- **Touch (`hover: none`):** the programme bar's touch area reaches 12px above and below it.
- In the script, narrow screens use a different scroll reference (just below the stage) and view offset (60). The camera steps back on tall aspects (5.11).

## 9. Performance

- About 20,000 parts are drawn as some twenty instanced meshes. The CPU sets a few uniforms per frame; no per-instance work happens on scroll.
- **Render on demand.** A `dirty` flag is set by a change of week, camera, size or option, or when a prop arrives. A still page does not render. Shadows re-render only when the week changes, a prop arrives or the shadow map changes size.
- **Quality governor.** Measure real frame times and move between quality levels, lowest first. Each level is a pixel ratio and an effects switch: 0.75, 1 and 1.25 with effects low; 1.5, 1.75 and 2 with effects full. Leave out levels above `min(devicePixelRatio, 1.75)` (2 on touch), but always keep 0.75 and 1. Start at the highest level that is not above 1.5.
  - Count a frame only if it and the one before it were drawn; a still page says nothing about speed. Skip the first 30 frames, 12 frames after each change, and any gap over 150 ms. Then average every 40 frames.
  - Average over 20.5 ms: go down one level, and rule out the level that was too slow, apart from the one second chance below, so the picture does not bounce between two levels. Under 12.5 ms: go up one level, if that is still allowed.
  - Second chance: stutter while the page loads can cost a level the device could really hold, and on a 60 Hz screen the average never gets under 12.5 ms. So after four averages in a row under 17.6 ms, go up one level, never above the starting one. Each level gets this once; if it is too slow again, it stays ruled out.
  - Some phones lock to 30 fps to save battery, and a lower level cannot help them. A step down that leaves the average above 93% of what it was counts as useless. After two useless steps in a row, with the average between 30 and 36 ms, go back to the starting level and stop adjusting.
  - `?q=N` in the URL holds one level for inspection (0 is the lowest; numbers above the top level give the top level).
  - **Effects full:** the shadow map is 4096 (2048 on touch) and follows every change of week. **Effects low:** it is 1024, and while the week is changing it is redrawn only every third frame. Effects are full when the page opens; the switch takes effect from the first change of level. Changing the size means disposing of the old map; redraw it at once, so no frame is drawn without shadows.
- Phones load the 1k sky and flat stand-ins for the relief maps (section 1).
- Every program is compiled behind the loader: `compileAsync` with week 26 and dusk set, then one direct and one composer render, with a frame's pause between.
- Only the first eight textures and the day sky are waited for (at most 14 s each). Timber, paving, plywood, gravel, props and the dusk sky load after the page is shown.
- Bloom runs only at dusk.
- HUD, live numbers and labels write to the DOM only when they change.

## 10. Accessibility and honesty

- The diary is ordinary text in order; nothing important is only in the canvas, which has a descriptive `aria-label`. Notes and loader are `aria-hidden`.
- The programme bar is a real slider with a label, values and arrow keys. Pickers use `aria-pressed`. Bedrooms and days are labelled radios. Inputs have labels and `autocomplete`. The booking result is `aria-live="polite"`.
- `prefers-reduced-motion: reduce`: no Lenis, the drawing appears complete, and the scroll cue is still. The build follows the scroll as before.
- **Without WebGL 2, or if the scene fails:** add `fallback` to `<html>`. The canvas and programme bar are hidden, the stage becomes `linear-gradient(#bcd0dc, #e9dfcf 62%, #8b9a6b 62%, #6d7b52)`, and all text, pickers, prices and the form still work.
- The footer and meta description say that the business is a sample and that people, house, prices and dates are invented. The form says that nothing was sent.

## 11. Acceptance checklist

1. A small wall of 17 bricks fills up with the loading percentage, then fades. A white line drawing of a house draws itself over an empty field.
2. The diary is on the left on ruled paper with a red margin line; the plot fills the right; the dark programme bar shows week 00, "Mon, 5 Jan 2026", "Site set-up", £34,860 of £348,600.
3. Scrolling pegs out the plot with lime strings, digs the trench round the house from the front-left corner, pours concrete along it, and lays blockwork and a slab.
4. From week 6 brick courses rise corners first. Bond, soldier courses, sills and the two leaves are visible close up. The brick counter climbs to 9,765 and the packs by the drive empty.
5. Scaffold lifts appear just ahead of the wall. Joists and boards go in during week 11.
6. Fifteen trusses drop in, then membrane, battens and tiles from eaves to ridge on both slopes, with a chimney through them. The tile counter reaches 5,474.
7. Changing brick, tile or frames recolours the house at once and updates the ledger, HUD and hero price. Reclaimed multi, Weathered grey and Sage green together give £355,100.
8. In week 23 the scaffold comes down from the top, the drive is paved, and turf rolls out across the plot. The HUD shows £244,020 paid at the base price.
9. In the last weeks the light turns to dusk, windows light up one after another, the porch lamp comes on, and lights have a soft glow. The HUD reads 26/26, "Fri, 3 Jul 2026", with the full price paid.
10. Scrolling back takes everything apart again, with no leftovers.
11. Dragging the programme bar scrubs the build and the diary together. Arrow keys move one week.
12. Shadows fall behind the house and to its right, and match every part, including parts in flight.
13. With no input the page stops rendering. On a slow device it settles at a lower quality level and stays there.
14. At 390×844 the house stays on top and the diary scrolls beneath it, and no label leaves the stage. At 844×390 the diary is on the left and the house on the right, with a compact bar below it.
15. A valid form shows a personal message with the chosen day, and says nothing was sent. The footer disclaimer and Poly Haven credit are visible.
