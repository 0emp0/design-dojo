# Ilvar Nº 3: recreation prompt

A one-page site for Ilvar Nº 3, a hand-wound watch from a fictional two-person workshop in Geneva. A live three.js watch shows the visitor's local time and comes apart layer by layer as you scroll. Live page: https://emp0-landing.vercel.app/services/web-design/ilvar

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

- Module imports: `three`, and from `three/addons/`: `environments/RoomEnvironment.js`, `loaders/RGBELoader.js`, `postprocessing/EffectComposer.js`, `RenderPass.js`, `UnrealBloomPass.js`, `OutputPass.js`, `BokehPass.js`.
- External assets (all fetched at runtime):
  - HDRI: `https://dl.polyhaven.org/file/ph-assets/HDRIs/hdr/1k/studio_small_09_1k.hdr`. Poly Haven, CC0. The name `studio_small_09` can be replaced with `?hdri=<name>`.
  - Strap textures: `https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/brown_leather/brown_leather_albedo_1k.jpg`, `..._nor_gl_1k.jpg` and `..._rough_1k.jpg` (same base path). Poly Haven, CC0.
  - Fonts: Google Fonts. The source does not state a licence; both families are generally distributed under the SIL Open Font License.
  - Libraries: three.js r170, Lenis 1.1.13, GSAP and ScrollTrigger 3.12.5. The source does not state these licences either; three.js and Lenis are generally MIT, and GSAP 3.12.5 is under GSAP's standard licence.
  - The footer credits only Poly Haven. There are no images other than the four macro renders, which are generated in the browser.

## 2. Concept

Ilvar is a fictional workshop of two people, Élise and Jonas, who make 24 hand-wound watches a year in Geneva. The page is built around one procedurally modelled watch, the Nº 3. It is rendered live in three.js and set to the visitor's local time, and the seconds hand steps 8 times a second like a real 4 Hz movement. The signature interaction is a 900vh scroll story. The watch turns and comes apart along its axis into 11 layer groups. Each of 9 parts in turn slides forward towards the camera, with a numbered caption and a parts index. In the gear-train and balance steps, hovering a wheel (or touching and holding on touch screens) runs the train 12× faster and shows a tooltip. At the end the watch reassembles and turns over to show the movement through the sapphire back. A Steel / Rose gold switch swaps between two complete pre-built models.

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

- Additional colours used directly: the paper-section accent `#a4583b` (italic words on paper sections and the chip focus outline); the macro image placeholder `#141210`; the submit hover `#000`.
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
- `.mask` is a line-reveal wrapper: `display:block; overflow:hidden; padding-bottom:.08em; margin-bottom:-.08em`. Its child `span` is `inline-block` with `will-change: transform`.
- `.label`: 11.5px, letter-spacing .22em, uppercase, colour `var(--faint)`. Section labels add a `::before` rule 30px × 1px in `currentColor` with a 14px flex gap.

### Key sizes (clamp)

- Intro h1: `clamp(46px, 5.6vw, 92px)`, line-height .96, letter-spacing -0.015em.
- Caption h2: `clamp(36px, 3.6vw, 56px)`, line-height 1.
- Bench statement: `clamp(36px, 4.4vw, 72px)`, line-height 1.02, letter-spacing -0.012em, max-width 24ch.
- Bench numbers: `clamp(54px, 5.6vw, 96px)`, line-height .9, letter-spacing -0.02em, tabular numerals.
- Finishing h2: `clamp(54px, 6vw, 104px)`, line-height .9, letter-spacing -0.015em.
- Fitting h2: `clamp(56px, 7.4vw, 128px)`, line-height .9, letter-spacing -0.015em.
- Done message h3: `clamp(44px, 4.6vw, 72px)`, line-height .95.
- Footer giant wordmark: `20.5vw`, line-height .8, letter-spacing .08em.
- All display serif text is weight 400, and `em` inside it is italic.

### Easing

- CSS: `--ease: cubic-bezier(.16, 1, .3, 1)` for the nav hide, the finish pill, the parts-list shift, the caption progress bar, the macro image zoom and the scroll-cue animation.
- GSAP: `expo.out` for every reveal and counter, `power2.out` for the loader fill, and `power2.in` / `power2.inOut` for the loader exit.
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

### 4.2 Nav `header.nav#nav`

- Fixed to the top, z-index 20, flex with space-between, gap 24px, padding `24px var(--gutter)`. It transitions `transform .7s var(--ease)`, and `.hide` sets `translateY(-120%)`.
- Left: `a.wordmark` "ILVAR" (href `#top`), serif 500, 21px, letter-spacing 0.42em.
- Right: `nav.nav-links`, flex with gap 30px, 13.5px, `--mute`. Text links turn `--ink` on hover (.3s). Items in order:
  1. "The bench" (`#bench`)
  2. "Finishing" (`#finishing`)
  3. The finish toggle `div.finish` (`role="group"`, `aria-label="Finish"`).
     - Pill-shaped: 1px `--line` border, radius 999px, padding 3px. It contains a sliding `span.pill#finish-pill` (absolute, top/bottom 3px, `rgba(239,233,225,0.1)`, transition left/width .6s `--ease`) and two buttons.
     - Buttons: `data-look="steel"` with `aria-pressed="true"` and text "Steel"; `data-look="gold"` with text "Rose gold".
     - Each button has padding 6px 14px, 12.5px text, `--mute` colour (`--ink` when pressed, .4s), gap 8px, and a leading 9px `<i>` swatch circle. Steel swatch: `linear-gradient(135deg, #f4f5f6, #8e9297)`. Rose gold swatch: `linear-gradient(135deg, #ffd9c4, #b77556)`.
     - The pill's `left`/`width` are set in JS from the pressed button's `offsetLeft`/`offsetWidth` on load, on switch and on resize.
  4. `a.book` "Book a fitting" (`#fitting`): padding 10px 20px, 1px `rgba(239,233,225,0.38)` border, radius 999px, colour `--ink`. On hover the background becomes `--ink` and the text `--bg` (.3s).

### 4.3 Story `section#story` (height 900vh)

- `.stage`: sticky at top 0, height `100vh` then `100svh`, overflow hidden, background `--bg`, `user-select: none`, `-webkit-touch-callout: none`.
- `canvas#gl` fills the stage, with `touch-action: pan-y` and `aria-label="An Ilvar Nº 3 watch, showing your local time"`.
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
  - `p.side` spans columns 10/13, aligned to the end, 15px, `rgba(27,24,21,.62)`: "Ilvar started in 2016 in a single room above a bookbinder on Rue de la Pélisserie. It is still that room."
- `.numbers`: a 4-column grid with gap 24px and top margin `clamp(70px, 11vh, 120px)`. Each cell has a 1px `--pline` top border and 20px top padding, then a serif `b[data-count]` starting at "0", then a span (14px, `rgba(27,24,21,.6)`, max-width 15rem, 12px top margin):
  - 24: "watches a year, every one numbered on the movement."
  - 140: "hours of hand finishing in each movement."
  - 52: "hours of power from a full wind."
  - 18: "rubies, each set by hand in a gold chaton."

### 4.5 Finishing `section.finishing#finishing`

- Background `--bg`, padding `clamp(90px, 13vh, 150px) 0 clamp(70px, 10vh, 120px)`, overflow hidden, min-height 100svh.
- `.finishing-head`: flex with space-between, align end, gap 24px, padding `0 var(--gutter)`, bottom margin `clamp(30px, 5vh, 56px)`.
  - h2 in two masks: "Finished" / "*by hand.*" (the `em` is in `--accent`).
  - p (max-width 22rem, `--mute`, 15px, margin `0 0 .6em`): "Four of the finishes on every Nº 3, rendered up close. Each one is done by hand at the bench, with wood, stone and flame."
