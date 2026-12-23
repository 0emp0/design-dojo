# Harbour City Marathon: recreation prompt

A one-page site for a fictional city marathon in Cape Town. You put in a name and a goal time, then scroll to run the course: five live three.js scenes seen from a drone, with hundreds of animated runners, you among them in pink, under sunlight worked out for the minute you would be there. Below the finish line are the race sheet, your splits and an entry form that is your bib. Live page: https://emp0-landing.vercel.app/services/web-design/harbour-marathon

Paste everything below the line into the model.

---

Build a single-page website for the "Harbour City Marathon", a sample race. Every value below comes from the reference build. Use them exactly; do not round, restyle or add features. Where this brief quotes code, copy it.

## 1. Deliverable and tech constraints

- One static file, `index.html`: one inline `<style>`, an import map and one inline `<script type="module">`. No build step, no npm, no local asset files.
- `<html lang="en-GB">`. Head: charset, `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`, `<title>Harbour City Marathon · Cape Town · 17 October 2027</title>`, `<meta name="description" content="42.195 km from the V&A Waterfront to Llandudno and home over Kloof Nek. Put your name and goal time in and run the course before race day. A sample event by Emp0.">`, `<meta name="theme-color" content="#3a3632">`. No favicon.
- Preconnects to `https://fonts.googleapis.com` and `https://fonts.gstatic.com` (crossorigin), then the fonts (section 3).
- Import map: `{"imports":{"three":"https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js"}}`. three.js core only; no addons, no other library, no HDRI, model or texture file. Every runner, rock, tree, wall and road surface is generated in code.
- Licences: the source does not state them for the libraries and fonts; three.js is MIT, and Overpass and Caveat Brush are generally under the SIL Open Font License. The course data comes from OpenStreetMap (ODbL) and public elevation tiles, and must be credited as in 4.6.
- **One embedded picture**, `<img id="poster" alt="">`, a 1600×1000 WebP data URI. It is the first scene in landscape without any interface: "AROUND THE MOUNTAIN" painted on the road, runners with long shadows, crowds behind barriers top and bottom. It sits behind the canvas on landscape screens while the scenes are built, and replaces the canvas when there is no WebGL.
  - To regenerate it, open the finished page at 1600×1000 with `?bare`, take a screenshot of the first scene and save it as WebP.
  - Without it, leave the image out. The dark `--tar` background and the loading text cover the wait, and all text, the race sheet and the form still work.

## 2. Concept

The Harbour City Marathon goes from the V&A Waterfront out along the Atlantic to Llandudno and home over Kloof Nek: around the mountain. The page lets you run it before race day. There is no hero image or slogan; the first screen is the start itself, from a drone, with the race's three-word promise painted on the asphalt in letters metres tall and the field running across it. One runner wears pink and carries a tag with your name.

The signature interaction is scrolling as running. Five places follow each other: the start, the Atlantic coast road, the climb to Kloof Nek, the Foreshore between buildings, and the finish. You keep running at a steady pace while you read; scrolling moves you along the course. Something physical sweeps across the screen to change the scene each time: a "HALF WAY" gantry, a pine canopy, a flyover and a pink "KM 42" banner.

Everything is personal and consistent. The name and goal time set the race clock, the kilometre you pass at each minute, the sun's height and direction, the messages chalked on the road ("GO THANDI"), the finish gantry's timer, the splits, the start wave and the bib.

The tone is that of a race director who has run it: short, practical, kind. "Plenty of people walk some of this, and that's allowed."

## 3. Art direction

### CSS custom properties (exact)

```css
:root { --paper: #fbfaf5; --ink: #17181a; --ink-2: #55565a; --tar: #3a3632; --you: #ff3d7f; --you-ink: #c4115a; --on-you: #1b0610; --rule: #17181a; --gut: 26px; }
```

- Pink `--you` means "you" and nothing else: your runner, tag, inputs, table row and the entry buttons. Its text is `--on-you`.
- Road paint: white `vec3(0.74, 0.735, 0.70)`; the racing line `vec3(0.03, 0.30, 0.62)` (linear), `#1b7fc4` in the SVG charts.
- `--rule` is the 3px table rule. `--you-ink` is declared but unused.

### Fonts

- `https://fonts.googleapis.com/css2?family=Caveat+Brush&family=Overpass:wght@500;600;700;800;900&display=swap`
- Overpass, a road-sign face, does everything, including the words painted on the road. Caveat Brush is only for the chalk messages on the road.
- Overpass sits high in its line box, so labels and buttons have a few px more padding on top than below. Keep those uneven paddings.

### Base and key sizes

- `body`: margin 0, `600 17px/1.45 Overpass, Arial, sans-serif`, white, antialiased. `html` background `--tar`.
- `:focus-visible`: 3px solid `--you`, offset 3px.
- h2: weight 900, `clamp(46px, 7.2vw, 104px)`, line-height .92, letter-spacing -.025em, `text-wrap: balance`.
- Race clock: 900 52px, line-height .9, tabular. Captions 19px, max 44ch. Bib number: 900 `clamp(110px, 25vw, 270px)`, line-height .8, letter-spacing -.05em.
- Shapes are printed-matter plain: 3px corners (8px on the bib), solid colours, shadow `0 5px 16px rgba(10,8,6,.3)` on anything floating over the road.

## 4. Page structure (in DOM order)

### 4.1 Fixed layers

- `div#load` "Harbour City Marathon": fixed, centred, 900 22px; fades out over .5s when `body.in`.
- `img#poster`: fixed, cover; shown only on landscape screens or with `body.nogl`.
- `canvas#gl` (`aria-hidden`): fixed, 100% × `100vh` then `100lvh`; opacity 0 → 1 over .9s when `body.in`.
- `header` (z 6): fixed, flex, space-between, padding `22px var(--gut)`; only its children take pointer events.
  - `a.bibmark` (`#top`): a `--paper` plate, padding `11px 16px 8px`, 900 17px: "Harbour City Marathon", with `small` (12px, `--ink-2`) "Cape Town, 17 October 2027".
  - `nav` (`aria-label="Main"`): a `--paper` strip, weight 800, links padded `16px 16px 12px`, underlined on hover: "Course" (`a.c`, `#course`), "Race weekend" (`#weekend`, with "Race " in an `<i>` so phones can drop it), "Enter" (`a.go`, `#enter`, pink, 22px side padding). `a::first-letter` is uppercased.
  - `header.paper`, toggled when the top of `#weekend` is less than 60px from the top of the screen: `--paper` background, 12px padding, a hairline border, no plate shadows.
- `h1.sr` (visually hidden): "Around the mountain: Harbour City Marathon, Cape Town".
- `div.tag#tag` (`aria-hidden`, z 3): your name tag. Pink, padding `9px 13px 6px`, 700 15px, with `b` (900 19px, the name) above `span#tag-l`, and a 2×20px pink pole below the centre. JS moves it.
- `canvas.seam` strips (z 2), added by JS (5.8).
- `div.foot#foot` (z 4): fixed to the bottom, flex, space-between, align end, gap 40px, padding `100px var(--gut) 24px`, `linear-gradient(rgba(24,20,18,0), rgba(24,20,18,.84) 60%)`, no pointer events; `.off` fades it out (.3s).
  - `.cap#cap`: a one-cell grid stacking all captions; `.on` fades one in (opacity and 8px rise, .3s).
  - `.when` (right): `svg.mini#mini` 250×40, the elevation line in white with a pink r 5 dot at your position; `span.clock#clock`; `span#where`.

