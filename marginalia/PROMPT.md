# Marginalia: recreation prompt

A one-page site for Marginalia, a small second-hand bookshop in Bristol. The page opens on a real three.js bookcase of 28 public-domain classics. Take a book down, open it, and turn its pages: every one has its real opening pages, set in type, with notes left in the margins by earlier owners. Or wrap the whole shelf in brown paper and choose a book by one handwritten line. Live page: https://emp0-landing.vercel.app/services/web-design/marginalia

Paste everything below the line into the model.

---

Build a single-page website for "Marginalia", a sample bookshop. Every value below comes from the reference build. Use them exactly; do not round, restyle or add features. Code blocks are verbatim from the reference unless a line says otherwise.

## 1. Deliverable and tech constraints

- A static `index.html` (about 150 KB) next to an `assets/` folder (about 3.8 MB). One inline `<style>`, one inline `<script type="module">` at the end of `<body>`. No build step, no npm, no framework and no animation library.
- `<html lang="en">`. Head, in this order:
  - `<meta charset="utf-8">`
  - `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`
  - `<title>Marginalia Books</title>`
  - `<meta name="description" content="A small bookshop in Bristol. A sample business by Emp0.">`
  - `<meta name="theme-color" content="#1a0e08">`
  - A favicon as an inline SVG data URI. Decoded, it is three books: `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><rect x="4" y="3" width="5" height="18" fill="#c9a24a"/><rect x="10" y="5" width="4" height="16" fill="#b5452f"/><rect x="15" y="4" width="5" height="17" fill="#e9e1cf" transform="rotate(8 17 12)"/></svg>`
  - Preconnects to `https://fonts.googleapis.com` and `https://fonts.gstatic.com` (crossorigin), the Google Fonts stylesheet (section 4), the `<style>` block, then this import map:

```html
<script type="importmap">{"imports":{"three":"https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.min.js","three/addons/":"https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/"}}</script>
```

- Module imports: `three`, and from `three/addons/`: `geometries/RoundedBoxGeometry.js`, `loaders/GLTFLoader.js`, `loaders/RGBELoader.js`. There is no post-processing.
- The page must work from any folder, and at an address ending in `/marginalia` with no trailing slash, so asset paths are built like this:

```js
const BASE = (location.pathname.match(/^.*\/marginalia(?=\/?$)/) || [location.pathname.replace(/[^/]*$/, '').replace(/\/$/, '')])[0] + '/assets/';
```

- Short helpers used by every code block below:

```js
const $ = (i) => document.getElementById(i);
const reduced = matchMedia('(prefers-reduced-motion: reduce)').matches, coarse = matchMedia('(pointer: coarse)').matches;
const { PI, sin, cos, min, max, abs, round, hypot } = Math;
const clamp = (v, a = 0, b = 1) => min(b, max(a, v)), mix = (a, b, t) => a + (b - a) * t, ss = (a, b, v) => { v = clamp((v - a) / (b - a)); return v * v * (3 - 2 * v); };
const hex = (c) => [1, 3, 5].map((i) => parseInt(c.slice(i, i + 2), 16)), shade = (c, k) => `rgb(${hex(c).map((v) => round(clamp(v * k, 0, 255))).join()})`;
const canvas = (w, h) => { const c = document.createElement('canvas'); c.width = w; c.height = h; return [c, c.getContext('2d')]; };
```

- The page uses native scrolling. Do not add a smooth-scroll library.

## 2. Assets

### 2.1 Textures, models and light (Poly Haven, CC0)

Get the file addresses for each id from `https://api.polyhaven.com/files/{id}`, take the 1k versions, and convert the pictures to webp.

| Poly Haven id | what it is for | maps to take | saved as |
|---|---|---|---|
| `wood_table_worn` | bookcase, notice-board frame, back-room wall | Diffuse, nor_gl, Rough (jpg) | `wood_table_worn_diff.webp`, `_nor.webp`, `_rough.webp`, 1024×1024, quality 82 |
| `book_pattern` | cloth weave on the bindings | nor_gl | `book_pattern_nor.webp`, 512×512, quality 82 |
| `brown_leather` | leather grain on six bindings | nor_gl | `brown_leather_nor.webp`, 512×512, quality 82 |
| `reading_room` | reflections (never visible as a background) | the 1k `.hdr`, 1024×512 | `room.hdr`, 1.6 MB, not converted |
| `bronze_whale_statue` | on the shelf | the 1k glTF | `.gltf`, `.bin`, and `_diff_1k`, `_nor_gl_1k`, `_arm_1k` as 512×512 webp, quality 80 |
| `marble_bust_01` | on the shelf | the 1k glTF | the same, with `_rough_1k` in place of `_arm_1k` |
| `mantel_clock_01` | on the shelf | the 1k glTF | the same as the whale |

- In each `.gltf`, change every image `uri` to the bare `.webp` file name and its `mimeType` to `image/webp`, and every buffer `uri` to the bare `.bin` name, so all the files sit side by side in `assets/`.
- Everything else is drawn in code: covers, spines, labels, paper, print, handwriting, marbled endpapers, page edges, wrapping paper, the green baize and the shop sign. There are no `<img>` elements.

### 2.2 Book texts (Project Gutenberg)

- `assets/texts.json` is one object, `{ "<full title>": ["paragraph", "paragraph", …], … }`, with 27 keys that match the titles in the book data exactly. It is fetched when the page loads. Moby-Dick is not in it: its seven paragraphs are an inline constant, `MOBY`, because it is the first book on the shelf.
- Download the plain-text file of each eBook below. "Starts at" is the beginning of the first paragraph kept, "ends with" the end of the last.

