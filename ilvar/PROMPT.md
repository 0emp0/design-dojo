# Ilvar Nº 3: recreation prompt

A one-page site for Ilvar Nº 3, a hand-wound watch from a fictional two-person workshop in Geneva. A live three.js watch shows the visitor's local time, comes apart part by part as you scroll, and stays on screen for the finishing close-ups and the booking form. Live page: https://emp0-landing.vercel.app/services/web-design/ilvar


Paste everything below the line into the model.

---

Build a single-page website for "Ilvar Nº 3", a sample watchmaker site. Every value below comes from the reference build. Use them exactly; do not round, restyle or add features.

## 1. Deliverable and tech constraints

- One static file, `index.html`, with inline `<style>` and one inline `<script type="module">`. No build step, no npm, no local asset files. Everything else loads from CDNs.
- `<html lang="en">`. Head: `<meta charset="utf-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`, `<title>Ilvar Nº 3</title>`, `<meta name="description" content="Ilvar makes twenty-four hand-wound watches a year in Geneva. A sample business by Emp0.">`.
- Favicon, an inline SVG data URI: 24×24 viewBox, `circle cx=12 cy=12 r=10 fill=#e2a58a stroke=#0e0d0c stroke-width=2`, plus `path d="M12 6v6l4 2"` with stroke `#0e0d0c`, width 2, no fill.
- Preconnects: `https://fonts.googleapis.com`, `https://fonts.gstatic.com` (crossorigin), `https://dl.polyhaven.org` (crossorigin).
- Classic scripts in the head, in this order:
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

- Module imports: `three`, and from `three/addons/`: `loaders/RGBELoader.js`, `postprocessing/EffectComposer.js`, `postprocessing/RenderPass.js`, `postprocessing/UnrealBloomPass.js`, `postprocessing/OutputPass.js`, `postprocessing/ShaderPass.js`.
- External assets (all fetched at runtime):
  - HDRI: `https://dl.polyhaven.org/file/ph-assets/HDRIs/hdr/1k/studio_small_09_1k.hdr`. Poly Haven, CC0.
  - Strap textures: `https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/brown_leather/brown_leather_albedo_1k.jpg` and `..._nor_gl_1k.jpg` (same base path). Poly Haven, CC0.
  - Fonts: Google Fonts. The source does not state a licence; both families are generally distributed under the SIL Open Font License.
  - Libraries: three.js r170, Lenis 1.1.13, GSAP and ScrollTrigger 3.12.5. The source does not state these licences either; three.js and Lenis are generally MIT, and GSAP 3.12.5 is under GSAP's standard licence.
  - The footer credits only Poly Haven. The page has no `<img>` elements: everything pictorial is the live canvas.

## 2. Concept

Ilvar is a fictional workshop of two people, Élise and Jonas, who make 24 hand-wound watches a year in Geneva. The page is built around one procedurally modelled watch, the Nº 3. It is rendered live in three.js on one fixed full-window canvas behind the page and set to the visitor's local time, and the seconds hand steps 8 times a second like a real 4 Hz movement.

The signature interaction is an 1100vh scroll story. The watch turns and comes apart along its axis into 11 layer groups. The camera then goes in close on each of 9 parts in turn: the part turns to face the camera, the parts already covered slide away, and a numbered caption and a parts index keep the place. In the gear-train and balance steps, hovering a wheel (or touching and holding on touch screens) runs the train 12× faster and shows a tooltip. At the end the watch reassembles and turns over to show the movement through the sapphire back.

After a paper section about the bench, the same live watch returns for four full-screen macro shots with shallow depth of field, then waits beside the booking form and wears the finish and strap you pick. A Steel / Rose gold switch swaps between two complete pre-built models.

## 3. Art direction

### CSS custom properties (exact)

```css
:root {
  --bg: #0b0a09; --bg-2: #151311; --paper: #ece6dc; --paper-ink: #1b1815;
  --ink: #efe9e1; --mute: rgba(239, 233, 225, 0.6); --faint: rgba(239, 233, 225, 0.32);
  --line: rgba(239, 233, 225, 0.14); --pline: rgba(27, 24, 21, 0.14);
  --accent: #e2a58a; --blue: #4a6cd8;
  --serif: "Cormorant Garamond", "Times New Roman", serif;
  --sans: "Hanken Grotesk", system-ui, sans-serif;
  --gutter: clamp(16px, 4.5vw, 72px);
  --ease: cubic-bezier(.16, 1, .3, 1);
}
```

- Additional colours used directly: the paper-section accent `#a4583b` (italic words, the last two bars and the day labels in "The bench"); the submit button text `#1b110c` and its hover background `#f0bba3`.
- `--bg-2` and `--blue` are declared but unused.

### Fonts

- URL: `https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400&family=Hanken+Grotesk:wght@400;500&display=swap`
- Cormorant Garamond (roman 400/500/600, italic 400) is used for all display type, numbers and the wordmark. Hanken Grotesk (400/500) is used for body text and UI.

### Base styles

- `* { box-sizing: border-box }`. `html` and `body` have background `var(--bg)`.
- `body`: margin 0, colour `var(--ink)`, font `var(--sans)` at 16px, line-height 1.5, `-webkit-font-smoothing: antialiased`, `overflow-x: hidden`. `body.loading { overflow: hidden }` is set until the intro plays.
- Lenis CSS: `html.lenis, html.lenis body { height: auto }` and `.lenis.lenis-smooth { scroll-behavior: auto !important }`.
- Links inherit their colour and have no underline. Buttons and inputs inherit the font and colour. Buttons have no background, border or padding, and a pointer cursor.
- `:focus-visible`: 1px solid `var(--accent)` outline, offset 4px, radius 4px.
- `.mask` is a line-reveal wrapper: `display: block; overflow: hidden; padding: .06em .12em .3em; margin: -.06em -.12em -.3em`. The padding keeps descenders and italic overhang from being clipped. Its child `span` is `inline-block` with `will-change: transform`.
- `.label`: 11.5px, letter-spacing .22em, uppercase, colour `var(--faint)`. The intro and bench labels add a `::before` rule 30px × 1px in `currentColor` with a 14px flex gap.

### Key sizes (clamp)

- Intro h1: `clamp(46px, 5.6vw, 92px)`, line-height .96, letter-spacing -0.015em.
- Caption h2: `clamp(36px, 3.6vw, 56px)`, line-height 1.
- Bench statement: `clamp(36px, 4.4vw, 72px)`, line-height 1.02, letter-spacing -0.012em, max-width 24ch.
- Bench log titles: 30px, weight 500, line-height 1.
- Finishing h2: `clamp(46px, 5.4vw, 92px)`, line-height .96, letter-spacing -0.015em.
- Fitting h2: `clamp(52px, 6.4vw, 108px)`, line-height .96, letter-spacing -0.015em.
- Done message h3: `clamp(36px, 3.4vw, 52px)`, line-height 1.
- Footer giant wordmark: `20.5vw`, line-height .8, letter-spacing .08em.
- Display serif text is weight 400, and `em` inside it is italic. The wordmark, log titles and slot dates are weight 500.

### Easing

- CSS: `--ease: cubic-bezier(.16, 1, .3, 1)` for the nav hide, the finish pill, the parts-list shift, the caption progress bar and the scroll-cue animation.
- GSAP: `expo.out` for the reveals, `expo.inOut` for the bench log bars, `power2.out` for the loader fill, and `power2.in` / `power2.inOut` for the loader exit. The strap colour tween uses GSAP's default ease.
- In JS: smoothstep `ss(a,b,v) = t*t*(3-2t)` with `t = clamp((v-a)/(b-a))`, and exponential damping `x += (target - x) * (1 - exp(-dt * rate))`.

## 4. Page structure (in DOM order)

### 4.1 Loader `#loader` (`aria-hidden="true"`)

- Fixed, inset 0, z-index 100, background `--bg`, content centred with grid.
- `.loader-in` is a relative grid containing:
  - An SVG, 132×132px, `viewBox="0 0 132 132"`, rotated -90deg, with two circles at `cx=66 cy=66 r=60 pathLength=377`, no fill and stroke-width 1.
    - `.track`: stroke `--line`, `stroke-dasharray: 0.6 5.68` (60 ticks).
    - `.fill#loader-fill`: stroke `--ink`, `stroke-dasharray: 0 377`, so the ring starts empty and `setLoad` fills it tick by tick.
  - `.loader-word` "ILVAR": absolutely positioned, serif 15px, letter-spacing .5em, padding-left .5em.
  - `.loader-n#loader-n` "00": absolutely positioned at `top: calc(100% + 22px)`, 11px, letter-spacing .2em, `--faint`, tabular numerals.

### 4.2 Canvas and nav

- `canvas#gl` comes directly after the loader, before the header. `role="img"`, `aria-label="An Ilvar Nº 3 watch, showing your local time"`. It is `position: fixed; left: 0; top: 0; width: 100%; height: 100vh; display: block; z-index: 0; pointer-events: none`.
- `main` and `footer` are `position: relative; z-index: 1`, so the page scrolls over the canvas. The story, finishing and fitting sections have no background and let it show; the bench and the footer are opaque.
- `header.nav#nav`: fixed to the top, z-index 20, flex with items centred, gap 44px, padding `24px var(--gutter)`. It transitions `transform .7s var(--ease)`, and `.hide` sets `translateY(-150%)`.
- Left: `a.wordmark` "ILVAR" (href `#top`), serif 500, 21px, letter-spacing 0.42em.
- Then `nav.nav-links`: `flex: 1`, flex with gap 26px, 13.5px, `--mute`. The links therefore sit next to the wordmark and only the Book button is pushed to the right edge. Text links turn `--ink` on hover (.3s). Items in order:
  1. "The bench" (`#bench`)
  2. "Finishing" (`#finishing`)
  3. The finish toggle `div.finish` (`role="group"`, `aria-label="Finish"`).
     - Pill-shaped: 1px `--line` border, radius 999px, padding 3px. It contains a sliding `span.pill#finish-pill` (absolute, top/bottom 3px, `rgba(239,233,225,0.1)`, transition left/width .6s `--ease`) and two buttons.
     - Buttons: `data-look="steel"` with `aria-pressed="true"` and text "Steel"; `data-look="gold"` with text "Rose gold".
     - Each button has padding 6px 14px, 12.5px text, `--mute` colour (`--ink` when pressed, .4s), gap 8px, and a leading 9px `<i>` swatch circle. Steel swatch: `linear-gradient(135deg, #f4f5f6, #8e9297)`. Rose gold swatch: `linear-gradient(135deg, #ffd9c4, #b77556)`.
     - The pill's `left`/`width` are set in JS from the pressed button's `offsetLeft`/`offsetWidth` on load, on switch and on resize.
  4. `a.book` "Book a fitting" (`#fitting`): `margin-left: auto`, padding 10px 20px, 1px `rgba(239, 233, 225, 0.38)` border, radius 999px, colour `--ink`. On hover the background becomes `--ink` and the text `--bg` (.3s).
- **Nav states** (toggled in 7.3). A `::before` sits behind the bar: `inset: 0 0 -26px`, z-index -1, no pointer events, opacity 0 with a .3s opacity transition, background `--bg`, and `mask-image: linear-gradient(#000 calc(100% - 40px), transparent)` (also with the `-webkit-` prefix), so its lower edge fades out.
  - Default (story, finishing): the `::before` is invisible.
  - `.on-paper` (over the bench): sets `--ink: #1b1815`, `--mute: rgba(27,24,21,.68)`, `--line: rgba(27,24,21,.18)` and `color: var(--ink)` on the bar. The `::before` is `--paper` at opacity 1, the pill is `rgba(27,24,21,.09)`, the Book border is `rgba(27,24,21,.4)` and its hover text is `--paper`.
  - `.on-form` (from the fitting section down): the `::before` is `--bg` at opacity 1.

### 4.3 Story `section#story` (height 1100vh)

- `.stage`: sticky at top 0, height `100vh` then `100svh`, overflow hidden, no background, `user-select: none` (also `-webkit-`), `-webkit-touch-callout: none`. It holds only the overlay text; the watch is on the fixed canvas behind it.
- `.vignette` overlay: `radial-gradient(130% 100% at 60% 45%, transparent 55%, rgba(0,0,0,.55))`, with pointer-events none.
- **Intro** `#intro`:
  - Position: absolute, left `--gutter`, bottom `clamp(44px, 10vh, 112px)`, width `min(560px, calc(100% - 32px))`, pointer-events none.
  - Label, with the rule before it and a 26px bottom margin, inside a mask: "Ilvar Nº 3 · Geneva".
  - h1, with each line in its own `.mask`: "Twenty-four" / "watches a year," / "*made by two.*". The last line is an `em`, italic in `--accent`. Margin `0 0 30px`.
  - `.intro-row` (flex, gap 40px, align end):
    - `p.fade-in` (15px, `--mute`, max-width 290px): "Hand-wound, and finished by hand down to the screws. It is already set to your time."
    - `.clockbox.fade-in`: a 1px `--line` left border with 20px padding. It holds the label "Your time" (no rule, 6px bottom margin) and `span.clock#clock` with initial text "--:--:--". The clock is serif 34px, line-height 1, tabular numerals, letter-spacing .02em, and shows the live `HH:MM:SS`.
- **Scroll cue** `.scroll-cue.fade-in`:
  - Position: absolute, right `--gutter`, same bottom as the intro. Flex with gap 14px, `pointer-events: none`.
  - Text "Scroll to take it apart" (11.5px, .22em spacing, uppercase, `--faint`), after a 1px × 46px `--line` bar.
  - Inside the bar, a 40%-high `--ink` segment loops `translateY(-100%)` → `translateY(260%)` over 2.4s `--ease`, infinitely.
- **Caption** `#caption` (`aria-live="polite"`):
  - Position: absolute, left `--gutter`, bottom `clamp(36px, 9vh, 100px)`, width `min(440px, calc(100% - 32px))`, `pointer-events: none`. Initial opacity 0.
  - `.cap-n` row (11.5px, .22em spacing, `--faint`, gap 14px, 18px bottom margin): `#cap-i` "01", then a 120px × 1px `--line` track whose inner `b#cap-bar` (`--ink`) scales on X by `var(--prog)` with a .6s `--ease` transition, then `#cap-of` "09". JS sets `#cap-of` to "10" on the first update.
  - `h2#cap-title` (serif, 14px bottom margin), `p#cap-text` (15.5px, `--mute`) and `p.try#cap-try` (14px, `--accent`, 14px top margin).
- **Parts index** `ul.parts#parts`:
  - Position: absolute, right `--gutter`, vertically centred, 20px left padding, 1px `--line` left border.
  - Opacity 0 and no pointer events until it gets `.on` (.5s fade).
  - Each `li > button` contains `<span>01</span>Sapphire crystal` etc. The button is flex with gap 14px, padding 6px 0, 13.5px, `--faint`, and turns `--mute` on hover. The span is 10.5px with .1em spacing and min-width 18px.
  - The active button gets `.on`: colour `--ink` and `translateX(6px)` (transition colour .3s, transform .5s `--ease`).

**Parts data (verbatim; the order matters):**

| # | key | name | text |
|---|---|---|---|
| 1 | crystal | Sapphire crystal | Scratch-proof and slightly domed, with the anti-reflective coating on the inside only. |
| 2 | hands | Hands | Steel, heated over a flame until it turns blue. There is no paint. |
| 3 | dial | Dial | Steel: "Salmon sunburst, with steel hour markers set in one at a time." / Gold: "An open chapter ring, so the movement shows from the front." |
| 4 | case | Case | Steel: "38 mm of steel, 9.8 mm thick, polished and brushed by hand." / Gold: "38 mm of 18k rose gold, 9.8 mm thick, polished and brushed by hand." |
| 5 | mainplate | Main plate | Every wheel turns on this plate. The circular graining takes about two hours. |
| 6 | train | Gear train | Five wheels slow the mainspring down to one turn an hour for the minute hand. (tryIt) |
| 7 | balance | Balance and escapement | The balance swings four times a second and lets the wheels move half a tooth at a time. (tryIt) |
| 8 | bridges | Bridges | They hold the wheels from behind. Each is striped by hand and set with ruby bearings. |
| 9 | caseback | Case back | Sapphire, so you can watch the movement run. |

- Final caption (shown as step "10"): name "Turn it over", text "Through the sapphire back you can see the balance beat eight times a second."
- Try line, shown for tryIt parts and for the final caption: "Hover a wheel to run it." on fine pointers, "Touch and hold a wheel to run it." on `(pointer: coarse)`.

**Wheel tooltip data (verbatim):**