**Captions** (`data-c` scene, shown while the scene's own progress is between `a` and `b`):

| scene | a–b | text |
|---|---|---|
| 0 | 0–.55 | 42.195 km from the Waterfront, out along the Atlantic to Llandudno, and home over Kloof Nek. |
| 0 | .55– | The Atlantic side comes first, and it's fast. Don't spend it all here. |
| 1 | 0–.5 | Llandudno is behind you and Camps Bay is next. |
| 1 | .5– | Stay on the blue line, it's the shortest way round. There's water at 24 km, before the climb. |
| 2 | 0–.52 | Up between Lion's Head and Table Mountain. Plenty of people walk some of this, and that's allowed. |
| 2 | .52– | The top is at 239 m. After that, the city is below you and so is the finish. |
| 3 | 0–.5 | Down through the city bowl, out to Woodstock, and back along the Foreshore. |
| 3 | .5– | Less than three kilometres to go, and everyone on this street knows it. |
| 4 | 0– | `#endcap`, written by JS (6.2) |

The first caption also holds the controls, `div.as` (flex, 19px, weight 800): label "Run it as", `input#h-name` (maxlength 14, value "Thandi", 8.6em), label "in", `select#h-goal.goal` (`aria-label="Goal time"`). Both fields are pink, 44px high, 900 19px, radius 3px.

### 4.2 The scroll track

`div#track` holds two empty absolute anchors, `#top` (0) and `#course`. JS makes it 18.2 viewport heights tall. The road is a fixed background; scrolling the track drives it. `main` (relative, z 5, `--tar`) then slides over it.

### 4.3 Race sheet `section.sheet#weekend`

`--paper`, `--ink`, padding `124px var(--gut) 90px`, content max 1240px. h2 "Race sheet". Lede (max 50ch, 19px): "Collect your number on Friday or Saturday. Be in your start pen by **06:55** on Sunday." (`b#pen`).

- `.grid`: `minmax(0, 1.12fr) minmax(0, 1fr)`, gap 60px, margin-top 54px.
- **Left**, a table captioned "The weekend" with day headings (3px rule below), bold times and hairline rows:
  - Friday 15 October: 10:00 Expo and number collection, Cape Town Stadium; 18:00 Course talk with the race director; 20:00 Expo closes
  - Saturday 16 October: 07:00 Harbour 10K, Waterfront and Sea Point; 09:30 Kids' 2.5 km; 10:00 Number collection until 17:00; 15:00 Shakeout run with the pacers
  - Sunday 17 October: 06:00 Start pens open; 07:00 Wave A, under 3:30; 07:10 Wave B, 3:30 to 4:15; 07:20 Wave C, 4:15 to 5:00; 07:30 Wave D, 5:00 and over; 13:30 Course closes
  - The wave rows have `data-w="0"`–`"3"`; yours gets `.you`: pink, bleeding 10px past both ends with box shadows.
- **Right**, `svg.map#map` (`role="img"`, `aria-label="Map of the course: from the Waterfront around Sea Point and down the coast to Llandudno, back over Kloof Nek, out to Woodstock and back to the Waterfront"`).
- `.wide`: h3 "694 m of climbing", note "Blue marks are water. The highest point is 239 m, at 27.9 km.", then `svg.prof#prof` (`viewBox="0 0 1240 250"`, `aria-label="Elevation profile. The big climb runs from 24 to 27.9 km."`). These figures are fixed copy; do not compute them.
- `.wide`: `table#splits`, columns "Distance", "Where", "Your time", "On the clock"; filled by JS.

### 4.4 Entry `section.enter#enter`

On `--tar`. h2 "Take a number". Lede: "This is your bib. Fill it in and pin it on. Entries close when the field is full, or on 31 August."

- `form.bib#bib` (`novalidate`): the form *is* a race bib. `--paper`, max 900px, radius 8px, shadow `0 24px 60px rgba(0,0,0,.4)`.
- Four `i.hole` pin holes: 17px `--tar` circles, 20px from the sides, 24px from the top and 20px from the bottom. Each `::after` is a safety pin (47×7px, 2.5px `#c8ccd0` outline, rotated 18°) at `scaleX(0)`.
- `.top`: a band in the wave colour `var(--wave)`, padding `20px 56px 15px`, 900 24px: "Harbour City Marathon" and `span#b-wave`.
- `div.num#b-num` (`aria-live="polite"`).
- `input.bname#b-name` (`name="first"`, maxlength 14, `autocomplete="given-name"`, `aria-label="Your first name"`, placeholder "Your name"): centred, uppercase, 900 `clamp(32px, 6vw, 58px)`, only a 3px bottom border.
- `div#b-in`: `.fields`, a grid `1.3fr .8fr 1.4fr`, gap 22px, with "Distance" (`select#b-dist`: M "Marathon, R 895"; T "Harbour 10K, R 280"; K "Kids' 2.5 km, R 90"), "Goal time" (`label#b-goalw`, `select#b-goal.goal`) and "Email" (`input#b-mail`). Then `p.err#b-err` (`role="alert"`, `#a30f3f`) and `button.submit` "Pin it on" (pink, 62px, 900 22px, hover `#ff5e95`).
- `div.done#b-done` (hidden, `tabindex="-1"`): `p#b-msg`, "This is a sample site, so nothing was sent and no number was held.", and a link `#b-see` "See yourself on the road" (`#top`).

### 4.5 Map and profile drawing

- Both goal selects offer 2:30 to 6:00 in 5-minute steps.
- **Map**: scale the route so its height is 640 units, offset by (90, 30), `viewBox="-60 0 {round(width + 330)} 700"`. One path, 5px `--ink`, round joins. `pt(km)` picks the route point at `round(km / 42.195 * (n - 1))`. Labels (km, text, dx, dy, anchor): 5 "Sea Point" -14, 5, end; 24 "Camps Bay" -14, 5, end; 17.2 "Llandudno" 16, 6, start; 27.9 "Kloof Nek" 16, 14, start; 35.2 "Woodstock" 0, 32, middle; 0 "Start and finish" 14, -14, start. Dots r 6 (paper fill, ink outline); the start is r 9 and pink. Text 800 21px.
- **Profile**: x = km / 42.195 × 1240, y = 215 − h / 250 × 195. Area `#dedacd`, line 2.5px. Water dots (`#1b7fc4`, r 5, 11 units above the line) at 3, 6, 9, 13, 16, 20, 24, 27, 31, 35 and 39 km. Axis at y 242: "Start", "10 km", "20 km", "30 km", "40 km".
- **Mini**: x = i / 421.95 × 250, y = 38 − h / 240 × 34.

### 4.6 Footer

15px, weight 500, `#d8d2c8`, hairline above:
- "Harbour City Marathon is a sample event made up by Emp0 to show what a race website can do. It isn't a real race. The course is illustrative, not a sanctioned or measured route, and the club, prices and dates are invented."
- "Course drawn on OpenStreetMap roads, © OpenStreetMap contributors (ODbL). Elevation: AWS Terrain Tiles (Mapzen), from SRTM (NASA), GMTED2010 (USGS) and ETOPO1 / GEBCO bathymetry. The sunlight on the course is worked out for Cape Town on race morning."

### 4.7 Course data (thinned)

The reference inlines a height every 100 m (422 values, `COURSE.prof`) and 265 route points (`COURSE.route`, metres east and south of a local origin, one every 160 m or so). **This table is thinned**: heights every 300 m (142 values; the last one is km 42.1, only 100 m after the one before it) and every second route point (133). It keeps the summit at 27.9 km and is within about 1 m on average (10 m at worst) of the full profile.

```json
{"prof300":[12.8,9.3,10.3,8.6,9.8,9.4,5.7,8.9,5.2,4.9,2.4,3,2.3,8.6,8.2,11.4,8.6,7.1,9.4,10.5,20.5,35.1,51.4,52.3,54.2,74.9,85.1,96.8,79.5,63.7,60.8,49.8,30.6,21.9,17.9,6.5,11.1,27.8,46.2,44.6,27.7,16.7,16.4,13.3,11.8,15.3,13.2,13.8,18.8,17.9,18,15.2,22.7,32.7,35.6,47.6,57.8,75.1,70.4,56.3,40.8,36.2,28.6,22.7,14.2,19.5,18.5,19,13.2,13.5,14.8,10.5,14.3,16.2,16.3,32.6,47.5,41.7,23.9,17.5,25.6,43.4,57.9,74.1,91,106.8,115.7,134.4,145.4,162.5,179,196.1,219.8,239.9,219.8,186.4,147.2,111.4,113.2,136.5,158.3,144.4,104.5,84.6,64.5,47.4,41.6,37.6,32,29,28.7,30.8,21.7,8.5,9.6,10.7,11.1,13.2,15.1,12.4,16.5,17.8,12.9,18.3,13.9,13.4,13.5,14.3,10.9,10.9,4.3,11.2,10.5,7.6,10.5,9.1,6.5,3.6,5.3,3.5,7.1,8.9],
"route":[[2480,-6294],[2378,-6497],[2142,-6609],[1906,-6821],[1626,-6892],[1595,-6632],[1582,-6642],[1500,-6878],[1190,-6806],[924,-6782],[662,-6728],[632,-6410],[625,-6134],[345,-5988],[92,-5803],[-157,-5606],[-316,-5330],[-446,-5054],[-558,-4778],[-492,-4542],[-652,-4266],[-826,-4086],[-1046,-3869],[-1254,-3686],[-1326,-3488],[-1167,-3232],[-1106,-2964],[-1098,-2662],[-1147,-2393],[-1330,-2154],[-1324,-1887],[-1132,-1682],[-1118,-1383],[-1242,-1103],[-1320,-846],[-1273,-572],[-1168,-282],[-1386,-76],[-1576,100],[-1641,378],[-1700,671],[-1844,912],[-1786,1206],[-1936,1464],[-2154,1697],[-2360,1941],[-2550,2172],[-2796,2313],[-3038,2480],[-3280,2656],[-3470,2902],[-3776,2982],[-4004,3172],[-4258,3361],[-4242,3610],[-4213,3310],[-3944,3139],[-3708,2981],[-3418,2860],[-3218,2631],[-3004,2422],[-2731,2330],[-2508,2120],[-2311,1894],[-2115,1641],[-1878,1430],[-1782,1138],[-1860,846],[-1655,620],[-1606,320],[-1554,36],[-1358,-138],[-1181,-344],[-1253,-634],[-1274,-840],[-1231,-746],[-1197,-456],[-1172,-141],[-1173,170],[-1010,-21],[-846,-287],[-580,-452],[-474,-751],[-353,-1038],[-176,-1299],[14,-1551],[126,-1842],[236,-2135],[482,-2323],[645,-2538],[793,-2666],[1106,-2731],[1252,-2610],[1264,-2400],[1160,-2301],[1150,-2509],[1276,-2782],[1478,-3012],[1630,-3290],[1843,-3444],[1914,-3643],[2111,-3858],[2344,-3935],[2590,-3992],[2798,-4232],[2952,-4146],[3190,-3939],[3466,-3843],[3770,-3834],[4088,-3804],[4408,-3786],[4725,-3752],[5036,-3675],[5346,-3596],[5590,-3647],[5585,-3638],[5336,-3598],[5026,-3677],[4715,-3754],[4398,-3786],[4078,-3806],[3760,-3835],[3618,-3990],[3540,-4264],[3392,-4480],[3346,-4724],[3466,-4960],[3256,-5072],[3037,-5158],[2896,-5429],[2764,-5706],[2673,-5995],[2604,-6206]]}
```

Expand it to the 422 values the code expects, then go on as if it were the original:

```js
const T = COURSE.prof300;
COURSE.prof = Array.from({ length: 422 }, (_, i) => { if (i >= 420) return T[140] + (T[141] - T[140]) * (i - 420); const a = Math.floor(i / 3), f = i / 3 - a; return T[a] * (1 - f) + T[a + 1] * f; });
```

How the original was made, if you want your own: route on OpenStreetMap roads with OSRM foot routing, resample every 20 m, scale to 42.195 km, read heights from AWS Terrain Tiles (zoom 13), average over 11 samples (about 200 m), keep at least 2 m.

## 5. 3D spec

Units are metres. In every scene the road runs along x, runners run towards +x, and +z is their right.

### 5.1 One race clock

Everything on the page reads from this. Effort is even: slower uphill, quicker down.

```js
const D = 42.195, P = COURSE.prof, cost = (g) => g >= 0 ? 1 + 3.3 * g + 9 * g * g : Math.max(.86, 1 + 1.9 * g + 7 * g * g), ACC = [0]; // even effort: slower up, quicker down
for (let i = 1; i < P.length; i++) { const a = Math.max(0, i - 2), b = Math.min(P.length - 1, i + 1), g = cl((P[b] - P[a]) / ((b - a) * 100), -.15, .15); ACC[i] = ACC[i - 1] + cost(g); }
const eff = (km) => { const f = cl(km * 10, 0, 421.95), i = Math.floor(f), t = f - i; return i >= ACC.length - 1 ? ACC.at(-1) + (f - ACC.length + 1) : mix(ACC[i], ACC[i + 1], t); }, WAVE = [['A', 210], ['B', 255], ['C', 300], ['D', 1e9]], WC = ['#ff8a5c', '#ffd84a', '#8fd6e8', '#c5b4f5'];
const G = { name: 'Thandi', goal: 225, dist: 'M', num: '' }, wave = () => WAVE.findIndex((w) => G.goal < w[1]), secAt = (km) => G.goal * 60 * eff(km) / eff(D), clockAt = (km) => 7 * 3600 + wave() * 600 + secAt(km), two = (n) => String(n).padStart(2, '0'), hm = (s) => two(Math.floor(s / 3600)) + ':' + two(Math.floor(s / 60) % 60), hms = (s) => { s = Math.round(s); return Math.floor(s / 3600) + ':' + two(Math.floor(s / 60) % 60) + ':' + two(s % 60); }, gt = (m) => Math.floor(m / 60) + ':' + two(m % 60);
function sun(sec) { const h = sec / 3600 - 2, g = 2 * Math.PI / 365 * (289 + (h - 12) / 24), R = Math.PI / 180, c = Math.cos, s = Math.sin, eq = 229.18 * (.000075 + .001868 * c(g) - .032077 * s(g) - .014615 * c(2 * g) - .040849 * s(2 * g)), d = .006918 - .399912 * c(g) + .070257 * s(g) - .006758 * c(2 * g) + .000907 * s(2 * g) - .002697 * c(3 * g) + .00148 * s(3 * g), ha = ((h * 60 + eq + 4 * 18.42) / 4 - 180) * R, la = -33.906 * R; return [Math.asin(s(la) * s(d) + c(la) * c(d) * c(ha)) / R, (Math.atan2(-s(ha) * c(d), c(la) * s(d) - s(la) * c(d) * c(ha)) / R + 360) % 360]; }
```

- `sun(sec)` returns the real [elevation, azimuth] in degrees over Cape Town on 17 October at that clock time (UTC+2). For a 3:45 runner it runs from 13° up at 07:11, almost due east, to 57° in the north-east at 10:55.
- With goal 225 (3:45) you are in wave B, and the splits at 5, 10, 17.2, 21.1, 27.9, 35, 40 km come out as 0:25:56, 0:52:53, 1:31:46, 1:51:28, 2:31:25, 3:07:32, 3:33:36 (the thinned profile gives the same to within about 15 seconds).

### 5.2 The scenes and the scroll

```js
const CH = [
  { set: 'start', len: 3.1, k: [.3, 1.1], m: 0, where: () => `Wave ${WAVE[wave()][0]} is away`, seam: 'gantry' },
  { set: 'coast', len: 4, k: [21.1, 23.9], m: 60, where: (km) => `Victoria Road, ${km.toFixed(1)} km`, marks: () => [22, 23, 24].map((n) => ({ km: n, t: ['KM', '' + n] })), seam: 'pines' },
  { set: 'nek', len: 4.2, k: [26, 28], m: 112, where: (km) => `Kloof Nek, ${km.toFixed(1)} km`, marks: () => [{ km: 26, t: ['KM', '26'] }, { km: 26.5, t: ['GO', upper()], hand: 1 }, { km: 27, t: ['KM', '27'] }, { km: 27.45, t: ['NEARLY', 'THERE!'], hand: 1 }, { km: 27.9, t: ['239 M', 'TOP'] }], seam: 'flyover' },
  { set: 'city', len: 3.5, k: [38.7, 40.2], m: 84, where: (km) => `The Foreshore, ${km.toFixed(1)} km`, marks: () => [{ km: 39, t: ['KM', '39'] }, { km: 39.5, t: [upper(), 'RUN!'], hand: 1 }, { km: 40, t: ['KM', '40'] }], seam: 'banner' },
  { set: 'finish', len: 3.4, k: [41.9, D], m: 0, where: () => 'The finish' } ];
const prog = (c, un) => c.a ? cl((un - (c.a - HS)) / (c.len + HS * 2)) : cl(un / (c.len + HS));
let acc = 0; for (const c of CH) { c.a = acc; acc += c.len; c.b = acc; } const TOTAL = acc, HS = .42; // a seam takes .84 of a screen
```

- `len` is in viewport heights, `k` the kilometres the scene covers, `m` how many metres of road pass per kilometre scrolled, `where` the line under the clock.
- Scenes therefore start at 0, 3.1, 7.1, 11.3 and 14.8; the total is 18.2. A seam spans .42 of a screen on each side of a boundary, and a scene's own progress `p` includes its seams.

### 5.3 Renderer, camera and light

- `WebGLRenderer({ canvas, antialias: true, powerPreference: 'high-performance' })`, `shadowMap.enabled`, `PCFShadowMap`, `ACESFilmicToneMapping`, default exposure. The pixel ratio starts at `min(devicePixelRatio, 2)`, or at most 1.5 on touch devices, and then follows the governor in section 9.
- `portrait` = the window is taller than wide. Each scene is built for one orientation and has one view: target `t`, `yaw`, `pitch`, and the width × height in metres that must be visible.

```js
function frame(cam, view, aspect, X = 0) { // the lowest height that shows view.w × view.h metres
  const fov = 22, vh = Math.max(view.h, view.w / aspect * 1), d = vh / 2 / Math.tan(fov * Math.PI / 360), y = view.yaw * Math.PI / 180, p = view.pitch * Math.PI / 180;
  cam.fov = fov; cam.aspect = aspect; cam.near = 5; cam.far = 400; cam.position.set(X + view.t[0] + Math.sin(y) * Math.cos(p) * d, Math.sin(p) * d, view.t[2] + Math.cos(y) * Math.cos(p) * d); cam.lookAt(X + view.t[0], view.t[1], view.t[2]); cam.updateProjectionMatrix();
}
```

| scene | bearing | landscape view | portrait view |
|---|---|---|---|
| start | 310 | t (-1.2, 0, 1.7), yaw 0, pitch 60, 37×20 | t (.2, 0, 0), yaw -90, pitch 66, 18.8×40 |
| coast | 15 | t (0, 0, -4.1), yaw 0, pitch 58, 31×18 | t (2.5, 0, -4.4), yaw -90, pitch 64, 19.6×34 |
| nek | 32 | t (.5, 0, -.8), yaw -27, pitch 50, 28×17 | t (3, 0, .2), yaw -76, pitch 58, 17×34 |
| city | 3 | t (0, 0, -.6), yaw 0, pitch 71, 47×28 | t (4, 0, 0), yaw -90, pitch 70, 25×50 |
| finish | 337 | t (-.6, .8, -.6), yaw -38, pitch 40, 25×14.5 | t (.4, .5, 0), yaw -90, pitch 50, 13.5×25 |

- So in landscape you run left to right, and in portrait up the screen.
- Light: a `HemisphereLight(0xa9c4e6, 0x8a7a6a, 1.5)` and one shadow-casting `DirectionalLight`. Shadow camera ±`sr` by ±`.82 sr` (sr 28; nek 31; city 36), near 5, far 170, radius 2.2, bias -.0004, normalBias .012. `bearing` is the compass direction the runners face, so the shadows fall the true way.
- `follow(x, el, az)` runs every frame. Low sun is warm and strong; high sun is paler:

```js
const e = Math.max(9, el) * DEG, r = (az - o.bearing) * DEG, lx = Math.round(x / 4) * 4; L.position.set(lx + Math.cos(r) * Math.cos(e) * 80, Math.sin(e) * 80, Math.sin(r) * Math.cos(e) * 80); L.target.position.set(lx, 0, 0);
      const d = Math.min(1, Math.max(0, (el - 10) / 32)); L.color.copy(warm).lerp(noon, d); L.intensity = 7.4 - 2.1 * d; hemi.intensity = 1.62 - .12 * d;
// warm = 0xffcf9c, noon = 0xfff3e0, o.bearing from the table
```

### 5.4 Endless road

The coast, nek and city scenes move (`moves: true`): your x grows for ever.

- Ground surfaces and kerbs follow your x, and a uniform `uOff` = x keeps their patterns fixed to the world.
- All instanced scenery belongs to one tile of length T (coast 48, nek 72, city 72). Draw it twice, sharing geometry, material and matrices: at `k*T` with `k = round(x / T)`, and at the neighbour on the side you are nearer to.
- Runners wrap in the vertex shader: `mod(x - uCam + span/2, span) - span/2 + uCam`.
- Marks ("KM 24", "GO THANDI") are one texture on the road surface that jumps to the mark nearest your kilometre: rect x = `x + (mark.km - km) * m - length/2 - 5`.

`WHITE`, `BLUE`, `PACE` and `DEG`:

```js
const PACE = 3.05, DEG = Math.PI / 180;
const WHITE = 'vec3(0.74, 0.735, 0.70)', BLUE = 'vec3(0.03, 0.30, 0.62)';
```

### 5.5 The field: instanced runners

One body, about 1.8 m tall, is built from rings and part-ellipsoids. Every vertex has a `part` (which bone) and a `slot` (which colour). `tube(rings, part)` lofts rings `[y, rx, rz, cx, slot]` with 10 segments, or 8 on touch devices (joining neighbouring rings only when their slot matches); `ball(cx, cy, cz, rx, ry, rz, part, slot, y0, y1, rows)` is an ellipsoid between two relative heights (7 rows by default, at most 5 when limbs have 8 segments). Compute normals from the ring slopes.

```js
// slots: 0 skin, 1 shirt, 2 shorts, 3 hair, 4 shoes, 5 sleeve, 6 socks, 7 cap, 8 ponytail
const P = { torso: 0, head: 1, uaL: 2, uaR: 3, faL: 4, faR: 5, thL: 6, thR: 7, shL: 8, shR: 9, ftL: 10, ftR: 11 };
tube([[-.13, .001, .001, 0, 2], [-.12, .10, .14, 0, 2], [-.02, .125, .172, -.01, 2], [.07, .115, .155, 0, 2], [.07, .118, .158, 0, 1], [.16, .108, .142, .01, 1], [.29, .125, .165, .012, 1], [.40, .122, .19, .005, 1], [.47, .098, .192, -.005, 1], [.515, .07, .13, -.01, 1], [.53, .058, .075, -.005, 1], [.53, .056, .06, -.005, 0], [.62, .05, .05, .012, 0]], P.torso);
ball(.025, .735, 0, .098, .125, .078, P.head, 0);
ball(.008, .752, 0, .105, .125, .086, P.head, 3, .12, 1, 5); ball(-.03, .735, 0, .078, .105, .082, P.head, 3, -.6, .9, 5);
ball(.012, .757, 0, .111, .124, .092, P.head, 7, .3, 1, 5); ball(.115, .79, 0, .085, .012, .07, P.head, 7, -1, 1, 4);
ball(-.13, .73, 0, .05, .055, .038, P.head, 8, -1, 1, 5); ball(-.17, .655, 0, .032, .10, .03, P.head, 8, -1, 1, 5);
for (const [ua, fa, th, sh, ft] of [[P.uaL, P.faL, P.thL, P.shL, P.ftL], [P.uaR, P.faR, P.thR, P.shR, P.ftR]]) {
  tube([[.055, .001, .001, 0, 1], [.045, .03, .03, 0, 1], [.01, .056, .054, 0, 1], [-.04, .056, .052, 0, 1], [-.04, .054, .05, 0, 5], [-.15, .054, .05, 0, 5], [-.15, .044, .041, 0, 0], [-.24, .037, .036, 0, 0], [-.30, .034, .034, 0, 0]], ua);
  tube([[.02, .03, .03, 0, 0], [-.05, .04, .037, 0, 0], [-.15, .033, .03, 0, 0], [-.235, .022, .025, 0, 0]], fa); ball(.008, -.275, 0, .036, .052, .026, fa, 0, -1, 1, 5);
  tube([[.07, .06, .06, 0, 2], [.02, .096, .092, 0, 2], [-.12, .098, .09, 0, 2], [-.21, .094, .086, 0, 2], [-.21, .074, .066, 0, 0], [-.32, .062, .056, 0, 0], [-.44, .05, .047, .004, 0]], th);
  tube([[.03, .045, .043, .005, 0], [-.03, .05, .046, 0, 0], [-.13, .058, .05, -.012, 0], [-.25, .043, .037, -.005, 0], [-.32, .034, .03, 0, 0], [-.32, .036, .032, 0, 6], [-.42, .036, .034, 0, 6]], sh);
  ball(.06, -.035, 0, .145, .045, .05, ft, 4, -1, 1, 5);
}
```

The run cycle is entirely in the vertex shader, which is what makes hundreds of runners cheap. Kinds: 0 run, 1 stand, 2 cheer, 3 clap, 4 walk, 5 run with arms up.

```glsl
attribute float part, slot; attribute vec4 iPos, iA, iB; attribute vec3 cShirt, cShort, cSkin, cHair, cShoe;
uniform float uTime, uSpan, uCam, uShift; varying vec3 vCol, vLoc; varying vec4 vI; varying float vPart, vSlot;
vec3 rz(vec3 v, float a) { float c = cos(a), s = sin(a); return vec3(v.x * c - v.y * s, v.x * s + v.y * c, v.z); }
vec3 ry(vec3 v, float a) { float c = cos(a), s = sin(a); return vec3(v.x * c + v.z * s, v.y, -v.x * s + v.z * c); }
vec3 rx(vec3 v, float a) { float c = cos(a), s = sin(a); return vec3(v.x, v.y * c - v.z * s, v.y * s + v.z * c); }
float flexOf(float ph) { float f = max(0.0, cos(ph + 0.5)); return 0.22 + 1.45 * f * f; }
// iA: phase, stride, build, kind (0 run, 1 stand, 2 cheer, 3 clap)   iB: hat, sleeve, pattern, speed
void pose(inout vec3 p, inout vec3 n) {
  float kind = iA.w, run = kind < 0.5 || kind > 3.5 ? 1.0 : 0.0, wk = kind > 3.5 && kind < 4.5 ? 1.0 : 0.0, ph = iA.x + uTime * mix(8.8, 5.7, wk) * run, st = iA.y * run * mix(1.0, 0.62, wk);
  float sL = sin(ph), sR = -sL;
  float tL = 0.16 * run + 0.62 * st * sL, tR = 0.16 * run + 0.62 * st * sR;
  float kL = tL - mix(0.03, flexOf(ph) * mix(1.0, 0.42, wk), run), kR = tR - mix(0.03, flexOf(ph + 3.14159) * mix(1.0, 0.42, wk), run);
  float hip = max(0.44 * cos(tL) + 0.42 * cos(kL), 0.44 * cos(tR) + 0.42 * cos(kR)) + 0.075 + run * (1.0 - wk) * 0.045 * abs(cos(ph));
  float side = (part < 1.5) ? 0.0 : (mod(part, 2.0) < 0.5 ? -1.0 : 1.0);
  float lean = -0.11 * run, tw = 0.16 * st * sL; bool up = part < 5.5;
  if (up) {
    p.xz *= part < 0.5 ? iA.z : 1.0;
    if (part > 1.5) {
      float s = side < 0.0 ? sR : sL; // the arm goes with the other leg
      float a = -0.18 * run + 0.62 * st * s, e = mix(1.62, 0.55, wk) * run, out_ = 0.16, inw = 0.42 * run;
      if ((kind > 1.5 && kind < 2.5) || kind > 4.5) { float w = sin(uTime * 5.0 + iA.x * 9.0 + side); a = 2.75 + 0.18 * w; e = 0.25; out_ = 0.32; }
      if (kind > 2.5 && kind < 3.5) { a = 0.75; e = 1.15; inw = 0.55 + 0.2 * sin(uTime * 14.0 + iA.x * 7.0); }
      if (part > 3.5) { p = rz(p, e); n = rz(n, e); p = ry(p, side * inw); n = ry(n, side * inw); p.y -= 0.29; }
      p = rx(p, -side * out_); n = rx(n, -side * out_); p = rz(p, a); n = rz(n, a); p += vec3(-0.005, 0.445, side * 0.198 * iA.z);
    }
    if (part > 0.5 && part < 1.5 && slot > 7.5) p.z += 0.05 * sin(ph) * run * smoothstep(0.75, 0.6, p.y);
    float yaw = part > 0.5 && part < 1.5 ? (fract(iA.x * 3.7) - 0.5) * (run > 0.5 ? 0.3 : 0.9) : -tw; p = ry(p, yaw); n = ry(n, yaw);
    p = rz(p, lean); n = rz(n, lean);
  } else {
    float t = side < 0.0 ? tL : tR, k = side < 0.0 ? kL : kR;
    if (part > 9.5) { float fa = run > 0.5 ? clamp(k * 0.75, -1.2, 0.25) : 0.0; p = rz(p, fa); n = rz(n, fa); p = p + vec3(sin(k) * 0.42, -cos(k) * 0.42, 0.0) + vec3(sin(t) * 0.44, -cos(t) * 0.44, 0.0); }
    else if (part > 7.5) { p = rz(p, k); n = rz(n, k); p += vec3(sin(t) * 0.44, -cos(t) * 0.44, 0.0); }
    else { p = rz(p, t); n = rz(n, t); p.xz *= mix(1.0, iA.z, 0.6); }
    p.z += side * 0.088 * iA.z;
  }
  p.y += hip; p *= iPos.w; p = ry(p, iPos.z); n = ry(n, iPos.z);
  float x = iPos.x; if (run > 0.5) { x += uTime * iB.w + uShift + 0.3 * sin(uTime * 0.23 + iA.x * 5.0); x = mod(x - uCam + uSpan * 0.5, uSpan) - uSpan * 0.5 + uCam; }
  p.x += x; p.z += iPos.y;
}
bool hidden() { return (slot > 6.5 && slot < 7.5 && iB.x != 1.0) || (slot > 7.5 && iB.x != 2.0) || (slot > 2.5 && slot < 3.5 && iB.x == 3.0); }
```

- Put that into a double-sided `MeshStandardMaterial` (roughness .82) and into a `MeshDepthMaterial` (`RGBADepthPacking`) used as `customDepthMaterial`, so the shadows run too. Replace `#include <beginnormal_vertex>` and `<begin_vertex>`; hidden parts go to y -50.
- `vCol` picks the slot's colour. Slot 5 (sleeve) mixes skin and shirt by `iB.y`; socks are skin or `vec3(.8)`; a cap is the shoe colour or `vec3(.85)`; a ponytail uses the hair colour. In the fragment, shirts get patterns and runners get a race number:

```glsl
vec3 c = vCol;
if (vPart < 0.5 && vSlot > 0.5 && vSlot < 1.5) {
  vec3 alt = mix(vec3(0.86), vCol * 0.25, step(0.5, fract(vI.z * 7.3)));
  if (vI.z > 0.82) c = mix(c, alt, step(0.5, fract(vLoc.y * 9.0)));
  else if (vI.z > 0.66) c = mix(c, alt, step(0.115, abs(vLoc.z)));
  else if (vI.z > 0.5) c = mix(c, alt, step(0.3, vLoc.y));
  if (vI.w > 0.0 && abs(vLoc.z) < 0.095 && vLoc.y > 0.17 && vLoc.y < 0.345) { c = vec3(0.86); if (abs(vLoc.z) < 0.066 && abs(vLoc.y - 0.25) < 0.032 && fract((vLoc.z + 0.066) * 30.0) > 0.28) c = vec3(0.05); if (vLoc.y > 0.315) c = vec3(0.75, 0.05, 0.22); }
}
if (vPart > 5.5 && vSlot > 1.5 && vSlot < 2.5 && vI.z > 0.6 && abs(vLoc.x) < 0.02) c = vec3(0.8);
diffuseColor.rgb = c;`);
// vLoc = rest position, vI = iB with w = 1 for runners
```

- People and colours. All randomness is one Park–Miller generator, `rnd`, reseeded per scene:

```js
const SHIRTS = ['#f4f3ee', '#f4f3ee', '#e8453c', '#ff7a59', '#ffd23f', '#1c9c8c', '#7fd1c7', '#2d5bd1', '#8fc4f0', '#17181c', '#17181c', '#2b2d33', '#d7ff4a', '#ff5fa2', '#7a4bc2', '#39a845', '#9aa0a6', '#b3202c', '#f7b2c4', '#133a5e'];
const SHORTS = ['#15161a', '#15161a', '#15161a', '#1d2433', '#26282e', '#3c4046', '#2a3d66', '#5b1a2e', '#e9e8e4', '#1a4d48'];
const SKIN = ['#f0c6a4', '#e3ac84', '#d1956b', '#b87a50', '#9a6040', '#7c4a30', '#5c3524', '#482a1e', '#3a2219'];
const HAIR = ['#14110f', '#14110f', '#1d1613', '#2c1d14', '#4a2f1c', '#7a5230', '#b98d52', '#8d8a86', '#0e0d0d'];
const SHOES = ['#f5f5f0', '#ff5a7a', '#d7ff4a', '#ff8a3d', '#58d3ff', '#1a1a1d', '#ffffff', '#ffe04a'];
function person(o = {}) {
  return { x: 0, z: 0, yaw: (rnd() - .5) * .12, size: .93 + rnd() * .15, phase: rnd() * 6.283, stride: .72 + rnd() * .34, build: .9 + rnd() * .28, kind: 0, hat: rnd() < .27 ? 1 : rnd() < .42 ? 2 : rnd() < .1 ? 3 : 0, sleeve: rnd() < .52 ? 1 : 0, pattern: rnd(), speed: 3.1, shirt: pick(SHIRTS), short: pick(SHORTS), skin: pick(SKIN), hair: pick(HAIR), shoe: pick(SHOES), ...o };
}
```

- Instance attributes: `iPos` (x, z, yaw, size), `iA` (phase, stride, build, kind), `iB` (hat, sleeve, pattern, speed; speed 0 for spectators) and the five colours.
- **Lanes.** Runners keep to lanes with one speed each, so nobody runs through anybody. Nobody else wears pink. The list is shuffled, so drawing fewer instances thins the field evenly:

```js
function lanes(zs, span, gap, fill, mine, extra = () => ({})) {
  const out = []; zs.forEach((z, li) => { const same = mine && Math.abs(z - mine.z) < .5, sp = same ? PACE : PACE + (((li * 7) % 5) - 2) * .11 + (rnd() - .5) * .08, off = rnd() * gap; for (let x = -span / 2 + off; x < span / 2 - gap * .4; x += gap * (.8 + rnd() * .5)) { if (rnd() > (typeof fill === 'function' ? fill(z, x) : fill)) continue; if (same && Math.abs(x - mine.x) < 2.1) continue; const p = person({ x, z: z + (rnd() - .5) * .2, speed: sp, ...extra(z, li) }); while (['#ff5fa2', '#f7b2c4'].includes(p.shirt)) p.shirt = '#f4f3ee'; out.push(p); } });
  for (let i = out.length - 1; i > 0; i--) { const j = Math.floor(rnd() * (i + 1)); [out[i], out[j]] = [out[j], out[i]]; } return out;
}
```

- **You**: size 1.03, phase .9, stride 1.02, build .97, no hat, no sleeves, pattern .1, shirt `#ff2f78`, shorts `#15161a`, skin `#8a563a`, hair `#14110f`, shoes `#ffffff`. A separate one-person mesh, so it can be moved and change kind.
- **Spectators**: `scatter` places people without overlap (an ellipse .56 × .46 m), denser towards the barrier. They face the road; 26% cheer, then 60% of the rest clap; 12% are children (size .68).
- Crowd size follows your goal: `clamp(1 - abs(goal - 255) / 150, .35, 1)` of the runners, times .62 at the low quality levels (section 9). Set it with `instanceCount`. The field is thickest around 4:15.

