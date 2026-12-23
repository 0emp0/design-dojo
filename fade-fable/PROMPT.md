# Fade & Fable: recreation prompt

A one-page site for Fade & Fable, a fictional barbershop in Brooklyn. The page opens on a giant barber pole with a ghost story written along its red stripe and the price list along the blue one. Below it you cut a skin fade yourself with real clipper guards, get it scored, and book a chair. Live page: https://emp0-landing.vercel.app/services/web-design/fade-fable

Paste everything below the line into the model.

---

Build a single-page website for "Fade & Fable", a sample barbershop site. Every value below comes from the reference build. Use them exactly; do not round, restyle or add features.

## 1. Deliverable and tech constraints

- One static file, `index.html`, with inline `<style>` and one inline `<script type="module">`. No build step for the page, no npm, no other files at runtime. Three pictures are embedded as data URIs: two baked maps of a head (section 6) and one still for browsers without WebGL.
- `<html lang="en">`. Head: `<meta charset="utf-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1">`, `<title>Fade & Fable, a barbershop in Brooklyn</title>`, `<meta name="description" content="Fade & Fable, a barbershop in Brooklyn. Spin the pole, read the story on it, cut a fade yourself and book a chair.">`.
- Favicon, an inline SVG data URI, 32×32: a cream `#fbeed2` rounded square (`rx=7`), a red `#b3201c` band `path d="M0 4 32 20v8L0 12z"`, and navy `#10193b` `path d="M0 20 24 32H8L0 28zM14 0h18v9z"`.
- Preconnects to `https://fonts.googleapis.com` and `https://fonts.gstatic.com` (crossorigin).
- Font: `https://fonts.googleapis.com/css2?family=Anybody:wdth,wght@75..125,400..900&display=swap`
- Import map: `{"imports":{"three":"https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js"}}`. three.js is the only library. There is no GSAP and no smooth-scroll library.
- All 3D is drawn with custom shaders. Both renderers use `outputColorSpace = LinearSRGBColorSpace` and each shader does its own tone curve and gamma.

## 2. Concept

Fade & Fable is a shop on Halsey Street where the barbers tell stories. "Fade" is the haircut and "Fable" is the talk, and the barber pole carries both: a story runs down its red stripe and the menu down its navy stripe, so reading means following the stripe round as it turns.

1. **The pole.** The first screen is a huge chrome and glass pole on a yellow painted brick wall, with "Fade" and "Fable" painted on the bricks either side. Scrolling moves the camera down the pole while the pole turns by exactly the amount that keeps the red stripe in front of you, so the sentence slides past like a page. You can also grab the pole and spin it; it always comes to rest with the story facing you.
2. **The cut.** "Your turn." A man's head in profile, with a full head of dark hair drawn strand by strand. Choose a guard, drag the clippers up from his neck, and hair falls. A judge measures the blend and gives you a score with a dry remark. "Watch us do it" runs a perfect fade.
3. **The chair.** Booking is one large sentence, "*Skin fade* with *Dee*, *Wednesday* at *9:00*.", that rewrites itself as you choose.

The voice is a deadpan barber's. The look is painted signs: flat navy, red, yellow and cream, one very heavy condensed typeface, real materials only for the pole, the head and the clippers.

## 3. Art direction

### Tokens

```css
:root { --navy: #10193b; --red: #b3201c; --yellow: #f2b632; --cream: #fbeed2; }
```

Also used: cut section `#f2c14b`; hover navy `#1c2a63` (main button), `#1b2650` (booking rows and chips) and `#27356b` (chip hover); yellow hover `#ffd069`; disabled chip text `#8d96b8`; painted "Fable" `#9c1613`.

### Type

- One family, **Anybody** (variable, width 75 to 125 and weight 400 to 900), with `sans-serif` as the fallback.
- `body`: `600 17px/1.4`, `font-stretch: 100%`, navy.
- `h2`: `900 clamp(52px, 7.6vw, 136px)/.86`, `font-stretch: 75%`, letter-spacing -.005em, `text-wrap: balance`.
- `legend` 800 at 20px; booking row names `800 23px/1.15` at `font-stretch: 88%`.

### Base

- `* { box-sizing: border-box; margin: 0 }`; `html` background yellow; `body { overflow-x: hidden }`.
- Links inherit colour; on hover they get a 2px underline, offset 5px. Buttons have no border or background.
- `:focus-visible`: 3px solid red, offset 3px; inside `#book` it is yellow.
- `.main`: 56px high, padding 0 26px, radius 10px, navy with cream text, weight 800. `.plain`: 44px high, underlined 2px (3px on hover), offset 5px.
- `.sr` is a visually hidden helper: absolute, 1×1px, overflow hidden, `clip-path: inset(50%)`.

## 4. Page structure (in DOM order)

1. `<img id="still" alt="">`: hidden unless WebGL is missing (section 9).
2. `canvas#gl` (`aria-hidden="true"`): fixed, inset 0, 100% wide, `height: 100vh` then `100lvh`, `touch-action: pan-y`, `cursor: grab` (`grabbing` with `.held`).
3. `nav#top`: absolute at the top right (so it scrolls away), z-index 1, padding 22px 32px, gap 26px: "Cut a fade" (`#cut`) and "Book a chair" (`#book`).
4. `main`:
   - `h1.sr` "Fade & Fable, a barbershop in Brooklyn".
   - `p.sr#story` and `p.sr#menu`: the full story and menu as text, filled by JS (the menu with ", " in place of the bullets).
   - `div#run`: an empty spacer whose height JS sets. It is the scroll distance of the pole.
   - `section#cut`, `div.band`, `section#book`, `section#visit` (all sections are relative, z-index 2, and cover the fixed canvas).
5. `div#hud`: fixed to the bottom, padding 28px 32px, flex, space-between, bottom-aligned, no pointer events; paragraphs at most 15em. Left "Barbershop on Halsey Street, Brooklyn"; right, right-aligned, "Scroll to hear the story, or give the pole a spin". Once `scrollY > 60` the body gets `.moved` and the right line fades out over .4s.

**The text on the pole (verbatim):**

```js
STORY = 'A man came in for a trim in 1962. He’s still in the chair. The story isn’t finished, and neither is the haircut.', MENU = 'Skin fade $45  •  Scissor cut $55  •  Hot towel shave $40  •  Beard $25  •  Kids $30  •  '
```

### 4.1 `section#cut` (`aria-label="Cut a fade"`)

- `height: 100vh` then `100svh`, min-height 600px, background `#f2c14b`, overflow hidden.
- `canvas#hd` (`aria-hidden`): absolute, full size, `touch-action: pan-y`; the cursor is hidden while `.on` (over the head).
- `div#side`: absolute, left and bottom 32px, width `min(40vw, 640px)`, grid with gap 22px. The container, h2 and `#say` ignore the pointer so you can cut behind them.
  - h2 "Your turn."
  - `p#say` (`aria-live="polite"`, min-height 4.2em, max-width `min(25em, 34vw)`): the barber's line. It starts with "He hasn’t had a cut since spring. Pick a guard, then run the clippers up from his neck. Big numbers leave more hair."
  - `div#guards` (`role="group"`, `aria-label="Clipper guard"`): flex, gap 8px, six buttons, each at most 74px wide and 104px high, with a drawn comb (78px high) above a number label.
    - Hover lifts the comb 3px and the pressed one 9px (.18s `cubic-bezier(.2, .8, .3, 1)`). The pressed label is a navy tag (radius 7px, padding 1px 9px) with cream text.
    - Labels: "Skin", "½", "1", "2", "3", "4". `aria-label`: "No guard, down to the skin", then "Guard number {n}". Guard 1 is index 2 and is pressed at the start.
  - `div.acts` (flex, wrap, gap 8px 14px, 16px): `.main#rate` "How did I do?", then `.plain` buttons `#shop` "Watch us do it", `#again` "Start again", `#snd` "Sound on" (`aria-pressed`).

The comb pictures are built from the guard lengths (verbatim; `GUARDS` is in 6.2):

```js
const b = document.createElement('button'), tl = i ? 14 + len * 27 : 9, N = i ? 7 : 11, tw = i ? 4.4 : 2.6; let t = ''; for (let k = 0; k < N; k++) { const x = 7 + k * (50 - tw) / (N - 1); t += `<path d="M${x} 80V${80 - 26 - tl + tw / 2}q${tw / 2} -${tw} ${tw} 0V80z"/>`; }
  b.innerHTML = `<svg viewBox="0 0 64 88" preserveAspectRatio="xMidYMax meet" aria-hidden="true"><defs><linearGradient id="gg${i}" x2="0" y2="1"><stop offset="0" stop-color="${i ? '#c93a30' : '#f4f5f7'}"/><stop offset="1" stop-color="${i ? '#8d1512' : '#8b8f9a'}"/></linearGradient></defs><g fill="url(#gg${i})">${t}</g><rect x="4" y="58" width="56" height="26" rx="6" fill="url(#gg${i})"/><rect x="7" y="61" width="50" height="4" rx="2" fill="#fff" opacity=".35"/></svg><span>${n}</span>`;
```

### 4.2 `div.band`

A 44px strip of moving pole stripes: a `::before` that overhangs 240px to the right, `repeating-linear-gradient(118deg, var(--red) 0 36px, var(--cream) 36px 60px, var(--navy) 60px 96px, var(--cream) 96px 120px)`, moving to `translateX(-135.9px)` in 5s, linear, for ever (one stripe period).

### 4.3 `section#book` (`aria-label="Book a chair"`)

- Navy with cream text, padding 104px 32px 112px. `.in`: max-width 1376px, centred, grid `1.05fr 1fr`, gap 72px, top-aligned.
- In the DOM the choices come first and the sentence second, but `#said` has `order: -1`, so on wide screens the sentence is on the left. It is sticky at top 40px.
- Four fieldsets, 44px apart, with legends "Cut", "Barber", "Day", "Time in Brooklyn".
  - Cuts and barbers are `.row` buttons: full width, padding 14px 16px, radius 10px, grid `1fr 6.4em 3em` (barbers `6em 1fr`), gap 12px, baseline. A cut row reads name, "{n} min", "${price}".
  - Days and times are `.chip` buttons in five equal columns, gap 8px, at least 54px high, radius 10px, `#1b2650`. A day reads "Wed`<br>`23".
  - Pressed rows and chips are cream with navy text. Disabled times have no background, `#8d96b8` text and a line through.
- `div#said`:
  - `h2#line` (`aria-live="polite"`, line-height 1.02): "`<em>`{cut}`</em>` with `<em>`{barber}`</em>`, `<em>`{weekday}`</em>` at `<em>`{time}`</em>`." The `em`s are upright and yellow.
  - `p.cost#cost` (20px, margin 30px 0 22px): "${price}, about {n} minutes. The story is free."
  - `.main#go` "Book this chair" (yellow with navy text).
  - `div#ok` (`tabindex="-1"`, hidden, max-width 27em): the confirmation.

### 4.4 `section#visit` (`aria-label="Visit"`)