| key | title | text |
|---|---|---|
| barrel | Barrel | Holds the mainspring. Turns once every 7 hours. |
| center | Centre wheel | Turns once an hour and carries the minute hand. |
| third | Third wheel | Turns once every 7½ minutes. |
| fourth | Fourth wheel | Turns once a minute and carries the seconds hand. |
| escape | Escape wheel | Moves half a tooth at a time, eight times a second. |
| balance | Balance wheel | Swings four times a second and sets the pace for everything else. |

### 4.4 The bench `section.bench#bench`

- Background `--paper`, colour `--paper-ink`, padding `clamp(110px, 18vh, 200px) var(--gutter) clamp(100px, 14vh, 160px)`.
- Label "The bench" in `rgba(27,24,21,.42)` with the rule before it and a 40px bottom margin.
- `.bench-grid`: 12 columns, column gap 24px.
  - `p.statement#statement` spans columns 1/10: "Élise cuts and finishes the parts. Jonas assembles and regulates them. Between them, one watch takes about *six weeks*, and most of that is time spent on surfaces you will only see through the back."
    - "six weeks" is an `em`, italic in `#a4583b`.
    - JS wraps every word, including those inside the `em`, in `span.w` with opacity .12 and keeps the whitespace.
  - `p.side` spans columns 10/13, aligned to the end, 15px, `rgba(27,24,21,.62)`: "Ilvar started in 2016 in a single room above a bookbinder on Rue de la Pélisserie. It is still that room, with about three watches on the bench at once."
- **Work log** `ol.log` (`aria-label="One watch, day by day"`): a 42-day chart, one grid column per day, six week lines behind it.
  - Grid: `repeat(42, minmax(0, 1fr))`, row gap `clamp(22px, 3.4vh, 36px)`, top margin `clamp(80px, 13vh, 140px)`, padding `10px 0`, no list style.
  - Week lines: `background: repeating-linear-gradient(90deg, var(--pline) 0 1px, transparent 1px calc(100% / 6))` plus a 1px `--pline` right border.
  - Each `li` carries inline `--a` (start day) and `--b` (end day) and contains `<i></i><div><b>{title}</b><span>{days}</span><p>{text}</p></div>`. It is itself a grid with `grid-template-columns: subgrid` and `align-items: start`.
    - Items 1 and 2: `li` spans `calc(var(--a) + 1) / 43`; the bar `i` spans `1 / span calc(var(--b) - var(--a))`; the text is left-aligned under the bar's start.
    - Items 3 and 4: `li` spans `1 / calc(var(--b) + 1)`; the bar spans `calc(var(--a) + 1) / calc(var(--b) + 1)`; the text is right-aligned under the bar's end (`justify-self: end`, padding `0 12px 0 0`).
  - Bar: 8px high, `transform-origin: left`, 14px bottom margin. `--paper-ink` for items 1 and 2, `#a4583b` for items 3 and 4.
  - Text `div`: spans `1 / -1`, max-width 300px, 12px left padding, background `--paper` (so it covers the week lines), `text-wrap: balance`. `b` is serif 500, 30px, line-height 1. `span` is a block, 13px, `#a4583b`, margin `6px 0 8px`. `p` is 14.5px, `rgba(27,24,21,.68)`, no margin.

| --a | --b | title | days | text |
|---|---|---|---|---|
| 0 | 6 | Cutting | Days 1 to 6 · Élise | Plates, bridges and wheels, sawn and filed from the blank. |
| 6 | 30 | Finishing | Days 7 to 30 · Élise | Sixty hours of stripes, bevels and polish, on every side of every part. |
| 30 | 36 | Assembly | Days 31 to 36 · Jonas | The rubies go in first and the hands go on last. |
| 36 | 42 | Regulating | Days 37 to 42 · Jonas | Six positions, a day in each, until it keeps time in all of them. |

### 4.5 Finishing `section.finishing#finishing` (height 560vh, `aria-label="Finished by hand"`)

- `.macros`: sticky at top 0, height `100vh` then `100svh`, overflow hidden, no background. The live watch fills the window behind it (5.9).
- `.macros::before`: inset 0, `opacity: var(--shade, 0)`, background `linear-gradient(90deg, rgba(11,10,9,.9), rgba(11,10,9,.72) 26%, rgba(11,10,9,.25) 48%, transparent 66%)`. It darkens the left side behind the words. JS drives `--shade` on the section.
- Four `article.macro` elements stacked in the same place: absolute, left `--gutter`, bottom `clamp(44px, 10vh, 112px)`, width `min(470px, calc(100% - 2 * var(--gutter)))`, opacity 0. JS shows one at a time.
  - `h2`: serif, 24px bottom margin, two lines split by `<br>`; the second line is an `em`, italic in `--accent`.
  - `p`: 16px, `rgba(239,233,225,.78)`, max-width 25rem, no margin.
- Copy (verbatim, in order):
  1. "Côtes" / "*de Genève*": "Parallel waves, ground into the bridges with a turning wooden peg. The light runs along them as the watch moves."
  2. "Bevels and" / "*blued screws*": "Every edge is cut to 45 degrees and polished with wood. The screws are heated over a flame until they turn exactly this blue."
  3. "Perlage," / "*under the dial*": "Hundreds of overlapping circles, pressed one at a time. Once the dial goes on, nobody sees them until the next service."
  4. "A dial that" / "*holds the sun*": "Brushed from the centre outwards, so a band of light sweeps round it when you turn your wrist."

### 4.6 Fitting `section.fitting#fitting`

- Dark, with no background of its own: the form is on the left and the live watch on the right (5.10). Relative, `min-height: 100svh`, padding `clamp(90px, 13vh, 140px) var(--gutter) clamp(60px, 9vh, 110px)`.
- `.fitting::after`: absolute, `inset: auto 0 0`, height 22vh, no pointer events, `linear-gradient(transparent, var(--bg))`, so the watch fades into the footer.
- `form#form` with `novalidate`: relative, z-index 1, width `min(540px, 46vw)`. It holds two blocks, `.pick` and `.book-it`.
- **`.pick`:**
  - h2, in one mask: "Try one *on.*" (the `em` is in `--accent`), bottom margin `clamp(24px, 4vh, 44px)`.
  - `.choices` holds two `fieldset.step`: "Finish" and "Strap".
- **`.book-it`:** `.fields` (the appointment, the inputs and the button), then `.done-msg`, then `.small`.
- Shared form styles:
  - `fieldset`: no border, margin or padding, `min-width: 0`. `.step` has padding `0 0 26px`.
  - `legend`: 14px, `--mute`, 11px bottom margin. A `span` inside it is `--faint` with an 8px left margin.
  - Chips: `.chips` is flex-wrap with gap 8px. Each `.chip` holds a visually hidden radio (absolute, opacity 0) and its label.
    - The label is inline-flex with gap 10px, padding 10px 16px, a 1px `rgba(239,233,225,.24)` border, radius 999px, 14px text and background `rgba(11,10,9,.35)`. It transitions border, background and colour (.3s), and the border becomes `rgba(239,233,225,.55)` on hover.
    - Checked: background and border `--ink`, colour `--paper-ink`.
    - Focus-visible: 1px `--accent` outline, offset 3px.
    - The swatch `<i>` is a 12px circle.
- "Finish" (`#f-finish`, radios named `finish`):
  - "Steel · CHF 14,800" (`#ff-steel`, `value="Steel"`, checked, swatch `linear-gradient(135deg,#f4f5f6,#8e9297)`)
  - "Rose gold · CHF 31,500" (`#ff-gold`, `value="Rose gold"`, swatch `linear-gradient(135deg,#ffd9c4,#b77556)`)
- "Strap" (radios named `strap`):
  - "Tobacco" (checked, `#8a5636`)
  - "Ink" (`#3a4269`)
  - "Sand" (`#d3b48c`)
- "Appointment", with `span#slot-month` inside the legend. `.slots#slots` is a 3-column grid with gap 8px. Its chip labels are full width, column flex, align start, gap 2px, radius 10px, padding 11px 14px, with `b` (serif 500, 20px, line-height 1.1, no wrapping) and `span` (13px, opacity .75).
  - JS builds the slots from the next 3 open days after today (starting tomorrow). A day is open when its `getDay()` is 4, 5 or 6 (Thu, Fri, Sat) and `closed(d)` is false. Each day gets two slots, "10:00" and "14:30", so there are 6 chips and the first is checked.
  - `closed(d)` covers 24, 25, 26 and 31 December, 1 and 2 January, 1 August, Good Friday, Ascension Day and Jeûne genevois (the Thursday after the first Sunday in September):

```js
function closed(d) {
  const y = d.getFullYear(), m = d.getMonth() + 1, day = d.getDate();
  if (['12-24', '12-25', '12-26', '12-31', '1-1', '1-2', '8-1'].includes(`${m}-${day}`)) return true;
  const a = y % 19, b = y / 100 | 0, c = y % 100, h = (19 * a + b - (b >> 2) - ((b - ((b + 8) / 25 | 0) + 1) / 3 | 0) + 15) % 30, l = (32 + 2 * (b % 4) + 2 * (c >> 2) - h - (c % 4)) % 7, n = h + l - 7 * ((a + 11 * h + 22 * l) / 451 | 0) + 114;
  const off = Math.round((new Date(y, m - 1, day) - new Date(y, (n / 31 | 0) - 1, n % 31 + 1)) / 864e5); // days from Easter Sunday
  if (off === -2 || off === 39) return true; // Good Friday, Ascension
  const firstSun = 1 + (7 - new Date(y, 8, 1).getDay()) % 7; return m === 9 && day === firstSun + 4; // Jeûne genevois
}
const slotDays = []; for (let i = 1, n = new Date(); slotDays.length < 3; i++) { const d = new Date(n.getFullYear(), n.getMonth(), n.getDate() + i, 12); if ([4, 5, 6].includes(d.getDay()) && !closed(d)) slotDays.push(d); }
```

  - Each chip's input is `name="slot"`, `id="slot-{n}"`, `value="{YYYY-MM-DD in local time} {time}"` (built from `getFullYear()`, `getMonth() + 1` and `getDate()`, zero-padded, so a slot never shifts a day near midnight). Its label is `<b>{toLocaleDateString(undefined, { weekday: 'short', day: 'numeric', month: 'short' })}</b><span>{time}</span>`.
  - `#slot-month` lists the distinct months of the three days, each from `toLocaleDateString(undefined, { month: 'long' })`, joined with " – ".
- `.step > .inline` (2 columns, gap 24px), with two `.field` blocks (column flex, gap 2px).
  - Labels are 14px, `--mute`.
  - Inputs have no background or border except a 1px `rgba(239,233,225,.3)` bottom border (which turns `--accent` on focus, .3s, with no outline), padding 8px 0, 18px text in `--ink`, radius 0.
  - "Name" (`#name`, `autocomplete="name"`, required) and "Email" (`#email`, `type="email"`, `autocomplete="email"`, required).
- `button.submit` "Request a fitting", followed by an arrow SVG (`viewBox 0 0 18 18`, stroke `currentColor`, width 1.3, `path d="M3 9h12M10 4l5 5-5 5"`, 18px). Full width, flex with space-between, padding 19px 26px, radius 999px, background `--accent`, colour `#1b110c`, 16px weight 500. On hover the background becomes `#f0bba3` (.3s).
- `.done-msg` (`aria-live="polite"`, hidden until `form.done`; `form.done .fields` is then hidden, while `.pick` and `.small` stay):
  - h3: "We'll see you at the bench." (18px bottom margin).
  - `p#done-text`: filled on submit (see 6.5).
  - p: "On a real site this would reach the workshop and send you a confirmation. This is a demo, so nothing was sent."
  - `button#again` "Book another" (12px top margin, padding 12px 22px, radius 999px, 1px `rgba(239,233,225,.3)` border, 14px).
  - The paragraphs are `--mute`, with max-width 28rem and a 12px bottom margin.
- `.small` (30px top margin, 13.5px, `--mute`; its paragraphs have a 10px top margin):
  - `.dots#dots` (`aria-hidden="true"`): a 24-column grid with gap 5px and max-width 420px. JS adds 24 `<i>` circles (aspect-ratio 1, 1px `rgba(239,233,225,.45)` border); the first 17 get `.taken` (filled `rgba(239,233,225,.6)`, transparent border).
  - "17 of the 24 watches for 2027 are spoken for. A fitting takes an hour and holds a place for two weeks."
  - "Rue de la Pélisserie 9, 1204 Geneva. Thursday to Saturday, by appointment."

### 4.7 Footer

- Background `--bg`, colour `--mute`, padding `clamp(70px, 12vh, 130px) var(--gutter) 30px`, overflow hidden.
- `.giant#giant` (`aria-hidden="true"`): five `inline-block` spans, I L V A R. Flex with space-between, serif 400, colour `--ink`, margin `0 0 4vw -0.04em`.
- `.foot`: flex with space-between, wrapping, gap 16px, padding-top 24px, a 1px `--line` top border, 13px. Two spans:
  - "Ilvar is a sample business. Emp0 made this site to show our web design work; the watch, workshop, people and prices are not real."
  - "Studio reflections and leather: Poly Haven (CC0) · " followed by a link "Made by Emp0" to `https://emp0.com` (colour `--ink`).

### 4.8 Tooltip `div.tip#tip` (after the footer)

- Fixed, z-index 30, no pointer events, max-width 240px, padding 12px 16px, radius 10px, background `rgba(14,13,12,0.82)`, 1px `--line` border, `backdrop-filter: blur(10px)` (with the `-webkit-` prefix).
- 13px text, line-height 1.45, `--mute`. Opacity 0, with a .25s transition.
- `strong` is a block element in `--ink`, weight 500, 14px, with a 3px bottom margin.

## 5. 3D spec

Units are millimetres. The dial side faces +z, and the watch's 12 o'clock is +y.

### 5.1 Shader patches, renderer and post-processing

Patch `THREE.ShaderChunk` before creating any material. The first patch caps runaway highlights before the anti-aliasing resolve, so a very bright pixel does not bloom as a square. The second lets the key light's shadow dim reflections too, because metal is nearly all reflection.

```js
{
  const C = THREE.ShaderChunk;
  C.opaque_fragment = C.opaque_fragment.replace('vec4( outgoingLight,', 'vec4( min( outgoingLight, vec3( 2.6 ) ),');
  C.lights_fragment_begin = 'float ilvShade = 1.0;\n' + C.lights_fragment_begin.replace(/directLight\.color \*= (\( directLight\.visible && receiveShadow \) \? getShadow\( directionalShadowMap[^;]*);/, 'ilvShade = $1;\n\t\tdirectLight.color *= ilvShade;');
  C.lights_fragment_end += '\nreflectedLight.indirectSpecular *= mix( 0.3, 1.0, ilvShade );\nreflectedLight.indirectDiffuse *= mix( 0.45, 1.0, ilvShade );\n';
}
```

- `WebGLRenderer({ canvas, antialias: false, powerPreference: 'high-performance' })`.
- Pixel ratio: `dprMax = min(devicePixelRatio, 2)`, starting at `dpr = min(dprMax, 1.75)`.
- `toneMapping = ACESFilmicToneMapping`, `toneMappingExposure = 0.9`. `shadowMap.enabled = true`, type `PCFSoftShadowMap`. `scene.background = 0x0b0a09`.
- `EffectComposer(renderer, rt)`, where `rt = new WebGLRenderTarget(1, 1, { type: HalfFloatType, samples: coarse ? 2 : 4, depthTexture: new DepthTexture(1, 1) })`. Passes, in order:
  1. `RenderPass(scene, camera)`
  2. `dof`, the depth-of-field `ShaderPass` below, disabled at first
  3. `UnrealBloomPass(new Vector2(1,1), 0.14, 0.4, 1.0)` (strength 0.14, radius 0.4, threshold 1.0), disabled on coarse pointers
  4. `OutputPass()`
- Depth of field: a 36-tap golden-angle blur that reads the depth texture of the buffer it is given.

```js
const dof = new ShaderPass({
  uniforms: { tDiffuse: { value: null }, tDepth: { value: null }, near: { value: 1 }, far: { value: 1200 }, focus: { value: 10 }, range: { value: 1 }, amt: { value: 0 }, aspect: { value: 1 } },
  vertexShader: 'varying vec2 vUv; void main(){ vUv = uv; gl_Position = vec4(position.xy, 0., 1.); }',
  fragmentShader: `varying vec2 vUv; uniform sampler2D tDiffuse, tDepth; uniform float near, far, focus, range, amt, aspect;
    float gz; float coc(vec2 uv) { float z = near * far / (far - texture2D(tDepth, uv).x * (far - near)); gz = z; return clamp((abs(z - focus) - range) / z * 9., 0., 1.) * amt; }
    void main() {
      float c0 = coc(vUv), z0 = gz; vec3 sum = texture2D(tDiffuse, vUv).rgb; float w = 1.;
      float R = max(c0, amt * .55), j = fract(sin(dot(gl_FragCoord.xy, vec2(12.9898, 78.233))) * 43758.5453) * 6.2832;
      for (int i = 0; i < 36; i++) {
        float r = sqrt((float(i) + .5) / 36.) * R, a = float(i) * 2.39996 + j * .16;
        vec2 u = vUv + vec2(cos(a), sin(a) * aspect) * r; float cu = coc(u); if (gz > z0 + .3) cu = min(cu, c0); float k = smoothstep(r * .75, r * 1.05 + 1e-5, cu);
        sum += texture2D(tDiffuse, u).rgb * k; w += k;
      }
      gl_FragColor = vec4(sum / w, 1.);
    }`,
});
dof.enabled = false;
{ const draw = dof.render; dof.render = function (r, wb, rb, ...a) { this.uniforms.tDepth.value = rb.depthTexture; draw.call(this, r, wb, rb, ...a); }; }
```