- `.macro-track#macro-track`: flex, gap `clamp(14px, 1.6vw, 24px)`, padding `0 var(--gutter)`, `will-change: transform`. JS fills it with 4 cards:
  - Markup: `<article class="macro"><div class="img"><img alt="{name}, rendered up close"></div><div class="meta"><div><h3>{name}</h3><p>{text}</p></div><span class="n">0{i+1}</span></div></article>`.
  - `.macro`: `flex: none`, width `clamp(280px, 27vw, 430px)`.
  - `.img`: relative, aspect-ratio 5/6, radius 4px, overflow hidden, background `#141210`.
  - `img`: absolute with `inset: -6%`, 112% × 112%, `object-fit: cover`, opacity 0. It transitions opacity 1s and transform 1.2s `--ease`. `.ready` sets opacity 1. `.macro:hover img` scales to 1.04.
  - `.meta`: flex with space-between, gap 16px, padding-top 18px. h3 is serif 30px, line-height 1, 8px bottom margin. p is `--mute`, 14px, max-width 22rem. `.n` is 11.5px, .2em spacing, `--faint`, padding-top 6px.
- Macro data (verbatim):
  1. "Côtes de Genève": "Parallel waves ground into the bridges with a turning wooden peg."
  2. "Perlage": "Thousands of overlapping circles, each pressed by hand with a rotating stick."
  3. "Blued screws": "Polished steel, heated over a flame until it turns exactly this blue."
  4. "Sunburst": "Brushed from the centre outwards, so a light sweeps round the dial as you turn it."

### 4.6 Fitting `section.fitting#fitting`

- Paper colours. Padding `clamp(100px, 16vh, 180px) var(--gutter) clamp(80px, 12vh, 140px)`. Two equal columns (`minmax(0,1fr)` each) with gap `clamp(40px, 7vw, 120px)`. Children have `min-width: 0`.
- **Left column:**
  - Label "Fittings" (with the rule, 28px bottom margin).
  - h2 in two masks: "Try one" / "*on.*" (the `em` is `#a4583b`).
  - `p.intro-p` (`rgba(27,24,21,.64)`, max-width 27rem, 30px top margin): "Fittings take an hour at the workshop. We size the strap on your wrist, and you can see the next watch on the bench."
  - `.places` (54px top margin, max-width 27rem):
    - Label "2027 · places left" (no rule, 14px bottom margin).
    - `.dots#dots`: a 12-column grid with gap 8px. JS adds 24 `<i>` circles (aspect-ratio 1, 1px `rgba(27,24,21,.3)` border); the first 17 get `.taken` (filled `--paper-ink`).
    - p (14px, `rgba(27,24,21,.64)`, 14px top margin): "17 of next year's 24 watches are spoken for. A fitting holds a place for two weeks."
  - `.visit` (48px top margin, 2-column grid, gap 24px, max-width 27rem, 14.5px, `rgba(27,24,21,.7)`). Each `h4` is 11px, .2em spacing, uppercase, weight 500, `rgba(27,24,21,.42)`, 6px bottom margin.
    - "Workshop": "Rue de la Pélisserie 9<br>1204 Geneva"
    - "Fittings": "Thursday to Saturday<br>By appointment"
- **Right column:** `form#form` with `novalidate`, containing `.fields`:
  - Each `.step` has padding 24px 0 and a 1px `--pline` top border; the last `.step` also has a bottom border. `.step-h` is flex with space-between, 11px, .2em spacing, uppercase, `rgba(27,24,21,.45)`, 14px bottom margin.
  - Chips: `.chips` is flex-wrap with gap 8px. Each `.chip` holds a visually hidden radio and its label.
    - The label is inline-flex with gap 10px, padding 10px 16px, a 1px `--pline` border, radius 999px and 14px text. It transitions border, background and colour (.3s), and the border becomes `rgba(27,24,21,.4)` on hover.
    - Checked: background `--paper-ink`, colour `--paper`.
    - Focus-visible: 1px `#a4583b` outline, offset 3px.
    - The swatch `<i>` is a 12px circle.
  - "01 · Finish" (`#f-finish`):
    - "Steel · CHF 14,800" (`value="Steel"`, checked, swatch `linear-gradient(135deg,#f4f5f6,#8e9297)`)
    - "Rose gold · CHF 31,500" (`value="Rose gold"`, swatch `linear-gradient(135deg,#ffd9c4,#b77556)`)
  - "02 · Strap":
    - "Tobacco" (checked, `#6b4630`)
    - "Ink" (`#1f2230`)
    - "Sand" (`#c4ab88`)
  - "03 · Appointment", with `span#slot-month` on the right. `.slots#slots` is a 3-column grid with gap 8px. Its chip labels are full width, column flex, align start, gap 2px, radius 10px, padding 12px 14px, with `b` (serif 500, 22px, line-height 1.1) and `span` (12.5px, opacity .7).
    - JS builds the slots from the next 3 days after today (starting tomorrow) whose `getDay()` is 4, 5 or 6 (Thu, Fri, Sat). Each day gets two slots, "10:00" and "14:30", so there are 6 chips and the first is checked.
    - Each chip's input is `name="slot"`, `id="slot-{n}"`, `value="{YYYY-MM-DD in local time} {time}"` (built from `getFullYear()`, `getMonth()+1` and `getDate()`, zero-padded, so a slot never shifts a day near midnight). Its label is `<b>{toLocaleDateString(undefined,{weekday:'short',day:'numeric'})}</b><span>{time}</span>`.
    - `#slot-month` shows the first slot's `toLocaleDateString(undefined, { month: 'long' })`.
  - `.step > .inline` (2 columns, gap 24px), with two `.field` blocks (column flex, gap 6px).
    - Labels are 11px, .2em spacing, uppercase, `rgba(27,24,21,.45)`.
    - Inputs have no background or border except a 1px `--pline` bottom border (which turns `--paper-ink` on focus, with no outline), padding 10px 0, 18px text, radius 0.
    - "Name" (`#name`, `autocomplete="name"`, required) and "Email" (`#email`, `type="email"`, `autocomplete="email"`, required).
  - `button.submit` "Request a fitting", followed by an arrow SVG (`viewBox 0 0 18 18`, stroke `currentColor`, width 1.3, `path d="M3 9h12M10 4l5 5-5 5"`, 18px). The button has a 30px top margin, full width, flex with space-between, padding 22px 28px, radius 999px, background `--paper-ink`, colour `--paper`, 16px weight 500. On hover the background becomes `#000`.
- `.done-msg` (`aria-live="polite"`, hidden until `form.done`; `form.done .fields` is then hidden):
  - h3: "We'll see you<br>at the bench." (22px bottom margin).
  - `p#done-text`: filled on submit (see 6.5).
  - p: "On a real site this would reach the workshop and send you a confirmation. This is a demo, so nothing was sent."
  - `button#again` "Book another" (16px top margin, padding 12px 22px, radius 999px, 1px `--pline` border, 14px).
  - The paragraphs are `rgba(27,24,21,.64)`, with max-width 28rem and a 12px bottom margin.

### 4.7 Footer

- Background `--bg`, colour `--faint`, padding `clamp(70px, 12vh, 130px) var(--gutter) 30px`, overflow hidden.
- `.giant#giant` (`aria-hidden="true"`): five `inline-block` spans, I L V A R. Flex with space-between, serif 400, colour `--ink`, margin `0 0 4vw -0.04em`.
- `.foot`: flex with space-between, wrapping, gap 16px, padding-top 24px, a 1px `--line` top border, 13px. Two spans:
  - "Ilvar is a sample business. Emp0 made this site to show our web design work; the watch, workshop, people and prices are not real."
  - "Studio light and leather: Poly Haven (CC0) · " followed by a link "Made by Emp0" to `https://emp0.com` (colour `--mute`).

