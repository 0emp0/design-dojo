# Casa Aurelia: recreation prompt

A one-page site for Casa Aurelia, a fictional estate agent in Porto. The hero and every listing are live 360° photographs, and each home opens into a full-screen walk-through with a floor plan that turns with you. Live page: https://emp0-landing.vercel.app/services/web-design/casa-aurelia

Paste everything below the line into the model.

---

Build a single-page website for "Casa Aurelia", a sample estate agent site. Every value below comes from the reference build. Use them exactly; do not round, restyle or add features.

## 1. Deliverable and tech constraints

- One static file, `index.html`, with inline `<style>` and one inline `<script type="module">`, plus a folder `pano/` of 36 JPEGs beside it (section 5.2). No build step and no npm. Everything else loads from CDNs.
- `<html lang="en">`. Head:
  - `<meta charset="utf-8">` and `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`
  - `<title>Casa Aurelia</title>`
  - `<meta name="description" content="Homes in Porto, the Douro and the Minho, each one photographed in 360° so you can walk through it before you visit. A sample business by Emp0.">`
  - `<meta name="theme-color" content="#efeae2">`
- Favicon, an inline SVG data URI with a 24×24 viewBox: a `rect` 24×24, `rx=5`, fill `#1f3f7a`; a diamond `path d="M12 4l8 8-8 8-8-8z"`, no fill, stroke `#efeae2`, width 1.6; a `circle cx=12 cy=12 r=2.2` filled `#efeae2`.
- Preconnects: `https://fonts.googleapis.com` and `https://fonts.gstatic.com` (crossorigin).
- Classic scripts in the head, in this order:
  - `https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js`
  - `https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/ScrollTrigger.min.js`
  - `https://cdn.jsdelivr.net/npm/lenis@1.1.13/dist/lenis.min.js`
- Import map, verbatim. The only module import is `import * as THREE from 'three'`; no addons are used.

```html
<script type="importmap">
{ "imports": { "three": "https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js" } }
</script>
```

- Panorama URLs are built from the page's own path, so the page works with and without a trailing slash: `BASE = location.pathname.endsWith('/') ? location.pathname : location.pathname + '/'`, then `` `${BASE}pano/${room}-${size}.jpg` ``. Because of this, open the site as a folder URL (`/casa-aurelia/`), not as `/casa-aurelia/index.html`. Serve it over HTTP; the image loader uses `fetch`, which fails on `file://`.
- Licences: the panoramas are Poly Haven photographs (CC0) and the footer credits them. The source does not state licences for the fonts or libraries.

## 2. Concept

Casa Aurelia is a fictional agency that sells about twelve homes a year in Porto, the Douro and the Minho. The idea is "Walk through it before you visit". The first thing you see is not a photo of a house but the inside of one: a glass room above a gorge, filling the screen, drifting slowly, that you can drag to look around.

There is one WebGL canvas, fixed behind the whole page. The hero, each of the four listing pictures and the full-screen tour are all scissored viewports of that one canvas, drawn wherever their DOM elements happen to be. That makes the signature move possible: click a listing and its window grows without a cut until it is the whole screen, and you are standing in the room.

Inside a home you drag to look, click a door to turn towards it, lean in and dissolve into the next room, and open small hotspots that describe what you see. A floor plan in the corner shows the rooms, and its cone turns with your view. When you leave, the picture shrinks back into the listing it came from, now showing the last room you were in.

The look is warm paper, a high-contrast serif and azulejo blue. The tile pattern in the loader, the "Selling" section and the footer band is drawn in code.

## 3. Art direction

### CSS custom properties (exact)

```css
  :root {
    --paper: #efeae2;
    --paper-2: #e6dfd4;
    --ink: #1b1916;
    --ink-2: rgba(27, 25, 22, .64);
    --ink-3: rgba(27, 25, 22, .4);
    --line: rgba(27, 25, 22, .14);
    --azul: #1f3f7a;
    --azul-2: #2d5aa6;
    --white: #fbf8f3;
    --white-2: rgba(251, 248, 243, .72);
    --white-3: rgba(251, 248, 243, .45);
    --display: "Newsreader", "Times New Roman", serif;
    --sans: "Inter Tight", system-ui, sans-serif;
    --gutter: clamp(16px, 3.6vw, 56px);
    --ease: cubic-bezier(.19, 1, .22, 1);
  }
```

Colours used directly: green status dot `#9fe0b0`; window glass on the plan `#9fd0ff`; tile background `#f3eee5` with tile ink `#1f3f7a`; dark glass panels `rgba(20, 18, 16, .45)` and `.5`.

### Fonts

- URL: `https://fonts.googleapis.com/css2?family=Newsreader:ital,opsz,wght@0,6..72,200..800;1,6..72,200..800&family=Inter+Tight:wght@300..700&display=swap`
- **Newsreader** (variable, with optical sizes, roman and italic) for headings, prices, the wordmark and the intro statement. Large headings are light: weight 300. The second line of each heading is an `em` in true italic.
- **Inter Tight** for body text and UI.

### Base styles

- `* { box-sizing: border-box }`. `html` has background `--paper`.
- `body`: margin 0, background `--paper`, colour `--ink`, `--sans` at 15px, line-height 1.55, `-webkit-font-smoothing: antialiased`, `overflow-x: hidden`. `body.loading` and `body.touring` have `overflow: hidden`.
- Lenis CSS: `html.lenis, html.lenis body { height: auto }` and `.lenis.lenis-smooth { scroll-behavior: auto !important }`.
- Links inherit colour and have no underline. Buttons, inputs and selects inherit font and colour. Buttons have no background, border or padding and a pointer cursor.
- `:focus-visible`: 2px solid `--azul-2`, offset 3px, radius 3px.
- `h1, h2, h3`: `--display`, weight 350, margin 0, letter-spacing -0.02em, `font-optical-sizing: auto`.
- `.small`: 11px, letter-spacing .16em, uppercase, weight 500.

### Key sizes

| element | size | line-height | letter-spacing | weight |
|---|---|---|---|---|
| hero h1 | `clamp(48px, 7.2vw, 124px)` | .9 | -0.035em | 300 |
| intro statement | `clamp(28px, 2.9vw, 46px)` | 1.14 | -0.015em | 300 |
| homes h2 | `clamp(44px, 5.4vw, 92px)` | .92 | -0.03em | 300 |
| selling h2, contact h2 | `clamp(44px, 5vw, 84px)` | .92 | -0.03em | 300 |
| listing h3 | `clamp(36px, 3.4vw, 58px)` | .95 | -0.03em | 350 |
| accordion summary | `clamp(22px, 1.9vw, 30px)` | inherited | normal | 350 |
| panel h3 | 40px | .95 | -0.03em | 350 |

### Buttons

- `.btn`: inline-flex, centred, gap 10px, padding 11px 18px, radius 2px, 1px solid `currentColor`, weight 500, 14px, no wrapping. Background, colour and border colour transition over .3s. An `svg` inside is 14×14px.
- `.solid`: background and border `--ink`, colour `--paper`; on hover both become `--azul`.
- `.ghost:hover`: background and border `--ink`, colour `--paper`.
- Any `.btn` in the nav while the nav is over the hero (`.nav:not(.paper)`): on hover, background and border `--white`, colour `--ink`.
- The right arrow used in buttons is `<svg viewBox="0 0 14 14" fill="none" stroke="currentColor" stroke-width="1.4"><path d="M2 7h10M8 3l4 4-4 4"/></svg>`.

Corners are nearly square throughout: 2px for buttons, windows and tags, 3px for dark panels. Only the door hotspots are pills.

### Layers (z-index)

Canvas 1; `main` and `footer` 2 (relative); nav 20; canvas while touring 30; tour UI 40; scrim 55; side panels 60; custom cursor 90 (95 while touring); fps overlay 99; loader 100. The canvas is below `main`, so the listing windows must be transparent holes in the page: sections have no background of their own except "Selling", and the paper colour comes from `body` and `html` behind the canvas, whose clear colour is fully transparent.

## 4. Page structure (in DOM order)

### 4.1 Canvas and cursor