- `setDof` runs every drawn frame, so the pass is on only when it has something to blur and full effects are on (`fxNow` is 1 with full effects, 0 without; section 9):

```js
function setDof(focus, range, amt) {
  const u = dof.uniforms; dof.enabled = !!fxNow && amt > 0.0004;
  u.focus.value = focus; u.range.value = range; u.amt.value = amt; u.near.value = camera.near; u.far.value = camera.far;
}
```

- Resize. The canvas is `100vh`, taller than the visible screen while a phone's address bar shows, so the picture is laid out in the visible part (the `100svh` stage) and carries on below it:

```js
let sized = '', tall = 1;
function resize() {
  const w = canvas.clientWidth, h = canvas.clientHeight, vis = Math.min(h, stage.clientHeight || h), key = [w, h, vis, dpr, fxNow].join();
  if (key === sized) return; // the address bar sliding away fires resize without changing anything here
  sized = key; tall = h / vis;
  renderer.setSize(w, h, false);
  composer.setPixelRatio(dpr); composer.setSize(w, h);
  bloom.resolution.set(w, h); dof.uniforms.aspect.value = w / h;
  camera.aspect = w / vis;
  camera.setViewOffset(w, vis, 0, 0, w, h); // the picture is laid out in the visible part and carries on below it
}
```

- Camera: `PerspectiveCamera(26, aspect, 1, 1200)`. Sections 5.8 to 5.10 move it.

### 5.2 Environment, lights and backdrop

- The environment is a painted studio: a sphere whose shader draws five soft cards, plus the HDRI at 40% once it has loaded. It is baked with PMREM, first without the HDRI and again when it arrives. Swallow load errors.

```js
const envMat = new THREE.ShaderMaterial({
  side: THREE.BackSide, depthWrite: false, uniforms: { map: { value: null }, has: { value: 0 } },
  vertexShader: 'varying vec3 vD; void main(){ vD = position; gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.); }',
  fragmentShader: `varying vec3 vD; uniform sampler2D map; uniform float has;
    vec4 card(vec3 d, vec3 c, vec2 half_, float soft) { // x,y in the card, mask
      c = normalize(c); float k = dot(d, c); if (k <= 0.05) return vec4(0.);
      vec3 r = normalize(cross(vec3(0., 1., .001), c)), u = cross(c, r), p = d / k; vec2 q = vec2(dot(p, r), dot(p, u)) / half_;
      vec2 m = 1. - smoothstep(1. - soft, 1. + soft, abs(q)); return vec4(q, m.x * m.y, 0.);
    }
    void main() {
      vec3 d = normalize(vD), c = vec3(.018, .017, .016);
      vec2 uv = vec2(atan(d.z, d.x) / 6.2831853 + .5, asin(clamp(d.y, -1., 1.)) / 3.1415927 + .5);
      c += has * min(texture2D(map, uv).rgb, vec3(10.)) * .4;
      vec4 a = card(d, vec3(-.62, .62, .5), vec2(.5, .42), .12);  c += vec3(1., .95, .88) * a.z * (4.2 + 2. * a.y);
      a = card(d, vec3(.95, .12, .25), vec2(.1, .9), .3);         c += vec3(.95, .97, 1.) * a.z * 3.6;
      a = card(d, vec3(.1, 1., -.25), vec2(.9, .2), .3);          c += vec3(1., .97, .93) * a.z * 4.;
      a = card(d, vec3(0., .12, 1.), vec2(1.15, .8), .5);         c += vec3(1., .97, .94) * a.z * (.5 - .34 * a.x + .3 * a.y);
      a = card(d, vec3(-.3, -.75, .6), vec2(.5, .12), .5);        c += vec3(1., .86, .74) * a.z * .9;
      gl_FragColor = vec4(c, 1.);
    }`,
});
const envScene = new THREE.Scene(); envScene.add(new THREE.Mesh(new THREE.SphereGeometry(10, 48, 32), envMat));
const lightStudio = () => { const old = scene.environment; scene.environment = pmrem.fromScene(envScene, 0, 0.1, 100).texture; old?.dispose(); };
lightStudio();
const envReady = new RGBELoader().loadAsync('https://dl.polyhaven.org/file/ph-assets/HDRIs/hdr/1k/studio_small_09_1k.hdr')
  .then((hdr) => { envMat.uniforms.map.value = hdr; envMat.uniforms.has.value = 1; lightStudio(); hdr.dispose(); }).catch(() => {});
```

- Lights:
  - Key: `DirectionalLight(0xfff2e4, 1.35)`, the only shadow caster. Shadow map 2048² (1024² on coarse pointers), `radius 3`, `bias -0.0004`, `normalBias 0.03`, shadow camera near 10, far 300.
  - Rim: `DirectionalLight(0xe6ebf5, 0.4)`, no shadow.
  - `HemisphereLight(0xfff4ea, 0x141210, 0.25)`.
  - Add both directional lights' targets to the scene.
- `setLights` runs every drawn frame. It moves the lights to the thing being shown, sizes the shadow camera to it, and turns the studio (`yAxis` is `(0, 1, 0)`):

```js
// at: what is being lit, size: half-width the shadow has to cover, flip: lit from behind the watch, turn: swings the studio round it
function setLights(at, size, flip, turn, level = 1) {
  scene.environmentIntensity = level; keyLight.intensity = 1.35 * level;
  const f = flip ? -1 : 1, c = keyLight.shadow.camera;
  keyLight.target.position.copy(at); rimLight.target.position.copy(at);
  keyLight.position.set(-44 * f, 66, 92 * f).applyAxisAngle(yAxis, turn * 0.5).add(at);
  rimLight.position.set(50 * f, -20, 30 * f).add(at);
  if (Math.abs(c.right - size) > 0.5) { c.left = c.bottom = -size; c.right = c.top = size; c.updateProjectionMatrix(); }
  scene.environmentRotation.set(0, (flip ? Math.PI : 0) + turn, 0);
}
```

- Backdrop: a radial glow computed in the shader, with a little grain so it doesn't band. `renderOrder -1`. Add it to the scene, not to the watch.

```js
const backdrop = new THREE.Mesh(new THREE.PlaneGeometry(1, 1), new THREE.ShaderMaterial({
  depthWrite: false, toneMapped: false,
  vertexShader: 'varying vec2 vUv; void main(){ vUv = uv; gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.); }',
  fragmentShader: `varying vec2 vUv;
    float n(vec2 p) { return fract(52.9829189 * fract(dot(p, vec2(.06711056, .00583715)))); }
    void main() {
      vec2 p = vec2(vUv.x, 1. - vUv.y) * vec2(1024., 640.);
      float t = clamp((length(p - vec2(640., 280.)) - 10.) / 630., 0., 1.); t = clamp((length(p - mix(vec2(640., 280.), vec2(600., 320.), t)) - 10.) / 630., 0., 1.);
      vec3 a = vec3(90., 80., 72.), b = vec3(53., 47., 42.), c = vec3(29., 26., 24.);
      vec3 s = (t < .45 ? mix(a, b, t / .45) : mix(b, c, (t - .45) / .55)) + (n(gl_FragCoord.xy) - .5) * 3.;
      gl_FragColor = vec4(pow((s / 255. + .055) / 1.055, vec3(2.4)), 1.);
    }`,
}));
```

  - Each drawn frame it is pinned 900 mm in front of the camera and square to it: `bh = 2 * 900 * tanHalf * 1.02`; position `(0, 0, -900)` rotated by the camera's quaternion plus the camera's position; quaternion copied from the camera; scale `(bh * aspect, bh * (2 * tall - 1), 1)`.

### 5.3 Procedural textures (generated once, before the first build)

- `makeCanvas(w, h = w)` returns `[canvas, context]`; the 2D context is created with `willReadFrequently: true`.
- `heightToNormal(canvas, strength)` reads the red channel as height (0–1), wrapping at the edges, and writes a tangent-space normal map. The result is a `CanvasTexture` with RepeatWrapping, `NoColorSpace` and max anisotropy.

```js
const dx = (H(x+1,y) - H(x-1,y)) * strength, dy = (H(x,y+1) - H(x,y-1)) * strength;
const l = Math.hypot(dx, dy, 1);
R = (-dx/l*0.5+0.5)*255; G = (dy/l*0.5+0.5)*255; B = (1/l*0.5+0.5)*255; A = 255;
```

- **Côtes de Genève** (1024²):
  - For each pixel: `u = (x/S*2) % 1`, `v = y/S`.
  - `ridge = sin(πu)^0.55`.
  - `arcs = 0.5 + 0.5*sin(2π(v*44 + 7(u-0.5)²))`.
  - `h = (0.78*ridge + 0.22*arcs*ridge)*255`.
  - Normal strength 5. Then `repeat (1/4.4, 1/4.4)` and `rotation 0.5`.
- **Perlage** (1024²): overlapping spots, each a set of fine rings, drawn in one steady order so the overlaps match across the tile's edges. Repeat `(1/2.6, 1/2.6)`.

```js
function perlage() {
  // Overlapping spots, each a set of fine rings left by a spinning peg. Drawn in one steady order so the overlaps match across the tile's edges.
  const S = 1024, [c, ctx] = makeCanvas(S), cols = 4, rows = 6, R = S * 0.158;
  ctx.fillStyle = '#808080'; ctx.fillRect(0, 0, S, S);
  for (let r = -2; r < rows + 2; r++) for (let q = -2; q < cols + 2; q++) {
    const x = q * S / cols + (((r % 2) + 2) % 2) * S / cols / 2, y = r * S / rows, g = ctx.createRadialGradient(x, y, 0, x, y, R);
    for (let k = 0; k <= 44; k++) { const v = 128 + (k % 2 ? 1 : -1) * (26 + 14 * Math.sin(k * 2.4)) - (k > 41 ? 50 : 0); g.addColorStop(k / 44, `rgb(${v | 0},${v | 0},${v | 0})`); }
    ctx.fillStyle = g; ctx.beginPath(); ctx.arc(x, y, R, 0, Math.PI * 2); ctx.fill();
  }
  return heightToNormal(c, 1.5);
}
```

- **Brushed** (1024×256): straight hairline scratches running along v.

```js
function brushed() {
  const W = 1024, H = 256, [c, ctx] = makeCanvas(W, H); let seed = 5;
  const rnd = () => (seed = (seed * 16807) % 2147483647) / 2147483647;
  ctx.fillStyle = '#808080'; ctx.fillRect(0, 0, W, H);
  for (let i = 0; i < 5200; i++) { const v = 70 + rnd() * 120 | 0, x = rnd() * W, y = rnd() * H, l = H * (0.3 + rnd()); ctx.fillStyle = `rgba(${v},${v},${v},.5)`; for (const o of [0, -H]) ctx.fillRect(x, y + o, 0.6 + rnd() * 1.4, l); }
  return heightToNormal(c, 1.1);
}
```

- **Sunburst** (1024²):
  - A conic gradient at the centre with 1100 grey stops. It uses the same generator, `seed = seed*16807 % 2147483647`, `rnd = seed/2147483647`, with `seed = 11`.
  - `first = 100 + rnd()*60` is computed first. Stop i is at `i/1100` with value `i === 0 ? first : 100 + rnd()*60`. A final stop at 1 equals `first`.
  - Normal strength 2.4.
- Per-object copies:
  - `sunFor(d)`: clone the sunburst, `needsUpdate = true`, `repeat (1/d, 1/d)`, `offset (0.5, 0.5)`. Because extrude-cap UVs are in millimetres, this centres the pattern on the part.
  - `brushFor(u, v, turn = 0)`: clone the brushed map, `needsUpdate = true`, `repeat (u, v)`, `rotation turn`.

### 5.4 Materials (`MeshPhysicalMaterial` unless noted; `materials(kind)` builds a fresh set per finish)

`phys(o)` in the code below is shorthand for `new THREE.MeshPhysicalMaterial(o)`. A single `normalScale` number means both components.

| name | steel | rose gold |
|---|---|---|
| case (polished) | e2e4e7, metal 1, rough 0.06, DoubleSide | eeb193, same |
| caseBrushed (lug faces) | c6c9cd, metal 1, rough 0.3, anisotropy 0.7, normalMap brushFor(0.22, 0.1), normalScale 0.35, DoubleSide | e2a284, same |
| caseRound (turned faces) | c6c9cd, metal 1, rough 0.28, anisotropy 0.7, anisotropyRotation π/2, normalMap brushFor(0.9, 10, π/2), normalScale 0.3, DoubleSide | e2a284, same |
| steel | e6e8ea, metal 1, rough 0.1 | same |
| darkSteel (defined, not used) | 5c6066, metal 1, rough 0.3 | same |
| blued (screws, hairspring) | 1d43bd, metal 1, rough 0.15 | same |
| hands | 1b3da8, metal 1, rough 0.15 | same |
| slot (`MeshBasicMaterial`) | 04060d | same |
| index | eef0f2, metal 1, rough 0.07 | f3bfa2, same |
| chaton | e9bd6c, metal 1, rough 0.14 | same |
| ruby | 9c0420, metal 0, rough 0.04, emissive 2e0006, ior 2.0, clearcoat 1, clearcoatRoughness 0.02 | same |
| glass | 000000, metal 0, rough 0.02, ior 1.55, specularIntensity 0.4, transparent, AdditiveBlending, no depthWrite, DoubleSide | same |
| glassEdge | 55626c, metal 0, rough 0.08, ior 1.77, transparent, opacity 0.5, no depthWrite, DoubleSide | same |
| glassBack | 000000, metal 0, rough 0.02, ior 1.4, specularIntensity 0.5, transparent, AdditiveBlending, no depthWrite, DoubleSide | same |
| bridge | cfd1d3, metal 1, rough 0.27, normalMap Geneva, normalScale 0.5 | 82868c, same |
| anglage (polished bevels) | f4f5f6, metal 1, rough 0.05 | d9dce0, same |
| winder (ratchet and crown wheel faces) | dcdee0, metal 1, rough 0.3, anisotropy 0.8, normalMap brushFor(8, 0.2), normalScale 0.2 | e8b48c, same |
| plate | c4c6c9, metal 1, rough 0.3, normalMap perlage, normalScale 0.5 (raised for its close-up, 5.8) | 787b80, same |
| dial | cf7f66, metal 0.88, rough 0.36, anisotropy 0.8, normalMap brushFor(6, 0.2), normalScale 0.1 | e6e0d6, metal 0.75, rough 0.36, anisotropy 0.75, normalMap brushFor(6, 0.2), normalScale 0.1 |
| wheelColor | cb9442 | dc9f66 |
| dial print colour | `#4a2a1d` | `#2e2a26` |
| engraving colour | `#86602a` | `#e6b27e` |

- The glass is black and additive on purpose: only its reflections are drawn, over whatever is behind, so the dial stays perfectly sharp. There is no transmission.
- `wheelMat(M, diameter, color = wheelColor)` returns a new material each call: metal 1, rough 0.34, anisotropy 0.85, normalMap `sunFor(diameter)`, normalScale 0.07.
- The hit material `HIT = MeshBasicMaterial({ colorWrite: false, depthWrite: false })` is used for invisible discs that catch the pointer between spokes.
- **Strap.** Two materials shared by both finishes, dyed by `setStrap(name)`, which tweens both colours over 0.7s:

```js
const STRAPS = { Tobacco: ['#74452b', '#d8bd95'], Ink: ['#2b3150', '#c9cede'], Sand: ['#d3b48c', '#8a6a48'] };
const strapMat = phys({ color: STRAPS.Tobacco[0], roughness: 0.66, sheen: 0.25, sheenColor: new THREE.Color(0xc09a80), sheenRoughness: 0.55 });
const threadMat = phys({ color: STRAPS.Tobacco[1], roughness: 0.75 });
function setStrap(name) {
  const [a, b] = STRAPS[name].map((c) => new THREE.Color(c));
  gsap.to(strapMat.color, { r: a.r, g: a.g, b: a.b, duration: 0.7 }); gsap.to(threadMat.color, { r: b.r, g: b.g, b: b.b, duration: 0.7 });
}
```

  - The leather's normal map uses `normalScale (0.8, 0.8)`. Both leather textures use RepeatWrapping, `repeat (1, 1)` and anisotropy 8. The albedo is reduced to its grain, so one leather can take any colour:

```js
const tl = new THREE.TextureLoader(), base = 'https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/brown_leather/brown_leather_';
const set = (t, color) => { t.colorSpace = color ? THREE.SRGBColorSpace : THREE.NoColorSpace; t.wrapS = t.wrapT = THREE.RepeatWrapping; t.repeat.set(1, 1); t.anisotropy = 8; return t; };
tl.load(base + 'albedo_1k.jpg', (t) => { // keep the grain, drop the brown, so one leather can be dyed any colour
  const [c, x] = makeCanvas(1024); x.drawImage(t.image, 0, 0, 1024, 1024); const im = x.getImageData(0, 0, 1024, 1024), d = im.data; let m = 0;
  for (let i = 0; i < d.length; i += 4) m += d[i] * 0.4 + d[i + 1] * 0.5 + d[i + 2] * 0.1; m /= d.length / 4;
  for (let i = 0; i < d.length; i += 4) { const v = Math.min(255, 205 * (0.45 + 0.55 * (d[i] * 0.4 + d[i + 1] * 0.5 + d[i + 2] * 0.1) / m)); d[i] = d[i + 1] = d[i + 2] = v; }
  x.putImageData(im, 0, 0); strapMat.map = set(new THREE.CanvasTexture(c), true); strapMat.needsUpdate = true;
});
tl.load(base + 'nor_gl_1k.jpg', (t) => { strapMat.normalMap = set(t); strapMat.normalScale.set(0.8, 0.8); strapMat.needsUpdate = true; });
```

### 5.5 Geometry helpers

- `extrude(shape, depth, bevel = 0.04, curveSegments = 32)`: `ExtrudeGeometry` with `steps 1`, `bevelEnabled: bevel > 0`, `bevelThickness: bevel`, `bevelSize: bevel*0.8`, `bevelSegments 2`, then `translate(0, 0, -depth/2)` so it is centred on z.
- `circleShape(r, holeR)`: a disc, with an optional concentric hole.
- `zCylinder(r, h, seg = 32, r2 = r)`: `CylinderGeometry(r2, r, h, seg).rotateX(π/2)`. The axis runs along z, and the +z end has radius r2.
- `gearShape({ n, r, m, tooth = 0.5, saw = false, spokes = 0, rimW = 0.5, hubR = 0.6, spokeW = 0.35, spokeRot = 0 })`:

```js
const ra = r + (saw ? 1.7 : 0.95) * m, rd = r - 1.25 * m, step = TAU / n;
for (let i = 0; i < n; i++) {
  const a0 = i * step, N = saw ? 6 : 7;
  for (let k = 0; k <= N; k++) {          // tooth flank
    const t = k / N;
    const h = saw ? (t < 0.8 ? t / 0.8 : 1) : Math.pow(Math.sin(Math.PI * t), 0.42);
    const a = a0 + t * tooth * step, rr = rd + (ra - rd) * h;
    pts.push(new Vector2(Math.cos(a) * rr, Math.sin(a) * rr));
  }
  for (let k = 1; k <= 2; k++) {          // root
    const a = a0 + (tooth + (1 - tooth) * k / 3) * step;
    pts.push(new Vector2(Math.cos(a) * rd, Math.sin(a) * rd));
  }
}
// spokes: ri = rd - rimW; for each i: a1 = spokeRot + i*TAU/spokes, a2 = a1 + TAU/spokes,
// hole = arc(ri, a1 + spokeW/2/ri -> a2 - spokeW/2/ri, ccw) + arc(hubR, a2 - spokeW/2/hubR -> a1 + spokeW/2/hubR, cw), closed
```

- `ringTangents(g)` writes the brushing direction exactly at every vertex, instead of letting the shader guess it per triangle. Every turned part, wheel, balance rim and dial face gets it. `turned(pts, smooth)` lathes an (r, z) profile with 200 segments. Build adjoining faces from separate profiles so the edges between them stay crisp. `dialTop(r0, r1)` is a flat ring whose UVs run round and outwards, so the brushing fans from the centre.

```js
// one turned surface per profile, so the edges between them stay crisp
function turned(pts, smooth = 0) {
  let v = pts.map(([r, z]) => new THREE.Vector2(r, z)); if (smooth) v = new THREE.SplineCurve(v).getPoints(smooth);
  return ringTangents(new THREE.LatheGeometry(v.reverse(), 200).rotateX(Math.PI / 2));
}
function ringTangents(g) { // the brushing direction, exact at every point rather than guessed per triangle
  const p = g.attributes.position, t = new Float32Array(p.count * 4);
  for (let i = 0; i < p.count; i++) { const x = p.getX(i), y = p.getY(i), l = Math.hypot(x, y) || 1; t.set([-y / l, x / l, 0, 1], i * 4); }
  g.setAttribute('tangent', new THREE.BufferAttribute(t, 4)); return g;
}
```

```js
function dialTop(r0, r1) {
  const g = new THREE.RingGeometry(Math.max(r0, 0.01), r1, 240, 3, 0, TAU), p = g.attributes.position, uv = g.attributes.uv;
  for (let ring = 0, i = 0; ring <= 3; ring++) for (let k = 0; k <= 240; k++, i++) uv.setXY(i, k / 240, Math.hypot(p.getX(i), p.getY(i)));
  return ringTangents(g);
}
```

- `solid()` collects triangles with explicit normals and winds each one to match. `facets()` makes flat-shaded facets, all facing +z.

```js
// collects triangles with the normals we want, and winds each one to match its normal
function solid() {
  const P = [], N = [], U = [], groups = [];
  const v = (a) => new THREE.Vector3(...a), e1 = new THREE.Vector3(), e2 = new THREE.Vector3();
  return {
    tri(a, b, c, na, nb, nc, ua, ub, uc) {
      e1.subVectors(v(b), v(a)); e2.subVectors(v(c), v(a)); e1.cross(e2);
      if (e1.x * (na[0] + nb[0] + nc[0]) + e1.y * (na[1] + nb[1] + nc[1]) + e1.z * (na[2] + nb[2] + nc[2]) < 0) { [b, c] = [c, b]; [nb, nc] = [nc, nb]; [ub, uc] = [uc, ub]; }
      P.push(...a, ...b, ...c); N.push(...na, ...nb, ...nc); U.push(...ua, ...ub, ...uc);
    },
    quad(a, b, c, d, na, nb, nc, nd, ua, ub, uc, ud) { this.tri(a, b, c, na, nb, nc, ua, ub, uc); this.tri(a, c, d, na, nc, nd, ua, uc, ud); },
    group(m) { const at = P.length / 3; if (groups.length) groups[groups.length - 1].count = at - groups[groups.length - 1].start; groups.push({ start: at, count: Infinity, m }); },
    done() {
      const g = new THREE.BufferGeometry();
      g.setAttribute('position', new THREE.Float32BufferAttribute(P, 3)); g.setAttribute('normal', new THREE.Float32BufferAttribute(N, 3)); g.setAttribute('uv', new THREE.Float32BufferAttribute(U, 2));
      if (groups.length) { this.group(0); groups.pop(); groups.forEach((x) => g.addGroup(x.start, x.count, x.m)); }
      return g;
    },
  };
}
// flat facets through a list of points
function facets(pts, faces) {
  const g = new THREE.BufferGeometry(), pos = [];
  for (const f of faces) { let [a, b, c] = f.map((i) => pts[i]); if ((b[0] - a[0]) * (c[1] - a[1]) - (b[1] - a[1]) * (c[0] - a[0]) < 0) [b, c] = [c, b]; pos.push(...a, ...b, ...c); }
  g.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3)); g.setAttribute('uv', new THREE.Float32BufferAttribute(pos.filter((_, i) => i % 3 < 2), 2)); g.computeVertexNormals(); return g;
}
```

- **Bridge outlines.** `limbs()` describes a bridge as a distance field of tapered limbs `[x1, y1, r1, x2, y2, r2]`, blended smoothly and trimmed to the movement's edge. `trace()` turns the field into an evenly spaced outline with normals. `plateGeo()` gives it flat faces (group 0) and 45° bevels, side walls and chamfered holes (group 1).

```js
const smin = (a, b, k) => { const h = Math.max(k - Math.abs(a - b), 0) / k; return Math.min(a, b) - h * h * k * 0.25; };
function limbs(list, k = 2.2, edge = 11.95) { // list of [x1,y1,r1,x2,y2,r2] tapered limbs, trimmed to the movement's edge
  return (x, y) => {
    let d = 1e9;
    for (const [ax, ay, ar, bx = ax, by = ay, br = ar] of list) { const dx = bx - ax, dy = by - ay, t = Math.min(1, Math.max(0, ((x - ax) * dx + (y - ay) * dy) / (dx * dx + dy * dy || 1))); d = smin(d, Math.hypot(x - ax - dx * t, y - ay - dy * t) - (ar + (br - ar) * t), k); }
    return -smin(-d, -(Math.hypot(x, y) - edge), 0.5);
  };
}
function trace(f) {
  const h = 0.16, n = 160, o = -h * n / 2, F = new Float32Array((n + 1) * (n + 1)), link = new Map(), pt = new Map();
  for (let j = 0; j <= n; j++) for (let i = 0; i <= n; i++) F[j * (n + 1) + i] = f(o + i * h, o + j * h);
  const V = (i, j) => F[j * (n + 1) + i], cut = (i, j, k, l) => { const id = `${i},${j},${k},${l}`; if (!pt.has(id)) { const a = V(i, j), t = a / (a - V(k, l)); pt.set(id, [o + (i + (k - i) * t) * h, o + (j + (l - j) * t) * h]); } return id; };
  for (let j = 0; j < n; j++) for (let i = 0; i < n; i++) {
    const c = [[i, j], [i + 1, j], [i + 1, j + 1], [i, j + 1]], ids = [];
    for (let e = 0; e < 4; e++) { const a = c[e], b = c[(e + 1) % 4]; if (V(...a) < 0 !== V(...b) < 0) ids.push(a[0] + a[1] < b[0] + b[1] ? cut(...a, ...b) : cut(...b, ...a)); }
    for (let e = 0; e + 1 < ids.length; e += 2) { const [a, b] = [ids[e], ids[e + 1]]; (link.get(a) || link.set(a, []).get(a)).push(b); (link.get(b) || link.set(b, []).get(b)).push(a); }
  }
  let best = [];
  const seen = new Set();
  for (const s0 of link.keys()) { if (seen.has(s0)) continue; const loop = []; let at = s0; while (at && !seen.has(at)) { seen.add(at); loop.push(pt.get(at)); at = link.get(at).find((x) => !seen.has(x)); } if (loop.length > best.length) best = loop; }
  // even spacing, then settle each point onto the outline and take its normal from the field
  const L = [0]; best.forEach((p, i) => { const q = best[(i + 1) % best.length]; L.push(L[i] + Math.hypot(q[0] - p[0], q[1] - p[1])); });
  const total = L[best.length], m = Math.round(total / 0.13), out = []; let k = 0;
  for (let i = 0; i < m; i++) {
    const at = i / m * total; while (L[k + 1] < at) k++;
    const a = best[k], b = best[(k + 1) % best.length], t = (at - L[k]) / (L[k + 1] - L[k] || 1); let x = a[0] + (b[0] - a[0]) * t, y = a[1] + (b[1] - a[1]) * t, nx, ny;
    for (let r = 0; r < 3; r++) { const e = 0.05; nx = f(x + e, y) - f(x - e, y); ny = f(x, y + e) - f(x, y - e); const l = Math.hypot(nx, ny) || 1; nx /= l; ny /= l; const d = f(x, y); x -= nx * d; y -= ny * d; }
    out.push({ x, y, nx, ny });
  }
  return out;
}
function plateGeo(loop, holes, depth, bevel) {
  const s = solid(), z1 = depth / 2, z0 = z1 - bevel, loops = [loop];
  for (const [x, y, r] of holes) loops.push(Array.from({ length: 40 }, (_, i) => { const a = i / 40 * TAU, c = Math.cos(a), t = Math.sin(a); return { x: x + c * r, y: y + t * r, nx: -c, ny: -t }; }));
  const inset = loops.map((l) => l.map((p) => new THREE.Vector2(p.x - p.nx * bevel, p.y - p.ny * bevel))), all = inset.flat();
  const tris = THREE.ShapeUtils.triangulateShape(inset[0], inset.slice(1));
  s.group(0);
  for (const sg of [1, -1]) for (const t of tris) { const [a, b, c] = t.map((i) => all[i]), n = [0, 0, sg]; s.tri([a.x, a.y, z1 * sg], [b.x, b.y, z1 * sg], [c.x, c.y, z1 * sg], n, n, n, [a.x, a.y], [b.x, b.y], [c.x, c.y]); }
  s.group(1);
  const q = Math.SQRT1_2;
  loops.forEach((l, li) => l.forEach((p, i) => {
    const j = (i + 1) % l.length, r = l[j], a = inset[li][i], b = inset[li][j], u = [i * 0.1, 0], w = [i * 0.1 + 0.1, 0], u1 = [i * 0.1, 0.2], w1 = [i * 0.1 + 0.1, 0.2];
    for (const g of [1, -1]) s.quad([p.x, p.y, z0 * g], [r.x, r.y, z0 * g], [b.x, b.y, z1 * g], [a.x, a.y, z1 * g], [p.nx * q, p.ny * q, q * g], [r.nx * q, r.ny * q, q * g], [r.nx * q, r.ny * q, q * g], [p.nx * q, p.ny * q, q * g], u, w, w1, u1);
    s.quad([p.x, p.y, -z0], [r.x, r.y, -z0], [r.x, r.y, z0], [p.x, p.y, z0], [p.nx, p.ny, 0], [r.nx, r.ny, 0], [r.nx, r.ny, 0], [p.nx, p.ny, 0], u, w, w1, u1);
  }));
  return s.done();
}
```

- Geometry is identical in both finishes, so wrap shared pieces in `once(key, fn)`, a cache that builds each piece only once.

### 5.6 The watch

There are two roots, `ROOTS.steel` and `ROOTS.gold`, both added to the scene. Only the active one is visible, and `show(kind)` also sets every layer of that watch visible again, because the finishing shots hide some. `buildWatch(kind)` fills the current root with layer groups. Each group's `userData` starts as `{ key, offset, lift: 0 }`, where `offset` is mm along the axis when apart:

| group | key | offset |
|---|---|---|
| caseback | caseback | -47 |
| bridges | bridges | -37 |
| balance | balance | -27 |
| train | train | -17 |
| mainplate | mainplate | -5 |
| case | case | 7 |
| dial | dial | 15 |
| hour | hands | 20 |
| minute | hands | 22 |
| seconds | hands | 24 |
| crystal | crystal | 30 |

- **Case.** Eight `turned` profiles, so polished and brushed faces meet at crisp edges (the last number is the spline smoothing):

```js
turn('rehaut', [[11.25, 1.38], [11.5, 2.95]], M.caseRound);
turn('lip', [[11.5, 2.95], [11.62, 3.2]], M.case);
turn('bezel', [[11.62, 3.2], [11.8, 3.42], [12.15, 3.5], [12.6, 3.36], [13.0, 2.98], [13.16, 2.6]], M.case, 36);
turn('groove', [[13.16, 2.6], [12.98, 2.5], [12.98, 2.36]], M.case);
turn('shoulder', [[12.98, 2.36], [13.3, 2.32], [13.6, 1.98]], M.case);
turn('flank', [[13.6, 1.98], [13.72, 0.7], [13.7, -0.9], [13.56, -2.0]], M.caseRound, 20);
turn('under', [[13.56, -2.0], [13.2, -2.55], [12.72, -2.95]], M.case);
turn('inside', [[12.72, -2.95], [12.72, 0.9], [11.35, 0.95], [11.25, 1.38]], M.caseRound);
```

- **Lugs.** One lug is swept along y as 73 rings of 7 points: it leaves the case, narrows, and turns down to the wrist. Faces are `caseBrushed` (group 0) with polished `case` chamfers (group 1).