### 4.8 Tooltip `div.tip#tip` (after the footer)

- Fixed, z-index 30, no pointer events, max-width 240px, padding 12px 16px, radius 10px, background `rgba(14,13,12,0.82)`, 1px `--line` border, `backdrop-filter: blur(10px)` (with the `-webkit-` prefix).
- 13px text, line-height 1.45, `--mute`. Opacity 0, with a .25s transition.
- `strong` is a block element in `--ink`, weight 500, 14px, with a 3px bottom margin.

## 5. 3D spec

Units are millimetres. The dial side faces +z, and the watch's 12 o'clock is +y.

### 5.1 Renderer and post-processing

- `WebGLRenderer({ canvas, antialias: false, powerPreference: 'high-performance' })`.
- Pixel ratio: `dprMax = min(devicePixelRatio, 2)`, starting at `dpr = min(dprMax, 1.75)`.
- `toneMapping = AgXToneMapping`, `toneMappingExposure = 1.05`. `scene.background = 0x0b0a09`.
- `EffectComposer(renderer, new WebGLRenderTarget(1,1,{ type: HalfFloatType, samples: 4 }))`. Passes, in order:
  1. `RenderPass(scene, camera)`
  2. `UnrealBloomPass(new Vector2(1,1), 0.14, 0.4, 1.0)` (strength 0.14, radius 0.4, threshold 1.0)
  3. `OutputPass()`
- On resize: `renderer.setSize(w,h,false)`, `composer.setPixelRatio(dpr)`, `composer.setSize(w,h)`, `bloom.resolution.set(w,h)`, and update the camera aspect. Sizes come from the stage's `clientWidth`/`clientHeight`.
- Camera: `PerspectiveCamera(26, aspect, 1, 1200)`. It always sits at `(0,0,dist)` and looks at the origin.

### 5.2 Environment, lights and backdrop

- Initial environment: `pmrem.fromScene(new RoomEnvironment(), 0.025)`, `environmentIntensity 0.95`, `environmentRotation (0.55, 0.9, 0)`.
- Then load the HDRI with `RGBELoader().loadAsync(...)`. Keep the promise: the macro renders (5.9) use the same download. On success: set `scene.environment = pmrem.fromEquirectangular(hdr).texture`, dispose the HDR, set `environmentRotation = (+envx ?? 0.5, +envy ?? 0, 0)` and `environmentIntensity = +envi ?? 1`, reading `envx`, `envy` and `envi` from the URL. Swallow errors.
- Lights:
  - Key: `DirectionalLight(0xfff0de, 1.6)` at (-40, 50, 60).
  - Rim: `DirectionalLight(0xc9d6ff, 1.1)` at (50, -20, -40).
  - `HemisphereLight(0xfff4ea, 0x141210, 0.15)`.
- Backdrop: a 1024×640 canvas filled with `createRadialGradient(640, 280, 10, 600, 320, 640)` with stops `0 #2a2622`, `0.45 #161412`, `1 #090808`.
  - It is an sRGB `CanvasTexture` on a unit `PlaneGeometry` with `MeshBasicMaterial({ map, toneMapped: false, depthWrite: false })` and `renderOrder -1`. Add it to the scene, not to the watch.
  - Each frame: `bd = dist + 260`, `bh = 2 * bd * tan(fov/2) * 1.15`. Position it at (0, 0, -260) and scale it to `(bh * aspect, bh, 1)`.

### 5.3 Procedural textures (generated once, before the first build)

- `heightToNormal(canvas, strength)` reads the red channel as height (0–1), wrapping at the edges, and writes a tangent-space normal map. The result is a `CanvasTexture` with RepeatWrapping, `NoColorSpace` and max anisotropy.

```js
const dx = (H(x+1,y) - H(x-1,y)) * strength, dy = (H(x,y+1) - H(x,y-1)) * strength;
const l = Math.hypot(dx, dy, 1);
R = (-dx/l*0.5+0.5)*255; G = (dy/l*0.5+0.5)*255; B = (1/l*0.5+0.5)*255; A = 255;
```

- **Côtes de Genève** (512²):
  - For each pixel: `u = (x/S*2) % 1`, `v = y/S`.
  - `ridge = sin(πu)^0.55`.
  - `arcs = 0.5 + 0.5*sin(2π(v*36 + 7(u-0.5)²))`.
  - `h = (0.78*ridge + 0.22*arcs*ridge)*255`.
  - Normal strength 3.2. Then `repeat (1/4.4, 1/4.4)` and `rotation 0.5`.
- **Perlage** (512²):
  - Fill `#808080`. Lay out 4 columns × 6 rows of grains with `R = 0.16*S`. The centre is `cx = q*S/4 + (r%2)*S/8` and `cy = r*S/6`.
  - Random numbers come from a Park–Miller generator with `seed = 7` and `seed = seed*16807 % 2147483647`, giving `rnd = seed/2147483647`. Each grain takes one `start = rnd()*2π`.
  - Draw each grain at the 9 wrap offsets (±S), skipping copies that lie entirely off the canvas. Each copy is clipped to a circle of radius R and filled with a conic gradient from `start` that has 37 stops at `k/36`, odd stops `#b8b8b8` and even stops `#4a4a4a`. Over that, draw a radial gradient from R*0.75 to R, going from `rgba(0,0,0,0)` to `rgba(0,0,0,0.45)`.
  - Normal strength 1.6. Repeat `(1/2.6, 1/2.6)`.
- **Sunburst** (1024²):
  - A conic gradient at the centre with 1100 grey stops. Use the same generator with `seed = 11`.
  - `first = 100 + rnd()*60` is computed first. Stop i is at `i/1100` with value `i === 0 ? first : 100 + rnd()*60`. A final stop at 1 equals `first`.
  - Normal strength 2.4.
- **Radial anisotropy map** (512²):
  - Per pixel, `(dx, dy) = normalize(i/S - 0.5, 0.5 - y/S)`, `R = (dx*0.5+0.5)*255`, `G = (dy*0.5+0.5)*255`, `B = 255`.
  - `NoColorSpace`, default wrapping.
- Per-object copies of the sunburst and radial textures are made with `sunFor(d)` and `radialFor(d)`: clone, `needsUpdate = true`, `repeat (1/d, 1/d)`, `offset (0.5, 0.5)`. Because extrude-cap UVs are in millimetres, this centres the pattern on the part.

### 5.4 Materials (`MeshPhysicalMaterial` unless noted; `materials(kind)` builds a fresh set per finish)

| name | steel | rose gold |
|---|---|---|
| case | color e4e6e9, metal 1, rough 0.07 | f0b597, same |
| caseBrushed (lugs) | d3d6da, metal 1, rough 0.24, anisotropy 0.85, anisotropyRotation π/2 | e8ae90, same |
| steel | e6e8ea, metal 1, rough 0.08 | same |
| darkSteel | 5c6066, metal 1, rough 0.3 | same |
| blued (screws, hairspring) | 2a4fc4, metal 1, rough 0.14, iridescence 0.6, iridescenceIOR 1.6, thickness range [300, 420] | same |
| hands | 2a4fc4, metal 1, rough 0.1, iridescence 0.5, IOR 1.6, [300, 420] | same |
| index | eef0f2, metal 1, rough 0.05 | f3c3a8 |
| chaton | e8c27a, metal 1, rough 0.12 | same |
| ruby | c0102a, metal 0, rough 0.08, emissive 3a0008, ior 1.76, clearcoat 1, clearcoatRoughness 0.02 | same |
| glass | ffffff, metal 0, rough 0, transmission 1, thickness 0.6, ior 1.77, specularIntensity 0.7, envMapIntensity 0.9, attenuationColor eef4ff, attenuationDistance 40 | same |
| bridge | d4d7da, metal 1, rough 0.3, normalMap Geneva, normalScale 0.45 | 7d8086 |
| plate | cacdd0, metal 1, rough 0.36, normalMap perlage, normalScale 0.55 | 6e7176 |
| dial | d99478, metal 0.65, rough 0.3, normal sunFor(22.6) at 0.1, anisotropy 0.92, anisotropyMap radialFor(22.6), clearcoat 0.6, clearcoatRoughness 0.06 | e9e5dd, metal 0.6, rough 0.34, normal sunFor(22.6) at 0.12, anisotropy 0.9, anisotropyMap radialFor(22.6), no clearcoat |
| wheelColor | cf9c52 | e8b27c |
| dial print colour | `#4a2a1d` | `#2e2a26` |