### 5.6 Surfaces

`surface({ off, x, z, w, d, y, uniforms, code, rough, normal })` is a plane lying flat with a `MeshStandardMaterial` (roughness .95). In the fragment shader `<color_fragment>` becomes: `vec2 p = vW.xz; float px = length(fwidth(p)); vec3 col = vec3(0.2);` + `code` + `diffuseColor.rgb = col;`, with `vW = position + vec3(uOff, 0, 0)`. Use the code string as the program cache key. Noise reads a 256² R8 texture (Park–Miller, seed 77, byte `(s >> 8) & 255`, repeat, linear):

```glsl
float h21(vec2 p) { p = fract(p * vec2(123.34, 456.21)); p += dot(p, p + 45.32); return fract(p.x * p.y); }
uniform sampler2D uNoise;
float vn(vec2 p) { vec2 i = floor(p), f = fract(p); f = f * f * (3.0 - 2.0 * f); return textureLod(uNoise, (i + f + 0.5) / 256.0, 0.0).r; }
float fbm(vec2 p) { float a = 0.5, s = 0.0; for (int i = 0; i < 5; i++) { s += a * vn(p); p = mat2(1.6, 1.2, -1.2, 1.6) * p + 7.1; a *= 0.5; } return s; }
```

The asphalt, shared by all five roads, with worn paint:

```glsl
float grit = mix(vn(p * 95.0), 0.5, smoothstep(0.004, 0.02, px)), grit2 = mix(vn(p * 38.0 + 9.0), 0.5, smoothstep(0.012, 0.05, px));
float big = fbm(p * vec2(0.16, 0.5)), mid = fbm(p * 1.7 + 3.0);
float base = 0.118 + 0.05 * (big - 0.5) + 0.034 * (mid - 0.5) + 0.075 * (grit - 0.5) + 0.05 * (grit2 - 0.5);
float stain = smoothstep(0.62, 0.8, fbm(p * vec2(0.35, 0.9) + 21.0)); base *= 1.0 - 0.28 * stain;
col = base * vec3(1.03, 1.0, 0.97);
float crk = abs(fbm(p * 0.55 + 40.0) - 0.47); col *= 1.0 - 0.45 * (1.0 - smoothstep(0.0, 0.004 + px * 0.25, crk)) * smoothstep(0.45, 0.6, vn(p * 0.22));
float wear = smoothstep(0.24, 0.5, 0.62 * fbm(p * 2.6 + 11.0) + 0.38 * grit2 + 0.06);
float aa = px * 0.7;
#define LINE(z0, w) (1.0 - smoothstep((w) * 0.5 - aa, (w) * 0.5 + aa, abs(p.y - (z0))))
#define PAINT(c, m) col = mix(col, (c) * (0.86 + 0.28 * grit), clamp(m, 0.0, 1.0) * mix(0.42, 0.97, wear))
```