```js
function lugGeometry() {
  const Y0 = 7.5, Y1 = 18.2, N = 72, XI = 6.95, s = solid(), rings = [];
  for (let j = 0; j <= N; j++) {
    const q = 1 - Math.pow(1 - j / N, 1.8), y = Y0 + (Y1 - Y0) * q;
    let t = 2.42 - 0.15 * q - 3.5 * Math.pow(q, 2.5), b = -2.1 - 1.3 * Math.pow(q, 1.6);
    const e = q > 0.84 ? Math.sqrt(Math.max(0, 1 - ((q - 0.84) / 0.16) ** 2)) : 1, m = (t + b) / 2; t = m + (t - m) * Math.max(e, 0.02); b = m + (b - m) * Math.max(e, 0.02);
    const xo = XI + (2 + 2.45 * Math.exp(-(y - 7.5) / 2.5)) * (0.5 + 0.5 * e), k = Math.min(1, (t - b) / 1.4);
    rings.push({ y, p: [[XI, b], [XI, t - 0.2 * k], [XI + 0.2, t], [xo - 0.62, t], [xo, t - 0.5 * k], [xo, b + 0.25 * k], [xo - 0.3, b]].map(([x, z]) => { const y0 = Math.sqrt(Math.max(0, 174 - x * x)); return [x, z, y0 + (Y1 - y0) * q]; }) });
  }
  const nrm = (j, e, end) => { // facet e, at its first or second edge
    const r = rings[j], a = r.p[e], b = r.p[(e + 1) % 7], up = rings[Math.min(N, j + 1)], dn = rings[Math.max(0, j - 1)], i = end ? (e + 1) % 7 : e;
    const T = new THREE.Vector3(up.p[i][0] - dn.p[i][0], up.p[i][2] - dn.p[i][2], up.p[i][1] - dn.p[i][1]), E = new THREE.Vector3(b[0] - a[0], b[2] - a[2], b[1] - a[1]), n = E.cross(T).normalize();
    const out = [[-1, 0], [-1, 1], [0, 1], [1, 1], [1, 0], [1, -1], [0, -1]][e]; if (n.x * out[0] + n.z * out[1] < 0) n.negate(); return n.toArray();
  };
  for (const grp of [0, 1]) {
    s.group(grp);
    for (let e = 0; e < 7; e++) if (e % 2 === grp || (e === 6 && grp === 0)) { if (e === 6 && grp) continue;
      for (let j = 0; j < N; j++) { const A = rings[j], B = rings[j + 1], f = (e + 1) % 7, P3 = (r, i) => [r.p[i][0], r.p[i][2], r.p[i][1]], w = Math.hypot(A.p[f][0] - A.p[e][0], A.p[f][1] - A.p[e][1]);
        s.quad(P3(A, e), P3(A, f), P3(B, f), P3(B, e), nrm(j, e, 0), nrm(j, e, 1), nrm(j + 1, e, 1), nrm(j + 1, e, 0), [0, A.y], [w, A.y], [w, B.y], [0, B.y]); } }
  }
  return s.done();
}
```

  - The mirror lug is the same geometry scaled by (-1, 1, 1), with vertices 2 and 3 of every triangle swapped (position, normal and uv) to restore the winding. Place both at `rotation.z` 0 and π, giving 4 lugs.
- **Spring bars and strap.** A group with two subgroups (rotation.z 0 and π). In each subgroup:
  - child 0 is the bar: `CylinderGeometry(0.3, 0.3, 14, 20).rotateZ(π/2)` at (0, 16, -0.95), material `steel`;
  - child 1 is a group with the leather and its stitches.
- **Strap geometry.** Curved to meet the case, padded in the middle, with rolled edges and a rounded tip. Both long edges and the case end are stitched with instanced capsules.

```js
const strapCurve = new THREE.CatmullRomCurve3([[11.9, -0.3], [16, -0.95], [20.5, -3.0], [24.6, -7.2], [27, -13], [27.3, -20], [25.4, -27], [21.5, -33]].map(([y, z]) => new THREE.Vector3(0, y, z)));
const strapLen = strapCurve.getLength(), SW = 6.72;
function strapPoint(across, d, up) { // d: distance along the leather
  const t = Math.min(1, d / strapLen), p = strapCurve.getPointAt(t), g = strapCurve.getTangentAt(t);
  return [across, p.y - g.z * up, p.z + g.y * up];
}
const strapWidth = (t) => (1 - 0.13 * Math.min(1, t * 1.3)) * (t > 0.93 ? Math.sqrt(Math.max(0, 1 - ((t - 0.93) / 0.07) ** 2)) : 1);
const strapTop = (a, t) => 0.42 + (0.62 - 0.56 * Math.min(1, t * 3)) * (1 - smooth01((Math.abs(a) - 0.52) / 0.26)); // padding
const smooth01 = (v) => { v = Math.min(1, Math.max(0, v)); return v * v * (3 - 2 * v); };
const strapStart = (x) => Math.sqrt(13.85 ** 2 - x * x) - 11.9;
function strapGeometry() {
  const N = 130, sec = [], pos = [], uv = [], idx = []; // section as [across -1..1, top?, roundness]
  for (let k = 0; k <= 30; k++) sec.push([-1 + 2 * k / 30, 1]);
  for (let k = 0; k <= 10; k++) sec.push([1 - 2 * k / 10, 0]);
  const S = sec.length;
  for (let i = 0; i <= N; i++) for (let k = 0; k <= S; k++) {
    const [a, top] = sec[k % S], t0 = i / N, x = a * SW * Math.max(0.001, strapWidth(t0)), st0 = strapStart(a * SW), d = st0 + (strapLen - st0) * t0;
    const edge = Math.sqrt(Math.max(0, 1 - Math.max(0, (Math.abs(a) - 0.93) / 0.07) ** 2)), end = i === 0 ? 0.5 : 1; // rolled edges
    pos.push(...strapPoint(x, d, (top ? strapTop(a, t0) * (0.35 + 0.65 * edge) : -0.45 * (0.35 + 0.65 * edge)) * end));
    uv.push(x / 14 + 0.5, d / 14);
  }
  for (let i = 0; i < N; i++) for (let k = 0; k < S; k++) { const a = i * (S + 1) + k, b = a + S + 1; idx.push(a, a + 1, b, b, a + 1, b + 1); }
  for (let k = 1; k < 30; k++) { const o = 31 + Math.round((30 - k) / 3), o2 = 31 + Math.round((30 - k - 1) / 3); idx.push(k, o, k + 1); if (o !== o2) idx.push(k + 1, o, o2); }
  const g = new THREE.BufferGeometry();
  g.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3)); g.setAttribute('uv', new THREE.Float32BufferAttribute(uv, 2));
  g.setIndex(idx); g.computeVertexNormals();
  return g;
}
function strapStitches() {
  const at = [], q = 0.83;
  for (const sx of [-1, 1]) for (let d = strapStart(q * SW) + 2.1; d < strapLen * 0.915; d += 0.82) at.push([sx, d]);
  const m = new THREE.InstancedMesh(new THREE.CapsuleGeometry(0.085, 0.4, 4, 8), threadMat, at.length + 14), o = new THREE.Object3D(), nx = new THREE.Vector3();
  let n = 0;
  const put = (x, d, up, cross) => {
    const p = strapPoint(x, d, up), g = strapCurve.getTangentAt(Math.min(1, d / strapLen));
    o.position.set(...p); o.up.set(1, 0, 0); o.quaternion.setFromUnitVectors(yAxis, cross ? nx.set(1, 0, 0) : g); o.updateMatrix(); m.setMatrixAt(n++, o.matrix);
  };
  for (const [sx, d] of at) { const t = d / strapLen; put(sx * q * SW * strapWidth(t), d, strapTop(q, t) + 0.0, false); }
  for (let i = 0; i < 14; i++) { const x = -5.33 + i * 0.82; put(x, strapStart(q * SW) + 2.1 + 0, strapTop(x / SW, 0.05) + 0.0, true); }
  return m;
}
```

- **Crown and stem.**
  - Crown: `extrude(gearShape({ n: 34, r: 1.95, m: 0.12, tooth: 0.55 }), 1.9, 0.14, 8).rotateY(π/2)`, material `case`, at (15.25, 0, 0.1).
  - Cap: `turned([[0, 0.34], [0.9, 0.3], [1.5, 0.16], [1.82, -0.05]], 20).rotateY(π/2)`, material `case`, at (16.32, 0, 0.1).
  - Stem: `CylinderGeometry(1.15, 1.15, 1.6, 40).rotateZ(π/2)`, material `case`, at (13.9, 0, 0.1).
- **Crystal.** Both parts are excluded from picking.
  - Dome: `turned` over 25 points, `r = 11.48*i/24`, `z = 3.42 - 0.42*(r/11.48)²`, material `glass`, `renderOrder 5`.
  - Edge: `turned([[11.2, 3.03], [11.48, 3.0], [11.5, 2.5], [11.2, 2.46]])`, material `glassEdge`.
- **Dial.** The inner radius `r0` is 0 for steel (a full disc) and 8.7 for gold (an open chapter ring).
  - Body: `extrude(circleShape(11.24, r0), 0.26, 0.02, 128)`, material `index`, z 1.2.
  - Face: `dialTop(r0 ? r0 + 0.05 : 0, 11.24)`, material `dial`, z 1.37.
- **Dial print.** A `PlaneGeometry(22.6, 22.6)` at z 1.385 with `MeshPhysicalMaterial({ map: dialPrint(M), transparent: true, depthWrite: false, roughness: 0.55, metalness: 0, polygonOffset: true, polygonOffsetFactor: -2 })`, marked `userData.flat`.
  - `dialPrint` draws on a 2048² canvas with `k = 2048/22.6` px per mm, translated to the centre. Stroke and fill use the print colour, with `lineCap butt`.
  - A circle at R1 = 10.45 mm, line width 0.035 mm.
  - 60 ticks at angle `a = i/60*TAU`, drawn from `(sin a, -cos a)*R1` outwards. Every 5th tick runs to R2 + 0.05 at width 0.12; the others run to R2 - 0.15 at width 0.05 (R2 = 11.0).
  - Text uses `textAlign center` and `textBaseline middle`. `spaced(text, size, y, weight, family, spacing)` sets `font = weight + ' ' + size*k + 'px ' + family`, sets `ctx.letterSpacing = spacing*k + 'px'` (if supported), and draws with `fillText(text, spacing*k/2, y*k)`. Canvas y is negative towards 12.
    - Steel: "ILVAR" (1.45, y -4.5, 600, Cormorant Garamond, 0.36); "Nº 3" (0.62, -3.1, 500, Cormorant Garamond, 0.06); "GENÈVE" (0.5, 5.0, 500, Hanken Grotesk, 0.16).
    - Gold: "ILVAR" (0.75, -9.55, 600, Cormorant, 0.22); "GENÈVE" (0.42, 9.6, 500, Hanken, 0.12).
  - The texture is sRGB with max anisotropy. The fonts must be loaded before it is drawn (see 9).
- **Hour indices.** Faceted batons with a roof ridge, material `index`, z 1.32:

```js
const baton = () => { const a = 0.27, b = 0.98, h = 0.3; return facets([[-a, -b, 0.1], [a, -b, 0.1], [a, b, 0.1], [-a, b, 0.1], [0, -b + 0.2, h], [0, b - 0.2, h]], [[0, 1, 4], [1, 2, 5], [1, 5, 4], [2, 3, 5], [3, 0, 4], [3, 4, 5]]); };
```

  - For i in 0..11: `a = π/2 - i*TAU/12`. The radius is 9.2 for steel and 9.75 for gold. `rotation.z = a - π/2`.
  - Steel doubles 12 o'clock with two bars offset tangentially by ±0.36: position `(cos a*rr - sin a*o, sin a*rr + cos a*o)`.
  - Gold skips i = 0 and i = 6 and scales each index by (0.85, 0.7, 1).
- **Hands.** Dauphine hands with a ridge down the middle, so the two halves catch the light separately:

```js
const dauphine = (len, w, tail, h) => { const y = len * 0.22; return facets([[0, len, 0], [w / 2, y, 0], [0, -tail, 0], [-w / 2, y, 0], [0, y, h]], [[0, 1, 4], [1, 2, 4], [2, 3, 4], [3, 0, 4]]); };
```

  - Each hand is `dauphine(len, w, tail, 0.17)` at local z -0.04 plus a hub `turned([[0, 0.17], [hubR*0.7, 0.16], [hubR, 0.08], [hubR, -0.06]])`, both in the `hands` material.
  - Hour: len 6.3, w 1.15, tail 1.0, z 1.85, hub 0.8. Minute: 9.7, 0.95, 1.2, z 2.05, hub 0.62.
  - Seconds, at z 2.28, in `index` for gold and `steel` for steel:
    - needle shape (-0.1,-3.1), (0.1,-3.1), (0.055,10.6), (-0.055,10.6), `extrude(…, 0.06, 0.02, 2)`;
    - counterweight `turned([[0, 0.09], [0.4, 0.075], [0.5, 0], [0.5, -0.05]])` at y -2.4;
    - hub `turned([[0, 0.17], [0.28, 0.16], [0.38, 0.08], [0.38, -0.1]])`.
- **Main plate.** `circleShape(12.6)`, `extrude(…, 0.8, 0.06, 128)`, material `plate`, z 0.4.
  - Gold cuts 5 spoke windows: for i in 0..4, `a1 = 0.62 + i*TAU/5`, `a2 = a1 + TAU/5`, outer radius 11.2, hub radius 1.7, spoke width 0.95. The windows use the same arc construction as the gear spokes.
  - Steel only adds front jewels at the barrel, centre, third, fourth, escape, balance and pallet positions (z 0.9, facing +z).
- **Jewels and screws** sit a hair below the surface around them. `dir < 0` turns them over to face the back. Slot angles come from the seeded generator, so they are the same on every load.

```js
// jewels and screws sit in chamfered holes, a hair below the surface around them
function jewel(M, x, y, z, dir) {
  const g = new THREE.Group(), side = new THREE.Group(); if (dir < 0) side.rotation.y = Math.PI;
  const ch = new THREE.Mesh(once('chaton', () => turned([[0.36, -0.06], [0.4, 0.05], [0.47, 0.08], [0.58, 0.08], [0.64, 0.03], [0.64, -0.15]])), M.chaton);
  const rb = new THREE.Mesh(once('ruby', () => turned([[0.07, -0.05], [0.12, 0], [0.24, 0.045], [0.33, 0.04], [0.39, 0]], 18)), M.ruby);
  const hole = new THREE.Mesh(once('pivot', () => zCylinder(0.09, 0.1, 16)), M.steel); hole.position.z = -0.05;
  side.add(ch, rb, hole); g.add(side); g.position.set(x, y, z);
  return g;
}
let slotSeed = 3;
function screw(M, x, y, z, dir, r = 0.5) {
  const g = new THREE.Group(), side = new THREE.Group(); if (dir < 0) side.rotation.y = Math.PI;
  const head = new THREE.Mesh(once('screw', () => turned([[0, 0.12], [0.55, 0.105], [0.82, 0.07], [0.9, 0.05], [1, -0.05], [1, -0.4]])), M.blued);
  head.scale.set(r, r, 0.6);
  const slot = new THREE.Mesh(once('slot', () => new THREE.BoxGeometry(1.86, 0.2, 0.12)), M.slot); slot.scale.set(r, r, 0.6);
  slot.position.z = 0.04; slot.rotation.z = (slotSeed = (slotSeed * 16807) % 2147483647) / 2147483647 * Math.PI;
  side.add(head, slot); g.add(side); g.position.set(x, y, z);
  return g;
}
```


**Movement layout.** Wheel centres (x, y) and the train:

| key | position | teeth n | module m | z | thick | spokes | pinion pn / pm |
|---|---|---|---|---|---|---|---|
| barrel | (-4.75, 4.75) | 84 | 0.14 | -0.9 | 1.3 | 0 | – |
| center | (0, 0) | 80 | 0.10 | -0.45 | 0.28 | 5 | 12 / 0.14 |
| third | (3.686, -2.581) | 75 | 0.085 | -0.8 | 0.26 | 5 | 10 / 0.10 |
| fourth | (1.88, -5.709) | 96 | 0.06 | -0.45 | 0.24 | 4 | 10 / 0.085 |
| escape | (4.836, -6.501) | 15 | 0.2 | -0.8 | 0.22 | 4 | 6 / 0.06 (saw teeth, r = 1.55) |
| pallet | (6.07, -4.44) | | | | | | |
| balance | (8.0, -1.2) | | | | | | |

