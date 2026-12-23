# Muddy Paws: recreation prompt

A one-page site for Muddy Paws, a dog groomer in Kemptown, Brighton. A very muddy cockapoo called Biscuit sits on a grooming table, drawn live with 120,000 GPU hair strands, and you wash, rinse, dry and brush him yourself. Further down he changes coat, colour and size to look like your dog while the price updates. Live page: https://emp0-landing.vercel.app/services/web-design/muddy-paws

Paste everything below the line into the model.

---

Build a single-page website for "Muddy Paws", a sample dog groomer. Every value below comes from the reference build. Use them exactly; do not round, restyle or add features. Where this brief quotes code, copy it.

## 1. Deliverable and tech constraints

- One static file, `index.html`, with one inline `<style>`, an import map and one inline `<script type="module">`. No build step, no npm, no local asset files.
- `<html lang="en-GB">`. Head: `<meta charset="utf-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`, `<title>Muddy Paws · Dog grooming in Kemptown, Brighton</title>`, `<meta name="description" content="Dog grooming in Kemptown, Brighton. Bring us the muddy one. A sample business by Emp0.">`, `<meta name="theme-color" content="#2747c9">`. There is no favicon.
- Preconnects to `https://fonts.googleapis.com` and `https://fonts.gstatic.com` (crossorigin), then the fonts stylesheet (section 3).
- Import map, verbatim. three.js core only, with no addons:

```html
<script type="importmap">
{ "imports": { "three": "https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js" } }
</script>
```

- No other libraries, HDRIs, textures, models or audio. The dog, his fur, the foam, the bubbles, the tiled wall, the bunting and the tools are all code: GLSL, SVG and canvas. The source does not state licences; three.js is MIT, and the three font families are generally under the SIL Open Font License.
- **One embedded picture.** The reference has `<img class="poster" alt="" loading="lazy">` with a WebP data URI, shown only when WebGL 2 is not available. It is a 900×762 transparent cut-out of the finished dog: groomed apricot coat, closed smiling eyes, tongue out, red spotted bandana, with his paws on the bottom edge.
  - To regenerate it, run the finished page with `?state=groomed`, set the finished pose (happy eyes, bandana fully in), hide the table shadow and bubbles, render the main canvas on its transparent background, crop to the dog and export WebP with alpha.
  - Without it, leave the image out. The no-WebGL page must still work: tiled wall, table, bunting, heading, prices and form, with no dog.
- Set `window.__ready = true` at the end of start-up. It is only a hook for tests.

## 2. Concept

Muddy Paws is a neighbourhood groomer that takes the dogs other people apologise for. The first screen is the shop: a cobalt-blue glazed tile wall with sun falling through a window, a string of bandanas, and a steel table with Biscuit on it, "straight back from the Downs". Four things stand on the table: shampoo, a shower head, a yellow dryer and a slicker brush.

The signature interaction is the groom. Pick up a tool and it becomes your cursor. Shampoo builds real foam where you rub, the shower washes foam and mud away and leaves the coat dark and heavy, the dryer lifts it, and the brush straightens knots until it shines. The state of every patch of coat is stored in a texture in his rest pose, so mud and suds stay on the right hair when he moves. A step line under the heading says what to do next, based on measuring the coat. Biscuit reacts: his eyes follow the tool, he wags when brushed, his ears flap in the dryer, he sneezes if foam gets near his nose, and he shakes himself off after the rinse. When he is clean a bandana drops on, he smiles, and a polaroid slides in.

The rest of the page is useful: prices by dog size, how the day goes, and a booking form in which Biscuit turns into a groomed version of your dog.

The tone is warm, British and dry: "He'll shake first." The dog is the joke; the business is not.

## 3. Art direction

### CSS custom properties (exact)

```css
:root {
  --cobalt: #2747c9; --cobalt-2: #1d36a3; --cobalt-3: #16287a; --cobalt-l: #3558e0;
  --cream: #f7efe2; --apricot: #e3a05e; --peach: #ffcf9a; --ink: #1b1712; --ink-2: #4f463c; --ink-3: #8a7c6c;
  --serif: 'Fraunces', Georgia, serif; --sans: 'Figtree', ui-sans-serif, system-ui, sans-serif; --hand: 'Caveat', cursive;
  --ease: cubic-bezier(.2, .7, .1, 1); --gut: clamp(18px, 4vw, 64px);
}
```

### Fonts

- URL: `https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght,SOFT,WONK@9..144,400..900,0..100,0..1&family=Figtree:wght@400;500;600;700&family=Caveat:wght@500;700&display=swap`
- Fraunces is display type, always at its softest and, for big headings, with the wonky letterforms: `font-variation-settings: 'SOFT' 100, 'WONK' 1, 'opsz' 144`, weight 800. Its `em` is italic 700 in `--peach`. Smaller Fraunces (item names, day steps) uses weight 700 with `'WONK' 0, 'opsz' 48`.
- Figtree is body and UI. Caveat is handwriting: the polaroid, the size note, the preview's name tag and the "See you" message.

### Base styles

- `* { box-sizing: border-box }`. `html`: background `--cobalt`, `-webkit-text-size-adjust: 100%`. `body`: margin 0, `--cobalt`, `--cream` text, `400 17px/1.55 var(--sans)`, antialiased.
- `:focus-visible`: 3px solid `--peach`, offset 3px.
- `.tiles`, the CSS version of the wall (used under the WebGL wall, on the prices section and in the preview):

```css
.tiles { background:
    linear-gradient(rgba(255, 255, 255, .075) 1.5px, transparent 1.5px) 0 0 / 64px 64px,
    linear-gradient(90deg, rgba(255, 255, 255, .075) 1.5px, transparent 1.5px) 0 0 / 64px 64px,
    radial-gradient(90% 70% at 66% 38%, var(--cobalt-l), var(--cobalt) 55%, var(--cobalt-2)); }
```

### Key sizes

- Hero h1: `clamp(52px, 6vw, 100px)`, line-height .9, letter-spacing -.025em.
- Section h2 `.sec-h`: 800 `clamp(46px, 5.4vw, 88px)`/.92, letter-spacing -.02em; `em` is `--peach`, or `--cobalt` in the cream booking section.
- Eyebrow: 600 13px, .12em, uppercase, `--peach`. Labels `.lbl`: 700 13px, .08em, uppercase, `--ink-3`.
- Quote price: 800 38px, tabular numerals.

## 4. Page structure (in DOM order)

### 4.1 The stage `section.stage#top`