- `wheelMat(M, diameter, color = wheelColor)` returns a new material each call: metal 1, rough 0.26, envMapIntensity 0.8, normalMap `sunFor(diameter)`, normalScale 0.3.
- The hit material `HIT = MeshBasicMaterial({ colorWrite: false, depthWrite: false })` is used for invisible discs that catch the pointer between spokes.
- The strap material is shared by both finishes: `color 0x5a3a26, roughness 0.62, sheen 0.4, sheenColor 0x8a6048, sheenRoughness 0.5`.
  - Each texture uses RepeatWrapping, `repeat (0.9, 3.2)` and anisotropy 8. The albedo is sRGB; the others are `NoColorSpace`.
  - When the albedo loads, set it as `map` and change `color` to `0x9a7a64`. When the normal map loads, set `normalScale (0.7, 0.7)`. When the roughness map loads, set `roughness = 1`. Set `needsUpdate` each time.
- `M.case.side = DoubleSide`. This is set on the shared material, so the crown and the case-back ring are double-sided too.

### 5.5 Geometry helpers

- `extrude(shape, depth, bevel = 0.04, curveSegments = 32)`: `ExtrudeGeometry` with `steps 1`, `bevelEnabled: bevel > 0`, `bevelThickness: bevel`, `bevelSize: bevel*0.8`, `bevelSegments 2`, then `translate(0, 0, -depth/2)` so it is centred on z.
- `circleShape(r, holeR)`: a disc, with an optional concentric hole.
- `zCylinder(r, h, seg = 32, r2 = r)`: `CylinderGeometry(r2, r, h, seg).rotateX(π/2)`. The axis runs along z, and the +z end has radius r2.
- `hullShape(circles)`: take 48 points on each circle and build a monotone-chain convex hull. Bridges use it.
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

### 5.6 The watch

There are two roots, `ROOTS.steel` and `ROOTS.gold`, both added to the scene. Only the active one is visible. `buildWatch(kind)` fills the current root with layer groups. Each group's `userData` is `{ key, offset, zoom, lift: 0 }`:

| group | key | offset | zoom |
|---|---|---|---|
| caseback | caseback | -47 | 1.1 |
| bridges | bridges | -37 | 1.25 |
| balance | balance | -27 | 1.9 |
| train | train | -17 | 1.7 |
| mainplate | mainplate | -5 | 1.15 |
| case | case | 7 | 1 |
| dial | dial | 15 | 1.1 |
| hour | hands | 20 | 1.3 |
| minute | hands | 22 | 1.3 |
| seconds | hands | 24 | 1.3 |
| crystal | crystal | 30 | 1.1 |

- **Case.** Lathe the following (r, z) profile with 160 segments, then `rotateX(π/2)`. Material `case`.
  - (11.3,2.5) (11.42,3.2) (11.9,3.42) (12.6,3.32) (13.12,2.75) (13.4,1.8) (13.48,0.2) (13.42,-1.6) (13.15,-2.55) (12.8,-2.95) (12.72,-2.95) (12.72,2.2) (11.3,2.5).
- **Lugs**, drawn in side profile. In the shape, x is the distance from the centre and y is height.
  - Outline: `moveTo(10.4, 2.55)`, `lineTo(13.2, 2.45)`, `bezierCurveTo(15.0, 2.35, 16.4, 1.7, 17.35, 0.55)`, `quadraticCurveTo(17.95, -0.25, 17.4, -0.95)`, `bezierCurveTo(16.6, -1.55, 15.2, -1.85, 13.6, -2.05)`, `lineTo(10.4, -2.45)`, close.
  - `extrude(lug, 1.55, 0.38, 28)`, then `applyMatrix4(new Matrix4().set(0,0,1,0, 1,0,0,0, 0,1,0,0, 0,0,0,1))`. This maps shape x to world y, shape y to world z, and the extrusion depth to world x (the lug width).
  - Make 4 meshes with `caseBrushed`. Each sits at `x = ±7.15` inside a group with `rotation.z` 0 or π, giving 2 lugs at 12 o'clock and 2 at 6.
- **Spring bars and strap.** A group with `userData.straps = true` holds two subgroups (rotation.z 0 and π). In each subgroup:
  - child 0 is the bar: `CylinderGeometry(0.42, 0.42, 13.6, 16).rotateZ(π/2)` at (0, 15.4, -0.25), material `steel`;
  - child 1 is the strap mesh.
- **Strap geometry.** A rounded-rectangle section swept along a `CatmullRomCurve3` through (0,13.1,-0.1), (0,17.5,-0.6), (0,23,-3.6), (0,27,-8.4), (0,29.2,-14.5), (0,29.6,-21).
  - Section: half-width 6.55, half-thickness 0.72, corner radius 0.6. Each corner has 5 points (k = 0..4 over 90°), giving 20 points. Corners in order: (+,+) from 0, (−,+) from π/2, (−,−) from π, (+,−) from 3π/2.
  - 70 segments along the curve. At each `t`: `p = getPointAt(t)`, `tg = getTangentAt(t)`, `nrm = normalize(0, -tg.z, tg.y)`, `taper = 1 - 0.14t`.
  - Vertex: `(sx*taper, p.y + nrm.y*sy, p.z + nrm.z*sy)`. The ring repeats its first point to close.
  - UV: `(sx/(2*6.55) + 0.5, t*curveLength/14)`.
  - Index with this exact winding, because the strap material is single-sided: for i in 0..69 and k in 0..19, `a = i*(S+1) + k`, `b = a + S + 1`, `idx.push(a, a+1, b, b, a+1, b+1)` (S = 20). Then call `computeVertexNormals()`.
- **Crown and stem.**
  - Crown: `extrude(gearShape({ n: 28, r: 2.0, m: 0.16, tooth: 0.55 }), 2.2, 0.12, 8).rotateY(π/2)`, material `case`, at (15.0, 0, 0.1).
  - Stem: `CylinderGeometry(0.7, 0.7, 1.6, 24).rotateZ(π/2)`, material `steel`, at (13.6, 0, 0.1).
- **Crystal.** `extrude(circleShape(11.45), 0.45, 0.22, 96)`, material `glass`, at z 3.05. Excluded from picking.
- **Dial.**
  - Steel: a disc `extrude(circleShape(11.3), 0.3, 0.03, 128)`.
  - Gold: an open chapter ring, `circleShape(11.3, 8.7)`.
  - Both use the `dial` material at z 1.2.