| title (JSON key) | eBook no. | starts at | ends with | paragraphs / words |
|---|---|---|---|---|
| Moby-Dick (inline) | 2701 | Call me Ishmael. Some years ago—never … | … in their huge bake-houses the pyramids. | 7 / 1218 |
| Pride and Prejudice | 1342 | It is a truth universally acknowledged, … | … twenty, I will visit them all.” | 33 / 772 |
| A Tale of Two Cities | 98 | It was the best of times, … | … robbed a farmer’s boy of sixpence. | 5 / 904 |
| Anna Karenina | 1399 | Happy families are all alike; every … | … he had met his wife’s words. | 11 / 781 |
| Mrs Dalloway | 71865 | Mrs. Dalloway said she would buy … | … her old friend Hugh—the admirable Hugh! | 6 / 855 |
| The Great Gatsby | 64317 | In my younger and more vulnerable … | … to herself over the electric stove. | 7 / 853 |
| Frankenstein | 84 | You will rejoice to hear that … | … valuable did he consider my services. | 5 / 850 |
| Jane Eyre | 1260 | There was no possibility of taking … | … Pamela, and Henry, Earl of Moreland. | 15 / 859 |
| Dracula | 345 | 3 May. Bistritz.—Left Munich at 8:35 … | … and rather wanting in natural self-assertion. | 6 / 998 |
| Alice's Adventures in Wonderland | 11 | Alice was beginning to get very … | … leaves, and the fall was over. | 10 / 950 |
| The Picture of Dorian Gray | 174 | The studio was filled with the … | … not in the least like him.” | 11 / 880 |
| Peter Pan | 16 | All children, except one, grow up. … | … Kindergarten school, accompanied by their nurse. | 12 / 793 |
| Treasure Island | 120 | Squire Trelawney, Dr. Livesey, and the … | … “the seafaring man with one leg.” | 9 / 830 |
| The Time Machine | 35 | The Time Traveller (for so it … | … is a fixed and unalterable thing.” | 17 / 800 |
| Wuthering Heights | 768 | 1801—I have just returned from a … | … and other dogs haunted other recesses. | 12 / 827 |
| Great Expectations | 1400 | My father’s family name being Pirrip, … | … partly, to keep myself from crying. | 17 / 761 |
| The Secret Garden | 113 | When Mary Lennox was sent to … | … to the fair boy officer’s face. | 7 / 771 |
| Heart of Darkness | 219 | The Nellie, a cruising yawl, swung … | … of commonwealths, the germs of empires. | 6 / 886 |
| The Wind in the Willows | 289 | The Mole had been working very … | … like a frame round a picture. | 6 / 831 |
| The Hound of the Baskervilles | 2852 | Mr. Sherlock Holmes, who was usually … | … “You may be right.” | 22 / 763 |
| To the Lighthouse | 0100101\* | “Yes, of course, if it’s fine … | … take them whatever comforts one can. | 5 / 778 |
| Middlemarch | 145 | Miss Brooke had that kind of … | … exalted the necessities of genteel life. | 3 / 867 |
| The Age of Innocence | 541 | On a January evening of the … | … his eyes returned to the stage. | 8 / 924 |
| Little Women | 514 | “Christmas won’t be Christmas without any … | … the “pecking” ended for that time. | 26 / 780 |
| The Odyssey | 1727 | Tell me, O Muse, of that … | … make people speak well of him.” | 7 / 852 |
| Twenty Thousand Leagues Under the Sea | 164 | The year 1866 was signalised by … | … but those of the ancient “Constitutionnel.” | 9 / 874 |
| The Turn of the Screw | 209 | The story had held us, round … | … easily judge why when you hear.” | 14 / 923 |
| Orlando | 0200331\* | He—for there could be no doubt … | … stained goose quill in the ink. | 2 / 871 |

- \* These two come from Project Gutenberg Australia (gutenberg.net.au), the rest from gutenberg.org.
- Extraction rules, applied to each file:
  1. Decode as UTF-8, or as Windows-1252 if that fails. Remove carriage returns.
  2. Find the opening sentence, ignoring case and line breaks, and go back to the start of its paragraph.
  3. Remove `[Illustration …]` blocks (they can contain another pair of brackets) and page or footnote markers such as `[Pg 3]` and `[1]`.
  4. Split at blank lines. Join each paragraph's lines with single spaces. Skip paragraphs with no letters in them.
  5. Remove the underscores that mark italics. Turn `--` into an em dash with no spaces round it. Turn straight quotes into curly ones, opening after a space, a bracket, an em dash or an opening quote, closing everywhere else.
  6. Stop at the next heading (a paragraph that starts with "CHAPTER", "Chapter" or "BOOK", or is only a roman numeral), or after the paragraph that takes the total past 760 words.
- Moby-Dick is cut differently: from "Call me Ishmael." to the end of the paragraph that begins "Now, when I say that I am in the habit". Only spaces and line breaks are tidied.
- The page only typesets the first three pages of each book (six for Moby-Dick), so these lengths leave a little to spare.

### 2.3 Fonts

- Google Fonts, ten families (section 4). The source does not state their licence; all are generally distributed under the SIL Open Font License.

## 3. Concept

Marginalia is a small shop on a steep Bristol street that sells mostly old books. The name means the notes people write in margins, and that is the idea the whole page is built on.

The page is the shop. The first thing you see is a dark wooden bookcase that fills the window, lit from above by one warm lamp. The headline is stamped in gilt on the back of the top shelf, inside the case, where the first books begin. The books are real objects: rounded spines, boards that overhang the pages, cloth or leather grain, rubbed edges, gold that catches the light. A bronze whale, a marble bust and a mantel clock stand among them. On a tall phone the case has more shelves and you scroll down it.

The signature interaction is reading. A book slides out of its row, the shelf goes soft and dark behind it, and it turns to show its cover. Open it and the cover swings back on a marbled endpaper, then the pages follow the gutter in a real curve. Inside are a flyleaf inscribed by somebody ("Nell, You said you would never finish it. Prove it. Tom, Christmas 1931"), a title page, and the book's real opening pages, justified and with a drop cap. Words are underlined in pencil or ink, and the reader's remark sits beside them. In Moby-Dick two people, Nell and Tom, argue across the margins.

The second idea is "Blind date". One button wraps the whole shelf in brown paper and string, with one handwritten line about each book. Choose one and the paper tears down the middle.

Below the case is the back room, a green baize notice board with three posters whose tear-off slips you can take, and then the shop door, whose hanging sign says Open or Closed according to the real time in Bristol.

The tone is quiet and dry. The copy says what happens in the shop and never sells hard.

## 4. Art direction

### CSS custom properties (exact)

```css
:root {
  --wall: #18302a;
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

- `--wall`, a bottle green, is the text colour on cream buttons. It is also the page background, but the case, the back room, the street and the footer cover it completely.
- The page's real ground is near-black brown: scene background `#0d0704`, back room from `#0d0704`, street from `#0d0704` to `#14100c`, footer `#14100c`.
- Inks and papers used in the drawings: page `#efe3c8`, print `#2b1d12`, red `#8e2a1e`, cream labels `#e9dcc0`, note tags `#f3ead6`, gold leaf `#edbd62`, the shop sign's gilt `#eec277`, wrapping paper `#a88a62`.

### Fonts

- URL: `https://fonts.googleapis.com/css2?family=Newsreader:ital,opsz,wght@0,6..72,300..600;1,6..72,400&family=IBM+Plex+Sans:wght@400;500;600&family=Libre+Caslon+Text:wght@400;700&family=Oswald:wght@500;600&family=Abril+Fatface&family=Josefin+Sans:wght@600;700&family=Reenie+Beanie&family=Cedarville+Cursive&family=La+Belle+Aurore&family=Gloria+Hallelujah&display=swap`
- Newsreader is the shop's voice: headings, wordmark, prices, the gilt headline. IBM Plex Sans is body and UI.
- Libre Caslon Text sets the book pages, the leather and cloth bindings and the shop door. Oswald, Abril Fatface and Josefin Sans appear only on bindings (Oswald also stamps the dates on the reading-group card).
- Four handwriting fonts, one for each kind of person who wrote in a book: Reenie Beanie (Nell, pencil), Cedarville Cursive (Tom, blue-black ink), La Belle Aurore (Ada, brown ink), Gloria Hallelujah (children, red). Reenie Beanie also writes the blind-date notes and "Selling books?".
- The canvas drawings need these fonts, so wait for them before building anything, but never longer than 4 seconds:

```js
const FONTS = ['54px "La Belle Aurore"', '40px "Gloria Hallelujah"', '700 40px "Libre Caslon Text"', '400 40px "Libre Caslon Text"', '600 40px Oswald', '400 40px "Abril Fatface"', '700 40px "Josefin Sans"', '400 40px Newsreader', 'italic 400 40px Newsreader', '400 40px "Reenie Beanie"', '400 40px "Cedarville Cursive"'];
await Promise.race([Promise.all(FONTS.map((f) => document.fonts.load(f, 'Aa'))), new Promise((r) => setTimeout(r, 4000))]).catch(() => {});
```

### Base CSS

Put this first in the `<style>` block, after the custom properties. It is the reference's own CSS with the unused rules taken out. The two sheets in 5.3 and 10.2 follow it and override parts of it, so keep the order.

```css
* { box-sizing: border-box; }
html { background: var(--wall); }
body { margin: 0; background: var(--wall); color: var(--cream); font-family: var(--sans); font-size: 16px; line-height: 1.55; -webkit-font-smoothing: antialiased; }
a { color: inherit; }
button { font: inherit; color: inherit; cursor: pointer; }
:focus-visible { outline: 2px solid var(--gold); outline-offset: 3px; border-radius: 4px; }
h1, h2, h3 { font-family: var(--display); font-weight: 400; margin: 0; letter-spacing: -0.01em; text-wrap: balance; }
.nav { display: flex; align-items: center; justify-content: space-between; gap: 20px; padding: 22px var(--gutter); }
.wordmark { font-family: var(--display); font-size: 26px; font-weight: 500; font-variation-settings: "opsz" 72; text-decoration: none; letter-spacing: -0.01em; }
.nav-links { display: flex; gap: 26px; align-items: center; font-size: 15px; }
.nav-links a { text-decoration: none; color: var(--cream-2); }
.nav-links a:hover { color: var(--cream); }
.basket { display: inline-flex; align-items: center; gap: 8px; padding: 8px 16px; border: 1px solid var(--cream-3); border-radius: 999px; color: var(--cream) !important; }
.basket b { min-width: 1ch; text-align: center; }
.moods { display: flex; flex-wrap: wrap; gap: 6px; }
.chip { padding: 7px 14px; border-radius: 999px; border: 1px solid var(--line); background: rgba(239,230,210,.04); font-size: 14px; color: var(--cream-2); transition: all .2s; }
.chip:hover { color: var(--cream); border-color: var(--cream-3); }
.chip[aria-pressed="true"] { background: var(--cream); color: var(--wall); border-color: var(--cream); }
.reader { position: fixed; inset: 0; z-index: 50; display: none; }
.reader.on { display: block; }
.panel { position: absolute; z-index: 2; right: var(--gutter); top: 50%; transform: translate(30px, -50%); width: min(420px, 38vw); opacity: 0; transition: opacity .5s .5s, transform .6s .5s; }
.reader.show .panel { opacity: 1; transform: translate(0, -50%); }
.panel .meta { color: var(--cream-2); font-size: 14px; margin: 0 0 14px; }
.panel h2 { font-size: clamp(34px, 3.4vw, 52px); line-height: 1; margin-bottom: 8px; font-variation-settings: "opsz" 72; }
.panel .by { font-family: var(--display); font-size: 21px; color: var(--cream-2); margin: 0 0 22px; }
.panel .blurb { margin: 0 0 22px; color: var(--cream-2); }
.buyrow { display: flex; align-items: center; gap: 12px; flex-wrap: wrap; }
.price { font-family: var(--display); font-size: 30px; margin-right: 6px; }
.btn { display: inline-flex; align-items: center; justify-content: center; gap: 8px; padding: 11px 20px; border-radius: 999px; border: 1px solid var(--cream-3); background: none; font-size: 15px; font-weight: 500; text-decoration: none; transition: background .2s, color .2s, border-color .2s; }
.btn:hover { background: var(--cream); color: var(--wall); border-color: var(--cream); }
.btn.solid { background: var(--cream); color: var(--wall); border-color: var(--cream); }
.btn.solid:hover { background: var(--gold); border-color: var(--gold); }
footer { display: flex; justify-content: space-between; gap: 16px; flex-wrap: wrap; padding: 26px var(--gutter) 36px; border-top: 1px solid var(--line); font-size: 13px; color: var(--cream-2); }
.toast { position: fixed; z-index: 60; left: 50%; bottom: 24px; transform: translate(-50%, 20px); opacity: 0; padding: 12px 18px; border-radius: 999px; background: var(--cream); color: var(--wall); font-size: 14px; transition: opacity .3s, transform .3s; pointer-events: none; max-width: calc(100% - 32px); text-align: center; }
.toast.on { opacity: 1; transform: translate(-50%, 0); }
@media (max-width: 960px) {
  .nav-links a:not(.basket) { display: none; }
  .panel { top: auto; bottom: 20px; left: var(--gutter); right: var(--gutter); width: auto; transform: translateY(30px); }
  .reader.show .panel { transform: none; }
  .panel h2 { font-size: 30px; }
  .panel .by { font-size: 17px; margin-bottom: 10px; }
  .panel .blurb, .panel .meta { display: none; }
}
```

### Key sizes

- Panel title: `clamp(34px, 3.4vw, 52px)`, line-height 1. Section h2: `clamp(38px, 4.6vw, 68px)`, line-height 1.04, max-width 12ch. Poster h3: 31px. Wordmark 26px, weight 500. Price 30px. Panel author 21px.
- The gilt headline is part of the 3D scene, so its size follows the shelf (7.4).

## 5. Page structure (in DOM order)

### 5.1 Nav and hero

```html
<header class="nav">
  <a class="wordmark" href="#">Marginalia</a>
  <nav class="nav-links">
    <a href="#events">This week</a>
    <a href="#visit">Visit</a>
    <a class="basket" href="#shelves">Basket <b id="basket-n">0</b></a>
  </nav>
</header>
<main>
  <div class="hero pre" id="shelves">
    <h1 class="sr">Marginalia, a small bookshop in Bristol, mostly old books</h1>
    <canvas id="gl" aria-hidden="true"></canvas>
    <ul class="sr" id="list" aria-label="Books on the shelf"></ul>
    <div class="rail"><p id="hint">Take a book down and open it. The last owner usually left a few notes.</p><div class="moods" id="moods" role="group" aria-label="Show books about"></div></div>
  </div>
```

- `</main>` comes after the shop door (10.1), followed by the footer, the hover tag, the reader and the toast.
- `.hero.pre` keeps the hero one screen high until the case is built. After that JS sets the hero's height to the height of the whole case (7.5), the canvas sticks to the top of the window, and scrolling moves the camera down the case.
- The nav sits over the wood at the top of the case and scrolls away with the page. The rail sticks to the bottom of the window for as long as the case is on screen.
- `#moods` is filled by JS with seven chips, then the "Blind date" chip (9.6).
- `ul#list` is visually hidden and filled by JS with one button per book: "Moby-Dick by Herman Melville". It is how keyboards and screen readers use the shelf.

### 5.2 Footer, hover tag, reader and toast

```html
<footer>
  <span>Marginalia is a sample business. Emp0 made this site to show our web design work; the shop, prices, events and handwritten notes are not real. The books and their opening pages are in the public domain.</span>
  <a href="https://emp0.com">Made by Emp0</a>
</footer>
<div class="tag" id="tag"></div>
<div class="reader" id="reader" role="dialog" aria-modal="true" aria-labelledby="r-title">
  <div class="panel" id="panel">
    <p class="meta" id="r-meta"></p>
    <h2 id="r-title"></h2>
    <p class="by" id="r-by"></p>
    <p class="blurb" id="r-blurb"></p>
    <div class="buyrow">
      <span class="price" id="r-price"></span>
      <button class="btn solid" id="r-open">Open it</button>
      <button class="btn" id="r-add">Add to basket</button>
      <button class="btn" id="r-back">Put it back</button>
    </div>
  </div>
  <div class="bar" id="bar">
    <button class="btn turn" id="prev" aria-label="Turn back"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M10 2 4 8l6 6"/></svg></button>
    <output id="where"></output>
    <button class="btn turn" id="next" aria-label="Turn the page"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.6"><path d="m6 2 6 6-6 6"/></svg></button>
    <button class="btn shut" id="shut">Close the book</button>
  </div>
  <div class="sr" id="read" aria-live="polite"></div>
</div>
<div class="toast" id="toast"></div>
```

- `#panel` describes the book in your hands. `#bar` replaces it while the book is open. `#read` holds the text of the open pages for screen readers.
- `.reader` has no background and ignores the pointer: the book, the blur and the dark are all in the canvas behind it. Only its buttons take clicks.

### 5.3 CSS for the hero and the reader

```css
.hero { position: relative; }
.hero.pre { min-height: 100svh; }
#gl { position: sticky; top: 0; display: block; width: 100%; height: 100svh; touch-action: pan-y; }
.nav { position: absolute; z-index: 10; inset: 0 0 auto; padding: 18px var(--gutter); }
.rail { position: sticky; z-index: 5; bottom: 0; display: flex; align-items: center; justify-content: space-between; gap: 16px 32px; padding: 0 var(--gutter) 20px; margin-top: -86px; height: 86px; pointer-events: none; }
.rail > * { pointer-events: auto; }
.rail p { margin: 0; font-size: 16px; color: var(--cream); max-width: 34rem; text-wrap: pretty; }
.moods { flex-wrap: nowrap; }
.chip { min-height: 38px; background: rgba(20,12,8,.55); color: var(--cream); border-color: rgba(239,230,210,.28); white-space: nowrap; }
.sr { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap; margin: 0; padding: 0; }
body.held { overflow: hidden; }
body.held .rail, body.held .nav { opacity: 0; pointer-events: none; }
.rail, .nav { transition: opacity .4s; }
#gl.hot { cursor: pointer; } body.reading #gl { cursor: grab; } body.reading.turning #gl { cursor: grabbing; }
.tag { position: fixed; z-index: 6; left: 0; top: 0; padding: 6px 12px; border-radius: 4px; background: rgba(18,11,7,.88); font-size: 14px; white-space: nowrap; opacity: 0; pointer-events: none; transition: opacity .15s; }
.tag.on { opacity: 1; } .tag i { font-family: var(--display); font-size: 17px; font-style: italic; margin-right: 6px; }
.reader { perspective: none; pointer-events: none; }
.reader button { pointer-events: auto; }
.panel { right: clamp(24px, 6vw, 110px); width: min(480px, 40vw); }
.bar { position: absolute; left: 0; right: 0; bottom: 0; display: flex; align-items: center; justify-content: center; gap: 14px; padding: 0 16px 20px; opacity: 0; visibility: hidden; transition: opacity .4s, visibility .4s; }
.bar output { min-width: 11ch; text-align: center; font-size: 15px; color: var(--cream-2); font-variant-numeric: tabular-nums; }
.bar .turn { width: 46px; height: 46px; padding: 0; } .bar .turn:not(:first-child) { margin-left: 8px; } .bar .turn:disabled { opacity: .3; pointer-events: none; }
.bar .shut { position: absolute; right: var(--gutter); }
body.reading .bar { opacity: 1; visibility: visible; } body.reading .panel { opacity: 0; visibility: hidden; transition-delay: 0s; }
.panel { transition: opacity .4s .3s, transform .6s .3s, visibility .4s; }
@media (max-aspect-ratio: 85/100) {
  .nav-links a:not(.basket) { display: none; }
  .rail { flex-direction: column; align-items: stretch; justify-content: flex-end; padding: 34px 0 14px; height: 104px; margin-top: -104px; gap: 0; background: linear-gradient(transparent, rgba(12,7,4,.92) 45%); }
  .rail p { display: none; }
  .moods { overflow-x: auto; padding: 0 var(--gutter); scrollbar-width: none; } .chip { min-height: 44px; }
  .panel, .reader.show .panel { left: var(--gutter); right: var(--gutter); top: auto; bottom: 22px; width: auto; transform: none; }
  .panel .meta, .panel .tags { display: none; } .panel h2 { font-size: 32px; margin-bottom: 4px; } .panel .by { font-size: 18px; margin-bottom: 8px; } .panel .blurb { display: block; font-size: 15px; margin-bottom: 14px; }
  .buyrow { gap: 6px; flex-wrap: nowrap; } .buyrow .btn { padding: 11px 11px; font-size: 14px; white-space: nowrap; } .price { font-size: 26px; margin-right: 2px; }
  .bar { justify-content: flex-start; gap: 4px; } .bar output { min-width: 88px; font-size: 14px; } .bar .shut { right: 16px; padding: 11px 15px; }
}
@media (max-height: 520px) and (orientation: landscape) { .rail p { display: none; } .rail { justify-content: center; padding-bottom: 10px; height: 60px; margin-top: -60px; } .panel .blurb, .panel .tags { display: none; } .bar { padding-bottom: 10px; justify-content: flex-end; } .bar .shut { position: static; } }
```

## 6. The books

### 6.1 Data (verbatim)

Fields: `t` title, `st` short title for the spine, `a` author, `y` year, `p` pages, `mood` list, `s` binding, `c`/`c2` colours, `ink` lettering colour, `first` first line (only a fallback if `texts.json` fails to load), `note` blind-date note, `blurb`, `price` in pounds.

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
```

### 6.2 Sizes

One unit in the scene is about one centimetre. Everything random on the page comes from one seeded generator, so the shelf looks the same on every visit. These lines run before anything else uses `rnd()`:

```js
const GOLD = '#edbd62', LEATHER = new Set(['Anna Karenina', 'Middlemarch', 'The Odyssey', 'Great Expectations', 'Jane Eyre', 'Wuthering Heights']);
const FACE = { cloth: ['"Libre Caslon Text"', 700, 1, .1], label: ['"Libre Caslon Text"', 400, 0, .02], paper: ['"Oswald"', 600, 1, .02], split: ['"Abril Fatface"', 400, 0, .01], stripe: ['"Josefin Sans"', 700, 1, .1] };
let seed = 7; const rnd = () => { seed |= 0; seed = seed + 0x6D2B79F5 | 0; let t = Math.imul(seed ^ seed >>> 15, 1 | seed); t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t; return ((t ^ t >>> 14) >>> 0) / 4294967296; };
BOOKS.forEach((b, i) => { b.i = i; b.lea = LEATHER.has(b.t); b.ink = b.ink || '#efe6d2'; b.h = +(17.6 + rnd() * 5 - (b.s === 'paper' ? 1.6 : 0)).toFixed(2); b.t0 = clamp(2.1 + b.p / 230, 2.5, 5.6); b.w = +(b.h * .66).toFixed(2); });
```

- `h` is the height, `t0` the thickness (from the page count) and `w` the width of the cover. Six of the books are bound in leather, whatever their `s`.
- `FACE` gives each binding its lettering: font, weight, capitals (1 or 0) and letter-spacing in em.
- `ink` is always filled in, with `#efe6d2` when the data has none.
- You can check the generator against these results (height × thickness × width): Moby-Dick 17.66 × 4.88 × 11.66, Pride and Prejudice 17.91 × 3.75 × 11.82, A Tale of Two Cities 22.48 × 4.14 × 14.84, Anna Karenina 21.10 × 5.60 × 13.93, Little Women 16.72 × 4.36 × 11.04 (the shortest), The Hound of the Baskervilles 22.49 × 3.19 × 14.84 (the tallest), Heart of Darkness 18.67 × 2.58 × 12.32 (the thinnest), Orlando 21.41 × 3.40 × 14.13.

### 6.3 One drawing per book

Every book has its own emblem. It is stamped on the cover, printed on the title page, and, on most bindings, repeated small at the head of the spine. Each is drawn in a box from -1 to 1 with three inks: `I` the main ink, `X` cuts back to the cloth, `A` a second colour.

```js
/* ================= one drawing per book: stamped on its cover, and small at the head of its spine =================
   Each is drawn in a box from -1 to 1. I = ink, X = cut back to the cloth, A = a second colour. */
const at = (c, x, y, r, s, fn) => { c.save(); c.translate(x, y); c.rotate(r); c.scale(s, s); fn(); c.restore(); };
const dot = (c, x, y, r) => { c.beginPath(); c.arc(x, y, r, 0, 7); c.fill(); }, ring = (c, x, y, r, w) => { c.lineWidth = w; c.beginPath(); c.arc(x, y, r, 0, 7); c.stroke(); };
const poly = (c, p) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.closePath(); c.fill(); }, line = (c, p, w) => { c.lineWidth = w; c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.stroke(); };
const leaf = (c, x, y, r, s) => at(c, x, y, r, s, () => { c.beginPath(); c.moveTo(0, 0); c.quadraticCurveTo(.5, -.55, 0, -1.2); c.quadraticCurveTo(-.5, -.55, 0, 0); c.fill(); });
const star = (c, x, y, r, n = 4, k = .3) => { c.beginPath(); for (let i = 0; i < n * 2; i++) { const a = i * PI / n - PI / 2, q = i % 2 ? r * k : r; c.lineTo(x + cos(a) * q, y + sin(a) * q); } c.closePath(); c.fill(); };
const waves = (c, y0, n, w, amp = .035) => { for (let j = 0; j < n; j++) { const y = y0 + j * .115, h = sqrt(max(0, 1 - y * y)); c.lineWidth = w; c.beginPath(); for (let i = 0; i <= 60; i++) { const x = mix(-h, h, i / 60); c.lineTo(x, y + sin(x * 14 + j * 1.7) * amp); } c.stroke(); } };
const sqrt = Math.sqrt;
const ART = {
  'Moby-Dick': (c, I) => { I(); c.translate(0, .15); fluke(c, 1.05); c.fill(); },
  'Pride and Prejudice': (c, I, X, A) => { for (let r = 2; r >= 0; r--) for (let i = 0; i < 7 + r * 2; i++) { const n = 6 + r * 2, a = mix(-1.35, 1.35, i / n), L = [.75, 1.15, 1.6][r]; at(c, 0, .85, a, 1, () => { I(); line(c, [[0, 0], [0, -L + .1]], .012); c.beginPath(); c.ellipse(0, -L, .115, .17, 0, 0, 7); c.fill(); X(); c.beginPath(); c.ellipse(0, -L + .02, .078, .115, 0, 0, 7); c.fill(); A(); c.beginPath(); c.ellipse(0, -L + .035, .05, .07, 0, 0, 7); c.fill(); }); } I(); c.beginPath(); c.ellipse(0, .72, .13, .27, 0, 0, 7); c.fill(); c.beginPath(); c.moveTo(-.06, .6); c.quadraticCurveTo(-.12, .3, .02, .12); c.lineTo(.1, .16); c.quadraticCurveTo(.02, .36, .08, .6); c.fill(); dot(c, .05, .13, .08); poly(c, [[.1, .09], [.23, .15], [.1, .18]]); },
  'A Tale of Two Cities': (c, I, X, A) => { const town = (s) => { const T = s ? [[-1, .3], [-.78, .42], [-.6, .28], [-.42, .72], [-.2, .36], [0, .5], [.2, .3], [.4, .85], [.6, .34], [.8, .44]] : [[-1, .34], [-.8, .3], [-.6, .62], [-.4, .3], [-.2, .42], [0, .95], [.2, .36], [.4, .3], [.6, .56], [.8, .3]]; T.forEach(([x, h], i) => { c.fillRect(x, -h, .185, h); poly(c, [[x - .01, -h], [x + .0925, -h - (h > .5 ? .3 : .12)], [x + .195, -h]]); }); X(); T.forEach(([x, h], i) => { for (let y = .12; y < h - .08; y += .16) for (const q of [.035, .11]) if ((i * 3 + round(y * 10)) % 4) c.fillRect(x + q, -y - .06, .04, .07); }); }; I(); c.save(); c.translate(0, -.04); town(0); c.restore(); A(); c.save(); c.translate(0, .04); c.rotate(PI); town(1); c.restore(); I(); c.fillRect(-1, -.015, 2, .03); },
  'Anna Karenina': (c, I, X) => { I(); ring(c, 0, -.42, .33, .05); dot(c, 0, -.42, .2); for (let i = 0; i < 24; i++) { const a = i * PI / 12; line(c, [[cos(a) * .4, -.42 + sin(a) * .4], [cos(a) * (i % 2 ? .5 : .58), -.42 + sin(a) * (i % 2 ? .5 : .58)]], .018); } for (const s of [-1, 1]) poly(c, [[s * .05, -.02], [s * .085, -.02], [s * .62, 1], [s * .5, 1]]); for (let i = 0; i < 8; i++) { const t = (i / 7) ** 2, y = .06 + t * .88, w = .13 + t * .62; c.fillRect(-w, y, w * 2, .012 + t * .05); } for (let i = 0; i < 34; i++) { const a = i * 2.4, r = .66 + (i % 7) * .055; dot(c, cos(a) * r, -.3 + sin(a) * r * .8, .012 + (i % 3) * .006); } },
  'Mrs Dalloway': (c, I, X, A) => { I(); for (const [x, y] of [[-.42, -.3], [0, -.55], [.43, -.28], [-.2, -.02], [.24, .04]]) line(c, [[x, y], [x * .22, .5], [-x * .35, .98]], .026); [[-.42, -.3, .3], [0, -.55, .33], [.43, -.28, .28], [-.2, -.02, .24], [.24, .04, .22]].forEach(([x, y, r], j) => { I(); for (let i = 0; i < 9; i++) at(c, x, y, i * PI * 2 / 9 + j, r, () => { c.beginPath(); c.ellipse(0, -.62, .24, .4, 0, 0, 7); c.fill(); }); A(); dot(c, x, y, r * .34); I(); dot(c, x, y, r * .14); }); I(); for (const s of [-1, 1]) leaf(c, s * .08, .4, s * 1.15, .36); A(); poly(c, [[-.17, .47], [.17, .47], [.13, .59], [-.13, .59]]); },
  'The Great Gatsby': (c, I, X, A) => { A(); for (let i = 0; i < 15; i++) { const a = mix(-PI, 0, i / 14); poly(c, [[cos(a) * .2, -.05 + sin(a) * .2], [cos(a - .045) * (i % 2 ? .8 : 1), -.05 + sin(a - .045) * (i % 2 ? .8 : 1)], [cos(a + .045) * (i % 2 ? .8 : 1), -.05 + sin(a + .045) * (i % 2 ? .8 : 1)]]); } c.fillStyle !== 'x' && c.save(); X(); dot(c, 0, -.05, .22); c.restore(); c.green ? c.green() : I(); dot(c, 0, -.05, .14); I(); c.fillRect(-1, .06, 2, .025); for (let i = 0; i < 7; i++) { const w = [.16, .5, .28, .66, .2, .42, .1][i]; c.fillRect(-w, .2 + i * .11, w * 2, .028); } },
  'Frankenstein': (c, I, X, A) => { I(); poly(c, [[-1, .8], [-.62, .12], [-.45, .34], [-.08, -.3], [.2, .2], [.42, -.02], [1, .8]]); X(); poly(c, [[-.08, -.3], [-.22, -.05], [-.11, .02], [-.03, -.08], [.06, .06], [.1, .02]]); poly(c, [[.42, -.02], [.3, .16], [.42, .13], [.55, .18]]); A(); poly(c, [[.1, -1], [-.3, -.52], [-.12, -.52], [-.24, -.2], [.18, -.66], [0, -.66], [.32, -1]]); I(); c.fillRect(-1, .84, 2, .03); c.fillRect(-.7, .92, 1.4, .02); },
  'Jane Eyre': (c, I, X, A) => { I(); poly(c, [[-.8, .75], [-.8, -.1], [-.62, -.42], [-.44, -.1], [-.2, -.1], [0, -.5], [.2, -.1], [.44, -.1], [.62, -.42], [.8, -.1], [.8, .75]]); for (const x of [-.72, -.3, .24, .66]) c.fillRect(x, -.5, .08, .4); X(); for (let r = 0; r < 3; r++) for (let i = 0; i < 6; i++) if (!(r === 2 && (i === 2 || i === 3))) c.fillRect(-.68 + i * .25, .02 + r * .24, .1, .15); c.beginPath(); c.arc(0, .57, .1, PI, 0); c.lineTo(.1, .75); c.lineTo(-.1, .75); c.fill(); dot(c, 0, -.2, .1); I(); c.beginPath(); c.moveTo(0, -.1); c.quadraticCurveTo(.1, -.2, 0, -.31); c.quadraticCurveTo(-.09, -.2, 0, -.1); c.fill(); for (let i = 0; i < 5; i++) leaf(c, -.2 + i * .1, -.58 - (i % 2) * .1, (i - 2) * .25, .22 + (i % 2) * .1); c.fillRect(-1, .78, 2, .03); },
  'Dracula': (c, I, X, A) => { I(); dot(c, .12, -.28, .66); X(); poly(c, [[-.6, 1], [-.36, .3], [-.3, .3], [-.3, -.15], [-.34, -.15], [-.24, -.42], [-.14, -.15], [-.18, -.15], [-.18, .08], [-.04, .08], [-.04, -.4], [-.09, -.4], [.04, -.78], [.17, -.4], [.12, -.4], [.12, .02], [.26, .02], [.26, -.2], [.22, -.2], [.32, -.44], [.42, -.2], [.38, -.2], [.38, .28], [.5, .34], [.8, 1]]); I(); for (const [x, y] of [[.03, -.28], [-.25, 0], [.31, -.06], [.03, .05]]) c.fillRect(x, y, .03, .07); const bat = (x, y, s) => at(c, x, y, -.12, s, () => { c.beginPath(); c.moveTo(0, .1); c.quadraticCurveTo(-.2, -.05, -.38, .16); c.quadraticCurveTo(-.55, .02, -.95, .12); c.quadraticCurveTo(-.7, -.36, -.1, -.14); c.lineTo(-.06, -.24); c.lineTo(0, -.15); c.lineTo(.06, -.24); c.lineTo(.1, -.14); c.quadraticCurveTo(.7, -.36, .95, .12); c.quadraticCurveTo(.55, .02, .38, .16); c.quadraticCurveTo(.2, -.05, 0, .1); c.fill(); }); bat(-.72, -.55, .26); bat(-.55, -.86, .16); bat(-.86, -.2, .14); X(); bat(.46, -.55, .2); },
  'Alice\'s Adventures in Wonderland': (c, I, X, A) => { for (let i = 0; i < 9; i++) { const r = 1 - i * .108; i % 2 ? X() : I(); c.beginPath(); c.ellipse(i * .015, i * .035, r, r * .98, i * .1, 0, 7); c.fill(); } const card = (x, y, r, s, k) => at(c, x, y, r, s, () => { A(); c.fillRect(-.3, -.42, .6, .84); c.fillStyle !== null && X(); at(c, 0, .02, 0, .5, () => { c.beginPath(); if (k) { c.moveTo(0, .4); c.bezierCurveTo(-.9, -.2, -.35, -.75, 0, -.25); c.bezierCurveTo(.35, -.75, .9, -.2, 0, .4); } else { c.moveTo(0, -.5); c.lineTo(.36, 0); c.lineTo(0, .5); c.lineTo(-.36, 0); } c.fill(); }); }); card(-.5, -.34, -.5, .5, 1); card(.42, -.5, .4, .42, 0); card(.52, .4, 1, .36, 1); card(-.36, .5, .25, .3, 0); card(.02, .04, -.2, .2, 1); },
  'The Picture of Dorian Gray': (c, I, X, A) => { I(); c.beginPath(); c.ellipse(0, 0, .76, 1, 0, 0, 7); c.fill(); for (let i = 0; i < 24; i++) { const a = i * PI / 12; dot(c, cos(a) * .76, sin(a) * 1, .06); } X(); c.beginPath(); c.ellipse(0, 0, .62, .85, 0, 0, 7); c.fill(); I(); c.save(); c.beginPath(); c.ellipse(0, 0, .57, .8, 0, 0, 7); c.clip(); c.beginPath(); c.moveTo(-.6, .85); c.quadraticCurveTo(-.45, .4, -.12, .36); c.lineTo(-.12, .2); c.bezierCurveTo(-.34, .05, -.33, -.5, 0, -.52); c.bezierCurveTo(.33, -.5, .34, .05, .12, .2); c.lineTo(.12, .36); c.quadraticCurveTo(.45, .4, .6, .85); c.fill(); X(); c.beginPath(); c.moveTo(.02, -.6); c.lineTo(-.05, -.3); c.lineTo(.05, -.1); c.lineTo(-.04, .14); c.lineTo(.04, .4); c.lineTo(-.02, .9); c.lineTo(.7, .9); c.lineTo(.7, -.6); c.fill(); I(); for (let i = 0; i < 13; i++) line(c, [[.03, -.42 + i * .1], [.3 + (i > 8 ? .2 : 0) - abs(i - 3) * .012, -.36 + i * .1]], .018); c.restore(); },
  'Peter Pan': (c, I, X, A) => { I(); star(c, .52, -.62, .3, 4, .24); star(c, .12, -.84, .13, 4, .24); for (let i = 0; i < 16; i++) star(c, -.95 + (i * .618 % 1) * 1.9, -.95 + (i * .37 % 1) * 1.1, .03 + (i % 3) * .012); const kid = (x, y, s, r) => at(c, x, y, r, s, () => { dot(c, .52, -.12, .13); c.beginPath(); c.moveTo(.42, -.04); c.quadraticCurveTo(.1, -.08, -.2, .06); c.lineTo(-.75, .02); c.lineTo(-.76, .1); c.lineTo(-.26, .2); c.lineTo(-.7, .3); c.lineTo(-.66, .38); c.lineTo(-.1, .28); c.quadraticCurveTo(.3, .22, .45, .1); c.fill(); line(c, [[.36, .02], [.82, -.24]], .08); line(c, [[.3, .06], [.62, .26]], .08); }); kid(.06, -.24, .42, -.5); kid(-.32, .02, .32, -.4); kid(-.62, .22, .25, -.35); A(); [[-1, .3], [-.72, .42], [-.44, .3], [-.12, .9], [.12, .34], [.4, .46], [.7, .3]].forEach(([x, h], i) => { c.fillRect(x, 1 - h, .27, h); poly(c, [[x, 1 - h], [x + .135, 1 - h - (i === 3 ? .3 : .13)], [x + .27, 1 - h]]); }); X(); dot(c, .015, .26, .085); [[-.9, .8], [-.62, .7], [.22, .78], [.5, .68], [.82, .82]].forEach(([x, y]) => c.fillRect(x, y, .06, .09)); },
  'Treasure Island': (c, I, X, A) => { I(); c.beginPath(); for (let i = 0; i <= 80; i++) { const a = i / 80 * PI * 2, r = .74 + .09 * sin(a * 3 + 1) + .06 * sin(a * 5) + .035 * sin(a * 11 + 2); c.lineTo(cos(a) * r * 1.08 - .06, sin(a) * r * .86 + .08); } c.lineWidth = .035; c.stroke(); c.save(); c.globalAlpha = .35; for (const k of [1.07, 1.14]) { c.save(); c.scale(k, k); c.lineWidth = .012; c.stroke(); c.restore(); } c.restore(); c.save(); c.setLineDash([.07, .055]); c.lineWidth = .035; c.beginPath(); c.moveTo(-.62, .44); c.bezierCurveTo(-.3, .74, -.1, .2, -.28, .02); c.bezierCurveTo(-.44, -.2, .12, -.34, .32, -.04); c.stroke(); c.restore(); A(); at(c, .4, .08, .1, 1, () => { line(c, [[-.13, -.13], [.13, .13]], .07); line(c, [[.13, -.13], [-.13, .13]], .07); }); I(); for (const [x, y] of [[-.42, -.26], [-.28, -.34], [-.14, -.27]]) { line(c, [[x - .09, y + .08], [x, y - .08], [x + .09, y + .08]], .028); } for (const [x, y] of [[.1, .44], [.24, .4], [.38, .46]]) { line(c, [[x, y], [x, y + .12]], .025); for (const a of [-1, -.4, .4, 1]) leaf(c, x, y, a, .1); } star(c, .74, -.76, .26, 4, .2); at(c, .74, -.76, PI / 4, 1, () => star(c, 0, 0, .15, 4, .2)); },
  'The Time Machine': (c, I, X, A) => { I(); const R = ['I', 'II', 'III', 'IIII', 'V', 'VI', 'VII', 'VIII', 'IX', 'X', 'XI', 'XII']; c.lineWidth = .02; c.beginPath(); for (let i = 0; i <= 260; i++) { const a = i / 260 * PI * 7 - PI / 2, r = .1 * Math.exp(i / 260 * 2.3); c.lineTo(cos(a) * r, sin(a) * r); } c.stroke(); A(); c.textAlign = 'center'; c.textBaseline = 'middle'; for (let i = 0; i < 38; i++) { const a = i * PI / 6 - PI / 2, f = (i * PI / 6) / (PI * 7), r = .1 * Math.exp(f * 2.3) * 1.17; if (r > .98) break; at(c, cos(a) * r, sin(a) * r, a + PI / 2, r * .0022, () => { c.font = '700 100px "Libre Caslon Text"'; c.letterSpacing = '0px'; c.fillText(R[(i + 11) % 12], 0, 0); }); } I(); dot(c, 0, 0, .06); at(c, 0, 0, .9, 1, () => poly(c, [[-.03, .1], [.03, .1], [.012, -.8], [0, -.9], [-.012, -.8]])); at(c, 0, 0, -1.2, 1, () => poly(c, [[-.035, .08], [.035, .08], [0, -.5]])); },
  'Wuthering Heights': (c, I, X) => { I(); c.beginPath(); c.moveTo(-1, .75); c.quadraticCurveTo(-.3, .4, .2, .56); c.quadraticCurveTo(.7, .7, 1, .6); c.lineTo(1, .78); c.quadraticCurveTo(0, .72, -1, .92); c.fill(); c.lineCap = 'round'; const br = (x, y, a, l, w, d) => { const X1 = x + cos(a) * l, Y1 = y + sin(a) * l; c.lineWidth = w; c.beginPath(); c.moveTo(x, y); c.quadraticCurveTo(x + cos(a - .3) * l * .6, y + sin(a - .3) * l * .6, X1, Y1); c.stroke(); if (d) { br(X1, Y1, a + .34 + d * .02, l * .78, w * .66, d - 1); br(X1, Y1, a - .3, l * .66, w * .6, d - 1); if (d % 2) br(X1, Y1, a + .75, l * .5, w * .5, d - 1); } }; br(-.42, .58, -1.22, .4, .085, 6); c.lineCap = 'butt'; for (let i = 0; i < 6; i++) { const y = -.86 + i * .2; c.lineWidth = .014; c.beginPath(); c.moveTo(-1 + i * .07, y); c.bezierCurveTo(-.5, y - .12, -.2, y + .12, .2 + (i % 3) * .1, y - .02); c.stroke(); } },
  'Great Expectations': (c, I, X, A) => { I(); dot(c, 0, 0, .92); X(); dot(c, 0, 0, .8); I(); ring(c, 0, 0, .74, .015); for (let i = 0; i < 60; i++) { const a = i * PI / 30; line(c, [[cos(a) * .72, sin(a) * .72], [cos(a) * (i % 5 ? .68 : .56), sin(a) * (i % 5 ? .68 : .56)]], i % 5 ? .01 : .035); } at(c, 0, 0, (8 + 40 / 60) * PI / 6, 1, () => poly(c, [[-.035, .1], [.035, .1], [0, -.42]])); at(c, 0, 0, 40 * PI / 30, 1, () => poly(c, [[-.028, .12], [.028, .12], [0, -.64]])); dot(c, 0, 0, .055); c.lineWidth = .011; const o = [.68, -.7]; for (let i = 0; i < 7; i++) { const a = PI * .5 + i * PI / 12; line(c, [o, [o[0] + cos(a) * .95, o[1] + sin(a) * .95]], .011); } for (let r = 1; r < 7; r++) { c.beginPath(); for (let i = 0; i < 7; i++) { const a = PI * .5 + i * PI / 12, q = r * .14; if (!i) c.moveTo(o[0] + cos(a) * q, o[1] + sin(a) * q); else { const m = a - PI / 24; c.quadraticCurveTo(o[0] + cos(m) * q * .86, o[1] + sin(m) * q * .86, o[0] + cos(a) * q, o[1] + sin(a) * q); } } c.stroke(); } },
  'The Secret Garden': (c, I, X, A) => { I(); c.beginPath(); c.arc(0, -.2, .52, PI, 0); c.lineTo(.52, 1); c.lineTo(-.52, 1); c.fill(); X(); for (const x of [-.26, 0, .26]) c.fillRect(x - .008, -.7, .016, 1.7); c.fillRect(-.52, .12, 1.04, .025); c.fillRect(-.52, .74, 1.04, .025); ring(c, .1, .42, .055, .028); poly(c, [[.08, .45], [.12, .45], [.14, .58], [.06, .58]]); for (let i = 0; i < 46; i++) { const t = i / 45, a = mix(PI * 1.02, -.02, t) + PI, k = i % 2 ? 1 : -1; let x, y; if (t < .28) { x = -.62; y = mix(1, -.2, t / .28); } else if (t > .72) { x = .62; y = mix(-.2, 1, (t - .72) / .28); } else { const q = PI + PI * (t - .28) / .44; x = cos(q) * .64; y = -.2 + sin(q) * .64; } i % 5 === 2 ? A() : I(); if (i % 5 === 2) for (let p = 0; p < 5; p++) dot(c, x + cos(p * 1.257) * .055 + k * .05, y + sin(p * 1.257) * .055, .045); else leaf(c, x, y, k * 1.1 + t * 3 - 1.5, .2); } },
  'Heart of Darkness': (c, I, X, A) => { I(); dot(c, 0, -.42, .5); X(); dot(c, 0, -.42, .36); I(); ring(c, 0, -.42, .27, .012); c.beginPath(); c.moveTo(-.62, 1); c.bezierCurveTo(-.2, .72, .85, .74, .42, .5); c.bezierCurveTo(.1, .34, -.52, .4, -.24, .18); c.bezierCurveTo(-.1, .08, .12, .1, .0, -.06); c.bezierCurveTo(.2, .1, -.0, .14, -.08, .22); c.bezierCurveTo(-.22, .36, .4, .28, .74, .5); c.bezierCurveTo(1.1, .8, .3, .82, .3, 1); c.fill(); for (const s of [-1, 1]) for (let i = 0; i < 9; i++) { const y = -.05 + i * .115, x = s * (.36 + i * .06 + (i % 2) * .08); for (const a of [-.9, -.3, .3, .9]) leaf(c, x, y, a + s * .1, .13 + i * .012); } },
  'The Wind in the Willows': (c, I, X) => { I(); for (let i = 0; i < 15; i++) { const x = -1 + i * .142, L = .5 + .42 * abs(sin(i * 1.9)) + (i < 3 || i > 11 ? .4 : 0), s = .1 * sin(i * 2.1); c.lineWidth = .014; c.beginPath(); c.moveTo(x, -1); c.quadraticCurveTo(x + s, -1 + L * .5, x + s * .4, -1 + L); c.stroke(); for (let j = 1; j < 9; j++) { const t = j / 9; leaf(c, x + s * sin(t * 2.4), -1 + L * t, (j % 2 ? 1 : -1) * .45 + PI, .1); } } c.beginPath(); c.moveTo(-.56, .3); c.quadraticCurveTo(0, .42, .6, .27); c.quadraticCurveTo(.46, .56, .3, .56); c.lineTo(-.32, .56); c.quadraticCurveTo(-.5, .5, -.56, .3); c.fill(); dot(c, -.2, .06, .09); dot(c, -.25, -.02, .035); dot(c, -.15, -.02, .035); c.beginPath(); c.ellipse(-.2, .26, .12, .15, 0, 0, 7); c.fill(); dot(c, .24, .1, .085); poly(c, [[.31, .07], [.4, .13], [.3, .15]]); c.beginPath(); c.ellipse(.24, .28, .11, .13, 0, 0, 7); c.fill(); line(c, [[-.14, .2], [-.72, .66]], .028); line(c, [[-.1, .2], [.58, .7]], .028); waves(c, .66, 3, .018, .018); },
  'The Hound of the Baskervilles': (c, I, X, A) => { I(); c.beginPath(); c.moveTo(0, .02); c.bezierCurveTo(.34, .0, .3, .3, .52, .5); c.bezierCurveTo(.7, .74, .46, .98, .22, .86); c.quadraticCurveTo(0, .76, -.22, .86); c.bezierCurveTo(-.46, .98, -.7, .74, -.52, .5); c.bezierCurveTo(-.3, .3, -.34, .0, 0, .02); c.fill(); for (const [x, y, r, s] of [[-.68, -.02, -.42, .19], [-.27, -.4, -.12, .22], [.27, -.4, .12, .22], [.68, -.02, .42, .19]]) at(c, x, y, r, 1, () => { c.beginPath(); c.ellipse(0, 0, s, s * 1.55, 0, 0, 7); c.fill(); poly(c, [[-.05, -s * 1.5], [.05, -s * 1.5], [0, -s * 1.5 - .2]]); }); X(); for (const s of [-1, 1]) at(c, s * .2, .46, s * .3, 1, () => { c.beginPath(); c.ellipse(0, 0, .13, .065, 0, 0, 7); c.fill(); }); A(); for (const s of [-1, 1]) dot(c, s * .2, .46, .045); },
  'To the Lighthouse': (c, I, X, A) => { A(); poly(c, [[-.02, -.62], [-1, -.98], [-1, -.5]]); poly(c, [[.02, -.62], [1, -.98], [1, -.5]]); I(); poly(c, [[-.13, -.48], [.13, -.48], [.22, .5], [-.22, .5]]); c.fillRect(-.17, -.52, .34, .05); c.fillRect(-.1, -.74, .2, .2); c.beginPath(); c.arc(0, -.74, .13, PI, 0); c.fill(); c.fillRect(-.012, -.96, .024, .12); X(); c.fillRect(-.06, -.7, .12, .14); poly(c, [[-.158, -.22], [.158, -.22], [.176, -.02], [-.176, -.02]]); poly(c, [[-.196, .2], [.196, .2], [.21, .36], [-.21, .36]]); I(); c.beginPath(); c.moveTo(-.55, .58); c.quadraticCurveTo(-.3, .4, 0, .46); c.quadraticCurveTo(.34, .42, .52, .58); c.fill(); waves(c, .64, 4, .026, .024); },
  'Middlemarch': (c, I, X) => { I(); c.lineCap = 'round'; for (let r = 0; r < 9; r++) { const q = .34 + r * .08, n = 12 + r * 3; for (let i = 0; i < n; i++) { const a = i / n * PI * 2 + r * 1.3, w = .12 + .16 * abs(sin(i * 7.1 + r)); c.lineWidth = .014 + .008 * abs(sin(i * 3 + r)); c.beginPath(); c.arc(0, -.12, q, a, a + w); c.stroke(); } } c.lineCap = 'butt'; c.beginPath(); c.moveTo(0, -.44); c.bezierCurveTo(.16, -.2, .13, -.06, 0, -.05); c.bezierCurveTo(-.13, -.06, -.16, -.2, 0, -.44); c.fill(); c.fillRect(-.065, .0, .13, .5); c.fillRect(-.2, .5, .4, .06); poly(c, [[-.1, .56], [.1, .56], [.05, .7], [.05, .82], [.26, .92], [-.26, .92], [-.05, .82], [-.05, .7]]); X(); c.beginPath(); c.ellipse(0, -.14, .035, .07, 0, 0, 7); c.fill(); },
  'The Age of Innocence': (c, I, X, A) => { for (let i = 0; i < 15; i++) at(c, 0, .72, mix(-1.2, 1.2, i / 14), 1, () => { i % 2 ? A() : I(); c.beginPath(); c.moveTo(-.03, -.3); c.lineTo(-.125, -1.38); c.quadraticCurveTo(0, -1.54, .125, -1.38); c.lineTo(.03, -.3); c.fill(); X(); dot(c, 0, -1.3, .035); c.beginPath(); c.ellipse(0, -1.04, .03, .12, 0, 0, 7); c.fill(); I(); poly(c, [[-.012, 0], [.012, 0], [.03, -.62], [-.03, -.62]]); }); I(); dot(c, 0, .72, .07); c.lineWidth = .02; c.beginPath(); c.moveTo(0, .72); c.bezierCurveTo(.3, .95, .1, 1.05, .34, 1.08); c.stroke(); },
  'Little Women': (c, I, X, A) => { I(); for (const s of [-1, 1]) { c.lineWidth = .025; c.beginPath(); c.moveTo(0, .72); c.quadraticCurveTo(s * .5, .82, s * .98, .5); c.stroke(); for (let i = 1; i < 12; i++) { const t = i / 12, x = s * t * .98, y = .72 + .2 * t * (1 - t) * 2 - .22 * t * t; for (const k of [-1, 1]) leaf(c, x, y, s * .9 + k * .75, .17); } } [[-.6, .62], [-.2, 1.02], [.2, .8], [.6, .46]].forEach(([x, h], i) => { I(); c.fillRect(x - .075, .66 - h, .15, h); poly(c, [[x - .14, .66], [x + .14, .66], [x + .09, .74], [x - .09, .74]]); A(); c.beginPath(); c.moveTo(x, .62 - h - .3); c.bezierCurveTo(x + .12, .62 - h - .12, x + .09, .62 - h, x, .62 - h); c.bezierCurveTo(x - .09, .62 - h, x - .12, .62 - h - .12, x, .62 - h - .3); c.fill(); }); I(); for (const x of [-.12, 0, .12]) dot(c, x, .84 + (x ? 0 : .06), .055); },
  'The Odyssey': (c, I, X) => { I(); c.beginPath(); c.moveTo(-.9, .1); c.quadraticCurveTo(-.76, .3, -.6, .28); c.lineTo(.62, .28); c.quadraticCurveTo(.84, .24, .82, -.12); c.quadraticCurveTo(.98, .1, .8, .4); c.quadraticCurveTo(.7, .54, .5, .54); c.lineTo(-.6, .54); c.lineTo(-1, .46); c.lineTo(-.76, .4); c.fill(); c.fillRect(-.02, -.86, .04, 1.2); c.beginPath(); c.moveTo(-.52, -.74); c.lineTo(.56, -.74); c.quadraticCurveTo(.7, -.3, .5, .06); c.quadraticCurveTo(0, -.06, -.46, .06); c.quadraticCurveTo(-.3, -.36, -.52, -.74); c.fill(); X(); for (let i = 1; i < 5; i++) { const x = mix(-.5, .56, i / 5); line(c, [[x, -.74], [x, .06]], .014); } c.beginPath(); c.ellipse(-.68, .41, .075, .045, 0, 0, 7); c.fill(); for (let i = 0; i < 9; i++) dot(c, -.44 + i * .11, .41, .03); I(); dot(c, -.68, .41, .022); for (let i = 0; i < 10; i++) line(c, [[-.46 + i * .11, .44], [-.62 + i * .11, .76]], .02); waves(c, .74, 3, .022, .022); },
  'Twenty Thousand Leagues Under the Sea': (c, I, X, A) => { I(); dot(c, 0, 0, 1); X(); for (let i = 0; i < 16; i++) dot(c, cos(i * PI / 8) * .9, sin(i * PI / 8) * .9, .04); dot(c, 0, 0, .78); A(); c.save(); c.beginPath(); c.arc(0, 0, .74, 0, 7); c.clip(); c.lineCap = 'round'; for (let k = 0; k < 6; k++) { const s = k % 2 ? 1 : -1, x0 = -.55 + k * .22; let x = x0, y = .85, a = -PI / 2 + s * .1; for (let i = 0; i < 46; i++) { const t = i / 46, w = .17 * (1 - t) + .02; dot(c, x, y, w / 2); a += s * (.012 + t * t * .2) * (k > 3 ? -1 : 1); x += cos(a) * .036; y += sin(a) * .036; } } c.lineCap = 'butt'; I(); for (let i = 0; i < 11; i++) ring(c, -.4 + (i * .618 % 1) * .8, -.6 + (i * .41 % 1) * .7, .02 + (i % 3) * .014, .01); c.restore(); I(); ring(c, 0, 0, .78, .03); },
  'The Turn of the Screw': (c, I, X, A) => { I(); poly(c, [[-.3, 1], [-.24, -.3], [.24, -.3], [.3, 1]]); c.fillRect(-.32, -.38, .64, .1); for (let i = 0; i < 5; i++) c.fillRect(-.32 + i * .135, -.48, .09, .12); dot(c, .03, -.72, .055); poly(c, [[-.03, -.66], [.09, -.66], [.12, -.4], [-.06, -.4]]); X(); c.save(); c.beginPath(); c.moveTo(-.3, 1); c.lineTo(-.24, -.26); c.lineTo(.24, -.26); c.lineTo(.3, 1); c.clip(); for (let i = 0; i < 7; i++) line(c, [[-.36, -.04 + i * .19], [.36, -.18 + i * .19]], .04); c.restore(); I(); c.beginPath(); c.arc(-.52, -.62, .2, .6, 5.2); c.arc(-.44, -.66, .16, 4.9, .9, true); c.fill(); for (const s of [-1, 1]) for (let i = 0; i < 4; i++) { const x = s * (.45 + i * .16); poly(c, [[x - .1, 1], [x, .52 + (i % 2) * .16], [x + .1, 1]]); } },
  'Orlando': (c, I, X, A) => { I(); c.beginPath(); c.moveTo(-.09, .48); c.quadraticCurveTo(-.05, .1, -.14, -.1); c.lineTo(.14, -.1); c.quadraticCurveTo(.05, .1, .09, .48); c.fill(); c.lineCap = 'round'; for (const s of [-1, 1]) for (let i = 0; i < 4; i++) { c.lineWidth = .05 - i * .008; c.beginPath(); c.moveTo(s * .04, .42); c.bezierCurveTo(s * (.1 + i * .1), .56, s * (.2 + i * .16), .5 + (3 - i) * .1, s * (.24 + i * .22), .62 + (3 - i) * .11); c.stroke(); c.lineWidth = .045; c.beginPath(); c.moveTo(0, .05); c.quadraticCurveTo(s * .1 * i, -.1 - i * .03, s * (.12 + i * .17), -.3 - (3 - i) * .12); c.stroke(); } c.lineCap = 'butt'; for (let i = 0; i < 64; i++) { const a = i * 2.4, r = sqrt(i / 64), x = cos(a) * r * .84, y = -.4 + sin(a) * r * .52; i % 6 === 3 ? A() : I(); leaf(c, x, y + .06, a * 1.3, .13); } },
};
```

- `fluke` is the whale's tail, used by Moby-Dick:

```js
function fluke(c, s) { c.beginPath(); c.moveTo(0, .62 * s); c.bezierCurveTo(-.05 * s, .3 * s, -.07 * s, .12 * s, -.12 * s, .02 * s); c.bezierCurveTo(-.3 * s, .02 * s, -.62 * s, -.1 * s, -.86 * s, -.42 * s); c.bezierCurveTo(-.55 * s, -.36 * s, -.2 * s, -.38 * s, 0, -.17 * s); c.bezierCurveTo(.2 * s, -.38 * s, .55 * s, -.36 * s, .86 * s, -.42 * s); c.bezierCurveTo(.62 * s, -.1 * s, .3 * s, .02 * s, .12 * s, .02 * s); c.bezierCurveTo(.07 * s, .12 * s, .05 * s, .3 * s, 0, .62 * s); }
```

- `ACC` holds the second colours. `inked` runs a drawing with a given set of inks; The Great Gatsby gets one extra, a green light.

```js
const ACC = { 'Pride and Prejudice': '#e8b98f', 'A Tale of Two Cities': '#cf4a38', 'Mrs Dalloway': '#a8402f', 'The Great Gatsby': '#c9a24a', 'Frankenstein': '#e2cf6a', 'Dracula': '#efe6d2', 'Alice\'s Adventures in Wonderland': '#c8493d', 'The Picture of Dorian Gray': '#d9b45a', 'Peter Pan': '#e6c35c', 'Treasure Island': '#7d1a1f', 'The Time Machine': '#8fa4b8', 'The Secret Garden': '#e59a9a', 'Heart of Darkness': '#d2b06a', 'The Hound of the Baskervilles': '#e8c04a', 'To the Lighthouse': '#f0d58a', 'The Age of Innocence': '#8c3346', 'Little Women': '#e9b650', 'Twenty Thousand Leagues Under the Sea': '#3f8aa0', 'The Turn of the Screw': '#cfc6b0', 'Orlando': '#2a3a5c' };
function inked(g, b, ink, bg, acc) { const set = (v) => () => { g.fillStyle = g.strokeStyle = v; }; g.green = b.t === 'The Great Gatsby' ? set('#5fbf86') : null; g.save(); ART[b.t](g, set(ink), set(bg), set(acc)); g.restore(); }
const onTop = (b) => { const [r, g, l] = hex(b.c2); return (r * .3 + g * .59 + l * .11) > 120 ? (b.c === '#c9a24a' || hex(b.c)[0] > 200 ? '#2a221a' : b.c) : '#efe6d2'; };
function stamp(p, b, x, y, s, bg, flat) { const hard = b.s === 'cloth' || b.lea; for (const [g, m] of [[p.g, 0], [p.k, 1]]) { if (m && !hard) continue; g.save(); g.translate(x, y); g.scale(s, s); if (m) inked(g, b, 'rgb(0,104,190)', 'rgb(0,205,0)', 'rgb(0,104,190)'); else inked(g, b, hard ? GOLD : flat || b.ink, bg, hard ? GOLD : flat || ACC[b.t] || b.ink); g.restore(); } }
```

### 6.4 Drawing helpers

Each binding is a pair of canvases: the colour picture, and a mask that says how rough (green channel) and how metallic (blue channel) each point is. Gold is stamped into both, so it shines and the cloth does not.

```js
/* a pair of drawings: colour, and a mask that is metal wherever gold was stamped */
function pair(W, H) { const [c, g] = canvas(W, H), [m, k] = canvas(W, H); k.fillStyle = 'rgb(0,205,0)'; k.fillRect(0, 0, W, H); return { c, g, m, k, W, H }; }
function gold(p, draw, color = GOLD) { for (const [ctx, col] of [[p.g, color], [p.k, 'rgb(0,104,190)']]) { ctx.save(); ctx.fillStyle = ctx.strokeStyle = col; draw(ctx); ctx.restore(); } }
function wear(p, edges) { // rubbed edges, fading and a few scuffs
  const { g, W, H } = p; g.save(); for (const [x, y, w, h, n] of edges) for (let i = 0; i < n; i++) { const a = rnd(), r = (.5 + rnd() * rnd() * 3.2); g.fillStyle = `rgba(${rnd() < .7 ? '226,205,170' : '20,10,6'},${.04 + .2 * a * a})`; g.beginPath(); g.ellipse(x + rnd() * w, y + (h < 40 ? rnd() * rnd() : rnd()) * h, r * (1 + rnd() * 1.5), r, rnd() * 3, 0, 7); g.fill(); } g.restore(); }
function type(g, s, x, y, size, [fam, wt, up, ls], maxW, align = 'center') { if (up) s = s.toUpperCase(); g.textAlign = align; g.textBaseline = 'middle'; const set = (z) => { g.font = `${wt} ${z}px ${fam}, serif`; g.letterSpacing = `${(ls * z).toFixed(2)}px`; }; set(size); const w = g.measureText(s).width; if (w > maxW) { size *= maxW / w; set(size); } g.fillText(s, x, y); return size; }
function ground(p, b, spine) { const { g, W, H } = p; g.fillStyle = b.c; g.fillRect(0, 0, W, H); if (b.s === 'split') { g.fillStyle = b.c2; g.fillRect(0, 0, W, H * (spine ? .2 : .36)); } if (b.s === 'stripe') { g.fillStyle = b.c2; const n = spine ? round(b.t0 * 2.2) : 22; for (let i = 0; i < n; i++) g.fillRect((i + .5) / n * W, 0, W / n * .16, H); } }
```

### 6.5 Spines

Drawn at 46 px per unit.

```js
function spineArt(b) {
  const S = 46, W = round((b.t0 + 1.2) * S), H = round(b.h * S), p = pair(W, H), { g } = p, cx = W / 2, f = FACE[b.s], T = b.t0 * S; ground(p, b, true);
  const surname = b.a.split(' ').at(-1), title = b.st || b.t, y0 = H * (b.s === 'split' ? .24 : .15), y1 = H * .77, both = (fn) => b.s === 'cloth' || b.lea ? gold(p, fn) : (g.save(), g.fillStyle = g.strokeStyle = b.ink, fn(g), g.restore());
  const band = (y, h) => both((c) => c.fillRect(0, y, W, h));
  if (b.lea) { for (const y of [.1, .235, .765, .87]) { const Y = y * H, gr = g.createLinearGradient(0, Y - 13, 0, Y + 15); gr.addColorStop(0, 'rgba(255,225,190,.26)'); gr.addColorStop(.5, 'rgba(0,0,0,0)'); gr.addColorStop(1, 'rgba(0,0,0,.6)'); g.fillStyle = gr; g.fillRect(0, Y - 13, W, 28); band(Y - 18, 3); band(Y + 17, 3); } both((c) => { for (const y of [.818]) { c.save(); c.translate(cx, y * H); for (let i = 0; i < 8; i++) { c.rotate(PI / 4); c.beginPath(); c.ellipse(0, -T * .13, T * .05, T * .11, 0, 0, 7); c.fill(); } c.restore(); } }); stamp(p, b, cx, H * .168, min(T * .3, H * .05), b.c); }
  else if (b.s === 'cloth') { for (const y of [.045, .1, .81, .955]) { band(y * H, 5); band(y * H + 10, 2); } }
  else { const r = min(T * .33, H * .055); if (b.s === 'stripe') { g.fillStyle = b.c; g.fillRect(cx - r * 1.3, H * .075 - r * 1.25, r * 2.6, r * 2.5); } stamp(p, b, cx, H * .078, r, b.s === 'split' ? b.c2 : b.c, b.s === 'split' ? onTop(b) : 0); }
  const long = b.lea ? [H * .255, H * .745] : [y0, y1], room = long[1] - long[0], mid = (long[0] + long[1]) / 2; let size = min(T * .46, 74); g.font = `${f[1]} ${size}px ${f[0]}`; g.letterSpacing = `${f[3] * size}px`; const tw = min(room - 24, g.measureText(f[2] ? title.toUpperCase() : title).width);
  if (b.s === 'label' && !b.lea) { const lh = min(size * 1.7, T * .86); g.fillStyle = '#e9dcc0'; g.fillRect(cx - lh / 2, mid - tw / 2 - 26, lh, tw + 52); g.strokeStyle = 'rgba(40,20,10,.6)'; g.lineWidth = 2; g.strokeRect(cx - lh / 2 + 6, mid - tw / 2 - 20, lh - 12, tw + 40); }
  if (b.s === 'stripe') { g.fillStyle = b.c; g.fillRect(cx - size * .75, mid - tw / 2 - 26, size * 1.5, tw + 52); }
  const put = (c) => { c.translate(cx, mid); c.rotate(PI / 2); type(c, title, 0, size * .05, size, f, room - 24); }; if (b.s === 'label' && !b.lea) { g.save(); g.fillStyle = '#2a1a10'; put(g); g.restore(); } else both(put);
  const ay = H * (b.lea ? .935 : .885), af = [f[0], f[1], 1, .06]; g.font = `${f[1]} 26px ${f[0]}`; if (b.s === 'stripe') { g.fillStyle = b.c; g.fillRect(cx - T * .47, ay - 26, T * .94, 52); }
  both((c) => type(c, surname, cx, ay, min(34, T * .26), af, T * .78)); // the author always fits across the foot
  wear(p, [[0, 0, W, 12, 260], [0, H - 12, W, 12, 260], [W * .1, 0, 10, H, 90], [W * .88, 0, 10, H, 90], [0, 0, W, H, 60]]); return p; }
```

- In words: **leather** has four raised bands with gold rules either side, the book's emblem at the head, an eight-petal gold flower near the foot, and gold lettering. **Cloth** has double gold rules at head and foot. **Label** has a cream paper label with a keyline. **Split** has a second colour across the top 20%. **Stripe** is pinstriped with the lettering on plain blocks. **Paper** is condensed Oswald capitals on a flat colour. The last three, and plain label bindings, carry the emblem at the head.
- Titles read top to bottom. The author's surname sits level across the foot and shrinks until it fits.

### 6.6 Covers

Drawn 1500 px high the first time a book is taken down, then kept. Moby-Dick has its own design; the others follow their binding.

```js
const wrapT = (t, lim) => { const L = ['']; t.split(' ').forEach((w) => { const q = (L.at(-1) + ' ' + w).trim(); if (q.length > lim && L.at(-1)) L.push(w); else L[L.length - 1] = q; }); return L; };
function coverArt(b) {
  const H = 1500, W = round(H * b.w / b.h), p = pair(W, H), { g } = p, cx = W / 2; ground(p, b, false); const both = (fn) => b.s === 'cloth' || b.lea ? gold(p, fn) : (g.save(), g.fillStyle = g.strokeStyle = b.ink, fn(g), g.restore());
  if (b.t === 'Moby-Dick') {
    gold(p, (c) => { c.lineWidth = 7; c.strokeRect(52, 52, W - 104, H - 104); c.lineWidth = 2.5; c.strokeRect(68, 68, W - 136, H - 136); });
    g.save(); g.beginPath(); g.rect(72, 72, W - 144, H - 144); g.clip(); const R = 74, seaY = H * .6; const sea = (c, col, lw, k) => { for (let r = 0; r < 14; r++) for (let q = -1; q < 9; q++) { const x = 72 + q * R * 2 + (r % 2 ? R : 0), y = seaY + r * R * .5; for (const f of k) { c.beginPath(); c.arc(x, y, R * f, PI, 0); if (f === 1) { c.fillStyle = shade(b.c, .82 - r * .02); if (c === g) c.fill(); } c.lineWidth = lw; if (col) c.strokeStyle = col; c.stroke(); } } };
    sea(g, '#8fb0bd', 4, [1, .72, .44]); g.restore();
    gold(p, (c) => { c.save(); c.beginPath(); c.rect(0, 0, W, seaY - 34); c.clip(); c.translate(cx, H * .5); fluke(c, W * .4); c.fill(); c.restore(); for (let i = 0; i < 5; i++) { c.lineWidth = 6 - i; c.beginPath(); c.ellipse(cx, seaY - 36 + i * 3, W * (.07 + i * .05), 9 + i * 5, 0, PI, 0); c.stroke(); } for (const [x, y, r] of [[-.2, -.02, 7], [-.13, .04, 5], [.17, -.03, 6], [.22, .05, 4], [.1, .03, 5]]) { c.beginPath(); c.arc(cx + x * W, H * .54 + y * W, r, 0, 7); c.fill(); } });
    g.save(); g.lineWidth = 4; g.strokeStyle = shade(b.c, .7); g.translate(cx, H * .5); g.beginPath(); g.moveTo(0, -.05 * W); g.lineTo(0, .09 * W); g.stroke(); g.restore();
    gold(p, (c) => { type(c, 'Moby-Dick', cx, 205, 132, FACE.cloth, W - 220); type(c, 'or, The Whale', cx, 312, 52, ['"Libre Caslon Text"', 400, 0, .03], W); }); g.fillStyle = shade(b.c, .7); g.fillRect(cx - 250, H - 182, 500, 80); gold(p, (c) => { type(c, 'Herman Melville', cx, H - 140, 42, FACE.cloth, 440); c.lineWidth = 3; c.strokeRect(cx - 250, H - 182, 500, 80); });
  } else {
    const f = FACE[b.s], hard = b.s === 'cloth' || b.lea, tl = wrapT(b.t, b.s === 'paper' ? 10 : 13), title = (y, lh, box, fn = both) => fn((c) => tl.forEach((l, i) => type(c, l, cx, y + (i - (tl.length - 1) / 2) * lh, lh * .82, f, box))), author = (y, z = 42, fn = both, box = W * .7) => fn((c) => type(c, b.a, cx, y, z, [f[0], f[1], 1, .08], box)), n = tl.length;
    if (hard) { both((c) => { c.lineWidth = 7; c.strokeRect(52, 52, W - 104, H - 104); c.lineWidth = 2.5; c.strokeRect(70, 70, W - 140, H - 140); if (b.lea) for (const x of [0, 1]) for (const y of [0, 1]) { c.save(); c.translate(x ? W - 70 : 70, y ? H - 70 : 70); c.scale(x ? -1 : 1, y ? -1 : 1); for (const a of [PI * .5 + .25, PI * .75, PI - .25]) leaf(c, 6, 6, a, a === PI * .75 ? 105 : 78); c.restore(); } });
      const s = W * (b.lea ? .27 : .32); if (b.lea) both((c) => { ring(c, cx, H * .57, s * 1.36, 6); ring(c, cx, H * .57, s * 1.44, 2); }); stamp(p, b, cx, H * .57, s, b.c); title(H * .19, n > 2 ? 100 : 128, W * .68); author(H * .895); }
    else if (b.s === 'label') { const low = b.i % 2 === 0, y = low ? H * .74 : H * .23, lh = min(112, 300 / n), h = n * lh + 150, paperInk = (fn) => { g.save(); g.fillStyle = '#2a1a10'; fn(g); g.restore(); }; stamp(p, b, cx, low ? H * .33 : H * .68, W * .37, b.c); g.fillStyle = '#e9dcc0'; g.fillRect(W * .14, y - h / 2, W * .72, h); g.strokeStyle = 'rgba(40,20,10,.6)'; g.lineWidth = 3; g.strokeRect(W * .14 + 14, y - h / 2 + 14, W * .72 - 28, h - 28); title(y - 32, lh, W * .6, paperInk); author(y + h / 2 - 54, 32, paperInk, W * .56); }
    else if (b.s === 'paper') { stamp(p, b, cx, H * .37, W * .41, b.c); both((c) => c.fillRect(W * .09, H * .692, W * .82, 6)); title(H * .81, n > 2 ? 104 : 142, W * .82); author(H * .93, 40, both, W * .82); }
    else if (b.s === 'split') { title(H * .185, n > 2 ? 110 : 138, W * .82, (fn) => { g.save(); g.fillStyle = onTop(b); fn(g); g.restore(); }); g.fillStyle = b.ink; g.globalAlpha = .9; g.fillRect(0, H * .36 - 3, W, 6); g.globalAlpha = 1; stamp(p, b, cx, H * .635, W * .315, b.c); author(H * .935); }
    else { const r = W * .4; g.fillStyle = b.c; g.fillRect(W * .1, H * .085, W * .8, H * .235); g.beginPath(); g.arc(cx, H * .6, r, 0, 7); g.fill(); g.strokeStyle = b.c2; ring(g, cx, H * .6, r - 14, 5); stamp(p, b, cx, H * .6, W * .29, b.c); title(H * .205, min(120, 310 / n), W * .72); g.fillStyle = b.c; g.fillRect(W * .16, H * .9 - 40, W * .68, 80); author(H * .9, 40, both, W * .6); } }
  wear(p, [[0, 0, W, 14, 700], [0, H - 12, W, 12, 700], [W - 12, 0, 12, H, 800], [W - 34, 0, 34, 34, 260], [W - 34, H - 34, 34, 34, 260], [0, 0, W, H, 260]]); return p; }
```

### 6.7 Brown paper

```js
/* blind date with a book: brown paper, string and one line about what's inside */
const KRAFT = '#a88a62', kraftMask = (() => { const [c, g] = canvas(4, 4); g.fillStyle = 'rgb(0,225,0)'; g.fillRect(0, 0, 4, 4); return cnTex(c, false); })(), kraftM = new THREE.MeshStandardMaterial({ color: '#947853', roughness: .92 });
function kraft(W, H) { const [c, g] = canvas(W, H); g.fillStyle = KRAFT; g.fillRect(0, 0, W, H); for (let i = 0; i < W * H / 420; i++) { g.fillStyle = `rgba(${rnd() < .5 ? '80,50,24' : '240,212,168'},${rnd() * .2})`; g.fillRect(rnd() * W, rnd() * H, 2 + rnd() * 12, 1 + rnd()); } for (let i = 0; i < 9; i++) { const y = rnd() * H, x = rnd() * W, q = g.createLinearGradient(0, y - 7, 0, y + 7); q.addColorStop(0, 'rgba(255,230,190,0)'); q.addColorStop(.45, 'rgba(255,230,190,.2)'); q.addColorStop(.55, 'rgba(60,34,14,.22)'); q.addColorStop(1, 'rgba(60,34,14,0)'); g.save(); g.translate(x, y); g.rotate((rnd() - .5) * 1.6); g.fillStyle = q; g.translate(-x, -y); g.fillRect(x - W * .3, y - 7, W * .6, 14); g.restore(); } return [c, g]; }
function twine(g, x0, y0, x1, y1, w) { const L = hypot(x1 - x0, y1 - y0), n = round(L / w * 1.6); g.save(); g.translate(x0, y0); g.rotate(Math.atan2(y1 - y0, x1 - x0)); g.fillStyle = 'rgba(40,20,8,.35)'; g.fillRect(0, w * .4, L, w * .7); g.fillStyle = '#e8dcc2'; g.fillRect(0, -w / 2, L, w); g.strokeStyle = '#a3231f'; g.lineWidth = w * .3; for (let i = 0; i < n; i++) { const x = i / n * L; g.beginPath(); g.moveTo(x, w / 2); g.lineTo(x + w * .6, -w / 2); g.stroke(); } g.restore(); }
function tagOn(g, x, y, r, lines, z) { g.save(); g.translate(x, y); g.rotate(r); g.font = `400 ${z}px "Reenie Beanie", cursive`; g.letterSpacing = '0px'; const w = max(...lines.map((l) => g.measureText(l).width)) + z * .9, h = lines.length * z * .82 + z * .5; g.fillStyle = 'rgba(40,20,8,.3)'; g.fillRect(-w / 2 + 3, -h / 2 + 5, w, h); g.fillStyle = '#f3ead6'; g.fillRect(-w / 2, -h / 2, w, h); g.fillStyle = '#2a1d14'; g.textAlign = 'center'; g.textBaseline = 'middle'; lines.forEach((l, i) => g.fillText(l, 0, (i - (lines.length - 1) / 2) * z * .82 + z * .04)); g.restore(); }
const halve = (t) => { const w = t.split(' '); let best = [t], m = 1e9; for (let i = 1; i < w.length; i++) { const q = [w.slice(0, i).join(' '), w.slice(i).join(' ')], l = max(q[0].length, q[1].length); if (l < m) { m = l; best = q; } } return best; };
function wrapSpine(b) { const S = 46, W = round((b.t0 + 1.2) * S), H = round(b.h * S), T = b.t0 * S, [c, g] = kraft(W, H); for (const y of [.09, .91]) twine(g, 0, H * y, W, H * y, 8); g.font = '400 100px "Reenie Beanie"'; const one = g.measureText(b.note).width / 100, two = T > 150 ? halve(b.note) : [b.note], w2 = max(...two.map((l) => g.measureText(l).width)) / 100, z = min(H * .7 / (two.length > 1 ? w2 : one), T * (two.length > 1 ? .4 : .62), 74); tagOn(g, W / 2, H / 2, PI / 2 + (rnd() - .5) * .03, two, z); return cnTex(c); }
function wrapCover(b) { const H = 1100, W = round(H * b.w / b.h), [c, g] = kraft(W, H); twine(g, W * .5, 0, W * .5, H, 13); twine(g, 0, H * .46, W, H * .46, 13); g.strokeStyle = '#e8dcc2'; g.lineWidth = 11; for (const s of [-1, 1]) { g.beginPath(); g.moveTo(W * .5, H * .46); g.bezierCurveTo(W * .5 + s * 130, H * .46 - 130, W * .5 + s * 190, H * .46 + 30, W * .5, H * .46); g.stroke(); g.beginPath(); g.moveTo(W * .5, H * .46); g.quadraticCurveTo(W * .5 + s * 50, H * .52, W * .5 + s * 90, H * .59); g.stroke(); } tagOn(g, W * .5, H * .72, -.05, wrapT(b.note, 17), 76); return c; }
function wrapUp(b, on) { b.wrapped = on; const m = b.spineM; b.own ||= { map: m.map, mask: m.metalnessMap, n: m.normalScale.x }; if (on) b.kraft ||= wrapSpine(b); m.map = on ? b.kraft : b.own.map; m.metalnessMap = m.roughnessMap = on ? kraftMask : b.own.mask; m.normalScale.setScalar(on ? .12 : b.own.n); b.plain.color.set(on ? '#947853' : b.c); b.block.material = on ? kraftM : edgeM; poke(true); }
```

- `wrapUp` swaps the spine's picture for the wrapped one, turns the boards brown and hides the page edges, and puts everything back again.

## 7. The bookcase (three.js)

### 7.1 Renderer, camera and textures

```js
const renderer = new THREE.WebGLRenderer({ canvas: $('gl'), antialias: true, powerPreference: 'high-performance' });
renderer.toneMapping = THREE.ACESFilmicToneMapping; renderer.toneMappingExposure = 1.05;
renderer.shadowMap.enabled = true; renderer.shadowMap.type = THREE.PCFSoftShadowMap; renderer.shadowMap.autoUpdate = false;
const aniso = min(8, renderer.capabilities.getMaxAnisotropy());
const scene = new THREE.Scene(); scene.background = new THREE.Color('#0d0704');
const FOV = 28, TAN = Math.tan(FOV * PI / 360), camera = new THREE.PerspectiveCamera(FOV, 1, 5, 600);
let dirty = 3, shadowDirty = true; const poke = (sh) => { dirty = max(dirty, 2); if (sh) shadowDirty = true; };
const cnTex = (c, srgb = true) => { const t = new THREE.CanvasTexture(c); if (srgb) t.colorSpace = THREE.SRGBColorSpace; t.anisotropy = aniso; return t; };
const TL = new THREE.TextureLoader(), waits = [], load = (n, srgb, rx = 1, ry = 1) => { const t = TL.load(BASE + n, () => poke(true)); t.wrapS = t.wrapT = THREE.RepeatWrapping; t.repeat.set(rx, ry); if (srgb) t.colorSpace = THREE.SRGBColorSpace; t.anisotropy = aniso; return t; };
```

- `dirty` counts the frames still to be drawn. `poke()` asks for a redraw; `poke(true)` also asks for new shadows. See section 11.
- Pixel ratio: `min(devicePixelRatio, 2)`, or 1.75 at most on coarse pointers.

### 7.2 Light

```js
const world = new THREE.Group(), held = new THREE.Group(); scene.add(world, held);
const lamp = new THREE.SpotLight('#ffd6a8', 3.6, 0, .95, .9, 0); lamp.castShadow = true; lamp.shadow.mapSize.set(coarse ? 1024 : 2048, coarse ? 1024 : 2048); lamp.shadow.bias = -.0006; lamp.shadow.normalBias = .12; lamp.shadow.radius = 5;
const fillL = new THREE.DirectionalLight('#ffdcb4', .5); world.add(lamp, lamp.target, fillL, fillL.target);
const desk = new THREE.DirectionalLight('#ffe3bf', 0); desk.castShadow = true; desk.shadow.mapSize.set(1024, 1024); desk.shadow.bias = -.0008; desk.shadow.normalBias = .05; desk.shadow.radius = 14; desk.shadow.intensity = .5; Object.assign(desk.shadow.camera, { left: -24, right: 24, top: 18, bottom: -18, near: 5, far: 140 }); scene.add(desk, desk.target);
const pm = new THREE.PMREMGenerator(renderer);
new RGBELoader().load(BASE + 'room.hdr', (t) => { t.mapping = THREE.EquirectangularReflectionMapping; scene.environment = pm.fromEquirectangular(t).texture; scene.environmentRotation.y = 1.2; t.dispose(); poke(); });
scene.environmentIntensity = .42;
```

- `lamp` is the warm light over the case. `fillL` lifts the undersides. `desk` is off until a book is in your hands, then rises to 3.3 to light it for reading. The reading-room HDRI only gives the gold and bronze something to reflect.
- `world` holds the case and everything on it. `held` holds the one book you have taken down, so the shelf can stop being drawn while you read.

### 7.3 Book materials and geometry

```js
const weave = { nor: load('book_pattern_nor.webp', 0, 3, 4) }, hide = { nor: load('brown_leather_nor.webp', 0, 1.2, 1.7) };
const weaveS = load('book_pattern_nor.webp', 0, .8, 4), hideS = load('brown_leather_nor.webp', 0, .35, 1.7);
const matOf = (b, p, spine) => { const L = b.lea, m = new THREE.MeshStandardMaterial({ map: cnTex(p.c), metalnessMap: cnTex(p.m, false), metalness: 1, roughness: 1, normalMap: spine ? (L ? hideS : weaveS) : (L ? hide.nor : weave.nor), normalScale: new THREE.Vector2(L ? .9 : .55, L ? .9 : .55) }); m.roughnessMap = m.metalnessMap; return m; };
```

A book is two boards, a spine that is a rounded shell swept up the height, and a block of pages. The front board and the spine hang on hinges so the book can open.

```js
const BT = .28; // board thickness
function spineGeo(b) { // cross-section across the thickness, swept up the height
  const t = b.t0 / 2, bulge = .16 * b.t0 + .2, P = [[.62, -t], [.42, -t + .02], [.3, -t + .13], [.14, -t + .02]], n = 14; for (let i = 0; i <= n; i++) { const a = -PI / 2 + PI * i / n; P.push([-cos(a) * bulge, sin(a) * t]); } P.push([.14, t - .02], [.3, t - .13], [.42, t - .02], [.62, t]);
  const L = [0]; for (let i = 1; i < P.length; i++) L.push(L[i - 1] + hypot(P[i][0] - P[i - 1][0], P[i][1] - P[i - 1][1])); const pos = [], uv = [], ix = [], hh = b.h / 2, ys = [-hh, -hh + .06, hh - .06, hh], inset = [.07, 0, 0, .07];
  ys.forEach((y, j) => P.forEach(([x, z], i) => { pos.push(x + inset[j], y, z * (1 - inset[j] / t)); uv.push(L[i] / L.at(-1), (y + hh) / b.h); })); const N = P.length; for (let j = 0; j < 3; j++) for (let i = 0; i < N - 1; i++) { const a = j * N + i, c = a + N; ix.push(a, a + 1, c, a + 1, c + 1, c); }
  const g = new THREE.BufferGeometry(); g.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3)); g.setAttribute('uv', new THREE.Float32BufferAttribute(uv, 2)); g.setIndex(ix); g.computeVertexNormals(); return g; }
const edgeTex = (() => { const [c, g] = canvas(256, 256); g.fillStyle = '#e2d2b0'; g.fillRect(0, 0, 256, 256); for (let i = 0; i < 256; i++) { g.fillStyle = `rgba(${rnd() < .5 ? '96,66,36' : '255,244,220'},${rnd() * .42})`; g.fillRect(i, 0, 1, 256); } const t = cnTex(c); t.wrapS = t.wrapT = THREE.RepeatWrapping; return t; })();
const edgeM = new THREE.MeshStandardMaterial({ map: edgeTex, roughness: .95 }), inkM = new THREE.MeshStandardMaterial({ color: '#7d1f1c', roughness: .9 });
function makeBook(b) {
  const g = new THREE.Group(), t = b.t0 / 2, bw = b.w - .5; b.spineM = matOf(b, spineArt(b), true); b.plain = new THREE.MeshPhysicalMaterial({ specularIntensity: .35, color: b.c, normalMap: b.lea ? hide.nor : weave.nor, normalScale: new THREE.Vector2(.6, .6), roughness: b.lea ? .55 : .88 });
  const board = new RoundedBoxGeometry(bw, b.h, BT, 2, .09), M = (geo, m) => { const o = new THREE.Mesh(geo, m); o.castShadow = o.receiveShadow = true; return o; };
  b.back = M(board, b.plain); b.back.position.set(.5 + bw / 2, 0, -t + BT / 2); b.hinge = new THREE.Group(); b.hinge.position.z = -t; b.spine = M(spineGeo(b), b.spineM); b.spine.position.z = t; b.spineM.side = THREE.DoubleSide;
  b.lid = new THREE.Group(); b.lid.position.set(0, 0, b.t0); b.front = M(board, b.plain); b.front.position.set(.5 + bw / 2, 0, -BT / 2); b.lid.add(b.front); b.hinge.add(b.spine, b.lid);
  const bh = b.h - .55, bd = b.w - .42, bt = b.t0 - BT * 2 - .02, geo = new THREE.BoxGeometry(bd, bh, bt), uv = geo.attributes.uv, U = (f, fn) => { for (let i = f * 4; i < f * 4 + 4; i++) uv.setXY(i, ...fn(uv.getX(i), uv.getY(i))); }; U(0, (u, v) => [u * bt / 3, v]); U(2, (u, v) => [v * bt / 3, u]); U(3, (u, v) => [v * bt / 3, u]); U(1, (u, v) => [u * bt / 3, v]); b.block = M(geo, edgeM); b.block.position.set(bd / 2 + .02, 0, 0);
  g.add(b.back, b.hinge, b.block); g.traverse((o) => { o.userData.b = b; }); b.g = g; world.add(g); }
```

- `spineArt` is what the shelf shows. The front board gets `[plain, plain, plain, plain, cover, plain]` as its materials when the book is taken down.

### 7.4 Wood, ornaments and the gilt headline

```js
const caseG = new THREE.Group(); world.add(caseG);
const wood = (rx, ry, tint = '#ffffff') => new THREE.MeshPhysicalMaterial({ specularIntensity: .08, color: tint, map: load('wood_table_worn_diff.webp', 1, rx, ry), normalMap: load('wood_table_worn_nor.webp', 0, rx, ry), roughnessMap: load('wood_table_worn_rough.webp', 0, rx, ry), roughness: 1 });
const upM = wood(1, 1, '#d2c6a2'), acM = wood(1, 1, '#e6dab4'), bkM = wood(1, 1, '#b5a988'); [acM].forEach((m) => ['map', 'normalMap', 'roughnessMap'].forEach((k) => { m[k].rotation = PI / 2; }));
function plank(x, y, z, w, h, d, m, along) { const g = new RoundedBoxGeometry(w, h, d, 2, .22), p = g.attributes.position, n = g.attributes.normal, uv = g.attributes.uv; const o = rnd() * 5; for (let i = 0; i < p.count; i++) { const X = p.getX(i) + x, Y = p.getY(i) + y, Z = p.getZ(i), ay = abs(n.getY(i)) > .7, ax = abs(n.getX(i)) > .7; uv.setXY(i, ((ax ? Z : X)) / 60 + o * .1, ((ay ? Z : Y)) / 60 + o); } const q = new THREE.Mesh(g, m); q.position.set(x, y, z); q.castShadow = q.receiveShadow = true; caseG.add(q); return q; }
let L = {}; const DEPTH = 19, ROW = 27.6, TH = 2.1, TOP = 9.5;
const props = {}; const gl = new GLTFLoader(); let sign;
function signTex(w, h, narrow) { const S = 34, p = pair(round(w * S), round(h * S)), c = p.g; p.g.clearRect(0, 0, p.W, p.H); const lines = narrow ? ['A small bookshop in', 'Bristol, mostly', 'old books.'] : ['A small bookshop', 'in Bristol, mostly', 'old books.'], z = p.H * (narrow ? .235 : .25); gold(p, (k) => { k.textBaseline = 'alphabetic'; k.font = `400 ${z}px Newsreader, Georgia, serif`; k.letterSpacing = `${-.012 * z}px`; const mw = max(...lines.map((l) => k.measureText(l).width)), q = min(1, p.W * .96 / mw); k.font = `400 ${z * q}px Newsreader, Georgia, serif`; lines.forEach((l, i) => k.fillText(l, p.W * .02, p.H * .3 + i * z * q * 1.06)); }, '#eec277'); return p; }
const ORDER = [0, 25, 26, 13, 'bronze_whale_statue', 1, 24, 7, 5, 11, 21, 9, 17, 'marble_bust_01', 3, 6, 10, 14, 8, 27, 4, 22, 'mantel_clock_01', 15, 2, 19, 18, 16, 12, 23, 20].filter((v) => typeof v === 'string' || BOOKS[v]);
BOOKS.forEach((b) => { if (!ORDER.includes(b.i)) ORDER.push(b.i); });
const PROP = { bronze_whale_statue: { w: 23.5, s: 15.5, r: -PI / 2 + .25, dz: 0 }, marble_bust_01: { w: 15, s: 44, r: .32, dz: 0 }, mantel_clock_01: { w: 29, s: 78, r: -.12, dz: 1 } };
```

- Every plank has its texture laid out in scene units with its own random offset, so no two boards match, and the shelves' grain is turned to run along them.
- In `PROP`, `w` is the shelf width each ornament takes, `s` its scale, `r` its turn and `dz` how far forward it stands.
- The ornaments load after the books are standing: set `scale`, `rotation.y` and the position the layout has saved for each (`[x, floor]`, z `-DEPTH * .46 + dz`), let every mesh cast and receive shadows except the clock's glass, add it to `world` and `poke(true)`.
- `ORDER` is the order on the shelf, by index in `BOOKS`.
- `signTex` draws the headline: "A small bookshop / in Bristol, mostly / old books.", or "A small bookshop in / Bristol, mostly / old books." when the case is narrow.

### 7.5 Building the case for the window

`build()` runs at the start and whenever the canvas changes size. It works out how much of the case fits, packs the sign, books and ornaments into rows, stretches or squeezes the books' thickness by one factor `k` (0.8 to 1.32) so the rows come out full, and puts the planks round them.

```js
function build() {
  const vw = $('gl').clientWidth, vh = $('gl').clientHeight, asp = vw / vh, viewH = vh < 520 && asp > 1 ? 44 : asp >= 1.3 ? TOP + 2 * (ROW + TH) + 9 : mix(41, 98, clamp((asp - .46) / .84)) / asp, viewW = viewH * asp, inner = min(viewW - (asp > 1 ? 9 : 4.4), 158), narrow = inner < 80;
  L = { vw, vh, viewH, viewW, inner, narrow, px: vh / viewH, dist: viewH / 2 / TAN };
  const signW = narrow ? inner : min(58, inner * .46), items = [{ sign: 1, w: signW }, ...ORDER.map((v) => typeof v === 'string' ? { prop: v, w: PROP[v].w } : { b: BOOKS[v], w: BOOKS[v].t0 + .12 })];
  const pack = (k) => { const rows = [[]]; let x = 0; for (const it of items) { const w = it.b ? it.b.t0 * k + .12 : it.w; if (x + w > inner && rows.at(-1).length) { rows.push([]); x = 0; } rows.at(-1).push(it); x += w; if (it.sign && narrow) x = 1e9; } return rows; };
  let rows = pack(1), n = max(rows.length, asp >= 1.3 ? 2 : 0), k = 1; for (let q = .8; q <= 1.32; q += .01) { const r = pack(q); if (r.length === n) { rows = r; k = q; } } n = rows.length; L.k = k;
  const rh = rows.map((r) => r[0].sign && narrow ? 18.5 : ROW), total = TOP + rh.reduce((s, h) => s + h + TH, 0) + 9; L.total = max(total, viewH);
  caseG.children.slice().forEach((o) => { caseG.remove(o); o.geometry?.dispose(); }); const X0 = -inner / 2, side = asp > 1 ? 4 : 2.2; 
  plank(0, -(TOP - 1.2) / 2 + 20, -DEPTH / 2 + 1.2, inner + side * 2 + 6, TOP - 1.2 + 40, DEPTH + 2.4, acM); plank(0, -TOP + 1, -DEPTH / 2 + 2, inner + side * 2 + 6, 1.8, DEPTH + 3.6, acM);
  for (const s of [-1, 1]) plank(s * (inner / 2 + side / 2), -L.total / 2, -DEPTH / 2, side, L.total + 30, DEPTH, upM);
  plank(0, -L.total / 2, -DEPTH - .5, inner + 2, L.total + 30, 1, bkM); if (viewW > inner + side * 2 + 6) for (const s of [-1, 1]) plank(s * (inner / 2 + side + 40), -L.total / 2, -8, 80, L.total + 40, 2, bkM);
  let y = -TOP; rows.forEach((r, i) => { const H = rh[i], floor = y - H; plank(0, floor - TH / 2, -DEPTH / 2 + .4, inner, TH, DEPTH + .8, acM);
    const wOf = (it) => it.b ? it.b.t0 * k + .12 : it.w, used = r.reduce((s, it) => s + wOf(it), 0), free = inner - used - .4, slots = r.map((it, j) => it.prop ? j : -1).filter((j) => j >= 0), leanAt = free > 5 ? r.findLastIndex((it) => it.b) : -1; let x = X0 + .2; const lean = leanAt >= 0 ? min(free * .7, 5) : 0, per = slots.length ? (free - lean) / slots.length : 0;
    r.forEach((it, j) => { const w = wOf(it); if (it.sign) { L.sign = { x: x, w, y: floor, h: H }; } else if (it.prop) { x += per / 2; if (props[it.prop]) { const o = props[it.prop]; o.position.set(x + w / 2, floor, -DEPTH * .46 + PROP[it.prop].dz); o.visible = true; } it.at = [x + w / 2, floor]; PROP[it.prop].at = it.at; x += per / 2; }
      else { const b = it.b, a = j === leanAt && lean > 1 ? Math.asin(clamp(lean / b.h, 0, .2)) : 0; b.g.scale.set(1, 1, k); const q = new THREE.Quaternion().setFromAxisAngle(new THREE.Vector3(0, 0, 1), a).multiply(new THREE.Quaternion().setFromAxisAngle(new THREE.Vector3(0, 1, 0), PI / 2)), c = new THREE.Vector3(b.t0 * k / 2, b.h / 2, 0).applyAxisAngle(new THREE.Vector3(0, 0, 1), a); b.home = { p: new THREE.Vector3(x + sin(a) * b.h + c.x, floor + c.y, -1.6 - (b.i * 37 % 10) * .09), q, k }; b.off = 0; if (!b.out) { b.g.position.copy(b.home.p); b.g.quaternion.copy(q); } }
      x += w; }); y = floor - TH; });
  plank(0, y - 14, -DEPTH / 2 + 1.4, inner + side * 2 + 6, 28, DEPTH + 2.8, acM);
  const s = L.sign, st = signTex(s.w - 4, s.h - 2, narrow); if (sign) { world.remove(sign); sign.material.map.dispose(); sign.material.metalnessMap.dispose(); } sign = new THREE.Mesh(new THREE.PlaneGeometry(s.w - 4, s.h - 2), new THREE.MeshStandardMaterial({ map: cnTex(st.c), metalnessMap: cnTex(st.m, false), metalness: .75, roughness: .42, transparent: true, emissive: '#6b4a1c', emissiveIntensity: .5, polygonOffset: true, polygonOffsetFactor: -2 })); sign.material.emissiveMap = sign.material.map; sign.position.set(s.x + s.w / 2, s.y + s.h / 2, narrow ? -DEPTH + .1 : -DEPTH + .1); sign.receiveShadow = true; world.add(sign);
  $('shelves').style.height = `${round(L.total * L.px)}px`; $('shelves').classList.remove('pre'); place(); poke(true); }
```

- Every book's resting place is saved as `b.home` (position, quaternion, thickness factor).
- If a row has more than 5 units to spare, its last book leans. The rest of the space goes round the ornaments.
- On a wide window (aspect 1.3 or more, at least 520px high) the view is exactly two shelves high. What the reference gives:

| window | view, w × h | `k` | case height | shelves |
|---|---|---|---|---|
| 1440×900 | 124.6 × 77.9 | 1.00 | 77.9 | 1: sign, Moby-Dick, 20,000 Leagues, Turn of the Screw, The Time Machine, whale, Pride and Prejudice, The Odyssey, Jane Eyre, The Great Gatsby, Peter Pan, Middlemarch. 2: Alice in Wonderland, Heart of Darkness, bust, Anna Karenina, Frankenstein, Dorian Gray, Wuthering Heights, Dracula, Orlando, Mrs Dalloway, Age of Innocence, clock, Great Expectations, A Tale of Two Cities, The Hound, Wind in the Willows, The Secret Garden, Treasure Island, Little Women, To the Lighthouse |
| 1024×768 | 103.9 × 77.9 | 1.31 | 107.6 | 3, the first with the sign |
| 844×390 | 95.2 × 44.0 | 1.31 | 107.6 | 3, the first with the sign |
| 390×844 | 41.1 × 89.0 | 1.08 | 217.3 | 7: the sign on its own, then six of books and ornaments |

### 7.6 Camera

```js
function place() { // the camera slides down the case with the page
  const y = -clamp(scrollY / L.px, 0, max(0, L.total - L.viewH)) - L.viewH / 2; L.camY = y; const mx = coarse || reduced ? 0 : ptr.sx; camera.aspect = L.vw / L.vh; camera.position.set(mx * 5, y + (coarse || reduced ? 0 : ptr.sy * -2.4), L.dist); camera.lookAt(mx * 1.2, y, 0); camera.updateProjectionMatrix();
  lamp.position.set(-L.viewW * .16, y + L.viewH * .62, L.dist * .62); lamp.target.position.set(2, y - L.viewH * .1, -8); lamp.angle = min(1.1, Math.atan(max(L.viewW, L.viewH) * .74 / (L.dist * .62))); fillL.position.set(-8, y - 26, 120); fillL.target.position.set(0, y, 0); }
```

- The camera looks straight at the case. With a mouse it drifts up to 5 units sideways with the pointer; the pointer is smoothed with `1 - exp(-dt * 5)`. Coarse pointers and reduced motion get no drift.

## 8. The open book

### 8.1 Typesetting

A page is a 1120 × 1680 canvas. The text is set in Libre Caslon Text at 30 px on 45 px lines, in a column 720 px wide that sits towards the gutter, which leaves a margin for the notes. Lines are broken over the whole paragraph, not one at a time, so the gaps stay even. The first letter is a red drop cap three lines deep.

```js
const PW = 1120, PH = 1680, HAND = { nell: ['"Reenie Beanie"', '#5d5a58', 62, .9], tom: ['"Cedarville Cursive"', '#23376b', 40, 1], ada: ['"La Belle Aurore"', '#4a2f1c', 54, .95], kid: ['"Gloria Hallelujah"', '#a8392b', 40, .9] };
function setType(paras, spec) { // justified text, broken by least squares so the gaps stay even
  const [, g] = canvas(8, 8), pages = [], F = spec.size, LH = F * 1.5; let page = null, y = 0, dropLeft = 0; const font = `400 ${F}px "Libre Caslon Text", Georgia, serif`; g.font = font; const sp = F * .27;
  const fresh = () => { const n = pages.length, recto = n % 2 === 0; page = { recto, n: n + 1, words: [], x0: recto ? 118 : PW - 118 - spec.w, top: n ? 178 : 600 }; pages.push(page); y = page.top; }; fresh();
  paras.forEach((t, pi) => { const ws = t.split(' ').flatMap((w) => w.split(/(?<=—)(?=[^”’\s])/).map((q, k) => ({ w: q, l: g.measureText(q).width, g: k > 0 }))); let i0 = 0; if (pi === 0) { const m = ws[0].w.match(/^([“‘]?)(.)/u); ws[0].w = ws[0].w.slice(m[0].length); ws[0].l = g.measureText(ws[0].w).width; g.font = `700 ${F * 4.3}px "Libre Caslon Text"`; const q = g.measureText(m[2]); pages.cap = { q: m[1], ch: m[2], in: -q.actualBoundingBoxLeft, w: q.actualBoundingBoxRight + q.actualBoundingBoxLeft + F * .36 }; g.font = font; } const drop = pi === 0 ? 3 : dropLeft, indent = pi ? F * 1.3 : 0; const width = (ln) => spec.w - (ln < drop ? pages.cap.w : 0) - (ln === 0 ? indent : 0);
    const N = ws.length, best = [{ c: 0, ln: 0 }]; for (let j = 1; j <= N; j++) { let bst = null, sum = 0, gap = 0; for (let i = j - 1; i >= 0; i--) { if (i < j - 1 && !ws[i + 1].g) { sum += sp; gap++; } sum += ws[i].l; const pr = best[i]; if (!pr) { if (sum > spec.w) break; continue; } const W = width(pr.ln); if (sum > W * 1.012) { if (sum > spec.w * 1.02) break; continue; } const slack = (W - sum) / max(1, gap) / sp, cost = pr.c + (j === N ? 0 : slack * slack * 100 + (gap < 1 ? 4000 : 0)) + 1; if (!bst || cost < bst.c) bst = { c: cost, i, ln: pr.ln + 1 }; } best[j] = bst; }
    const br = []; for (let j = N; j > 0; j = best[j].i) br.unshift([best[j].i, j]);
    dropLeft = max(0, drop - br.length); br.forEach(([a, z], ln) => { if (y > PH - 235) fresh(); let x = page.x0 + (ln < drop ? pages.cap.w : 0) + (ln === 0 ? indent : 0); const W = width(ln), sum = ws.slice(a, z).reduce((s, q) => s + q.l, 0), gaps = ws.slice(a + 1, z).filter((q) => !q.g).length, gap = z === N ? sp : (W - sum) / max(1, gaps); for (let i = a; i < z; i++) { page.words.push({ w: ws[i].w, x, y, l: ws[i].l, ln: y }); x += ws[i].l + (ws[i + 1]?.g ? 0 : gap); } y += LH; }); });
  pages.F = F; pages.font = font; return pages; }
```

### 8.2 Paper and handwriting

```js
function paper(p, recto) { const { g } = p; g.fillStyle = '#efe3c8'; g.fillRect(0, 0, PW, PH); for (let i = 0; i < 900; i++) { g.fillStyle = `rgba(${rnd() < .6 ? '150,112,62' : '255,250,235'},${rnd() * .07})`; const r = rnd() * 2.4; g.fillRect(rnd() * PW, rnd() * PH, r * (1 + rnd() * 6), r); } for (let i = 0; i < 7; i++) { const x = rnd() * PW, y = rnd() < .5 ? rnd() * 130 : PH - rnd() * 130, r = 5 + rnd() * 16, q = g.createRadialGradient(x, y, 0, x, y, r); q.addColorStop(0, 'rgba(150,100,48,.24)'); q.addColorStop(1, 'rgba(150,100,48,0)'); g.fillStyle = q; g.fillRect(x - r, y - r, r * 2, r * 2); }
  const e = (x0, y0, x1, y1, a) => { const q = g.createLinearGradient(x0, y0, x1, y1); q.addColorStop(0, `rgba(146,98,46,${a})`); q.addColorStop(1, 'rgba(146,98,46,0)'); g.fillStyle = q; g.fillRect(0, 0, PW, PH); }; e(recto ? PW : 0, 0, recto ? PW - 190 : 190, 0, .34); e(0, 0, 0, 120, .22); e(0, PH, 0, PH - 120, .26); const x = recto ? 0 : PW, q = g.createLinearGradient(x, 0, recto ? 95 : PW - 95, 0); q.addColorStop(0, 'rgba(70,40,18,.5)'); q.addColorStop(1, 'rgba(70,40,18,0)'); g.fillStyle = q; g.fillRect(0, 0, PW, PH); }
const wob = (g, x0, y0, x1, y1, col, w = 3) => { g.save(); g.strokeStyle = col; g.lineWidth = w; g.lineCap = 'round'; g.globalAlpha = .8; g.beginPath(); g.moveTo(x0, y0); const n = max(2, round(hypot(x1 - x0, y1 - y0) / 46)); for (let i = 1; i <= n; i++) g.lineTo(mix(x0, x1, i / n) + (rnd() - .5) * 3, mix(y0, y1, i / n) + (rnd() - .5) * 4); g.stroke(); g.restore(); };
function hand(g, who, lines, x, y, rot = 0, align = 'left', k = 1) { const [f, c, z, a] = HAND[who]; g.save(); g.translate(x, y); g.rotate(rot); g.fillStyle = c; g.globalAlpha = a; g.font = `400 ${z * k}px ${f}, cursive`; g.textAlign = align; g.textBaseline = 'alphabetic'; lines.forEach((l, i) => g.fillText(l, (rnd() - .5) * 5, i * z * k * (who === 'tom' ? 1.28 : .86))); g.restore(); }
```

### 8.3 The notes

Each book has an inscription for the flyleaf (`f`: who, lines), a chapter line (`ch`), a chapter title (`sub`) and its notes (`n`: who, the printed words they marked, what they wrote). All of it is fiction, and the footer says so.

```js
/* 27 books, by title */
const META = {
  "Pride and Prejudice": {"f": ["ada", ["For Ruth, who has", "opinions.", "Mum, 1958"]], "ch": "Chapter I", "sub": "", "n": [["nell", "must be in want of a wife", ["Says who?"]], ["nell", "Netherfield Park is let at last", ["Estate agents,", "even then."]], ["nell", "how can you be so tiresome", ["Dad."]]]},
  "A Tale of Two Cities": {"f": ["tom", ["Read on the Paris", "boat train, 1936.", "R. Hale"]], "ch": "Chapter I", "sub": "The Period", "n": [["tom", "superlative degree of comparison only", ["Breathe", "here."]], ["tom", "a king with a large jaw", ["No names,", "I notice."]]]},
  "Anna Karenina": {"f": ["ada", ["To Vera, for the", "long winter.", "Papa"]], "ch": "Part One", "sub": "", "n": [["nell", "unhappy in its own way", ["Ours", "too."]], ["nell", "Everything was in confusion", ["Sunday", "lunch."]]]},
  "Mrs Dalloway": {"f": ["tom", ["Joan, June 1951.", "Bought with the", "flower money."]], "ch": "", "sub": "", "n": [["nell", "buy the flowers herself", ["Good", "for her."]], ["nell", "What a lark", ["Yes!"]], ["nell", "The leaden circles dissolved in the air", ["Best line in", "the book."]]]},
  "The Great Gatsby": {"f": ["nell", ["Property of", "M. Doyle.", "Not the film."]], "ch": "Chapter I", "sub": "", "n": [["nell", "reserve all judgements", ["He really", "doesn’t."]], ["tom", "an extraordinary gift for hope", ["Copied into", "my diary."]]]},
  "Frankenstein": {"f": ["tom", ["Dr A. Lunn", "Bristol Infirmary,", "night shift"]], "ch": "Letter I", "sub": "", "n": [["tom", "no disaster has accompanied the commencement", ["Give it", "time."]], ["tom", "the region of beauty and delight", ["It won’t", "be."]]]},
  "Jane Eyre": {"f": ["ada", ["Miss E. Marsh", "Form Prize for", "Conduct, 1912"]], "ch": "Chapter I", "sub": "", "n": [["nell", "I was glad of it", ["Me too.", "I hate", "walks."]], ["nell", "History of British Birds", ["Found one", "in Clifton!"]]]},
  "Dracula": {"f": ["nell", ["If found, return", "to Whitby.", "(I mean it.)"]], "ch": "Chapter I", "sub": "Jonathan Harker’s Journal", "n": [["nell", "get recipe for Mina", ["Made it.", "Too much", "paprika."]], ["nell", "leaving the West and entering the East", ["Turn back,", "Jonathan."]]]},
  "Alice's Adventures in Wonderland": {"f": ["kid", ["this book", "belongs to", "POLLY age 6"]], "ch": "Chapter I", "sub": "Down the Rabbit-Hole", "n": [["kid", "what is the use of a book", ["I agree."]], ["kid", "I shall be late", ["LATE!!"]]]},
  "The Picture of Dorian Gray": {"f": ["tom", ["Cecil, 21 today.", "Don’t change.", "Always, H."]], "ch": "Chapter I", "sub": "", "n": [["tom", "the dim roar of London", ["Same from", "our attic."]], ["tom", "only one thing in the world worse", ["He says this", "daily."]]]},
  "Peter Pan": {"f": ["kid", ["SAM’S. HANDS", "OFF, Lily"]], "ch": "Chapter I", "sub": "Peter Breaks Through", "n": [["kid", "except one", ["I won’t", "either"]], ["kid", "Two is the beginning of the end", ["I am 7.", "oh no"]]]},
  "Treasure Island": {"f": ["tom", ["Jack, read this", "under the covers.", "Grandad"]], "ch": "Chapter I", "sub": "The Old Sea-dog at the Admiral Benbow", "n": [["kid", "the brown old seaman", ["do the", "voice!!"]], ["kid", "Fifteen men on the dead", ["yo ho ho"]]]},
  "The Time Machine": {"f": ["tom", ["P. Ames", "Physics Dept.", "Back by Friday"]], "ch": "Chapter I", "sub": "Introduction", "n": [["tom", "expounding a recondite matter", ["Look it up.", "(I did.)"]], ["tom", "a mathematical line", ["Correct,", "sadly."]]]},
  "Wuthering Heights": {"f": ["ada", ["C. from E.", "Haworth, in", "the rain"]], "ch": "Chapter I", "sub": "", "n": [["nell", "solitary neighbour that I shall be troubled with", ["He has", "no idea."]], ["nell", "A capital fellow", ["Is he,", "though?"]]]},
  "Great Expectations": {"f": ["tom", ["To my godson.", "Mind who you", "thank."]], "ch": "Chapter I", "sub": "", "n": [["tom", "called myself Pip", ["Good name", "for a dog.", "We used it."]], ["nell", "five little stone lozenges", ["Poor", "mites."]]]},
  "The Secret Garden": {"f": ["ada", ["For Lily, with", "the packet of", "seeds. Gran"]], "ch": "Chapter I", "sub": "There Is No One Left", "n": [["kid", "most disagreeable-looking child ever seen", ["my sister"]], ["nell", "as tyrannical and selfish a little pig as ever lived", ["Give her", "time."]]]},
  "Heart of Darkness": {"f": ["tom", ["Lt. G. Frome", "Read at Gravesend,", "waiting for tide"]], "ch": "I", "sub": "", "n": [["tom", "The sea-reach of the Thames", ["We moored", "here, ’24."]], ["tom", "the bond of the sea", ["True."]]]},
  "The Wind in the Willows": {"f": ["kid", ["TO RATTY", "from MOLE", "xx"]], "ch": "Chapter I", "sub": "The River Bank", "n": [["nell", "Hang spring-cleaning", ["Every", "April."]], ["kid", "Onion-sauce", ["ONION", "SAUCE"]]]},
  "The Hound of the Baskervilles": {"f": ["nell", ["Borrowed from the", "Princetown Inn.", "Sorry."]], "ch": "Chapter I", "sub": "Mr. Sherlock Holmes", "n": [["nell", "Penang lawyer", ["A stick.", "I had", "to ask."]], ["tom", "Perfectly sound", ["It is not."]]]},
  "To the Lighthouse": {"f": ["ada", ["St Ives, August.", "It rained.", "V."]], "ch": "The Window", "sub": "I", "n": [["nell", "if it’s fine tomorrow", ["It’s never", "fine."]], ["nell", "it won’t be fine", ["There’s", "always one."]]]},
  "Middlemarch": {"f": ["nell", ["Tuesday group copy.", "Chapter twelve", "by the 29th!"]], "ch": "Chapter I", "sub": "Miss Brooke", "n": [["nell", "thrown into relief by poor dress", ["Is that a", "compliment?"]], ["tom", "Pascal’s Pensees", ["Skipped", "Pascal."]]]},
  "The Age of Innocence": {"f": ["ada", ["With regrets", "that I cannot", "attend. M."]], "ch": "Chapter I", "sub": "", "n": [["nell", "the new people whom New York was beginning to dread", ["Us, then."]], ["nell", "not the thing", ["Rules,", "rules."]]]},
  "Little Women": {"f": ["ada", ["Meg, Jo, Beth", "or Amy? Tell me", "after. Aunt Kit"]], "ch": "Chapter I", "sub": "Playing Pilgrims", "n": [["nell", "so dreadful to be poor", ["Rent", "day."]], ["kid", "We’ve got Father and Mother", ["I’m Beth"]]]},
  "The Odyssey": {"f": ["tom", ["Home by Christmas,", "I said.", "Stan, 1945"]], "ch": "Book I", "sub": "", "n": [["tom", "he could not save his men", ["He tried.", "Sort of."]], ["tom", "the cattle of the Sun-god", ["Never eat", "the cows."]]]},
  "Twenty Thousand Leagues Under the Sea": {"f": ["kid", ["CAPT. NEMO", "(Robin really)"]], "ch": "Chapter I", "sub": "A Shifting Reef", "n": [["tom", "mysterious and puzzling phenomenon", ["It’s a", "submarine.", "Sorry."]], ["kid", "spindle-shaped", ["like a", "fish finger"]]]},
  "The Turn of the Screw": {"f": ["nell", ["Do not read", "this alone in", "a big house."]], "ch": "", "sub": "", "n": [["nell", "on Christmas Eve in an old house", ["Read it on", "Christmas Eve.", "Mistake."]], ["nell", "two children", ["Lights ON."]]]},
  "Orlando": {"f": ["ada", ["For V., who", "would know."]], "ch": "Chapter I", "sub": "", "n": [["nell", "no doubt of his sex", ["Keep", "reading."]], ["nell", "happy the mother who bears", ["Hm."]]]}
};
/* Moby-Dick */
const metaOf = (b) => b.t === 'Moby-Dick' ? { ch: 'Chapter I', sub: 'Loomings', f: ['tom', ['Nell,', 'You said you would never', 'finish it. Prove it.', '', 'Tom', 'Christmas 1931']], n: MOBY_NOTES } : META[b.t];
const MOBY_NOTES = [
  ['nell', 'damp, drizzly November in my soul', ['Bristol,', 'every', 'year.']], ['tom', 'knocking people’s hats off', ['You did this.', 'Park Street,', '1929.']],
  ['nell', 'crowds of water-gazers there', ['the Downs on', 'a Sunday']], ['tom', 'meditation and water are wedded for ever', ['Say this', 'at my', 'funeral.']], ['nell', 'Tell me, does the magnetic virtue', ['Whales so', 'far: none.']],
  ['nell', 'But here is an artist', ['skip to', 'the whale']], ['tom', 'why did the poor poet of tennessee', ['No skipping.']], ['tom', 'the key to it all', ['There.', 'That’s the', 'whole book.']], ['nell', 'passengers get sea-sick', ['Weston pier.', 'You hadn’t', 'left land.']], ['nell', 'I abandon the glory', ['Whales:', 'still none.']] ];
```

- The marked words must appear in the first pages, or the note is skipped without an error. Matching ignores case and punctuation, and compares the start of each word.
- Never let a note cover the print: it is scaled down to fit the margin, and pushed below the note above it.

### 8.4 Printed pages

```js
function drawPage(pg, pages, head, full, b) { const M = metaOf(b), NOTES = M.n;
  const p = pair(PW, PH), { g } = p; paper(p, pg.recto); const { F } = pages, ink = '#2b1d12', W = pages.w; g.textBaseline = 'alphabetic'; g.fillStyle = ink; g.textAlign = 'center'; const mid = pg.x0 + W / 2;
  if (pg.n === 1) { if (M.ch) type(g, M.ch, mid, M.sub ? 318 : 400, 34, ['"Libre Caslon Text"', 400, 1, .24], W); if (M.sub) type(g, M.sub, mid, 410, 62, ['Newsreader', 'italic 400', 0, .01], W); g.textAlign = 'center'; g.textBaseline = 'alphabetic'; g.letterSpacing = '0px'; if (M.ch) g.fillRect(mid - 60, 478, 120, 2.5); else { g.save(); g.translate(mid, 380); g.scale(105, 105); inked(g, b, '#2b1d12', '#efe3c8', '#8e2a1e'); g.restore(); g.fillStyle = ink; } }
  else type(g, pg.recto ? (M.sub.length > 3 && M.sub.length < 34 ? M.sub : b.st || head) : b.st || head, mid, 104, 23, ['"Libre Caslon Text"', 400, 1, .2], W); g.textAlign = 'center'; g.textBaseline = 'alphabetic';
  g.letterSpacing = '0px'; g.font = '400 25px "Libre Caslon Text"'; g.fillText(String(pg.n), mid, PH - 120); g.textAlign = 'left'; g.font = pages.font; for (const w of pg.words) { g.globalAlpha = .86 + rnd() * .1; g.fillText(w.w, w.x , w.y); } g.globalAlpha = 1;
  if (pg.n === 1) { g.font = `700 ${F * 4.3}px "Libre Caslon Text"`; g.fillStyle = '#8e2a1e'; g.fillText(pages.cap.ch, pg.x0 - pages.cap.in, pg.top + F * 2.98); if (pages.cap.q) { g.font = `700 ${F * 2.2}px "Libre Caslon Text"`; g.textAlign = 'right'; g.fillText(pages.cap.q, pg.x0 - 6, pg.top + F * 1.2); g.textAlign = 'left'; } }
  const flat = pg.words.map((w) => w.w.toLowerCase().replace(/[^a-z’\-]/g, '')); let last = -999;
  const found = []; for (const [who, mark, say] of NOTES) { const q = mark.toLowerCase().split(' '); let at = -1; for (let i = 0; i <= flat.length - q.length; i++) if (q.every((w, k) => flat[i + k].startsWith(w.replace(/[^a-z’\-]/g, '')))) { at = i; break; } if (at >= 0) found.push([at, q, who, say]); }
  for (const [at, q, who, say] of found.sort((a, b) => a[0] - b[0])) { const ws = pg.words.slice(at, at + q.length), col = HAND[who][1]; const by = {}; ws.forEach((w) => (by[w.y] ||= []).push(w)); for (const Y in by) wob(g, by[Y][0].x, +Y + 9, by[Y].at(-1).x + by[Y].at(-1).l, +Y + 9, col, who === 'nell' ? 3 : 3.4);
    const y = max(ws[0].y - 6, last + 70), mx = pg.recto ? pg.x0 + W + 34 : 40; const room = (pg.recto ? PW - 28 : pg.x0 - 22) - mx, z0 = who === 'tom' ? .82 : 1; g.font = `400 ${HAND[who][2]}px ${HAND[who][0]}`; const wide = max(...say.map((l) => g.measureText(l).width)); hand(g, who, say, mx, y, who === 'nell' ? -.05 : -.03, 'left', min(z0, room / wide)); last = y + say.length * 52; }
  return p; }
```

- Books with no chapter line (Mrs Dalloway, The Turn of the Screw) get their emblem above the text instead.

### 8.5 Endpaper, flyleaf and title page

```js
function endpaper() { // marbled paper, combed the way binders did it
  const W = 560, H = 840, [c, g] = canvas(W, H), im = g.createImageData(W, H), C = ['#22384a', '#8c4636', '#cdb283', '#3d5f62', '#e3d3b2', '#6b3230'].map(hex); for (let y = 0; y < H; y++) for (let x = 0; x < W; x++) { const u = x / W * 9, v = y / H * 13, a = sin(u * 1.9 + 1.7 * sin(v * 1.1)) + .7 * sin(v * 2.1 + 1.9 * sin(u * 1.5 + v * .4)), comb = abs(((u * 1.1 + .14 * sin(v * 3)) % 1) - .5) * 2, q = (v * 2.1 + a * 1.1 + comb * comb * 1.7) * 1.9, i = Math.floor(q), f = q - i, A = C[((i * 5 + 60) % 6 + 6) % 6], B = C[((i * 5 + 65) % 6 + 6) % 6], m = ss(.86, 1, f), n = .94 + .1 * sin(x * .7 + y * 1.3) * sin(y * .41), k = (y * W + x) * 4; for (let z = 0; z < 3; z++) im.data[k + z] = mix(A[z], B[z], m) * n; im.data[k + 3] = 255; } g.putImageData(im, 0, 0); const p = pair(PW, PH); p.g.imageSmoothingQuality = 'high'; p.g.drawImage(c, 0, 0, PW, PH); p.g.fillStyle = 'rgba(70,40,18,.12)'; p.g.fillRect(0, 0, PW, PH); return p; }
function frontMatter(b) {
  const fly = pair(PW, PH), blank = pair(PW, PH), title = pair(PW, PH), imp = pair(PW, PH); paper(fly, true); paper(blank, false); paper(title, true); paper(imp, false);
  const M = metaOf(b); hand(fly.g, M.f[0], M.f[1], 230, 430, -.04, 'left', M.f[0] === 'nell' ? 1.3 : 1.45); if (b.t === 'Moby-Dick') hand(fly.g, 'nell', ['Finished it. March 1934.', 'He was right about the hats.'], 300, 1130, -.03, 'left', 1.05);
  hand(fly.g, 'nell', [`£${b.price}`], PW - 210, 150, .02, 'left', .95);
  const g = title.g, cx = PW / 2 + 14; g.fillStyle = '#2b1d12'; g.textAlign = 'center'; g.letterSpacing = '4px'; const ws = b.t.toUpperCase(), tl = wrapT(ws, 14); tl.forEach((l, i) => type(g, l, cx, 430 + (i - (tl.length - 1) / 2) * 104, tl.length > 2 ? 78 : 96, ['"Libre Caslon Text"', 400, 0, .05], 860)); g.textAlign = 'center'; g.textBaseline = 'alphabetic'; g.letterSpacing = '0px'; if (b.t === 'Moby-Dick') { g.font = 'italic 400 58px Newsreader'; g.fillText('or, The Whale', cx, 540); } g.save(); g.translate(cx, 830); g.scale(150, 150); inked(g, b, '#8e2a1e', '#efe3c8', '#2b1d12'); g.restore(); g.fillStyle = '#2b1d12';
  type(g, b.a, cx, 1130, 42, ['"Libre Caslon Text"', 400, 1, .12], 800); type(g, 'Marginalia', cx, 1430, 30, ['"Libre Caslon Text"', 400, 1, .22], 800); type(g, 'Christmas Steps, Bristol', cx, 1482, 32, ['Newsreader', 'italic 400', 0, 0], 800);
  const i = imp.g; i.fillStyle = '#2b1d12'; type(i, b.t === 'The Odyssey' ? 'Put into English prose by Samuel Butler, 1900' : b.t === 'Anna Karenina' ? 'Translated by Constance Garnett, 1901' : `First published ${b.y}`, PW / 2 - 14, 1400, 30, ['Newsreader', 'italic 400', 0, 0], 800); return [fly, blank, title, imp]; }
```

- The order of faces is: marbled endpaper, flyleaf, blank, title page, imprint, page 1, page 2, and so on, with a blank added if the count is odd. Two faces make one spread, so an ordinary book has 4 spreads and Moby-Dick has 6.
- Set `seed = 900 + b.i * 31` before drawing a book's pages and `seed = 300 + b.i * 17` before its cover, so a book looks the same each time it is opened.
- Pages are drawn when the book is first opened and thrown away when it goes back on the shelf. If `texts.json` has not arrived, wait for it.

### 8.6 How the pages bend

Each page surface is a sheet of 22 strips. Its profile is a list of angles that start steep at the gutter and die away exponentially across the page; a search finds the starting angle that brings the sheet to the right height.

```js
const NS = 22; let O = null; // the open book
const lineTo = (rise, W, lam) => { let lo = -1.45, hi = 1.45; const f = (a) => { let z = 0; for (let i = 0; i < NS; i++) z += sin(a * Math.exp(-(i + .5) / NS * W / lam)) * W / NS; return z; }; for (let k = 0; k < 24; k++) { const m = (lo + hi) / 2; f(m) < rise ? lo = m : hi = m; } const a = (lo + hi) / 2; return Array.from({ length: NS }, (_, i) => a * Math.exp(-(i + .5) / NS * W / lam)); };
const trace = (x, z, ang, W) => { const P = [[x, z]]; ang.forEach((a) => { x += cos(a) * W / NS; z += sin(a) * W / NS; P.push([x, z]); }); return P; };
```

- `sheetGeo()` is that sheet: 23 × 2 points, with positions and normals rewritten on every change from the profile. `stackGeo()` is the visible edge of the pile of pages below it: the top and bottom edges plus the fore-edge, using the striped page-edge texture.
- `openSet` draws the pages and hangs them in the book. `texCache` is `cnTex` for the page's colour canvas, with mipmaps. `full` is only true for Moby-Dick:

```js
function openSet(b) { // draw the pages and hang them in the book
  const W = b.w - .62, h = b.h - .6; seed = 900 + b.i * 31; const fm = frontMatter(b), full = b.t === 'Moby-Dick', spec = { size: 30, w: 720 }; let paras = full ? MOBY : (TEXT[b.t] || [b.first]), pages = setType(paras, spec); pages.w = spec.w; pages.length = min(pages.length, full ? 6 : 3); const text = [endpaper(), ...fm], names = ['Inside the cover', 'Title page'];
  pages.forEach((pg) => text.push(drawPage(pg, pages, b.t, full, b))); if (text.length % 2) { const e = pair(PW, PH); paper(e, true); text.push(e); } const mats = text.map((p) => new THREE.MeshStandardMaterial({ map: texCache(p), roughness: .93, envMapIntensity: .7 }));
  const mk = (geo, m, cast) => { const o = new THREE.Mesh(geo, m); o.receiveShadow = true; o.castShadow = !!cast; o.frustumCulled = false; o.renderOrder = 2; b.g.add(o); return o; }, side = edgeM.clone(); side.side = THREE.DoubleSide;
  const mir = (g) => { const u = g.attributes.uv; for (let i = 0; i < u.count; i++) u.setX(i, 1 - u.getX(i)); return g; };
  O = { b, W, h, mats, pages, names, full, at: 0, max: text.length / 2 - 1, open: 0, t: -1, R: mk(sheetGeo(), mats[1]), L: mk(mir(sheetGeo()), mats[0]), sR: mk(stackGeo(), side, true), sL: mk(stackGeo(), side, true), up: mk(sheetGeo(), mats[1], true), dn: mk(mir(sheetGeo()), mats[2], true), side, paste: new THREE.Mesh(new THREE.PlaneGeometry(b.w - .9, b.h - .4), mats[0]) }; O.paste.rotation.y = PI; O.paste.position.set(.42 + (b.w - .5) / 2, 0, -BT - .012); O.paste.renderOrder = 2; O.paste.receiveShadow = true; b.lid.add(O.paste); [O.L, O.dn].forEach((m) => { m.geometry.setIndex([...m.geometry.index.array].reverse()); }); O.up.visible = O.dn.visible = false; layBook(); b.block.visible = false; return O; }
```

- An open book has a left and a right page (`O.L`, `O.R`), a stack under each (`O.sL`, `O.sR`), and the two faces of the leaf being turned (`O.up`, `O.dn`), plus the endpaper pasted inside the front board. The left-hand sheets have their u coordinate mirrored and their triangles reversed. All are children of the book, with `frustumCulled = false`.
- One function lays out the whole thing from how far the book is open (`O.open`, 0 to 1), which spread it is at (`O.at`) and how far the leaf has turned (`O.t`, 0 to 1, or -1 for no leaf):

```js
function layBook() { // everything about the open book follows from two numbers: how far it is open, and where the turning leaf is
  const { b, W, h, open: o, at, t } = O, T = b.t0 - BT * 2, e = ss(0, 1, o), zb = -b.t0 / 2 + BT, a1 = -PI / 2 * e; b.hinge.rotation.y = a1; b.lid.rotation.y = a1; b.lid.position.z = b.t0 * (1 - .42 * e);
  const pr = at / 34, tl = max(.05, T * pr), tr = T - tl, gx = -b.t0 * .42 * e, zR = zb + tr, gz = mix(zR, zR - .55, e), aR = lineTo(zR - gz, W, 1.5), PR = trace(gx, gz, aR, W), BR = Array.from({ length: NS + 1 }, (_, i) => [mix(gx * .4, W, i / NS), zb]);
  const aL = lineTo(zb + tl - gz, W, 3.4), WL = at === 0 ? W + mix(0, 1.25, e) : W, aW = at === 0 ? lineTo(zb + tl - gz, WL, 3.4) : aL, PL = trace(gx, mix(zR + .01, gz, e), aW.map((a) => mix(0, PI - a, e)), WL);
  sheetSet(O.R.geometry, PR, h, 1); stackSet(O.sR.geometry, PR, BR, h); sheetSet(O.L.geometry, PL, h, -1); O.L.position.z = .02; O.R.position.z = .02; const BL = Array.from({ length: NS + 1 }, (_, i) => [mix(gx * 1.3, PL[NS][0] - .12 - tl * .25, i / NS), zb]); O.sL.visible = e > .98 && (at > 0 || t > 0 && false); if (O.sL.visible) stackSet(O.sL.geometry, PL, BL, h);
  if (t >= 0) { const E = ss(0, 1, t), ang = aR.map((r, i) => { const s = i / NS, k = clamp(E * 1.45 - .45 * (1 - s) * (1 - E)); return mix(r, PI - aL[i], ss(0, 1, k)); }), P = trace(gx, gz, ang, W).map((q) => [q[0], q[1] + .05 + .05 * sin(PI * t)]); sheetSet(O.up.geometry, P, h, 1); sheetSet(O.dn.geometry, P, h, -1); }
  O.gx = gx; poke(true); }
function dress() { const { mats, at, t } = O; O.L.material = mats[at * 2]; O.R.material = mats[min(mats.length - 1, (t >= 0 ? at + 1 : at) * 2 + 1)]; O.up.visible = O.dn.visible = t >= 0; if (t >= 0) { O.up.material = mats[at * 2 + 1]; O.dn.material = mats[at * 2 + 2]; } }
```

## 9. Interactions and motion

### 9.1 Easing and states

- `tw(seconds, ease, fn, done)` runs one tween on `requestAnimationFrame` and calls `poke(true)` on every step. With reduced motion it lasts 1 ms.
- `io` is cubic in-out: `t < .5 ? 4t³ : 1 - (-2t + 2)³ / 2`. `out` is quartic out: `1 - (1 - t)⁴`.
- `fly(to, seconds, ease, done, arc)` moves the held book: position by lerp plus `arc * sin(πt)` towards the camera, rotation by slerp, thickness factor by mix. A new flight cancels the last one.
- The held book `H` has one state at a time: `moving`, `closed`, `open`, `turning` or `drag`. Every action checks the state first, so fast clicking cannot break anything.
- Where the book sits, closed or open:

```js
let H = null; const Q = (x, y, z) => new THREE.Quaternion().setFromEuler(new THREE.Euler(x, y, z)), V3 = (x, y, z) => new THREE.Vector3(x, y, z);
function pose(kind) { // where the book sits in front of you, closed or open
  const b = H.b, tall = L.vw / L.vh < .85, frac = kind === 'open' ? (L.vh < 520 ? .76 : .8) : tall ? .5 : .68, vh = tall ? (kind === 'open' ? min(b.h / .62, (b.w + .5) / (L.vw / L.vh) / .9) : max(b.h / .5, b.w / (L.vw / L.vh) / .66)) : b.h / frac, d = max(24, vh / 2 / TAN), vw = vh * L.vw / L.vh; let x, y = 0, r;
  if (kind === 'open') { x = tall ? b.t0 * .42 + (H.side ? -1 : 1) * (b.w / 2 + .15) : b.t0 * .42; y = tall ? vh * .04 : vh * (L.vh < 520 ? .085 : .035); r = Q(tall ? -.05 : -.13, 0, 0); } else { x = tall ? -b.w / 2 + .4 : -vw * .2 - b.w / 2; y = tall ? vh * .17 : 0; r = Q(-.06, tall ? .3 : .42, 0); } return { p: V3(x, L.camY + y, L.dist - d), q: r, d }; }
```

`tall` is a window with an aspect below .85.

### 9.2 Taking a book down

1. Lock scrolling (`body.held`, which also fades the nav and the rail), show the reader and fill the panel.
2. Draw the cover if it is new (or the wrapped cover, for a blind date) and put it on the front board.
3. Slide the book straight out of its row, to `home + (0, .3, b.w + 2)`: .42 s, `io`.
4. Move it from `world` to `held` with `attach`, set its meshes to `renderOrder 2`, and on the next frame photograph the shelf (9.3) and dim it over .8 s.
5. Place `desk` at `(-22, camY + 34, z + 46)` aimed at the book (`z` is the book's), and fly to the closed pose: 1.05 s, `io`, arc 6. When the book is opened, move the lamp and its target to the open pose's `z` in the same way.
6. State `closed`. Focus "Open it".

While it is closed, a mouse tilts the book by up to .2 rad sideways and .1 rad up and down.

### 9.3 The soft shelf

The shelf is rendered once at a third of the size, blurred with two passes each way, and shown on a plane 24 units in front of the case. Then `world` is hidden, so only the book is drawn while you read.

```js
const blurS = { a: null, b: null, scene: new THREE.Scene(), cam: new THREE.OrthographicCamera(-1, 1, 1, -1, 0, 1) }; blurS.m = new THREE.ShaderMaterial({ uniforms: { t: { value: null }, d: { value: new THREE.Vector2() } }, vertexShader: 'varying vec2 v; void main(){ v = uv; gl_Position = vec4(position.xy, 0., 1.); }', fragmentShader: 'varying vec2 v; uniform sampler2D t; uniform vec2 d; void main(){ vec4 c = vec4(0.); float w = 0.; for (int i = -8; i <= 8; i++) { float k = exp(-float(i*i)/26.); c += min(texture2D(t, v + d*float(i)), vec4(4.))*k; w += k; } gl_FragColor = c/w; }', depthTest: false, depthWrite: false }); blurS.scene.add(new THREE.Mesh(new THREE.PlaneGeometry(2, 2), blurS.m));
const veil = new THREE.Mesh(new THREE.PlaneGeometry(1, 1), new THREE.MeshBasicMaterial({ blending: THREE.CustomBlending, opacity: 0, depthWrite: false, depthTest: false })); veil.renderOrder = 1; // over the shelf, under the book in your hands
 veil.visible = false; scene.add(veil);
function blurShelf() { // one soft photograph of the shelf, then it stops being drawn while you read
  const w = round(L.vw / 3), h = round(L.vh / 3); [blurS.a, blurS.b].forEach((r) => r?.dispose()); blurS.a = new THREE.WebGLRenderTarget(w, h, { type: THREE.HalfFloatType }); blurS.b = blurS.a.clone(); held.visible = false; const v = veil.visible; veil.visible = false; world.visible = true; renderer.setRenderTarget(blurS.a); renderer.render(scene, camera); for (let i = 0; i < 2; i++) { blurS.m.uniforms.t.value = blurS.a.texture; blurS.m.uniforms.d.value.set((1.3 + i) / w, 0); renderer.setRenderTarget(blurS.b); renderer.render(blurS.scene, blurS.cam); blurS.m.uniforms.t.value = blurS.b.texture; blurS.m.uniforms.d.value.set(0, (1.3 + i) / h); renderer.setRenderTarget(blurS.a); renderer.render(blurS.scene, blurS.cam); } renderer.setRenderTarget(null); held.visible = true; veil.visible = v; veil.material.map = blurS.a.texture; veil.material.needsUpdate = true;
  const z = 24; veil.position.set(0, L.camY, z); const q = (L.dist - z) * TAN * 2; veil.scale.set(q * L.vw / L.vh * 1.03, q * 1.03, 1); }
```

- `dim(to, seconds)` moves the plane's opacity to `to`, its colour from 1 to .34 as it goes, and `desk.intensity` to `to * 3.3`. At the end `world.visible = !to`. When the book goes back, `world` is shown again first.

### 9.4 Opening, turning, closing, putting back

- **Open:** the panel gives way to the bar (`body.reading`). The book flies to the open pose in 1.25 s while `O.open` goes from 0 to 1 in 1.35 s, both `io`. Focus "Turn the page".
- **Turn:** `O.t` runs to 1 (or from 1 to 0 going back) in `max(.25, distance * .95)` seconds, `io`. While a leaf is up, the page below it already shows the next spread. When it lands, `O.at` changes and the leaf is hidden.
- **Drag to turn:** past 10 px of sideways movement the leaf follows the pointer; half the window's width is a full turn (.9 of it on a tall screen). On release it carries on in the direction of the last movement if that was over 3 px, otherwise to the nearer side, 1.4 times faster than a click.
- **Close:** 1.1 s back to the closed pose while `O.open` goes to 0 over 1 s. Focus "Open it".
- **Put back:** an open book closes first. The shelf brightens over .8 s, the open-book meshes and page textures are disposed of, the book flies to the front of its gap (.95 s, `io`, arc 5), goes back into `world`, and slides home (.4 s, `out`). Then scrolling is unlocked and focus goes to that book's button in the hidden list.
- `#where` reads, by spread: "Nell’s copy" for Moby-Dick or "Inside the cover" for the rest; "Title page"; "Page 1"; "Pages 2 and 3"; "Pages 4 and 5"; "Page 6". On a tall screen the text pages are named one at a time: "Page 2", then "Page 3".
- "Turn back" is disabled on the first spread and "Turn the page" on the last.
- `#read` is given the plain text of the pages on show.

### 9.5 Pointer and keyboard

- **Hover** (mouse only): the book slides 3 units towards you and `#tag` follows the pointer, 16 px right of it and 20 px below, kept inside the window: the title in italic, then the author. Wrapped books show the note in curly quotes. The canvas gets a pointer cursor.
- **Click or tap** (moved 8 px or less): on the shelf, takes the book down. With a closed book, on the book opens it and off the book puts it back. With an open book, the right half turns forward, the left half back, and off the book closes it.
- Touch: the canvas has `touch-action: pan-y` so the page scrolls, and `touchmove` is cancelled while a book is held.
- **Escape** closes an open book, and pressed again puts it back. If something is moving, it waits, checking every 60 ms. **Left and right arrows** turn pages. **Tab** goes round the reader's visible, enabled buttons and does not leave it.

### 9.6 Panel, moods, blind date and basket

- Panel: meta `` `${y}, ${binding}, ${p} pages` ``, where binding is "leather" for the six leather books, "paperback" for `paper` and "cloth" otherwise. Then title, author, blurb and `£{price}`. Buttons: "Open it", "Add to basket", "Put it back".
- Moby-Dick's blurb is replaced by "A whaling voyage that turns into one man’s private war with the sea. This copy has notes in two hands."
- Moods, in order: "All", "The sea", "Love", "Ghosts", "Cities", "Childhood", "Time" (keys `all`, `sea`, `love`, `ghosts`, `cities`, `childhood`, `time`). Each is a `button.chip` with `aria-pressed`. Choosing one brings its books 1.6 units forward, pushes the others 3 units back and fades their spines to 32%. They stay clickable. "All" puts everything level.
- **"Blind date"** (`button.chip.blind#blind`, `aria-pressed`, title "Wrap the books and choose one by its note"):
  - It wraps the shelf one book at a time, by x position, 34 ms apart. Each book gives a 2.6-unit jump back as it changes. Pressing it again unwraps them the same way.
  - The hint in the rail changes to "All wrapped up. Choose one by its note." and back.
  - The hidden list's buttons change to `A wrapped book: {note}`, so the title is not given away.
  - The panel shows "Blind date with a book", the note in curly quotes (italic), "Unwrap it to find out what it is.", the price, and "Unwrap it" in place of "Open it".
- **Unwrapping:** cut the wrapped cover's picture in two down a jagged line (26 points, up to 23 px either side of the middle, edged 9 px wide in `#ead3ac`). Put the halves on two planes over the front board, with the real cover under them, and over 1.15 s let them move apart 9 units, fall 13, swing forward 4 and turn, with `e = t²(1.6 - .6t)`, fading from 60%. The panel changes to the real book straight away. When the paper is gone, focus "Open it".
- **Basket:** "Add to basket" raises the number in the nav and shows a toast: `{title} is in your basket. This is a demo, so there’s no checkout.` For a wrapped book the title is "Your blind date".
- A toast shows for 2600 ms; a new one restarts the timer.

### 9.7 Timings at a glance

| what | time and easing |
|---|---|
| book slides out / flies to you | .42 s / 1.05 s, cubic in-out |
| shelf dims or brightens | .8 s |
| book opens / closes | 1.35 s / 1.0 s |
| one page | .95 s |
| from one page to the other on a phone | .5 s |
| book flies back / slides home | .95 s / .4 s, quartic out |
| paper tears off | 1.15 s |
| books shifting on the shelf (hover, moods, wrapping) | damped, `1 - exp(-dt * 11)`; the fade `1 - exp(-dt * 9)` |
| nav, rail and bar | opacity .4 s |
| panel | opacity .4 s after .3 s, transform .6 s after .3 s |

## 10. The back room and the shop door

Both are plain HTML and CSS below the case.

### 10.1 Markup and copy (verbatim)

```html
<section id="events" class="room">
  <div class="room-head">
    <h2>This week in the back room</h2>
    <p>It’s all free and it all happens by the stove. There are only twenty chairs, so tear off a slip and we’ll keep you one.</p>
  </div>
  <div class="board"><div class="baize">
    <article class="notice slip" style="--r:-1.6deg"><i class="pin"></i><div class="sheet">
      <p class="lib">Marginalia <span>Christmas Steps</span></p>
      <h3>Slow reading group</h3>
      <p class="when">Tuesday, 19:00</p>
      <p>One chapter of <em>Middlemarch</em> a week, read aloud. We’re on chapter twelve, and newcomers are welcome.</p>
      <ol class="stamps" id="stamps" aria-hidden="true"></ol>
      </div><button class="tabs" data-event="the reading group" data-day="Tuesday" data-left="5"></button></article>
    <article class="notice chart" style="--r:1.1deg"><i class="pin b"></i><div class="sheet">
      <svg viewBox="0 0 400 250" aria-hidden="true"><g fill="none" stroke="#6b5534"><g stroke-width=".5" opacity=".55"><path d="M306 78 0 6M306 78 0 150M306 78 70 250M306 78 200 0M306 78 250 250M306 78 400 230M306 78 400 20M306 78 0 78M306 78V250M306 78V0"/></g>
        <path fill="#dcc592" stroke-width="1.6" d="M0 40c22-4 30 10 48 8 14-2 16-16 34-14 20 2 14 20 34 24 16 4 26-8 38 2 14 12-6 22 4 36 8 12 26 6 30 20 4 16-20 18-18 34 2 12 18 14 14 28-6 18-34 8-46 22-10 12-2 30-18 38-12 6-26-2-40 4-10 4-14 8-18 8H0Z"/>
        <path stroke-width=".8" d="M0 28c26-4 34 8 50 7 14-2 18-16 36-13 22 3 18 20 36 24 18 4 30-7 44 5 14 13-3 24 5 36 8 11 26 8 30 24 4 18-18 20-16 34 2 11 17 15 12 32-7 21-34 13-45 26-9 11-3 28-16 41"/><path stroke-width=".6" stroke-dasharray="1.5 3" d="M0 12c30-4 40 7 54 6 16-2 20-17 40-13 24 4 22 21 40 25 20 4 34-6 50 9 14 14 0 26 7 36 8 11 27 10 31 29 4 20-16 22-14 34 2 10 16 17 10 37-8 24-34 18-44 30-8 10-4 26-10 45"/>
        <path stroke-width="1" d="M18 82c14-10 20 4 34-4M24 96c14-10 20 4 34-4M50 150c12-9 18 4 30-3M44 164c12-9 18 4 30-3"/></g>
        <g fill="#5a4426" font-family="Newsreader,serif" font-style="italic" font-size="10"><text x="214" y="60">7</text><text x="236" y="112">11</text><text x="222" y="166">9</text><text x="262" y="146">14</text><text x="216" y="222">12</text><text x="258" y="206">17</text><text x="344" y="150">22</text><text x="330" y="200">19</text><text x="366" y="110">26</text><text x="246" y="28">8</text><text x="352" y="40">24</text></g>
        <g transform="translate(306 78)"><circle r="23" fill="#ecd9ae" stroke="#6b5534"/><g fill="#8e2a1e"><path d="M0-34 5-5 0 0ZM34 0 5 5 0 0ZM0 34-5 5 0 0ZM-34 0-5-5 0 0Z"/></g><g fill="#4b3a22"><path d="M0-34-5-5 0 0ZM34 0 5-5 0 0ZM0 34 5 5 0 0ZM-34 0-5 5 0 0Z"/></g></g>
        <text x="24" y="128" fill="#4b3a22" font-family="Newsreader,serif" font-style="italic" font-size="15" transform="rotate(-8 24 128)">Somerset</text></svg>
      <h3>How to read old maps</h3>
      <p class="when">Thursday, 18:30</p>
      <p>A short talk by a map dealer from down the road, with a box of 19th-century charts you can touch.</p>
      </div><button class="tabs" data-event="the map talk" data-day="Thursday" data-left="4"></button></article>
    <article class="notice crayon" style="--r:-.7deg"><i class="pin c"></i><div class="sheet">
      <svg viewBox="0 0 320 210" aria-hidden="true"><defs><filter id="wax" x="-5%" y="-5%" width="110%" height="110%"><feTurbulence type="fractalNoise" baseFrequency=".9" numOctaves="2" seed="4" result="n"/><feDisplacementMap in="SourceGraphic" in2="n" scale="5" result="d"/><feColorMatrix in="n" values="0 0 0 0 0  0 0 0 0 0  0 0 0 0 0  0 0 0 -7 4.6" result="m"/><feComposite in="d" in2="m" operator="in"/></filter></defs>
        <g filter="url(#wax)" fill="none" stroke-linecap="round" stroke-linejoin="round" stroke-width="5"><g stroke="#f0b323"><circle cx="268" cy="42" r="20"/><path d="M256 34l24 16M254 46l26-10M268 10v-6M296 30l10-6M300 50l12 3M288 68l8 9M240 26l-9-7M237 50l-11 4"/></g>
        <g stroke="#2f8f4e"><path d="M10 96c10-60 30-74 52-78M10 96c-2-40 4-60 20-82M30 14c30 6 44 30 50 70M44 12c26 10 40 22 58 58M26 20c4 20 4 44 2 66M50 18c6 16 10 34 10 54"/></g>
        <g stroke="#2d6fb5"><path d="M4 170c18-12 30 10 48 0s30 10 48 0 30 10 48 0 30 10 48 0 30 10 48 0 30 10 48 0M20 190c18-12 30 10 48 0s30 10 48 0 30 10 48 0 30 10 48 0 30 10 48 0"/></g>
        <g stroke="#c0392b"><path d="M84 132h150c-6 26-20 34-36 34h-78c-20 0-32-14-36-34ZM98 142h122M106 152h108M118 160h84"/></g>
        <g stroke="#4a3b35"><ellipse cx="130" cy="112" rx="15" ry="19"/><circle cx="130" cy="82" r="14"/><path d="M144 82l12 5M125 78v1M136 78v1M122 108h16M122 116h16M140 108l34 40M120 100l-6 20"/></g>
        <g stroke="#9a6233"><ellipse cx="194" cy="114" rx="14" ry="18"/><circle cx="194" cy="86" r="13"/><circle cx="185" cy="73" r="5"/><circle cx="203" cy="73" r="5"/><path d="M190 84v1M200 84v1M190 92c4 3 6 3 9 0M206 120c22 4 26-14 40-10"/></g></g></svg>
      <h3>Story hour!</h3>
      <p class="when">Saturday, 10:30</p>
      <p>For ages four to eight. This month it’s <em>The Wind in the Willows</em>, one river adventure at a time.</p>
      </div><button class="tabs" data-event="story hour" data-day="Saturday" data-left="6"></button></article>
  </div></div>
</section>

<section id="visit" class="street">
  <div class="door">
    <div class="glass">
      <p class="gilt big">Marginalia</p>
      <p class="gilt mid">Old books bought and sold</p>
      <p class="gilt addr">14 Christmas Steps, Bristol</p>
      <div class="hang" id="hang"><i></i><b id="openword">Open</b><span id="opennote"></span></div>
    </div>
    <div class="knob" aria-hidden="true"></div>
  </div>
  <div class="info">
    <h2>Come and have a look</h2>
    <dl class="hours" id="hours"><div data-d="1"><dt>Monday</dt><dd>Closed</dd></div><div data-d="2,3,4,5,6"><dt>Tuesday to Saturday</dt><dd>10:00 to 18:00</dd></div><div data-d="0"><dt>Sunday</dt><dd>12:00 to 16:00</dd></div></dl>
    <div class="card"><h3>Selling books?</h3><p>We buy on Wednesday mornings. Bring them in, no appointment needed. Yes, we look at the ones with writing in too.</p></div>
  </div>
</section>
</main>
```

### 10.2 CSS

`--tx0` is set by JS to the wood texture's absolute address; `--bz` is the baize, drawn below.

```css
/* ---------- the back room ---------- */
.room { position: relative; padding: clamp(64px, 10vh, 110px) var(--gutter) clamp(80px, 12vh, 130px); background: radial-gradient(90% 70% at 50% 30%, rgba(255,176,96,.16), transparent 70%), linear-gradient(#0d0704, rgba(13,7,4,.5) 14%, rgba(13,7,4,.72)), var(--tx0) center / 760px; }
.room-head { display: flex; justify-content: space-between; align-items: end; gap: 20px 60px; margin-bottom: 40px; }
.room h2, .street h2 { font-size: clamp(38px, 4.6vw, 68px); line-height: 1.04; font-variation-settings: "opsz" 72; max-width: 12ch; }
.room-head p { margin: 0 0 6px; max-width: 29rem; color: var(--cream); font-size: 17px; text-wrap: pretty; }
.board { padding: 22px; border-radius: 5px; background: linear-gradient(rgba(60,26,8,.35), rgba(20,8,2,.55)), var(--tx0) 30% 20% / 420px; box-shadow: 0 34px 60px rgba(0,0,0,.55), inset 0 2px 1px rgba(255,214,160,.28), inset 0 -2px 2px rgba(0,0,0,.6); }
.baize { --bz: none; display: grid; grid-template-columns: 1fr 1.12fr 1fr; align-items: start; gap: clamp(20px, 3.4vw, 56px); padding: clamp(34px, 4.4vw, 62px) clamp(18px, 4vw, 60px) clamp(44px, 5vw, 70px); background: radial-gradient(80% 90% at 42% 12%, rgba(255,214,150,.24), transparent 62%), var(--bz), #23493a; box-shadow: inset 0 0 0 2px rgba(10,6,3,.7), inset 0 12px 26px rgba(0,0,0,.6), inset 0 -6px 18px rgba(0,0,0,.35); }
.notice { position: relative; color: #2b1d12; transform: rotate(var(--r)); transform-origin: 50% 12px; transition: transform .7s cubic-bezier(.3,1.8,.5,1); filter: drop-shadow(0 2px 1px rgba(0,0,0,.3)) drop-shadow(0 14px 14px rgba(0,0,0,.38)); }
.notice:nth-child(2) { margin-top: 26px; } .notice:nth-child(3) { margin-top: 6px; }
@media (hover: hover) { .notice:hover { transform: rotate(calc(var(--r) * -.5)); } }
.pin { position: absolute; z-index: 2; left: 50%; top: 8px; width: 20px; height: 20px; margin-left: -10px; border-radius: 50%; background: radial-gradient(circle at 36% 30%, #ffd9cf 0 8%, #d8442f 26%, #8d1c10 78%); box-shadow: 3px 7px 5px rgba(0,0,0,.4); }
.pin.b { background: radial-gradient(circle at 36% 30%, #fff5d6 0 8%, #d9a93f 26%, #7d5510 78%); } .pin.c { background: radial-gradient(circle at 36% 30%, #dff0ff 0 8%, #3f7fb5 26%, #173f66 78%); }
.sheet { padding: 44px 26px 22px; background: linear-gradient(100deg, rgba(120,80,34,.12), transparent 16% 84%, rgba(120,80,34,.16)), #efe3c8; }
.notice h3 { font-size: 31px; line-height: 1.05; margin: 0 0 4px; } .notice p { margin: 0; font-size: 16px; line-height: 1.45; } .notice .when { font-weight: 600; margin-bottom: 10px; color: #8e2a1e; }
.lib { display: flex; justify-content: space-between; padding-bottom: 8px; margin-bottom: 16px !important; border-bottom: 2px solid #2b1d12; font: 700 14px "Libre Caslon Text", serif; } .lib span { font-weight: 400; }
.stamps { list-style: none; display: grid; grid-template-columns: 1fr 1fr; margin: 18px 0 0; padding: 0; border-top: 1px solid rgba(43,29,18,.45); }
.stamps li { display: flex; align-items: center; gap: 10px; height: 31px; border-bottom: 1px solid rgba(43,29,18,.3); font: 400 13px "Libre Caslon Text", serif; } .stamps li:nth-child(odd) { border-right: 1px solid rgba(43,29,18,.45); } .stamps li:nth-child(even) { padding-left: 10px; }
.stamps b { width: 16px; font-weight: 400; opacity: .7; } .stamps span { font: 600 15px Oswald, sans-serif; letter-spacing: .06em; color: #3a3f86; opacity: var(--o); transform: rotate(var(--t)) translateY(var(--y)); } .stamps li.now span { color: #b02a1c; opacity: .95; }
.chart .sheet { padding: 0 0 22px; background: linear-gradient(110deg, rgba(110,70,26,.24), transparent 24% 74%, rgba(110,70,26,.28)), #e6d2a2; } .chart svg { display: block; width: 100%; border-bottom: 1px solid rgba(80,58,28,.5); margin-bottom: 18px; } .chart .sheet > :not(svg) { margin-inline: 26px; }
.crayon .sheet { background: #fbf6ea; padding-top: 34px; } .crayon svg { display: block; width: 100%; margin-bottom: 8px; } .crayon h3 { font: 400 29px "Gloria Hallelujah", cursive; color: #2d6fb5; line-height: 1.3; }
.tabs { position: relative; display: flex; width: 100%; height: 74px; padding: 0; border: 0; background: none; color: inherit; font: inherit; cursor: pointer; }
.tabs i { flex: 1; display: grid; place-items: center; background: #efe3c8; border-top: 1px dashed rgba(43,29,18,.4); border-left: 1px solid rgba(43,29,18,.42); font: 500 12.5px/1.15 "IBM Plex Sans", sans-serif; writing-mode: vertical-rl; transform-origin: 50% 0; transition: transform .3s, background .2s; }
.tabs i:first-child { border-left: 0; } .chart .tabs i { background: #e6d2a2; } .crayon .tabs i { background: #fbf6ea; }
.tabs i.gone { background: none !important; border-color: transparent; color: transparent; border-top: 0; clip-path: none; } .tabs i.gone::before { content: ""; align-self: start; width: 100%; height: 5px; writing-mode: horizontal-tb; background: #efe3c8; clip-path: polygon(0 0, 100% 0, 100% 70%, 82% 40%, 66% 90%, 45% 50%, 28% 100%, 12% 45%, 0 80%); } .chart .tabs i.gone::before { background: #e6d2a2; } .crayon .tabs i.gone::before { background: #fbf6ea; } .tabs i.gone { place-items: start stretch; }
.tabs:not(:disabled):hover i.next, .tabs:focus-visible i.next { transform: rotateX(-24deg) rotate(4deg); background: #fff7e2; }
.tabs:focus-visible { outline: 3px solid var(--gold); outline-offset: 5px; } .tabs:disabled { cursor: default; }
.tabs i.off { animation: tearoff 1.1s cubic-bezier(.4,0,.8,.6) forwards; z-index: 2; } @keyframes tearoff { 18% { transform: rotate(16deg); } to { transform: translate(60px, 340px) rotate(130deg); opacity: 0; } }
.saved { position: absolute; left: 0; right: 0; top: 18px; text-align: center; font: 400 30px/1 "Reenie Beanie", cursive; color: #f3ead6; }
/* ---------- the shop door ---------- */
.street { display: grid; grid-template-columns: minmax(0, 1.25fr) minmax(0, 1fr); align-items: center; gap: clamp(36px, 6vw, 100px); padding: clamp(70px, 11vh, 120px) var(--gutter); background: linear-gradient(#0d0704, #14100c); }
.door { position: relative; padding: clamp(20px, 3vw, 40px) clamp(20px, 3vw, 40px) clamp(20px, 3vw, 40px) clamp(48px, 6vw, 84px); border-radius: 4px; background: linear-gradient(100deg, rgba(255,220,170,.12), transparent 40%, rgba(0,0,0,.3)), #1d3b31; box-shadow: 0 30px 60px rgba(0,0,0,.6), inset 0 1px 0 rgba(255,240,210,.2), inset 0 0 0 9px rgba(0,0,0,.1), inset 0 0 0 10px rgba(255,240,210,.07); }
.knob { position: absolute; left: clamp(12px, 1.7vw, 24px); top: 56%; width: clamp(24px, 2.6vw, 36px); aspect-ratio: 1; border-radius: 50%; background: radial-gradient(circle at 36% 30%, #fff2c4, #d3a044 32%, #6d4611 82%); box-shadow: 4px 10px 12px rgba(0,0,0,.5); }
.glass { position: relative; overflow: hidden; display: flex; flex-direction: column; align-items: center; min-height: clamp(430px, 40vw, 570px); padding: clamp(30px, 4vw, 54px) 18px; text-align: center; background: linear-gradient(112deg, transparent 30%, rgba(255,255,255,.07) 30.2% 41%, transparent 41.2% 45%, rgba(255,255,255,.045) 45.2% 49%, transparent 49.2%), radial-gradient(circle 70px at 18% 66%, rgba(255,184,92,.5), transparent), radial-gradient(circle 44px at 76% 60%, rgba(255,150,70,.42), transparent), radial-gradient(circle 90px at 90% 82%, rgba(255,196,120,.34), transparent), radial-gradient(circle 54px at 38% 84%, rgba(255,120,70,.3), transparent), linear-gradient(#1b120b, #3a2110 72%, #22130a); box-shadow: inset 0 0 0 3px rgba(0,0,0,.5), inset 0 10px 34px rgba(0,0,0,.8); }
.gilt { margin: 0; background: linear-gradient(172deg, #fff0c0 8%, #e3b354 40%, #a87320 58%, #f2cf82 82%); -webkit-background-clip: text; background-clip: text; color: transparent; filter: drop-shadow(0 2px 0 rgba(30,14,2,.9)); }
footer { background: #14100c; }
.gilt.big { padding: 0 .06em .14em; margin-bottom: -.1em; font: 700 clamp(38px, 5.4vw, 80px)/1.15 "Libre Caslon Text", serif; letter-spacing: -.01em; } .gilt.mid { font: 400 clamp(17px, 1.7vw, 25px)/1.4 "Libre Caslon Text", serif; margin-top: 4px; } .gilt.addr { order: 3; margin-top: auto; padding-top: 24px; font: 400 clamp(16px, 1.5vw, 21px)/1.3 "Libre Caslon Text", serif; }
.hang { position: relative; margin-top: 74px; padding: 16px 34px 18px; min-width: 230px; border-radius: 5px; isolation: isolate; background: linear-gradient(170deg, #f7ecd2, #dcc89c); color: #7d1f14; box-shadow: 0 14px 24px rgba(0,0,0,.55); transform-origin: 50% -56px; animation: sway 5s ease-in-out infinite alternate; }
.hang i { z-index: -1; position: absolute; left: 50%; top: -36px; width: 84px; height: 84px; margin-left: -42px; border: solid #cdb98e; border-width: 2px 0 0 2px; transform: rotate(45deg); }
.hang b { display: block; font: 700 46px/1.1 "Libre Caslon Text", serif; } .hang span { font-size: 15px; color: #3a2718; } .hang.shut { color: #2b3f63; }
@keyframes sway { from { transform: rotate(-1.3deg); } to { transform: rotate(1.3deg); } }
.hours { margin: 26px 0 38px; font-size: 18px; } .hours div { display: flex; justify-content: space-between; gap: 20px; padding: 13px 0; border-bottom: 1px solid var(--line); color: var(--cream-2); } .hours dd { margin: 0; font-variant-numeric: tabular-nums; } .hours .today { color: var(--cream); font-weight: 600; }
.card { max-width: 400px; padding: 24px 26px 26px; background: #f3ead6; color: #2b1d12; transform: rotate(-1.4deg); box-shadow: 0 16px 26px rgba(0,0,0,.45); } .card h3 { font: 400 38px/1 "Reenie Beanie", cursive; color: #8e2a1e; margin: 0 0 8px; } .card p { margin: 0; font-size: 16px; line-height: 1.5; }
.chip.blind { border-style: dashed; border-color: rgba(227,190,118,.75); color: #f0d49a; margin-left: 8px; } .chip.blind[aria-pressed="true"] { background: #b58f60; color: #21140a; border-color: #b58f60; }
.panel.wrapped h2 { font-size: clamp(30px, 3.2vw, 46px); line-height: 1.1; font-style: italic; }
@media (max-width: 1080px) { .baize { grid-template-columns: 1fr 1fr; } .notice:nth-child(3) { grid-column: 1 / -1; width: min(100%, 420px); justify-self: center; } }
@media (max-width: 960px) { .room-head { display: block; } .room-head p { margin-top: 16px; } .street { grid-template-columns: 1fr; } }
@media (max-width: 700px) { .board { padding: 12px; margin-inline: -8px; } .baize { grid-template-columns: 1fr; gap: 40px; padding: 32px 16px 44px; } .notice, .notice:nth-child(n) { margin-top: 0; transform: rotate(calc(var(--r) * .5)); } .hang b { font-size: 40px; } .chip.blind { order: -1; margin: 0 4px 0 0; } }
@media (prefers-reduced-motion: reduce) { .hang, .tabs i.off { animation-duration: .01s; animation-iteration-count: 1; } .notice { transition: none; } }
```

### 10.3 Behaviour

```js
for (const [k, f] of [['--tx0', 'wood_table_worn_diff.webp']]) document.documentElement.style.setProperty(k, `url(${BASE}${f})`); // absolute, so it also works at /marginalia with no trailing slash
{ const [c, g] = canvas(180, 180); for (let i = 0; i < 9000; i++) { g.fillStyle = `rgba(${rnd() < .5 ? '0,0,0' : '190,230,200'},${rnd() * .11})`; g.fillRect(rnd() * 180, rnd() * 180, 1 + rnd() * 2.5, 1); } document.querySelector('.baize').style.setProperty('--bz', `url(${c.toDataURL()})`); }
{ const now = new Date(), next = new Date(now); next.setDate(now.getDate() + ((2 - now.getDay() + 7) % 7)); $('stamps').innerHTML = Array.from({ length: 12 }, (_, i) => { const d = new Date(next); d.setDate(next.getDate() - (11 - i) * 7); return `<li${i === 11 ? ' class="now"' : ''}><b>${i + 1}</b><span style="--t:${((rnd() - .5) * 9).toFixed(1)}deg;--y:${((rnd() - .5) * 5).toFixed(1)}px;--o:${(.5 + rnd() * .4).toFixed(2)}">${d.toLocaleDateString('en-GB', { day: '2-digit', month: 'short' }).toUpperCase()}</span></li>`; }).join(''); }
document.querySelectorAll('.tabs').forEach((b) => { const n = 8, left = +b.dataset.left, gone = new Set(); while (gone.size < n - left) gone.add(Math.floor(rnd() * n)); b.innerHTML = Array.from({ length: n }, (_, i) => `<i class="${gone.has(i) ? 'gone' : ''}">Save me<br>a chair</i>`).join(''); b.setAttribute('aria-label', `Save me a chair for ${b.dataset.event}`); const free = [...b.children].filter((x) => !x.classList.contains('gone')), t = free[Math.floor(free.length / 2)]; t.classList.add('next');
  b.onclick = () => { t.classList.remove('next'); t.classList.add('off'); b.disabled = true; b.setAttribute('aria-label', `Chair saved for ${b.dataset.event}`); toast(`We’d save you a chair for ${b.dataset.event}. This is a demo, so nothing was booked.`); }; });
{ const f = new Intl.DateTimeFormat('en-GB', { timeZone: 'Europe/London', weekday: 'short', hour: 'numeric', minute: 'numeric', hourCycle: 'h23' }).formatToParts(new Date()), v = (k) => f.find((p) => p.type === k).value, day = ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat'].indexOf(v('weekday')), h = +v('hour') + v('minute') / 60, H0 = [[12, 16], null, [10, 18], [10, 18], [10, 18], [10, 18], [10, 18]], t = H0[day], open = !!t && h >= t[0] && h < t[1];
  let note = open ? `until ${t[1]}:00 today` : ''; if (!open) { if (t && h < t[0]) note = `until ${t[0]}:00 today`; else { let d = day, n = 0; do { d = (d + 1) % 7; n++; } while (!H0[d]); note = `until ${n === 1 ? 'tomorrow' : 'Tuesday'} at ${H0[d][0]}:00`; } } $('openword').textContent = open ? 'Open' : 'Closed'; $('opennote').textContent = note; $('hang').classList.toggle('shut', !open); document.querySelectorAll('#hours > div').forEach((x) => x.classList.toggle('today', x.dataset.d.split(',').includes(String(day)))); }
```

- **Baize:** 9000 short specks on a 180 px tile over `#23493a`.
- **Reading-group card:** twelve Tuesdays, a week apart, ending with the coming one (today, if today is Tuesday). Each is stamped a little crooked and a little faded; the last is red.
- **Tear-off slips:** each poster has eight, with some already gone (5, 4 and 6 are left). The row of slips is a single button. Pressing it takes the middle one of those left, which swings, drops 340 px and fades over 1.1 s. The button is then disabled, relabelled "Chair saved for …", and a toast says nothing was booked. When you hover or focus the button, the slip that will go lifts first.
- **Door sign:** worked out from the time in Europe/London, not the visitor's own. Open Tuesday to Saturday 10:00 to 18:00 and Sunday 12:00 to 16:00, closed on Monday. Below "Open": "until 18:00 today" (16:00 on Sunday). Below "Closed": "until 10:00 today", "until tomorrow at 12:00" (or 10:00) or, after closing on Sunday, "until Tuesday at 10:00". "Closed" is blue (`#2b3f63`), "Open" red (`#7d1f14`). Today's line in the opening hours is bold. It is set once, when the page loads.
- The sign sways from -1.3° to 1.3° on its string, 5 s each way.

## 11. Performance

- **Draw only when something moves.** One `requestAnimationFrame` loop runs, but it returns early unless `dirty` is above 0. A still page draws 0 frames a second. Once the case has scrolled away, nothing is drawn at all. The shadow map is only redrawn when `shadowDirty` is set (`shadowMap.autoUpdate = false`).

```js
let ft = 0; function frame(now) { requestAnimationFrame(frame); const dt = min(.05, (now - ft) / 1000); ft = now; if (!L.px || scrollY > L.total * L.px) return;
  ptr.sx = mix(ptr.sx, ptr.x, 1 - Math.exp(-dt * 5)); ptr.sy = mix(ptr.sy, ptr.y, 1 - Math.exp(-dt * 5)); if (!coarse && !reduced && abs(ptr.sx - ptr.x) + abs(ptr.sy - ptr.y) > .004) dirty = max(dirty, 1);
  if (!H) { let mv = false; for (const b of BOOKS) { if (!b.home || b.out) continue; const inn = mood === 'all' || b.mood.includes(mood), to = (inn ? (mood === 'all' ? 0 : 1.6) : -3) + (hot === b ? 3 : 0), k = inn ? 1 : .32; if (abs(to - b.off) > .004) { b.off = reduced ? to : mix(b.off, to, 1 - Math.exp(-dt * 11)); mv = true; b.g.position.set(b.home.p.x, b.home.p.y, b.home.p.z + b.off); } b.lit ??= 1; if (abs(b.lit - k) > .01) { b.lit = mix(b.lit, k, 1 - Math.exp(-dt * 9)); b.spineM.color.setScalar(b.lit); mv = true; } } if (mv) poke(true); }
  else if (H.state === 'closed' && !coarse && !reduced) { const p = pose('closed'); H.b.g.quaternion.copy(p.q).premultiply(Q(ptr.sy * .1, ptr.sx * .2, 0)); shadowDirty = shadowDirty || dirty > 0; }
  if (dirty <= 0) return; dirty--; if (!H) place(); if (shadowDirty) { renderer.shadowMap.needsUpdate = true; shadowDirty = false; } renderer.render(scene, camera); window.__frames = (window.__frames || 0) + 1; }
addEventListener('scroll', () => { if (!H) { hover(null); place(); poke(true); } }, { passive: true });
```

(`window.__frames` is only there for measuring.)

- **Get everything onto the graphics chip while the page is still.** Without this, a real phone froze during the first scroll, because each new shelf brought in books whose pictures and shaders had never been used. The warm-up starts 60 ms after the last file has loaded, or after 6 s, and does small pieces of work with a pause between them. It waits whenever a book is held or the page has scrolled in the last 200 ms.

```js
let warmed = false; async function warm() { if (warmed) return; warmed = true; const nap = () => new Promise((r) => setTimeout(r, 24)), calm = async () => { do await nap(); while (H || performance.now() - scrolledAt < 200); };
  await calm(); try { await renderer.compileAsync(scene, camera); } catch {}
  const pics = new Set(); scene.traverse((o) => { for (const m of [o.material].flat()) if (m) for (const k in m) if (m[k]?.isTexture && m[k].image) pics.add(m[k]); });
  for (const t of pics) { await calm(); renderer.initTexture(t); }
  const all = []; world.traverse((o) => { if (o.isMesh && o.frustumCulled && o.visible) all.push(o); });
  for (let i = 0; i < all.length; i += 24) { await calm(); const some = all.slice(i, i + 24); some.forEach((o) => { o.frustumCulled = false; }); renderer.render(scene, camera); some.forEach((o) => { o.frustumCulled = true; }); }
  await calm(); blurShelf(); poke(true); document.body.dataset.warm = Math.round(performance.now()); }
let scrolledAt = -1e4; addEventListener('scroll', () => { scrolledAt = performance.now(); }, { passive: true });
THREE.DefaultLoadingManager.onLoad = () => setTimeout(warm, 60); setTimeout(warm, 6000);
```

  - It compiles the shaders, uploads every texture one at a time, then draws all the meshes in groups of 24 with culling off, so hidden shelves are uploaded too, and finally runs the blur once.
- While a book is held, the shelf is one flat blurred picture and only the book is drawn.
- Covers are drawn on first use and kept. Page textures live only as long as the book is off the shelf.
- Resizing: rebuild only when the canvas's own width or height has changed, and never while a book is moving. The canvas is `100svh` high, so a phone's address bar sliding away changes nothing. If a book is held, photograph the shelf again and put the book in its new pose.
- Coarse pointers get a 1024² lamp shadow in place of 2048² and a pixel ratio of at most 1.75.

## 12. Responsive behaviour

- **The case fits the window.** There are no 3D breakpoints: `build()` packs the rows for any width. If the inside of the case is under 80 units wide (`narrow`), the sign gets a shelf to itself, 18.5 units high.
- **Tall screens**, `(max-aspect-ratio: 85/100)`, the same limit as `tall` in JS:
  - The nav keeps only the wordmark and the basket. The hint is hidden, and the chips are one row that scrolls sideways over a dark fade, 44 px high.
  - A closed book sits in the upper half with the panel below it: title, author, blurb, price and three buttons on one line.
  - An open book shows one page at a time, filling the width. "Turn the page" first slides across to the right-hand page (.5 s), then turns the leaf. A forward turn lands on the left-hand page, a backward one on the right-hand page. Swiping does the same.
- **700px and below:** the notice board is one column, its posters tilt half as much, and "Blind date" moves to the front of the row of chips.
- **960px and below:** the back-room heading and the street stack into one column, and the nav's text links are hidden.
- **1080px and below:** the notice board has two columns, with the third poster centred below.
- **A phone on its side**, `(max-height: 520px) and (orientation: landscape)`: the view is 44 units high, about one and a half shelves. The hint and the blurb are hidden. The reading bar moves to the right, with "Close the book" in line.
- In windows up to 960px wide that are not tall, which includes most phones on their side, the panel stays on the right, beside the closed book. Put this rule last in the CSS: `@media (max-width: 960px) and (min-aspect-ratio: 851/1000) { .panel { left: auto; right: var(--gutter); } }`
- The page never scrolls sideways.

## 13. Accessibility and honesty

- The canvas is `aria-hidden`. A visually hidden `h1` ("Marginalia, a small bookshop in Bristol, mostly old books") and a hidden list of 28 buttons stand in for it. Focusing a button with the keyboard brings its book forward on the shelf; pressing it takes the book down.
- The reader is a labelled modal dialog. Focus moves to "Open it", to "Turn the page", and back to the book's own button at the end. Tab stays inside. The page behind cannot scroll.
- The printed text of the open pages goes into `#read` (`aria-live="polite"`). The margin notes are not in it.
- Chips use `aria-pressed`. The arrow buttons and the slips have full labels. The stamps, the drawings and the door knob are `aria-hidden`.
- `:focus-visible` is a 2px gold outline, 3px away.
- After a blind date is unwrapped, set that book's hidden button back to its title and author.
- `prefers-reduced-motion: reduce`: every tween lasts 1 ms, books jump to their places, the camera and the held book do not follow the pointer, wrapping happens all at once, the posters do not swing, and the sign and slip animations are cut to .01 s. Everything still works.
- Honesty: the footer disclaimer and both toasts ("This is a demo…") must stay. No data leaves the page and there is no checkout.

## 14. Acceptance checklist

1. At 1440×900 a dark wooden bookcase fills the window, with exactly two shelves in view. The gilt headline "A small bookshop in Bristol, mostly old books." is at the top left, on the back of the case, and the lamp lights it from above.
2. There are 28 books and three ornaments, in the order given in 7.5. Reloading gives exactly the same shelf.
3. Gold lettering and bands catch the light differently from the cloth. Leather spines have raised bands. No title or surname is cut off.
4. Hovering a book slides it forward and shows its title and author beside the pointer. "Ghosts" brings forward Frankenstein, Dracula, Dorian Gray, Wuthering Heights, The Hound and Turn of the Screw, and the rest step back and darken.
5. Clicking Anna Karenina slides it out, softens and darkens the shelf, and turns the book to show a red leather cover with a gold railway line under a shining lamp. The panel reads "1878, leather, 860 pages", the title, the author, the blurb and "£16".
6. "Open it" swings the cover back on marbled paper. The flyleaf says "To Vera, for the long winter. Papa" and has £16 in pencil in the corner.
7. The title page has the emblem in red. Page 1 has a red drop cap, justified lines with even gaps, and "unhappy in its own way" underlined with "Ours too." beside it.
8. Moby-Dick opens at "Nell’s copy", runs to page 6, and has notes from both Nell and Tom. The other books have three pages.
9. A turning page bends like paper, shows its own back, and can be dragged and let go halfway. The pile grows on the left and shrinks on the right.
10. Arrows turn pages, Escape closes the book and then puts it back, and focus ends on that book's button. Clicking away from the book does the same.
11. "Blind date" wraps the books in brown paper one after another. "Unwrap it" tears the paper down the middle, and the panel shows the real title.
12. The board has three pinned posters on green baize. Tearing a slip drops it and shows the toast. The last stamp on the card is the coming Tuesday, in red.
13. The door sign is right for the time in Bristol, whatever the visitor's time zone, and today's hours are bold.
14. On a 390px phone the sign has its own shelf, the case scrolls smoothly from the first swipe, one page of a book fills the width, and the page never scrolls sideways.
15. Left alone for a second, the page draws no frames.
16. With reduced motion on, everything happens at once and still works.