- `aria-label="Biscuit, a muddy cockapoo, sitting on a grooming table. Pick up the shampoo, shower, dryer or brush and groom him."`
- Relative, height `100vh` then `100svh`, min-height 600px, overflow hidden. JS sets two custom properties on it: `--ty` (the table top as a % of the height, default 82%) and `--px` (the dog's x, default 69%).
- Layers, back to front:

| element | z | what |
|---|---|---|
| `div.tiles` | – | absolute, inset 0; the wall until the WebGL one fades in |
| `canvas#bg` (`aria-hidden`) | 0 | the WebGL wall (5.9); no pointer events; opacity 0 → 1 over .9s with `.on` |
| `svg.bunting#bunting` (`aria-hidden`) | 1 | top left, full width, 240px high, overflow visible, no pointer events |
| `div.table` | 1 | from `top: var(--ty)`, full width, 22px, `linear-gradient(#f4f6f8, #bcc3cb 55%, #8d959e)`, shadow `0 14px 30px rgba(0,0,0,.35)`; `::after` continues 100vh below with `linear-gradient(var(--cobalt-3), #111e5c)` |
| `div.mat#mat` | 1 | 10px high, radius `6px 6px 0 0`, `linear-gradient(#5a5f66, #3d4146)`; JS places it under the dog |
| `canvas#gl` | 2 | the dog; transparent; `touch-action: pan-y`; no cursor while a tool is held |
| `img.poster` | 2 | fallback only (section 1) |
| `div.props` | 4 | the four tools |
| `div.copy` | 5 | the words |
| `figure.polaroid` | 6 | the photo |
| `header.top` | 10 | logo and nav |

**Header.** Absolute, flex, space-between, padding `18px var(--gut)`, no pointer events except on its children.
- `a.logo` (`href="#top"`, `aria-label="Muddy Paws, back to the top"`): a `--cream` pill, padding `8px 18px 8px 10px`, gap 10px, shadow `0 10px 30px rgba(10,20,70,.3)`. It holds a 30px paw icon and `<b>Muddy Paws</b>` (Fraunces 800 21px). Icon: `viewBox 0 0 30 30`, a `#2747c9` circle r 15, then in `#ffcf9a` a pad `ellipse cx=15 cy=18.6 rx=5.6 ry=4.7` and four toes of r 2.4 at (8.8,12), (12.8,8.8), (17.2,8.8), (21.2,12).
- `nav`: a pill with padding 5px, gap 4px, `rgba(247,239,226,.14)`, `backdrop-filter: blur(8px)`. Links are 15px weight 600, padding 9px 16px, radius 999px: "Prices" (`#prices`), "The day" (`#day`), and `a.bk-link` "Book a groom" (`#book`) in `--cream` with `--ink` text.

**Copy.** Left `--gut`, top 16vh, width `min(560px, 42vw)`. Parts with two versions hold `.before` and `.after` spans; `body.done` swaps them.
- Eyebrow: "Dog grooming · Kemptown, Brighton"
- h1 before: "Bring us the *muddy* one." After: "That's more *like it.*" (`em` does not wrap).
- p (18px, `rgba(247,239,226,.86)`, max-width 28em, margin-top 18px). Before: "This is Biscuit, straight back from the Downs. Pick something up off the table and get him clean." After: "Two washes, a shake, a blow-dry and a brush. That's Biscuit's morning. Yours could be next."
- `div.stepline#stepline` (`aria-live="polite"`): a pill, margin-top 22px, padding `9px 18px 9px 9px`, `rgba(10,20,70,.38)`, 15.5px weight 600. A 28px `--peach` circle `i#step-n` "1", then `span#step-t` "Pick up the shampoo and lather the mud.". Hidden when done.
- `div.finish` (shown when done; flex, gap 22px, wrap, margin-top 24px): `a.cta` (`#book`) "Book his next groom →", a 54px `--cream` pill that rises 2px on hover; and `button.again#again` "Muddy him up again", underlined text.

**The kit.** `div.props#props`, `role="toolbar"`, `aria-label="Grooming kit"`. Absolute at left `--gut`, top `--ty`, `translateY(-100%)`, so the tools stand on the table. Flex, align end, gap `clamp(12px, 2vw, 30px)`. Each is a `button.prop` with `aria-pressed`, `aria-label`, a `span` name tag and an SVG whose height is `var(--h)`. Copy these:

```html
<button class="prop" type="button" data-tool="1" style="--h:132px" aria-pressed="false" aria-label="Shampoo"><span>Shampoo</span>
  <svg viewBox="0 0 70 132"><path d="M30 6h14v10H30z" fill="#e8ecef"/><path d="M37 6V0h20v6" fill="none" stroke="#e8ecef" stroke-width="5" stroke-linecap="round"/><rect x="26" y="16" width="22" height="12" rx="3" fill="#cfd6dc"/><path d="M14 40c0-8 6-12 12-12h22c6 0 12 4 12 12v80a10 10 0 0 1-10 10H24a10 10 0 0 1-10-10z" fill="#3fbfae"/><path d="M20 44c0-6 4-9 9-9h3c-4 0-7 3-7 9v74c0 4-5 4-5 0z" fill="#fff" opacity=".35"/><rect x="20" y="60" width="34" height="46" rx="6" fill="#f7efe2"/><text x="37" y="77" text-anchor="middle" font-family="Fraunces,serif" font-weight="800" font-size="9" fill="#1b1712">MUDDY</text><text x="37" y="87" text-anchor="middle" font-family="Fraunces,serif" font-weight="800" font-size="9" fill="#1b1712">PAWS</text><text x="37" y="99" text-anchor="middle" font-family="Figtree,sans-serif" font-weight="600" font-size="6" fill="#4f463c">oatmeal</text></svg></button>
<button class="prop" type="button" data-tool="2" style="--h:126px" aria-pressed="false" aria-label="Shower"><span>Shower</span>
  <svg viewBox="0 0 90 126"><path d="M40 52c-8 20-30 22-30 46 0 16 14 24 34 24h40" fill="none" stroke="#9aa3ad" stroke-width="7" stroke-linecap="round"/><path d="M40 52c-8 20-30 22-30 46 0 16 14 24 34 24h40" fill="none" stroke="#dfe4ea" stroke-width="3" stroke-linecap="round" stroke-dasharray="2 5"/><rect x="34" y="20" width="12" height="40" rx="6" fill="#c9d0d7"/><circle cx="40" cy="20" r="19" fill="#dfe4ea"/><circle cx="40" cy="20" r="15" fill="#b9c1c9"/><g fill="#7d8790"><circle cx="34" cy="15" r="1.6"/><circle cx="40" cy="13" r="1.6"/><circle cx="46" cy="15" r="1.6"/><circle cx="33" cy="22" r="1.6"/><circle cx="40" cy="20" r="1.6"/><circle cx="47" cy="22" r="1.6"/><circle cx="36" cy="28" r="1.6"/><circle cx="44" cy="28" r="1.6"/></g><path d="M28 10a15 15 0 0 1 10-6" stroke="#fff" stroke-width="2.5" fill="none" opacity=".7" stroke-linecap="round"/></svg></button>
<button class="prop" type="button" data-tool="3" style="--h:108px" aria-pressed="false" aria-label="Dryer"><span>Dryer</span>
  <svg viewBox="0 0 120 108"><path d="M58 52l-8 50h18l6-50z" fill="#e8b84a"/><path d="M16 36c0-16 12-28 28-28h34l30 10v32l-30 10H44C28 60 16 50 16 36z" fill="#ffd067"/><path d="M108 18v32l8 2V16z" fill="#2c2620"/><circle cx="42" cy="34" r="16" fill="#f0bb43"/><circle cx="42" cy="34" r="9" fill="#2c2620"/><path d="M24 26a22 22 0 0 1 14-14" stroke="#fff" stroke-width="3" fill="none" opacity=".6" stroke-linecap="round"/><rect x="56" y="64" width="10" height="5" rx="2" fill="#2c2620"/></svg></button>
<button class="prop" type="button" data-tool="0" style="--h:96px" aria-pressed="false" aria-label="Brush"><span>Brush</span>
  <svg viewBox="0 0 120 96"><path d="M54 54l52 34" stroke="#9a6a3f" stroke-width="11" stroke-linecap="round"/><path d="M58 56l44 29" stroke="#c48b55" stroke-width="4" stroke-linecap="round" opacity=".6"/><rect x="6" y="20" width="62" height="34" rx="8" fill="#c48b55"/><rect x="10" y="24" width="54" height="26" rx="5" fill="#2c2620"/><g stroke="#dfe4ea" stroke-width="1.6"><path d="M15 27v20M20 27v20M25 27v20M30 27v20M35 27v20M40 27v20M45 27v20M50 27v20M55 27v20M60 27v20"/></g></svg></button>
```

- The SVGs have `drop-shadow(0 10px 10px rgba(0,0,0,.3))`. The tag is a `--cream` label 10px above the tool, 700 13px, hidden unless hovered, keyboard-focused or `.next`.
- Hover: `translateY(-10px) rotate(-3deg)` over .45s `--ease`. `.next` (the tool the step line asks for) bobs 8px, 1.6s ease-in-out, for ever. `aria-pressed="true"`: opacity .2, no transform or animation, no tag, because the tool is in your hand. When done, the whole kit fades out over .6s.

**Polaroid.** `figure.polaroid` (`aria-hidden`): right `calc(var(--gut) * .6)`, top 13vh, 210px wide, padding `11px 11px 14px`, `#fbfaf7`, shadow `0 30px 70px rgba(5,10,40,.5)`. It holds a square `img#pol-img`, `<b>Biscuit, after</b>` (Caveat 700 26px) and `small#pol-date` (Caveat 500 17px, `--ink-3`). Parked at `translateY(calc(-100% - 30vh)) rotate(8deg)`; with `body.done` and `.ready` it drops to `translateY(0) rotate(5deg)` over 1.2s `cubic-bezier(.2, 1.3, .4, 1)`.

### 4.2 Tool cursor (after the stage)

`<div class="cursor" aria-hidden="true"><div class="ring"></div><div class="tool"></div></div>`. Fixed at 0/0, z-index 30, no pointer events, opacity 0 → 1 (.15s) only with `body.holding.onstage`. `.ring` is a 2px dashed `rgba(247,239,226,.55)` circle centred on the pointer, showing the tool's reach. `.tool` holds a copy of the tool's SVG. While `.working`, the SVG shakes ±1.5px/1px every .09s.

### 4.3 Prices and the day `section.prices.tiles#prices`

- Padding `clamp(90px, 14vh, 150px) var(--gut) clamp(80px, 12vh, 130px)`. Grid `minmax(0, 1.15fr) minmax(0, 1fr)`, gap `clamp(30px, 6vw, 100px)`.
- **Left.** h2 "Priced by the size<br>of the *dog*". p (`rgba(247,239,226,.82)`, max-width 34em): "A Newfoundland takes longer than a Westie. Every groom includes nails, ears and a bandana, whether they want one or not."
  - `.card`: a clipboard. `--cream`, `--ink` text, radius 6px, padding `44px 32px 26px`, margin-top 50px, `rotate(-1.2deg)`, shadow `0 30px 70px rgba(5,10,40,.4)`. `::before` is the metal clip: 70×34px, centred, top -18px, `linear-gradient(#dfe4ea, #9aa3ad)`.
  - `.sizes` (`role="group"`, `aria-label="Dog size"`): four `aria-pressed` pill buttons, "Small", "Medium" (pressed), "Large", "Giant"; 38px high, 700 14px, pressed = `--ink` with `--cream` text.
  - `p.size-note` (Caveat 500 22px, `--ink-3`): `{name}: {examples}`.
  - `ul.items`: per item a grid `auto 1fr auto` with a dashed top border: `b` name (Fraunces 24px), `i` dotted leader, `strong` price (Fraunces 800 25px), and a full-width `span` note (15px, `--ink-3`).
- **Right, `#day`.** h2 "How the *day* goes". `ul.day`: each `li` has 76px left padding, its `data-t` time in `--peach` at the left, and an 8px `--peach` dot with a 4px pale ring at 58px.

| time | title | text |
|---|---|---|
| 09:00 | Drop off | A chat about the coat, any sore spots, and how short is too short. |
| 09:20 | Bath | Two washes in warm water with oatmeal shampoo, then a conditioner and a rinse. |
| 10:15 | Shake, dry, brush out | He'll shake first. Then a low-heat dryer and a slicker brush, knot by knot. We never shave out mats without asking you. |
| 11:00 | The cut | Scissors and clippers, nails and ears, then the bandana. We send you a photo. |
| 12:30 | Pick up | Usually. Big double coats take until about two. |

**Data (verbatim).** Coat vectors are curl, length, frizz, fluff.

```js
const SIZES = [{ n: 'Small', eg: 'Westies, dachshunds, Yorkies', k: 0.72 }, { n: 'Medium', eg: 'spaniels, cockapoos, collies', k: 0.84 }, { n: 'Large', eg: 'labradors, goldens, doodles', k: 0.95 }, { n: 'Giant', eg: 'Newfies, Bernese, St Bernards', k: 1.04 }];
const MENU = [
  { n: 'Full groom', note: 'Bath, dry, brush out, cut, nails and ears', p: [48, 58, 72, 95] },
  { n: 'Bath and brush out', note: 'For coats that only need a wash and a tidy', p: [34, 42, 52, 70] },
  { n: "Puppy's first groom", note: 'Under six months: short, gentle, lots of treats', p: [28, 28, 32, 36] },
  { n: 'Hand strip', note: 'Wire coats, done by hand, the slow way', p: [55, 65, 80, 95] },
  { n: 'Deshed', note: 'Double coats, with an undercoat rake', p: [40, 50, 62, 80] },
];
// coat: curl, length, frizz, fluff
const COATS = [
  { n: 'Curly', coat: [1, 1, 0, 1], add: 8 }, { n: 'Smooth', coat: [0.15, 0.36, 0, 0.25], add: 0 }, { n: 'Wire', coat: [0.55, 0.62, 1.3, 0.55], add: 4 },
  { n: 'Double', coat: [0.35, 1.3, 0.2, 1.4], add: 6 }, { n: 'Long and silky', coat: [0.25, 1.55, 0, 0.45], add: 6 },
];
const COLS = [
  { n: 'Apricot', root: '#8a5530', mid: '#d99752', tip: '#f6d09a' }, { n: 'Cream', root: '#b09068', mid: '#ecd8b8', tip: '#fbf2e2' }, { n: 'Chocolate', root: '#2e1a10', mid: '#5e3620', tip: '#8a5a3a' },
  { n: 'Black', root: '#0c0b0b', mid: '#1f1d1c', tip: '#3a3634' }, { n: 'Red', root: '#5a2010', mid: '#a24a22', tip: '#d27b44' }, { n: 'Grey', root: '#3d3d40', mid: '#8b8b90', tip: '#cfcfd2' },
];
```

The price list also always ends with "Nail trim", £12, "Walk in, Tuesday to Saturday".

### 4.4 Booking `section.book#book`

- `--cream`, `--ink` text, padding `clamp(90px, 14vh, 150px) var(--gut)`. h2 "Make him look like *your* dog". p (`--ink-2`): "Tell us about yours and Biscuit changes to match, with the price beside him. Then pick a morning."
- `.bk`: two equal columns, gap `clamp(30px, 5vw, 80px)`, margin-top 50px.
- **Preview** (sticky, top 24px, radius 28px, `--cobalt`, overflow hidden): a `.tiles` layer; `.ptable`, the bottom 14% (`linear-gradient(#f4f6f8, #bcc3cb 7%, #8d959e 12%, var(--cobalt-3) 12.5%, #111e5c)`); `canvas#pv` 720×720, square, `role="img"`, `aria-label="A preview of your dog, groomed"`; `div.tag#pv-name` top left (`--cream` pill, Caveat 700 26px, ellipsis, max-width `calc(100% - 200px)`), "Biscuit"; `div.quote` top right (`--ink`, radius 16px, `aria-live="polite"`) with `b#q-price` "£66" and `span#q-line` "Full groom".
- **Form** `#form` (`novalidate`), in order:
  1. "Your dog's name": input `dog`, placeholder "Biscuit", maxlength 18
  2. "Coat": radio chips from COATS (Curly checked)
  3. "Colour": radio chips from COLS (Apricot checked), each with a 16px swatch `linear-gradient(135deg, tip, mid 55%, root)`
  4. "Size": radio chips (Medium checked)
  5. "Groom": a select from MENU
  6. "Morning": radio chips for the next four open days from tomorrow. Open is Tuesday to Saturday (`getDay()` 2–6), except 25 and 26 December and 1 January. Value `YYYY-M-D`; label `toLocaleDateString('en-GB', { weekday: 'short', day: 'numeric', month: 'short' })`; first checked.
  7. "Your name" (`autocomplete="name"`) and "Mobile" (`type="tel"`, `autocomplete="tel"`), side by side
  8. `button.submit` "Book it in": full width, 58px pill, `--cobalt`, white 700 17px, darkens to `--cobalt-2` and rises 2px on hover
- Chips: hidden radios with labels as white pills, 1.5px `rgba(27,23,18,.18)` border, padding 10px 16px, 15.5px weight 600; checked = `--ink` with `--cream`; focus-visible = 3px `--cobalt` outline. The groups are `role="radiogroup"` with `aria-labelledby`. Fields are 54px high, radius 14px, white, the same border, `--cobalt` border on focus.
- `div.sent` (`aria-live="polite"`), shown after submit in place of the form: `--cobalt`, `--cream`, radius 18px, padding 22px, with `b#sent-h`, `span#sent-t` and `small` "This is a sample site, so nothing was sent."

### 4.5 Footer

- `--ink`, `rgba(247,239,226,.7)`, 14.5px, padding `54px var(--gut) 40px`. Row: "**Muddy Paws**<br>14 St George's Road, Kemptown, Brighton · Tuesday to Saturday" and "No sedation, no cages, no rush."
- Fine print (12.5px, 45% cream, max-width 760px): "Muddy Paws is a sample business made up by Emp0 to show what a groomer's website can do. Biscuit isn't a real dog, sadly, and the address and prices are invented."

## 5. Canvas and WebGL spec

### 5.1 The idea

Biscuit is not a 3D model. He is a flat, front-on silhouette made of 16 ellipses and capsules in "dog space" (his paws at y 0, the top of his head near 0.84, x from about -0.4 to 0.4). Tens of thousands of hair ribbons grow out of that shape, with a pseudo-3D normal for each body part so they light like rounded lumps. Each strand belongs to one of six parts, and the parts move as 2D transforms.

A pair of 256×224 half-float textures holds the state of the coat **in the rest pose**:

- texture A: `x` = inside-the-dog mask, `y` unused, `z` = tangle, `w` = mud
- texture B: `x` = wet, `y` = suds, `z` = groom, `w` = lift

They cover x -0.62…0.62, y -0.08…1.00. Tools paint into these textures; the hair, foam and step line only read them.

The shader blocks below are cut straight out of JavaScript template strings, so some start with `fragmentShader:` or end in a backtick and `});`. That is only the end of the string and the material call.

### 5.2 Shape data and helpers (verbatim)

```js
const PIVOTS = [[0, 0.22], [0, 0.05], [0, 0.5], [-0.125, 0.73], [0.125, 0.73], [0.2, 0.09]];
const E = (part, cx, cy, rx, ry, flow, len, z, tint = 0) => ({ kind: 'e', part, c: [cx, cy], r: [rx, ry], flow, len, z, tint });
const C = (part, ax, ay, bx, by, r, flow, len, z, tint = 0) => ({ kind: 'c', part, a: [ax, ay], b: [bx, by], r, flow, len, z, tint });
const SHAPES = [
  C(5, 0.2, 0.085, 0.36, 0.2, 0.032, 'tail', 0.085, 0.00, 0.05),
  E(0, 0, 0.24, 0.225, 0.19, 'body', 0.07, 0.10),
  E(0, -0.185, 0.12, 0.09, 0.11, 'haunch', 0.065, 0.12),
  E(0, 0.185, 0.12, 0.09, 0.11, 'haunch', 0.065, 0.12),
  E(0, -0.215, 0.028, 0.062, 0.03, 'paw', 0.03, 0.13, 0.12),
  E(0, 0.215, 0.028, 0.062, 0.03, 'paw', 0.03, 0.13, 0.12),
  E(0, 0, 0.42, 0.15, 0.13, 'chest', 0.085, 0.20, 0.06),
  C(1, -0.072, 0.33, -0.075, 0.045, 0.044, 'leg', 0.045, 0.25),
  C(1, 0.072, 0.33, 0.075, 0.045, 0.044, 'leg', 0.045, 0.25),
  E(1, -0.08, 0.026, 0.052, 0.03, 'paw', 0.028, 0.27, 0.12),
  E(1, 0.08, 0.026, 0.052, 0.03, 'paw', 0.028, 0.27, 0.12),
  C(3, -0.125, 0.73, -0.185, 0.48, 0.062, 'ear', 0.085, 0.27, -0.06),
  C(4, 0.125, 0.73, 0.185, 0.48, 0.062, 'ear', 0.085, 0.27, -0.06),
  E(2, 0, 0.655, 0.162, 0.152, 'head', 0.05, 0.30),
  E(2, 0, 0.79, 0.1, 0.05, 'top', 0.06, 0.31),
  E(2, 0, 0.583, 0.078, 0.058, 'muzzle', 0.022, 0.34, 0.1),
];
const FACE = { eyes: [[-0.062, 0.662], [0.062, 0.662]], eyeR: 0.027, nose: [0, 0.607] };

const smin = (a, b, k) => { const h = Math.max(k - Math.abs(a - b), 0) / k; return Math.min(a, b) - h * h * k * 0.25; };
function shapeD(s, x, y) {
  if (s.kind === 'e') { const qx = (x - s.c[0]) / s.r[0], qy = (y - s.c[1]) / s.r[1]; return (Math.hypot(qx, qy) - 1) * Math.min(s.r[0], s.r[1]); }
  const [ax, ay] = s.a, [bx, by] = s.b, px = x - ax, py = y - ay, dx = bx - ax, dy = by - ay, h = Math.max(0, Math.min(1, (px * dx + py * dy) / (dx * dx + dy * dy)));
  return Math.hypot(px - dx * h, py - dy * h) - s.r;
}
function shapeNormal(s, x, y) { // a pseudo-3D normal: each part is a rounded lump
  let qx, qy;
  if (s.kind === 'e') { qx = (x - s.c[0]) / s.r[0]; qy = (y - s.c[1]) / s.r[1]; }
  else { const [ax, ay] = s.a, [bx, by] = s.b, px = x - ax, py = y - ay, dx = bx - ax, dy = by - ay, h = Math.max(0, Math.min(1, (px * dx + py * dy) / (dx * dx + dy * dy))); qx = (px - dx * h) / s.r; qy = (py - dy * h) / s.r; }
  const l = Math.hypot(qx, qy), k = Math.min(0.96, l) / (l || 1); return [qx * k * 0.95, qy * k * 0.95];
}
function flowAt(s, x, y) {
  const nrm = (a, b) => { const l = Math.hypot(a, b) || 1; return [a / l, b / l]; };
  switch (s.flow) {
    case 'head': { const [a, b] = nrm(x, y - 0.64); return nrm(a, b - 0.7); }
    case 'top': { const [a, b] = nrm(x, y - 0.7); return nrm(a, b + 0.2); }
    case 'muzzle': { const [a, b] = nrm(x, y - 0.6); return nrm(a, b - 0.4); }
    case 'ear': return nrm(Math.sign(x) * 0.18, -1);
    case 'chest': return nrm(x * 2.2, -1);
    case 'body': return nrm(x * 1.6, -1);
    case 'haunch': return nrm(Math.sign(x) * 0.5, -1);
    case 'leg': return [Math.sign(x) * 0.08, -1];
    case 'paw': return nrm(Math.sign(x) * 0.9, -0.25);
    case 'tail': return nrm(0.6, 0.55);
  }
  return [0, -1];
}
function sdf(x, y) { let d = 1e9; for (const s of SHAPES) d = smin(d, shapeD(s, x, y), 0.03); return d; }
```

GLSL noise used by the coat shaders:

```glsl
float h12(vec2 p){ vec3 p3 = fract(vec3(p.xyx) * 0.1031); p3 += dot(p3, p3.yzx + 33.33); return fract((p3.x + p3.y) * p3.z); }
float vn(vec2 p){ vec2 i = floor(p), f = fract(p); f = f * f * (3.0 - 2.0 * f);
  return mix(mix(h12(i), h12(i + vec2(1, 0)), f.x), mix(h12(i + vec2(0, 1)), h12(i + vec2(1, 1)), f.x), f.y); }
float fbm(vec2 p){ return 0.5 * vn(p) + 0.25 * vn(p * 2.03) + 0.125 * vn(p * 4.07) + 0.0625 * vn(p * 8.1); }
```

and the state lookup: `vec2 sUv(vec2 p){ return vec2((p.x - -0.62) / 1.24, (p.y - (-0.08)) / 1.08); }`

### 5.3 The coat state

- Two render targets, 256×224, `count: 2` (two attachments), `HalfFloatType`, linear filtering, no depth. A fullscreen quad reads one and writes the other, then they swap.
- A mask texture of the same size is filled on the CPU: 255 where `sdf(x, y) < 0.012`, else 0, linear filtering.
- **Starting coat**: muddy legs and paws, splashes, and one splat on the ear at the right of the screen. `uSeed` is 3.7. `uGroomed` = 1 gives a finished coat instead.

```glsl
void main(){
  vec2 p = vec2(mix(-0.62, 0.62, vUv.x), mix(-0.08, 1.00, vUv.y));
  float tangle = clamp(0.55 + 0.7 * (fbm(p * 9.0 + uSeed) - 0.45), 0.2, 1.0);
  float mud = smoothstep(0.32, 0.1, p.y + (fbm(p * 14.0 + uSeed) - 0.5) * 0.2);           // legs and paws
  mud = max(mud, smoothstep(0.62, 0.7, fbm(p * 7.0 + 11.0 + uSeed) + 0.18 * smoothstep(0.5, 0.2, p.y)));
  for (int i = 0; i < 7; i++) { vec2 c = vec2(h12(vec2(float(i), uSeed)) - 0.5, h12(vec2(uSeed, float(i) * 1.7)) * 0.75) * vec2(0.6, 1.0); float r = 0.015 + 0.035 * h12(vec2(float(i) * 3.1, 2.0)); mud = max(mud, smoothstep(r, r * 0.3, length(p - c) + (fbm(p * 60.0 + float(i)) - 0.5) * 0.02)); }
  mud = max(mud, smoothstep(0.05, 0.0, length((p - vec2(0.16, 0.58)) * vec2(1.0, 0.6)) - 0.03 + (fbm(p * 40.0) - 0.5) * 0.03)); // a splat on his right ear
  float inside = texture(tMask, vUv).r;
  if (uGroomed > 0.5) { oA = vec4(inside, 0.0, 0.08, 0.0); oB = vec4(0.0, 0.0, 1.0, 0.55); return; }
  oA = vec4(inside, 0.0, tangle, min(1.0, mud * 1.1));
  oB = vec4(mud * 0.2, 0.0, 0.0, 0.0);
}` });
```

(The two outputs are `layout(location = 0) out vec4 oA; layout(location = 1) out vec4 oB;`, GLSL 3.)

- **Tool step.** Uniforms: `uA` → `uB` is the stroke since the last frame in rest space, `uR` the radius, `uDt` seconds, `uMove` the stroke length, `uWetMul` a one-off multiplier, and `uTool`: -1 none, 0 brush, 1 shampoo, 2 shower, 3 dryer, 4 the finishing touches everywhere at once.

```glsl
void main(){
  vec4 A = texture(tA, vUv), B = texture(tB, vUv);
  vec2 p = vec2(mix(-0.62, 0.62, vUv.x), mix(-0.08, 1.00, vUv.y));
  vec2 ab = uB - uA; float L = length(ab);
  float t = L > 1e-5 ? clamp(dot(p - uA, ab) / (L * L), 0.0, 1.0) : 0.0;
  float d = length(p - (uA + ab * t));
  float fall = uTool >= 0.0 ? smoothstep(uR, uR * 0.2, d) : 0.0;
  float speed = uMove / max(uDt, 1e-3);                              // world units a second; rates are tuned per 60th of a second
  float k = fall * clamp(speed * 1.17, 0.0, 1.0) * uDt * 60.0;
  float tangle = A.z, mud = A.w, wet = B.x, suds = B.y, groom = B.z, lift = B.w;
  if (uTool > -0.5 && uTool < 0.5) {
    tangle = max(0.0, tangle - 0.2 * k * (1.0 - 0.5 * mud) * (1.0 - 0.4 * wet));
    groom = min(1.0, groom + 0.1 * k * (1.0 - wet));
    lift = min(1.0, lift + 0.03 * k * (1.0 - wet));
    mud = max(0.0, mud - 0.02 * k);
  } else if (uTool > 0.5 && uTool < 1.5) {
    suds = min(1.0, suds + 0.45 * fall * clamp(speed * 1.5 + 0.2, 0.0, 1.0) * uDt * 60.0);
    wet = max(wet, min(1.0, suds * 0.9 + 0.2 * fall));
  } else if (uTool > 1.5 && uTool < 2.5) {
    float r = fall * uDt;
    suds = max(0.0, suds - 6.0 * r);
    wet = min(1.0, wet + 2.5 * r);
    mud = max(0.0, mud - 0.25 * r);
    lift = max(0.0, lift - 2.0 * r);
  } else if (uTool > 2.5 && uTool < 3.5) {
    wet = max(0.0, wet - 1.9 * fall * uDt);
    lift = min(1.0, lift + 1.7 * fall * uDt * (1.0 - wet));
    groom = min(1.0, groom + 0.3 * fall * uDt * (1.0 - wet));
    suds = max(0.0, suds - 2.0 * fall * uDt);
  } else if (uTool > 3.5) {                                            // the finishing touches: all of him, at once
    float f = 1.0 - exp(-uDt * 3.0) * 1.0; f = clamp(f, 0.0, 1.0);
    tangle = mix(tangle, 0.08, f); mud = mix(mud, 0.0, f); wet = mix(wet, 0.0, f); suds = mix(suds, 0.0, f); groom = mix(groom, 1.0, f); lift = mix(lift, 0.55, f);
  }
  mud = max(0.0, mud - suds * uDt * 0.5);
  wet *= uWetMul;
  oA = vec4(A.x, A.y, tangle, mud);
  oB = vec4(wet, suds, groom, lift);
}` });
```