- Cream, padding 104px 32px 40px; the same `.in` grid, bottom-aligned.
- h2 in red: "Come early. Dee talks."
- `dl` (grid `auto 1fr`, gap 12px 32px, 20px; `dt` weight 800): Shop / 412 Halsey Street, Brooklyn; Tue to Fri / 9:00 to 19:00; Saturday / 8:00 to 17:00; Sun, Mon / Closed; Walk-ins / Any time there’s an empty chair.
- `p.end` (max-width 1376px, 96px top margin, flex, wrap, space-between, gap 8px 32px): "Fade & Fable is a sample shop made by Emp0." and a link "Back to the top of the pole" (`#`).

## 5. The pole

One unit is about 10 cm. The glass has radius 1, its top is at y = 0 and it hangs down to -`LEN`, with `LEN = 19.4`. The stripes sit on an inner cylinder of radius 0.93.

```js
const ALPHA = 27 * Math.PI / 180, PITCH = 2 * Math.PI * .93 * Math.tan(ALPHA), WALL = -1.5;
```

`PITCH` is the height of one full turn of a stripe; `WALL` is the z of the brick wall. Everything shares one vertex shader, which passes world position `vP` and world normal `vN`.

### 5.1 What the metal sees (verbatim GLSL)

There is no environment map. This function is the street: sky, brick buildings with windows, pavement, the yellow wall behind, a sun and a strip light. `show()` is the shared tone curve and gamma.

```glsl
float sst(float a, float b, float x){ return smoothstep(a, b, x); }
float win(vec2 p, float r){ vec2 g = abs(fract(p) - .5); return (1. - sst(.24 - r, .24 + r, g.x)) * (1. - sst(.33 - r, .33 + r, g.y)); }
// what the metal and glass see: the street behind you, the sky, the pavement and the yellow wall
vec3 env(vec3 d, float r){
  float az = atan(d.x, d.z), el = asin(clamp(d.y, -1., 1.));
  vec3 sky = mix(vec3(1.25, 1.27, 1.28), vec3(.3, .5, .82), sst(.25, 1.35, el));
  float t = sin(az * 2.3 + .7); vec3 bld = mix(vec3(.1, .045, .035), vec3(.045, .05, .065), sst(-.3, .3, t));
  bld = mix(bld, vec3(.42, .5, .58), win(vec2(az * 3.4, el * 4.2), .14 + r) * .4);
  float roof = .34 + .1 * sst(-.05, .05, t) + .05 * sst(.2, .3, sin(az * 5.3));
  vec3 c = mix(bld, sky, sst(roof - .03 - r, roof + .03 + r, el));
  vec3 road = mix(vec3(.62, .58, .52), vec3(.06, .06, .07), sst(-.18, -.75, el));
  c = mix(road, c, sst(-.1 - r, -.04 + r, el));
  float zz = d.z + .1 * d.y;
  vec3 wall = mix(vec3(.42, .24, .05), vec3(.95, .66, .2), sst(-.5, .7, d.y)) * mix(1.25, .5, sst(-.95, -.3, zz));
  c = mix(vec3(.03, .025, .025), c, sst(-.05, .2 + r, zz)); c = mix(wall, c, sst(-.42 - r, -.2 + r, zz));
  vec3 s = normalize(vec3(-.52, .62, .6)); float k = max(dot(d, s), 0.);
  c += 1.1 * sst(.1, .0, abs(d.x - .66 * max(d.z, .3) - .12)) * sst(.0, .5, d.z) * sst(-.5, .1, el);
  return c + vec3(1., .94, .84) * (8. * sst(.985 - r * .1, .996, k) + .4 * pow(k, 20.));
}
vec3 show(vec3 c){ c = c / (1. + max(c - .82, 0.) * .72); return pow(clamp(c, 0., 1.), vec3(1. / 2.2)); }
float hash(vec2 p){ p = fract(p * vec2(123.34, 456.21)); p += dot(p, p + 45.32); return fract(p.x * p.y); }
float noise(vec2 p){ vec2 i = floor(p), f = fract(p); f = f * f * (3. - 2. * f); return mix(mix(hash(i), hash(i + vec2(1, 0)), f.x), mix(hash(i + vec2(0, 1)), hash(i + vec2(1, 1)), f.x), f.y); }
float fbm(vec2 p){ return .5 * noise(p) + .25 * noise(p * 2.03 + 7.) + .125 * noise(p * 4.1 + 3.) + .0625 * noise(p * 8.3); }
```

### 5.2 Text strips and the lathe (verbatim)

Each sentence is one long line of white text, cut into 2048px rows of one tall canvas. Rows overlap by 48px so filtering never shows a seam. Only the alpha is used.

```js
// a run of text drawn as rows of one picture; each row overlaps its neighbours so filtering never shows a seam
function strip(gl, text, font, ink, size, loopGap) {
  const ROW = 2048, PAD = 48, Hh = 176, c = document.createElement('canvas'), g = c.getContext('2d'); g.fontStretch = 'normal'; g.font = font(Hh * size); const w = g.measureText(text).width + loopGap * Hh, rows = Math.ceil(w / ROW);
  c.width = ROW + PAD * 2; c.height = rows * Hh; g.font = font(Hh * size); g.textBaseline = 'alphabetic'; g.fillStyle = ink;
  const m = g.measureText('H').actualBoundingBoxAscent;
  for (let i = 0; i < rows; i++) { g.save(); g.beginPath(); g.rect(0, i * Hh, c.width, Hh); g.clip(); for (const k of [-1, 0, 1]) g.fillText(text, PAD - i * ROW + k * w, i * Hh + (Hh + m) / 2); g.restore(); }
  const t = new THREE.CanvasTexture(c); t.anisotropy = gl.capabilities.getMaxAnisotropy(); t.generateMipmaps = true; t.minFilter = THREE.LinearMipmapLinearFilter; t.colorSpace = THREE.NoColorSpace;
  return { t, info: new THREE.Vector4(w / Hh, rows, ROW / Hh, PAD / Hh) };
}

// lathe built from separate pieces so every edge between two pieces stays crisp
function lathe(pieces) {
  const N = 144, pos = [], nor = [], idx = [];
  for (const pts of pieces) { const base = pos.length / 3, M = pts.length;
    for (let i = 0; i < M; i++) { const a = pts[max(0, i - 1)], b = pts[min(M - 1, i + 1)], tx = b[0] - a[0], ty = b[1] - a[1], l = Math.hypot(tx, ty) || 1; for (let j = 0; j <= N; j++) { const t = j / N * 2 * PI; pos.push(pts[i][0] * sin(t), pts[i][1], pts[i][0] * cos(t)); nor.push(-ty / l * sin(t) * -1 * -1, tx / l, -ty / l * cos(t)); } }
    for (let i = 0; i < M - 1; i++) for (let j = 0; j < N; j++) { const p = base + i * (N + 1) + j, q = p + N + 1; idx.push(p, p + 1, q, q, p + 1, q + 1); } }
  const g = new THREE.BufferGeometry(); g.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3)); g.setAttribute('normal', new THREE.Float32BufferAttribute(nor, 3)); g.setIndex(idx); return g;
}
const arc = (cx, cy, r, a, b, n = 18, ry = r) => [...Array(n + 1)].map((_, i) => { const t = a + (b - a) * i / n; return [max(0, cx + r * cos(t)), cy + ry * sin(t)]; });
// profile from the top down, so normals face out
const TOP = [arc(0, 1.71, .15, PI / 2, -PI / 2 + .5, 20), [[.075, 1.58], [.075, 1.52]], arc(.075, 1.49, .07, PI / 2, -PI / 2, 10), [...arc(0, .66, .94, PI / 2 - .09, 0, 48, .84), [.94, .6]], arc(.95, .575, .055, PI / 2, -PI / 2, 12), [[.97, .52], [1.06, .42]], [[1.06, .42], [1.06, .16]], arc(1.06, .1, .07, PI / 2, -PI / 2, 12), [[1.06, .03], [1.06, -.05]], [[1.06, -.05], [1.0, -.07]]];
const flip = (P) => P.map((s) => s.map(([r, y]) => [r, -y]).reverse()).reverse();
```

- Story: `strip(gl, story, font, '#fff', .74, 3)`. Menu: `strip(gl, menu, font, '#fff', .74, 0)`, which loops. `font(s)` is `` `800 ${s}px Anybody` ``; wait for the font before drawing.

### 5.3 Glass and stripes

An open `CylinderGeometry(1, 1, LEN, 160, 1, true)` centred at y -LEN/2. The fragment shader refracts the view ray into the glass, finds the inner cylinder, works out which stripe it hits, and samples the text along the stripe. Constants: `PIT` = PITCH, `CA` = cos(ALPHA), `SA` = sin(ALPHA), `R` = .93. `sI` and `mI` are the strips' `info` vectors.

```glsl
float ink(sampler2D t, vec4 I, float s, float v, float h, float loop){ // s along the stripe and v across it, in units of stripe height
    vec2 dx = vec2(dFdx(s), dFdx(v)), dy = vec2(dFdy(s), dFdy(v)); if (loop < .5 && (s < 0. || s > I.x)) return 0.; s = mod(s, I.x); float row = floor(s / I.z), W = I.z + 2. * I.w; dx.x += blur * 2.;
    return textureGrad(t, vec2((s - row * I.z + I.w) / W, 1. - (row + 1. - v) / I.y), vec2(dx.x / W, dx.y / I.y), vec2(dy.x / W, dy.y / I.y)).a; }
  void main(){
    vec3 n = normalize(vec3(vP.x, 0., vP.z)), v = normalize(vP - cameraPosition), q = refract(v, n, 1. / 1.12);
    float a = dot(q.xz, q.xz), b = dot(vP.xz, q.xz), c = dot(vP.xz, vP.xz) - R * R, D = b * b - a * c; vec3 col;
    float nv = max(dot(-v, n), 0.);
    if (D > 0.) { vec3 h = vP + q * ((-b - sqrt(D)) / a), m = normalize(vec3(h.x, 0., h.z)); float th = atan(h.x, h.z) / 6.2831853 - rot, p = th + h.y / PIT, k = floor(p), f = p - k;
      float al = 6.2831853 * R * (th - k), s = al * CA - h.y * SA, w = fwidth(p) * .75 + blur * .35;
      if (w > .5) w = .5;
      #define EDGE(e) smoothstep(e - w, e + w, f)
      float red = EDGE(.04) * (1. - EDGE(.36)), navy = EDGE(.54) * (1. - EDGE(.86));
      vec3 cream = vec3(.93, .86, .72), cr = vec3(.42, .012, .014), cn = vec3(.008, .018, .075);
      col = mix(mix(cream, cr, red), cn, navy); float bh = .32 * PIT * CA;
      float i1 = ink(story, sI, (s - s0) / bh, (f - .04) / .32, bh, 0.) * red, i2 = ink(menu, mI, (s - s0) / bh, (f - .54) / .32, bh, 1.) * navy;
      col = mix(col, vec3(.98, .9, .74), max(i1, i2));
      float sun = max(dot(m, normalize(vec3(-.52, .0, .72))), 0.);
      col *= .24 + .26 * m.z + .62 * sun;                      // sun outside, a tube inside
      col *= 1. - .28 * (1. - smoothstep(.0, .22, abs(m.z)));
      float top = min(-h.y, h.y + len); col *= mix(.25, 1., smoothstep(-.02, .5, top + m.x * .16)) ;
    } else col = vec3(.34, .24, .1);
    vec3 r = reflect(v, n); float F = .045 + .955 * pow(1. - nv, 5.);
    col = mix(col, env(r, .25), min(F, .7)); 
    float strk = smoothstep(.035, .0, abs(n.x + .5)) * .32 + smoothstep(.012, .0, abs(n.x - .8)) * .25; col += strk * vec3(1., .96, .9);
    gl_FragColor = vec4(show(col), 1.); }
```

