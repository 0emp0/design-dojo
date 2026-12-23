# Marginalia: recreation prompt

A one-page site for Marginalia, a small second-hand bookshop in Bristol. A wooden bookcase holds 28 public-domain classics drawn entirely in CSS. Click a spine and the book flies off the shelf in 3D and opens at its first line, or wrap the whole shelf in brown paper and choose one by its handwritten note. Live page: https://emp0-landing.vercel.app/services/web-design/marginalia

Paste everything below the line into the model.

---

Build a single-page website for "Marginalia", a sample bookshop. Every value below comes from the reference build. Use them exactly; do not round, restyle or add features.

## 1. Deliverable and tech constraints

- One static file, `index.html`, with one inline `<style>` in the head and one inline classic `<script>` (not a module) at the end of `<body>`. No build step, no npm, no libraries, no canvas, no WebGL and no image files. The books, shelves and 3D book are HTML elements styled with CSS.
- `<html lang="en">`. Head, in this order:
  - `<meta charset="utf-8">`
  - `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`
  - `<title>Marginalia Books</title>`
  - `<meta name="description" content="A small bookshop in Bristol. A sample business by Emp0.">`
  - `<meta name="theme-color" content="#18302a">`
  - A favicon as an inline SVG data URI. Decoded, it is three books: `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><rect x="4" y="3" width="5" height="18" fill="#c9a24a"/><rect x="10" y="5" width="4" height="16" fill="#b5452f"/><rect x="15" y="4" width="5" height="17" fill="#e9e1cf" transform="rotate(8 17 12)"/></svg>`
  - Preconnects to `https://fonts.googleapis.com` and `https://fonts.gstatic.com` (crossorigin), then the Google Fonts stylesheet (section 3), then the `<style>` block.
- The only external requests are the seven Google Fonts families. The source does not state their licence; all seven are generally distributed under the SIL Open Font License.
- There are no embedded pictures to regenerate. The page works fully offline apart from the fonts, which fall back to Georgia, system sans and generic cursive.
- The book texts are facts and short first lines from public-domain works. Keep a comment above the data saying so: `/* All of these books are in the public domain, and so are their first lines. */`

## 2. Concept

Marginalia is a small shop on a steep Bristol street that sells mostly old books. The page is the shop's bookcase. On a wide screen the left third holds one sentence about the shop, some filters and a switch, and the right two thirds hold a framed wooden bookcase with three shelves against a bottle-green wall. Every spine is a real `<button>`, sized from the book's page count and given one of five house styles of binding, so the shelf looks collected and not generated.

The signature interaction is taking a book down. The spine slides up out of its row, a 3D book appears in exactly the same place seen edge-on, flies to the left-centre of the screen while turning to show its cover, and then the cover swings open on its left hinge. Inside is a printed first page: "CHAPTER I", the book's real first line with a drop cap, and faint grey bars for the text that follows. A panel beside it gives the title, author, edition, a one-line blurb and a price. "Put it back" plays the whole thing in reverse and returns keyboard focus to the spine.

The second idea is "Blind date with a book". A switch wraps every spine in brown paper, string and a handwritten note such as "Five sisters, one very proud man". Choosing one brings a wrapped parcel off the shelf. "Unwrap it" throws the paper off and only then does the book open and reveal its title.

The tone is quiet and dry. The copy says what happens in the shop and never sells hard.

## 3. Art direction

### CSS custom properties (exact)

```css
:root {
  --wall: #18302a;
  --wall-2: #1e3a33;
  --cream: #efe6d2;
  --cream-2: rgba(239, 230, 210, .68);
  --cream-3: rgba(239, 230, 210, .42);
  --line: rgba(239, 230, 210, .16);
  --gold: #d2b06a;
  --display: "Newsreader", Georgia, serif;
  --sans: "IBM Plex Sans", system-ui, sans-serif;
  --gutter: clamp(16px, 4vw, 64px);
}
```

- `--wall-2` is declared but not used.
- Other colours used directly:
  - bookcase interior `#142822`, frame `#5a3a20`, plank gradient `#8a5d36` → `#6e4627` at 40% → `#4f311b`;
  - paper and page colours `#efe6d2` (labels, page edges, sticky note), `#f6efdf` (the open page), `#f1e8d4` (blind-date note), `#2b2219`, `#2a221a` and `#2a1d12` (inks on paper);
  - brown wrapping paper `#b08a5c`, string `#e9dcc0`, gold tooling `#e1c17a`, default endpaper `#c9b48a`.

### Fonts

- URL: `https://fonts.googleapis.com/css2?family=Newsreader:opsz,wght@6..72,300..600&family=IBM+Plex+Sans:wght@400;500;600&family=Libre+Caslon+Text:wght@400;700&family=Oswald:wght@500;600&family=Abril+Fatface&family=Josefin+Sans:wght@600;700&family=Caveat:wght@500;600&display=swap`
- Newsreader is the shop's voice: all headings, the wordmark, prices and the first line on the open page. Display uses set `font-variation-settings: "opsz" 72`; the page text uses `"opsz" 16`.
- IBM Plex Sans is body and UI.
- Libre Caslon Text, Oswald, Abril Fatface and Josefin Sans appear only on the books. Caveat is only for handwriting: the blind-date notes and the staff-picks card.

### Base styles

- `* { box-sizing: border-box }`. `html` and `body` have background `--wall`.
- `body`: margin 0, colour `--cream`, `--sans` 16px, line-height 1.55, `-webkit-font-smoothing: antialiased`.
- `a` inherits its colour (default underline kept except where noted). Buttons inherit font and colour and use a pointer cursor.
- `:focus-visible`: 2px solid `--gold`, offset 3px, radius 4px.
- `h1, h2, h3`: `--display`, weight 400, margin 0, letter-spacing -0.01em, `text-wrap: balance`.

### Key sizes

- Intro h1: `clamp(36px, 3.9vw, 62px)`, line-height 1.02, max-width 14ch.
- Section h2 (events and visit): `clamp(38px, 4.4vw, 64px)`, line-height 1.
- Panel title: `clamp(34px, 3.4vw, 52px)`, line-height 1.
- Intro paragraph 17px, panel author 21px, price 30px, event h3 26px / 1.1, wordmark 26px weight 500.

### The five bindings

These rules make the shelf look real. Use them verbatim. `--c` is the main cloth colour, `--c2` the second colour and `--ink` the lettering colour; all three are set inline on each spine. `--gold2` is never set, so its fallback `#e1c17a` always applies.