The rules this encodes: brushing works best on dry, clean hair; shampoo needs rubbing, while water and air work when held still; drying only lifts hair that is nearly dry; and suds dissolve mud by themselves, so lather first and rinse second.

- **Measuring.** `measure()` copies each texture into a 32×28 half-float target, reads it back, and returns the mask-weighted mean of tangle, mud, wet, suds, groom and lift.

### 5.4 The hair

- Strand geometry: a ribbon with 7 segments; vertex `position = (t, ±1, 0)` with t from 0 to 1. `InstancedBufferGeometry`, one instance per strand. The default count is in section 9; `?n=` overrides it.
- Placement uses one Park–Miller generator, `sd = 4242; r = () => (sd = sd * 16807 % 2147483647) / 2147483647`. For each strand:
  1. Try `x = (r() - 0.5) * 0.84`, `y = r() * 0.86` until `sdf(x, y) <= 0`.
  2. Owner: start with the shape with the smallest `shapeD - z * 0.04`, then let any shape with `shapeD < 0.004` and `z >= owner.z` take it, so the front part wins.
  3. Direction from `flowAt`, normal from `shapeNormal`, length from the shape.
  4. Shorten near the eyes: within `eyeR * 2.2`, multiply by `0.25 + 0.75 * max(0, (d - eyeR) / (eyeR * 1.2))`. Within 0.04 of the nose, multiply by `0.3 + 0.7 * d / 0.04`.
  5. Attributes: `aRoot` (x, y), `aDir`, `aNrm`, `aInfo` = (part, length, `z + r() * 0.012`, tint), `aRnd` = four more randoms.