Across one pitch: red from .04 to .36, navy from .54 to .86, cream between.

### 5.4 Chrome

Two caps: `lathe(TOP)` at the top, and `lathe(flip(TOP))` at y -LEN. Double-sided:

```glsl
void main(){ vec3 n = normalize(vN), v = normalize(vP - cameraPosition); if (dot(n, v) > 0.) n = -n; vec3 r = reflect(v, n); float nv = max(dot(-v, n), 0.);
    r = normalize(r + .012 * vec3(noise(vP.xy * 3.), noise(vP.yx * 3. + 4.), 0.) - .006);
    vec3 c = env(r, .02) * mix(vec3(.8, .8, .82), vec3(1.), pow(1. - nv, 4.)) * .92; float y = vP.y > -len * .5 ? vP.y : -len - vP.y;
    if (vP.z > -1.2) { for (int i = 0; i < 3; i++) { float e = i == 0 ? .03 : i == 1 ? .17 : .63; c *= 1. - .55 * exp(-pow((y - e) / .018, 2.)); } }
    gl_FragColor = vec4(show(c), 1.); }
```

In the same material, at y .29 and at y -LEN - .29:

- a wall plate: a rounded rectangle ±1.42 × ±.27 with corner radius .12, `ExtrudeGeometry` depth .06, bevel size and thickness .035, 5 bevel segments, 12 curve segments, at z WALL + .06;
- two screws: `SphereGeometry(.075, 32, 16)` with `scale.z = .5`, at x ±1.26, z WALL + .16;
- an arm: `CylinderGeometry(.2, .2, 1.2, 40)` lying along z, at z WALL + .6.

### 5.5 The brick wall

`PlaneGeometry(60, LEN + 40)` at (0, -LEN/2, WALL). The shader draws bricks, chipped paint, the painted name (from the `sign` texture, placed by `box` = left, bottom, width, height), the pole's shadow and a soft fire-escape shadow from across the street:

```glsl
const vec2 BR = vec2(1.5, .5);
  float hgt(vec2 p){ float row = floor(p.y / BR.y); vec2 q = vec2(p.x + mod(row, 2.) * BR.x * .5, p.y), id = floor(q / BR), f = (fract(q / BR) - .5) * BR; float wob = (noise(p * 5.) - .5) * .022;
    vec2 e = BR * .5 - abs(f) + wob; float d = min(e.x, e.y); float m = smoothstep(.008, .035, d); return m * (.86 + .2 * hash(id)) + .1 * fbm(p * 5.) + .035 * noise(p * 30.); }
  float box2(vec2 p, vec2 h, float s){ vec2 d = abs(p) - h; float o = length(max(d, 0.)) + min(max(d.x, d.y), 0.); return 1. - smoothstep(-s, s, o); }
  float cyl(vec2 p, float s){ // silhouette of the pole, as seen from the sun, softened by s
    float m = -len * .5, y = p.y > m ? p.y : -len - p.y, v = box2(vec2(p.x, p.y - m), vec2(1., len * .5 + .3), s);
    v = max(v, 1. - smoothstep(-s, s, (length(vec2(p.x, max(y - .62, 0.) * 1.1)) - .94) + step(y, .0) * 9.)); return max(v, 1. - smoothstep(-s, s, length(vec2(p.x, y - 1.68)) - .16)); }
  void main(){ vec2 p = vP.xy; float e = .012, h = hgt(p); vec2 g = vec2(hgt(p + vec2(e, 0.)) - h, hgt(p + vec2(0., e)) - h) / e; vec3 n = normalize(vec3(-g * .019, 1.));
    vec3 paint = mix(vec3(.86, .54, .1), vec3(.78, .46, .075), fbm(p * .5)); float bare = smoothstep(.845, .87, fbm(p * 2.6 + 11.) + .2 * fbm(p * 17.)) ;
    vec2 su = (p - box.xy) / box.zw; float ins = step(0., su.x) * step(su.x, 1.) * step(0., su.y) * step(su.y, 1.); vec4 sg = texture2D(sign, su) * ins; float wear = smoothstep(.95, .8, fbm(p * 9. + 3.) + .3 * (1. - smoothstep(.1, .5, h)));
    paint = mix(paint, pow(sg.rgb / max(sg.a, .001), vec3(2.2)), smoothstep(.3, .6, sg.a) * mix(.8, 1., wear)); paint = mix(paint, vec3(.36, .12, .06), bare * .75);
    vec3 L = normalize(vec3(-.42, .62, .75)); float d = max(dot(n, L), 0.);
    vec2 q = p + L.xy / L.z * 1.5; q.x += .22; float sh = cyl(q, .11), pl = 0.;
    vec2 a1 = abs(vec2(p.x - .07, min(abs(p.y - .29 + .1), abs(p.y + len + .29 + .1)))) - vec2(1.46, .3); pl = 1. - smoothstep(-.05, .09, max(a1.x, a1.y));
    // the fire escape across the street wall: rails, treads and a ladder, far enough away to be soft
    vec2 z = mat2(.94, .342, -.342, .94) * (p + vec2(2., 0.)); float yy = mod(z.y, 9.) - 4.5, fe = 0.; fe = max(fe, 1. - smoothstep(.05, .16, abs(yy))); fe = max(fe, 1. - smoothstep(.03, .12, abs(yy - 1.9))); fe = max(fe, (1. - smoothstep(.02, .1, abs(mod(z.x, .95) - .47))) * smoothstep(-.05, .1, yy) * smoothstep(2., 1.85, yy)); fe *= .5;
    float ao = exp(-pow(max(abs(p.x) - .6, 0.) / .75, 2.)) * smoothstep(1.7, .6, p.y) * smoothstep(-1.7, -.6, p.y + len);
    float lit = (1. - sh) * (1. - pl) * (1. - fe);
    vec3 c = paint * (vec3(1.42, 1.3, 1.08) * d * lit + vec3(.4, .36, .4) * (1. - .5 * ao)) * mix(.62, 1., smoothstep(-.05, .5, h)); c += vec3(1., .9, .7) * pow(max(dot(reflect(-L, n), vec3(0., 0., 1.)), 0.), 22.) * .1 * lit;
    gl_FragColor = vec4(show(c), 1.); }
```

### 5.6 Camera, layout and the painted name (verbatim)

`WebGLRenderer({ antialias: true, powerPreference: 'high-performance' })`, `PerspectiveCamera(18, 1, 1, 80)`. This runs at load and on resize. `view` is the visible height in units at the pole; `y0` and `y1` are the first and last camera heights; `port` is the tall layout. `dpr` is the current pixel ratio, `LV` its levels and `gov` the quality governor (section 10).

```js
const sAt = (y) => { const t = -base, p = t + y / PITCH; return 2 * Math.PI * .93 * (t - Math.floor(p)) * Math.cos(ALPHA) - y * Math.sin(ALPHA); };
let dpr = Math.min(devicePixelRatio, 2); const LV = [.75, 1, 1.25, 1.5, 1.75, 2].filter((l) => l <= dpr || l <= 1), gov = governor(LV, LV.length - 1, (l) => { dpr = l; P.gl.setPixelRatio(dpr); P.gl.setSize(W, H, false); });
let base = 0, W, H, view, port, y0, y1; const clamp = (v, a, b) => Math.min(b, Math.max(a, v));
function size() {
  W = innerWidth; H = $('gl').clientHeight; port = W < H * .85; P.gl.setPixelRatio(dpr); P.gl.setSize(W, H, false);
  const d = port ? Math.min(W * .56, H * .36) : Math.min(W * .335, H * .6); view = 2 * H / d; cam.aspect = W / H; cam.updateProjectionMatrix(); cam.position.z = view / 2 / Math.tan(9 * Math.PI / 180);
  y0 = port ? -view * .1 : -view * .5 + 1.86 + view * .03; y0 = port ? 1.86 + view * .27 - view / 2 : y0; y1 = -LEN - 1.86 + view * (port ? .36 : .47); $('run').style.height = (y0 - y1) / view * H + H * .96 + 'px';
  // the name, painted on the brick
  const k = (cam.position.z + 1.5) / cam.position.z, vw = view * cam.aspect * k, vh = view * k, c = P.sign.image, g = c.getContext('2d'), px = Math.min(300, 4000 / vw), cy = y0; c.width = vw * px; c.height = vh * px; P.WU.box.value.set(-vw / 2, cy - vh / 2, vw, vh);
  const put = (t, col, x0, x1, base, al, st = 'condensed') => { g.fontStretch = st; g.font = `900 100px Anybody`; g.fontStretch = st; const s = 100 * (x1 - x0) * px / g.measureText(t).width; g.font = `900 ${s}px Anybody`; g.fontStretch = st; g.fillStyle = col; g.textAlign = al; g.fillText(t, (al === 'left' ? x0 : x1) * px + c.width / 2, base * px); return s / px; };
  g.clearRect(0, 0, c.width, c.height);
  if (port) { const m = vw * .055; put('Fade & Fable', '#10193b', -vw / 2 + m, vw / 2 - m, vh * .165, 'left'); }
  else { const m = vw * .028, i = innerHeight < 400 ? 1.55 : 1.16, w = Math.min(vw / 2 - m - i, 1.85), b = vh * (innerHeight < 400 ? .5 : .72); put('Fade', '#10193b', -i - w, -i, b, 'right'); put('Fable', '#9c1613', i, i + w, b, 'left'); }
  P.sign.dispose(); P.sign.needsUpdate = true;
  const y = (y0 - view / 2) * (port ? .5 : .52) ; base = y / PITCH - .2; // the story starts on the red stripe in the middle of the first screen
  U.s0.value = sAt(y) - 1.12;
}
```

`base` turns the pole so that the red stripe is in the middle of the first screen, and `s0` starts the story there.

### 5.7 Motion of the pole (verbatim)