- **Dial print.** A `PlaneGeometry(22.6, 22.6)` at z 1.39 with `MeshStandardMaterial({ map: dialPrint(M), alphaTest: 0.35, alphaToCoverage: true, roughness: 0.6, metalness: 0 })`.
  - `dialPrint` draws on a 2048² canvas with `k = 2048/22.6` px per mm, translated to the centre. Stroke and fill use the print colour, with `lineCap butt`.
  - A circle at R1 = 10.45 mm, line width 0.035 mm.
  - 60 ticks at angle `a = i/60*TAU`, drawn from `(sin a, -cos a)*R1` outwards. Every 5th tick runs to R2 + 0.05 at width 0.12; the others run to R2 - 0.15 at width 0.05 (R2 = 11.0).
  - Text uses `textAlign center` and `textBaseline middle`. `spaced(text, size, y, weight, family, spacing)` sets `font = weight + ' ' + size*k + 'px ' + family`, sets `ctx.letterSpacing = spacing*k + 'px'` (if supported), and draws with `fillText(text, spacing*k/2, y*k)`. Canvas y is negative towards 12.
    - Steel: "ILVAR" (1.45, y -4.5, 600, Cormorant Garamond, 0.36); "Nº 3" (0.62, -3.1, 500, Cormorant Garamond, 0.06); "GENÈVE" (0.5, 5.0, 500, Hanken Grotesk, 0.16).
    - Gold: "ILVAR" (0.75, -9.55, 600, Cormorant, 0.22); "GENÈVE" (0.42, 9.6, 500, Hanken, 0.12).
  - The texture is sRGB with max anisotropy. The fonts must be loaded before it is drawn (see 9).
- **Hour indices.** A 0.52 × 1.9 rectangle (±0.26, ±0.95), `extrude(…, 0.18, 0.06, 4)`, material `index`, z 1.5.
  - For i in 0..11: `a = π/2 - i*TAU/12`. The radius is 9.2 for steel and 9.75 for gold. `rotation.z = a - π/2`.
  - Steel doubles 12 o'clock with two bars offset tangentially by ±0.42: position `(cos a*rr - sin a*o, sin a*rr + cos a*o)`.
  - Gold skips i = 0 and i = 6 and scales each index by (0.85, 0.7, 1).
- **Hands.**
  - `handShape(len, w, tail)` is a lozenge: `moveTo(0,-tail)`, `lineTo(w/2, len*0.26)`, `lineTo(0, len)`, `lineTo(-w/2, len*0.26)`, close.
  - Each hand is `extrude(…, 0.1, 0.035, 2)` plus a hub `zCylinder(hubR, 0.16, 32)`, both in the `hands` material.
  - Hour: len 6.3, w 1.15, tail 1.0, z 1.85, hub 0.8. Minute: 9.7, 0.95, 1.2, z 2.05, hub 0.62.
  - Seconds, at z 2.28, in `index` for gold and `steel` for steel:
    - needle shape (-0.07,-3.1), (0.07,-3.1), (0.045,10.6), (-0.045,10.6), `extrude(…, 0.06, 0.02, 2)`;
    - counterweight `zCylinder(0.5, 0.1, 24)` at y -2.4;
    - hub `zCylinder(0.38, 0.22, 24)`.
- **Main plate.** `circleShape(12.6)`, `extrude(…, 0.8, 0.06, 128)`, material `plate`, z 0.4.
  - Gold cuts 5 spoke windows: for i in 0..4, `a1 = 0.62 + i*TAU/5`, `a2 = a1 + TAU/5`, outer radius 11.2, hub radius 1.7, spoke width 0.95. The windows use the same arc construction as the gear spokes.
  - Steel only adds front jewels at the barrel, centre, third, fourth, escape, balance and pallet positions (z 0.88, facing +z).
- `jewel(M, x, y, z, dir)`:
  - chaton: `zCylinder(0.62, 0.22, 28)`, material `chaton`;
  - ruby: `zCylinder(0.38, 0.1, 24)` at z `dir*0.12`;
  - hole: `zCylinder(0.1, 0.12, 12)`, material `darkSteel`, at z `dir*0.16`.
- `screw(M, x, y, z, dir, r = 0.5)`:
  - head: `zCylinder(r, 0.28, 28, r*0.92)`, material `blued`;
  - slot: `BoxGeometry(1.9r, 0.22r, 0.12)`, material `darkSteel`, at z `dir*0.12`, with `rotation.z = Math.random()*π`.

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
    - Material: `wheelMat(M, r*2 + 0.6, saw ? 0xd9dde0 : wheelColor)`. The escape wheel's material is then set to metalness 1 and roughness 0.14.
  - A hit disc `zCylinder(r + m, max(thick, 0.3), 32)` with `HIT` at the same z.
  - Barrel only: a drum `extrude(circleShape(r - 0.25), 1.0, 0.05, 96)` with the same material at z `t.z - 0.2`.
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

- **Balance.** A group at (8.0, -1.2, -1.3) with `userData.wheel = 'balance'`. Material `wheelMat(M, 8.6, gold ? 0xf2c79a : 0xe3bb78)`.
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
- **Bridges.** `BZ = -2.2`. Each bridge is `extrude(hullShape(circles), depth, 0.12, 16)` in the `bridge` material. Circles are (x, y, r):
  - Barrel bridge: (barrel, 6.3), (0, 0, 1.6), (-9.6, -2.0, 1.4); z BZ, depth 0.6.
  - Train bridge: (third, 1.4), (fourth, 1.4), (escape, 1.3), (-2.6, -9.6, 1.4); z BZ, depth 0.6.
  - Pallet cock: (pallet, 0.9), (8.2, -8.2, 1.0); z BZ + 0.1, depth 0.45.
  - Balance cock: (balance, 1.5), (10.2, 5.4, 1.7), (11.3, 3.4, 1.2); z BZ - 0.2, depth 0.7.
  - Back jewels (dir -1): centre, third, fourth and escape at BZ - 0.32; balance at BZ - 0.58; pallet at BZ - 0.15.
  - Blued screws (r 0.55, z BZ - 0.5, dir -1) at (-9.6,-2.0), (-1.2,7.2), (-2.6,-9.6), (6.4,-3.6), (10.2,5.4), (8.2,-8.2).
  - Ratchet wheel over the barrel: `gearShape({ n: 40, r: 3.5, m: 0.2, saw: true, tooth: 0.7 })`, `extrude(…, 0.4, 0.04, 12)`, `wheelMat(M, 7.6, 0xdde0e3)` with roughness 0.16, at (barrel, BZ - 0.62). It is static. A screw with r 0.8 sits on it at BZ - 0.95.
- **Case back.**
  - Ring: `extrude(circleShape(12.7, 9.7), 0.7, 0.12, 128)`, material `case`, z -3.35.
  - Back glass: `extrude(circleShape(9.75), 0.4, 0.05, 96)`, material `glass`, z -3.35, not pickable.
  - 6 screws (r 0.45, dir -1) at radius 11.2, angle `i*TAU/6 + 0.26`, z -3.75.
- After building, collect every mesh under the root that is not marked `noPick` as `pickables`.

### 5.7 Timekeeping and beat (every frame)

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

### 5.8 Scroll progress, poses, camera and explode

- `total = story.offsetHeight - innerHeight`, `target = clamp(-story.getBoundingClientRect().top / total)`, and `p += (target - p) * (1 - exp(-dt*7))`.
- `portrait = camera.aspect < 0.85`. `eRot = ss(0.07, 0.27, p)`, `b = ss(0.87, 0.96, p)`, `ex = eRot * (1 - b)`.
- Rotation: `root.rotation = mix(mix(front, exploded, eRot), backPose, b)` for each Euler component, with `t = now/1000`:
  - `front = { x: -0.06 + mouse.y*0.05, y: sin(t*0.35)*0.04 + mouse.x*0.08, z: 0 }`.
  - `exploded = portrait ? { x: -0.95, y: 0.2, z: 0.04 } : { x: 0.3, y: -0.74, z: 0.02 }`.
  - `backPose = { x: -0.12 + mouse.y*0.05, y: π + sin(t*0.35)*0.04 + mouse.x*0.08, z: 0 }`.
  - The mouse terms are 0 on coarse pointers. `mouse.x`/`mouse.y` are pointer NDC and keep their last value after the pointer leaves.