- Uniforms: `uWidth` 0.0021 (wider when the coat is thinned, section 9), `uLenK` 1, `uLight` = normalize(-0.5, 0.62, 0.62), the palette `uRoot/uMid/uTip/uMud` as `THREE.Color`s (so they are linear), `uShake` 0, `uCoat` = (curl, length, frizz, fluff), `uP` = six `mat3` part transforms, and `tA`, `tB`. Material: GLSL 3 `ShaderMaterial`, double-sided, opaque, depth-tested. `frustumCulled = false`.
- Vertex shader (put the noise functions and `sUv` from 5.2 after these declarations):

```glsl
in vec2 aRoot, aDir, aNrm; in vec4 aInfo, aRnd;
uniform sampler2D tA, tB; uniform mat3 uP[6]; uniform float uWidth, uLenK, uShake; uniform vec4 uCoat;
out float vT; out vec3 vTan; out vec3 vN; out vec4 vSt; out float vGroom; out vec4 vR; out float vTint;
void main(){
  float t = position.x, side = position.y;
  vec4 A = texture(tA, sUv(aRoot)), B = texture(tB, sUv(aRoot));
  float tangle = A.z, mud = A.w, wet = B.x, suds = B.y, groom = B.z, lift = clamp(B.w + uShake * 0.8, 0.0, 1.5);
  float jit = ((aRnd.x - 0.5) * (0.25 + 1.5 * tangle) * (1.0 - 0.45 * groom) + (aRnd.x - 0.5) * 0.5 * groom * (0.2 + 0.8 * uCoat.x)) * (1.0 + uCoat.z);
  vec2 d = mat2(cos(jit), -sin(jit), sin(jit), cos(jit)) * aDir;
  vec2 nrm2 = aNrm + 1e-4;
  d = normalize(mix(d, normalize(nrm2 * 1.6 + d * 0.4), clamp(0.55 * lift, 0.0, 0.8)));
  vec2 n = vec2(-d.y, d.x);
  float len = aInfo.y * uLenK * uCoat.y * (0.7 + 0.55 * aRnd.y) * (1.0 - 0.5 * wet) * (1.0 + 0.5 * lift * uCoat.w) * (1.0 + 0.15 * groom) * (1.0 - 0.3 * suds);
  float amp = len * (0.1 + 0.42 * tangle + 0.12 * groom) * (1.0 - 0.3 * groom) * (1.0 - 0.6 * wet) * uCoat.x;
  float fr = 4.0 + 5.0 * tangle + aRnd.w * 2.0, ph = aRnd.z * 6.2832;
  // clumps: neighbouring hairs gather into curls, tighter when wet or knotted
  vec2 cell = floor(aRoot / 0.018); vec2 cc = (cell + 0.5 + (vec2(h12(cell), h12(cell + 7.1)) - 0.5) * 0.6) * 0.018;
  float clump = clamp(0.3 + 0.4 * tangle + 0.55 * wet + 0.25 * mud - 0.45 * groom + 0.35 * suds, 0.0, 0.92);
  vec2 P[2]; float ts[2]; ts[0] = t; ts[1] = min(1.0, t + 0.05);
  for (int k = 0; k < 2; k++) {
    float u = ts[k];
    vec2 q = aRoot + d * len * u + n * amp * sin(u * fr + ph) * u;
    q.y -= len * u * u * (0.12 + 0.45 * wet) * (1.0 - 0.6 * min(lift, 1.0));    // gravity
    vec2 lockTip = cc + d * len;
    P[k] = mix(q, mix(aRoot, lockTip, u), clump * pow(u, 1.5));
  }
  vec2 tan2 = normalize(P[1] - P[0] + 1e-6); if (t >= 0.999) tan2 = normalize(P[0] - (aRoot + d * len * 0.95) + 1e-6);
  vec2 sn = vec2(-tan2.y, tan2.x);
  float w = uWidth * (1.0 - 0.92 * t) * (0.8 + 0.4 * aRnd.w) * (1.0 + 0.4 * lift) * (1.0 - 0.25 * groom) * (1.0 + 0.8 * suds);
  vec2 rest = P[0] + sn * side * w;
  int part = int(aInfo.x + 0.5);
  vec3 wp = uP[part] * vec3(rest, 1.0);
  float z = aInfo.z + t * 0.015 + aRnd.w * 0.004;
  vT = t; vTint = aInfo.w;
  mat2 R = mat2(uP[part][0].xy, uP[part][1].xy);
  vec2 tw = normalize(R * tan2);
  vN = normalize(vec3(R * aNrm, sqrt(max(0.02, 1.0 - dot(aNrm, aNrm)))));
  vTan = normalize(vec3(tw, (0.6 + 0.4 * lift) * (1.0 - 0.6 * groom) * cos(t * 2.8 + 0.2) + (aRnd.z - 0.5) * 0.3));
  vSt = vec4(tangle, mud, wet, suds); vGroom = groom; vR = aRnd;
  wp.y = max(wp.y, -0.014 + 0.006 * aRnd.z);
  gl_Position = projectionMatrix * viewMatrix * vec4(wp.xy, z, 1.0);
}`,
```

- Fragment shader: a two-lobe Kajiya–Kay hair model with mud, wet and foam tints. It does its own tone curve and gamma.

```glsl
in float vT; in vec3 vTan; in vec3 vN; in vec4 vSt; in float vGroom; in vec4 vR; in float vTint;
uniform vec3 uLight, uRoot, uMid, uTip, uMud;
out vec4 oC;
void main(){
  float tangle = vSt.x, mud = vSt.y, wet = vSt.z, groom = vGroom;
  vec3 T = normalize(vTan), V = vec3(0.0, 0.0, 1.0), L = normalize(uLight), H = normalize(L + V), N = normalize(vN);
  vec3 col = mix(uRoot, uMid, smoothstep(0.0, 0.5, vT));
  col = mix(col, uTip, smoothstep(0.5, 1.0, vT) * mix(1.0, 0.75, groom));
  col = mix(col, uMid * 1.08, groom * (1.0 - vT) * 0.45);
  col *= 0.84 + 0.32 * vR.y; col = mix(col, col * vec3(1.05, 0.98, 0.9), vR.x);
  col *= 1.0 + vTint;
  float m = mud * smoothstep(-0.25, 0.45, vT + (vR.w - 0.5) * 0.5);
  col = mix(col, mix(uMud * 0.7, vec3(0.36, 0.25, 0.15), smoothstep(0.45, 0.9, vR.z) * (1.0 - wet)), m * 0.96);
  col *= mix(1.0, 0.56, wet);
  float sd = smoothstep(0.08, 0.45, vSt.w);
  col = mix(col, vec3(0.93, 0.93, 0.95), sd * 0.3 * vT);
  float dTL = dot(T, L), diff = sqrt(max(0.0, 1.0 - dTL * dTL));
  vec3 T1 = normalize(T + N * (0.12 - 0.24 * vR.x * (1.0 - 0.7 * groom))), T2 = normalize(T - N * 0.25);
  float s1 = pow(sqrt(max(0.0, 1.0 - pow(dot(T1, H), 2.0))), mix(18.0, 90.0, groom));
  float s2 = pow(sqrt(max(0.0, 1.0 - pow(dot(T2, H), 2.0))), mix(8.0, 24.0, groom));
  float specK = (mix(0.12, 0.55, groom) * (1.0 - 0.6 * m) + 0.55 * wet + 0.35 * m) * (0.55 + 0.45 * (1.0 - tangle)) * (1.0 - 0.7 * sd);
  float body = clamp(dot(N, L) * 0.7 + 0.42, 0.18, 1.12);
  float ao = mix(mix(0.2, 0.6, max(groom * (1.0 - wet), sd * 0.8)), 1.0, pow(vT, 0.6)) * (1.0 - 0.2 * tangle * (1.0 - vT));
  vec3 c = col * (0.24 + 0.8 * diff) * body * ao + vec3(1.0, 0.95, 0.88) * s1 * specK * ao * body + col * s2 * specK * 0.8 * ao;
  c = c / (1.0 + c * 0.35);
  oC = vec4(pow(max(c, 0.0), vec3(1.0 / 2.2)), 1.0);
}`,
```

