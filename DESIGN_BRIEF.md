# Hyperbolt — Design Brief & Single-Page Visual Specification

Premium digital agency site. Visual language: **3D liquid chrome-gold** (matching the hero object) + **glassmorphism** (frosted translucent panels) + **selective skeuomorphism** (tactile shadows, beveled edges). Black canvas, thin uppercase type, minimal.

> Companion machine-readable spec: [`hyperbolt.spec.json`](hyperbolt.spec.json)
> Reference hero implementation: [`index.html`](index.html)

---

## 0 · Global System

### 0.1 Design tokens (CSS variables)

```css
:root{
  /* base */
  --bg:                 #000000;
  --vignette:           radial-gradient(circle at 62% 42%, rgba(255,255,255,0.02), transparent 70%);

  /* accent — chrome-gold */
  --accent-gradient:    linear-gradient(135deg, #D6A24A 0%, #F7D785 55%, #B08A3A 100%);
  --accent-gold:        #D6A24A;
  --accent-gold-light:  #F7D785;
  --accent-gold-dark:   #B08A3A;
  --accent-glow:        rgba(247,215,133,0.35);

  /* glass */
  --glass-bg:           rgba(255,255,255,0.04);
  --glass-bg-strong:    rgba(255,255,255,0.06);
  --glass-border:       rgba(255,255,255,0.06);
  --glass-border-hi:    rgba(255,255,255,0.16);
  --glass-blur:         14px;

  /* text */
  --text:               rgba(230,230,230,0.90);   /* #E6E6E6 @90% */
  --text-dim:           rgba(230,230,230,0.60);
  --text-headline:      rgba(255,255,255,0.98);

  /* shape + depth */
  --radius:             12px;
  --radius-pill:        40px;
  --shadow-card:        0 18px 40px rgba(0,0,0,0.50);
  --shadow-lift:        0 28px 60px rgba(0,0,0,0.55);
  --bevel-top:          inset 0 1px 0 rgba(255,255,255,0.10);
  --bevel-bottom:       inset 0 -1px 0 rgba(0,0,0,0.35);
  --inner-press:        inset 0 2px 6px rgba(0,0,0,0.45);

  /* motion */
  --ease:               cubic-bezier(.22,.9,.3,1);
  --dur-fast:           200ms;
  --dur-mid:            400ms;
  --dur-slow:           600ms;
  --stagger:            80ms;   /* 40–90ms range */

  /* type */
  --font-body:          "Inter", system-ui, -apple-system, "Segoe UI", sans-serif;
  --font-head:          "Playfair Display", Georgia, serif;
}

/* High-contrast / accessibility overrides */
@media (prefers-contrast: more){
  :root{
    --glass-bg:      rgba(18,18,18,0.92);
    --glass-border:  rgba(255,255,255,0.28);
    --text:          #FFFFFF;
    --glass-blur:    6px;
  }
}
```

### 0.2 Type scale

| Role | Family | Weight | Size D / T / M | Tracking | Line-height | Case |
|---|---|---|---|---|---|---|
| Hero headline | Playfair Display | 300 | 96 / 64 / 40 px | 0.24em | 0.95 | UPPER |
| Section title | Playfair Display | 300 | 48 / 40 / 30 px | 0.20em | 1.05 | UPPER |
| Eyebrow / label | Inter | 400 | 13 px | 0.32em | 1 | UPPER |
| Card title | Inter | 600 | 20 / 20 / 18 px | 0.02em | 1.2 | Title |
| Body | Inter | 300–400 | 15 / 15 / 14 px | 0 | 1.7 | Sentence |
| Micro / role | Inter | 500 | 12 px | 0.14em | 1.3 | Small caps |
| Button | Inter | 500 | 12 px | 0.18em | 1 | UPPER |

Body text color `var(--text)`; headlines `var(--text-headline)`; labels/roles use `--accent-gold`.

### 0.3 Grid & breakpoints