Paving, coast verge and pine-forest floor:

```glsl
// PAVE
vec2 q = p / vec2(0.6, 0.4); q.x += 0.5 * mod(floor(q.y), 2.0); vec2 id = floor(q), f = fract(q); float j = min(min(f.x, 1.0 - f.x) * 0.6, min(f.y, 1.0 - f.y) * 0.4);
      col = vec3(0.40, 0.375, 0.345) * (0.86 + 0.24 * h21(mod(id, 97.0))) * (0.85 + 0.3 * fbm(p * 1.1)) * (0.94 + 0.12 * vn(p * 40.0)); col *= mix(0.62, 1.0, smoothstep(0.004, 0.012 + px, j));
// VERGE
float a = fbm(p * 0.9), b = fbm(p * 5.0 + 3.0); col = mix(vec3(0.36, 0.29, 0.20), vec3(0.47, 0.40, 0.29), a) * (0.72 + 0.55 * b) * (0.85 + 0.3 * vn(p * 55.0)); col = mix(col, vec3(0.17, 0.19, 0.10), smoothstep(0.52, 0.7, fbm(p * 0.6 + 8.0)) * 0.6);
// FOREST
float a = fbm(p * 0.8), b = fbm(p * 6.0 + 3.0); col = mix(vec3(0.19, 0.135, 0.075), vec3(0.29, 0.215, 0.12), a) * (0.55 + 0.8 * b) * (0.75 + 0.5 * vn(p * vec2(60.0, 25.0))); col = mix(col, vec3(0.12, 0.165, 0.06), smoothstep(0.44, 0.66, fbm(p * 0.45 + 8.0)) * 0.7);
```