- The hero palette is Apricot plus mud `#3a281b`, with coat vector (1, 1, 0, 1).

### 5.5 Foam

- 3400 instanced quads on the same generator. Position: the same box, until `sdf <= 0.03`; owner: the front shape with `shapeD < 0.03`, or shape 1. `aInfo` = (part, `owner.z + 0.04 + r() * 0.01`, r(), r()). Each bubble grows out of the suds value beneath it, with its own threshold:

```js
vertexShader: /* glsl */`precision highp float; in vec2 aRoot; in vec4 aInfo; uniform sampler2D tB; uniform mat3 uP[6]; out vec2 vQ; out float vS;
  // sUv() from 5.2 goes here
  void main(){
    float suds = texture(tB, sUv(aRoot)).y;
    float s = smoothstep(0.1 + 0.45 * aInfo.w, 0.35 + 0.6 * aInfo.w, suds);
    float rad = s * (0.007 + 0.017 * aInfo.z * aInfo.z + 0.004 * aInfo.w);
    int part = int(aInfo.x + 0.5);
    vec3 wp = uP[part] * vec3(aRoot, 1.0);
    vQ = position.xy * 2.0; vS = s;
    gl_Position = projectionMatrix * viewMatrix * vec4(wp.xy + position.xy * rad * 2.0, aInfo.y + aInfo.z * 0.02, 1.0);
  }`,
fragmentShader: /* glsl */`precision highp float; in vec2 vQ; in float vS; uniform vec3 uLight; out vec4 oC;
  void main(){
    float d2 = dot(vQ, vQ); if (d2 > 1.0 || vS < 0.01) discard;
    vec3 n = vec3(vQ, sqrt(1.0 - d2));
    float dif = 0.62 + 0.38 * max(0.0, dot(n, normalize(uLight)));
    float rim = smoothstep(0.55, 1.0, d2);
    vec3 c = vec3(0.95, 0.96, 0.99) * dif;
    c = mix(c, vec3(0.78, 0.82, 0.92), rim * 0.55);
    c += vec3(1.0) * smoothstep(0.08, 0.0, length(vQ - vec2(-0.35, 0.4))) * 0.6;
    oC = vec4(pow(c, vec3(1.0 / 2.2)), 1.0);
  }` });
```

### 5.6 The face and the bandana

A group of transparent planes with `depthWrite: false`, placed on the head and moved by its matrix. All use a plain vertex shader with `vUv = uv * 2.0 - 1.0`.

- **Eyes**: two planes of side 0.054 at (±0.062, 0.662), z 0.6. Uniforms `uLook` (vec2), `uLid`, `uHappy`:

```glsl
void main(){
  vec2 p = vUv; float r = length(p);
  // happy: the eye becomes a closed, smiling crescent
  if (uHappy > 0.5) { float a = abs(length(p - vec2(0.0, -0.55)) - 0.62); float arc = smoothstep(0.17, 0.11, a) * step(-0.2, p.y); gl_FragColor = vec4(vec3(0.08, 0.05, 0.04), arc); return; }
  float lid = step(1.0 - uLid * 2.0, p.y);                        // the lid comes down from the top
  float iris = smoothstep(1.0, 0.92, r);
  vec2 q = p - uLook * 0.28; float rq = length(q);
  vec3 c = mix(vec3(0.24, 0.13, 0.07), vec3(0.06, 0.035, 0.025), smoothstep(0.75, 0.2, rq));   // warm brown iris, dark centre
  c = mix(c, vec3(0.02), smoothstep(0.55, 0.48, rq));
  c *= mix(0.65, 1.0, smoothstep(1.0, 0.55, r));
  c += vec3(1.0) * smoothstep(0.2, 0.12, length(p - vec2(-0.32, 0.34) - uLook * 0.1)) * 0.95;    // the wet highlight
  c += vec3(1.0) * smoothstep(0.09, 0.04, length(p - vec2(0.24, -0.3))) * 0.5;
  vec3 lidCol = vec3(0.55, 0.36, 0.22);
  gl_FragColor = vec4(mix(c, lidCol, lid), iris);
}` });
```

- **Nose**: a 0.056×0.044 plane at (0, 0.607), z 0.62:

```glsl
fragmentShader: `varying vec2 vUv; void main(){
    vec2 p = vUv * vec2(1.0, 1.35); p.y -= 0.05;
    float d = length(vec2(p.x * (1.0 + 0.45 * max(0.0, -p.y)), p.y)) - 0.78;      // a rounded, slightly triangular nose
    float a = smoothstep(0.04, -0.02, d);
    vec3 c = mix(vec3(0.05, 0.035, 0.03), vec3(0.14, 0.1, 0.09), smoothstep(0.3, -0.6, p.y));
    c += vec3(0.8) * smoothstep(0.25, 0.0, length((p - vec2(-0.28, 0.32)) * vec2(1.0, 1.8))) * 0.7;
    c *= 1.0 - 0.6 * smoothstep(0.16, 0.02, length((p - vec2(-0.3, -0.15)) * vec2(1.0, 1.5)));      // nostrils
    c *= 1.0 - 0.6 * smoothstep(0.16, 0.02, length((p - vec2(0.3, -0.15)) * vec2(1.0, 1.5)));
    gl_FragColor = vec4(c, a);
  }` });
```

- **Mouth**: a 0.07×0.06 plane at (0, 0.568), z 0.61. The tongue shows with `uHappy`:

```glsl
fragmentShader: `uniform float uHappy; varying vec2 vUv; void main(){
    vec2 p = vUv;
    float stem = smoothstep(0.06, 0.02, abs(p.x)) * step(0.1, p.y) * step(p.y, 0.95);
    float smile = smoothstep(0.07, 0.02, abs(length(vec2(abs(p.x) - 0.32, p.y - 0.25)) - 0.32)) * step(p.y, 0.25);
    float ink = max(stem, smile);
    float tongue = uHappy * smoothstep(0.03, -0.01, length((p - vec2(0.0, -0.35)) * vec2(1.6, 1.0)) - 0.42) * step(p.y, 0.05);
    vec3 c = mix(vec3(0.1, 0.06, 0.05), vec3(0.88, 0.42, 0.45), tongue);
    c += vec3(0.25) * tongue * smoothstep(0.2, 0.0, length(p - vec2(-0.1, -0.45)));
    gl_FragColor = vec4(c, max(ink * 0.85, tongue));
  }` });