- Distance: `fit(w, h, fill) = max(h / (2*tanHalf*fill), w / (2*tanHalf*aspect*fill))`, where `tanHalf = tan(13°)`.
  - `distFront = fit(31, 37, portrait ? 0.72 : 0.74)`.
  - `distExp = portrait ? fit(42, 120, 0.9) : fit(104, 66, 0.92) * (low ? 1.3 : 1)`, where `low = !portrait && stage.clientHeight < 520` (a phone on its side).
  - `dist = mix(mix(distFront, distExp, eRot), distFront, b)`.
- Offset: `viewH = 2*dist*tanHalf`, `viewW = viewH*aspect`.
  - `shiftFront = portrait ? (0, 0.16*viewH) : low ? (0.24*viewW, -0.03*viewH) : (0.17*viewW, 0)`.
  - `shiftExp = portrait ? (0, 0.08*viewH) : ((low ? 0.15 : -0.04)*viewW, 0.02*viewH)`.
  - `root.position = mix(mix(shiftFront, shiftExp, eRot), shiftFront, b)`, with z = 0.
  - In landscape the assembled watch sits right of centre, clear of the intro copy. In portrait it sits above centre.
- Steps: `SEG = { start: 0.3, end: 0.86 }`, `inSteps = p >= 0.3 && p < 0.86`, `idx = min(8, floor((p - 0.3) / (0.56/9)))`, `activeKey = parts[idx].key`.
- Layers (per frame):

```js
liftWorld.set(portrait ? 1 : 0, portrait ? 0 : 1, 0);
root.updateMatrixWorld();
qInv.copy(root.quaternion).invert();
liftLocal.copy(liftWorld).applyQuaternion(qInv);
towardCam.set(0, 0, 1).applyQuaternion(qInv);
faceCam.copy(qInv).multiply(tiltQ);           // tiltQ = Euler(-0.35, 0.25, 0)
for (const g of layers) {
  const u = g.userData;
  u.lift += ((u.key === activeKey ? 1 : 0) - u.lift) * (1 - Math.exp(-dt * 6));
  const f = u.lift * ex;
  g.position.set(0, 0, 1).multiplyScalar((u.offset + 8.5) * ex)
    .addScaledVector(liftLocal, f * 5).addScaledVector(towardCam, f * 14);
  g.quaternion.identity().slerp(faceCam, f * 0.75);
  g.scale.setScalar(1 + (u.zoom - 1) * f);
}
```

- The result: the stack spreads along the watch axis. The active part slides 5 mm up in landscape (right in portrait) and 14 mm towards the camera, turns 75% of the way to face the camera with a slight tilt, and scales up by its zoom. The hour, minute and seconds groups share the key `hands` and move together.
- Straps: each strap mesh (child 1 of each strap subgroup) gets `position.y = ex*70`, which is local, so the top strap slides up and the bottom one down. It has `visible = ex*70 < 60`. The straps return when `ex` falls back to 0 for the back view.

### 5.9 Macro renders (four JPEG stills, rendered once while the loader is up)

- A separate `WebGLRenderer({ antialias: true, preserveDrawingBuffer: true })` at 900×1080, pixel ratio 1, AgX, exposure 1.1.
- Take the HDRI already downloaded for the main scene (5.2) through its own PMREM. If that fails, use `RoomEnvironment` with sigma 0.03. Materials come from `materials('steel')`.
- Camera: `PerspectiveCamera(30, 900/1080, 0.1, 200)` with `up = (0,0,1)`.
- Composer passes: `RenderPass` → `BokehPass(scene, cam, { focus: 10, aperture: 0.006, maxblur: 0.012 })` → `OutputPass`, sized 900×1080.
- `shoot(scene, from, to, focus, rot)`:
  - set the environment, `environmentRotation (0.3, rot, 0)` and background `0x0c0b0a`;
  - add `DirectionalLight(0xfff2e2, 1.4)` at (-20, 30, 25);
  - place the camera at `from` looking at `to`, and set `bokeh.uniforms.focus.value = focus`;
  - render and return `toDataURL('image/jpeg', 0.88)`.
- Macro-only parts:
  - "anglage" bridges use the material array `[M.bridge, phys({ color: 0xeef0f2, metalness: 1, roughness: 0.04 })]`, so the caps are Geneva-striped and the sides and bevels are mirror-polished. Each is `extrude(hullShape(circles), 0.9, 0.24, 48)`.
  - `macroScrew(x, y, z, r, rot)`:
    - head: a lathe of (0,0), (r,0), (r,0.28r), (0.86r,0.42r), (0,0.42r) with 64 segments and `rotateX(π/2)`, in `blue` (`0x2140b8`, metal 1, rough 0.1, iridescence 0.35, IOR 1.5, range [320, 400]);
    - slot: `BoxGeometry(1.78r, 0.2r, 0.02)` in `MeshBasicMaterial(0x05070f)` at z 0.425r, `rotation.z = rot`;
    - sink ring: `zCylinder(1.06r, 0.05, 64)` in `phys({ color: 0x9aa0a6, metalness: 1, roughness: 0.2 })`.