| Breakpoint | Viewport | Columns | Content max | Side margin | Gutter |
|---|---|---|---|---|---|
| Desktop (design) | 1440 (hero 1440×760) | 12 | 1200 | 120 | 24 |
| Laptop | 1024 | 12 | 928 | 48 | 24 |
| Tablet | 768 | 8 | 688 | 40 | 20 |
| Mobile | 480 | 4 | 400 | 20 | 16 |

### 0.4 Motion system

- Default easing `--ease` = `cubic-bezier(.22,.9,.3,1)`. Durations 200–600ms. Stagger 40–90ms (default 80).
- Entrances: opacity 0→1 + translateY 16px. Hovers: transform + border/glow only (no layout shift).
- **`prefers-reduced-motion: reduce`** → disable parallax, morph, particles, streaks; keep single 200ms opacity fades; static 3D PNG only.
- Scroll reveals via `IntersectionObserver` (threshold 0.2), `unobserve` after fire.

### 0.5 Layer stack (z-order, low→high)

`background (bg + vignette)` → `3D-object (WebGL canvas / PNG)` → `frosted panels` → `text` → `logo / nav` → `modals / lightbox`.

### 0.6 Accessibility

- Text on glass ≥ **4.5:1**. Where a panel over the 3D object can't guarantee it, add a local scrim `linear-gradient(90deg, rgba(0,0,0,.55), transparent)` behind text.
- No `blur > 18px` behind small text; small text panels capped at 14px blur.
- All interactive elements: visible `:focus-visible` ring `2px var(--accent-gold-light)`, offset 3px.
- Provide non-WebGL fallback (baked PNG) and high-contrast token set (§0.1).

---

## 1 · Hero — “A DIFFERENT CREATIVE APPROACH”

**Purpose:** Instant brand statement; showcase the liquid-metal craft.

| | Desktop 1440 | Tablet 768 | Mobile 480 |
|---|---|---|---|
| Layout | Top-left logo + nav; headline in left column; 3D object center-right, overlaps headline right edge | Headline full-width top; object below, right-bleed | Headline stacked; object behind headline at 40% opacity or below |
| Headline | 96px | 64px | 40px |
| Nav | inline links + CONTACT pill (right) | hamburger | hamburger |
| 3D object | `translateX(12%) rotateY(-8deg) scale(1.05)` | `translateX(20%) scale(1)` | centered, `scale(.9)` |

**Content**
- Logo: liquid-metal monogram **48×48** (`hyperbolt-monogram.svg`, PNG 48/96).
- Nav: `WORK · ABOUT · SERVICES · STUDIO` + `CONTACT ↗` ghost pill.
- Eyebrow: `HYPERBOLT DIGITAL AGENCY` (gold).
- Headline (3 lines): `A DIFFERENT / CREATIVE / APPROACH` — `#FFFFFF` @98%, line-height 0.95.
- Sub: “We blend strategy, design, and technology to craft digital experiences that drive meaningful impact.”
- CTA: `VIEW OUR WORK →` (ghost, beveled). Secondary: `START A PROJECT`.
- Right rail tags: `DIGITAL PRODUCTS · BRANDING · WEB EXPERIENCES · MOTION & 3D` + vertical hairline.

**3D object:** chrome-gold liquid sculpture. `hero-object.glb` (morph targets: `idle`, `ripple`) + baked `hero-object@1x.png` **1200×800** / `@2x` 2400×1600 (alpha) + `hero-object-normal.png`, `hero-object-roughness.png` (2048²). Live render matches [`index.html`](index.html) raymarched shader; PNG is the fallback.

**Background:** `--bg` + `--vignette`.

**Motion timeline**

| # | Trigger | Property | From→To | Dur | Ease | Delay |
|---|---|---|---|---|---|---|
| 1 | load | object opacity + scale | 0→1, 0.98→1 | 700ms | --ease | 120ms |
| 2 | load | headline lines | y16→0, o0→1 | 500ms | --ease | 0/80/160ms |
| 3 | pointermove | object translate | ±18px X / ±12px Y | rAF, 80ms smoothing | linear | — |
| 4 | hover object | ripple morph + gloss | infl 0→1, roughness .2→.12, sat +10% | 200ms | power2.out | — |
| 5 | idle | breathing morph | infl0 sine ±0.5 | loop ~3.3s | sine | — |