```

- **Bandana**: at z 0.295 (behind the head, in front of the chest), hidden until he is finished. Its vertex shader passes `vP = position`; `uT` is opacity:

```js
const bs = new THREE.Shape(); bs.moveTo(-0.165, 0.532); bs.quadraticCurveTo(0, 0.488, 0.165, 0.532); bs.lineTo(0.024, 0.37); bs.quadraticCurveTo(0, 0.346, -0.024, 0.37); bs.closePath();
// ShapeGeometry(bs, 24), DoubleSide, transparent, depthWrite false
fragmentShader: `uniform float uT; varying vec3 vP; void main(){
    float top = 0.51 + 0.022 * pow(vP.x / 0.165, 2.0);
    vec2 g = vP.xy * 40.0; g.x += 0.5 * floor(g.y); g = fract(g) - 0.5;
    float dots = smoothstep(0.17, 0.12, length(g));
    vec3 c = mix(vec3(0.78, 0.11, 0.09), vec3(0.98, 0.94, 0.88), dots);
    float band = smoothstep(top - 0.03, top - 0.022, vP.y);
    c *= mix(1.0, 0.72, band) * (0.86 + 0.5 * (vP.y - 0.37));
    c *= 1.0 - 0.35 * smoothstep(top - 0.032, top - 0.024, vP.y) * (1.0 - smoothstep(top - 0.024, top - 0.016, vP.y));
    gl_FragColor = vec4(c, uT);
  }` });
```

### 5.7 Pose

`setParts(pose)` turns `{ breath, tilt, earL, earR, wag, shake }` into the six matrices. Everything on the head inherits the head's matrix:

```js
const T = (m, px, py, ang, sx = 1, sy = 1, tx = 0, ty = 0) => { const c = Math.cos(ang), s = Math.sin(ang); m.set(c * sx, -s * sy, px - (c * sx * px - s * sy * py) + tx, s * sx, c * sy, py - (s * sx * px + c * sy * py) + ty, 0, 0, 1); return m; };
const body = T(parts[0], 0, 0.02, pose.shake * 0.09, 1 + pose.breath * 0.01, 1 + pose.breath * 0.012);
parts[1].identity();
const head = T(new THREE.Matrix3(), 0, 0.5, pose.tilt + pose.shake * 0.16, 1, 1, pose.shake * 0.012, pose.breath * 0.004);
parts[2].copy(head);
parts[3].copy(head).multiply(T(new THREE.Matrix3(), PIVOTS[3][0], PIVOTS[3][1], pose.earL));
parts[4].copy(head).multiply(T(new THREE.Matrix3(), PIVOTS[4][0], PIVOTS[4][1], pose.earR));
parts[5].copy(T(new THREE.Matrix3(), PIVOTS[5][0], PIVOTS[5][1], pose.wag));
// the face rides on the head
const e = head.elements; face.matrixAutoUpdate = false;
face.matrix.set(e[0], e[3], 0, e[6], e[1], e[4], 0, e[7], 0, 0, 1, 0, 0, 0, 0, 1);
```

`toRest(wx, wy)` maps a world point to the coat: for each part, apply its inverse matrix, take the smallest `shapeD` among that part's shapes, and among parts with d < 0.012 choose the one with the highest z; if none, choose the nearest. Return the rest-space point, part and distance.

Pose per frame (`t` in seconds, `mix` = lerp, "ease k" = `1 - exp(-dt * k)`):

```js
const sh = shp < 0 ? 0 : Math.sin(shp * 2 * Math.PI * 5.5) * Math.min(1, shp / 0.2) * Math.max(0, 1 - Math.max(0, shp - 1.0) / 0.45);
const snBack = snp < 0 ? 0 : snp < 0.5 ? snp / 0.5 : 0, snFwd = snp >= 0.5 ? Math.max(0, 1 - (snp - 0.5) / 0.6) : 0;
const brushing = used === 0 && mv > 0.001, drying = used === 3;
mood.happy = mix(mood.happy, done ? 1 : 0, 1 - Math.exp(-dt * 4));
mood.wag = mix(mood.wag, brushing || done ? 1 : 0, 1 - Math.exp(-dt * 3));
mood.earsDown = mix(mood.earsDown, S.wet > 0.3 ? 1 : 0, 1 - Math.exp(-dt * 2));
const sway = reduce ? 0 : Math.sin(t * 1.4) * 0.03;
pose.breath = reduce ? 0 : Math.sin(t * 2.3);
pose.tilt = -0.05 + (reduce ? 0 : Math.sin(t * 0.5) * 0.03) + (ptr.on ? clamp(ptr.wx * 0.12, -0.08, 0.08) : 0) + snBack * 0.1 - snFwd * 0.18;
const flap = sh * 0.55 + (drying ? Math.sin(t * 31) * 0.07 : 0);
pose.earL = 0.05 + sway + flap + mood.earsDown * 0.07;
pose.earR = -0.04 - sway - flap - mood.earsDown * 0.07;
pose.wag = mix(Math.sin(t * 1.8) * 0.08, Math.sin(t * 15) * 0.38, mood.wag);
pose.shake = sh;
```

- `shp` is seconds since a shake began (-1 when none) and `snp` seconds since a sneeze began.
- Blink: a countdown; at -0.13 reset to `2 + Math.random() * 4`. Lid target is the largest of: 1 while blinking, 0.6 in the dryer, 1 during 0.3–0.9 s of a sneeze, 0.85 while `abs(sh) > 0.2`. Ease 22.
- Look: towards the pointer or tool when there is one, else (-0.6, -0.45), towards the copy, or (0, -0.45) on narrow screens. Direction × `min(1, distance * 3)`.
- `uHappy` on the eyes when `mood.happy > 0.5` and he is not shaking. The mouth is also happy while being brushed. `uShake = abs(sh) * 0.9` makes the fur stand out.

### 5.8 Main scene and camera

- `WebGLRenderer({ canvas, antialias: true, alpha: true, powerPreference: 'high-performance' })`, clear colour transparent. If creating it fails or it is not WebGL 2, go to the fallback (section 8).
- Orthographic camera at z 5, near -10, far 10. No lights; no tone mapping.
- `heroCam()` (landscape): the visible height is `Hw = 1.42` world units; y = 0 sits at `fy = 0.82` of the stage height and x = 0 at `fx = 0.69` of its width: `top = fy*Hw - 0.02`, `bottom = top - Hw`, `left = -fx*A*Hw`, `right = left + A*Hw`, with A the aspect ratio. The narrow version is in section 8.
- On resize set `--ty` and `--px` from `fy` and `fx`, and place the mat: width `0.92 / (A*Hw) * W`, centred on the dog, 10px above the table line. `pxPerW = H / Hw`.
- Shadow: a 0.95×0.1 plane at (0.02, 0.012, -0.5) with a 128px radial gradient texture, black .55 → 0.
- **Particles**: 1000 points, a ring buffer with `emit(kind, x, y, vx, vy, life, size)`. Kind 0 is a soap bubble, kind 1 water. Transparent, no depth test, `gl_PointSize = life > 0 ? max(2, size * dpr * pxPerW) : 0`. Water falls at 2.8 units/s² and bounces once on the table (y 0.005: vy × -0.25, vx × 0.5, life at most 0.12). Bubbles wobble by `sin(t*2 + i) * 0.03 * dt` and slow down. Fragment:

```glsl
fragmentShader: `varying float vL, vK; void main(){ vec2 c = gl_PointCoord - 0.5; float r = length(c); if (r > 0.5) discard;
  if (vK < 0.5) { // a soap bubble
    float film = smoothstep(0.5, 0.44, r) * (smoothstep(0.25, 0.5, r) * 0.9 + 0.08);
    vec3 iri = 0.5 + 0.5 * cos(6.2832 * (r * 2.2 + vec3(0.0, 0.33, 0.67) + c.x));
    float spec = smoothstep(0.13, 0.0, length(c - vec2(-0.16, -0.18)));
    gl_FragColor = vec4(mix(vec3(1.0), iri, 0.5) * film + spec, (film * 0.85 + spec) * smoothstep(0.0, 0.2, vL));
  } else { // water
    float a = smoothstep(0.5, 0.15, r) * clamp(vL * 3.0, 0.0, 0.85);
    gl_FragColor = vec4(mix(vec3(0.78, 0.9, 1.0), vec3(1.0), smoothstep(0.25, 0.0, length(c - vec2(-0.12, -0.12)))), a);
  } }` });
```

- **Drifting bubbles**: 40 slots with the same material but depth-tested. New ones appear at random (`dt * 1.1` chance per frame) up to 16 at once, 9 on narrow screens. 18% float in front of him (z 1.5, size 0.012–0.028), the rest behind (z -2, size 0.014–0.064). They rise at 0.03–0.075 units/s and sway. Touching one (within `size * 0.55 + 0.004`) pops it into 9 droplets.

### 5.9 The wall (second canvas)

A separate opaque renderer on `#bg` (no antialiasing) draws one fullscreen shader: hand-glazed tiles that each sit slightly off true, sun through a window with leaves moving outside, Biscuit's own shadow in that sunlight, and glints that follow the pointer. If this renderer cannot be created, remove the canvas; the CSS tiles underneath look close enough.

- `tSd` is a 160×140 texture of the dog's distance field, stored as `0.5 + sdf * 4`, clamped.
- With `dogH = 1.05 * pxPerW`: `uSun = (fx*W + 0.24*dogH, fy*H - 0.64*dogH)`, `uSunR = 0.4 * dogH`, `uCam = (cam.left, cam.top, pxPerW)`, `uTile = 64`, `uRes` in CSS pixels.
- `uPtr` eases to the mouse (ease 4). Before any mouse movement it drifts: `(W*(0.6 + 0.25*sin(t*0.13)), H*(0.3 + 0.15*cos(t*0.1)))`.