- `canvas#gl` (`aria-hidden="true"`): fixed, inset 0, 100% × 100%, `pointer-events: none`.
- `div.cursor#cursor` (`aria-hidden="true"`) holding `<b>Drag</b>`. The div is a fixed 0×0 point that GSAP moves. The `b` is a 76px circle centred on it (left and top -38px), `rgba(251, 248, 243, .94)`, ink text, 11px, .14em, uppercase, weight 600. It is `scale(0)` and transitions to `scale(1)` over .45s `--ease` when the div has `.on`. Hidden under `@media (hover: none)`.

### 4.2 Loader `#loader` (`aria-hidden="true"`)

- Fixed, inset 0, `--paper`, content centred by grid.
- `.tiles#tiles`: a grid of 3 columns of 64px, no gap, `perspective: 600px`. JS adds 9 `<i>` tiles, 64×64px, each with the azulejo data URL as background, `background-size: cover`, starting at `rotateY(90deg)` and opacity 0.
- `.loader-word` (26px top margin, centred): `<b>Casa Aurelia</b>` (display, weight 400, 26px, -0.01em) and `<span class="small" id="load-n">0%</span>` (block, 4px top margin, `--ink-3`, tabular numerals).

### 4.3 Nav `header.nav#nav`

- Fixed at the top, flex, space-between, padding `22px var(--gutter)`, colour `--white`. Transitions: colour and background .5s, transform .7s `--ease`.
- `.paper` (past the hero): colour `--ink`, background `rgba(239, 234, 226, .82)`, `backdrop-filter: blur(14px)` with the `-webkit-` prefix. `.hide` and `body.touring .nav`: `translateY(-110%)`.
- Left: `a.brand` (href `#top`; flex, baseline, gap 10px) with `<b>Casa Aurelia</b>` (display 450, 23px, -0.015em) and `<span class="small">Porto</span>` at opacity .6.
- Right: `nav.nav-links` (flex, gap 30px, 14px): "Homes" (`#homes`), "Selling" (`#selling`), "Contact" (`#contact`), then `a.btn` "Arrange a viewing" (`href="#contact"`, `data-viewing`). Text links are at opacity .82 and go to 1 on hover (.3s).

### 4.4 Hero `section.hero#hero`

- `aria-label="A 360-degree view inside The Glasshouse. Drag to look around."` Height 100svh, min-height 620px, `cursor: grab` (`grabbing` with `.dragging`), `touch-action: pan-y`.
- `.hero-shade`: absolute, full, no pointer events, `linear-gradient(180deg, rgba(10, 9, 8, .38) 0%, rgba(10, 9, 8, 0) 22%, rgba(10, 9, 8, 0) 48%, rgba(10, 9, 8, .62) 100%)`.
- `.drag-hint#drag-hint`: centred both ways, flex, gap 12px, white, 12px, .14em, uppercase, text shadow `0 1px 12px rgba(0, 0, 0, .3)`, no pointer events. It holds a 44×14px double-ended arrow (`viewBox="0 0 44 14"`, stroke 1.2, `path d="M1 7h42M6 2 1 7l5 5M38 2l5 5-5 5"`) and "Drag to look around". `.gone` fades it out over .8s.
- `.hero-copy`: absolute, left and right `--gutter`, bottom `clamp(30px, 6vh, 64px)`, a grid `minmax(0, 1fr) auto` with gap 30px, aligned to the bottom, white, no pointer events.
  - Left: a `.small` line (`--white-2`, flex, gap 14px, 20px bottom margin) with a 7px `#9fe0b0` dot ringed by `0 0 0 4px rgba(159, 224, 176, .25)`, then "Featured · The Glasshouse, Miranda do Douro".
  - h1: "Walk through it" `<br>` "*before you visit.*"
  - Right, `.hero-side` (column, right-aligned, gap 16px, pointer events on): "€1,450,000" (display, 30px, line-height 1); "1 bedroom · 96 m² · 4.2 ha" (13px, `--white-2`); a button "Step inside" with the right arrow, `data-tour="glasshouse"`, white with ink text, `--azul` with white text on hover.

### 4.5 Intro `section.intro`

- A 12-column grid (`minmax(0, 1fr)`), gap `0 24px`, padding `clamp(90px, 14vh, 160px) var(--gutter) clamp(70px, 10vh, 120px)`.
- Columns 1/4: `.small` "Casa Aurelia" in `--ink-3`, 12px top padding.
- Columns 4/11: "We are a small agency in Porto. We sell about twelve homes a year in the city, the Douro and the Minho, and we photograph every room in 360°, so you can *walk through a home* before you book a visit." The `em` is `--azul`.
- `.regions`, columns 4/13: flex, 46px top margin, 1px `--line` top border. Three equal cells with padding `16px 20px 0 0`; each has a `b` (block, display 400, 22px) and a `span` (13.5px, `--ink-2`):
  - "Porto" / "Ribeira, Bonfim, Foz, Cedofeita"
  - "The Douro" / "From the valley quintas to the gorges at Miranda"
  - "The Minho" / "Farmhouses around Ponte de Lima"

### 4.6 Homes `section.homes#homes`

- Padding `0 var(--gutter) clamp(80px, 12vh, 140px)`.
- `.homes-head`: flex, space-between, bottom-aligned, gap 24px, 22px bottom padding, a 1px `--ink` bottom border, bottom margin `clamp(48px, 8vh, 90px)`.
  - h2: "Four homes" `<br>` "*this season*"
  - p (max-width 25rem, `--ink-2`): "Look around the first room of each home, then open it to walk through every room, with the floor plan beside you."