**Notes:** Parallax + morph gated by reduced-motion. CTA = beveled ghost (§7.2). Keep headline right edge over the object's *darker* flank; scrim only if contrast dips.

---

## 2 · Services — three frosted cards with 3D chips

**Purpose:** Communicate capabilities; first glass surfaces.

| | Desktop | Tablet | Mobile |
|---|---|---|---|
| Layout | 3 equal cols, gap 24, cards min-h 260 | 2 cols (3rd wraps) | 1 col stacked |
| Card | glass panel, radius 12, pad 28 | same | pad 20 |

**Card content:** chrome-gold 3D **chip** (droplet / mini-ribbon / sphere) 56×56 left of title · title 20px semibold · description 14px · optional `→` on hover.

**Skeuomorphic:** inner shadow `inset 0 1px 0 rgba(255,255,255,.08), inset 0 -1px 0 rgba(0,0,0,.35)`; pressed state `translateY(2px)` + reduced shadow.

**Motion**

| Trigger | Property | Value | Dur | Ease | Stagger |
|---|---|---|---|---|---|
| scroll in | opacity + y | 0→1, 16→0 | 500ms | --ease | 80ms per card |
| hover | lift + border | `translateY(-8px)`, border→`--glass-border-hi` | 200ms | --ease | — |
| hover | chip rotate | `rotateY(12deg)` | 300ms | --ease | — |
| active | press | `translateY(2px)`, shadow↓ | 120ms | --ease | — |

**Assets:** `chip-droplet.(glb|png)`, `chip-ribbon.(glb|png)`, `chip-sphere.(glb|png)` — 256² @1x / 512² @2x, alpha.

---

## 3 · Case Studies — alternating split bands + gallery

**Purpose:** Proof of work.

| | Desktop | Tablet | Mobile |
|---|---|---|---|
| Layout | Alternating bands: row A = text-left / grid-right; row B inverted | text over 1-col grid | text then stacked images |
| Grid | 2×2 frosted frames, gap 20 | 2×1 | 1 col |

**Frames:** frosted, **thin chrome gradient border** (`--accent-gradient` via 1px masked ring), `--shadow-card`. Images = product mockups with 3D overlays (`work/aurum-01.png`… frame 560×360 @2x).

**Content sample**
- `AURUM` — Fintech rebrand & app. *“A gold-standard identity and a product to match.”*
- `LUMEN` — Real-time 3D product configurator.
- `VANTAGE` — Editorial platform & design system.
- CTA per band: `SEE THE CASE STUDY →`.

**Motion**

| Trigger | Property | Value | Dur | Ease |
|---|---|---|---|---|
| scroll in | band text + frames | y24→0, o0→1, stagger 80ms | 600ms | --ease |
| hover frame | 3D tilt + scale | `rotateX/Y ≤8deg`, `scale(1.03)` | 300ms | --ease |
| hover frame | specular streak | animated gradient mask sweep | 600ms | --ease |
| click frame | lightbox | backdrop `rgba(0,0,0,.5)`+blur 10px, gallery slide-up 24px | 400ms | --ease |

**Notes:** Tilt driven by pointer position (mapped to rotX/rotY), reset on leave. Lightbox traps focus, `Esc` closes, respects reduced-motion (fade only).

---

## 4 · About / Method — translucent timeline

**Purpose:** Explain process; add tactile skeuomorphic controls.

| | Desktop | Tablet | Mobile |
|---|---|---|---|
| Layout | Centered frosted card (max 880) with 3D “orbit” timeline; 4 process nodes on a connecting line | same, narrower | vertical timeline |

**Visuals:** metallic orbiting dots around a center; **skeuomorphic dial knob** (beveled, 3D shadow) + toggle to switch Process steps (`Discover · Design · Build · Launch`).