```glsl
uniform vec2 uRes, uPtr, uSun; uniform float uT, uTile, uSunR; uniform vec3 uCam; uniform sampler2D tSd;
float h21(vec2 p){ p = fract(p * vec2(123.34, 456.21)); p += dot(p, p + 45.32); return fract(p.x * p.y); }
float vn(vec2 p){ vec2 i = floor(p), f = fract(p); vec2 u = f * f * (3.0 - 2.0 * f); return mix(mix(h21(i), h21(i + vec2(1, 0)), u.x), mix(h21(i + vec2(0, 1)), h21(i + 1.0), u.x), u.y); }
float fbm(vec2 p){ float s = 0.0, a = 0.5; for (int i = 0; i < 4; i++) { s += a * vn(p); p = p * 2.07 + 13.7; a *= 0.5; } return s; }
float dogAt(vec2 w){ vec2 q = (w - vec2(-0.620, -0.080)) / vec2(1.240, 1.080);
  if (q.x < 0.0 || q.y < 0.0 || q.x > 1.0 || q.y > 1.0) return 1.0; return (texture(tSd, q).r - 0.5) / 4.0; }
void main(){
  vec2 px = vec2(vUv.x, 1.0 - vUv.y) * uRes;
  vec2 id = floor(px / uTile), f = fract(px / uTile);
  float r1 = h21(id), r2 = h21(id + 3.7), r3 = h21(id + 9.1);
  vec2 e = min(f, 1.0 - f) * uTile; float ed = min(e.x, e.y);
  // hand-glazed: each tile sits a little off true, the glaze ripples and pools at the edges
  vec2 wob = (vec2(r1, r2) - 0.5) * 0.5 + (vec2(vn(px / 21.0 + id * 5.1), vn(px / 21.0 + id * 2.3 + 9.0)) - 0.5) * 0.8;
  vec2 bev = vec2(f.x < 0.5 ? -1.0 : 1.0, f.y < 0.5 ? 1.0 : -1.0) * vec2(smoothstep(7.0, 1.0, e.x), smoothstep(7.0, 1.0, e.y));
  vec3 n = normalize(vec3(wob * 0.24 + bev * 0.3, 1.0));
  vec2 uv = px / uRes;
  float rad = length((uv - vec2(0.66, 0.38)) * vec2(1.0, 0.85));
  vec3 col = mix(vec3(0.208, 0.345, 0.878), vec3(0.153, 0.278, 0.788), smoothstep(0.0, 0.55, rad));
  col = mix(col, vec3(0.114, 0.212, 0.639), smoothstep(0.55, 1.05, rad));
  col *= (0.955 + 0.075 * r3) * (1.0 + 0.05 * (vn(px / 4.0 + id * 7.0) - 0.5)) * mix(0.9, 1.0, smoothstep(0.5, 6.0, ed));
  // sun through a window to the left, leaves moving in the breeze outside, Biscuit's shadow in it
  vec2 sp = (px - uSun) / uSunR; sp.x += sp.y * 0.42;
  float pw = 4.0 / uSunR;                                              // a few pixels of penumbra
  float pat = smoothstep(1.0, 1.0 - pw, abs(sp.x) * 0.8) * smoothstep(1.0, 1.0 - pw, abs(sp.y));
  float sun = 0.0;
  if (pat > 0.001) {
    float bars = smoothstep(0.028, 0.028 + pw, abs(sp.x)) * smoothstep(0.028, 0.028 + pw, abs(sp.y + 0.08));
    vec2 sway = vec2(sin(uT * 0.55) * 0.28 + sin(uT * 1.7 + 1.0) * 0.05, cos(uT * 0.43) * 0.18);
    vec2 q = px / 62.0 + sway * 1.4, wq = vec2(fbm(q * 0.6 + 2.0), fbm(q * 0.6 + 7.3));
    float branch = smoothstep(0.35, -0.55, sp.y + sp.x * 0.45);             // a branch reaching in from the top
    float leaf = smoothstep(0.5, 0.57, fbm(q + wq * 1.8)) * branch + smoothstep(0.66, 0.7, fbm(q * 1.7 + 9.0)) * 0.6;
    vec2 w = vec2(uCam.x + px.x / uCam.z, uCam.y - px.y / uCam.z) - vec2(0.07, -0.03);
    float shade = smoothstep(0.035, -0.015, dogAt(w));
    sun = pat * bars * (1.0 - 0.92 * leaf) * (1.0 - 0.9 * shade);
  }
  float glow = exp(-dot(sp * vec2(0.8, 1.0), sp * vec2(0.8, 1.0)) * 0.9);
  col += vec3(0.05, 0.04, 0.02) * glow;                                 // warm light bouncing round the room
  col = mix(col, col * vec3(1.22, 1.45, 1.42) + vec3(0.11, 0.08, 0.0), sun * 0.9);
  // the glaze glints, and the glints move as you do
  vec3 L = normalize(vec3((uPtr / uRes - 0.5) * vec2(1.2, -0.9) + vec2(-0.25, 0.4), 0.6));
  float spec = pow(max(0.0, dot(n, normalize(L + vec3(0.0, 0.0, 1.0)))), 70.0);
  col += vec3(0.86, 0.91, 1.0) * spec * (0.16 + 0.55 * sun);
  float grout = smoothstep(1.5, 0.5, ed);
  col = mix(col, vec3(0.36, 0.45, 0.82) * (1.0 + 0.8 * sun), grout * 0.55);
  o = vec4(col, 1.0);
}` })));
```

### 5.10 Bunting (SVG)

Six colours in turn: a red pattern with cream dots, `#ffcf9a`, `#3fbfae`, `#f7efe2`, `#ffd067`, `#f08a5d`. The pattern is a 9×9 tile, `#cf2a20`, with `#fbf1e2` circles of r 1.5 at (2.5, 2.5) and (7, 7).

- The string is a quadratic curve from `(W*0.47, 80)` to `(W + 12, 70)`, dipping 70px below their midpoint, so its control point is 140px below. Under 900px wide: from `(-12, 70)` to `(W + 12, 66)`, dipping 52px. Stroke `rgba(247,239,226,.75)`, 1.6px.
- Flags: `max(5, round(length / 62))` (÷50 when narrow), each 40×50px (30×38 narrow), at `t = (i + 0.5) / n`, turned to the string's tangent. Path `M-w/2 0 L w/2 0 L2 h-2 Q0 h+1 -2 h-2 Z`, with a soft drop shadow.
- Each frame, each flag rotates by `sin(t*1.1 + i*0.9)*3.5 + gust*(sin(t*23 + i*1.7)*11 - 14)` degrees, where `gust = wind * exp(-distance to the tool in px / 420) + max(0, abs(sh) - 0.2) * 0.25`. `wind` eases to 1 while the dryer is on (ease 6) and back to 0 (ease 1.5).

### 5.11 The booking preview

There is no third renderer. When the stage has scrolled away and the preview is on screen, the main canvas draws Biscuit with a separate, permanently groomed state texture, the chosen palette and coat vector, `uShake` 0, happy eyes, tongue, bandana and a quick wag (`sin(t*9) * 0.32`), and with particles hidden. Then `drawImage` copies the centre square into `#pv`, and the live coat textures are put back.

Preview camera: `side = min(W, H)`, square height `Sw = 1.32 / size.k`, `Hw = Sw * H / side`, centred on y = `0.36 * Sw`, x = 0. Smaller dogs therefore look smaller.

## 6. Interactions

### 6.1 Picking up tools

- Clicking a tool picks it up; clicking it again, or pressing Escape, puts it back. Picking up another swaps them. `body.holding` is set while one is held.
- Reach in world units: brush 0.08, shampoo 0.09, shower 0.13, dryer 0.14. The ring's diameter is `2 * reach * pxPerW`.
- The held tool is a clone of the SVG, scaled to height `h` and offset so that its working point `wp` sits at `off` px from the pointer. `TS` is 1.25, or 0.85 on touch:

```js
const HOLD = { 1: { vb: [70, 132], wp: [37, 1], off: [0, -6], h: 120 * TS, rot: 160 }, 2: { vb: [90, 126], wp: [40, 20], off: [0, -96 * TS], h: 126 * TS, rot: 0 }, 3: { vb: [120, 108], wp: [116, 34], off: [70 * TS, -6], h: 100 * TS, rot: 0, flip: true }, 0: { vb: [120, 96], wp: [37, 37], off: [0, 0], h: 92 * TS, rot: -14 } };
```

- So the shampoo bottle is held upside down, the shower head hangs above the pointer and rains on it, the dryer is flipped to blow from the right, and the brush lies flat.
- With a mouse, a tool works whenever it moves over him; no button is needed. On touch it works while the finger is down. Pointer capture is set on pointerdown when a tool is held.
- **Keyboard**: activating a tool with Enter or Space (`event.detail === 0`) also runs an automatic pass over the whole dog: a zigzag of 14 rows and 700 points, or 18 rows and 900 points for the brush, ten points per frame.

### 6.2 What each tool does on screen

- Contact counts within 0.07 of the coat. Each frame, call the tool step with the stroke since the last frame.
- **Shampoo**: 60% chance per frame while moving (12% still) of one drifting bubble.
- **Shower**: 14 droplets per frame, fanned ±0.35 rad downwards from the head at 1.4–1.9 units/s. It runs even off the dog.
- **Dryer**: if he is still wet (> 0.05), 70% chance of a droplet blown to the left; ears tremble, eyes squint, the bunting blows about.
- **Brush**: a fast wag (15 rad/s, ±0.38) and a smile.

### 6.3 His reactions

- **Shake**: once he has been showered with wet > 0.45 and suds < 0.15, and the shower has been off him for 0.9 s (with wet > 0.35 and suds < 0.12), he shakes for 1.45 s at 5.5 Hz. From 0.25 to 1.2 s he throws 10 droplets a frame. At the end `uWetMul` = 0.5 halves the water in his coat.
- **Sneeze**: shampoo within 0.07 of the nose. He leans back for 0.5 s, then sneezes forward with 12 bubbles; 7 s before he can do it again.

### 6.4 Steps

Every 15 frames `measure()` runs. The first result is the baseline (mud and tangle at least 0.05). The step is the first rule that is true:

1. mud > 22% of the baseline: "Pick up the shampoo and lather the mud.", or "Keep lathering. Get the muddy paws too." once suds > 0.12
2. suds > 0.04: "Now rinse the suds off with the shower."
3. wet > 0.1: "He's soaked. Dry him with the dryer."
4. tangle > 40% of the baseline: "Last bit: brush the knots out."
5. otherwise he is finished.

On a change, update the number and replay the `pop` animation (scale .94 → 1.04 → 1, .6s). Mark the tool to use with `.next` unless it is already in hand.

### 6.5 The finish

- Add `body.done` (new heading, new paragraph, buttons in, kit out) and put the tool down. For 1.4 s run tool 4, so any missed patch ends up perfect.
- 700 ms later the bandana drops in: `y = 0.3 * max(0, 1 - bt/0.55)²`, opacity over .25 s. 1000 ms after that, take the polaroid: a 480px canvas with a blue radial gradient (`#3558e0` → `#1d36a3`), a table line (`#c3cad1` at 87.5%, `#16287a` from 90.5%), and the square around him (centre (0, 0.45), half-size 0.6 world units) copied from the live canvas; exported as JPEG .88. The date line is `toLocaleDateString('en-GB', { day: 'numeric', month: 'long' }) + ', Kemptown'`.
- "Muddy him up again" resets the coat, the steps, the baseline and the polaroid.