- `#home-list` is filled from the data in 4.10. Each `article.home` is a 12-column grid, gap `0 24px`, bottom-aligned, bottom margin `clamp(80px, 13vh, 150px)`. The window takes columns 1/8 and the text 9/13. Even homes are mirrored: window 6/13, text 1/5, both on row 1.
- `.window` (`data-view`, `role="button"`, `tabindex="0"`, `aria-label="Walk through {name}"`): relative, `aspect-ratio: 16 / 10.5`, radius 2px, `cursor: none` (`pointer` when there is no hover). It has no background; the canvas shows through. In its top-left corner (16px) sit two tags, gap 8px: "360°" (`--azul`, white) and "{n} rooms" or "1 room" (`rgba(251, 248, 243, .9)`, ink). Tags have padding 6px 10px, 11px, weight 600, .12em, uppercase, radius 2px.
- `.meta`, in order:
  - `.idx.small`: flex, space-between, `--ink-3`, 14px bottom padding, 1px `--line` bottom border, 22px bottom margin. "01 / 04" on the left; on the right the part of `place` after the first ", " ("Trás-os-Montes", "Porto", "Porto", "Minho").
  - h3 the name; `.place` (10px top margin, `--ink-2`); `.line` (margin 22px 0 26px, `--ink-2`, max-width 28rem).
  - `dl`: two equal columns, gap 14px 20px, 28px bottom margin. Each fact has a 1px `--line` top border and 8px top padding; `dt` is 11px, .14em, uppercase, `--ink-3`; `dd` is 16px with a 2px top margin.
  - `.price`: display, 34px, line-height 1, 22px bottom margin.
  - `.actions`: flex, wrap, gap 10px: solid "Walk through" with the arrow (`data-tour`) and ghost "Arrange a viewing" (`data-viewing` set to the home's id).

### 4.7 Selling `section.selling#selling`

- Background `--azul`, colour `--white`, padding `clamp(90px, 14vh, 160px) var(--gutter)`, 12-column grid, gap `0 24px`, relative, overflow hidden.
- `.tile-ghost#tile-ghost`: absolute, right and bottom -60px, 360×360px, opacity .08, the tile image at `background-size: 120px`, no pointer events.
- `.left`, columns 1/6: h2 "Selling" `<br>` "*with us*"; p (`--white-2`, max-width 24rem, 26px top margin): "We take on a few homes at a time and give each one our full attention, from the first visit to the deed."
- `.acc`, columns 7/13, with 1px `rgba(251, 248, 243, .25)` rules. Four native `<details>`, the first one open. Each `summary` is flex, space-between, baseline, gap 20px, padding 22px 0, no marker, and holds the title, a `span` number (sans, 12px, `--white-3`, .12em) and an `i`: a 14px plus built from two 1px bars, whose vertical bar rotates to 0 when open (.4s `--ease`). The answer has margin `-6px 0 24px`, `--white-2`, max-width 34rem.
  1. "A valuation within a week" (01): "We visit, measure and compare your home with what has sold nearby in the last two years. You get a written valuation and our honest view of the right asking price."
  2. "Every room photographed in 360°" (02): "We spend a morning photographing every room and the garden. Buyers can walk through your home online, so the people who book a visit are serious."
  3. "Visits by appointment only" (03): "No open days and no strangers wandering through. One of us is with every visitor, and we tell you who came and what they thought."
  4. "One fee, agreed up front" (04): "3% of the sale price plus VAT, paid only when the deed is signed. No listing fees and no charge for the photography."
- `form.valuation#valuation` (`novalidate`), columns 7/13: 44px top margin, grid `1fr 1fr auto`, gap 10px, bottom-aligned.
  - "Your address" (`#v-address`, `autocomplete="street-address"`, placeholder "Rua, number, town"); "Email" (`#v-email`, `type="email"`, `autocomplete="email"`, placeholder "you@example.com").
  - Labels: 11px, .14em, uppercase, `--white-3`, 6px bottom margin. Inputs: only a 1px `rgba(251, 248, 243, .4)` bottom border (`--white` on focus), padding 10px 0, 16px.
  - Button "Ask for a valuation": white with azul text; on hover transparent with white text.

### 4.8 Contact and footer

- `section.contact#contact`: 12 columns, gap `0 24px`, padding `clamp(90px, 13vh, 150px) var(--gutter) clamp(60px, 9vh, 100px)`.
  - h2, columns 1/7: "Come and" `<br>` "*see us*".
  - `.cols`, columns 8/13: two columns, gap 26px, aligned to the end. "Office" / "Rua das Flores 72`<br>`4050-265 Porto"; "Open" / "Monday to Saturday`<br>`10:00 to 19:00". Labels are `.small` in `--ink-3`. Below, spanning both, a solid button "Arrange a viewing" with the arrow (`data-viewing`, 8px top margin).
- `footer` (26px bottom padding):
  - `.azulejo-band#band`: 96px high, the tile at `background-size: 96px`, 1px `--line` borders above and below.
  - `.foot`: flex, space-between, wrap, gap 16px, padding `20px var(--gutter) 0`, 12.5px, `--ink-2`. "Casa Aurelia is a sample business. Emp0 made this site to show our web design work; the agency, homes and prices are not real." and "360° interiors: Poly Haven (CC0) · " followed by a link "Made by Emp0" to `https://emp0.com` in `--ink`.

### 4.9 Tour, scrim and panels (after the footer)

**Tour** `div.tour#tour` (`role="dialog"`, `aria-modal="true"`, `aria-label="Walk-through"`): fixed, inset 0, no pointer events, white, opacity 0 and `visibility: hidden`. It fades out over .5s; `.on` fades it in over .6s after a .35s delay. A `::before` lays `linear-gradient(180deg, rgba(10, 9, 8, .42) 0%, rgba(10, 9, 8, 0) 18%, rgba(10, 9, 8, 0) 78%, rgba(10, 9, 8, .38) 100%)` over the room. In order:

- `.drag#tour-drag`: full size, pointer events on, `cursor: grab`, `touch-action: none`, `aria-label="Drag to look around the room"`.
- `.hs-layer#hs-layer`: full size, no pointer events, overflow hidden; hotspots go here.
- `.tour-top`: absolute, `--gutter` left and right, top 22px, flex, space-between, gap 20px.
  - `button.back#tour-close` "All homes" with a left arrow (`path d="M12 7H2M6 3 2 7l4 4"`): padding 10px 16px, radius 2px, `rgba(251, 248, 243, .92)`, ink, 14px, weight 500; inverts to `--ink` on `--paper` text on hover.
  - `.tour-title`: centred, text shadow `0 1px 16px rgba(0, 0, 0, .35)`; `b#tour-name` (display 400, 26px, 1.1) and `span#tour-place` (13px, `--white-2`).
  - `.rooms#rooms` (`role="group"`, `aria-label="Rooms"`): flex, gap 4px, padding 4px, `rgba(20, 18, 16, .45)`, `blur(14px)`, radius 3px. One button per room: padding 8px 14px, 13px, `--white-2`, white on hover; `aria-pressed="true"` is white with ink text.
- `.plan#plan`: absolute, left `--gutter`, bottom 26px, 250px wide, 14px padding, `rgba(20, 18, 16, .5)`, `blur(16px)`, radius 3px. A `.small` row (`--white-3`, space-between, 8px bottom margin) with "Floor plan" and `#plan-room` (the current room), then `svg#plan-svg` (`aria-hidden`), 100% × 170px.
- `.info-btn`: absolute, right `--gutter`, bottom 26px. `button.btn.gyro#gyro` "Look with phone" (hidden above 900px) and `button.btn#info-open` "Details & viewing". Both are `rgba(251, 248, 243, .94)` with ink text; `--ink` with paper text on hover.
- `.tour-hint#tour-hint`: centred, bottom 34px, 12px, .14em, uppercase, text shadow `0 1px 12px rgba(0, 0, 0, .4)`: "Drag to look · Scroll to zoom" (on devices without hover: "Drag to look around"). `.gone` fades it over .8s.

**Hotspots** (`button.hs`, absolute at 0,0, moved by transform, `will-change: transform`):

- `.door`: a pill, flex, gap 10px, padding `7px 14px 7px 7px`, `rgba(251, 248, 243, .94)`, ink, 13px, weight 500, `transform-origin: 20px 50%`, shadow `0 8px 30px rgba(0, 0, 0, .25)`. It has a 26px `--azul` circle with a white 12px arrow (`viewBox="0 0 12 12"`, stroke 1.6, `path d="M2 6h8M6.5 2.5 10 6 6.5 9.5"`), then the name of the room it leads to. On hover the pill turns `--azul` with white text and the circle white with an azul arrow.
- `.feat`: 34×34px, margin `-17px 0 0 -17px`, `aria-label` = the title. Its `i` is a ring (1.5px white border, `rgba(20, 18, 16, .25)` fill) with a 6px white dot and an outer ring (inset -7px, 1px `rgba(251, 248, 243, .6)`) that runs `ping 2.4s var(--ease) infinite`: from `scale(.6)`, opacity 1 to `scale(1.4)`, opacity 0.
  - `.card`: absolute, left 46px, vertically centred, 240px wide, padding 14px 16px, radius 3px, `rgba(251, 248, 243, .96)`, shadow `0 10px 40px rgba(0, 0, 0, .25)`. Title `b` (display 450, 20px, 1.1, 4px bottom margin) and text (13.5px, `--ink-2`). It fades in (.3s) and slides 6px (.5s `--ease`) on hover, focus-visible or `.open`, when the ring also turns `--azul` and scales to 1.1. `.flip` puts the card on the left side (`right: 46px`).

**Scrim** `#scrim`: fixed, `rgba(15, 14, 12, .35)`, fades over .6s with `.on`.

**Panels** `aside.panel`: fixed to the right edge, full height, width `min(440px, 100%)`, `--paper`, padding `30px 32px 40px`, scrolls. Closed: `translateX(102%)` and hidden. `.on`: slides in over .8s `--ease` with shadow `-30px 0 80px rgba(0, 0, 0, .18)`. A round 40px close button (`data-close`, `aria-label="Close"`) sits 18px from the top right with a 16px cross (`path d="M3 3l10 10M13 3 3 13"`, stroke 1.4) and turns `--paper-2` on hover.

- `#details` (`aria-label="Home details"`): `.small` index, h3 name (margin 14px 0 8px), place, price (display, 30px, margin 22px 0), `p.desc` (`--ink-2`), the facts `dl` in the listing style (30px bottom margin), and a solid "Arrange a viewing" button with the arrow.
- `#viewing` (`aria-label="Arrange a viewing"`): `form#viewing-form` (`novalidate`):
  - `.small` "Arrange a viewing"; h3 "See it" `<br>` "*in person*".
  - Steps, each with an 18px vertical padding and a 1px `--line` top border. Step headers and field labels are 11px, .14em, uppercase, `--ink-3`.
  - "Home": `select#vw-home`, one option per home, `` `${name} · ${price}` ``.
  - "Day", with the first day's month name on the right (`#vw-month`): 8 radio chips for the next 8 days that are not Sundays, starting tomorrow, first one checked. Value is the local date `YYYY-MM-DD`; the label shows the short weekday (10.5px, .1em, uppercase, opacity .7) over the day number (display, 22px).
  - "Time": radio chips "10:00", "12:00", "15:00", "17:30", the first checked.
  - "Name" (`#vw-name`) and "Email" (`#vw-email`), underlined inputs at 16px with the right `autocomplete`.
  - Full-width solid submit "Request this viewing" (padding 15px, 22px top margin).
  - Chips: `min-width: 56px`, padding 9px 10px, 1px `--line` border, radius 2px, gap 6px between them; checked is `--ink` with paper text. The radios are visually hidden but focusable, with a 2px `--azul-2` outline on the label.
  - `.sent` (`aria-live="polite"`), shown instead of the form when `#viewing` has `.done`: `.small` "Requested"; h3 "We'll meet you" `<br>` "*at the door.*" (30px top margin); `p#vw-sent`; "On a real site this would reach the agency and send you a confirmation. This is a demo, so nothing was sent."; a ghost button "Arrange another" (`#vw-again`).

### 4.10 The homes (verbatim)

`u` and `v` are positions on each panorama, 0 to 1 across and down. `feats` are `[u, v, title, text]` and `doors` are `[u, v, room]`. `plan` is the room's rectangle in metres, centred on `x, y`, with y pointing down the page. `cal` is `[u0, a0]`: panorama position `u0` faces plan angle `a0` in degrees, where 0 is east (right) and 90 is south (down).

```js
const HOMES = [
  {
    id: 'glasshouse', name: 'The Glasshouse', place: 'Miranda do Douro, Trás-os-Montes', price: '€1,450,000',
    line: 'A single glass room on the edge of the plateau above the Douro gorges, with the view on three sides and a cast-iron stove for winter.',
    desc: 'Built in 2019 on the footprint of an old shepherd’s hut, the Glasshouse is one room of steel-framed glass on a stone base. The plateau falls away on three sides; the fourth wall holds a small kitchen and a cast-iron stove. It comes with 4.2 hectares of open hillside.',
    facts: [['Bedrooms', '1'], ['Interior', '96 m²'], ['Land', '4.2 ha'], ['Energy', 'A']],
    rooms: [
      { id: 'glasshouse', name: 'The glass room', start: 0.44, plan: { x: 0, y: 0, w: 12, h: 8, glass: ['n', 'e', 'w'] }, cal: [0.42, 270],
        feats: [[0.42, 0.47, 'The view', 'Across the plateau to the far side of the gorge. The glass faces north, east and west.'], [0.16, 0.56, 'Sleeping area', 'Two beds turned towards the morning sun.'], [0.81, 0.57, 'The table', 'Seats six, beside the kitchen.'], [0.955, 0.52, 'Cast-iron stove', 'Its flue runs straight up through the roof.']], doors: [] },
    ],
  },
  {
    id: 'flores', name: 'Rua das Flores, first floor', place: 'Ribeira, Porto', price: '€985,000',
    line: 'The first floor of a merchant’s house from 1893: original plaster ceilings, wide pine boards and tall windows over the street.',
    desc: 'A whole floor of a merchant’s house a few minutes’ walk from the river. The salon still has its 1893 plaster ceiling and marble fireplace, the study is panelled in bottle green, and the kitchen sits in the old stores at the back under a skylight. Sold with a cellar and shared use of the roof terrace.',
    facts: [['Bedrooms', '2'], ['Interior', '148 m²'], ['Ceilings', '4.1 m'], ['Built', '1893']],
    rooms: [
      { id: 'salon', name: 'Salon', start: 0.55, plan: { x: 0, y: 0, w: 8, h: 6 }, cal: [0.30, 180],
        feats: [[0.55, 0.43, 'Three street windows', 'Deep plastered reveals and a wide sill to sit on.'], [0.78, 0.52, 'Carved fireplace', 'Stone, with a plaster bust set into the wall above it.'], [0.5, 0.1, 'The old ceiling', 'Cornices and a weathered plaster ceiling, left as found for the next owner to decide.']],
        doors: [[0.30, 0.52, 'study'], [0.975, 0.5, 'kitchen']] },
      { id: 'study', name: 'Study', start: 0.4, plan: { x: -7, y: 0, w: 6, h: 6 }, cal: [0.90, 0],
        feats: [[0.3, 0.55, 'The green study', 'Bottle-green walls and a desk under the window.'], [0.58, 0.43, 'West windows', 'Evening light across the boards.'], [0.73, 0.82, 'Old floorboards', 'Wide pine boards, worn smooth by a century of feet.']],
        doors: [[0.90, 0.52, 'salon']] },
      { id: 'kitchen', name: 'Kitchen', start: 0.33, plan: { x: 0, y: 6, w: 7, h: 6 }, cal: [0.83, 270],
        feats: [[0.53, 0.52, 'The kitchen', 'A long kitchen in what were the merchant’s stores.'], [0.5, 0.11, 'Skylight', 'Daylight from above, over the worktop.'], [0.93, 0.5, 'Log store', 'Firewood stacked in a niche in the old wall.']],
        doors: [[0.83, 0.52, 'salon']] },
    ],
  },
  {
    id: 'bonfim', name: 'The Bonfim Loft', place: 'Bonfim, Porto', price: '€640,000',
    line: 'One floor of a former textile works: steel factory windows, a sleeping platform behind glass and a separate bathing room.',
    desc: 'A converted floor of a 1924 textile works in Bonfim, ten minutes from the centre. The main room keeps its four-metre steel windows and has a kitchen island and a sleeping platform behind a glass screen. Through the door, a bathing room with a clawfoot tub and French doors onto a narrow balcony.',
    facts: [['Bedrooms', '1'], ['Interior', '118 m²'], ['Windows', '4 m'], ['Built', '1924']],
    rooms: [
      { id: 'factory', name: 'Main room', start: 0.6, plan: { x: 0, y: 0, w: 12, h: 8 }, cal: [0.26, 180],
        feats: [[0.64, 0.44, 'Factory windows', 'Steel windows four metres tall, over a row of plane trees.'], [0.43, 0.6, 'Sleeping platform', 'A raised bed behind a glass screen.'], [0.1, 0.58, 'Kitchen', 'An island kitchen in oak and white tile.']],
        doors: [[0.26, 0.54, 'bath']] },
      { id: 'bath', name: 'Bathing room', start: 0.73, plan: { x: -10, y: 0, w: 8, h: 7 }, cal: [0.23, 0],
        feats: [[0.87, 0.6, 'Clawfoot bath', 'Cast iron, re-enamelled, under the window.'], [0.6, 0.48, 'French doors', 'Opening onto a narrow balcony.'], [0.52, 0.54, 'Arched mirror', 'Salvaged from a café in Rua de Santa Catarina.']],
        doors: [[0.23, 0.55, 'factory']] },
    ],
  },
  {
    id: 'carvalho', name: 'Quinta do Carvalho', place: 'Ponte de Lima, Minho', price: '€2,300,000',
    line: 'A whitewashed farmhouse in the green Minho hills, named after the oak that shades its terrace.',
    desc: 'A granite and whitewash farmhouse on 3.1 hectares of pasture running down towards the river Lima. Five bedrooms, a long drawing room with a wood-burning stove, and a terrace under an oak planted around 1870, which gives the quinta its name.',
    facts: [['Bedrooms', '5'], ['Interior', '410 m²'], ['Land', '3.1 ha'], ['The oak', 'c. 1870']],
    rooms: [
      { id: 'terrace', name: 'Terrace', start: 0.55, plan: { x: 0, y: 9.5, w: 16, h: 13, out: true }, cal: [0.55, 270],
        feats: [[0.88, 0.45, 'The oak', 'Planted around 1870. The quinta is named after it.'], [0.25, 0.55, 'The fields', '3.1 hectares of pasture around the house.'], [0.75, 0.6, 'Under the oak', 'Room for a long table in summer.']],
        doors: [[0.555, 0.5, 'drawing']] },
      { id: 'drawing', name: 'Drawing room', start: 0.6, plan: { x: 0, y: 0, w: 12, h: 6 }, cal: [0.65, 90],
        feats: [[0.8, 0.55, 'Wood-burning stove', 'Keeps the long room warm through a Minho winter.'], [0.15, 0.5, 'Second sitting room', 'Through the arch, with its own fireplace.']],
        doors: [[0.65, 0.5, 'terrace'], [0.40, 0.53, 'bedroom']] },
      { id: 'bedroom', name: 'Guest bedroom', start: 0.6, plan: { x: 10, y: 0, w: 8, h: 6 }, cal: [0.19, 180],
        feats: [[0.6, 0.45, 'Garden view', 'Looking south over the lawn.'], [0.83, 0.53, 'Fireplace', 'One of six in the house.'], [0.27, 0.52, 'En suite', 'With a bath and a separate shower.']],
        doors: [[0.19, 0.5, 'drawing']] },
    ],
  },
];
const HOME = Object.fromEntries(HOMES.map((h) => [h.id, h]));
// White balance per room (multipliers in linear light); most rooms are left as shot.
const WB = { drawing: [0.84, 0.86, 1.12], bedroom: [0.92, 0.93, 1.06], study: [1, 1, 1.04] };
const wbOf = (room) => WB[room] || [1, 1, 1];
const roomOf = (home, id) => home.rooms.find((r) => r.id === id);
```

## 5. Panorama spec

### 5.1 One renderer, many windows

- `WebGLRenderer({ canvas, antialias: false, alpha: true, powerPreference: 'high-performance' })`, `setClearColor(0x000000, 0)`, `autoClear = false`, `NoToneMapping`. Its pixel ratio is in section 9.
- Every frame: scissor test off, `clear()`, scissor test on. Then each visible view renders into its own rectangle.
- A `View` holds an element, a room id, its own `Scene` and `ShaderMaterial`, a `PerspectiveCamera(70, 1, 0.1, 200)`, and these numbers: `lon = start * 2π`, `lat = -0.04`, `fov`, velocities `vLon`/`vLat`, temporary offsets `extraLon`/`extraLat`, hover targets `tLon`/`tLat`, and `level` (0 small, 1 card size, 2 full).
- All views share one sphere: `SphereGeometry(50, 96, 64)` scaled by (-1, 1, 1), so the photo reads the right way round from inside.
- Views: the hero (start 0.44, `lat` 0.02, fov 68, or 82 when the window is taller than wide, checked again on every resize outside a tour); one per listing (first room, its `start`, fov 66); and one tour view (fov 72) that has no element.
- `render(r)`, for a rectangle in CSS pixels:
  - set the camera's aspect from `r`, its fov, and `lat` clamped to ±1.35;
  - look at `(cos lat · cos lon, sin lat, cos lat · sin lon)`; because of the flipped sphere, `u = lon / 2π` exactly;
  - set viewport and scissor to `(r.left, innerHeight - r.bottom, r.width, r.height)`;
  - set the `rect` uniform to the same rectangle multiplied by the pixel ratio;
  - render.

### 5.2 The panorama files

The reference ships nine rooms in four sizes, as equirectangular 2:1 JPEGs: `{room}-1k.jpg` (1024×512), `-2k` (2048×1024), `-3k` (3072×1536) and `-6k` (6144×3072). Room ids: `glasshouse`, `salon`, `study`, `kitchen`, `factory`, `bath`, `terrace`, `drawing`, `bedroom`. They total about 50 MB; the 1k files are 90 to 220 KB each and the 6k files 2.8 to 6.3 MB.

These photographs cannot travel with this prompt, so get your own:

1. Pick nine HDRIs on Poly Haven (polyhaven.com/hdris, all CC0). The names of the original scenes are not recorded in the source, so match them by what they show:
   - **glasshouse**: a room of green steel-framed glass over an open valley, two white beds, a patterned rug, a table with white chairs, a black stove whose pipe goes up through the ceiling, a small blue kitchen.
   - **salon**: a white room with a weathered plaster ceiling, three windows, a carved fireplace with a bust above it, green velvet seats, and an opening with dark green curtains into a room of plants.
   - **study**: bottle-green and dark red-brown walls, red-brown floorboards, a desk under a window, a green leather armchair, and a wide opening onto another room.
   - **kitchen**: a long pale room with worn painted boards on the ceiling, a skylight, white cupboards under a shelf, a table, a door, and firewood stacked in a niche.
   - **factory**: a white-brick loft with black beams, one very large steel window with bare trees outside, a bed on a platform behind a glass screen, and a kitchen island.
   - **bath**: a pale panelled room with a herringbone floor, a clawfoot bath, a large arched mirror and tall doors with sheer curtains.
   - **terrace**: a paved terrace outside a low white farmhouse, a large tree at one side, white iron chairs, and wide lawns.
   - **drawing**: a long sitting room with a wood stove and garden doors at the far end, and an arch into a second, warmly lit sitting room.
   - **bedroom**: a hotel-like bedroom with a garden window, a fireplace, fitted wardrobes, two beds and an open door to a bathroom.
2. Download each as a tone-mapped JPG at 8K, or tone-map the HDR yourself, then resize it to the four sizes (for example `magick in.jpg -resize 6144x3072! -quality 85 pano/salon-6k.jpg`; the original JPEG quality is not recorded).
3. If a photo differs from the original, measure again: open it flat, read `u = x / width` and `v = y / height` for every door and feature, and correct `feats`, `doors`, `start` and `cal`. A `cal` is one wall you can place on the plan: its `u`, and the direction it faces.

Without any photos, the page must still work. Every view then shows the 1×1 placeholder texture, `rgb(200, 194, 186)` in sRGB, and the loader still finishes, because each load failure is caught. To have something to look at while you build, you may paint stand-in panoramas on a 2048×1024 canvas (a ceiling band, four walls each a quarter of the width, a floor, bright rectangles for windows at the `u` of each window feature, and a darker rectangle at each door) and load those instead. That stand-in is not in the reference.

### 5.3 The photo shader (verbatim)

It mixes two panoramas for the dissolves, corrects the white balance per room (`WB` in the data above, in linear light), and applies one light grade so that rooms by different photographers sit together: a soft S-curve at 20%, saturation at 90%, a touch of warmth, and a vignette inside each window.

```glsl
// vertex
varying vec2 vUv; void main(){ vUv = uv; gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.); }
```

```glsl
// fragment
uniform sampler2D map, map2; uniform float mixT, off2, bias, exposure; uniform vec3 wb, wb2; uniform vec4 rect; varying vec2 vUv;
  vec3 grade(vec3 c){
    vec3 s = pow(max(c * exposure, 0.), vec3(1. / 2.2));
    s = mix(s, s * s * (3. - 2. * s), .2);
    float l = dot(s, vec3(.299, .587, .114));
    s = mix(vec3(l), s, .9) + vec3(.014, .006, -.012);
    return pow(max(s, 0.), vec3(2.2));
  }
  void main(){
    vec3 a = texture2D(map, vUv, bias).rgb * wb;
    vec3 b = texture2D(map2, vec2(vUv.x + off2, vUv.y), bias).rgb * wb2;
    vec3 c = grade(mix(a, b, mixT));
    vec2 q = (gl_FragCoord.xy - rect.xy) / rect.zw - .5;
    c *= 1. - .32 * smoothstep(.3, .85, length(q * vec2(1., .8)));
    gl_FragColor = vec4(c, 1.);
    #include <colorspace_fragment>
  }
```

- `ShaderMaterial` with `depthWrite: false`. Default uniforms: both maps the placeholder, `mixT` 0, `off2` 0, `bias` 0, `exposure` 1.04, `wb` and `wb2` (1, 1, 1), `rect` (0, 0, 1, 1).
- `off2` shifts the second panorama sideways so that, during a dissolve, the arrival view appears exactly where the camera is already looking.
- `bias` raises the mip level, which gives a soft blur in the middle of a dissolve.

### 5.4 Tripod disc

Every scene also has a brand disc over the tripod: `CircleGeometry(7.4, 64)` turned flat with `rotateX(-π/2)`, at y -49.6, `renderOrder 2`, `MeshBasicMaterial({ transparent: true, depthTest: false, depthWrite: false, toneMapped: false })`. Its 512² sRGB canvas texture (anisotropy 8):

- a radial gradient from radius 180 to 256, `rgba(239,234,226,1)` up to 0.92 and transparent at 1;
- a `#1f3f7a` circle, radius 196, line width 3;
- the text "CASA AURELIA · PORTO · DOURO · MINHO · " set letter by letter around a circle of radius 160, clockwise from the top, `600 30px "Inter Tight"`;
- a 92px square rotated 45° at the centre, and a filled dot of radius 12.

### 5.5 Azulejo tile (verbatim)

Drawn once at 240px and used as a data URL in the loader, the "Selling" corner and the footer band.

```js
function azulejo(size = 240) {
  const c = document.createElement('canvas'); c.width = c.height = size;
  const x = c.getContext('2d'), s = size, b = '#1f3f7a', w = '#f3eee5';
  x.fillStyle = w; x.fillRect(0, 0, s, s);
  x.strokeStyle = b; x.fillStyle = b; x.lineWidth = s * 0.018;
  const petal = (cx, cy, r, a) => { x.save(); x.translate(cx, cy); x.rotate(a); x.beginPath(); x.moveTo(0, 0); x.bezierCurveTo(r * 0.5, -r * 0.35, r * 0.85, -r * 0.18, r, 0); x.bezierCurveTo(r * 0.85, r * 0.18, r * 0.5, r * 0.35, 0, 0); x.fill(); x.restore(); };
  for (let k = 0; k < 8; k++) petal(s / 2, s / 2, s * 0.3, k * Math.PI / 4);
  x.fillStyle = w; x.beginPath(); x.arc(s / 2, s / 2, s * 0.07, 0, TAU); x.fill();
  x.fillStyle = b; x.beginPath(); x.arc(s / 2, s / 2, s * 0.035, 0, TAU); x.fill();
  // quarter rosettes in the corners join up across tiles
  for (const [cx, cy] of [[0, 0], [s, 0], [0, s], [s, s]]) { x.beginPath(); x.arc(cx, cy, s * 0.2, 0, TAU); x.stroke(); x.beginPath(); x.arc(cx, cy, s * 0.1, 0, TAU); x.fill(); }
  // diamond frame
  x.beginPath(); x.moveTo(s / 2, s * 0.06); x.lineTo(s * 0.94, s / 2); x.lineTo(s / 2, s * 0.94); x.lineTo(s * 0.06, s / 2); x.closePath(); x.stroke();
  for (const [dx, dy] of [[0.5, 0.02], [0.98, 0.5], [0.5, 0.98], [0.02, 0.5]]) { x.beginPath(); x.arc(s * dx, s * dy, s * 0.025, 0, TAU); x.fill(); }
  return c.toDataURL();
}
```

### 5.6 Floor plan (SVG, one unit = one metre)

- The `viewBox` is the bounding box of the home's room rectangles plus 1.5 on every side.
- `<defs>`: `radialGradient#coneGrad`, `gradientUnits="userSpaceOnUse"`, centre 0,0, r 1, `gradientTransform="scale(4.2)"`, from `#fbf8f3` at opacity .75 to 0.
- Per room:
  - a `rect.room` with `rx .15`: fill `rgba(251, 248, 243, .05)`, stroke `rgba(251, 248, 243, .55)`, width .12, pointer cursor. Hover fill .14; `.here` (current room) fill .18 and stroke `--white`; `.out` (the terrace) dashed `.4 .3`.
  - for each side listed in `plan.glass`, a `#9fd0ff` line, width .3, along that edge.
  - the room name, centred at the bottom of the rectangle (`y + h/2 - 0.6`), `600 .62px`, uppercase, `rgba(251, 248, 243, .75)`.
  - for each door, a white 1.4-long line, width .3, round caps, on this room's wall where the line between the two room centres crosses it, at right angles to that line. With `(ux, uy)` the unit vector towards the other room, `t = min(|w/2 / ux|, |h/2 / uy|)` (guard zero with 1e-6), the middle of the mark is `(x + ux·t, y + uy·t)` and the ends are `±0.7 · (-uy, ux)`.
- Last, `g#plan-me` with `path.cone` (filled with the gradient) and `circle.me` (r .38, white).
- Every frame of the tour: `u = fract(lon / 2π)`, `ang = (u - cal[0]) * 360 + cal[1]`, and the horizontal field of view `hf = 2·atan(tan(fov/2) · innerWidth/innerHeight)`. The cone is a 4.2-radius sector from -hf/2 to +hf/2; the group gets `translate(x y) rotate(ang)`.
- Clicking a room rectangle goes to that room.

## 6. Interactions

### 6.1 Dragging

Used by the hero and the tour. On `pointerdown` (main button): capture the pointer, add `.dragging`, zero the velocities, and hide that view's drag hint. On `pointermove`, with `k = (fov / 70) * 0.0032`:

```js
view.lon -= dx * k;
view.lat = clamp(view.lat + dy * k, -1.3, 1.3);
view.vLon = -dx * k * 60; view.vLat = dy * k * 60;
view.userMoved = lastInput = performance.now();
```

Each frame, a view with velocity keeps turning: `lon += vLon * dt`, `lat += vLat * dt` (clamped to ±1.3), and both velocities are multiplied by `exp(-dt * 4.5)`. This runs while dragging as well.

The hero also drifts by `lon += dt * 0.025` until it is dragged, and again once it has been left alone for 6 seconds.

### 6.2 Cursor

- The disc follows the pointer with two `gsap.quickTo` setters (0.5s, `power3`).
- It shows "Drag" over the hero (but not over `.hero-side`) and "Walk in" over a listing window.

### 6.3 Listing windows

- Moving the pointer over a window sets `tLon = (px - 0.5) * 0.9` and `tLat = -(py - 0.5) * 0.35`, with `px, py` from 0 to 1 across the window. Leaving sets both to 0.
- Each frame, `scrollTurn = ((r.top + r.height/2) / innerHeight - 0.5) * -0.55`. `extraLon` eases to `tLon + scrollTurn` and `extraLat` to `tLat`, by `1 - exp(-dt * 3)`. So the room looks towards the cursor and also turns a little as you scroll past.
- Click, Enter or Space opens the tour from that window. The "Walk through" button does the same.

### 6.4 Opening and closing a tour

**Open** (`openTour(id, fromView)`), ignored if already touring:

1. Copy the window's current texture, `lon + extraLon`, `lat + extraLat` and fov into the tour view, so nothing jumps, and start loading the full-size panorama.
2. Fill in the name, place, room buttons and plan, and build the hotspots of the first room without animating them.
3. `tourRect` starts as the window's bounding rectangle (or the middle 60% of the screen if there is no window). Add `body.touring`, stop Lenis, hide the cursor.
4. Tween `tourRect` to the full screen in 1.1s `expo.inOut`, and the fov to 72 (82 when taller than wide) with the same timing. When it ends, set `tourFull`; from then on only the tour is rendered. While `tourFull` is set, every window resize sets `tourRect` to the new full screen, so turning a phone during a tour works.
5. Add `.on` to the tour, bring the hint back, move focus to "All homes" after 600 ms (`focusVisible: false`), and hide the hint after 6 s.

**Close**, ignored if already closing: kill the opening tween if it is still running (so `tourFull` cannot be set afterwards) and any fov tween on the tour view. Close any panel, clear `tourFull`, remove `.on`, empty the hotspots. Give the window it came from (or the listing for that home) the tour's current room, texture, white balance, `lon` and `lat`. Then tween `tourRect` back to that window's rectangle in 0.9s `expo.inOut` and the fov to the window's own. At the end remove `body.touring`, start Lenis and free unused textures (section 9). The hero keeps its own texture, since its home has one room.

**Keys**: Escape closes an open panel first, otherwise the tour. While touring with no panel open, Left and Right set `vLon` to ∓1.2 and Up and Down set `vLat` to ±0.8. The wheel over the tour changes the fov by `deltaY * 0.03`, between 38 and 88, and does not scroll the page.

### 6.5 Hotspots

- The direction of a hotspot is `lon = u·2π`, `lat = π/2 - v·π`, as a unit vector in the convention of 5.1.
- Each frame, project the direction × 40 with the tour camera. Show the hotspot when the dot product with the view direction is above 0.15, x is between -200 and `innerWidth + 200`, and no room change is running; otherwise `visibility: hidden`.
- Doors get `translate(x - 20px, y - 20px)`, features `translate(x, y)`. A feature within 300px of the right edge gets `.flip`.
- Clicking a feature toggles its card and closes any other. Pressing on the room closes all cards.
- When you enter a room, its hotspots come in from opacity 0 and scale 0.6 over 0.7s `expo.out`, 0.06s apart, after 0.1s. Apply this to an inner element or only to opacity, because the frame loop writes `transform` on the same buttons.

### 6.6 Moving between rooms

Through a door, turn and lean in, then dissolve into the next room, already facing away from the door you came through (verbatim):

```js
async function walkTo(to, u, v) {
  if (moving) return; moving = true; busy++;
  const next = roomOf(tourHome, to);
  const back = next.doors.find((d) => d[2] === tourRoom.id);
  const arriveU = back ? (back[0] + 0.5) % 1 : next.start;
  const texP = tex(to, bigSize).catch(() => tex(to, '2k'));
  const targetLon = nearestAngle(tourView.lon, u * TAU);
  hsLayer.querySelectorAll('.hs').forEach((e) => gsap.to(e, { opacity: 0, duration: 0.3 }));
  await gsap.to(tourView, { lon: targetLon, lat: Math.PI / 2 - v * Math.PI - 0.02, fov: 46, duration: reduced ? 0.01 : 0.9, ease: 'power3.inOut' });
  const got = await texP.catch(() => null);
  if (!got) { gsap.to(tourView, { fov: innerWidth < innerHeight ? 82 : 72, duration: 0.6 }); setRoom(tourRoom.id); moving = false; busy--; return; } // offline: stay in this room
  const t = uploadNow(got); // if it wasn't ready, upload now: the zoom has just stopped
  const U = tourView.mat.uniforms;
  // map2 is sampled with an offset so that, where the camera is looking, it shows the arrival view
  const lookU = ((tourView.lon / TAU) % 1 + 1) % 1;
  U.map2.value = t; U.off2.value = arriveU - lookU; U.wb2.value.set(...wbOf(to));
  const latTo = -0.04;
  await gsap.timeline()
    .to(U.mixT, { value: 1, duration: reduced ? 0.01 : 0.8, ease: 'power2.inOut' }, 0)
    .to(U.bias, { value: 2.4, duration: 0.4, ease: 'power2.in', yoyo: true, repeat: 1 }, 0)
    .to(tourView, { lat: latTo, duration: 0.8, ease: 'power2.inOut' }, 0);
  // swap: same picture, now on the main map with no offset
  tourView.lon = arriveU * TAU; U.map.value = t; U.wb.value.copy(U.wb2.value); U.mixT.value = 0; U.off2.value = 0; U.bias.value = 0;
  setRoom(to);
  await gsap.to(tourView, { fov: innerWidth < innerHeight ? 82 : 72, duration: 0.9, ease: 'power3.out' });
  moving = false; busy--;
}
```

`nearestAngle(from, to) = to + Math.round((from - to) / 2π) * 2π`.

From the room buttons or the plan (`goRoom`), there is no turn or lean: the same dissolve straight to `next.start`, with `mixT` 0 to 1 in 0.8s `power2.inOut` and `bias` 0 to 2 and back in 0.4s each way. If a full-size file fails, both try the 2k file. If that fails too, stay in the current room and clear `moving` and `busy`, so the visitor can try again.

Closing the tour in the middle of a walk must also end the walk and clear `moving` and `busy`. Take care here: awaiting a GSAP tween that has been killed never resolves in 3.12.5, so do not leave the sequence above waiting on one.

Entering a room also starts loading the full-size panoramas behind its doors.

### 6.7 Phone gyroscope

"Look with phone" asks for permission where `DeviceOrientationEvent.requestPermission` exists, then listens to `deviceorientation`: `lon = baseLon - (alpha - baseAlpha)`, `lat = clamp(beta - π/2, -1.2, 1.2)`, in radians. The button then reads "Stop" and a second tap ends it.

### 6.8 Panels and forms

- "Details & viewing" fills `#details` from the current home and opens it with the scrim. Its button swaps to the viewing panel with that home selected.
- Every `[data-viewing]` element opens the viewing panel and prevents its default action, so the nav button does not scroll. A home id in the attribute selects that home. The scrim and the close buttons close panels.
- Viewing submit: an empty trimmed name focuses the name; an empty or invalid email focuses the email. Otherwise `#vw-sent` becomes `` `${home}, ${day} at ${time}. We'll write to ${email} to confirm.` `` with the day as weekday, day and month in the visitor's locale, built from the date at `T12:00`. Then `.done`. "Arrange another" removes it.
- Valuation submit: the same checks on address and email. The form's content is replaced by `<p class="done">`: "Thank you. We'd write to {email} within a day to arrange a visit to {address}. This is a demo, so nothing was sent." The paragraph spans all columns in `--white-2`. Insert the visitor's text with `textContent`, not as HTML.
- In-page links scroll with `lenis.scrollTo(target, { duration: 1.6 })`, and `#top` goes to 0. Without Lenis, jump there.

## 7. Motion

### 7.1 Loader and boot

1. Straight away the nine tiles turn to face you one by one: `rotateY 0, opacity 1`, 0.9s, 0.12s apart, `expo.out`.
2. Load the 1k panorama of the hero and of each home's first room and upload each at once, with no fade. Each one adds to the counter, up to 70%. Give up after 8 s. The counter tweens over 0.6s `power2.out` and shows a rounded "%".
3. Wait for `document.fonts.ready`, at most 2 s, then go to 100% and start the frame loop.
4. Load the hero at 3k and then, on large screens, at 6k; each fades in over 0.8s.
5. After 500 ms run the reveal timeline:
   - tiles turn away: `rotateY -90, opacity 0`, 0.6s, 0.05s apart from the last, `power2.in`; the loader word fades in 0.4s at the same time;
   - `#loader` to opacity 0, 0.9s `power2.inOut`, at `-=0.2`;
   - at `-=0.6`, remove `body.loading` and start Lenis;
   - the h1 from y 30 and opacity 0, 1.4s `expo.out`, at `-=0.5`;
   - the `.small` line and `.hero-side` from y 20 and opacity 0, 1.2s, 0.1s apart, `expo.out`, at `-=1.1`;
   - the hero's fov from 18° wider, 2.4s `expo.out`, at `-=1.6`;
   - finally `#loader` gets `display: none`.

### 7.2 Smooth scroll and nav

- Lenis only without reduced motion: `new Lenis({ lerp: 0.085, wheelMultiplier: 0.9 })`, `lenis.on('scroll', ScrollTrigger.update)`, driven by `gsap.ticker` with `lagSmoothing(0)`, stopped until the reveal.
- One ScrollTrigger from 0 to `max`: `.paper` when `y > hero.offsetHeight - 80`; `.hide` when scrolling down and `y > hero.offsetHeight`.

### 7.3 On scroll

- Each listing window opens like a shutter: `clip-path` from `inset(14% 8% 14% 8%)` to `inset(0% 0% 0% 0%)`, linear, scrubbed, trigger the article, `top 95%` to `top 45%`.
- The canvas has to match, because the picture is not inside the window element. Read the element's clip-path each frame and shrink the rectangle passed to `render` by the same percentages (left `w·l/100`, top `h·t/100`, and so on). Browsers shorten the computed value, for example to `inset(14% 8%)`, so accept one to four numbers and fill in the missing ones as CSS does (right = top, bottom = top, left = right).
- The listing text: each child of `.meta` from y 26 and opacity 0, 1.1s, 0.06s apart, `expo.out`, at `top 70%`.
- Intro statement: from y 40 and opacity 0, 1.4s, trigger `.intro` at `top 80%`. Regions: y 20, 1.1s, 0.08s apart, `top 90%`. Accordion rows: y 20, 1s, 0.07s apart, `top 85%`. All `expo.out`.
- The tile in "Selling" rotates 45° while the section passes (scrubbed, `top bottom` to `bottom top`). The footer band slides its background from 0 to -288px (scrubbed, three tiles, `top bottom` to `bottom bottom`).

### 7.4 Texture upgrades

When a sharper version arrives, it cross-fades over 0.6s (`power2.inOut`) through `mixT`, then becomes the main map. If the main map is still the placeholder, it is swapped in at once.

## 8. Responsive behaviour

**≤900px**

- Nav: text links hidden; the wordmark and "Arrange a viewing" stay.
- Hero copy becomes one column with gap 20px, and the price block is left-aligned.
- Intro: everything spans the full width; the label gets a 20px bottom margin; regions stack, each with 14px vertical padding and a bottom rule.
- Homes: the head stacks. Every window and text block spans the full width, window first, with a 26px gap. The window's aspect ratio becomes 4 / 3.6.
- Selling: the text, accordion (44px top margin) and valuation form span the full width; the form is one column.
- Contact: both parts span the full width, 36px apart.
- Tour: the top bar wraps. The title comes first on its own full-width, left-aligned line; the room buttons scroll sideways with no scrollbar, at most `100vw - 2 × gutter` wide.
- Plan: 150px wide, 10px padding, a 100px drawing, no "Floor plan" label, bottom `max(16px, env(safe-area-inset-bottom))`.
- The two bottom-right buttons stack, right-aligned, gap 8px, padding 10px 14px, 13px; the gyroscope button appears. The hint moves to the middle of the screen. Hotspot cards are 200px wide.

**≤520px**

- Nav padding 16px; "Porto" is hidden. The hero button is full width.

**Short portrait phones: `(max-width: 900px) and (max-height: 720px) and (orientation: portrait)`**

- Hero min-height 540px, copy gap 14px, label margin 12px, h1 `clamp(40px, 12vw, 52px)`. The drag hint moves up to 34% so it clears the headline.

**A phone on its side: `(max-height: 520px) and (orientation: landscape)`**

- Nav vertical padding 12px. Hero min-height 300px; its copy goes back to two columns (`minmax(0, 1fr) auto`), bottom 20px, gap 20px, label margin 10px, h1 `clamp(34px, 14vh, 56px)`, price block right-aligned with gap 8px and a 24px price. The drag hint is at 30%.
- Listing windows are 76svh high instead of using an aspect ratio.
- Tour: the title returns to its place in the top bar. The plan is 130px wide, 8px padding, with a 70px drawing.

**Touch: `(hover: none)`**

- No backdrop blur. The paper nav is `rgba(239, 234, 226, .96)`; the room buttons and the plan are `rgba(20, 18, 16, .78)`.

**JavaScript**

- A window taller than it is wide uses fov 82 for the hero and the tour, instead of 68 and 72.
- `(hover: none)`: no custom cursor, a pointer cursor on windows, and a shorter tour hint.
- On resize the renderer takes the new size, the hero's fov is chosen again (outside a tour), and an open tour fills the new screen (6.4).

## 9. Performance

- **One context.** Everything is drawn by one renderer, and views outside the window are skipped (`r.bottom < 0`, `r.top > innerHeight` or `r.width < 2`). In a full-screen tour, only the tour is drawn.
- **Pixel ratio.** It starts at its maximum, `dprMax = min(devicePixelRatio, touch ? 2 : 1.75)`, where touch means `(hover: none)`. A quality governor lowers it if the device is too slow. The levels are the pixel ratios `[0.75, 1, 1.25, 1.5, 1.75, 2]` that are not above `dprMax` (.75 and 1 are always included), starting at the highest. The governor does not count frames while something is animating (`busy`).
  - Measure the real time between frames. Skip the first 30 frames, any frame over 150 ms, and 12 frames after each change of level. Judge the average of every 40 frames.
  - Over 20.5 ms: go down one level, and rule out the level that was too slow and any above it, apart from the one second chance below.
  - Under 12.5 ms a level may go back up, but only to one that has not been too slow. Since this page starts at the top level, in practice this never happens.
  - Second chance: stutter while the page loads can cost a level the device could really hold, and on a 60 Hz screen the average never gets under 12.5 ms. So after four averages in a row under 17.6 ms, go up one level, never above the starting one. Each level gets this once; if it is too slow again, it stays ruled out.
  - Phones locked to 30 fps to save battery: if two steps down in a row each fail to make frames more than 7% shorter, and the average is between 30 and 36 ms, go back to the starting level and stop adjusting.
  - `?q=N` in the address holds level N (0 is the lowest; higher numbers are capped at the top level) and turns the governor off.
- **Texture sizes.** `SMALL = innerWidth < 900 || maxTextureSize < 8192`. Full size is 3k on small screens and 6k otherwise. Card size is 2k on small screens and 3k otherwise. Listings start at 1k and load card size when drawn (`r.top < innerHeight * 1.5`).
- **Decoding off the main thread.** `ImageBitmapLoader` with `imageOrientation: 'flipY'`. Textures: `flipY = false`, sRGB, `wrapS = RepeatWrapping`, mipmaps with `LinearMipmapLinearFilter`, maximum anisotropy. Loads are cached by `room-size`.
- **Uploads wait for a still moment.** Uploading a 6k panorama costs several frames, so finished textures wait in a queue. At most one is uploaded per frame, and only when nothing is animating (`busy` is 0), the last input was over 300 ms ago, the last upload over 450 ms ago, `|lenis.velocity| < 0.3`, and no tour is opening. Uploading is `renderer.initTexture(t)`. Only the 1k set and a room you are stepping into skip the queue.
- **Freeing memory.** After a tour, dispose of every full-size texture no view is using (each is about 100 MB on the GPU with mipmaps), close its bitmap, and drop it from the cache and the queue.
- The frame loop is one `requestAnimationFrame` chain.
- `?fps` adds a fixed overlay, bottom left 10px, `12px ui-monospace, monospace`, `#0a0` on `rgba(255,255,255,.8)`, padding 6px 8px, radius 4px, showing the average frame time (`ftAvg = mix(ftAvg, dt * 1000, 0.05)`, starting at 16, with `dt` capped at 0.05 s) as `` `${(1000 / ftAvg).toFixed(0)} fps  ${ftAvg.toFixed(1)} ms  dpr ${dpr}` ``.
- A `PerformanceObserver` for `longtask` (buffered, in try/catch) pushes `[start, duration]` in whole milliseconds to `window.__long`.

## 10. Accessibility and honesty

- The canvas, loader, cursor and floor plan are `aria-hidden`. The hero has a label that says what it is.
- Listing windows are focusable buttons that open with Enter or Space. Feature hotspots have `aria-label`s and open their card on focus. Room buttons use `aria-pressed`, and give plan users and screen-reader users the same choice of rooms.
- The tour is `role="dialog"` with `aria-modal="true"`, takes focus on opening, turns with the arrow keys and closes with Escape.
- All inputs have real labels. Radio chips stay focusable. The confirmation is `aria-live="polite"`.
- `prefers-reduced-motion: reduce`: no Lenis and no hero drift; the hotspot ping stops; the tour's grow and shrink, the turn to a door and the walking cross-fade (`mixT`) take 0.01s. The short blur (`bias`), the fov tweens and the GSAP reveals still run.
- Honesty: the footer disclaimer, the photo credit, "A sample business by Emp0." in the description, and "This is a demo, so nothing was sent." after both forms all stay. No data leaves the page.

## 11. Acceptance checklist

1. Nine blue and white tiles turn into place one by one with a percentage below, then turn away as the page fades in.
2. The hero is a live 360° room that drifts slowly. Dragging turns it with a little inertia, and the hint disappears on the first drag.
3. The headline reads "Walk through it / *before you visit.*", and the price, facts and "Step inside" button sit bottom right.
4. Past the hero the nav turns to blurred paper; it hides on the way down and returns on the way up.
5. Four homes alternate left and right. Each window is a live room that turns towards the cursor and as you scroll, and opens like a shutter as it arrives, with no paper-coloured gap or overlap between picture and window.
6. A "Walk in" disc follows the cursor over the windows and "Drag" over the hero.
7. Clicking a home grows its window to full screen in about a second without a jump in view, and the tour controls fade in.
8. In the tour: dragging, arrow keys and the wheel (zoom) work. Hotspots stick to their places in the photo, vanish behind you, and show a card on hover, focus or tap.
9. Clicking a door turns to it, leans in and dissolves into the next room, facing away from the door you used. The room button, plan label and highlighted rectangle all change.
10. The cone on the floor plan points where you look and widens as you zoom out. Clicking a room on the plan goes there.
11. "All homes" and Escape shrink the room back into its listing, which now shows the last room visited.
12. "Details & viewing" slides in a paper panel with the home's price, description and facts, and leads to a form with that home selected, eight days with no Sundays, and four times.
13. A valid viewing request shows "We'll meet you *at the door.*" with the home, day, time and email, and the demo notice. The valuation form answers in place.
14. At 390px wide nothing overflows, listings stack picture first, the plan shrinks to 150px and "Look with phone" appears.
15. `?fps` shows the overlay; on a slow device the pixel ratio steps down to no lower than .75 and does not bounce back. `?q=0` holds the lowest level.
16. Turning a phone during a tour refills the screen, and pressing Escape while a tour is still opening returns to a page whose windows all still draw.
17. With the `pano` folder missing, the loader still finishes and every section and form works over flat stone-coloured windows.