```css
.spine { position: relative; flex: none; border: 0; padding: 0; overflow: hidden; border-radius: 2px 2px 1px 1px; transform-origin: 50% 100%;
  background: var(--c); color: var(--ink);
  box-shadow: inset 2px 0 0 rgba(255,255,255,.14), inset -3px 0 4px rgba(0,0,0,.28), inset 0 -2px 0 rgba(0,0,0,.25), 0 -1px 0 rgba(0,0,0,.2);
  transition: transform .35s cubic-bezier(.3,.7,.2,1), opacity .35s, filter .35s; }
.spine::before { content: ""; position: absolute; inset: 0; background: linear-gradient(90deg, rgba(0,0,0,.18), rgba(255,255,255,.1) 30%, rgba(255,255,255,0) 55%, rgba(0,0,0,.22)); pointer-events: none; z-index: 3; }
.spine:hover { transform: translateY(-14px); }
.spine.tilt { transform: rotate(-4deg); }
.spine.tilt:hover { transform: rotate(-4deg) translateY(-14px); }
.spine.dim { opacity: .28; filter: saturate(.3); transform: translateY(4px); }
.spine.out { transform: translateY(-110%); opacity: 0; transition: transform .45s ease-in, opacity .2s .25s; }
.sp-title { position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%) rotate(90deg); white-space: nowrap; line-height: 1; }
.sp-author { position: absolute; left: 50%; bottom: 10px; transform: translateX(-50%) rotate(90deg); transform-origin: center; white-space: nowrap; font-size: 9px; letter-spacing: .1em; text-transform: uppercase; opacity: .85; }
.sp-mark { position: absolute; left: 50%; top: 10px; width: 12px; height: 12px; margin-left: -6px; border-radius: 50%; border: 1px solid currentColor; opacity: .75; }
/* five house styles for spines and covers */
.s-cloth .sp-title { font-family: "Libre Caslon Text", serif; font-weight: 700; font-size: 12px; letter-spacing: .12em; text-transform: uppercase; color: var(--gold2, #e1c17a); }
.s-cloth { background: linear-gradient(var(--gold2, #e1c17a) 0 0) top 16px left 0 / 100% 2px no-repeat, linear-gradient(var(--gold2, #e1c17a) 0 0) top 21px left 0 / 100% 1px no-repeat, linear-gradient(var(--gold2, #e1c17a) 0 0) bottom 34px left 0 / 100% 1px no-repeat, linear-gradient(var(--gold2, #e1c17a) 0 0) bottom 38px left 0 / 100% 2px no-repeat, var(--c); }
.s-cloth .sp-author { color: var(--gold2, #e1c17a); }
.s-cloth .sp-mark { display: none; }
.s-paper .sp-title { font-family: "Oswald", sans-serif; font-weight: 600; font-size: 15px; letter-spacing: .03em; text-transform: uppercase; }
.s-split { background: linear-gradient(var(--c2) 0 0) top / 100% 28% no-repeat, var(--c); }
.s-split .sp-title { font-family: "Abril Fatface", serif; font-size: 15px; }
.s-label .sp-title { font-family: "Libre Caslon Text", serif; font-size: 11.5px; color: #2a221a; background: #efe6d2; padding: 7px 10px; outline: 1px solid rgba(0,0,0,.25); outline-offset: -3px; }
.s-stripe { background: repeating-linear-gradient(90deg, var(--c) 0 5px, var(--c2) 5px 7px); }
.s-stripe .sp-title { font-family: "Josefin Sans", sans-serif; font-weight: 700; font-size: 12px; letter-spacing: .14em; text-transform: uppercase; background: var(--c); padding: 4px 8px; }
/* blind date wrapping */
.wrap { position: absolute; inset: 0; z-index: 2; opacity: 0; pointer-events: none; transition: opacity .4s;
  background: repeating-linear-gradient(0deg, rgba(0,0,0,.05) 0 1px, transparent 1px 4px), linear-gradient(90deg, transparent calc(50% - 1.5px), #e9dcc0 calc(50% - 1.5px) calc(50% + 1.5px), transparent calc(50% + 1.5px)), #b08a5c; }
.wrap .note { position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%) rotate(90deg); white-space: nowrap; font-family: "Caveat", cursive; font-size: 15px; font-weight: 600; color: #2a1d12; background: #f1e8d4; padding: 1px 8px; box-shadow: 0 1px 2px rgba(0,0,0,.2); }
```

- In words: **cloth** has gold Caslon capitals and double gold rules at head and foot, and hides the round publisher's mark; **paper** is a paperback in condensed Oswald capitals; **split** has a coloured band across the top 28%; **label** has a cream paper label with an inset keyline; **stripe** is a fine vertical pinstripe with the title on a plain block.
- Titles run top to bottom (rotated +90°).

## 4. Page structure (in DOM order)

### 4.1 Nav `header.nav`

- Normal flow, not fixed. Flex, space-between, gap 20px, padding `22px var(--gutter)`.
- Left: `a.wordmark` "Marginalia" (`href="#"`), no underline.
- Right: `nav.nav-links`, flex, gap 26px, 15px. Links are `--cream-2`, `--cream` on hover, no underline: "Shelves" (`#shelves`), "This week" (`#events`), "Visit" (`#visit`), then `a.basket` (`#shelves`) "Basket" followed by `<b id="basket-n">0</b>`.
- The basket link is a pill: inline-flex, gap 8px, padding 8px 16px, 1px `--cream-3` border, radius 999px, colour `--cream`. The `b` has min-width 1ch, centred.

### 4.2 Hero `div.hero`

- Grid, columns `minmax(280px, .78fr) minmax(0, 1.5fr)`, gap `clamp(24px, 3.5vw, 56px)`, align centre, padding `8px var(--gutter) 64px`. Children have `min-width: 0`.
- **Left, `.intro`** (column flex, gap 26px):
  - h1: "A small bookshop in Bristol, mostly old books."
  - p (margin-top 16px, `--cream-2`, max-width 32rem): "Take a book off the shelf to read its first line. If you can't decide, wrap them up and choose one by its note."
  - `.tools` (column flex, align start, gap 14px):
    - `div.moods#moods` with `role="group"` and `aria-label="Show books about"`: flex-wrap, gap 6px. JS adds one `button.chip` per mood, in this order: "All", "The sea", "Love", "Ghosts", "Cities", "Childhood", "Time".
    - Chip: padding 7px 14px, radius 999px, 1px `--line` border, background `rgba(239,230,210,.04)`, 14px, `--cream-2`, `transition: all .2s`. Hover: `--cream` text, `--cream-3` border. `aria-pressed="true"`: background `--cream`, text `--wall`, border `--cream`.
    - `button.blind#blind` with `aria-pressed="false"`: an empty `span.tog` then "Blind date with a book". Inline-flex, gap 10px, padding `9px 16px 9px 10px`, radius 999px, 1px dashed `rgba(210,176,106,.6)`, no background, `--gold`, 14px.
    - The toggle is 32×18px, radius 999px, `rgba(239,230,210,.18)`, with a 14px `--cream` knob at 2px/2px. When pressed the track turns `--gold` and the knob moves `translateX(14px)` over .25s.
- **Right, `div.wall#shelves`**, the bookcase:
  - Position relative, margin 14px, padding `4px 0 18px`, radius 4px.
  - Background, top to bottom: `radial-gradient(80% 50% at 50% 0%, rgba(255, 214, 150, .16), transparent 70%)`, a warm lamp glow; `linear-gradient(90deg, rgba(0,0,0,.35), transparent 6%, transparent 94%, rgba(0,0,0,.35))`, shaded sides; then `#142822`.
  - The wooden frame is a box shadow: `0 0 0 14px #5a3a20, 0 0 0 15px rgba(255,220,170,.25), 0 30px 60px -10px rgba(0,0,0,.6)`.
  - Three times: `<div class="shelf-row"><div class="books" data-row="0|1|2"></div></div>` followed by `<div class="plank"></div>`.
  - `.shelf-row`: relative, `overflow-x: auto`, `overflow-y: visible`, scrollbar hidden, padding `26px 18px 0`, cursor grab (grabbing while `.dragging`).
  - `.books`: flex, align end, gap 2px, `min-width: max-content`, padding `0 4px`, relative, z-index 1.
  - `.plank`: relative, height 18px, radius 2px, background `linear-gradient(#8a5d36, #6e4627 40%, #4f311b)`, shadow `0 1px 0 rgba(255,220,170,.35) inset, 0 18px 24px -8px rgba(0,0,0,.55)`. Its `::after` is a 30px gradient `rgba(0,0,0,.35)` → transparent directly below, which shades the back of the next shelf.