**Dial knob styling:** circular 64px, `background: radial-gradient(circle at 35% 30%, #3a3a3a, #0c0c0c)`, `box-shadow: var(--bevel-top), var(--bevel-bottom), 0 8px 20px rgba(0,0,0,.6)`; indicator = 2px gold tick; rotates in 45° steps.

**Motion**

| Trigger | Property | Value | Dur | Ease |
|---|---|---|---|---|
| scroll in | nodes pulse | scale 1→1.15→1, glow | 400ms | --ease |
| scroll in | line draw | `stroke-dashoffset` L→0 | 600ms | --ease |
| toggle | step change | crossfade copy + knob rotate 45° | 300ms | --ease |
| idle | orbit dots | rotate 360° | loop 24s linear | linear |

**Assets:** `orbit-dot.png` 64², `timeline-line.svg`, `knob-metal.png` 128².

---

## 5 · Team / Contact — floating profile cards + glass modal

**Purpose:** Humanize studio; drive contact.

| | Desktop | Tablet | Mobile |
|---|---|---|---|
| Layout | Row of 3–4 profile badges + right/side Contact CTA | 2 per row | 1 per row |

**Profile badge:** circular photo (96px) in frosted glass badge with **chrome rim** (`--accent-gradient` 2px ring). Name 16px medium · role 12px small-caps gold.

**Contact:** glass **modal** with form fields having inner bevel + floating labels.
- Field: `background: rgba(255,255,255,.03)`, `box-shadow: var(--inner-press)`, border `--glass-border`; label floats up on focus/fill (translateY -18px, scale .82, color gold).
- Submit = beveled solid-gold button (skeuomorphic).

**Motion**

| Trigger | Property | Value | Dur | Ease |
|---|---|---|---|---|
| scroll in | badges | y16→0, o0→1, stagger 60ms | 500ms | --ease |
| hover badge | raise + rim glow | `translateY(-6px)`, glow 10–18px `--accent-glow` | 200ms | --ease |
| open modal | scale + fade | 0.96→1, o0→1, backdrop blur 0→10px | 400ms | --ease |
| focus field | label float | y0→-18, scale 1→.82 | 200ms | --ease |

**Content sample:** Names + roles: *Creative Director, Head of Engineering, 3D Lead, Strategy Lead.* CTA: `START A PROJECT` / `BOOK AN INTRO CALL`.
**Assets:** `team/*.jpg` 192² (2x of 96), `avatar-rim.svg`.

---

## 6 · Footer — minimal frosted bar

**Purpose:** Close; navigation + social.

| | Desktop | Tablet | Mobile |
|---|---|---|---|
| Layout | Full-width frosted bar: monogram left · link columns center · social right | 2 rows | stacked, centered |

**Bar:** `backdrop-filter: blur(12px)`, `background: rgba(255,255,255,.03)`, top hairline `1px rgba(255,255,255,.06)`.
**Social icons:** tiny **polished-metal badges** (28px, radial metal gradient + bevel); hover = brief **sparkle** (rotating conic highlight 500ms).
**Ambient:** 1–2 slow drifting particles behind bar (loop 18s, `opacity 0.04–0.08`, blur 6px) — disabled on reduced-motion.

**Content:** monogram · `Work · Services · Studio · Contact` · `© 2026 Hyperbolt` · social (X, Instagram, Dribbble, LinkedIn).

**Motion**

| Trigger | Property | Value | Dur | Ease |
|---|---|---|---|---|
| scroll in | bar | o0→1, y12→0 | 400ms | --ease |
| hover social | sparkle | conic highlight sweep | 500ms | --ease |
| idle | particles | drift x/y | loop 18s | linear |

---

## 7 · Code snippets (drop-in)

### 7.1 Glassmorphic card