- Pitch radius `r = t.r ?? m*n/2`. Centre distances equal the wheel radius plus the pinion radius it drives, for example 5.88 + 0.84 = 6.72 for barrel to centre.
- Each wheel is a group at its position with `userData.wheel = key`. It contains:
  - The wheel: `extrude(shape, thick, 0.03, 24)` at its z.
    - Spoked wheels use `gearShape({ n, r, m, saw, tooth: saw ? 0.42 : 0.5, spokes, rimW: saw ? 0.3 : 0.42, hubR: saw ? 0.35 : 0.62, spokeW: saw ? 0.18 : 0.3, spokeRot: 0.2 })`.
    - The barrel uses `gearShape({ n, r, m })`.
    - Material: `wheelMat(M, r*2 + 0.6, saw ? 0xd9dde0 : wheelColor)`. The escape wheel's material is then set to metalness 1 and roughness 0.14. Pass the geometry through `ringTangents`.
  - A hit disc `zCylinder(r + m, max(thick, 0.3), 32)` with `HIT` at the same z.
  - Barrel only: a drum `ringTangents(extrude(circleShape(r - 0.25), 1.0, 0.05, 96))` with the same material at z `t.z - 0.2`.
  - A pinion `extrude(gearShape({ n: pn, r: pm*pn/2, m: pm, tooth: 0.46 }), 1.1, 0.02, 8)`, material `steel`, at z -0.6.
  - An arbor `zCylinder(0.16, 2.9, 16)`, material `steel`, at z -0.6.
  - `userData.wheel = key` is set on the group, the wheel mesh, the hit disc and the barrel drum. The pinion and arbor do not carry it; `pick()` finds the key by walking up to the group.
- Tooth phases, so that each wheel meshes with the pinion it drives. They are added to the animated angle every frame:

```js
const phase = { barrel: 0 }, chain = ['barrel', 'center', 'third', 'fourth', 'escape'];
for (let i = 0; i < chain.length - 1; i++) {
  const A = TRAIN[i], B = TRAIN[i + 1];
  const th = Math.atan2(P[B.key].y - P[A.key].y, P[B.key].x - P[A.key].x);
  const stepA = TAU / A.n, stepB = TAU / B.pn;
  const cA = 0.25 * stepA, cB = 0.23 * stepB;
  phase[B.key] = th + Math.PI - cB - 0.5 * stepB + (th - cA - phase[A.key]) * A.n / B.pn;
}
```

- **Balance.** A group at (8.0, -1.2, -1.3) with `userData.wheel = 'balance'`. Material `wheelMat(M, 8.6, gold ? 0xe3a978 : 0xd3a04e)`. The rim and arm go through `ringTangents`.
  - Rim: `circleShape(3.95, 3.45)`, `extrude(…, 0.5, 0.05, 96)`.
  - Arm: a rectangle ±3.6 × ±0.22, `extrude(…, 0.3, 0.04, 4)`.
  - Hit disc: `zCylinder(4.3, 0.6, 32)` with `HIT`.
  - 8 timing screws: `CylinderGeometry(0.2, 0.2, 0.45, 16)` at radius 4.12, angle `i*TAU/8 + TAU/16`, `rotation.z = a - π/2`. Material `chaton` for gold, `steel` for steel.
  - Staff: `zCylinder(0.18, 2.4, 16)` at z -0.3. Roller: `zCylinder(0.55, 0.15, 24)` at z 0.4.
- **Hairspring.** It goes in the balance layer, not the balance group.
  - Path: 901 points with `t = i/900`, angle `t*13*TAU`, radius `0.5 + 2.55t`.
  - `TubeGeometry(CatmullRomCurve3(pts), 1400, 0.03, 5, false)`, material `blued`, at (8.0, -1.2, -1.85).
- **Pallet fork.** A group at (6.07, -4.44, -1.0) holding an inner group `fp`. `fp.rotation.z` equals the angle from the pallet to the balance.
  - Lever: (-1.2,-0.16), (3.3,-0.1), (3.5,0), (3.3,0.1), (-1.2,0.16).
  - Anchor: (-1.6,-1.3), (-0.4,-0.25), (-0.4,0.25), (-1.6,1.3), (-1.85,1.1), (-0.8,0), (-1.85,-1.1).
  - Both are `extrude(…, 0.18, 0.03, 4)` in `steel`.
  - Two pallet stones: `BoxGeometry(0.5, 0.22, 0.3)` in `ruby`, at (-1.85, ±1.3, 0).
- **Bridges.** Each is `plateGeo(trace(limbs(list, k)), holes, depth, 0.17)` with materials `[bridge, anglage]`. The code below gives every outline, hole, jewel (`gem`), screw (`bolt`), the engraving and the two winding wheels. `P` holds the wheel centres above and `L` holds the layer groups.

```js
const BZ = -2.2, FACE = BZ - 0.3, back = -1;
const J = 0.67, SC = 0.6;
const bridge = (key, list, holes, z = BZ, depth = 0.6, k) => {
  const m = new THREE.Mesh(once(key, () => plateGeo(trace(limbs(list, k)), holes, depth, 0.17)), [M.bridge, M.anglage]);
  m.position.z = z; L.bridges.add(m); return m;
};
const gem = (x, y, face = FACE) => L.bridges.add(jewel(M, x, y, face + 0.07, back));
const bolt = (x, y, face = FACE, r = 0.56) => L.bridges.add(screw(M, x, y, face + 0.05, back, r));
const { barrel: B, third: T3, fourth: T4, escape: E, pallet: PF, balance: BA } = P;
// barrel bridge: carries the ratchet and crown wheels, and reaches down to the centre
bridge('bBarrel', [[B.x, B.y, 6.6], [-6.5, 2, 4.6, -10, -1.6, 1.8], [-2, 2, 3, 0, 0, 1.55], [0, 7.4, 3.6, 3.4, 9.4, 2]], [[0, 0, J], [-9.9, -1.6, SC], [3.7, 9.4, SC]]);
gem(0, 0); bolt(-9.9, -1.6); bolt(3.7, 9.4);
// train bridge: a curved arm over the third, fourth and escape wheels
bridge('bTrain', [[T3.x, T3.y, 1.35, T4.x, T4.y, 1.7], [T4.x, T4.y, 1.6, E.x, E.y, 1.15], [T4.x, T4.y, 1.7, -3.6, -8.6, 2.2], [-3.6, -8.6, 2.2, -8, -7.4, 1.9]], [[T3.x, T3.y, J], [T4.x, T4.y, J], [E.x, E.y, J], [-7.9, -7.2, SC], [-0.8, -7.3, SC]]);
gem(T3.x, T3.y); gem(T4.x, T4.y); gem(E.x, E.y); bolt(-7.9, -7.2); bolt(-0.8, -7.3);
bridge('bPallet', [[PF.x, PF.y, 1.1, 7.6, -6.6, 1], [7.6, -6.4, 1, 7.4, -7.6, 1.15]], [[PF.x, PF.y, J], [7.4, -7.5, SC]], BZ + 0.1, 0.45, 1);
gem(PF.x, PF.y, BZ - 0.125); bolt(7.4, -7.5, BZ - 0.125);
// balance cock: one screw, one jewel, and the engraving
bridge('bCock', [[BA.x, BA.y, 1.5, 8.9, 2.4, 1.35], [8.9, 2.4, 1.5, 8.6, 5.6, 2.3]], [[BA.x, BA.y, 0.9], [8.5, 6.1, SC]], BZ - 0.2, 0.7);
{ const g = jewel(M, BA.x, BA.y, BZ - 0.48, back); g.scale.set(1.34, 1.34, 1); L.bridges.add(g); } bolt(8.5, 6.1, BZ - 0.55);
// engraving, filled with gold
const engrave = (w, h, x, y, z, rot, draw, layer = L.bridges) => {
  const k = 110, [c, ctx] = makeCanvas(w * k, h * k); ctx.scale(k, k); ctx.translate(w / 2, h / 2); ctx.fillStyle = ctx.strokeStyle = M.engraved; ctx.textAlign = 'center'; ctx.textBaseline = 'middle'; draw(ctx);
  const t = new THREE.CanvasTexture(c); t.colorSpace = THREE.SRGBColorSpace; t.anisotropy = renderer.capabilities.getMaxAnisotropy();
  const m = new THREE.Mesh(new THREE.PlaneGeometry(w, h), phys({ map: t, transparent: true, depthWrite: false, metalness: 0.7, roughness: 0.35, polygonOffset: true, polygonOffsetFactor: -2 }));
  m.rotation.set(0, Math.PI, rot); m.position.set(x, y, z - 0.012); m.userData.flat = true; layer.add(m);
};
const line = (ctx, text, y, size, sp, font = '600 {}px "Cormorant Garamond", serif') => { ctx.font = font.replace('{}', size); ctx.letterSpacing = sp + 'px'; ctx.fillText(text, sp / 2, y); };
engrave(7, 2.4, -4.2, -8.05, FACE, 0.22, (x) => { line(x, 'ILVAR', -0.42, 1.02, 0.26); line(x, 'GENÈVE', 0.52, 0.5, 0.17, '500 {}px "Hanken Grotesk", sans-serif'); });
engrave(3.2, 4.4, 8.85, 3.1, BZ - 0.55, 0, (x) => { // a scroll of leaves on the cock
  x.lineWidth = 0.06; x.lineCap = 'round';
  for (const m of [-1, 1]) { x.save(); x.scale(m, 1); for (let i = 0; i < 4; i++) { const y = 1.5 - i * 0.85, r = 0.5 - i * 0.05; x.beginPath(); x.moveTo(0, y + 0.5); x.bezierCurveTo(0.2, y + 0.1, r + 0.35, y + 0.15, r + 0.2, y - 0.25); x.bezierCurveTo(r, y - 0.55, 0.2, y - 0.4, 0.3, y - 0.15); x.stroke(); x.beginPath(); x.arc(0.36, y - 0.17, 0.05, 0, TAU); x.fill(); } x.restore(); }
  x.beginPath(); x.moveTo(0, 1.95); x.lineTo(0, -1.6); x.stroke();
});
// ratchet and crown wheels over the barrel: sunburst faces, polished teeth
const winder = (key, n, r, x, y, sr) => {
  const g = new THREE.Group(), z = FACE - 0.2, w = new THREE.Mesh(once(key, () => extrude(gearShape({ n, r, m: 0.2, tooth: 0.55 }), 0.26, 0.05, 12)), M.anglage);
  const face = new THREE.Mesh(once(key + 'f', () => dialTop(0, r - 0.45)), M.winder); face.rotation.y = Math.PI; face.position.z = -0.185;
  g.add(w, face, screw(M, 0, 0, -0.2, back, sr)); g.position.set(x, y, z); L.bridges.add(g); return g;
};
moving.ratchet = winder('ratchet', 42, 4.1, B.x, B.y, 0.95);
winder('crownWheel', 24, 2.35, B.x + 6.17, B.y + 2.1, 0.7);
```

- **Case back.** Three `turned` rings, a slightly domed glass that cannot be picked, 6 screws and an engraved inscription running round the ring:

```js
const backTurn = (key, pts, mat, sm) => L.caseback.add(new THREE.Mesh(once(key, () => turned(pts, sm)), mat));
backTurn('cb1', [[12.86, -2.9], [12.86, -3.3], [12.5, -3.62]], M.case);
backTurn('cb2', [[12.5, -3.62], [11.15, -3.62]], M.caseRound);
backTurn('cb3', [[11.15, -3.62], [10.85, -3.4], [10.85, -2.98], [12.86, -2.9]], M.case);
const backGlass = new THREE.Mesh(once('cbGlass', () => { const v = []; for (let i = 0; i <= 20; i++) { const r = 10.87 * i / 20; v.push([r, -3.62 + 0.14 * (r / 10.87) ** 2]); } return turned(v); }), M.glassBack);
backGlass.userData.noPick = true; backGlass.renderOrder = 5; L.caseback.add(backGlass);
for (let i = 0; i < 6; i++) { const a = i * TAU / 6 + 0.26; L.caseback.add(screw(M, Math.cos(a) * 11.83, Math.sin(a) * 11.83, -3.6, back, 0.42)); }
engrave(25, 25, 0, 0, -3.62, 0, (x) => {
  x.fillStyle = M.gold ? '#5a2c18' : '#2a2c30';
  ['ILVAR GENÈVE', 'Nº 07 / 24', 'SAPHIR', '18 RUBIS', '28 800 A/H', 'FAIT MAIN'].forEach((t, i) => { x.save(); x.rotate(-(i * TAU / 6 + 0.26 + TAU / 12) + Math.PI); x.font = '500 .62px "Hanken Grotesk", sans-serif';
    const cw = [...t].map((ch) => x.measureText(ch).width + 0.2), tot = cw.reduce((a, b) => a + b); let at = -tot / 2; for (let k = 0; k < t.length; k++) { x.save(); x.rotate((at + cw[k] / 2) / 11.83); x.fillText(t[k], 0, -11.83); x.restore(); at += cw[k]; } x.restore(); });
}, L.caseback);
```

- After building, go through every mesh under the root:
  - set `shadowSide = DoubleSide` on its material or materials;
  - cast shadows, unless it is marked `noPick` or `flat` or uses `HIT`;
  - receive shadows and join `pickables`, unless it is marked `noPick`.

### 5.7 Timekeeping and beat (every drawn frame)

```js
const d = new Date();
const s = d.getHours()*3600 + d.getMinutes()*60 + d.getSeconds() + d.getMilliseconds()/1000;
const beat = Math.floor(s * 8), frac = s * 8 - beat;
const eased = 1 - Math.pow(1 - clamp(frac / 0.22), 3);
const sq = reduced ? Math.floor(s) : (beat - 1 + eased) / 8;  // hands time
boost += ((hovered || held ? 1 : 0) - boost) * (1 - Math.exp(-dt * 4));
extra += boost * dt * 11;   // only ever grows; hands never use it
const fourth = -TAU * (sq + extra) / 60;
const ang = { fourth, escape: -16 * fourth, third: -fourth / 7.5, center: fourth / 60, barrel: -fourth / 420 };
// wheel.rotation.z = ang[key] + phase[key]
seconds.rotation.z = -TAU * sq / 60; minute.rotation.z = -TAU * sq / 3600; hour.rotation.z = -TAU * sq / 43200;
const amp = reduced ? 0 : 4.2 + boost * 0.4;
const balAng = Math.sin(Math.PI * 8 * (s + extra)) * amp * 0.5;
bal.rotation.z = balAng; spring.rotation.z = balAng * 0.55;
spring.scale.setScalar(1 + 0.025 * Math.sin(Math.PI * 8 * (s + extra)));
const side = beat % 2 ? 1 : -1;
fp.rotation.z = atan2(balance - pallet) + (reduced ? 0 : mix(-side, side, eased) * 0.13);
```

- `dt = min(0.05, frameDelta)`. The clock text is `HH:MM:SS` (zero-padded) and is written only when it changes.

### 5.8 Modes, scroll progress, explode and close-ups

- One `requestAnimationFrame` loop draws whichever section is on screen. With `vh = innerHeight` and `rs`, `rf`, `rt` the bounding rects of the story, finishing and fitting sections:

```js
const next = rs.bottom > 0 ? 'story' : rt.top < vh * 0.55 ? (rt.bottom > 0 ? 'fitting' : '') : rf.top < vh && rf.bottom > 0 ? 'finishing' : '';
const cut = next !== mode; mode = next;
if (!mode && !cut) return; // nothing of the watch is on screen, so nothing is drawn
```

- On a change of mode (`cut`): set all four macro captions to opacity 0 and `--shade` to 0. If the new mode is empty, stop there. Otherwise show the steel root for finishing, or the current finish for the story and the fitting, and make every layer visible. Outside the story, also clear `hovered` and `held`, hide the tooltip and reset the cursor. Smoothed values jump straight to their targets on a cut.
- The rest of this section is the story; the canvas opacity is 1.
- `total = story.offsetHeight - innerHeight`, `target = clamp(-rs.top / total)`, and `p += (target - p) * (1 - exp(-dt*7))` (`p = target` on a cut).
- `portrait = camera.aspect < 0.85`. `low = !portrait && canvas.clientHeight < 520` (a phone on its side). `eRot = ss(0.07, 0.27, p)`, `b = ss(0.87, 0.96, p)`, `ex = eRot * (1 - b)`.
- Rotation: `root.rotation = mix(mix(front, exploded, eRot), backPose, b)` for each Euler component, with `t = now/1000`:
  - `front = { x: -0.1 + mouse.y*0.05, y: -0.16 + sin(t*0.35)*0.05 + mouse.x*0.09, z: 0 }`.
  - `exploded = portrait ? { x: -0.95, y: 0.2, z: 0.04 } : { x: 0.3, y: -0.74, z: 0.02 }`.
  - `backPose = { x: 0.1 + mouse.y*0.05, y: π + 0.14 + sin(t*0.35)*0.05 + mouse.x*0.09, z: 0 }`.
  - The mouse terms are 0 on coarse pointers. `mouse.x`/`mouse.y` are pointer NDC and keep their last value after the pointer leaves.
- Wide distance: `fit(w, h, fill) = max(h / (2*tanHalf*fill), w / (2*tanHalf*aspect*fill))`, where `tanHalf = tan(13°)`.
  - `squat = max(1, camera.aspect / 0.49)`, which makes the watch smaller on shorter phone screens. `distFront = portrait ? fit(33, 37, 0.7) * squat : fit(31, 37, 0.74)`.
  - `distExp = portrait ? fit(42, 120, 0.9) : fit(104, 66, 0.92) * (low ? 1.3 : 1)`.
  - `dist = mix(mix(distFront, distExp, eRot), distFront, b)`.