```js
function frame(t) {
  requestAnimationFrame(frame); if (scrollY > $('run').offsetHeight) { last = 0; return; } const raw = t - last, dt = Math.min(.033, raw / 1000 || .016); if (last && !busyHead) gov.tick(raw); last = t;
  const s = scrollY; sy = still ? s : sy + (s - sy) * (1 - Math.exp(-dt * 14)); const yc = clamp(y0 - sy / H * view, y1, y0), moving = Math.abs(s - sy) > .5; document.body.classList.toggle('moved', s > 60);
  if (!held) { vel *= Math.exp(-dt * .9); off += vel * dt; const near = Math.round(off); if (Math.abs(vel) < .12) { vel *= Math.exp(-dt * 6); off += (near - off) * (1 - Math.exp(-dt * (still ? 60 : 2.6))); } } // it always comes to rest with the story facing you
  const rot = (yc - y0) / PITCH + base + off, dr = prev === null ? 0 : rot - prev; prev = rot; U.rot.value = rot; U.blur.value = clamp((Math.abs(off - (frame.o ?? off)) - .004) * 1.6, 0, .5); frame.o = off;
  camx += ((still ? 0 : mx) * 1.1 - camx) * (1 - Math.exp(-dt * 4)); cam.position.x = camx; cam.position.y = yc; cam.lookAt(camx * .12, yc, 0); P.render(); window.READY = true;
}
```

- `gov.tick(raw)` passes the real frame time to the quality governor (section 10). `busyHead` is true while the head is being created, so that pause is not counted.
- `off` is the visitor's own spin, in turns, and `vel` its speed in turns per second. Because `off` eases to a whole number, the story always ends up facing you. `off` starts at 1 (0 with reduced motion), `camx` and `mx` at 0, `sy` at `scrollY`.
- `blur` smears the text along the stripe when it spins fast.
- Dragging: on `pointerdown` capture the pointer, add `.held` and stop the spin. On `pointermove`, `d = dx / (H / view) / (2π)`, `off += d` and `vel = vel * .6 + .4 * d / max(.004, seconds since the last move)`. On release, if the last move was more than 90 ms ago, `vel = 0`; otherwise it keeps spinning and slows by `exp(-.9 dt)`.
- A mouse also shifts the camera sideways: `mx = clientX / W - .5`, up to ±.55 units, eased, always looking near the axis.

## 6. The head and the clippers

The head is a flat, pre-lit picture. Everything that moves is drawn live over it: about a hundred thousand hairs, whose length comes from a small grid that the clippers cut.

Coordinates are centimetres. The ear canal is (0, 0), he faces +x, y is up. The picture covers x -11.5 to 8.5 and y -12 to 12.5.

### 6.1 Baking the head

The two maps cannot travel with this prompt. Make them with these two scripts, which model the side of a head as a height field, light it once, and save it. You need Python 3 with `numpy` and `Pillow`. Save both files in one folder and run `python3 bake_head.py 85`. The argument is pixels per centimetre; the reference uses 85.

`lite.py`:

```python
# the few scipy functions bake_head.py needs, in plain numpy
import numpy as np
def _g1(a, s, ax):
    n = a.shape[ax]; p = min(int(4 * s) + 1, n - 1); a = np.moveaxis(a, ax, -1); b = np.concatenate([np.flip(a[..., 1:p + 1], -1), a, np.flip(a[..., -p - 1:-1], -1)], -1)
    f = np.fft.rfftfreq(b.shape[-1]); return np.moveaxis(np.fft.irfft(np.fft.rfft(b, axis=-1) * np.exp(-2 * (np.pi * f * s) ** 2), b.shape[-1], axis=-1)[..., p:p + n], -1, ax)
def G(a, s, **k): return a if s < .2 else _g1(_g1(np.asarray(a, float), s, 0), s, 1)
def curve(P, closed=False, n=600):  # Catmull-Rom through every point
    P = np.array(P, float); m = len(P); Q = np.vstack([P[-1], P, P[0], P[1]]) if closed else np.vstack([2 * P[0] - P[1], P, 2 * P[-1] - P[-2]]); seg = m if closed else m - 1
    u = np.linspace(0, seg - 1e-9, n); i = u.astype(int); t = (u - i)[:, None]; a, b, c, d = Q[i], Q[i + 1], Q[i + 2], Q[i + 3]
    return .5 * (2 * b + (c - a) * t + (2 * a - 5 * b + 4 * c - d) * t ** 2 + (3 * b - a - 3 * c + d) * t ** 3)
def near(x, y, C, pad=1e9):  # distance from every pixel to the nearest curve point, and that point's index
    best = np.full(x.shape, 1e9, 'f4'); idx = np.zeros(x.shape, 'i4'); xf, yf = x.astype('f4'), y.astype('f4')
    for i, c in enumerate(C): d = (xf - c[0]) ** 2 + (yf - c[1]) ** 2; m = d < best; best[m] = d[m]; idx[m] = i
    return np.sqrt(best), idx
def smooth_interp(X, Y):  # monotone cubic
    X, Y = np.array(X, float), np.array(Y, float); h = np.diff(X); s = np.diff(Y) / h; m = np.r_[s[0], np.where(s[:-1] * s[1:] > 0, 2 * s[:-1] * s[1:] / (s[:-1] + s[1:] + 1e-12), 0), s[-1]]
    def f(v): i = np.clip(np.searchsorted(X, v) - 1, 0, len(X) - 2); t = np.clip((v - X[i]) / h[i], 0, 1); return (2*t**3-3*t**2+1)*Y[i] + (t**3-2*t**2+t)*h[i]*m[i] + (-2*t**3+3*t**2)*Y[i+1] + (t**3-t**2)*h[i]*m[i+1]
    return f
def sample(a, r, c):
    H, W = a.shape; ok = (r >= 0) & (r < H - 1.001) & (c >= 0) & (c < W - 1.001); r = np.clip(r, 0, H - 1.001); c = np.clip(c, 0, W - 1.001); i = r.astype(int); j = c.astype(int); f = r - i; g = c - j
    return ((a[i, j] * (1 - g) + a[i, j + 1] * g) * (1 - f) + (a[i + 1, j] * (1 - g) + a[i + 1, j + 1] * g) * f) * ok
```

`bake_head.py`:

```python
# side of a head as a height field (cm, ear canal at 0,0, face to +x), lit once and saved as maps for the hair to sit on
import numpy as np, sys
from lite import G, curve, near, smooth_interp, sample
from PIL import Image, ImageDraw
S = int(sys.argv[1]) if len(sys.argv) > 1 else 50
X0, X1, Y0, Y1 = -11.5, 8.5, -12., 12.5
W, H = int((X1 - X0) * S), int((Y1 - Y0) * S)
x, y = np.meshgrid(X0 + (np.arange(W) + .5) / S, Y1 - (np.arange(H) + .5) / S)
ss = lambda a, b, v: (lambda t: t * t * (3 - 2 * t))(np.clip((v - a) / (b - a), 0, 1))
rng = np.random.default_rng(4)
def noise(s): n = G(rng.standard_normal((H, W)), s * S, mode='wrap'); return n / n.std()
spline = curve
px = lambda P: [((a - X0) * S, (Y1 - b) * S) for a, b in P[:, :2]]
def fill(P): im = Image.new('L', (W * 2, H * 2)); ImageDraw.Draw(im).polygon([(a * 2, b * 2) for a, b in px(P)], fill=255); return np.asarray(im.resize((W, H), Image.BOX)) / 255.
def tube(P):  # distance to a curve, and the curve's own strength (third column) at its nearest point
    C = spline(P, n=420); d, i = near(x[EA], y[EA], C); D_ = np.full((H, W), 9.); V_ = np.zeros((H, W)); D_[EA] = d; V_[EA] = C[i, 2]; return D_, V_
c0, c1 = int((-4.2 - X0) * S), int((2.6 - X0) * S); r0, r1 = int((Y1 - 4.4) * S), int((Y1 + 4.4) * S); EA = np.s_[r0:r1, c0:c1]  # only the ear's own box
# --- skull, jaw and neck
yy = [-12, -10, -8, -6, -4, -2, 0, 2, 4, 6, 8, 10, 11.5, 12.5]; back = smooth_interp(yy, [-8.6, -7.3, -6.9, -6.95, -7.5, -8.45, -9.35, -9.95, -10.15, -9.9, -9.05, -7.3, -5.0, -2.5])(y)
d = np.maximum(x - back, 0); D = 8.6; prof = lambda d, D: np.sqrt(np.clip(1 - (1 - np.clip(d / D, 0, 1)) ** 2, 0, 1))
skull = 7.4 * prof(d, D) * np.sqrt(np.clip(1 - (np.clip(y - 2, 0, 20) / 11.6) ** 2.4, 0, 1))
skull -= .5 * np.exp(-((x - 6.2) / 2.6) ** 2 - ((y - 3.4) / 2.6) ** 2)          # temple
skull += .09 * np.exp(-((y + .1 - .06 * x) / .75) ** 2) * ss(1, 4, x)            # cheekbone
skull -= .055 * np.clip(x - 2, 0, 9) ** 1.7 * ss(3, -3, y)
neck = 5.7 * prof(d, 6.2) + .42 * np.exp(-(((x + 2.2) * .8 + (y + 6.5) * -.52) / 1.25) ** 2) * ss(-1.5, -4.5, y)   # the muscle behind the ear
jx = np.array([-1.2, -.6, .6, 2.6, 5.4, 9.]); jy = np.array([-1.2, -3.6, -5.9, -7.2, -8.1, -8.9]); jaw = y - np.interp(x, jx, jy, left=20)
under = np.where(x < -1.2, y + 1.5 - .35 * (x + 1.2), jaw); k = G(ss(-1.5, 1.3, under) * ss(-3.4, -1.0, x) + ss(-3.2, .6, y + .2 * x + 1.2) * (1 - ss(-3.4, -1.0, x)), .3 * S)
z = neck * (1 - k) + skull * k; inside = ss(0, .03, x - back)
# --- ear (drawn at full size, set at 94%)
x, y = x / .94, y / .94
OUT = spline([(.72, 1.2), (.5, 2.35), (-.3, 3.08), (-1.35, 3.1), (-2.3, 2.45), (-2.72, 1.3), (-2.5, .05), (-1.95, -1.05), (-1.4, -1.85), (-1.05, -2.6), (-.5, -3.08), (.05, -2.85), (.28, -2.15), (.4, -1.4), (.62, -.6), (.8, .3)], True)
M = fill(OUT * .94); dd = np.full((H, W), 9.); dd[EA] = near(x[EA], y[EA], OUT)[0]; din = dd * (M > .5); dout = dd * (M <= .5)
free = ss(.75, -.35, x + .12 * y)                                                 # 0 where it joins the cheek, 1 at the free rim
plate = .12 + (.95 * ss(.7, -2.4, x) + .22) * free
dh, sh = tube([(-.62, .12, .15), (-.1, .32, .5), (.38, .85, .8), (.42, 1.7, 1), (.02, 2.5, 1.05), (-.75, 2.86, 1.05), (-1.6, 2.68, 1.05), (-2.25, 2.0, 1), (-2.42, 1.15, .95), (-2.22, .1, .85), (-1.72, -.9, .6), (-1.3, -1.6, .25)])
da, sa = tube([(-.5, -1.5, .55), (-.98, -1.12, .9), (-1.42, -.4, 1), (-1.6, .4, 1), (-1.45, 1.1, .9), (-1.02, 1.75, .6), (-.6, 2.15, .25)])
db, sb = tube([(-1.5, .75, .8), (-1.05, 1.2, .8), (-.5, 1.42, .7), (.05, 1.45, .4)])
ridge = lambda d, w: np.exp(-(d / w) ** 2)
e = plate + .46 * sh * ridge(dh, .27) + .4 * sa * ridge(da, .33) + .22 * sb * ridge(db, .24)
bowl = np.exp(-(((x + .5) / .72) ** 2 + ((y + .28) / .92) ** 2) ** 1.6); bowl2 = np.exp(-(((x + .42) / .62) ** 2 + ((y - .72) / .34) ** 2) ** 1.4)
e -= (plate + .28) * bowl * .95 + .42 * bowl2
e -= .55 * np.exp(-((x + .02) / .24) ** 2 - ((y + .12) / .3) ** 2)               # canal
e += .5 * np.exp(-(((x - .34) / .34) ** 2 + ((y + .3) / .46) ** 2) ** 1.3)          # tragus
e += .42 * np.exp(-((x + .42) / .32) ** 2 - ((y + 1.36) / .26) ** 2)              # antitragus
e -= .3 * np.exp(-((x - .08) / .17) ** 2 - ((y + 1.05) / .3) ** 2)                # notch
e += .2 * np.exp(-((x + .42) / .55) ** 2 - ((y + 2.35) / .6) ** 2)                # lobe
x, y = x * .94, y * .94
rim = np.sqrt(np.clip(1 - (1 - np.clip(din / .24, 0, 1)) ** 2, 0, 1)); blend = rim * free + ss(0, .75, din) * (1 - free)
base = z.copy(); ze = np.where(M > .5, base + e * blend, base); ze = np.where(M > .5, G(ze, .011 * S), ze)
att = np.exp(-(dout / .4) ** 2) * (1 - free) * (M <= .5); ze += .1 * att; z = ze
earmask = M
z = np.where(inside > 0, z, 0)
z -= .1 * np.exp(-(np.abs(under - 0) / .5) ** 2) * 0
# creases where neck turns
micro = .0011 * noise(.03) + .0009 * noise(.016) + .0015 * noise(.3)
zz = z + micro * (inside > 0)
gy, gx = np.gradient(zz, 1 / S); N = np.dstack([-gx, gy, np.ones_like(z)]); N /= np.linalg.norm(N, axis=2, keepdims=True)
gyS, gxS = np.gradient(G(z, .05 * S), 1 / S); NS = np.dstack([-gxS, gyS, np.ones_like(z)]); NS /= np.linalg.norm(NS, axis=2, keepdims=True)
# --- light: a window high on the left and behind him, soft shadows marched over the height field
def shadow(L, soft, n=70, reach=8.):
    vis = np.ones((H, W)); I, J = np.mgrid[0:H, 0:W].astype(np.float32); t = .03
    for i in range(n):
        t = .03 + reach * (i / n) ** 2; h = sample(z, I - L[1] * t * S, J + L[0] * t * S); vis = np.minimum(vis, ss(-soft * t - .02, soft * t + .02, z + L[2] * t - h + .03))
    return vis
n = lambda v: np.array(v) / np.linalg.norm(v)
key, fil = n([-.62, .5, .62]), n([.55, .1, .8])
sk = np.mean([shadow(n(key + np.array(o)), .1) for o in [(0, 0, 0), (.1, .06, 0), (-.08, .1, .05), (.04, -.1, .06)]], axis=0)
ao = np.ones((H, W))
for s, a in ((.12, 1.5), (.35, .85), (.9, .4), (2.2, .12)): ao *= np.exp(-a * np.clip(G(z, s * S) - z, 0, 3) / (s * 1.1 + .12))
ao = np.clip(ao, 0, 1); lam = lambda N, L: np.clip(N @ L, 0, 1); wrap = lambda N, L, w: np.clip((N @ L + w) / (1 + w), 0, 1)
blur = lambda a, s: G(a, s * S)
diff = np.dstack([wrap(NS * .6 + N * .4, key, .22) * blur(sk, .14), lam(NS * .4 + N * .6, key) * blur(sk, .035), lam(N, key) * sk])
amb = np.dstack([ao ** .42, ao ** .95, ao ** 1.25]) * (.55 + .45 * N[:, :, 1:2])
fill_ = np.dstack([wrap(N, fil, .3)] * 3) * np.dstack([ao ** .6, ao, ao ** 1.15])
light = diff * np.array([1.5, 1.4, 1.25]) + amb * (np.array([.27, .28, .32]) * (1 - .8 * G(M, .1 * S)[:, :, None]) + np.array([.36, .27, .25]) * .8 * G(M, .1 * S)[:, :, None]) + fill_ * np.array([.2, .175, .15])
mott = .5 + .5 * np.tanh(noise(1.1) * .6); fine = noise(.05)
alb = np.array([.46, .215, .118]) * (1 + .022 * fine[:, :, None] + (mott[:, :, None] - .5) * np.array([.05, .1, .12]))
red = np.clip(earmask * (.25 + .5 * ss(-1.2, -2.4, x)) , 0, 1)[:, :, None]; alb = alb * (1 - red * np.array([-.08, .14, .2]))
V = np.array([0, 0, 1.]); hf = n(key + V); spec = lam(N, hf) ** 26 * .1 * sk + lam(NS, hf) ** 7 * .055 * blur(sk, .05); hf2 = n(fil + V); spec += lam(N, hf2) ** 18 * .03 * ao
fres = (1 - N[:, :, 2]) ** 4 * .1 * ao
col = alb * light + spec[:, :, None] * np.array([1, .96, .9]) + fres[:, :, None] * np.array([1, .72, .3])
rimw = np.exp(-(np.minimum(np.where(M > .5, din, 9), np.where(M <= .5, dout, 9)) / .035) ** 2)[:, :, None]; col = col * (1 - rimw) + np.dstack([G(col[:, :, i], .03 * S) for i in range(3)]) * rimw
out = np.clip(col / (1 + np.clip(col - .7, 0, 9) * .6), 0, 1) ** (1 / 2.2)
al = np.clip((x - back) * S + .5, 0, 1)
Image.fromarray((np.dstack([out, al]) * 255).astype('u1')).save('head_skin.webp', quality=84, alpha_quality=90, method=6)
# for the hair: normal xy, light (key x shadow) and height
gy, gx = np.gradient(G(base, .12 * S), 1 / S); NB = np.dstack([-gx, gy, np.ones_like(z)]); NB /= np.linalg.norm(NB, axis=2, keepdims=True)
Image.fromarray((np.clip(np.dstack([NB[:, :, 0] * .5 + .5, NB[:, :, 1] * .5 + .5, sk * .75 + .25 * ao, M]), 0, 1) * 255).astype('u1')).resize((800, 980), Image.BOX).save('head_info.webp', quality=88, exact=True, method=6)
print(W, H)
```

What it does, in order: the outline of the back of the head and neck as a smooth curve; a skull and a neck as rounded profiles, joined under the jaw; a detailed ear (rim, folds, bowl, canal, lobe) added on top; fine skin texture; a key light from high on the left, `[-.62, .5, .62]`, with soft shadows marched across the height field, a fill light and ambient occlusion at four scales; then warm skin colour (base albedo `[.46, .215, .118]`, a redder ear) and a soft highlight.

It writes:

- `head_skin.webp`, 1700×2082, about 77 KB: the lit, bald head, with alpha as the silhouette. The face runs off the right edge, the neck off the bottom and the crown off the top.
- `head_info.webp`, 800×980, about 6 KB: red and green are the scalp normal x and y (0.5 is zero), blue is the light (shadow and occlusion), alpha is 1 on the ear. It must be saved with `exact=True`, because the colour under transparent pixels is data.

Put both into the page as `data:image/webp;base64,…` strings. Load them as textures with `NoColorSpace`, `premultiplyAlpha = false` and anisotropy 8.

**If a picture fails to load**, or the head cannot be created for any other reason, hide `#guards` and `.acts` and set `#say` to "His photo didn’t load, so the clippers are off today. You can still book below." The rest of the page carries on.

**If you cannot run the scripts**, still build the whole page and leave two clearly marked placeholders for the strings; that message then shows until the pictures are added. Do not replace the head with a simple oval; the scene depends on it.

### 6.2 Grid, guards and hairline (verbatim)

`GUARDS` holds each guard's label and the length it leaves, in centimetres. `line(x)` is the height where bare skin should end in a good fade. `HL` is the hairline polygon, `sd` the signed distance to it (positive inside).

```js
const X0 = -11.5, X1 = 8.5, Y0 = -12, Y1 = 12.5, GW = 200, GH = 245, C = .1, LMAX = 2.6;
const { min, max, abs, sqrt, sin, cos, PI, exp } = Math, cl = (v, a = 0, b = 1) => min(b, max(a, v)), ss = (a, b, v) => { v = cl((v - a) / (b - a)); return v * v * (3 - 2 * v); }, mix = (a, b, t) => a + (b - a) * t;
const GUARDS = [['Skin', .018], ['½', .15], ['1', .32], ['2', .62], ['3', .95], ['4', 1.3]];
const line = (x) => x > -1 ? mix(3.3, .7, ss(-.6, 2.7, x)) : mix(.1, 3.3, ss(-9, -1, x)); // where bare skin ends in a good fade
const HL = [[5.5, 13.5], [5.3, 8.4], [5.75, 6.4], [4.95, 4.7], [4.0, 3.7], [3.25, 2.7], [2.85, 1.3], [2.65, -.9], [1.2, -1.15], [1.12, .6], [.9, 1.6], [.62, 2.7], [-.3, 3.42], [-1.4, 3.46], [-2.62, 2.75], [-3.1, 1.3], [-2.95, 0], [-2.55, -1.1], [-2.6, -2.2], [-3.2, -3.6], [-3.9, -5], [-4.7, -6], [-5.7, -6.5], [-7.5, -6.7], [-13, -6.6], [-13, 13.5]];
const sd = (x, y) => { let d = 1e9, s = -1; for (let i = 0, j = HL.length - 1; i < HL.length; j = i++) { const [ax, ay] = HL[i], [bx, by] = HL[j], ex = bx - ax, ey = by - ay, wx = x - ax, wy = y - ay, t = cl((wx * ex + wy * ey) / (ex * ex + ey * ey)), dx = wx - ex * t, dy = wy - ey * t; d = min(d, dx * dx + dy * dy); if ((ay > y) !== (by > y) && x < (bx - ax) * (y - ay) / (by - ay) + ax) s = -s; } return s * sqrt(d); };
const GLSL = `float ss(float a, float b, float v){ return smoothstep(a, b, v); } float h1(vec2 p){ p = fract(p * vec2(123.34, 456.21)); p += dot(p, p + 45.32); return fract(p.x * p.y); } float ns(vec2 p){ vec2 i = floor(p), f = fract(p); f = f * f * (3. - 2. * f); return mix(mix(h1(i), h1(i + vec2(1, 0)), f.x), mix(h1(i + vec2(0, 1)), h1(i + vec2(1, 1)), f.x), f.y); }
uniform sampler2D cut; const vec2 O = vec2(${X0.toFixed(2)}, ${Y0.toFixed(2)}), D = vec2(${(X1 - X0).toFixed(2)}, ${(Y1 - Y0).toFixed(2)}); float len(vec2 p){ float r = texture2D(cut, (p - O) / D).r; return r * r * ${LMAX.toFixed(2)}; }`;
```