**Words on the road.** `paintTexture` draws each line in `900 200px Overpass` on a 2048px-wide canvas, scaled so its caps are exactly `h` metres high and `w` metres wide (letters are stretched, as real road paint is). `markTexture` does the same for the small marks, fitting each row into 86% of its height and 95% of the width; chalk rows use Caveat Brush, tilt ±.025 rad and are broken up with noise. Mipmapped, anisotropy 16. The mark code, where `uK` is 1 for paint and 0 for chalk (landscape `muv` shown; in portrait it is `vec2((p.y - uR.y) / uR.w, (p.x - uR.x) / uR.z)`):

```glsl
vec2 muv = vec2((p.x - uR.x) / uR.z, 1.0 - (p.y - uR.y) / uR.w);
if (muv.x > 0.0 && muv.x < 1.0 && muv.y > 0.0 && muv.y < 1.0) {
  float mk = texture2D(uT, muv).r;
  mk *= mix(smoothstep(0.12, 0.42, vn(p * 60.0) * 0.6 + vn(p * vec2(14.0, 23.0)) * 0.55), 1.0, uK);
  PAINT(mix(vec3(0.70, 0.68, 0.62), WHITE, uK), smoothstep(0.25, 0.7, mk));
}
```

### 5.7 The five scenes

Shared props, all instanced, all casting and receiving shadows:

- **Barriers**: steel crowd barriers every 2.45 m from 6-sided cylinders (`0xb9bec2`, metalness .55, roughness .42): top rail at 1.08 m, bottom at .2 m, two posts, 16 thin bars, two feet.
- **Cups**: paper cups lying on their sides, .1 m long; 80% `#f3f1ea`, 20% `#3fa9d6`; about a third are squashed.
- **Rocks**: an `IcosahedronGeometry(1, 5)` (detail 3 on touch devices) cut by 9 random planes and rippled with sines. Average the normals across shared positions, then build an indexed geometry in which triangles share their corners, so each corner is stored and shaded once. The material multiplies the colour by 3D noise with thin cracks, and goes dark and wet below y -1.75.
- **Tufts**: a dark icosahedron core with loose triangular blades (230 by default, .34 long, .05 wide) pointing out and up, vertex colours darker at the base. Bushes, trees and pines all use them. A pine crown is many small tufts (blades `[120, .8, .036, .2]`):

```js
function crown(out, X, Y, Z, R, n) { const lob = [rnd() * 6, rnd() * 6, .16 + rnd() * .12]; for (let i = 0; i < n; i++) { const a = i * 2.39996 + rnd() * .5, q = Math.sqrt((i + .5) / n), d = q * R * (1 + lob[2] * Math.sin(a * 3 + lob[0]) + .12 * Math.sin(a * 5 + lob[1])), hi = rnd(); out.push({ x: X + Math.cos(a) * d, z: Z + Math.sin(a) * d, y: Y - q * q * R * .3 + (hi - .5) * R * .26, s: R * (.15 + rnd() * .1), f: .75, k: .62 + hi * .5 }); } }
const PINE_GEO = [120, .8, .036, .2];
const PINE = ['#7fa05a', '#8fb066', '#6f9452', '#9bb872', '#84a463'];
```

- **Stone wall**: rows of boxes .45–1 m long with small random offsets, in `#b9ad99 #a79b88 #c7bca8 #978d7e`.

**1. Start** (seed 23, road half-width 9, does not tile).
- Edge lines at ±8.55. The blue line is at z -6.35 (portrait -8.0). Kerbs, 12 m of paving each side, barriers.
- Words, landscape: a 32×12.6 m area from (-18.5, -5.2): "AROUND THE" baseline 5.75, 30 m wide, 5.6 m caps; "MOUNTAIN" baseline 12.45, 30 m, 5.9 m. Portrait: a 15.6×25 m area from (-9.5, -7.8) read up the screen: "AROUND" 15.6×7.0 at 7.4, "THE" 8×5.6 at 14.6, "MOUNTAIN" 15.6×8.2 at 24.4.
- Your lane is z .95 (portrait -3.4). Lanes every .82 m, gap 1.75 m; 80% full beyond z -5.2, 50% to -4, else 20%, so the words stay readable. Portrait: every .83 m, gap 2.4, 75% beyond ±6.4, else 20%. 280 spectators a side, 60 cups.

**2. Coast** (seed 71, half-width 4.6, T 48). Victoria Road above the Atlantic.
- Road paint: amber edges `vec3(0.72, 0.52, 0.12)` at ±4.15, a dashed white centre, and the blue line weaving at `-1.35 + 0.5 * sin(p.x * 0.05)`.
- On the sea side (-z): a low stone wall (.56 m), 800 rocks tumbling to the water, 38 more in the surf, a wet slope tilted -.42 rad, and the sea, a 150×48 m surface at y -2.6, roughness .28:

```glsl
float s = -(p.y + 11.1) + 2.6 * (fbm(vec2(p.x * 0.16, 2.0)) - 0.5) * 2.0; float t = uTime;
vec2 wv = p * 0.35 + vec2(fbm(p * 0.4 + t * 0.05), fbm(p * 0.4 + 9.0 - t * 0.04)) * 1.6;
float deep = smoothstep(-1.0, 15.0, s + 3.0 * (fbm(p * 0.22) - 0.5)); col = mix(vec3(0.10, 0.36, 0.35), vec3(0.012, 0.105, 0.155), deep);
float kelp = smoothstep(0.55, 0.72, fbm(p * vec2(0.35, 0.5) + 31.0)) * smoothstep(1.0, 5.0, s) * (1.0 - smoothstep(12.0, 18.0, s)); col = mix(col, vec3(0.03, 0.07, 0.05), kelp * 0.6);
float web = 1.0 - abs(2.0 * fbm(wv * 1.9 + t * 0.03) - 1.0); web = smoothstep(0.84, 0.985, web); float web2 = smoothstep(0.86, 0.99, 1.0 - abs(2.0 * fbm(wv * 4.6 + 5.0) - 1.0));
float swell = sin(s * 0.62 + t * 0.55 + 2.2 * fbm(p * 0.13)); float front = smoothstep(0.72, 0.99, swell) * (1.0 - smoothstep(7.0, 13.0, s));
float lace = clamp(web + 0.7 * web2, 0.0, 1.0) * (1.0 - smoothstep(2.0, 12.0, s)) ; float wash = (1.0 - smoothstep(-0.5, 2.4, s + 1.7 * (fbm(p * 1.3 + t * 0.1) - 0.5) + 0.8 * sin(t * 0.5)));
float foam = clamp(wash * (0.55 + 0.7 * fbm(p * 5.0)) + lace * 0.75 + front * (0.25 + web + 0.6 * fbm(p * 3.0)), 0.0, 1.0); col = mix(col, vec3(0.80, 0.84, 0.83), foam); col *= 0.93 + 0.14 * fbm(p * 3.0 + t * 0.1);
// and as the normal hook:
vec3 wn = normalize(vec3(fbm(vW.xz * 2.2 + uTime * 0.15) - 0.5, 1.6, fbm(vW.xz * 2.2 + 17.0 - uTime * 0.12) - 0.5)); normal = normalize((viewMatrix * vec4(wn, 0.0)).xyz);
```