- Offset: `viewH = 2*dist*tanHalf`, `viewW = viewH*aspect`.
  - `shiftFront = portrait ? (0, 0.125*viewH) : low ? (0.24*viewW, -0.03*viewH) : (0.17*viewW, 0)`.
  - `shiftExp = portrait ? (0, 0.08*viewH) : ((low ? 0.15 : 0.02)*viewW, 0.02*viewH)`.
  - `root.position = mix(mix(shiftFront, shiftExp, eRot), shiftFront, b)`, with z = 0. In portrait the final y (at `b` = 1) is `0.1*viewH` instead of `shiftFront.y`.
  - In landscape the assembled watch sits right of centre, clear of the intro copy. In portrait it sits above centre.
- **Close-up table.** `c` is the centre of interest in the part's own millimetres, `r` how much around it to show, `tilt` the angle (x, y) it is held at, `flip` turns it over to show its back, `level` dims the light on it:

```js
const CLOSE = {
  crystal: { c: [0, 0, 3], r: 12.5, tilt: [-0.62, 0.5] },
  hands: { c: [0, 2.6, 2], r: 8.2, tilt: [-0.5, 0.42] },
  dial: { c: [1.2, 1.2, 1.4], r: 9.4, tilt: [-0.55, -0.36] },
  case: { c: [2.2, 0, 0], r: 16.5, tilt: [-0.5, -0.62] },
  mainplate: { c: [0, 0, 0.4], r: 12.6, tilt: [-0.6, 0.4], level: 0.6 },
  train: { c: [-0.6, 0.4, -0.6], r: 11, tilt: [-0.55, -0.4], level: 0.82 },
  balance: { c: [7.4, -2.2, -1.2], r: 6, tilt: [-0.45, 0.42], level: 0.82 },
  bridges: { c: [0, -0.4, -2.4], r: 12.4, tilt: [0.42, 0.36], flip: true },
  caseback: { c: [0, 0, -3.5], r: 13, tilt: [0.5, -0.42], flip: true },
};
```

- **Layers.** `W.layers` is the list of layer groups, `tiltE` a scratch Euler, `qInv` and `faceCam` scratch quaternions. The part in focus turns to the camera, the ones already covered slide away towards and past it, and the rest wait behind. `SEG = { start: 0.3, end: 0.86 }`:

```js
/* layers: the part in focus turns to the camera, the ones already covered slide away, the rest wait behind it */
const inSteps = p >= SEG.start && p < SEG.end;
const step = clamp((p - SEG.start) / (SEG.end - SEG.start), 0, 0.9999) * parts.length;
const idx = inSteps ? Math.floor(step) : -1, local = step - Math.floor(step);
const activeKey = idx >= 0 ? parts[idx].key : null;
root.updateMatrixWorld();
qInv.copy(root.quaternion).invert();
for (const g of W.layers) {
  const u = g.userData, me = parts.findIndex((x) => x.key === u.key), shot = CLOSE[u.key];
  const ease = (r) => (cut ? 1 : 1 - Math.exp(-dt * r));
  u.lift += ((me === idx ? 1 : 0) - u.lift) * ease(3.6);
  u.gap = (u.gap || 0) + ((idx < 0 || me === idx ? 0 : me < idx ? 95 : low ? -520 : portrait ? -150 : -105) - (u.gap || 0)) * ease(me < idx ? 2.6 : 3.6);
  u.sway = (u.sway || 0) + ((me === idx ? local - 0.5 : 0) - (u.sway || 0)) * ease(5);
  const f = u.lift * ex;
  g.position.set(0, 0, (u.offset + 8.5 + u.gap) * ex);
  tiltE.set(shot.tilt[0] + (coarse ? 0 : -mouse.y * 0.06), shot.tilt[1] * (1 - 1.5 * u.sway) + (shot.flip ? Math.PI : 0) + (coarse ? 0 : mouse.x * 0.08), 0);
  faceCam.setFromEuler(tiltE).premultiply(qInv);
  g.quaternion.identity().slerp(faceCam, f);
}
```

- **Camera.** Wide on the whole watch, then close on each part, creeping nearer as you scroll. `cr` starts at 14, `closeW` at 0 and `closeLevel` at 1; `eye`, `eye2`, `cf`, `cNow` and `lightAt` are scratch vectors:

```js
/* camera: wide on the whole watch, then in close on each part in turn, creeping nearer as you scroll */
closeW += ((inSteps ? 1 : 0) - closeW) * (cut ? 1 : 1 - Math.exp(-dt * 2.8));
const cw = closeW * ex;
if (activeKey) {
  const shot = CLOSE[activeKey], g = W.layers.find((x) => x.userData.key === activeKey);
  g.updateMatrixWorld(); cNow.set(...shot.c); g.localToWorld(cNow);
  const k = cut || closeW < 0.02 ? 1 : 1 - Math.exp(-dt * 4.2);
  closeLevel += ((shot.level || 1) - closeLevel) * k;
  cf.lerp(cNow, k); cr += (shot.r * (1.08 - 0.16 * local) - cr) * k;
}
const cd = (portrait ? Math.max(cr / (tanHalf() * camera.aspect * 0.86), cr / (tanHalf() * 0.6)) : cr / (tanHalf() * (low ? 0.86 : 0.74)));
const cH = 2 * cd * tanHalf();
eye.set(0, 0, dist);
eye2.set(cf.x - (portrait ? 0 : cH * camera.aspect * (low ? 0.14 : 0.05)), cf.y - (portrait ? cH * 0.12 : low ? 0 : cH * 0.03), cf.z + cd);
eye.lerp(eye2, cw);
camera.position.copy(eye); camera.quaternion.identity();
setDof(eye.z - mix(root.position.z, cf.z, cw), mix(60, cr * 1.15, cw), activeKey === 'crystal' ? 0 : 0.007 * ss(0.5, 1, cw));
lightAt.copy(root.position).lerp(cf, cw);
setLights(lightAt, mix(mix(22, 62, ex), cr * 1.35, ss(0.6, 1, cw)), false, (coarse ? Math.sin(t * 0.3) * 0.12 : mouse.x * 0.22) + cw * (local - 0.5) * 0.9, mix(1, closeLevel, cw));
```

- Straps: each strap group (child 1 of each strap subgroup) gets `position.y = ex*70`, which is local, so the top strap slides up and the bottom one down. It has `visible = ex*70 < 60`. The straps return when `ex` falls back to 0 for the back view.
- `glass.specularIntensity` is 1 while the crystal is the active part and 0.4 otherwise.
- The plate's `normalScale` is 0.5, except while the main plate is active: then 1.3, or 2.2 when `innerHeight * dpr < 1100` or in portrait, because the graining is too fine to show at its true depth when seen whole.

### 5.9 Finishing close-ups (the live watch, full screen)

- Always the steel model, except that using the finish switch while the section is on screen swaps the model at once. Eye and target points are in the watch's own millimetres; each shot drifts from `a` to `b` as you scroll through it. `bare` removes the dial and hands to show the plate:

```js
const MACRO = [
  { level: 0.6, flip: true, a: [[-1.5, -9.5, -13.5], [-5.6, -0.6, -2.5]], b: [[-9.5, -6.5, -13], [-5.2, 0.6, -2.5]] },
  { level: 0.62, flip: true, a: [[1.6, -14.4, -9.2], [0.4, -7.5, -2.5]], b: [[-4.6, -13.6, -8.8], [-1.4, -7.7, -2.5]] },
  { level: 0.52, bare: true, a: [[7, -11, 9.5], [2.6, -3.2, 0.9]], b: [[0.5, -12, 8.6], [1.6, -3.4, 0.9]] },
  { level: 0.75, a: [[10, -9.5, 8.4], [3.6, -1.6, 1.4]], b: [[4.5, -12, 9], [2.2, -2.4, 1.4]] },
];
```