### 4.3 Things that are not books

All are `aria-hidden="true"` except the card.

- `stack(colors, widths)` returns `.stack`: a column-reverse flex, centred, margin `0 8px`, holding `<i>` books lying flat. Each `i` is 18px high, radius 2px, shadow `inset 0 2px 0 rgba(255,255,255,.12), inset 0 -2px 0 rgba(0,0,0,.25)`, background `linear-gradient(90deg, #efe6d2 0 6px, var(--c) 6px)`, so the page block shows as a cream strip on the left. The first colour is the bottom book.
  - Appended at the end of shelf 1: colours `#6a2d3a, #2d4d5c, #c9a24a, #3e2a4a`, widths 150, 138, 156, 128.
  - Prepended to shelf 3: colours `#1f3d5c, #a8505a, #4f6b3a`, widths 140, 152, 132.
- `.bookend`, prepended to shelf 2: 34×120px, margin `0 6px 0 2px`, `linear-gradient(90deg, #6f6150, #c8b48a 40%, #8b7656)`, cut to an L with `clip-path: polygon(0 0, 30% 0, 30% 82%, 100% 82%, 100% 100%, 0 100%)`, `filter: drop-shadow(2px 0 2px rgba(0,0,0,.4))`.
- `.card`, appended to shelf 2, text "Staff picks, take one!": 74×96px, padding 10px 8px, margin `0 10px 0 8px`, `#efe6d2` with `#2a221a` text, Caveat 17px / 1.05, `rotate(-4deg)`, shadow `0 6px 10px rgba(0,0,0,.35)`.

### 4.4 Events `section#events`

- All `section`s: padding `clamp(72px, 11vh, 120px) var(--gutter)`, 1px `--line` top border.
- `.sec-head`: two equal columns, gap 24px, align end, 36px bottom margin. h2 "This week at the shop". The paragraph is `--cream-2`, `justify-self: end`, max-width 28rem: "Everything happens in the back room by the stove. It's free, but there are only twenty chairs, so tell us you're coming."
- `.events`: 3 equal columns, gap `clamp(14px, 2vw, 26px)`. Each `article.event` is a column flex with gap 8px, padding 24px, radius 18px, 1px `--line` border, background `rgba(239,230,210,.03)`. It holds `span.when` (13px, `--gold`, .04em), h3, p (`--cream-2`, flex 1) and a `.btn` "Save me a chair" (align start, margin-top 10px, padding 8px 16px, 14px).

| when | h3 | text | `data-event` |
|---|---|---|---|
| Tuesday · 19:00 | Slow reading group | One chapter of *Middlemarch* a week, read aloud. We're on chapter twelve, and newcomers are welcome. | the reading group |
| Thursday · 18:30 | How to read old maps | A short talk by a map dealer from down the road, with a box of 19th-century charts you can touch. | the map talk |
| Saturday · 10:30 | Story hour | For ages four to eight. This month it's *The Wind in the Willows*, one river adventure at a time. | story hour |

Book titles in the text are `<em>`.

### 4.5 Visit `section#visit`

- `.visit`: columns `1.2fr repeat(3, minmax(0, 1fr))`, gap 24px. h2 "Visit", then three blocks. h4 is 13px, weight 500, `--cream-3`, 6px bottom margin; p is `--cream-2`.
  - "Shop": "14 Christmas Steps<br>Bristol"
  - "Open": "Tuesday to Saturday, 10:00 to 18:00<br>Sunday, 12:00 to 16:00"
  - "Selling books?": "We buy old books on Wednesday mornings. Bring them in, no appointment needed."

### 4.6 Footer

- Flex, space-between, wrap, gap 16px, padding `26px var(--gutter) 36px`, 1px `--line` top border, 13px, `--cream-2`.
- Left: "Marginalia is a sample business. Emp0 made this site to show our web design work; the shop, prices and events are not real. The books and their first lines are in the public domain."
- Right: a link "Made by Emp0" to `https://emp0.com`.

### 4.7 Reader dialog `div.reader#reader` (after the footer)

- `role="dialog"`, `aria-modal="true"`, `aria-labelledby="r-title"`. Fixed, inset 0, z-index 50, `display: none` until `.on`, `perspective: 1800px`.
- `div.veil#veil`: absolute, inset 0, `radial-gradient(70% 70% at 40% 45%, rgba(24,48,42,.86), rgba(8,16,14,.95))`, opacity 0 → 1 over .5s when `.reader.show`.
- `div.book3d#book3d`: filled by JS (section 5).
- `div.panel`: absolute, z-index 2, right `--gutter`, top 50%, width `min(420px, 38vw)`. Starts at `translate(30px, -50%)`, opacity 0; with `.show` it goes to `translate(0, -50%)`, opacity 1. Transition `opacity .5s .5s, transform .6s .5s`. In order:
  1. `p.meta#r-meta` (14px, `--cream-2`, margin `0 0 14px`)
  2. `h2#r-title` (8px bottom margin)
  3. `p.by#r-by` (Newsreader 21px, `--cream-2`, margin `0 0 22px`)
  4. `p.blurb.unwrapped-only#r-blurb` (`--cream-2`, margin `0 0 22px`)
  5. `div.tags.unwrapped-only#r-tags`: flex-wrap, gap 6px, 26px bottom margin; each `span` is 12.5px, padding 4px 10px, a pill with a 1px `--line` border
  6. `div.buyrow` (flex, centred, gap 12px, wrap): `button.btn.solid.unwrap#unwrap` "Unwrap it", `span.price.unwrapped-only#r-price`, `button.btn.solid.unwrapped-only#r-add` "Add to basket", `button.btn#r-back` "Put it back"
- `.btn`: inline-flex, centred, gap 8px, padding 11px 20px, radius 999px, 1px `--cream-3` border, no background, 15px weight 500, background/colour/border transitions .2s. Hover: `--cream` background and border, `--wall` text. `.btn.solid` starts in that state and hovers to `--gold`.
- `.unwrap` is hidden unless `.reader.wrapped`. `.reader.wrapped .unwrapped-only` is `display: none`.
- `button.close#close` (`aria-label="Close"`): absolute, z-index 3, top 20px, right `--gutter`, 44px circle, 1px `--cream-3` border, `rgba(0,0,0,.2)`, opacity 0 → 1 with `transition: opacity .4s .4s`. Icon 16px: `viewBox="0 0 16 16"`, stroke `currentColor` 1.6, `path d="M2 2l12 12M14 2L2 14"`.

### 4.8 Toast `div.toast#toast`

- Fixed, z-index 60, left 50%, bottom 24px, `translate(-50%, 20px)`, opacity 0; `.on` gives `translate(-50%, 0)` and opacity 1 (.3s). Padding 12px 18px, radius 999px, `--cream` on `--wall` text, 14px, centred, max-width `calc(100% - 32px)`, no pointer events.