### 6.6 Prices and booking

- The size buttons on the price card re-render the list. They are independent of the form's size chips.
- Any form change updates the quote: `MENU[service].p[size] + COATS[coat].add`, the line `{service}, {size}, {coat}` (size and coat in lower case), and the name tag (or "Biscuit"). The default is £66: Full groom, medium, curly.
- Submit: focus "Your name" if it is empty; focus "Mobile" if it has fewer than 9 digits. Otherwise hide the form and show `See you, {dog}!` and `{service} on {weekday, day month} at 09:00. We'd text {phone} to confirm, {first name}.`

### 6.7 URL parameters

`?state=groomed` starts from a groomed coat. `?groom=suds|wet|dry|all` plays a scripted groom up to that point. `?n=` sets the strand count. `?fps` shows the overlay and `?q=` holds one quality level (both in section 9).

## 7. Motion

- `--ease: cubic-bezier(.2, .7, .1, 1)` for tools, buttons and the step line's pop. The polaroid uses an overshooting curve (4.1).
- Everything else on the stage is driven by the one frame loop: breathing `sin(t*2.3)` (±1% body scale), a slow head tilt that leans towards the pointer (±0.08 rad), swaying ears, an idle wag (`sin(t*1.8) * 0.08`), blinks, bunting, drifting bubbles, and leaves moving in the window light.
- Exponential easing throughout: happy 4, wag 3, ears down when wet 2, lid 22.
- There is no scroll-driven motion, no smooth-scroll library, no loader and no entrance animation. The WebGL wall fades in over .9s after its first frame. Anchor links jump natively.

## 8. Responsive behaviour

- **Hero framing** switches at aspect ratio `A < 0.8` (JS). For phones, Biscuit fits between the header and the words, which move under the table:

```js
const tableY = Math.min(0.55 * H, H - (H < 700 ? 290 : 340)), ppw = Math.min(W / 1.04, (tableY - 76) / 1.06);
Hw = H / ppw; fy = tableY / H; fx = 0.5;
```

- **`(max-height: 760px) and (min-width: 900px)`**: copy moves up to 13vh and the paragraph is hidden.
- **`max-width: 899px`**:
  - Only "Book a groom" stays in the nav. Logo text 19px.
  - Copy sits at the bottom (`max(20px, env(safe-area-inset-bottom))`), full width; h1 `clamp(40px, 11.5vw, 58px)`; no paragraph; eyebrow 11.5px; step line 14.5px, margin-top 14px.
  - The kit is centred on the table edge (`left: 50%; transform: translate(-50%, 34px)`), gap 22px, tools at half height, no name tags.
  - Polaroid 112px wide at top 74px, right 8px, with 16px and 12px handwriting.
  - Prices and booking become one column; the preview is no longer sticky; name and mobile stack.
- **`(max-width: 899px) and (max-height: 700px)`**: no eyebrow, h1 38px, step line margin 10px.
- **A phone on its side, `(max-height: 520px) and (orientation: landscape)`**, placed after the rules above: words and tools on the left, Biscuit on the right.
  - Stage min-height 300px; bunting at `top: -58px`; header padding 10px above and below.
  - Copy at top 64px (`bottom` and `right` auto), 47vw wide; no eyebrow; h1 `clamp(30px, 11.5vh, 46px)` with no top margin.
  - Step line: margin-top 10px, padding `6px 14px 6px 6px`, 14px. Finish row: margin-top 12px, gap 14px; its button is 44px high with 20px side padding.
  - The kit stands at `left: var(--gut)` with `transform: translateY(-100%)`, gap 18px, tools at .55 of their height, no name tags.
  - Polaroid 100px wide at top 64px, right 10px.
- **`(hover: none)`**: no `backdrop-filter` on the nav.
- **Touch** (`(hover: none), (pointer: coarse)`): fewer strands (section 9), smaller held tools, tools work only while touching, and the cursor disappears when the finger lifts. With no tool held, a vertical swipe on the canvas scrolls the page; with one held, a touch that starts on Biscuit works on him and never scrolls, while a swipe beside him still scrolls. Do this with a non-passive `touchstart` listener on the canvas: if a tool is held and there is one finger, convert the touch to world units and call `preventDefault()` when `|x| < 0.5` and `-0.04 < y < 1.08`.
- **No WebGL 2**: add `html.fallback` and `body.done`. Hide both canvases, the kit, step line, mat, "Muddy him up again", polaroid and cursor. Show the poster at `left: var(--px); top: var(--ty)`, 74% high, `translate(-50%, -99%)` (under 900px: 118vw wide, auto height), with `--ty` 82%/55% and `--px` 69%/50% for wide/narrow. The preview square shows only its tiles and table.

## 9. Performance

- Strands: 120,000, or 70,000 on touch devices. They are placed once on the CPU at start-up; after that only uniforms and two small textures change.
- State textures are 256×224. Reading them back (32×28, twice) happens only every 15th frame, and only while the stage is visible.
- `dprMax = min(devicePixelRatio, 2)`, and the starting ratio is `min(dprMax, 1.75)`.
- **Quality governor.** One function takes the raw time between frames, before anything is drawn (so a resize never shows as a blank frame), and moves between six levels, lowest first: pixel ratio .75, 1 and 1.25 with `fx` 0, then 1.5, 1.75 and 2 with `fx` 1. Leave out levels above the device's maximum ratio, but always keep .75 and 1. `fx` is 1 until the first level change, so a 1× screen begins with the full effects too. Start at the highest level that does not exceed the starting ratio. Feed it only frames where the stage or preview was also drawn in the frame before, so time spent off screen does not count.
  - Ignore frames longer than 150 ms, the first 30 frames, and 12 frames after every change. Then average 40 frames at a time.
  - Average above 20.5 ms: go down one level, and stay at or below that lower level, apart from the one second chance below, so the picture cannot bounce between two settings. Average below 12.5 ms: go up one level, if that is still allowed.
  - Second chance: stutter while the page loads can cost a level the device could really hold, and on a 60 Hz screen the average never gets under 12.5 ms. So after four averages in a row under 17.6 ms, go up one level, never above the starting one. Each level gets this once; if it is too slow again, it stays ruled out.
  - Phones locked to 30 fps: if two steps down in a row each improve the average by less than 7% and it sits between 30 and 36 ms, fewer pixels will not help. Go back to the starting level and stop adjusting.
  - `?q=N` holds level N (0 is the lowest) and switches the governor off.
  - With `fx` 0, thin the coat: draw `k = 0.55` of the strands (`instanceCount = round(strands * k)`; they are stored in random order, so it thins evenly) and widen the rest with `uWidth = 0.0021 / k^0.6`. With `fx` 1, `k = 1`.
- The wall canvas runs without antialiasing at up to 1.5× pixel ratio, or 1× with `fx` 0. With `fx` 0 it is also drawn only every other frame.
- The loop draws nothing when neither the stage nor the preview is on screen. The stage and the preview are never drawn in the same frame, and share one renderer.
- `dt` is capped at 0.05 s. All per-frame geometry updates are the two particle buffers.
- `?fps` adds a fixed corner readout (bottom left, 11px monospace, `#7dff8a` on 70% black), using a smoothed frame time (`ft = ft*0.95 + dt*1000*0.05`, from 16): `{fps} fps {ms} ms dpr {dpr} · mud … suds … wet … knots … lift …`, two decimals. A `PerformanceObserver` pushes long tasks to `window.__long` as `[start, duration]`.

## 10. Accessibility and honesty

- The stage has a full text label. The kit is a labelled toolbar of real buttons with `aria-pressed`, and the whole groom can be done by keyboard: Tab to a tool, press Enter, and it makes a full pass. Escape puts it down.
- The step line, the quote and the confirmation are polite live regions. Decorative layers are `aria-hidden`.
- Radios are real inputs in labelled groups with visible focus. The invalid field gets focus on submit; the reference shows no error text.
- `prefers-reduced-motion: reduce`: no breathing, head sway, ear sway, drifting bubbles or bunting movement; the leaves freeze (`uT = 3`); the tool's nudge and the jitter stop. The groom itself still works, including his shake.
- Honesty: keep the footer's fine print and "This is a sample site, so nothing was sent." No data leaves the page. The meta description says it is a sample business.

## 11. Acceptance checklist

1. At 1280×800 a muddy apricot dog with long ears, a round topknot and a raised tail sits right of centre on a steel table, against glossy cobalt tiles with a slanted patch of window light, leaf shadows and his own shadow. Bunting hangs above him. "Bring us the *muddy* one." is at the left.
2. The mud is grey-brown on his legs, paws and tail, with patches on the ear at the right.
3. The shampoo bobs with its name showing, and the step line reads "1 Pick up the shampoo and lather the mud."
4. Picking it up hides the cursor and shows the bottle upside down with a dashed ring. Rubbing builds white foam only where you rub, and the foam moves with his head and ears.
5. The mud fades under the foam, and the step line moves on to the shower.
6. The shower rains from above the pointer; foam and mud go and the coat turns darker, flatter and clumped. When you stop, he shakes and throws water.
7. The dryer blows from the right; hair lifts and lightens, his eyes narrow, his ears tremble and the bunting flaps.
8. Brushing makes the coat smoother and shinier, he wags and smiles, and after enough brushing he is done.
9. At the end the heading becomes "That's more *like it.*", a red spotted bandana drops on, his eyes close in a smile and a dated polaroid of him slides in at the top right.
10. "Muddy him up again" brings the mud and step 1 back.
11. Rubbing shampoo on his nose makes him sneeze.
12. His eyes follow the pointer, and he blinks now and then. Drifting bubbles pop when touched.
13. The clipboard shows Medium prices (£58, £42, £28, £65, £50, £12). Giant shows £95 for a full groom.
14. In the form, choosing Double, Black and Giant shows a big black fluffy dog and £101. Smooth and Small shows a small short-haired dog and £48.
15. Submitting without a name focuses the name field; a valid one shows "See you, {dog}!" and says nothing was sent.
16. On a 390×844 phone, the dog is centred above the table edge, four small tools stand on it, the heading and step line are below, and nothing scrolls sideways. With a tool held, rubbing him does not scroll the page; swiping beside him does. Turned on its side, the phone shows the words and tools at the left and Biscuit at the right.
17. Tab and Enter alone can complete the groom.
18. With WebGL off, the page shows the finished heading, prices and form with no errors.