- The points are converted to `Vector3` once. Per frame (`rf` is the section's rect, `slideStraps(0)` puts the straps in place, `W.L` holds the layer groups, `UP` is `(0, 1, 0)`, `macroCaps` are the four articles, `qf` is the smoothed position from 0 to 4):

```js
function drawFinishing(rf, vh, dt, cut, t, portrait, low) {
  const target = clamp(-rf.top / (rf.height - vh)) * 4;
  qf = cut ? target : qf + (target - qf) * (1 - Math.exp(-dt * 6));
  const i = Math.min(3, Math.floor(qf)), dip = (at) => 1 - ss(0.16, 0.03, Math.abs(qf - at)) * 1;
  const shot = (n, e, l) => { const m = MACRO[n], u = clamp(qf - n, -0.2, 1.2); e.lerpVectors(m.a[0], m.b[0], u); l.lerpVectors(m.a[1], m.b[1], u); };
  root.position.set(0, 0, 0); root.rotation.set(0, 0, 0);
  for (const g of W.layers) { g.position.set(0, 0, 0); g.quaternion.identity(); }
  slideStraps(0);
  const bare = !!MACRO[i].bare; for (const k of ['dial', 'hour', 'minute', 'seconds', 'crystal']) W.L[k].visible = !bare; W.L.crystal.visible = false; W.L.caseback.visible = false;
  shot(i, eye, look3);
  if (qf > 0.72 && qf < 1.28) { const e = ss(0.72, 1.28, qf); shot(0, eye, look3); shot(1, eye2, look2); eye.lerp(eye2, e); look3.lerp(look2, e); } // one move, no cut
  const d = eye.distanceTo(look3) * (portrait ? 1.35 : 1); eye.sub(look3).setLength(d).add(look3);
  camera.position.copy(eye); camera.up.copy(UP); camera.lookAt(look3);
  // put the subject to the right of the words (or above them, on a phone)
  const hh = d * tanHalf(); camera.translateX(portrait ? 0 : -hh * camera.aspect * 0.2); camera.translateY(portrait ? -hh * 0.3 : 0);
  setDof(d, 1.1, 0.02);
  setLights(look3, 11, MACRO[i].flip, (qf - i - 0.5) * 1.3 + (coarse ? 0 : mouse.x * 0.3), MACRO[i].level);
  canvas.style.opacity = String(Math.min(dip(2), dip(3), 1 - ss(vh * 0.95, vh * 0.62, rf.bottom)));
  finishing.style.setProperty('--shade', canvas.style.opacity);
  const cap = rf.top > vh * 0.3 ? -1 : i, fade = Math.min(ss(0, 0.12, qf - i + (i === 0 ? 1 : 0)), 1 - ss(0.86, 0.98, qf - i));
  macroCaps.forEach((el, k) => { const on = k === cap; el.style.opacity = on ? String(fade) : '0'; el.style.transform = on ? `translateY(${(0.5 - clamp(qf - i)) * 26}px)` : ''; });
}
```

- The result: shot 1 travels into shot 2 in one unbroken move, shots 3 and 4 start from a dip to black, and the subject sits to the right of the words (above them in portrait). The crystal and case back are always hidden here.

### 5.10 The watch beside the form

- In the fitting section the assembled watch waits to the right of the form and wears the chosen finish and strap. It follows the pointer. In portrait it sits above the choices and scrolls up out of the way with them:

```js
function drawFitting(rt, vh, dt, cut, t, portrait, low) {
  const target = portrait ? clamp(-rt.top / vh) : 0;
  root.rotation.set(-0.3 + (coarse ? 0 : mouse.y * 0.08), -0.5 + Math.sin(t * 0.3) * 0.08 + (coarse ? 0 : mouse.x * 0.2), 0.06);
  for (const g of W.layers) { g.position.set(0, 0, 0); g.quaternion.identity(); }
  slideStraps(0); closeW = 0; W.M.glass.specularIntensity = 0.12; W.M.plate.normalScale.setScalar(0.5);
  const dist = portrait ? fit(33, 60, 0.94) * Math.max(1, camera.aspect / 0.49) : fit(34, 46, low ? 0.95 : 0.76), vH = 2 * dist * tanHalf();
  root.position.set(portrait ? 0 : vH * camera.aspect * 0.235, portrait ? vH * (0.045 + target) : 0, 0);
  camera.position.set(0, 0, dist); camera.up.copy(UP); camera.quaternion.identity();
  setDof(dist, 40, 0);
  setLights(root.position, 24, false, coarse ? Math.sin(t * 0.3) * 0.15 : mouse.x * 0.35);
  canvas.style.opacity = String(ss(vh * 0.5, vh * 0.12, rt.top));
}
```

## 6. Interactions

### 6.1 Wheel hover and touch

- The canvas has no pointer events, so listen on `window`. A target counts as "on stage" when it is not inside `a, button, input, label, .bench, footer`.
  - `pointermove` updates the NDC (from `canvas.clientWidth`/`clientHeight`), `mouse.cx`/`cy` and `mouse.x`/`y`, and sets `inside` to whether the target is on stage. If not, the NDC becomes (9, 9).
  - `pointerleave` on the document element sets `inside = false`, NDC to (9, 9) and `held = null`.
  - `pointerdown` from a non-mouse pointer that is on stage sets the NDC and `held = pick()`.
  - `pointerup` and `pointercancel` clear `held`.
- `pick()` returns null if the NDC x is above 2. Otherwise it raycasts against `pickables` (non-recursive). It takes the first hit only, walks up the parents to the first object with `userData.wheel` (stopping at the root), and returns that key or null. Solid parts such as the case or plate therefore block the wheels behind them. The invisible `HIT` discs count as hits.
- In the story, `canPick = (ex > 0.6 && (activeKey === 'train' || activeKey === 'balance')) || b > 0.6`. `hovered = canPick && mouse.inside && !coarse ? pick() : null`. If `!canPick`, then `held = null`.
- While `hovered || held`, `boost` eases towards 1 and the train runs at up to 12× speed (11 extra seconds per second). The balance amplitude (`amp * 0.5`) rises from 2.1 rad to 2.3 rad. The hands keep real time.
- Glow:
  - `setGlow(group, on)` sets `emissive` to `0x3a2408` (on) or `0x000000` (off) on every mesh in the group whose material has `emissive`, `metalness === 1` and a `normalMap`. This hits the wheel and balance materials, not the steel pinions or screws.
  - Apply it to every wheel group, where only the hovered key is on, and to the balance group.
- Tooltip: the innerHTML is `<strong>{title}</strong>{text}` from the wheel info, rebuilt only when the key changes.
  - Position: `transform: translate(min(innerWidth - 260, cx + 18)px, max(12, cy - 70)px)` with `left: 0; top: 0`. Opacity 1.
  - The cursor on `document.body` is `grab`. Otherwise opacity is 0 and the cursor is reset.

### 6.2 Parts index

- Clicking item i scrolls to `storyTop + (0.3 + (i + 0.5)*0.56/9) * (story.offsetHeight - innerHeight)`, using `lenis.scrollTo(y, { duration: 1.4 })` or a native smooth scroll if Lenis is off.
- The list is shown (`.on`) when `ex > 0.8 && inSteps`. The button whose index equals `idx` gets `.on`.

### 6.3 Captions

- `capOn = inSteps ? ss(0.3, 0.8, closeW) : (b > 0.5 ? ss(0.93, 0.97, p) : 0)`, written to `caption.style.opacity` every frame, so the first caption waits for the camera to come in.
- `showIdx = inSteps ? idx : (b > 0.5 ? 99 : -1)`. 99 means the back caption.
- When `showIdx` changes, update the caption:
  - title and text;
  - `#cap-i` = `idx+1` padded to 2 digits, or "10" for the back caption;
  - `#cap-of` = "10";
  - `--prog` on `#cap-bar` = `(idx+1)/10`, or 1 for the back caption;
  - the try line;
  - then run `caption.animate([{opacity:0, transform:'translateY(10px)'}, {opacity:1, transform:'none'}], {duration:450, easing:'ease-out'})`.
- The intro fades with opacity `1 - ss(0.025, 0.08, p)` and `translateY(-ss(...)*24px)`. The scroll cue gets `visibility: hidden` once `p > 0.03`.

### 6.4 Finish switch

- `setLook(next)` returns early if `next === look` and a watch exists. Otherwise it:
  - updates `aria-pressed` and moves the pill;
  - checks the matching form radio (`#ff-steel` or `#ff-gold`);
  - writes `?look=` with `history.replaceState`, which also happens on first load;
  - shows the target root and hides the other, building it first if it does not exist yet;
  - rebuilds the `parts` copy for the new finish and resets the caption cache so it re-renders.
- `?look=gold` selects rose gold at load. Anything else gives steel.
- The form's finish radios call `setLook` on change, and the strap radios call `setStrap` (5.4), so the watch beside the form changes as you choose.

### 6.5 Form

- On submit: `preventDefault`. If the trimmed name is empty, focus the name field. If the email is empty or fails `checkValidity()`, focus the email field.
- Otherwise fill `#done-text` with: `` `${when} at ${time}, for a ${finish.toLowerCase()} Nº 3 on ${strap === 'Ink' ? 'an' : 'a'} ${strap.toLowerCase()} strap. ${name}, we'll hold one of the seven places for you.` ``
  - `when = new Date(day + 'T12:00').toLocaleDateString(undefined, { weekday: 'long', day: 'numeric', month: 'long' })`, where `day` and `time` are split from the slot value.
- Then add `form.done`. "Book another" removes it. Nothing is sent anywhere.

## 7. Motion

### 7.1 Loader and intro

- `setLoad(v)` tweens `{v}` to the target over 0.8s with `power2.out`. On each update:
  - `k = round(v*0.6)`;
  - `#loader-fill` gets `strokeDasharray = k ? Array(k).fill('0.6 5.683').join(' ') + ' 0 377' : '0 377'`, so the ticks fill clockwise from 12;
  - `#loader-n` shows `round(v)` padded to 2 digits.
- The progress sequence:
  1. 25 when the module runs.
  2. `start()`: resize, then wait for `document.fonts.load('600 64px "Cormorant Garamond"')` and `('500 32px "Hanken Grotesk"')`, racing a 2500 ms timeout.
  3. Build the textures, `setLook(look)` (which builds the first finish) and `renderPartsList()`, then go to 55.
  4. Await the HDRI, racing 6000 ms.
  5. Resize and call `setLights(root.position, 22, false, 0)`. Turn `frustumCulled` off on everything, render each finish once (`setLook(other)`, `composer.render()`, `setLook(first)`, `composer.render()`), then turn it back on. Go to 75.
  6. Render once with the depth-of-field pass enabled, then restore it. Go to 100.
  7. Start the render loop, then call `introIn()` 600 ms later.
- Initial GSAP sets: `.intro .mask > span` at `yPercent 140`, `.fade-in` at `opacity 0, y 14`, `#nav` at `opacity 0`.
- `introIn` timeline:
  1. `.loader-in` → opacity 0, scale 0.96, 0.6s `power2.in`.
  2. `#loader` → opacity 0, 0.9s `power2.inOut`, at `-=0.2`.
  3. A callback at `-=0.6`: remove `body.loading` and `lenis.start()`.
  4. `.intro .mask > span` → `yPercent 0`, 1.4s, stagger 0.09, `expo.out`, at `-=0.5`.
  5. `.fade-in` → opacity 1, y 0, 1.1s, stagger 0.1, `expo.out`, at `-=1.0`.
  6. `#nav` → opacity 1, 1s, at `-=1.1`.
  7. Set `#loader` to `display: none`. Also call `placePill()`.

### 7.2 Lenis

- Only when reduced motion is off: `new Lenis({ lerp: 0.085, wheelMultiplier: 0.9 })`, `lenis.on('scroll', ScrollTrigger.update)`, `gsap.ticker.add(t => lenis.raf(t*1000))`, `gsap.ticker.lagSmoothing(0)`, `lenis.stop()` until the intro.
- Every `a[href^="#"]` scrolls with `lenis.scrollTo(target, { duration: 1.8 })`; `#top` scrolls to 0. Without Lenis, use `scrollIntoView` or `scrollTo(0, 0)`.

### 7.3 ScrollTriggers

- Nav: `{ start: 0, end: 'max' }`. `onUpdate` toggles three classes:
  - `.hide` when the scroll is moving down (`y > lastY`) and `y > story.offsetHeight - innerHeight + 200`. The nav therefore never hides during the story, hides on scroll-down after it, and returns on scroll-up.
  - `.on-paper` while the bench's top is above 50px and its bottom is below 50px.
  - `.on-form` once the fitting section's top is above 50px.
- Bench words: `gsap.to('.w', { opacity: 1, stagger: 0.05, ease: 'none' })` with trigger `#statement`, start `top 80%`, end `bottom 45%`, `scrub: true`.
- Bench log, trigger `.log` at `top 78%`:
  - bars: `gsap.from('.log i', { scaleX: 0, duration: 1.4, stagger: 0.22, ease: 'expo.inOut' })`;
  - text: `gsap.from('.log li > div', { opacity: 0, y: 14, duration: 0.9, stagger: 0.22, delay: 0.35, ease: 'expo.out' })`.
- Fitting heading: `gsap.from('.fitting h2 .mask > span', { yPercent: 140, duration: 1.3, ease: 'expo.out' })`, with trigger the `h2` at `top 85%`.
- Footer wordmark: `gsap.from('#giant span', { yPercent: 105, duration: 1.5, stagger: 0.07, ease: 'expo.out' })`, with trigger `footer` at `top 85%`.
- Form: `gsap.from('.step, .submit', { y: 22, opacity: 0, duration: 1, stagger: 0.07, ease: 'expo.out' })`, with trigger `#form` at `top 70%`.
- The story, finishing and fitting scenes use no ScrollTrigger; the render loop reads the section rects directly (5.8). Nothing is pinned by JS: the stage and the macros are CSS sticky.

### 7.4 Hover and CSS transitions

- The durations and eases are given with each component in section 4. Nothing scales on hover.

## 8. Responsive behaviour

- **≤960px:**
  - Hide the nav text links; keep the finish toggle and the Book button. `.nav-links` gap becomes 10px.
  - Hide the parts index.
  - The bench statement and side text span all 12 columns, and the side text gets a 30px top margin.
- **Tall, narrow screens**, `(max-aspect-ratio: 85/100)`: pick beside the watch first, then book underneath.
  - Bench log: a plain block with no week lines, border or padding. Each `li` is a block with a 30px bottom margin. The bar is a block with `margin-left: calc(var(--a) / 42 * 100%)` and `width: calc((var(--b) - var(--a)) / 42 * 100%)`. All text is left-aligned, with no padding or max-width.
  - The macro shade runs upwards: `linear-gradient(0deg, rgba(11,10,9,.92), rgba(11,10,9,.6) 34%, transparent 56%)`.
  - `.fitting` has no padding and the form is full width.
  - `.pick` is one screen high (`100vh` then `100svh`), column flex with space-between, padding `84px var(--gutter) 22px`: the heading at the top, the watch in the middle, the choices at the bottom.
  - `.choices` runs edge to edge (side margins `calc(-1 * var(--gutter))`, bottom margin -22px), padding `40px var(--gutter) 22px`, background `linear-gradient(0deg, var(--bg) 60%, transparent)`. Steps inside `.pick` have a 16px bottom padding.
  - `.book-it` is relative with background `--bg` and padding `20px var(--gutter) 70px`.
- **≤560px:**
  - Nav padding 16px. Wordmark 17px with .32em spacing. Book button padding 8px 14px at 12.5px.
  - Finish buttons: padding 5px 9px, 11.5px, gap 6px, swatches hidden.
  - Intro: bottom 26px; the label margin is 14px; h1 is 42px with an 18px bottom margin; row gap 18px; p is 13.5px; clock is 26px.
  - The scroll cue is hidden.
  - Caption: bottom 24px; `.cap-n` margin 10px; h2 is 32px with an 8px margin; p is 14px.
  - Macro captions: bottom 30px; h2 is 42px with a 14px margin; p is 15px.
  - Chip labels: padding 10px 13px, 13.5px. Slots use 2 columns. Name and Email stack with an 18px gap.
- **≤400px:**
  - Nav gap 10px, padding 14px 12px. Wordmark 15px with .22em spacing. `.nav-links` gap 6px. Book button padding 8px 11px, finish buttons 7px 8px, neither wraps.
- **A phone on its side**, `(max-height: 520px) and (orientation: landscape)`: words on the left, watch on the right.
  - Nav vertical padding 12px.
  - Intro: bottom 20px, width 50vw; label margin 10px; h1 `clamp(30px, 11.5vh, 48px)` with a 12px margin; row gap 20px; p 13px, line-height 1.45; clock 24px. The scroll cue and the parts list are hidden.
  - Caption: bottom 22px, width 33vw; `.cap-n` margin 10px and a 70px track; h2 28px with an 8px margin; p 13px, line-height 1.45; the try line is 13px with an 8px top margin.
  - Macro captions: bottom 20px, width 42vw; h2 34px with a 10px margin; p 13px, line-height 1.45.
- **Very short**, `(max-height: 340px) and (orientation: landscape)` (the browser's own bars on a sideways phone): the intro label is hidden, so it does not run into the logo.
- **Touch**, `(hover: none)`: finish buttons are at least 34px high. The tooltip has no backdrop blur and a background of `rgba(14, 13, 12, .94)`.
- **3D:** `portrait` is `camera.aspect < 0.85`, the same limit as the tall layout. It changes the exploded pose, the fit boxes and the screen offsets, frames the close-ups and macros above the words instead of beside them, and puts the fitting watch above the choices. `low` (landscape, canvas under 520px high) moves the watch further right, clear of the text, and places the exploded view 1.3 times further away.
- **Coarse pointers:** no mouse tilt and no hover picking; touch-and-hold picks instead, and the try line changes. The key light swings slowly by itself in the story and the fitting. The shadow map is 1024². Depth of field and bloom are off and MSAA is 2×, so the phone spends its time on resolution instead.

## 9. Performance

- Both finishes are built once into separate roots and kept, and shared geometry is cached. Switching only toggles `visible`, so no shaders recompile.
- Both finishes and the depth-of-field pass are rendered once behind the loader (7.1) to compile their programs. This is a plain `composer.render()`, not `renderer.compile()`, and it runs before `frame()` has positioned the camera, so the camera is still at its default origin; that is why frustum culling is switched off for it.
- One renderer and one canvas serve every section. Shared textures (Geneva, perlage) are generated once. Per-part sunburst and brushed textures are clones.
- **Quality governor.** Six levels: pixel ratios .75, 1 and 1.25 with lighter effects, and 1.5, 1.75 and 2 with full effects. Keep those not above `dprMax` (.75 and 1 always). Start at the highest level that is not above the starting ratio (5.1). Lighter effects mean the bloom and depth-of-field passes are off and the composer's two render targets use 2 samples instead of 4 (dispose them so they are rebuilt). On coarse pointers every level uses the lighter effects: on a mid-range phone the blur costs about 14 ms a frame and the bloom about 5. Elsewhere the page starts with full effects, and a level's effects apply from the first change of level. Each change sets the pixel ratio and calls `resize()`.
  - Measure the real time between frames. Skip the first 30 frames, any frame over 150 ms, and 12 frames after each change of level. Judge the average of every 40 frames.
  - Over 20.5 ms: go down one level, and rule out the level that was too slow and any above it, apart from the one second chance below.
  - Under 12.5 ms (screens faster than 60 Hz): go up one level, unless that level has already been too slow.
  - Second chance: stutter while the page loads can cost a level the device could really hold, and on a 60 Hz screen the average never gets under 12.5 ms. So after four averages in a row under 17.6 ms, go up one level, never above the starting one. Each level gets this once; if it is too slow again, it stays ruled out.
  - Phones locked to 30 fps to save battery: if two steps down in a row each fail to make frames more than 7% shorter, and the average is between 30 and 36 ms, go back to the starting level and stop adjusting.
  - `?q=N` in the address holds level N (0 is the lowest; higher numbers are capped at the top level) and turns the governor off.
- Pausing: when no watch section is on screen (over the bench once the story has scrolled away, or once the fitting section has), `frame()` keeps its `requestAnimationFrame` chain but returns before doing any work, so nothing is rendered or measured.
- `?fps`: append a fixed div styled `left:10px; bottom:10px; z-index:99; font:12px ui-monospace,monospace; color:#9f9; background:#000b; padding:6px 8px; border-radius:6px`. Each drawn frame it updates `ftAvg += (dt*1000 - ftAvg) * 0.05` (starting at 16) and shows `` `${(1000/ftAvg).toFixed(0)} fps  ${ftAvg.toFixed(1)} ms  dpr ${dpr}` `` (two spaces between groups).
- `?debug` exposes `{ scene, camera, renderer, gov, setLook, setStrap, W }` as `window.ilvar`.
- Long tasks: a `PerformanceObserver` for `longtask` (buffered, wrapped in try/catch) pushes `[startTime, duration]` pairs (rounded) to `window.__long`.
- The loop is one `requestAnimationFrame` chain; each drawn frame pins the backdrop, feeds the governor and ends with `composer.render()`.

## 10. Accessibility and honesty

- Labels:
  - The canvas has `role="img"` and `aria-label="An Ilvar Nº 3 watch, showing your local time"`.
  - The loader, the giant wordmark and the dots have `aria-hidden="true"`.
  - The caption and the done message have `aria-live="polite"`.
  - The finish toggle is `role="group"` with `aria-label="Finish"`, and its buttons use `aria-pressed`.
  - The finishing section has `aria-label="Finished by hand"`, and the work log is an ordered list with `aria-label="One watch, day by day"`.
  - The radio groups are `fieldset`s with a `legend`. All form radios have real labels, and the inputs have `autocomplete`.
- `:focus-visible` outlines in `--accent`, on the chips too.
- `prefers-reduced-motion: reduce`:
  - Lenis is not created; native scroll is used.
  - The seconds hand and train tick once per second (`floor(s)`).
  - The balance amplitude is 0 and the pallet fork does not swing.
  - The CSS scroll-cue animation is off.
  - GSAP reveals still run, and so do the watch's slow sway and the scroll-driven camera.
- Honesty:
  - The footer disclaimer (4.7) and the form's "This is a demo, so nothing was sent." stay in place.
  - The meta description says "A sample business by Emp0."
  - No data leaves the page.

## 11. Acceptance checklist

1. The loader shows a 60-tick ring around "ILVAR" that fills clockwise from 12 in steps (25 → 55 → 75 → 100), with a two-digit counter below. It then fades and the intro lines rise out of their masks.
2. On a landscape screen the assembled steel watch sits right of centre, turned slightly to one side, on a salmon sunburst dial with a doubled 12 index and faceted hands that cast soft shadows. The stitched leather straps leave the lugs at 12 and 6 and curve back, away from the viewer. The intro copy is bottom-left, and the live `HH:MM:SS` clock matches the system time.
3. The seconds hand makes 8 short eased steps per second. The hour and minute hands show the correct local time.
4. Scrolling from about 7% to 27% of the story turns the watch and spreads its 11 groups along its axis. The straps slide off and disappear.
5. From 30% to 86%, the camera goes in close on the 9 parts in order. Each turns to face the camera and sways slightly as you scroll, the parts already covered are out of the way, and the background is softly out of focus. The caption shows "01 … 09" of "10", with a bar that grows in tenths.
6. The right-hand parts index appears once the watch is fully exploded, highlights the active part, and scrolls smoothly to a part on click.
7. In the Gear train and Balance steps, hovering any wheel shows its tooltip, gives it a warm glow, and makes the whole train run visibly faster while the hands keep real time. On touch, touch-and-hold does the same.
8. Adjacent wheels and pinions visibly mesh without overlapping teeth as they turn.
9. Between 87% and 96% the watch reassembles and turns over (about y + π). The back shows striped bridges with polished bevels, blued screws, rubies, the ratchet and crown wheels, the engraved name and the beating balance through glass, with an inscription round the case-back ring, and the "10 · Turn it over" caption appears.
10. The Steel / Rose gold toggle (and the form's finish chips) swaps instantly to a pink-gold case with an open chapter-ring dial, a 5-window main plate, a darker grey movement and a rose-gold seconds hand. `?look=` is updated, and `?look=gold` loads gold first.
11. In "The bench", the statement's words brighten from 12% opacity with scroll. Below it, four bars grow across a six-week chart: Cutting, Finishing, Assembly and Regulating. The nav turns to dark ink on paper.
12. The finishing section fills the screen with the live watch in four close-ups: stripes, bevels and blued screws, perlage with the dial off, and the sunburst dial. The first two are one continuous move, the others start from a dip to black, and one caption shows at a time.
13. The fitting section shows the live watch beside the form. The finish and strap chips change it on the spot. There are finish chips with CHF prices, three strap chips, six Thu–Sat appointment slots that skip public holidays, Name/Email fields and 24 dots (17 filled). A valid submit shows "We'll see you at the bench." with a personalised sentence and the demo notice.
14. The footer wordmark "I L V A R" spans the full width and rises in letter by letter. The disclaimer and the Poly Haven credit are visible.
15. `?fps` shows the overlay. On a slow device the dpr steps down to no lower than .75 and does not bounce back; on a fast screen it can climb to `min(devicePixelRatio, 2)`. `?q=0` holds the lowest level.
16. On a phone held sideways, the intro and captions sit on the left and the watch on the right, without overlapping. On an upright phone, the fitting section shows the heading, the watch and the choices on one screen, with the booking fields below.