### 4.9 Data (verbatim)

Fields: `t` title, `st` short title for the spine, `a` author, `y` year, `p` pages, `mood` list, `s` binding, `c`/`c2` colours, `ink` lettering colour, `first` first line, `note` blind-date note, `blurb`, `price` in pounds. Order matters: book `i` goes on shelf `i % 3`.

```js
const BOOKS = [
  { t: 'Moby-Dick', a: 'Herman Melville', y: 1851, p: 640, mood: ['sea'], s: 'cloth', c: '#1f3d5c', first: 'Call me Ishmael.', note: 'A captain who cannot let something go', blurb: 'A whaling voyage that turns into one man\'s private war with the sea.', price: 14 },
  { t: 'Pride and Prejudice', a: 'Jane Austen', y: 1813, p: 380, mood: ['love'], s: 'label', c: '#a8505a', first: 'It is a truth universally acknowledged, that a single man in possession of a good fortune, must be in want of a wife.', note: 'Five sisters, one very proud man', blurb: 'The Bennet sisters, their mother\'s plans, and a lot of misjudged first impressions.', price: 10 },
  { t: 'A Tale of Two Cities', a: 'Charles Dickens', y: 1859, p: 470, mood: ['cities'], s: 'split', c: '#2f2b2a', c2: '#b8372b', ink: '#efe6d2', first: 'It was the best of times, it was the worst of times, it was the age of wisdom, it was the age of foolishness…', note: 'London, Paris and a revolution', blurb: 'London and Paris in the years before and during the French Revolution.', price: 12 },
  { t: 'Anna Karenina', a: 'Leo Tolstoy', y: 1878, p: 860, mood: ['love'], s: 'cloth', c: '#5e1f2a', first: 'Happy families are all alike; every unhappy family is unhappy in its own way.', note: 'A long Russian winter of the heart', blurb: 'An affair in St Petersburg society, told alongside a farmer\'s search for a good life. Constance Garnett\'s translation.', price: 16 },
  { t: 'Mrs Dalloway', a: 'Virginia Woolf', y: 1925, p: 220, mood: ['cities'], s: 'paper', c: '#d9b44a', ink: '#2a2118', first: 'Mrs. Dalloway said she would buy the flowers herself.', note: 'One June day in London', blurb: 'A single day in London as Clarissa Dalloway gets ready for a party.', price: 9 },
  { t: 'The Great Gatsby', a: 'F. Scott Fitzgerald', y: 1925, p: 200, mood: ['love', 'cities'], s: 'stripe', c: '#173b4a', c2: '#c9a24a', ink: '#efe6d2', first: 'In my younger and more vulnerable years my father gave me some advice that I\'ve been turning over in my mind ever since.', note: 'Parties across the bay', blurb: 'A summer of parties on Long Island, and the man who throws them.', price: 9 },
  { t: 'Frankenstein', a: 'Mary Shelley', y: 1818, p: 280, mood: ['ghosts'], s: 'split', c: '#2a3a2e', c2: '#9fb59a', ink: '#efe6d2', first: 'You will rejoice to hear that no disaster has accompanied the commencement of an enterprise which you have regarded with such evil forebodings.', note: 'Someone builds something they shouldn\'t', blurb: 'A young scientist makes a creature, and then runs from what he has made.', price: 10 },
  { t: 'Jane Eyre', a: 'Charlotte Brontë', y: 1847, p: 530, mood: ['love'], s: 'cloth', c: '#3e2a4a', first: 'There was no possibility of taking a walk that day.', note: 'A governess and a locked attic', blurb: 'An orphan becomes a governess at Thornfield Hall, where something is very wrong.', price: 12 },
  { t: 'Dracula', a: 'Bram Stoker', y: 1897, p: 420, mood: ['ghosts'], s: 'paper', c: '#7d1a1f', ink: '#efe6d2', first: 'Left Munich at 8:35 P. M., on 1st May, arriving at Vienna early next morning; should have arrived at 6:46, but train was an hour late.', note: 'Told in letters and diaries', blurb: 'Diaries, letters and newspaper cuttings follow a count from Transylvania to Whitby.', price: 11 },
  { t: 'Alice\'s Adventures in Wonderland', st: 'Alice in Wonderland', a: 'Lewis Carroll', y: 1865, p: 160, mood: ['childhood'], s: 'stripe', c: '#3f6e8c', c2: '#e9e1cf', ink: '#efe6d2', first: 'Alice was beginning to get very tired of sitting by her sister on the bank, and of having nothing to do…', note: 'Down a rabbit hole', blurb: 'A girl follows a rabbit underground into a world that runs on nonsense.', price: 8 },
  { t: 'The Picture of Dorian Gray', st: 'Dorian Gray', a: 'Oscar Wilde', y: 1890, p: 250, mood: ['ghosts'], s: 'label', c: '#2c4a3e', first: 'The studio was filled with the rich odour of roses, and when the light summer wind stirred amidst the trees of the garden, there came through the open door the heavy scent of the lilac…', note: 'A portrait that ages instead', blurb: 'A beautiful young man stays young while his portrait keeps the score.', price: 10 },
  { t: 'Peter Pan', a: 'J. M. Barrie', y: 1911, p: 190, mood: ['childhood'], s: 'split', c: '#2e5b3c', c2: '#e6c35c', ink: '#efe6d2', first: 'All children, except one, grow up.', note: 'Second star to the right', blurb: 'The Darling children fly to Neverland with a boy who won\'t grow up.', price: 8 },
  { t: 'Treasure Island', a: 'Robert Louis Stevenson', y: 1883, p: 290, mood: ['sea', 'childhood'], s: 'paper', c: '#c5602c', ink: '#211a14', first: 'Squire Trelawney, Dr. Livesey, and the rest of these gentlemen having asked me to write down the whole particulars about Treasure Island…', note: 'A map, a ship, a one-legged cook', blurb: 'Young Jim Hawkins finds a treasure map and goes to sea with the wrong crew.', price: 9 },
  { t: 'The Time Machine', a: 'H. G. Wells', y: 1895, p: 120, mood: ['time'], s: 'stripe', c: '#2b2d3a', c2: '#8fa4b8', ink: '#efe6d2', first: 'The Time Traveller (for so it will be convenient to speak of him) was expounding a recondite matter to us.', note: 'Eight hundred thousand years ahead', blurb: 'An inventor travels to the year 802,701 and does not like what he finds.', price: 8 },
  { t: 'Wuthering Heights', a: 'Emily Brontë', y: 1847, p: 400, mood: ['love', 'ghosts'], s: 'cloth', c: '#4a4a3a', first: '1801.—I have just returned from a visit to my landlord—the solitary neighbour that I shall be troubled with.', note: 'Wind on the moors, and revenge', blurb: 'Two families on the Yorkshire moors, and a love that turns into revenge.', price: 11 },
  { t: 'Great Expectations', a: 'Charles Dickens', y: 1861, p: 540, mood: ['cities', 'childhood'], s: 'label', c: '#5a3a24', first: 'My father\'s family name being Pirrip, and my Christian name Philip, my infant tongue could make of both names nothing longer or more explicit than Pip.', note: 'A secret benefactor', blurb: 'An orphan from the marshes is made a gentleman by someone he doesn\'t know.', price: 12 },
  { t: 'The Secret Garden', a: 'Frances Hodgson Burnett', y: 1911, p: 300, mood: ['childhood'], s: 'split', c: '#3d5c3a', c2: '#d9a3a0', ink: '#efe6d2', first: 'When Mary Lennox was sent to Misselthwaite Manor to live with her uncle everybody said she was the most disagreeable-looking child ever seen.', note: 'A key buried in the soil', blurb: 'A lonely girl finds a locked garden and brings it, and herself, back to life.', price: 8 },
  { t: 'Heart of Darkness', a: 'Joseph Conrad', y: 1899, p: 110, mood: ['sea'], s: 'paper', c: '#1d1d1b', ink: '#d2b06a', first: 'The Nellie, a cruising yawl, swung to her anchor without a flutter of the sails, and was at rest.', note: 'Up a river, into the dark', blurb: 'A riverboat captain travels up the Congo to find an ivory trader called Kurtz.', price: 8 },
  { t: 'The Wind in the Willows', st: 'Wind in the Willows', a: 'Kenneth Grahame', y: 1908, p: 230, mood: ['childhood'], s: 'cloth', c: '#4f6b3a', first: 'The Mole had been working very hard all the morning, spring-cleaning his little home.', note: 'Messing about in boats', blurb: 'Mole, Rat, Badger and the reckless Mr Toad along an English river.', price: 9 },
  { t: 'The Hound of the Baskervilles', st: 'The Hound', a: 'Arthur Conan Doyle', y: 1902, p: 250, mood: ['ghosts'], s: 'stripe', c: '#3a2e24', c2: '#b08a5c', ink: '#efe6d2', first: 'Mr. Sherlock Holmes, who was usually very late in the mornings, save upon those not infrequent occasions when he was up all night, was seated at the breakfast table.', note: 'Something howling on Dartmoor', blurb: 'Holmes and Watson look into a family curse on the edge of Dartmoor.', price: 9 },
  { t: 'To the Lighthouse', a: 'Virginia Woolf', y: 1927, p: 240, mood: ['sea', 'time'], s: 'label', c: '#5b7f8c', first: '"Yes, of course, if it\'s fine tomorrow," said Mrs. Ramsay.', note: 'A trip that takes ten years', blurb: 'A family\'s summers on Skye, and the trip to the lighthouse they keep putting off.', price: 9 },
  { t: 'Middlemarch', a: 'George Eliot', y: 1871, p: 880, mood: ['love', 'time'], s: 'cloth', c: '#2d4d5c', first: 'Miss Brooke had that kind of beauty which seems to be thrown into relief by poor dress.', note: 'A whole town, one chapter a week', blurb: 'Life in an English market town, and the people who want to do some good in it.', price: 15 },
  { t: 'The Age of Innocence', st: 'Age of Innocence', a: 'Edith Wharton', y: 1920, p: 340, mood: ['love', 'cities'], s: 'split', c: '#e6dccb', c2: '#6a2d3a', ink: '#2a221a', first: 'On a January evening of the early seventies, Christine Nilsson was singing in Faust at the Academy of Music in New York.', note: 'Old New York, and good manners', blurb: 'A New York lawyer is engaged to the right woman and in love with her cousin.', price: 10 },
  { t: 'Little Women', a: 'Louisa May Alcott', y: 1868, p: 520, mood: ['childhood'], s: 'paper', c: '#8c3b4a', ink: '#efe6d2', first: '"Christmas won\'t be Christmas without any presents," grumbled Jo, lying on the rug.', note: 'Four sisters growing up', blurb: 'The four March sisters grow up in Massachusetts while their father is at war.', price: 9 },
  { t: 'The Odyssey', a: 'Homer', y: '8th c. BC', p: 380, mood: ['sea', 'time'], s: 'cloth', c: '#6a3a1e', first: 'Tell me, O muse, of that ingenious hero who travelled far and wide after he had sacked the famous town of Troy.', note: 'The longest way home', blurb: 'Odysseus takes ten years to get home from Troy. Samuel Butler\'s prose translation.', price: 11 },
  { t: 'Twenty Thousand Leagues Under the Sea', st: '20,000 Leagues', a: 'Jules Verne', y: 1870, p: 430, mood: ['sea'], s: 'stripe', c: '#12384a', c2: '#3f8aa0', ink: '#efe6d2', first: 'The year 1866 was signalised by a remarkable incident, a mysterious and puzzling phenomenon, which doubtless no one has yet forgotten.', note: 'A submarine and its strange captain', blurb: 'Three men are picked up by Captain Nemo\'s submarine and taken around the world underwater.', price: 10 },
  { t: 'The Turn of the Screw', st: 'Turn of the Screw', a: 'Henry James', y: 1898, p: 130, mood: ['ghosts'], s: 'label', c: '#3b3a44', first: 'The story had held us, round the fire, sufficiently breathless…', note: 'Read it with the lights on', blurb: 'A governess believes two children are being visited by ghosts. Or does she?', price: 8 },
  { t: 'Orlando', a: 'Virginia Woolf', y: 1928, p: 300, mood: ['time', 'love'], s: 'split', c: '#c9a24a', c2: '#2a3a5c', ink: '#2a221a', first: 'He—for there could be no doubt of his sex, though the fashion of the time did something to disguise it—was in the act of slicing at the head of a Moor which swung from the rafters.', note: 'One life, four hundred years', blurb: 'A young nobleman lives for four centuries and wakes up one day as a woman.', price: 10 },
];
const MOODS = { all: 'All', sea: 'The sea', love: 'Love', ghosts: 'Ghosts', cities: 'Cities', childhood: 'Childhood', time: 'Time' };
```