```css
.glass-card{
  position: relative;
  padding: 28px;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: var(--radius);
  backdrop-filter: blur(var(--glass-blur)) saturate(120%);
  -webkit-backdrop-filter: blur(var(--glass-blur)) saturate(120%);
  box-shadow:
    var(--shadow-card),
    var(--bevel-top),        /* skeuomorphic top highlight */
    var(--bevel-bottom);     /* inner bottom shadow          */
  transition:
    transform var(--dur-fast) var(--ease),
    border-color var(--dur-fast) var(--ease),
    box-shadow var(--dur-fast) var(--ease);
}
/* thin chrome-gold edge */
.glass-card::before{
  content:""; position:absolute; inset:0; padding:1px; border-radius:inherit;
  background: var(--accent-gradient);
  opacity:.35; pointer-events:none;
  -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  -webkit-mask-composite: xor; mask-composite: exclude;
}
.glass-card:hover{ transform: translateY(-8px); border-color: var(--glass-border-hi); }
.glass-card:active{ transform: translateY(2px);
  box-shadow: 0 8px 18px rgba(0,0,0,.45), var(--bevel-top); }

@media (prefers-reduced-motion: reduce){
  .glass-card, .glass-card:hover, .glass-card:active{ transition: opacity var(--dur-fast) linear; transform:none; }
}
```

### 7.2 Beveled ghost button (skeuomorphic)

```css
.btn-ghost{
  --bevel: 1.5px;
  display:inline-flex; align-items:center; gap:12px;
  padding:14px 28px; border-radius: var(--radius-pill);
  font: 500 12px/1 var(--font-body);
  letter-spacing:.18em; text-transform:uppercase; color:#fff; cursor:pointer;
  background: rgba(255,255,255,.02);
  border:1px solid rgba(255,255,255,.12);
  backdrop-filter: blur(10px); -webkit-backdrop-filter: blur(10px);
  box-shadow:
    inset 0 var(--bevel) 0 rgba(255,255,255,.14),          /* top bevel   */
    inset 0 calc(-1*var(--bevel)) 0 rgba(0,0,0,.40),        /* bottom edge */
    0 1px 0 rgba(255,255,255,.03);
  transition: transform var(--dur-fast) var(--ease),
              box-shadow var(--dur-fast) var(--ease),
              border-color var(--dur-fast) var(--ease);
}
.btn-ghost:hover{
  border-color: rgba(255,255,255,.28);
  box-shadow:
    inset 0 var(--bevel) 0 rgba(255,255,255,.22),
    inset 0 calc(-1*var(--bevel)) 0 rgba(0,0,0,.50),
    0 3px 14px rgba(0,0,0,.50);                              /* 3px drop */
}
.btn-ghost:active{ transform: translateY(1px); }
.btn-ghost:focus-visible{ outline:2px solid var(--accent-gold-light); outline-offset:3px; }

/* solid gold variant (submit / primary) */
.btn-gold{ color:#1a1204; background: var(--accent-gradient); border:none;
  box-shadow: var(--bevel-top), var(--bevel-bottom), 0 6px 18px rgba(214,162,74,.28); }
```

### 7.3 JS — parallax + hover morph + scroll reveal (pseudocode)

```js
const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches;

/* --- Cursor parallax with inertial smoothing (rAF) --- */
const MAX_X = 18, MAX_Y = 12, SMOOTH = 0.08;   // ~80ms feel
let tx=0, ty=0, cx=0, cy=0;
if (!reduce){
  addEventListener('pointermove', e => {
    tx = ((e.clientX/innerWidth)  - .5) * 2 * MAX_X;
    ty = ((e.clientY/innerHeight) - .5) * 2 * MAX_Y;
  });
  (function loop(){
    cx += (tx-cx)*SMOOTH; cy += (ty-cy)*SMOOTH;
    hero3D.style.transform =
      `translate(${cx}px,${cy}px) translateX(12%) rotateY(-8deg) scale(1.05)`;
    requestAnimationFrame(loop);
  })();
}

/* --- Hover morph (GLTF morph targets 0=idle,1=ripple) --- */
function setHover(on){
  if (reduce) return;
  animate(mesh.morphTargetInfluences, {1: on?1:0}, 200, 'power2.out');
  animate(material, {roughness: on?0.12:0.20}, 200);
}
heroHit.onpointerenter = () => setHover(true);
heroHit.onpointerleave = () => setHover(false);

/* idle breathing */
if (!reduce) (function breathe(t){
  mesh.morphTargetInfluences[0] = 0.5 + 0.5*Math.sin(t*0.0006);
  requestAnimationFrame(breathe);
})(0);

/* --- Scroll reveal, staggered --- */
const io = new IntersectionObserver((ents)=>{
  ents.forEach(en=>{
    if(!en.isIntersecting) return;
    en.target.style.transitionDelay = (en.target.dataset.i||0)*80 + 'ms';
    en.target.classList.add('in');       // .in { opacity:1; transform:none }
    io.unobserve(en.target);
  });
},{threshold:.2});
document.querySelectorAll('[data-reveal]').forEach((el,i)=>{ el.dataset.i=i%6; io.observe(el); });

/* --- Card tilt (case studies) --- */
function tilt(card, e){
  if (reduce) return;
  const r = card.getBoundingClientRect();
  const px = (e.clientX-r.left)/r.width - .5, py = (e.clientY-r.top)/r.height - .5;
  card.style.transform = `perspective(900px) rotateY(${px*8}deg) rotateX(${-py*8}deg) scale(1.03)`;
}
```