- On the land side: 20 m of verge with 720 fynbos tufts in `#8b9a5c #a3ab72 #74855a #b5b07c #667a4c #c09a5e #93a27c` and 38 rocks.
- You: x 1, z -.35 (portrait 1.2, -.55). Lanes every .8 m from -3.75 to 3.75, gap 3, 56% full. 30 cups.

**3. Kloof Nek** (seed 5, half-width 3.7, T 72). A mountain road through pines.
- White edges at ±3.35, double amber centre lines at -.09 and .13, blue line at -1.7, pine needles drifting in from the sides.
- Uphill (-z): a 1.42 m stone wall and a forest bank rising at .3 rad. Downhill: flat forest floor and white marker posts every 3 m.
- 38 pines uphill and 27 downhill: trunks 4.2–6.6 m (`0x6d4a33`), crowns 1.25 × (1.5–2.6 m) of 78 tufts. 260 low tufts, 46 rocks, 34 cups.
- You: z -.55. The right-hand lanes (z > 1.4) **walk**: kind 4, speed about 1.45 m/s.

**4. Foreshore** (seed 41, half-width 6, T 72). A canyon of city buildings from above.
- White dashed centre and edges at ±5.5, blue line at -2.5, a zebra crossing once per tile (left out where a mark is painted). Kerbs, 26 m of paving, barriers.
- Buildings each side, 8–17 m wide, 9–21 m tall on the left and 8–12.5 m on the right, in `#e9e1d2 #d8c7ad #f1ece2 #c9b9a4 #e6cfb4 #cfd2cf #dfa98a #b9c4c2`, with roof boxes, solar panels, green water tanks and awnings. One box material draws parapets, roofs, windows and shopfronts:

```glsl
if (vN0.y > 0.5) { vec2 e = min(vP.xz, vS.xz - vP.xz); float k = min(e.x, e.y); vec3 roof = mix(vec3(0.30, 0.29, 0.28), vec3(0.42, 0.24, 0.17), step(0.72, vId)) * (0.72 + 0.4 * hn(vP.xz * 0.8) + 0.2 * hn(vP.xz * 7.0)); roof *= 1.0 - 0.18 * step(0.96, fract(vP.x / 2.6)); diffuseColor.rgb = mix(roof * mix(0.6, 1.0, smoothstep(0.38, 1.0, k)), diffuseColor.rgb, 1.0 - step(0.38, k)); }
        else if (abs(vN0.y) < 0.5) { float a = abs(vN0.x) > 0.5 ? vP.z : vP.x; vec2 g = vec2(a / 2.3, (vS.y - vP.y - 0.9) / 3.1), f = fract(g); float up = step(3.4, vP.y) * step(0.0, g.y); float win = step(0.24, f.x) * step(f.x, 0.76) * step(0.14, f.y) * step(f.y, 0.68) * up; vec3 gl = mix(vec3(0.05, 0.075, 0.10), vec3(0.22, 0.30, 0.38), hh(floor(g) + vId) * 0.6 + 0.4 * f.y); diffuseColor.rgb = mix(diffuseColor.rgb * (0.86 + 0.2 * hn(vec2(a, vP.y) * 0.6)), gl, win); if (vP.y < 2.7) diffuseColor.rgb = mix(vec3(0.07, 0.08, 0.09), diffuseColor.rgb, step(0.92, fract(a / 4.6))); }
// vP = position in metres from the box corner, vS = box size, vN0 = normal, vId = random per building; hh / hn = hash and value noise
```

- Eight street trees. 210 spectators a side per tile, also drawn twice. You: x 0 (portrait 2), z -1.2; lanes gap 3.2, 50% full.

**5. Finish** (seed 9, half-width 5.4, does not tile).
- A dark teal carpet, 9 m wide from x -26 to 9, "FINISH" painted before the line (10.6×4.6 m; portrait 5.2×8.6), and a black-and-white chequered line at x 0–1.
- A truss gantry over the road at x 2.6 (portrait 5.4), 3.9–5.3 m up, carrying a banner canvas (2048×256): "HARBOUR CITY MARATHON" on `#fbfaf5` and a dark clock panel with `#ffd84a` digits counting up to your goal time.
- 24 white tents with pink, teal, yellow and black valances; 430 spectators a side in a 5.2 m deep crowd; lanes gap 5.2, 50% full, 22% with arms up.
- 520 confetti pieces in `#ff2f78 #ffd84a #ffffff #23b5a5 #4f9bea` fall from 7.6 m after you cross and stay on the ground.

### 5.8 The seams

A seam is a pre-drawn 2D canvas strip that crosses the screen while the scissor test splits the WebGL canvas behind it: the old scene ahead of the strip, the new one behind it. Landscape strips are full-height and move right to left; portrait strips are full-width and move top to bottom, as if you ran under them.

- Progress `w = (un - (b - .42)) / .84`. Strip centre: landscape `W + t/2 - w*(W + t)`, portrait `-t/2 + w*(H + t)`, with `t` its thickness. Set the scissor at that centre and draw each scene on its side.
- **gantry** (thickness .15 of the width) "HALF WAY    21.1 KM": a cream banner between two steel trusses, dark text running along it.
- **pines** (.6 of the width, .64 of the height in portrait): the crown of a pine wood close to the camera, rendered once by a throwaway WebGL renderer (orthographic, 26 crowns of 120 tufts with blades `[130, .85, .024, .3]`, a 5.4 sun from (9, 14, 7) with shadows, seed 17), copied to a 2D canvas, then `forceContextLoss()`.
- **flyover** (.27): a concrete road deck seen from above: speckled asphalt, kerbs, edge lines, a dashed centre, expansion joints.
- **banner** (.15) "KM 42    195 M TO GO": as the gantry, but `#d91f62 → #ff4a88 → #e42a6c` with `#1b0610` text.
- In portrait, the gantry, flyover and banner are the same fraction of the height, times .85. Strips other than pines get 40px of soft shadow on both sides and are drawn at up to 1.5× pixel ratio.

### 5.9 Per frame

- `u = scrollY / viewport height`, smoothed with `1 - exp(-dt * 9)`. A jump of more than 2.4 screens cuts straight there.
- `vel` eases (rate 8) to `clamp(scroll speed * .5, -.8, 1.2)`, and animation time advances by `dt * (1 + vel)`: scrolling makes everyone run faster, scrolling back slows them down.
- `PACE` is 3.05 m/s. In the moving scenes `x = tau * PACE + (km - k0) * m`, and the field gets the scroll part as `uShift`.
- At the start the camera slides 32 m along with progress while you run past; you wrap round when you leave the view.
- At the finish you run in by yourself once the seam has cleared, whatever the scroll does: from x -15 at 3.6 m/s to 1.6, arms up from x -4, then standing and cheering. The gantry clock counts to the goal, the tag changes to "done in 3:45", confetti falls.
- The tag's anchor is your position at 1.82 m, projected. It is hidden while a seam is over you, near the header, or off screen. Its line is "on for 3:45", or "2817, on for 3:45" once you have pinned your bib.
- The clock shows `HH:MM` at your kilometre; the mini profile's dot follows.

## 6. Interactions

### 6.1 Name and goal

The name field on the road and the one on the bib are the same value, as are the two goal selects. (While the name is still the default "Thandi", the bib field stays empty.) Any change calls one function that updates everything in 6.2 at once, repaints the chalk marks and resizes the crowd. An empty name becomes "You".

### 6.2 What is derived

- **Wave** by goal: A under 3:30, B under 4:15, C under 5:00, D the rest, starting at 07:00, 07:10, 07:20, 07:30. Wave colours `#ff8a5c`, `#ffd84a`, `#8fd6e8`, `#c5b4f5`. Pen time is 15 minutes before your wave.
- **Number**: hash the lower-case name with `h = 7; h = (h * 31 + code) % 997`. Marathon: `(wave + 1) * 1000 + 100 + h % 900`, so Thandi at 3:45 is 2817. Other distances: `T` or `K` + `(100 + h % 900)`.
- **Splits**: 5 Sea Point promenade; 10 Camps Bay; 17.2 The turn at Llandudno; 21.1 Half way, Victoria Road; 27.9 Top of Kloof Nek; 35 Woodstock; 40 The Foreshore; 42.2 Finish. Caption "Thandi's splits for 3:45" or "Your splits for 3:45".
- **End caption**: "Thandi, that's 3:45 for 42.195 km." + "The course stays open until 13:30, so there's time to cheer the rest in.", or, if you finish after 13:00, "You're in before the course closes at 13:30."
- Choosing the 10K or the kids' run hides the goal time, turns the band `#e3dfd3` and shows "Saturday".