First read the maps back once: render `info.xy`, the ear mask and the skin alpha into a 400×490 target and read its pixels, so that `at(x, y)` can say whether a point is on scalp. Then the length grid, 200×245 cells of 1 mm, stored as `sqrt(length / LMAX)` in an 8-bit red texture with linear filtering:

```js
  const at = (x, y) => (cl((y - Y0) / (Y1 - Y0) * RH | 0, 0, RH - 1) * RW + cl((x - X0) / (X1 - X0) * RW | 0, 0, RW - 1)) * 4;
  // length grid
  const L = new Float32Array(GW * GH), zone = new Uint8Array(GW * GH), bytes = new Uint8Array(GW * GH), T = new THREE.DataTexture(bytes, GW, GH, THREE.RedFormat); T.minFilter = T.magFilter = THREE.LinearFilter; T.unpackAlignment = 1; let cutAny = 0;
  const X = (i) => X0 + (i + .5) * C, Y = (j) => Y0 + (j + .5) * C, push = () => { for (let k = 0; k < L.length; k++) bytes[k] = sqrt(L[k] / LMAX) * 255; T.needsUpdate = true; };
  function reset() { cutAny = 0; for (let j = 0; j < GH; j++) for (let i = 0; i < GW; i++) { const x = X(i), y = Y(j), k = j * GW + i, d = sd(x, y), b = at(x, y); zone[k] = d > .15 && buf[b + 3] > 128 && buf[b + 2] < 90 ? 1 : 0; L[k] = cl(mix(1.65, 2.35, ss(-7, 6, y)) * mix(.62, 1, ss(-.1, 1.1, d)) * mix(1, .75, ss(.6, 1.2, x) * ss(3, 1.5, y)) + .12 * sin(x * 2.1 + sin(y * 1.7)), .3, LMAX); } push(); dirty = true; }
```

### 6.3 Growing the hair (verbatim)

Roots are scattered once with a seeded generator, `seed = 7`, `seed = (seed * 1664525 + 1013904223) >>> 0`, `rnd = seed / 4294967296`. They are thicker where the scalp curves away and thin out at the hairline. `RT` is root x, y and two random numbers; `N` the normal; `Q` one more random number.

```js
  const small = matchMedia('(pointer: coarse)').matches, DEN = small ? 125 : 190, fat = small ? 1.3 : 1, RT = [], N = [], Q = [], tries = (X1 - X0) * (Y1 - Y0) * DEN * 1.6 | 0;
  for (let k = 0; k < tries; k++) { const y = Y0 + (Y1 - Y0) * k / tries, x = X0 + (X1 - X0) * rnd(), i = at(x, y); if (buf[i + 3] < 128 || buf[i + 2] > 90) continue; const d = sd(x, y), soft = x < -2.6 && y < 0 ? .5 : x > 1 ? .1 : .16; if (d < -soft * rnd() ** 1.5 || rnd() > .35 + d / soft * .6 + .3 * (soft < .2)) continue; const nx = buf[i] / 127.5 - 1, ny = buf[i + 1] / 127.5 - 1, nz = sqrt(max(.04, 1 - nx * nx - ny * ny)); if (rnd() > 1 / 1.6 / nz) continue; RT.push(x, y, rnd(), rnd()); N.push(nx, ny); Q.push(rnd()); }
  const strand = (SEG) => { const g = new THREE.InstancedBufferGeometry(), v = [], ix = []; for (let i = 0; i <= SEG; i++) { v.push(-1, i / SEG, 0, 1, i / SEG, 0); if (i < SEG) { const a = i * 2; ix.push(a, a + 1, a + 2, a + 1, a + 3, a + 2); } } g.setAttribute('position', new THREE.Float32BufferAttribute(v, 3)); g.setIndex(ix); return g; }, ia = (a, n) => new THREE.InstancedBufferAttribute(a instanceof Float32Array ? a : new Float32Array(a), n);
  const g = strand(6); g.setAttribute('root', ia(RT, 4)); g.setAttribute('nor', ia(N, 2)); g.setAttribute('q', ia(Q, 1)); g.instanceCount = Q.length;
```

Each hair is one instance of a flat ribbon with 6 segments (`position.x` = ±1 across, `position.y` = 0 to 1 along). The vertex shader reads the length at the root, bends the hair by how long it is, lights it as a strand, and fades hairs thinner than a pixel instead of letting them flicker. Uniforms: `px` = centimetres per device pixel, `fat`. The fragment shader outputs `vec4(c, a)`. It is transparent, double-sided, with no depth test or write, `renderOrder 2`.

```glsl
vec3 at(float t, float L, vec2 dir, float el, float bend, out vec3 tan){ vec3 n = vec3(nor, sqrt(max(.04, 1. - dot(nor, nor)))); vec3 d = normalize(vec3(dir, 0.) * 1.15 - n * dot(vec3(dir, 0.), n)); vec3 sd = cross(n, d); float e = el * (1. - .55 * t * ss(.1, .9, L)); tan = normalize(d * cos(e) + n * sin(e) + sd * bend * t * 2.); return n * L * sin(el) * t * (1. - .28 * t * ss(.1, .9, L)) + d * L * cos(el) * t * (1. + .3 * t) + sd * bend * L * t * t; }
  void main(){ vec2 p = root.xy; float L = len(p); L *= mix(.92 + .16 * q, .74 + .5 * q, ss(.9, 1.8, L)); float t = position.y, s = position.x;
    vec2 w = p - vec2(-3.5, 15.); vec2 dir = normalize(vec2(-.42 + .3 * ss(1., 5., p.x) * ss(7., 3., p.y), -1.) + .15 * normalize(w)); float an = (ns(p * 1.1) - .5) * (.7 + .8 * ss(1., 2., L)) + (ns(p * 5.) - .5) * .5 + (root.z - .5) * .75; dir = mat2(cos(an), sin(an), -sin(an), cos(an)) * dir;
    float el = mix(.95, .5, ss(.08, .8, L)) + (root.w - .5) * .5, bend = (fract(root.w * 17.3) - .5) * .7, edge = ss(.75, .98, length(nor)) * ss(.6, 1.6, L); el *= 1. - .85 * edge; vec3 tn; vec3 o = at(t, L, dir, el, bend, tn); o.y -= .3 * L * t * t * edge;
    float wd = .0092 * fat * (.75 + .5 * root.z) * mix(1., .35, t * t), mn = px * .5; a = min(1., wd * .5 / mn) * mix(.95, .8, t) * mix(.62, 1., ss(.03, .1, L)); wd = max(wd * .5, mn); vec2 sdv = normalize(vec2(-tn.y, tn.x) + 1e-5);
    float lit = texture2D(info, (p + o.xy * .5 - O) / D).b, over = 1. - .92 * texture2D(info, (p + o.xy - O) / D).a; vec3 l = normalize(vec3(-.62, .5, .62)), hv = normalize(l + vec3(0., 0., 1.)); float tl = dot(tn, l), th = dot(tn, hv), df = sqrt(max(0., 1. - tl * tl)), sh = sqrt(max(0., 1. - th * th));
    vec3 base = mix(vec3(.015, .0085, .0062), vec3(.062, .031, .019), root.z * root.z); float deep = mix(1., mix(.3, 1.15, ss(0., .8, t)), ss(.08, .6, L));
    c = (base * (.35 + 1.5 * df * lit) + vec3(.34, .27, .22) * pow(sh, 42.) * .55 * over * lit * (.4 + root.w) + base * pow(sh, 9.) * 1.1 * lit) * deep; float lock = ns(p * vec2(2.6, 1.1) + 9.); c *= mix(1., mix(.7, mix(1., 3., over), lock * lock + .35 * t), ss(.9, 1.7, L)); c = pow(c, vec3(1. / 2.2)); gl_Position = projectionMatrix * viewMatrix * vec4(p + o.xy + sdv * s * wd, 0., 1.); }
```

Under the hairs, the head picture is a plane whose shader darkens the scalp by hair length, so short stubble reads as shadow. `mask` is an 800×980 canvas of `ss(-.05, .4, sd(x, y))`, scaled up from 200×245; `u` is the plane's uv and `p` its position in centimetres:

```glsl
void main(){ vec4 k = texture2D(skin, u); float m = texture2D(mask, u).r * (1. - texture2D(info, u).a), L = len(p); float sh = m * (1. - exp(-(L - .01) * 3.7)); vec3 c = pow(k.rgb, vec3(2.2)); c = mix(c, c * vec3(.76, .82, .9), m * .5 * ss(.02, .09, L) + m * .14); c *= mix(vec3(1.), vec3(.06, .045, .04), sh); gl_FragColor = vec4(pow(c, vec3(1. / 2.2)), k.a); }
```

Camera: `OrthographicCamera` with near -20 and far 20. Renderer: `antialias: true, alpha: true`, so the yellow of the section shows through.

### 6.4 The clippers

A group with the blade edge at the origin, pointing up. Bodies are lofted from `[y, half-width, half-depth]` stations with rounded-square sections. The materials reuse `env()` and `show()` from 5.1:

```glsl
void main(){ vec3 m = normalize(n); if (m.z < 0.) m = -m; vec3 r = reflect(vec3(0., 0., -1.), m), e = env(r, .03); float F = .05 + .95 * pow(1. - m.z, 5.), d = max(dot(m, normalize(vec3(-.52, .62, .6))), 0.); vec3 c = mix(tint * (.35 + 1.1 * d) + e * min(F, .7), e * tint, metal); gl_FragColor = vec4(show(c), op); }
```