---

## 8 · Content / Microcopy

**Hero**
- Eyebrow: `HYPERBOLT DIGITAL AGENCY`
- Headline: `A DIFFERENT CREATIVE APPROACH`
- Sub: “We blend strategy, design, and technology to craft digital experiences that drive meaningful impact.”
- CTAs: `VIEW OUR WORK` · `START A PROJECT`

**Services (eyebrow `WHAT WE DO`, title `Capabilities`)**
- **Digital Products** — End-to-end product design and engineering, from research and prototypes to shipped, scalable interfaces people love to use.
- **Branding & Identity** — Distinct visual systems, logotypes, and guidelines that make ambitious brands impossible to ignore.
- **Web Experiences** — High-craft marketing sites and interactive stories built for speed, motion, and measurable conversion.
- **Motion & 3D** — Real-time WebGL, shader work, and cinematic motion that give digital products a physical, tactile presence.

**Case Studies (eyebrow `SELECTED WORK`)** — `AURUM` fintech rebrand · `LUMEN` 3D configurator · `VANTAGE` editorial platform. CTA `SEE THE CASE STUDY`.

**About (eyebrow `HOW WE WORK`, title `Our Method`)** — steps: `Discover · Design · Build · Launch`. Line: “A different approach means fewer, sharper decisions — and craft on every pixel.”

**Team (eyebrow `THE STUDIO`)** — roles: Creative Director · Head of Engineering · 3D Lead · Strategy Lead. CTA `BOOK AN INTRO CALL`.

**Footer** — “Let’s build something with weight.” · `© 2026 Hyperbolt`

---

## 9 · Assets list (export)

| Asset | Formats | Dimensions | Notes |
|---|---|---|---|
| Logo monogram | SVG + PNG | 48, 96 | liquid-metal mark |
| Hero 3D object | GLTF/GLB | — | morph targets `idle`,`ripple` |
| Hero 3D baked | PNG (alpha) | 1200×800 @1x, 2400×1600 @2x | non-WebGL fallback |
| Hero maps | PNG | 2048² | `-normal`, `-roughness` |
| Env map | HDR/EXR | 1k | WebGL reflections (optional) |
| Service chips ×3 | GLB + PNG | 256² @1x, 512² @2x | droplet / ribbon / sphere |
| Orbit + knob | PNG/SVG | 64², 128² | `orbit-dot`, `knob-metal`, `timeline-line.svg` |
| Case mockups | PNG | 560×360 @2x | `work/aurum-01`… + 3D overlays |
| Team photos | JPG | 192² | circular crop @96 display |
| UI icon sprite | SVG | — | nav, social, arrows |

**Fallbacks:** if `!('WebGL2RenderingContext' in window)` → swap `<canvas>` for baked PNG + a slow CSS `filter: brightness()` shimmer. If `backdrop-filter` unsupported → solid `rgba(20,20,20,.85)` panels.