### 6.3 Pinning the bib

- No name: "Your bib needs a name." Bad email (`/^\S+@\S+\.\S+$/`): "That email address looks incomplete." Focus the field.
- Otherwise the bib tilts to -1.4° (.7s `cubic-bezier(.2,.8,.2,1)`), four safety pins slide through the holes (.35s after .25s), the fields are replaced by "{name}, number {num} is yours. You start with wave B at 07:10." (or "… is yours on Saturday 16 October."), the name becomes read-only and focus moves to the message. "See yourself on the road" returns to the start, where your tag now carries the number. It is hidden for the Saturday races and without WebGL.

### 6.4 Links and parameters

- In-page links jump instantly with `scrollTo`. `#course` lands just after the first seam, at 3.57 screens.
- `?goal=` minutes (rounded to 5, 150–360), `?tau=` start time of the animation, `?bare` hides all interface, `?nogl` forces the fallback, `?fps` shows a frame counter, `?q=` holds one quality level (section 9).

## 7. Motion

- The run itself is the motion (5.9). It never stops while the road is in view, so the page is alive before you scroll.
- CSS transitions: canvas .9s, loader .5s, captions and foot .3s, the bib and its pins as in 6.3. There are no scroll reveals in the race sheet and no scroll library.

## 8. Responsive behaviour

- **Orientation, not width, picks the 3D composition**: portrait has its own cameras, words, marks, lanes and seams (5.3, 5.7, 5.8). Turning a device disposes of all scenes and rebuilds them. On resize, keep the same place on the course (`scrollY / height`).
- Touch devices get a lighter build of the same scenes: 8-sided limbs, simpler rocks, smaller shadow maps and fewer spectators, tufts, pines and confetti (section 9).
- On touch devices ignore height changes under 160px at the same width, so the address bar does not cause a resize. The canvas is `100lvh` tall.
- `--gut` is 26px, 16px at ≤700px.
- **≤900px**: the race sheet's two columns stack.
- **≤700px**:
  - Header padding 16px. "Course", the word "Race" and the date are hidden; "Harbour City" and "Marathon" take a line each; smaller link padding.
  - The foot stacks: captions above, then clock and place on one line. Caption and controls 17px, clock 36px, no mini profile.
  - Sections: 100px top padding. Bib fields in two columns, with Distance and Email full width; 22px side padding; band 16px. SVG text 26px.
- **≤400px**: the name and goal controls stay on one line, and the name field shrinks.
- **≤700px and ≤720px tall**: hide the first caption's sentence and keep its controls.
- **≤480px tall**: a more compact foot and header, 34px clock, 16px captions, no mini profile.
- **No WebGL**, or the context is lost: `body.nogl`. Show the poster, hide the canvas, tag, seams and mini profile, make the track one screen tall, and fade the foot after a quarter of a screen. The first caption, the controls and everything below still work.

## 9. Performance

- One renderer and one scene per frame (two, each scissored to its part, during a seam). All repeated objects are instanced; runners animate on the GPU.
- All five scenes and four seams are built one by one behind the loading text, yielding with `setTimeout(0)` between them. Each scene is drawn once into a single pixel (scissor 1×1) to compile its shaders and make its shadow map. Fonts are awaited first, for 3 seconds at most, because they are painted into textures.
- After an orientation change, missing scenes are rebuilt during idle moments, 250 ms apart (500 on touch), next scene first, never during a seam.
- Shadow maps are 4096², or 2048² on touch. On touch (`pointer: coarse`, called `small`) also: 60% of the spectators, 420 instead of 720 coast tufts, 24 + 18 pines with 44 tufts per crown instead of 38 + 27 with 78, 260 confetti pieces, runners with 8 sides per limb instead of 10, and rocks at icosahedron detail 3 instead of 5.
- **Quality governor.** One function takes the raw time between frames, before anything is drawn (so a resize never shows as a blank frame), and moves between six levels, lowest first: pixel ratio .75, 1 and 1.25 with `fx` 0, then 1.5, 1.75 and 2 with `fx` 1. Leave out levels above the device's maximum ratio, but always keep .75 and 1. `fx` is 1 until the first level change, so a 1× screen begins with the full effects too. Start at the highest level that does not exceed the starting ratio in 5.3. Run it only once all five scenes are built and compiled, and not in the first 2.5 seconds.
  - Ignore frames longer than 150 ms, the first 30 frames, and 12 frames after every change. Then average 40 frames at a time.
  - Average above 20.5 ms: go down one level, and stay at or below that lower level, apart from the one second chance below, so the picture cannot bounce between two settings. Average below 12.5 ms: go up one level, if that is still allowed.
  - Second chance: stutter while the page loads can cost a level the device could really hold, and on a 60 Hz screen the average never gets under 12.5 ms. So after four averages in a row under 17.6 ms, go up one level, never above the starting one. Each level gets this once; if it is too slow again, it stays ruled out.
  - Phones locked to 30 fps: if two steps down in a row each improve the average by less than 7% and it sits between 30 and 36 ms, fewer pixels will not help. Go back to the starting level and stop adjusting.
  - `?q=N` holds level N (0 is the lowest) and switches the governor off.
  - With `fx` 0, draw 62% of the runners in every scene (the list is shuffled, so the field thins evenly) and set `shadowMap.autoUpdate = false`, asking for new shadows only every second frame. With `fx` 1, draw the whole field and update shadows every frame.
- When the race sheet has fully covered the road, the frame function returns before drawing anything.
- Text is written to the DOM only when it changes. Surfaces share shader programs through a cache key; noise comes from a texture rather than hashes.
- `?fps` shows `{n} fps, {ratio}x` at the bottom right (12px monospace, `#7f7` on black).

## 10. Accessibility and honesty

- The canvas, tag, loader image and mini profile are decorative (`aria-hidden` or empty alt). A visually hidden h1 names the event. The captions, clock and controls are real text and real inputs.
- The map and profile are labelled images, and the same facts are in the captions and the splits table. Tables have captions and header scopes.
- The bib number is a polite live region, errors are `role="alert"`, and focus moves to the field in error or to the confirmation.
- `prefers-reduced-motion: reduce`: all CSS transitions off; the animation clock stands still, scroll smoothing is off, and at the finish you are already over the line with the confetti down. Scrolling still moves you along the course.
- Honesty: keep both footer paragraphs, including the OpenStreetMap and elevation credits, and "This is a sample site, so nothing was sent and no number was held." No data leaves the page.

## 11. Acceptance checklist

1. The first screen at 1280×800 shows a dark road from above with "AROUND THE MOUNTAIN" in huge worn white letters, a blue line near the top, long shadows falling ahead of the runners and up the screen (the sun is behind them and to their right), and crowds behind steel barriers at top and bottom.
2. Dozens of runners cross from left to right with a natural stride, and nobody runs through anybody. One wears pink under a tag that reads "Thandi, on for 3:45".
3. Bottom right: a small elevation line with a pink dot, "07:11" and "Wave B is away".
4. Changing the name or goal updates the tag at once, and later the chalk, the splits, the wave row and the bib. 4:30 gives wave C and pen time 07:05.
5. Scrolling makes the field speed up a little, and stopping brings it back to a steady pace.
6. A "HALF WAY 21.1 KM" gantry sweeps from right to left; the coast road appears behind it with surf, rocks, a stone wall and fynbos. The two scenes are never seen without the strip between them.
7. "KM 22", "KM 23" and "KM 24" pass on the road.
8. After a pine canopy, Kloof Nek: a narrow road between pines, some runners walking on the right, "GO THANDI" and "NEARLY THERE!" in chalk, and "239 M TOP".
9. After a flyover, a street between buildings with windows, awnings, trees and crowds.
10. After a pink "KM 42 195 M TO GO" banner, the finish: a teal carpet, a chequered line and a gantry clock counting up to 3:45:00. You run in, raise your arms, stop, and confetti falls. The caption reads "Thandi, that's 3:45 for 42.195 km."
11. The clock and the shadows agree: low warm light with long shadows at the start, high pale light with short shadows at the end.
12. The race sheet slides over the road, the header turns to paper, and wave B's row is pink.
13. The map shows the loop with a spur to Llandudno at the bottom and a tail to Woodstock at the right, six labels and a pink start; the profile peaks sharply at 27.9 km with 11 water dots.
14. The bib shows 2817 on a yellow band. Pinning it with a name and email tilts it, closes four safety pins and confirms wave and time.
15. On a 390×844 phone the runners go up the screen, the words read "AROUND / THE / MOUNTAIN", the seams come from the top, and nothing scrolls sideways.
16. `?nogl` shows the poster (or plain dark background) with working controls, race sheet and form.
17. With reduced motion the scenes are still pictures that change only with scrolling.