- Shots, in order. Each shot has its own `Scene`. Part positions are local to that scene. Camera `from`/`to` points are world coordinates.
  - Shots 1 and 3 add a base plate mesh (`extrude(circleShape(30), 0.6, 0.05, 64)`, `M.plate`) with its own `position.z = -0.9`; the scene itself stays at the origin, so the anglage bridge (±0.69) stands clear of the plate's top face.
  1. Côtes de Genève:
     - a plate `extrude(circleShape(30), 0.6, 0.05, 64)` at local z 0, with the scene moved to z -0.9;
     - an anglage bridge over (-6,0,5), (6,1.5,3.6), (-1,-7,2.6);
     - jewels at (-4, 1, 0.55) and (3.6, 1.2, 0.55);
     - screws (-1, -7, 0.48, r 1.1, rot 0.6) and (6.6, 1.9, 0.48, r 1.0, rot 2.1);
     - camera from (-9,-30,23) to (0,-1.5,0), focus 38.5, env rotation 0.8.
  2. Perlage:
     - a plate `extrude(circleShape(16), 0.8, 0.06, 96)` at z 0;
     - jewels at (-3,1), (3,-2.5) and (1.2,4.5), z 0.48;
     - camera from (-5,-17,12) to (0,-0.5,0), focus 21, rotation 1.4.
  3. Blued screws:
     - the r = 30 plate at local z 0, with the scene moved to z -0.9 (as in shot 1);
     - an anglage bridge over (-7,0,3.6), (7,0.4,3.6);
     - screws (-2.9, 0.3, 0.48, 1.2, 0.4) and (3.0, 0.4, 0.48, 1.2, 1.9);
     - a jewel at (0.2, 0.2, 0.55);
     - camera from (2,-17.5,13.5) to (0,0.3,0.3), focus 22, rotation 2.2.
  4. Sunburst:
     - the steel dial disc at z 0 with its print plane at z 0.19;
     - 12 single indices at r 9.2, z 0.3 (12 o'clock is not doubled here);
     - a minute hand (9.7, 0.95, 1.2) at z 0.65 with `rotation.z = -2.2`, plus a hub `zCylinder(0.62, 0.3, 32)` at z 0.65;
     - camera from (8,-10,7) to (2,-2,0), focus 12.6, rotation 3.4.
- Run the shots sequentially. Before each, wait 30 ms with `setTimeout`. Assign the data URL to `img.src`, and on `onload` add `.ready`. Then call `setLoad(75 + (i+1)*5)`.
- Finally `r.dispose()` and `r.forceContextLoss()`.

## 6. Interactions

### 6.1 Wheel hover and touch

- Pointer events on the canvas:
  - `pointermove` updates the NDC, `mouse.cx`/`cy` and `mouse.x`/`y`, and sets `inside = true`.
  - `pointerleave` sets `inside = false`, NDC to (9, 9) and `held = null`.
  - `pointerdown` from a non-mouse pointer sets the NDC and `held = pick()`.
  - `pointerup` and `pointercancel` on `window` clear `held`.
- `pick()` raycasts against `pickables` (non-recursive). It takes the first hit only, walks up the parents to the first object with `userData.wheel` (stopping at the root), and returns that key or null. Solid parts such as the case or plate therefore block the wheels behind them. The invisible `HIT` discs count as hits.
- `canPick = (ex > 0.6 && (activeKey === 'train' || activeKey === 'balance')) || b > 0.6`. `hovered = canPick && mouse.inside && !coarse ? pick() : null`. If `!canPick`, then `held = null`.
- While `hovered || held`, `boost` eases towards 1 and the train runs at up to 12× speed (11 extra seconds per second). The balance amplitude (`amp * 0.5`) rises from 2.1 rad to 2.3 rad. The hands keep real time.
- Glow:
  - `setGlow(group, on)` sets `emissive` to `0x3a2408` (on) or `0x000000` (off) on every mesh in the group whose material has `emissive`, `metalness === 1` and a `normalMap`. This hits the wheel and balance materials, not the steel pinions or screws.
  - Apply it to every wheel group, where only the hovered key is on, and to the balance group.
- Tooltip: the innerHTML is `<strong>{title}</strong>{text}` from the wheel info, rebuilt only when the key changes.
  - Position: `transform: translate(min(innerWidth - 260, cx + 18)px, max(12, cy - 70)px)` with `left: 0; top: 0`. Opacity 1.
  - The canvas cursor is `grab`. Otherwise opacity is 0 and the cursor is reset.

### 6.2 Parts index

- Clicking item i scrolls to `storyTop + (0.3 + (i + 0.5)*0.56/9) * (story.offsetHeight - innerHeight)`, using `lenis.scrollTo(y, { duration: 1.4 })` or a native smooth scroll if Lenis is off.
- The list is shown (`.on`) when `ex > 0.8 && inSteps`. The button whose index equals `idx` gets `.on`.

### 6.3 Captions

- `capOn = inSteps ? 1 : (b > 0.5 ? ss(0.93, 0.97, p) : 0)`, written to `caption.style.opacity` every frame.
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
  - hides both roots, makes the target root visible (building it first if it does not exist yet) and copies the other root's rotation and position into it;
  - rebuilds the `parts` copy for the new finish and resets the caption cache so it re-renders.
- `?look=gold` selects rose gold at load. Anything else gives steel.
- The form's finish radios call `setLook` on change. The strap chips do not change the 3D strap.

### 6.5 Form

- On submit: `preventDefault`. If the trimmed name is empty, focus the name field. If the email is empty or fails `checkValidity()`, focus the email field.
- Otherwise fill `#done-text` with: `` `${when} at ${time}, for a ${finish.toLowerCase()} Nº 3 on a ${strap.toLowerCase()} strap. ${name}, we'll hold one of the seven places for you.` ``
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
  5. Resize, then `setLook(other); composer.render(); setLook(first); composer.render();`, then go to 75.
  6. Render the macros (80, 85, 90, 95), then go to 100.
  7. Start the render loop, then call `introIn()` 600 ms later.
- Initial GSAP sets: `.intro .mask > span` at `yPercent 115`, `.fade-in` at `opacity 0, y 14`, `#nav` at `opacity 0`.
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

- Nav: `{ start: 0, end: 'max' }`. `onUpdate` toggles `.hide` when the scroll is moving down (`y > lastY`) and `y > story.offsetHeight - innerHeight + 200`. The nav therefore never hides during the story, hides on scroll-down after it, and returns on scroll-up.
- Bench words: `gsap.to('.w', { opacity: 1, stagger: 0.05, ease: 'none' })` with trigger `#statement`, start `top 80%`, end `bottom 45%`, `scrub: true`.
- Counters: for each `[data-count]`, trigger the element at `top 88%`, `once`. Tween from 0 to the value over 2.2s `expo.out`, writing `Math.round`.
- Heading masks in `.finishing h2` and `.fitting h2`: `gsap.from(span, { yPercent: 115, duration: 1.3, ease: 'expo.out' })`, with trigger the closest `h2` at `top 85%`.
- Footer wordmark: `gsap.from('#giant span', { yPercent: 105, duration: 1.5, stagger: 0.07, ease: 'expo.out' })`, with trigger `footer` at `top 85%`.
- Form: `gsap.from('.step, .submit', { y: 22, opacity: 0, duration: 1, stagger: 0.07, ease: 'expo.out' })`, with trigger `#form` at `top 80%`.
- Macro track, inside `gsap.matchMedia()`:
  - `(min-width: 761px)`: `gsap.to(track, { x: () => -max(0, track.scrollWidth - innerWidth), ease: 'none' })` with trigger `#finishing`, `start: 'top top'`, `end: () => '+=' + dist*1.2`, `pin: true`, `scrub: 1`, `invalidateOnRefresh: true`.
  - `(max-width: 760px)`: no pin. Set inline `overflow-x: auto`, `scroll-snap-type: x mandatory` and `scrollbar-width: none` on the track, and `scroll-snap-align: center` on each card.
- The story itself uses no ScrollTrigger; the render loop reads the scroll position directly (5.8).

### 7.4 Hover and CSS transitions

- The durations and eases are given with each component in section 4. The only scale effect on hover is the macro image, which goes to 1.04 over 1.2s `--ease`.

## 8. Responsive behaviour

- **≤960px:**
  - Hide the nav text links; keep the finish toggle and the Book button. `.nav-links` gap becomes 10px.
  - Hide the parts index.
  - The bench statement and side text span all 12 columns, and the side text gets a 30px top margin.
  - Numbers use 2 columns with a 40px row gap.
  - The fitting section becomes one column.
  - The finishing head stacks (column, align start).
- **≤760px (JS):** the macro track becomes a native horizontal swipe with snap (see 7.3).
- **≤560px:**
  - Nav padding 16px. Wordmark 17px with .32em spacing. Book button padding 8px 14px at 12.5px.
  - Finish buttons: padding 5px 9px, 11.5px, gap 6px, swatches hidden.
  - Intro: bottom 26px; the label margin is 14px; h1 is 42px with an 18px bottom margin; row gap 18px; p is 13.5px; clock is 26px.
  - The scroll cue is hidden.
  - Caption: bottom 24px; `.cap-n` margin 10px; h2 is 32px with an 8px margin; p is 14px.
  - Slots use 2 columns. Name and Email stack. Macro cards are 78vw wide.
- **≤400px:**
  - Nav gap 10px, padding 14px 12px. Wordmark 15px with .22em spacing. `.nav-links` gap 6px. Book button padding 8px 11px, finish buttons 7px 8px, neither wraps.
- **A phone on its side**, `(max-height: 520px) and (orientation: landscape)`: words on the left, watch on the right.
  - Nav vertical padding 12px.
  - Intro: bottom 20px, width 50vw; label margin 10px; h1 `clamp(30px, 11.5vh, 48px)` with a 12px margin; row gap 20px; p 13px, line-height 1.45; clock 24px. The scroll cue is hidden.
  - Caption: bottom 22px, width 33vw; `.cap-n` margin 10px and a 70px track; h2 28px with an 8px margin; p 13px, line-height 1.45; the try line is 13px with an 8px top margin.
- **Very short**, `(max-height: 340px) and (orientation: landscape)` (the browser's own bars on a sideways phone): the intro label is hidden, so it does not run into the logo.
- **Touch**, `(hover: none)`: finish buttons are at least 34px high. The tooltip has no backdrop blur and a background of `rgba(14, 13, 12, .94)`.
- **3D:** `portrait` is `camera.aspect < 0.85`. It changes the exploded pose, the fit boxes, the screen offsets (above centre instead of right), and the lift direction (+x instead of +y). `low` (landscape, stage under 520px high) moves the watch further right, clear of the text, and places the exploded view 1.3 times further away.
- **Coarse pointers:** no mouse tilt and no hover picking; touch-and-hold picks instead, and the try line changes.

## 9. Performance

- Both finishes are built once into separate roots and kept. Switching only toggles `visible`, so no shaders recompile.
- Both finishes are rendered once behind the loader (`setLook(other); composer.render(); setLook(first); composer.render();`) to compile their programs. This is a plain `composer.render()`, not `renderer.compile()`, and it runs before `frame()` has positioned the camera, so the camera is still at its default origin.
- The macro stills are rendered in a throwaway renderer during the loader, then its context is released.
- Shared textures (Geneva, perlage) are generated once. Per-part sunburst and radial textures are clones.
- **Quality governor.** Six levels: pixel ratios .75, 1 and 1.25 with lighter effects, and 1.5, 1.75 and 2 with full effects. Keep those not above `dprMax` (.75 and 1 always). Start at the highest level that is not above the starting ratio (5.1). Lighter effects mean the bloom pass is off and the composer's two render targets use 2 samples instead of 4 (dispose them so they are rebuilt). The page starts with full effects, and a level's effects apply from the first change of level. Each change sets the pixel ratio and calls `resize()`.
  - Measure the real time between frames. Skip the first 30 frames, any frame over 150 ms, and 12 frames after each change of level. Judge the average of every 40 frames.
  - Over 20.5 ms: go down one level, and rule out the level that was too slow and any above it, apart from the one second chance below.
  - Under 12.5 ms (screens faster than 60 Hz): go up one level, unless that level has already been too slow.
  - Second chance: stutter while the page loads can cost a level the device could really hold, and on a 60 Hz screen the average never gets under 12.5 ms. So after four averages in a row under 17.6 ms, go up one level, never above the starting one. Each level gets this once; if it is too slow again, it stays ruled out.
  - Phones locked to 30 fps to save battery: if two steps down in a row each fail to make frames more than 7% shorter, and the average is between 30 and 36 ms, go back to the starting level and stop adjusting.
  - `?q=N` in the address holds level N (0 is the lowest; higher numbers are capped at the top level) and turns the governor off.
- Visibility pausing: an `IntersectionObserver` on `.stage` sets `onScreen`. While it is false, `frame()` returns without requesting another frame. When the stage comes back into view, restart with `requestAnimationFrame` and reset `last`.
- `?fps`: append a fixed div styled `left:10px; bottom:10px; z-index:99; font:12px ui-monospace,monospace; color:#9f9; background:#000b; padding:6px 8px; border-radius:6px`. Each frame it updates `ftAvg += (dt*1000 - ftAvg) * 0.05` (starting at 16) and shows `` `${(1000/ftAvg).toFixed(0)} fps  ${ftAvg.toFixed(1)} ms  dpr ${dpr}` `` (two spaces between groups).
- Long tasks: a `PerformanceObserver` for `longtask` (buffered, wrapped in try/catch) pushes `[startTime, duration]` pairs (rounded) to `window.__long`.
- The loop is one `requestAnimationFrame` chain that ends with `composer.render()`.

## 10. Accessibility and honesty

- Labels:
  - The canvas has `aria-label="An Ilvar Nº 3 watch, showing your local time"`.
  - The loader and the giant wordmark have `aria-hidden="true"`.
  - The caption and the done message have `aria-live="polite"`.
  - The finish toggle is `role="group"` with `aria-label="Finish"`, and its buttons use `aria-pressed`.
  - All form radios have real labels, and the inputs have `autocomplete`.
- `:focus-visible` outlines (`--accent` on dark, `#a4583b` for chips). Each macro image's alt text is "{name}, rendered up close".
- `prefers-reduced-motion: reduce`:
  - Lenis is not created; native scroll is used.
  - The seconds hand and train tick once per second (`floor(s)`).
  - The balance amplitude is 0 and the pallet fork does not swing.
  - The CSS scroll-cue animation is off.
  - GSAP reveals still run.
- Honesty:
  - The footer disclaimer (4.7) and the form's "This is a demo, so nothing was sent." stay in place.
  - The meta description says "A sample business by Emp0."
  - No data leaves the page.

## 11. Acceptance checklist

1. The loader shows a 60-tick ring around "ILVAR" that fills clockwise from 12 in steps (25 → 55 → 75 → 80 … 100), with a two-digit counter below. It then fades and the intro lines rise out of their masks.
2. On a landscape screen the assembled steel watch sits right of centre on a salmon sunburst dial with a doubled 12 index, and the leather straps leave the lugs at 12 and 6 and curve back, away from the viewer. The intro copy is bottom-left, and the live `HH:MM:SS` clock matches the system time.
3. The seconds hand makes 8 short eased steps per second. The hour and minute hands show the correct local time.
4. Scrolling from about 7% to 27% of the story turns the watch and spreads its 11 groups along its axis. The straps slide off and disappear.
5. From 30% to 86%, the 9 parts become active in order. Each slides forward, turns towards the camera and scales up. The caption shows "01 … 09" of "10", with a bar that grows in tenths.
6. The right-hand parts index appears once the watch is fully exploded, highlights the active part, and scrolls smoothly to a part on click.
7. In the Gear train and Balance steps, hovering any wheel shows its tooltip, gives it a warm glow, and makes the whole train run visibly faster while the hands keep real time. On touch, touch-and-hold does the same.
8. Adjacent wheels and pinions visibly mesh without overlapping teeth as they turn.
9. Between 87% and 96% the watch reassembles and turns over (y + π). The back shows the striped bridges, blued screws, rubies, ratchet wheel and the beating balance through glass, and the "10 · Turn it over" caption appears.
10. The Steel / Rose gold toggle (and the form's finish chips) swaps instantly to a pink-gold case with an open chapter-ring dial, a 5-window main plate, a darker grey movement and a rose-gold seconds hand. `?look=` is updated, and `?look=gold` loads gold first.
11. In "The bench", the statement's words brighten from 12% opacity with scroll, and the four counters run to 24, 140, 52 and 18.
12. "Finished by hand" shows four rendered macro images with shallow depth of field. On desktop (>760px) the section pins and scrolls horizontally; on ≤760px it is a snap swipe.
13. The fitting form shows 24 dots (17 filled), finish chips with CHF prices, three strap chips, six Thu–Sat appointment slots and Name/Email fields. A valid submit shows "We'll see you at the bench." with a personalised sentence and the demo notice.
14. The footer wordmark "I L V A R" spans the full width and rises in letter by letter. The disclaimer and the Poly Haven credit are visible.
15. `?fps` shows the overlay. On a slow device the dpr steps down to no lower than .75 and does not bounce back; on a fast screen it can climb to `min(devicePixelRatio, 2)`. `?q=0` holds the lowest level.
16. On a phone held sideways, the intro and captions sit on the left and the watch on the right, without overlapping.