```js
  const navy = mat([.012, .022, .085], 0), steel = mat([.95, .95, .97], 1), dark = mat([.02, .02, .022], 0), red = mat([.45, .014, .016], 0), comb = mat([.46, .02, .02], 0, .82);
  const loft = (st, n = 40) => { const pos = [], ix = [], M = 48; st = [...Array(M + 1)].map((_, i) => { const u = i / M * (st.length - 1), k = min(st.length - 2, u | 0), f = u - k, e = f * f * (3 - 2 * f); return st[k].map((v, q) => mix(v, st[k + 1][q], q ? e : f)); }); st.forEach(([y, w, d]) => { for (let j = 0; j <= n; j++) { const t = j / n * 2 * PI, c = cos(t), s = sin(t), p = .62; pos.push(Math.sign(c) * abs(c) ** p * w, y, Math.sign(s) * abs(s) ** p * d); } }); for (let i = 0; i < M; i++) for (let j = 0; j < n; j++) { const a = i * (n + 1) + j; ix.push(a, a + 1, a + n + 1, a + 1, a + n + 2, a + n + 1); } const g = new THREE.BufferGeometry(); g.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3)); g.setIndex(ix); g.computeVertexNormals(); return g; };
  const tool = new THREE.Group(), inner = new THREE.Group(); tool.add(inner); tool.position.z = 6; scene.add(tool); const add = (geo, m, x = 0, y = 0, z = 0) => { const o = new THREE.Mesh(geo, m); o.position.set(x, y, z); o.renderOrder = 6; inner.add(o); return o; };
  add(loft([[-2.0, 1.9, .55], [-3.0, 2.0, 1.0], [-5.2, 1.72, 1.35], [-8.5, 1.5, 1.4], [-12, 1.72, 1.45], [-14.6, 1.7, 1.35], [-15.6, 1.15, .9], [-15.8, .01, .01]]), navy);
  add(loft([[-1.0, 1.96, .3], [-1.3, 2.08, .5], [-2.3, 2.1, .72], [-2.75, 2.06, .95], [-2.8, 1.9, .9]]), steel); add(loft([[-7.0, .01, .01], [-7.05, .36, .12], [-8.4, .36, .16], [-8.45, .01, .01]]), red, 0, 0, 1.4); add(loft([[-11.7, 1.76, 1.49], [-11.95, 1.79, 1.52], [-12.2, 1.77, 1.5]]), steel);
  for (const x of [-1.2, 1.2]) add(new THREE.SphereGeometry(.17, 20, 12), dark, x, -1.95, .62);
  const teeth = (n, w, tw, y0, y1, z, m, into) => { const g = new THREE.BoxGeometry(tw, y1 - y0, .14); for (let i = 0; i < n; i++) { const o = new THREE.Mesh(g, m); o.position.set(mix(-w, w, i / (n - 1)), (y0 + y1) / 2, z); o.renderOrder = 6; into.add(o); } };
  teeth(27, 1.92, .085, -1.1, 0, .1, steel, inner);
  const combs = GUARDS.map(([, g], i) => { const k = new THREE.Group(); inner.add(k); if (i) { teeth(11, 1.9, .16, -1.7, .12 + g * .35, .75, comb, k); const b = new THREE.Mesh(loft([[-1.35, 2.12, .3], [-1.5, 2.2, .38], [-2.5, 2.2, .38], [-2.65, 2.1, .3]]), comb); b.position.z = .7; b.renderOrder = 6; k.add(b); } return k; });
```

- `strand(SEG)` above is the ribbon geometry; `mat(tint, metal, opacity)` makes the material with the shader. Guard 0 has no comb; the others have longer teeth for longer lengths, and only the chosen comb is visible.
- `inner` holds the parts and sits in `tool` at z 6. `add(geometry, material, x, y, z)` adds a mesh to `inner` with `renderOrder 6`.
- A soft contact shadow under it: `PlaneGeometry(11, 22)` at (.9, -8.6, -3), a rounded box of half-size (1.5, 7.2) blurred from -1 to 1.5, colour `(.06, .02, .01)` at .5 opacity.

### 6.5 Cutting (verbatim)

`stamp` lowers every cell under the blade to the guard's length plus a little more with distance, which is what makes a real clipper blend. `lean` tilts the tool to follow the head. `stroke` fills in between pointer positions every .35 cm. `soften` is used only by the shop's cut.

```js
  function stamp(x, y, a, g0) { const c = cos(a), s = sin(a), i0 = max(0, (x - 5 - X0) / C | 0), i1 = min(GW - 1, (x + 5 - X0) / C | 0), j0 = max(0, (y - 5 - Y0) / C | 0), j1 = min(GH - 1, (y + 5 - Y0) / C | 0); let off = 0, lost = 0;
    for (let j = j0; j <= j1; j++) for (let i = i0; i <= i1; i++) { const dx = X(i) - x, dy = Y(j) - y, u = dx * c + dy * s, v = -dx * s + dy * c; if (v < -1.3 || v > 4) continue; const du = max(abs(u) - 1.2, 0); if (du > 2.8) continue; const k = j * GW + i, d = Math.hypot(du, max(v + .25, 0)), lim = g0 + .23 * d ** 1.6 + (v < -.6 ? du * (-.6 - v) * .5 : 0); if (L[k] > lim) { if (zone[k]) { off += L[k] - lim; lost = max(lost, L[k] - lim); } L[k] = lim; } }
    if (off > 0) dirty = true; if (off > .8) { cutAny += off; shed(x, y, lost, min(14, 1 + off * .12 | 0)); dirty = true; } return off; }
  const lean = (x, y) => mix(-.62, .3, ss(-9.5, 4, x)) * mix(1, .8, ss(0, 8, y));
  function stroke(x, y, g0) { const a = lean(x, y), n = last ? max(1, Math.ceil(Math.hypot(x - last.x, y - last.y) / .35)) : 1; let o = 0; for (let i = 1; i <= n; i++) o += stamp(last ? mix(last.x, x, i / n) : x, last ? mix(last.y, y, i / n) : y, a, g0); last = { x, y }; if (o > .01) push(); buzz = cl(buzz + o * .02); }

  function soften() { const M = L.slice(); for (let j = 4; j < GH - 4; j++) for (let i = 4; i < GW - 4; i++) { const k = j * GW + i; if (!zone[k]) continue; let s = 0, n = 0; for (let b = -4; b <= 4; b++) for (let a = -4; a <= 4; a++) { const q = k + b * GW + a; if (zone[q]) { s += sqrt(M[q]); n++; } } L[k] = min(M[k] * 1.6 + .02, (s / n) ** 2); } push(); dirty = true; }
```

- `shed` throws up to 14 clippings per stamp from a pool of 260: start within ±1.9 cm across, speed x `(rnd - .6) * 6`, y `3 + rnd * 5`, spin ±4.5, length .15 to 1.6 cm, width .012 to .042. They fall at 62 cm/s², slow sideways by `exp(-1.2 dt)`, and die 2 cm below the view. Each is a 3-segment curved ribbon coloured between `(.13, .09, .075)` and `(.32, .25, .21)`, `renderOrder 7`.
- `buzz` (0 to 1) rises with the hair removed and decays by `exp(-7 dt)`; it drives the sound.
- The tool follows the pointer by `1 - exp(-60 dt)` (40 in the demo), turns by `1 - exp(-10 dt)`, and slides in from 16 cm below over about a tenth of a second (`1 - exp(-14 dt)`). While cutting it shakes by ±.0175 cm and sits closer: inner scale 1 instead of 1.03, shadow x .9 instead of 1.5 and strength 1 instead of .75.

### 6.6 The shop's cut and the judge (verbatim)

The shop works down through seven passes, each stopping lower, then softens four times. The judge compares darkness, not length, because that is what the eye sees.

```js
    shop(done, onGuard, fast) { reset(); const runs = []; [[5, 1.3, 6.6], [4, .95, 5.0], [3, .62, 3.7], [2, .32, 2.5], [1, .15, 1.45], [1, .08, .75], [0, .018, 0]].forEach(([g, len, top], k) => { for (let x = 5.2, n = 0; x > -11; x -= 1.15, n++) { const e = line(cl(x, -10, 3)) + top, s = max(k ? e - 4.2 : e - 9, x > 1 ? -1.8 : -8); if (e < -7) continue; runs.push([g, x, k < 6 ? s : x > 1 ? -1.8 : -8, e, len]); } });
      if (fast) { for (const [, x, s, e, len] of runs) { last = null; for (let y = s; y <= e; y += .5) stroke(x, y, len); stroke(x, e, len); } last = null; P.forEach((p) => p.life = 0); for (let i = 0; i < 4; i++) soften(); api.guard = 0; done(); return; } job = { runs, i: 0, t: 0, done, onGuard }; },
// what the eye sees is how dark each patch is, so lines are measured in darkness, not length
    judge() { let lo = 0, lon = 0, hi = 0, hin = 0, bad = 0, bn = 0; const f = (k) => 1 - exp(-4 * L[k]); for (let j = 6; j < GH - 12; j++) for (let i = 6; i < GW - 6; i++) { const k = j * GW + i; if (!zone[k] || !zone[k + 3 * GW] || !zone[k - 3 * GW] || !zone[k - 3] || !zone[k + 3]) continue; const u = Y(j) - line(X(i)); if (u < -.4) { lon++; lo += L[k] < .16 ? 1 : 0; } else if (u > 5.6) { hin++; hi += L[k] > .7 ? 1 : 0; } if (u > -2 && u < 6) { bn++; const v = f(k + 3 * GW) - f(k - 3 * GW), h = abs(f(k + 3) - f(k - 3)); bad += ss(.16, .34, max(v, h)) + (v < -.08 ? 1 : 0); } }
      const low = lo / lon, high = hi / hin, lines = bad / bn, blend = cl(1 - lines * 3.6); return { score: Math.round(100 * (.3 * low + .2 * high + .5 * blend * min(1, .1 + low) * (.2 + .8 * high))), low, high, lines }; },
```

In the animated version the tool runs up each stroke at 78 cm/s, one stroke straight after another. The pressed guard changes with each pass, and the four `soften` steps are spread over 16 frames at the end.

### 6.7 Framing (verbatim)

`head.size(w, h, view)` sets the camera from the height `vh`, the top and the right edge, in centimetres. On wide screens he stands on the right and the text on the left; on tall ones he fills the space above the panel.

```js
const fit = () => { const w = sec.clientWidth, h = sec.clientHeight; if (matchMedia('(max-width: 599px), (max-aspect-ratio: 120/100)').matches) { const free = h - $('side').offsetHeight, tall = Math.min(19.4, Math.max(14.6 * free / w, 15.8)), vh = tall * h / free; head.size(w, h, { vh, top: tall - 8.8, right: tall * w / free > 15.5 ? 6.4 : 4.6 }); } else head.size(w, h, { vh: 17.6, top: 10.1, right: Math.min(6.3, .56 * 17.6 * w / h - 9) }); };
```

`head.size` also applies the head's pixel ratio, `head.dpr` (section 10), and updates the `px` uniform. Call `fit` at the start, on resize, when the quality level changes, and from a `ResizeObserver` on `#side`.

## 7. Interactions

### 7.1 Pointer and touch in the cut

- Convert client coordinates to centimetres with the camera's edges. `onHead(x, y)` is true on the picture's alpha, or anywhere right of x = 8.
- **Mouse**: moving over the head shows the clippers and hides the cursor; pressing on the head and dragging cuts. Use `getCoalescedEvents()` while cutting so fast strokes have no gaps. Leaving the head puts the clippers away.
- **Touch**: a touch that starts on the head cuts and never scrolls the page (`touchstart` is non-passive and calls `preventDefault` there); one that starts on the wall scrolls. The blade sits 46px above the finger so you can see it, shrinking to 0 as the finger gets within 110px of the panel. Lifting the finger puts the clippers away.
- Input is ignored while the shop's cut is running, except "Start again", which stops it.

### 7.2 Buttons and lines

- Choosing a guard presses its button and swaps the comb.
- "How did I do?": if `cutAny` (the total length removed, summed over cells) is 60 or less, "You haven’t cut anything yet. He’s being very patient." Otherwise:

```js
const verdict = (r) => r.score >= 88 ? `${r.score} out of 100. That’s a fade. There’s a spare chair on Saturdays if you want it.` : r.low < .93 ? `${r.score} out of 100. Still long around the ears and neck. Take the skin and ½ guards to the bottom.` : r.high < .75 ? `${r.score} out of 100. You went a bit high. Leave the top alone next time, he liked it.` : `${r.score} out of 100. I can see where one guard stops and the next starts. Go over the lines with the guard in between.`;
```