## 5. The shelf and the 3D book (CSS 3D, no canvas)

### 5.1 Spine generation

One seeded generator, `const r = seeded(7)`, is used for all sizes, so the shelf is identical on every load:

```js
function seeded(a) { return () => { a |= 0; a = a + 0x6D2B79F5 | 0; let t = Math.imul(a ^ a >>> 15, 1 | a); t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t; return ((t ^ t >>> 14) >>> 0) / 4294967296; }; }
function lum(hex) { const c = [1, 3, 5].map((i) => parseInt(hex.slice(i, i + 2), 16) / 255); return 0.2126 * c[0] + 0.7152 * c[1] + 0.0722 * c[2]; }
```

For each book, in order:

1. `ink = b.ink || (lum(b.c) > 0.5 ? '#2a221a' : '#efe6d2')`.
2. Height `h = Math.round(186 + r() * 56 - (b.s === 'paper' ? 20 : 0))` px. Paperbacks are shorter.
3. Width `w = Math.round(clamp(17 + b.p / 26, 21, 50))` px, so thick books are thick.
4. A second call, `r() < 0.09`, adds the class `tilt` (leaning by -4°).
5. Create `button.spine.s-{style}` with inline `--c`, `--c2` (falls back to `--c`), `--ink`, `width` and `height`, `data-i`, and `aria-label="{title} by {author}"`.
6. Contents: `span.sp-mark`, `span.sp-title` (the short title if there is one), `span.sp-author` (last word of the author's name), and `span.wrap > span.note` with the blind-date note. Escape `&`, `<` and `"`.
7. Once `document.fonts.ready` has resolved, in the next animation frame, shrink long text to fit (measuring earlier would measure the fallback font). Because the text is rotated, its rendered *height* is its length. If the title is longer than `h - 72`, multiply its font size by `(h - 72) / length`. If the note is longer than `h - 16`, set its size to `15 * (h - 16) / length` px.

You can check the generator against these results (height × natural width): Moby-Dick 187×42 tilted, Pride and Prejudice 241×32, A Tale of Two Cities 215×35, Anna Karenina 212×50, Mrs Dalloway 197×25, The Great Gatsby 200×25, Frankenstein 229×28, Dracula 182×33, Treasure Island 175×28 (the shortest), The Wind in the Willows 232×26 tilted, To the Lighthouse 210×26 tilted, Middlemarch 191×50, Orlando 237×29. Only those three books lean.

### 5.2 Filling the shelf

`fillShelves()` widens the spines so each shelf looks full. It runs at once, again on `document.fonts.ready`, and on every resize:

```js
function fillShelves() {
  const wide = innerWidth >= 960;
  rows.forEach((row) => {
    const spines = [...row.querySelectorAll('.spine')];
    const other = [...row.children].filter((c) => !c.classList.contains('spine')).reduce((s, c) => s + c.getBoundingClientRect().width + 16, 0);
    const natural = spines.reduce((s, el) => s + BOOKS[el.dataset.i].w + 2, 0);
    const avail = row.parentElement.clientWidth - 44 - other;
    const k = wide ? clamp(avail / natural, 1, 1.8) : 1;
    spines.forEach((el) => { el.style.width = `${Math.round(BOOKS[el.dataset.i].w * k)}px`; });
  });
}
```

The cap of 1.8 means the shelves are not always full to the edge on very wide screens. That is intended.

### 5.3 Book size and the transform helper

- `sizes()`: `H = round(min(innerHeight * (innerWidth < 960 ? 0.44 : 0.66), 520))`, then `H = min(H, round((innerWidth - 40) / 2 / 0.66))` so the open spread fits the screen. `W = round(H * 0.66)`.
- Thickness keeps the spine's proportions: `D = round(clamp(b.w * H / b.h, 16, 70))`.
- `place(x, y, rx, ry, s)` returns `` `translate3d(${x}px, ${y}px, 0) rotateX(${rx}deg) rotateY(${ry}deg) scale(${s})` ``.

### 5.4 Building the book

`#book3d` is `W`×`H`, absolute at 0/0, `transform-style: preserve-3d`, `transition: transform .9s cubic-bezier(.6,0,.2,1)`, `will-change: transform`. Every face has class `f`: absolute at 0/0 with `backface-visibility: hidden`. The markup is a template string:

```js
function bookHTML(b, W, H, D) {
  const cv = (extra = '') => `<div class="f cv s-${b.s}" style="width:${W}px;height:${H}px;--c:${b.c};--c2:${b.c2 || b.c};--ink:${b.ink};${extra}">
      <span class="t">${esc(b.t)}</span>${b.s === 'cloth' || b.s === 'label' ? '<span class="orn"></span>' : ''}<span class="a">${esc(b.a)}</span></div>`;
  return `
    <div class="f b-back" style="width:${W}px;height:${H}px;--c:${b.c};transform:rotateY(180deg) translateZ(${D / 2}px)"></div>
    <div class="f b-edge" style="width:${D - 4}px;height:${H - 8}px;left:${(W - D + 4) / 2}px;top:4px;transform:rotateY(90deg) translateZ(${W / 2 - 3}px)"></div>
    <div class="f b-top" style="width:${W - 6}px;height:${D - 4}px;top:${(H - D + 4) / 2}px;left:0;transform:rotateX(90deg) translateZ(${H / 2 - 4}px)"></div>
    <div class="f b-top" style="width:${W - 6}px;height:${D - 4}px;top:${(H - D + 4) / 2}px;left:0;transform:rotateX(-90deg) translateZ(${H / 2 - 4}px)"></div>
    <div class="f b-pages" style="width:${W - 6}px;height:${H - 8}px;top:4px;--accent:${b.c};transform:translateZ(${D / 2 - 2}px)">
      <div class="chap">${b.t === 'The Odyssey' ? 'BOOK I' : 'CHAPTER I'}</div>
      <p class="first" style="margin:0">${esc(b.first)}</p>
      <div class="more"><i style="width:96%"></i><i style="width:88%"></i><i style="width:93%"></i><i style="width:70%"></i></div>
      <div class="folio">MARGINALIA EDITION · 1</div>
    </div>
    <div class="f b-spine spine s-${b.s}" style="width:${D}px;height:${H}px;left:${(W - D) / 2}px;--c:${b.c};--c2:${b.c2 || b.c};--ink:${b.ink};transform:rotateY(-90deg) translateZ(${W / 2}px)">
      <span class="sp-title" style="font-size:${Math.min(16, D * 0.38)}px">${esc(b.st || b.t)}</span>
    </div>
    <div class="f b-cover" id="cover" style="width:${W}px;height:${H}px;transform:translateZ(${D / 2}px)">
      ${cv()}
      <div class="f cv-in" style="width:${W}px;height:${H}px;--end:${b.c2 && b.c2 !== b.c ? b.c2 : '#c9b48a'}"></div>
      <div class="wrapper" id="wrapper"><span class="note">${esc(b.note)}</span></div>
    </div>`;
}
```

Face styles:

```css
.b-pages { background: #f6efdf; box-shadow: inset 6px 0 14px rgba(0,0,0,.18); padding: 11% 11% 9%; color: #2b2219; display: flex; flex-direction: column; }
.b-pages .chap { font-family: "Libre Caslon Text", serif; font-size: 11px; letter-spacing: .3em; text-align: center; margin-bottom: 18%; opacity: .7; }
.b-pages .first { font-family: var(--display); font-size: clamp(15px, 1.6vw, 21px); line-height: 1.5; font-variation-settings: "opsz" 16; text-wrap: pretty; }
.b-pages .first::first-letter { float: left; font-size: 3.3em; line-height: .86; padding: .04em .08em 0 0; font-family: "Libre Caslon Text", serif; color: var(--accent, #8a2f22); }
.b-pages .more { margin-top: 12px; display: grid; gap: 9px; }
.b-pages .more i { display: block; height: 7px; border-radius: 3px; background: rgba(43,34,25,.1); }
.b-pages .folio { margin-top: auto; text-align: center; font-size: 10px; letter-spacing: .14em; opacity: .5; font-family: "Libre Caslon Text", serif; }
.b-cover { transform-style: preserve-3d; transform-origin: 0 50%; transition: transform 1.1s cubic-bezier(.5,0,.2,1); }
.b-cover .f { width: 100%; height: 100%; }
.cv { display: flex; flex-direction: column; justify-content: space-between; padding: 12% 10%; color: var(--ink); background: var(--c); border-radius: 0 3px 3px 0; box-shadow: inset 4px 0 0 rgba(0,0,0,.18), inset 9px 0 8px -6px rgba(0,0,0,.4); overflow: hidden; }
.cv::after { content: ""; position: absolute; inset: 0; background: linear-gradient(105deg, rgba(255,255,255,.14), rgba(255,255,255,0) 40%, rgba(0,0,0,.12)); pointer-events: none; }
.cv .t { line-height: 1.02; text-align: center; }
.cv .a { text-align: center; font-size: 13px; letter-spacing: .14em; text-transform: uppercase; opacity: .85; }
.cv .orn { align-self: center; width: 46%; aspect-ratio: 1; border-radius: 50%; border: 1.5px solid currentColor; opacity: .5; }
.cv.s-cloth { border: 0; outline: 2px solid var(--gold2, #e1c17a); outline-offset: -14px; color: var(--gold2, #e1c17a); background: var(--c); }
.cv.s-cloth .t { font-family: "Libre Caslon Text", serif; font-weight: 700; font-size: 26px; letter-spacing: .06em; text-transform: uppercase; }
.cv.s-paper .t { font-family: "Oswald", sans-serif; font-weight: 600; font-size: 40px; text-transform: uppercase; text-align: left; }
.cv.s-paper .a { text-align: left; }
.cv.s-split { background: linear-gradient(var(--c2) 0 0) top / 100% 38% no-repeat, var(--c); }
.cv.s-split .t { font-family: "Abril Fatface", serif; font-size: 34px; }
.cv.s-label .t { font-family: "Libre Caslon Text", serif; font-size: 24px; color: #2a221a; background: #efe6d2; padding: 16px 12px; outline: 1px solid rgba(0,0,0,.3); outline-offset: -5px; }
.cv.s-stripe { background: repeating-linear-gradient(90deg, var(--c) 0 9px, var(--c2) 9px 12px); }
.cv.s-stripe .t { font-family: "Josefin Sans", sans-serif; font-weight: 700; font-size: 24px; letter-spacing: .1em; text-transform: uppercase; background: var(--c); padding: 14px 8px; }
.cv.s-stripe .a, .cv.s-paper .a { background: var(--c); padding: 4px; }
.cv-in { transform: rotateY(180deg); background:
    radial-gradient(circle at 25% 25%, rgba(0,0,0,.1) 2px, transparent 3px) 0 0 / 22px 22px,
    radial-gradient(circle at 75% 75%, rgba(0,0,0,.08) 2px, transparent 3px) 0 0 / 22px 22px, var(--end, #c9b48a); border-radius: 3px 0 0 3px; box-shadow: inset -8px 0 14px rgba(0,0,0,.25); }
.wrapper { position: absolute; inset: -3px; transform: translateZ(1.5px); background: repeating-linear-gradient(0deg, rgba(0,0,0,.05) 0 1px, transparent 1px 5px), #b08a5c; border-radius: 2px; transition: transform .8s cubic-bezier(.6,0,.4,1), opacity .5s .3s; display: grid; place-items: center; backface-visibility: hidden; }
.wrapper::before, .wrapper::after { content: ""; position: absolute; background: #e9dcc0; }
.wrapper::before { left: calc(50% - 2px); top: 0; bottom: 0; width: 4px; }
.wrapper::after { top: calc(50% - 2px); left: 0; right: 0; height: 4px; }
.wrapper .note { position: relative; z-index: 1; font-family: "Caveat", cursive; font-size: 26px; font-weight: 600; color: #2a1d12; background: #f1e8d4; padding: 12px 18px; max-width: 80%; text-align: center; line-height: 1.15; transform: rotate(-3deg); box-shadow: 0 3px 8px rgba(0,0,0,.25); }
.wrapper.torn { transform: translateZ(1.5px) translate(120%, -30%) rotate(24deg); opacity: 0; }
.b-spine { display: flex; align-items: center; justify-content: center; }
.b-spine .sp-title { font-size: 13px; }
.b-edge { background: repeating-linear-gradient(90deg, #efe6d2 0 1px, #d9cdb4 1px 2px); }
.b-top { background: repeating-linear-gradient(0deg, #efe6d2 0 1px, #d9cdb4 1px 2px); }
.b-back { background: var(--c); }
```

- The page block, spine, back and edges stay still. Only `#cover` turns, on its left edge (`transform-origin: 0 50%`). It is itself a 3D group: the front board, the endpaper (rotated 180° so it faces inwards) and, for a blind date, the wrapping paper 1.5px in front.
- The endpaper uses the book's second colour when it has one, otherwise `#c9b48a`, with a small dot pattern on a 22px grid.
- The drop cap takes the book's main colour through `--accent`.
- `.cv .orn`, a plain ring, appears only on cloth and label covers.

### 5.5 Resting positions

| state | wide (`innerWidth >= 960`) | narrow |
|---|---|---|
| in the shelf | centre of the spine's rect, `rotateY(90)`, scale `rect.height / H` | same |
| closed, presented | `x = innerWidth*0.36 - W/2`, `y = innerHeight/2 - H/2`, `place(x, y, 8, -26, 1)` | `x = innerWidth/2 - W/2`, `y = innerHeight*0.1`, same angles |
| open | `place(x + W*0.45, y, 4, -6, 1)` | `place(innerWidth/2, y, 4, -6, 1)`, so the hinge is at mid-screen |
| cover when open | `translateZ(D/2 px) rotateY(-168deg)` | same |

At `rotateY(90)` the viewer sees the spine face edge-on in the exact place of the shelf spine, which is what makes the hand-over invisible.

## 6. Interactions

### 6.1 Taking a book down

A click listener on `#shelves` finds the closest `.spine` and calls `openBook`. It does nothing if a book is already open.

1. Build the book, size `#book3d`, and read the spine's `getBoundingClientRect()`.
2. With `transition: none`, place the book over the spine (row 1 of the table above). Add `.on` to the reader. Toggle `.wrapped` from the blind switch; when it is off, remove `#wrapper`.
3. Add `.out` to the spine, which slides up 110% and fades. Fill the panel.
4. After two nested `requestAnimationFrame`s, restore the transition, add `.show`, and move to the presented position.
5. If not wrapped, open the cover 900 ms later (0 ms with reduced motion).
6. Focus "Put it back" straight away with `preventScroll`.

### 6.2 Panel text

- Normal: meta `` `${y} · ${binding}, ${p} pages` ``, where binding is "Cloth hardback" for cloth, "Paperback" for paper and "Hardback" otherwise. Title, author, blurb, one tag per mood (using the MOODS label) and `£{price}`.
- Wrapped: meta "Blind date", title is the note in curly quotes (`“…”`), author line "Unwrap it to find out what it is.".

### 6.3 Unwrapping

"Unwrap it" adds `.torn` to the wrapper (it flies off with `translate(120%, -30%) rotate(24deg)` and fades), removes `.wrapped` from the reader, refills the panel with the real details, and opens the cover after 650 ms. The shelf stays wrapped.

### 6.4 Putting it back

"Put it back", the close button, a click on the veil and Escape all call `closeBook`:

1. Clear the open state, close the cover and remove `.show`.
2. After 500 ms, move the book back over its spine. The spine is still shifted up by 110%, so add `spine.offsetHeight * 1.1` to the measured y.
3. After another 900 ms, when the .9s flight has finished, remove `.on` and `.wrapped`, remove `.out` so the spine drops back in, and focus the spine with `preventScroll`.
4. With reduced motion both delays are 0.

### 6.5 Filters and blind dates

- Choosing a mood sets `aria-pressed` on the chips and toggles `.dim` on every shelf spine whose `mood` list does not include it. Dimmed books stay clickable. "All" clears the dimming.
- The blind switch toggles `aria-pressed`, toggles `body.blind-on` (which fades in every `.wrap`) and rewrites the spines' `aria-label` to `A wrapped book: {note}`, or back again. Filters and blind dates combine.

### 6.6 Dragging, basket and events

- Each shelf row can be dragged sideways with a mouse only (touch uses native scrolling). Record `clientX` and `scrollLeft` on pointerdown; on window pointermove set `scrollLeft = s0 - dx`. Add `.dragging` once the movement passes 4px. A capturing click listener cancels the click if the pointer moved more than 6px, so a drag never opens a book.
- "Add to basket" raises the count in the nav and toasts `` `${title} is in your basket. This is a demo, so there's no checkout.` `` The book stays open and can be added again.
- "Save me a chair" changes the button to "Chair saved", disables it, and toasts `` `We'd save you a chair for ${data-event}. This is a demo, so nothing was booked.` ``
- A toast shows for 2600 ms; a new one restarts the timer.

## 7. Motion

All motion is CSS transitions started by class or inline-style changes. There is no animation loop, no scroll-driven motion and no entrance animation.

| what | duration and easing |
|---|---|
| spine lift on hover (-14px), dim, tilt | transform .35s `cubic-bezier(.3,.7,.2,1)`, opacity .35s, filter .35s |
| spine leaving (`.out`, up 110%) | transform .45s ease-in, opacity .2s after .25s |
| book flight and re-angling | .9s `cubic-bezier(.6,0,.2,1)` |
| cover swing | 1.1s `cubic-bezier(.5,0,.2,1)` |
| wrapping paper torn off | transform .8s `cubic-bezier(.6,0,.4,1)`, opacity .5s after .3s |
| veil / panel / close button | .5s / .5–.6s after .5s / .4s after .4s |
| shelf wrapping fades in | .4s |
| chips, buttons, toggle track | .2s; the toggle knob .25s |
| toast | .3s |

Timeline of a normal opening: 0 ms the spine slides up as the book appears in its place; 0–900 ms it flies out and turns; from 900 ms the cover opens while the book shifts right and flattens; the panel arrives between 500 and 1100 ms.

## 8. Responsive behaviour

One breakpoint, plus the JS test `innerWidth >= 960`.

**Above 960px:** two-column hero, spines widened to fill the shelf, the book left of centre with the panel at the right.

**At 960px and below (`@media (max-width: 960px)`):**

- The hero becomes one column (text, then the bookcase) with 40px bottom padding. The wall keeps its 14px margin so the frame is not cut off.
- Events, the section heads and the visit block become one column. The section paragraph aligns to the start.
- Every nav link except the basket is hidden.
- The reader panel moves to the bottom: `top: auto; bottom: 20px`, left and right `--gutter`, width auto, sliding up from `translateY(30px)`. Its title is 30px, the author 17px with a 10px bottom margin. The blurb, tags and meta line are hidden, so the book and the buttons fit.

- In the open book, the chapter heading has a 10% bottom margin instead of 18% and the folio line is hidden, so the first lines fit the smaller page.

**A phone on its side**, `(max-height: 520px) and (orientation: landscape)`: the hero uses `align-items: start`, so the headline starts level with the shelves instead of below the screen. The intro gap is 18px, and its text is 15px with a 12px top margin.

**From JS, below 960px:**

- Spines keep their natural width (`k = 1`) and each shelf scrolls sideways by itself. The page must never scroll sideways.
- The book is up to 44% of the viewport height, sits 10% from the top and opens around the middle of the screen; the width rule in 5.3 makes the open spread fit.

An open book is not repositioned when the window is resized. It keeps the size and place it was opened with.

## 9. Performance

- There is no render loop. When nothing is being opened, hovered or dragged, the page is idle.
- The whole page is one HTML file of under 50 KB plus fonts. There are no images, canvases or libraries.
- Only `transform`, `opacity` and `filter` are animated. `#book3d` has `will-change: transform`.
- Only one 3D book exists at a time. Its markup is rebuilt with `innerHTML` for each opening.
- Text fitting runs once per spine, in the frame after the fonts are ready. `fillShelves` measures each row and then writes widths, on load, when the fonts are ready and on resize.
- Shelf clicks use one delegated listener.

## 10. Accessibility and honesty

- Every book is a real button with a full label ("Moby-Dick by Herman Melville", or "A wrapped book: …" in blind mode, so the title is not given away). Moods are a labelled group of `aria-pressed` buttons, and the blind switch uses `aria-pressed`.
- The flat stacks and the bookend are `aria-hidden`.
- The reader is a labelled modal dialog. Focus moves to "Put it back" on opening and returns to the spine on closing. Escape closes it.
- The reference build does not trap focus, does not lock page scrolling behind the reader, and does not mark the toast as a live region. Match it, or improve these three without changing how anything looks.
- `prefers-reduced-motion: reduce` sets the transitions on the book, cover, spines and wrapper to .01s, and JS drops its delays to 0. Everything still works; it just cuts.
- Honesty: the footer disclaimer and the wording of both toasts ("This is a demo…") must stay. No data leaves the page and there is no checkout.

## 11. Acceptance checklist

1. At 1280px wide the headline "A small bookshop in Bristol, mostly old books." is at the left, and a brown-framed bookcase with three planks fills the right. All text is cream on bottle green.
2. There are 28 books: 10 on the first shelf, 9 on each of the others. The first shelf runs Moby-Dick, Anna Karenina, Frankenstein, Alice in Wonderland, Treasure Island, Great Expectations, Wind in the Willows, Middlemarch, The Odyssey, Orlando, then a flat stack of four.
3. Moby-Dick, Wind in the Willows and To the Lighthouse lean to the left. Reloading gives exactly the same shelf.
4. The five bindings are easy to tell apart, and spine titles read top to bottom without being cut.
5. Shelf 2 starts with a brass bookend and ends with a tilted handwritten card, "Staff picks, take one!". Shelf 3 starts with a flat stack of three.
6. Hovering a spine lifts it 14px. Choosing "Ghosts" fades every book except Frankenstein, Dracula, Dorian Gray, Wuthering Heights, The Hound and Turn of the Screw.
7. Clicking Pride and Prejudice: the spine slides out, the book flies from exactly that place, turns to show a cover with a cream label and a ring, then opens to "CHAPTER I" and "It is a truth universally acknowledged…" with a coloured drop cap.
8. The Odyssey opens at "BOOK I" instead.
9. The panel for Moby-Dick reads "1851 · Cloth hardback, 640 pages", the title, the author, the blurb, a "The sea" tag, "£14" and two buttons.
10. "Put it back", ×, the dark background and Escape all close the book, which flies back into its gap. Focus returns to that spine.
11. With "Blind date with a book" on, every spine is wrapped in brown paper with cream string and a handwritten note. Opening one shows a parcel and no title; "Unwrap it" throws the paper off to the upper right, then the book opens and the panel shows the real title and price.
12. "Add to basket" raises the nav count and shows a toast that says there is no checkout. "Save me a chair" turns into a disabled "Chair saved".
13. Dragging a shelf with the mouse scrolls it when it overflows and never opens a book by accident.
14. On a 390px phone the text comes first, each shelf scrolls sideways on its own, the page itself does not, and an open book fits above a compact panel.
15. With reduced motion on, books appear and open at once with no flight.