- "Watch us do it": "Start long, then drop a guard and stop a little lower each time. That’s all a fade is." When it ends, guard 0 is pressed and the line is "{score} out of 100. We’ve had years of practice. Start again and see how close you get."
- "Start again" grows the hair back, presses guard 1 and restores the first line.
- "Sound on" creates an `AudioContext` with a sawtooth at 118 Hz → low-pass at 900 Hz → gain 0. Each frame, with time constant .03: gain `.05 + .03 * buzz` while cutting and 0 otherwise, frequency `118 - 22 * buzz`. The button then reads "Sound off", and pressing it closes the context.

### 7.3 Booking (data verbatim)

```js
const CUTS = [['Skin fade', 45, 45], ['Scissor cut', 60, 55], ['Hot towel shave', 40, 40], ['Beard', 20, 25], ['Kids', 30, 30]], MEN = [['Dee', 'tells ghost stories'], ['Marcus', 'only true ones, he says'], ['Sol', 'finishes everyone else’s']], ny = (d, o) => new Intl.DateTimeFormat('en-US', { timeZone: 'America/New_York', ...o }).format(d);
const DAYS = []; for (let i = 1; DAYS.length < 5; i++) { const d = new Date(Date.now() + i * 864e5), w = ny(d, { weekday: 'short' }); if (w !== 'Sun' && w !== 'Mon' && ny(d, { month: 'numeric', day: 'numeric' }) !== '12/25' && ny(d, { month: 'numeric', day: 'numeric' }) !== '1/1') DAYS.push([w, ny(d, { day: 'numeric' }), ny(d, { weekday: 'long', month: 'long', day: 'numeric' }), ny(d, { weekday: 'long' })]); }
const TIMES = ['9:00', '10:30', '12:00', '14:15', '16:00'], C = [0, 0, 0, 1], full = (b, d, t) => (b * 5 + d * 3 + t * 7) % 4 === 3, made = [[], [], [], []];
```

- `CUTS` is name, minutes, price. `MEN` is name and remark. `DAYS` are the next five open days from tomorrow, in Brooklyn time: no Sunday, Monday, 25 December or 1 January. `C` is the current choice (fade, Dee, first day, 10:30). `full(barber, day, time)` marks taken times.
- Every choice redraws the sentence, the cost and the pressed states, and disables taken times. If the chosen time is taken, it moves to the first free one.
- "Book this chair" swaps the button for `#ok` and focuses it: "**That’s yours, {weekday, month day}.** {barber} will save you a story. This is a sample shop, so nothing was really booked." with a plain button "Change it", which goes back and focuses "Book this chair".
- In-page links use `scrollIntoView`, smooth unless reduced motion is on; `#` goes to the top.

## 8. Motion summary

- There is no loader and no entrance animation. The pole draws as soon as the font is ready.
- Scroll is smoothed only for the pole's camera (`1 - exp(-14 dt)`); the page itself scrolls natively.
- The pole turns `1 / PITCH` of a turn per unit of camera travel, so the red stripe stays put on screen while the text runs along it.
- CSS motion is limited to the striped band, the guard combs, and the hint's fade.

## 9. Responsive behaviour

**`(max-width: 599px), (max-aspect-ratio: 120/100)`**

- Body text 16px. The nav spans the top with its links at both ends, padding 14px 18px.
- `#hud` becomes a solid navy bar with cream text, 15px, top-aligned, padding `14px 18px calc(14px + env(safe-area-inset-bottom))`; paragraphs at most 10.5em.
- `#side` becomes a full-width panel at the bottom in `#f2c14b`, padding 16px 18px 14px, gap 10px; h2 `clamp(38px, 11.5vw, 84px)`; `#say` has no max-width. Guard buttons are 76px high with 52px combs and share the full width; the main button is 48px high.
- `h2` is `clamp(50px, 15vw, 116px)`. `#book` padding is 64px 18px 72px and `#visit` starts at 72px with 18px sides. The grid is one column with gap 48px, and the sentence comes after the choices and is not sticky.
- Rows: padding 13px 12px, pulled out 12px each side, columns `1fr 5.6em 2.8em` (barbers `5.2em 1fr`), names 21px. Chips are in three columns. The list is 17px with gap 10px 20px. The last line has a 64px top margin.

**Short screens**

- `(max-width: 599px) and (max-height: 700px)`: h2 in the panel 34px, guards 64px, combs 40px.
- `(min-width: 600px) and (min-aspect-ratio: 120/100) and (max-height: 720px)`: h2 in the panel 64px, gap 14px, bottom 22px, guards 84px, combs 58px, `#say` min-height 2.9em.

**A phone on its side: `(max-height: 520px) and (min-aspect-ratio: 120/100)`**

- `#hud` padding 14px 24px at 14px; nav padding 12px 24px.
- `#cut` min-height 300px. `#side`: left 24px, bottom 14px, gap 8px, 46vw wide; h2 `clamp(30px, 11vh, 44px)`; `#say` 14px, line-height 1.35, min-height 2.7em, max-width 42vw; guards 62px high at 15px with 38px combs; actions 14px, gap 4px 12px; main button 42px high with 16px sides, plain buttons 38px.
- Every other h2 is 46px. `#book` padding 56px 24px, `#visit` 56px 24px 28px, grid gap 36px.

**`(hover: none)`**: the nav links get 10px of extra touch area above and below (padding 10px 0, margin -10px 0).

**The pole** uses its tall layout when the window is narrower than .85 of its height: the pole is `min(.56 W, .36 H)` wide instead of `min(.335 W, .6 H)`, the pole's cap starts 27% of the way down the screen, and "Fade & Fable" is painted as one line across the wall above it.

**No WebGL** (`body.nogl`, set when creating the pole's renderer throws): hide `#gl`, `#hd`, `#guards` and `.acts`. Show `#still` fixed and full screen (`object-fit: cover`); it is a 1440×900 JPEG of the page's own first screen, without the nav and hint text, which you can take once the page works. `#run` is 120vh, `#cut` is auto height with 96px vertical padding, and `#side` is static. `#say` reads "Cutting his hair needs 3D graphics, which this browser has turned off. You can still book a chair below."

## 10. Performance

- **Quality governor.** The pole and the head each have their own. Both start at a pixel ratio of `min(devicePixelRatio, 2)`, and their levels are the ratios `[0.75, 1, 1.25, 1.5, 1.75, 2]` not above that (.75 and 1 are always included). The pole's counts frames only while the pole is being drawn and the head is not being created; the head's counts only frames that follow one it actually drew.
  - Measure the real time between frames. Skip the first 30 frames, any frame over 150 ms, and 12 frames after each change of level. Judge the average of every 40 frames.
  - Over 20.5 ms: go down one level, and rule out the level that was too slow and any above it, apart from the one second chance below.
  - Under 12.5 ms a level may go back up, but only to one that has not been too slow. Since this page starts at the top level, in practice this never happens.
  - Second chance: stutter while the page loads can cost a level the device could really hold, and on a 60 Hz screen the average never gets under 12.5 ms. So after four averages in a row under 17.6 ms, go up one level, never above the starting one. Each level gets this once; if it is too slow again, it stays ruled out.
  - Phones locked to 30 fps to save battery: if two steps down in a row each fail to make frames more than 7% shorter, and the average is between 30 and 36 ms, go back to the starting level and stop adjusting.
  - `?q=N` in the address holds level N (0 is the lowest; higher numbers are capped at the top level) and turns the governor off.
- The pole's loop returns early once `scrollY` is past `#run`, so it stops drawing when covered. Its time step is capped at .033 s.
- The head is created only when the section comes within 250% of the viewport (`IntersectionObserver` with `rootMargin: '250% 0px'`), and it updates only while the section is on screen.
- The head renders on demand: only when something changed (`dirty`) or clippings are in the air. A still head costs nothing.
- All hairs are one instanced draw call. Candidate roots are `area * density * 1.6`: density 190 per cm² with a fine pointer (148,960 candidates) and 125 with a coarse one (98,000), where hairs are 1.3 times as thick.
- The length grid is small (200×245 bytes) and uploaded only when cut.
- Text strips use mipmaps, maximum anisotropy and explicit gradients (`textureGrad`), so they stay sharp at the pole's edges and never shimmer.
- For debugging the reference sets `window.READY` after the first pole frame, `window.HEAD`, `window.T` and `window.DONE`.

## 11. Accessibility and honesty

- Both canvases are `aria-hidden`. The story and the menu are in the page as hidden text, along with the h1, so nothing on the pole is only a picture.
- `#say` and the booking sentence are `aria-live="polite"`. Guards, rows, chips and the sound button use `aria-pressed`. Groups are fieldsets with legends. Focus moves to the confirmation and back.
- Cutting needs a pointer. Keyboard users can choose guards, run "Watch us do it", ask for a score and book.
- `prefers-reduced-motion: reduce`: the band and comb transitions stop, the camera follows the scroll exactly, the mouse does not move the camera, the pole settles almost at once, "Watch us do it" shows the finished cut immediately, and links jump instead of scrolling. Dragging and cutting still work.
- Sound is off until asked for.
- Honesty: "Fade & Fable is a sample shop made by Emp0." and "This is a sample shop, so nothing was really booked." stay. Nothing is sent anywhere.

## 12. Acceptance checklist

1. The first screen shows a chrome dome and glass pole on yellow painted brick, "Fade" in navy on the left and "Fable" in red on the right, painted into the mortar lines, with the pole's shadow falling to the right.
2. "A man" runs along the red stripe across the middle of the glass, with letters that curve and foreshorten at the edges.
3. The dome reflects a blue sky, a row of buildings, a sun and a bright vertical streak, and its rim picks up the yellow wall.
4. Scrolling carries you down the pole while the red stripe stays in front of you and the whole story can be read: "A man came in for a trim in 1962. He’s still in the chair. …"
5. The navy stripe carries the menu with prices and repeats.
6. Dragging spins the pole with momentum and a slight blur, and it always comes to rest on the story.
7. The bottom cap and bracket appear before the cut section slides over.
8. The head is a believable, softly lit profile with a detailed ear and a full head of dark hair with a clean hairline round the ear.
9. Guards change the comb on the clippers. Cutting with 4 leaves long hair and with Skin leaves bare scalp, clippings fall, and hair never grows back except with "Start again".
10. "How did I do?" scores a bad cut low with a useful hint, and says he is being very patient if you have not started.
11. "Watch us do it" cuts through the guards from 4 to Skin and ends with a smooth fade and a high score.
12. On a phone, dragging on the head cuts without scrolling, the blade is visible above the finger, and dragging on the wall scrolls.
13. On a slow device the picture gets a little softer and the motion stays smooth; it does not switch back and forth. `?q=0` shows the lowest level.
14. The booking sentence rewrites itself with each choice, taken times are struck through, and booking shows the confirmation with the demo notice.
15. At 390px wide nothing overflows: the name is one painted line above the pole, and the guards fit in one row.
16. With WebGL off, the still picture shows and booking works.
