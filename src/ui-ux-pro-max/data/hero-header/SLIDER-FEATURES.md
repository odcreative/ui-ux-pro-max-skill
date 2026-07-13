# Hero + Header Slider Features — Reference Library

22 real production hero/header sections captured, analysed, and rebuilt (header + hero only). All 22 run on **Swiper** — a strong signal for the Turkish agency/B2B market this set is drawn from (most are Penta Yazılım builds + live corporate sites). This doc is the consolidated slider intelligence: exact configs, cross-cutting patterns, and copy-paste Swiper recipes.

- Captures: `captures/<slug>/` (desktop.jpg, hero-tall.jpg, mobile.jpg, data.json, header-hero.html)
- Rebuilds: `rebuilds/<slug>/index.html` (self-contained, working Swiper via CDN)
- Source of truth for configs below: computed from each live `el.swiper.params` at runtime.

---

## 1. Master table — hero slider config

| # | Site | Sector | Lib | Hero slides | Autoplay | Effect | Speed | Loop | Pagination | Nav arrows |
|---|------|--------|-----|-------------|----------|--------|-------|------|------------|-----------|
| 1 | kozlusan | Stove / heating | Swiper | 4 | 3000ms | slide | 1000 | no | bullets | yes |
| 2 | nurtel | Steel wire | Swiper | 5 | 5000ms | slide | 1000 | no | bullets | no |
| 3 | ikra-kuyumculuk | Luxury jewelry | Swiper | 3 | 5000ms | slide | 1000 | no | — | yes |
| 4 | teknim | Security systems | Swiper | 3 | 7000ms | slide | 1000 | no | bullets | yes |
| 5 | vabs | Precision machining | Swiper | 4 | 3000ms | slide | 1000 | no | bullets | yes |
| 6 | merkezmotor | Electric motors | Swiper | multi | off (manual) | **creative** | 3000 | no | — | — |
| 7 | mrzholding | Holding / investment | Swiper | 5 | 5000ms | **creative** | 1000 | no | bullets | yes |
| 8 | asiselektronik | Electronics | Swiper | 1–2 | 3000ms | slide | 1000 | no | bullets | yes |
| 9 | group-auto | Automotive parts | Swiper | 5 | 10000ms | slide | 1200 | no | bullets | yes |
| 10 | mskforge | Metal forging | Swiper | 1 | 7500ms | slide | 1500 | **yes** | bullets | yes |
| 11 | iabtr | Ad-industry body | Swiper | 5 | 5000ms | slide | 1500 | no | bullets | yes |
| 12 | papirusahsap | Architectural wood | Swiper | 4 | 10000ms | **creative** | custom | no | **fraction** | yes |
| 13 | beket | Industrial mfg | Swiper | ~5 | 3000ms | slide | 1000 | no | bullets | yes |
| 14 | contempocarpets | Hospitality carpets | Swiper | 3 | 5000ms | slide | 1000 | no | — | yes |
| 15 | chemplast | Industrial packaging | Swiper | 1 (banner) | off | slide | 1000 | no | — | no |
| 16 | trendbayrak | Flag manufacturer | Swiper | 3 | 3000ms | **creative** | custom | no | bullets | yes |
| 17 | wepadbol | Padel sport | Swiper | 3 | 7000ms | slide | 1000 | no | bullets | yes |
| 18 | gullseye | Terminal OS software | Swiper | 3 | 5000ms | slide | 1000 | no | bullets | yes |
| 19 | bilge | Fire-detection systems | Swiper | multi | 12000ms | slide | 1000 | no | bullets | yes |
| 20 | sarmakina | Machine manufacturer | Swiper | 5 | 3000ms | slide | 1000 | no | bullets | yes |
| 21 | dtsis | Transport-tech hardware | Swiper | 4 | 5000ms | slide | 1000 | **yes** | — | yes |
| 22 | net-components | Components / machining | Swiper | 3 | off | **fade** | 750 | **yes** | — | no |

> "multi / banner" = the runtime reported an inflated slide count because a secondary product/logo carousel is larger in area than the hero; the hero's real visible slide count (from pagination in the screenshot) is used here. Raw per-instance data is in each `data.json`.

---

## 2. Typography + brand tokens (paired with each hero)

| Site | Heading font | Body font | Heading size/weight | Accent | Header |
|------|--------------|-----------|---------------------|--------|--------|
| kozlusan | Reddit Sans | Reddit Sans | 54px / 900 | `#E3000F` red | fixed, transparent-over-hero |
| nurtel | Satoshi | Satoshi | large / 300+700 mix | `#9B9B9B` grey | fixed, transparent |
| ikra-kuyumculuk | PP Neue Montreal | PP Neue Montreal | display / light | `#FFFFFF` on navy+gold | absolute, transparent |
| teknim | League Spartan | League Spartan | large | `#CB1517` red | fixed + red announcement bar |
| vabs | Gilroy | Real Head Pro | centered display | blue (link) | fixed, light |
| merkezmotor | Roobert | Roobert | huge centered | `#E30613` red | fixed **floating pill** + search |
| mrzholding | Manrope | Manrope | large | `#1A9CDC` cyan | sticky, transparent |
| asiselektronik | Manrope | Manrope | large | white on navy | fixed, transparent |
| group-auto | — | PP Mori | outline display | `#FFFF00` yellow | fixed, white solid |
| mskforge | — | Suisse Int'l | large | `#C60F0F` red | fixed |
| iabtr | Overused Grotesk | Overused Grotesk | bold campaign | `#EE3124` red | fixed |
| papirusahsap | RL Madena (serif) | PP Neue Montreal | serif display | (neutral) | fixed, transparent |
| beket | Montserrat | Montserrat | bold | `#417DF0` blue | fixed + top bar |
| contempocarpets | Neue Haas Display | Neue Haas Display | serif-ish display | `#5D739A` slate | fixed, transparent |
| chemplast | — | Area | large | blue | fixed |
| trendbayrak | Inter | Inter | bold | `#FE2922` red | fixed |
| wepadbol | Euclid Circular A | Euclid Circular A | bold | `#75BF00` green | fixed |
| gullseye | Muli | Muli | large | `#0051E6` blue | fixed |
| bilge | Inter | Inter | large | `#F59232` orange | fixed |
| sarmakina | PP Neue Montreal | PP Neue Montreal | large | (neutral) | fixed, transparent |
| dtsis | — | Inter | large | (neutral) | fixed, transparent |
| net-components | PP Neue Montreal | PP Neue Montreal | large | `#0A85ED` blue | fixed |

**Font-hosting note:** Google Fonts covers Reddit Sans, Inter, Montserrat, Manrope, Muli. The premium grotesks used here are **not** on Google Fonts — self-host or use closest match: Satoshi/PP Neue Montreal/PP Mori → [Fontshare]; Gilroy → Poppins; Roobert → Inter/Söhne; Neue Haas → Inter Display; Euclid Circular A → Poppins; Overused Grotesk → [Fontshare]; League Spartan IS on Google Fonts.

---

## 3. Cross-cutting patterns

**Header**
- **Transparent-over-hero + fixed** is the dominant pattern (18/22). Header sits on the hero photo with no background, then swaps to a white/solid sticky bar on scroll (`.is-fixed` state). This is the single most reused move in the set.
- **Logo left, actions right** universal. Right cluster = language switch (TR/EN, often with flag) + search icon + hamburger/"Menu" label. Turkish B2B convention: always expose a language toggle.
- **Two premium variants:** merkezmotor's **floating pill header with an inline search bar** (e-commerce-flavored), and the classic corporate full-width bar (mrzholding, group-auto).
- Mega-menu / dropdown carets on multi-division corporates (mrzholding, group-auto, dtsis product list).

**Hero**
- **Full-bleed image/video slider** is the default hero. Dark photographic backgrounds + a scrim/gradient overlay so light headings stay legible (nurtel, ikra, mrzholding, papirusahsap, mskforge).
- **Content anchored bottom-left**, controls bottom-right — the most common layout (nurtel, mrzholding, contempocarpets, dtsis). merkezmotor & vabs are the centered-hero exceptions.
- **Heading = light/regular line + heavy line** contrast (nurtel "DENEYİM & / **KALİTENİN** ADRESİ", merkezmotor "Elektrik Motorunda / **Gücü Keşfedin**").
- **Scroll hint** ("Kaydır ve Keşfet", vertical tick) on the more designed ones (merkezmotor).

**Slider mechanics**
- `slidesPerView: 1`, `speed ~1000ms`, `slide` effect = the safe default (14/22).
- **Autoplay range 3000–12000ms.** Fast (3000) for punchy product rotations (kozlusan, vabs, beket, sarmakina, trendbayrak); slow (7000–12000) for cinematic/editorial (teknim, group-auto, papirusahsap, bilge).
- **`effect: 'creative'`** (custom translate+opacity transforms) is the "premium" tell — merkezmotor, mrzholding, papirusahsap, trendbayrak. `effect: 'fade'` for the quietest (net-components).
- **Pagination:** bullets is standard; **fraction** ("1 / 4") reads more editorial (papirusahsap); luxury/minimal heroes drop pagination and keep only arrows (ikra, contempocarpets).
- **Loop + no autoplay + fade** = the calm, controlled feel (net-components). **Loop + autoplay** for endless product reels (mskforge, dtsis).
- Several enable **image parallax** inside slides (nurtel) for depth on pan.

---

## 4. Swiper recipes (copy-paste, Swiper 11)

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.css">
<script src="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.js"></script>
```

**A. Corporate default** (nurtel/kozlusan/sarmakina) — full-bleed, autoplay, bullets:
```js
new Swiper('.hero-swiper', {
  loop: false, speed: 1000, slidesPerView: 1,
  autoplay: { delay: 5000, disableOnInteraction: false },
  pagination: { el: '.swiper-pagination', clickable: true },
  navigation: { nextEl: '.hero-next', prevEl: '.hero-prev' },
  parallax: true,
});
```

**B. Premium creative** (mrzholding/merkezmotor) — translate + fade transform:
```js
new Swiper('.hero-swiper', {
  effect: 'creative', speed: 1000,
  creativeEffect: {
    prev: { translate: ['-20%', 0, -1], opacity: 0 },
    next: { translate: ['100%', 0, 0], opacity: 1 },
  },
  autoplay: { delay: 5000, disableOnInteraction: false },
  pagination: { el: '.swiper-pagination', clickable: true },
});
```

**C. Editorial fraction** (papirusahsap) — slow, cinematic, "1 / 4":
```js
new Swiper('.hero-swiper', {
  effect: 'fade', fadeEffect: { crossFade: true }, speed: 1200,
  autoplay: { delay: 10000, disableOnInteraction: false },
  pagination: { el: '.swiper-pagination', type: 'fraction' },
  navigation: { nextEl: '.hero-next', prevEl: '.hero-prev' },
});
```

**D. Calm fade loop, no autoplay** (net-components):
```js
new Swiper('.hero-swiper', {
  effect: 'fade', fadeEffect: { crossFade: true },
  loop: true, speed: 750,
});
```

**Always add** for accessibility (all recipes):
```js
// respect reduced motion
if (matchMedia('(prefers-reduced-motion: reduce)').matches) {
  swiper.autoplay?.stop();
}
```

---

## 5. What to steal (per style bucket)

- **Dark cinematic B2B** → nurtel, mrzholding, mskforge, papirusahsap: full-bleed dark photo + gradient scrim + light bottom-left heading + creative/slow autoplay.
- **Luxury minimal** → ikra, contempocarpets: navy/neutral, serif or fine grotesk display, arrows only (no bullets), lots of negative space.
- **E-commerce / product-forward** → merkezmotor, group-auto: floating pill header w/ search, giant centered type, high-contrast accent, creative transitions.
- **Corporate trust** → teknim, gullseye, bilge, dtsis: announcement bar, blue/red accent, bullet pagination, clear CTA pill, dense mega-nav.
- **Bright / energetic** → wepadbol (green, outdoor), trendbayrak (red, motion): saturated accent, fast autoplay.

---

## 6. Accessibility caveats observed (fix in rebuilds)

- Autoplay sliders rarely honour `prefers-reduced-motion` — the rebuilds add it.
- Icon-only header actions (search/lang/hamburger) often lack `aria-label` — rebuilds add labels.
- Low-contrast grey heading over busy photo (nurtel `#9B9B9B`) risks < 4.5:1 — rebuilds add scrim.
- Pagination bullets are small tap targets on mobile — rebuilds enforce ≥44px hit area.

*Generated for the ui-ux-pro-max `reference` domain. Each rebuild is a standalone, working reference in `rebuilds/`.*

## 7. Cevikbas addition (light industrial hero — #23)

**Pattern bucket: "Light soft-gradient machine hero"** — the inverse of the dark cinematic B2B bucket.

- Hero bg is LIGHT (`#F8F9FB`) with huge blurred radial blobs (`#CAD6EA` → white) instead of a photo scrim.
- The machine photo is a normal `<img>` melted into the bg with a CSS mask — no PNG cut-out needed:
```css
.hero-photo{
  -webkit-mask-image: radial-gradient(75% 75% at 55% 45%, #000 52%, transparent 98%);
          mask-image: radial-gradient(75% 75% at 55% 45%, #000 52%, transparent 98%);
}
```
- Hero Swiper uses `effect:'fade'` + `crossFade:true`, autoplay 6500ms, speed 700 — content swaps in place, no slide motion (fits the calm light look).
- Two-zone header: white nav area + gray `#F8F9FB` utility block (hamburger + lang pill) separated by a border. Reads as "designed", costs one flex row.
- Nav hover signature — 4px red underline growing left→right with a heavy glow:
```css
a::after{ bottom:-30px; height:4px; background:#E53935;
  box-shadow:0 0 64.6px rgba(220,38,38,.78), 0 0 64.6px rgba(220,38,38,.78);
  width:0; transition:width .3s ease; }
a:hover::after{ width:100%; }
```
- Glass info cards (`rgba(255,255,255,.55)` + `backdrop-filter:blur(12px)`) anchored to hero bottom-right; slider arrows + `floatY` cue bottom-left.
- The NEXT section overlaps the hero with `margin-top:-130px` + `z-index` above it — the dark rounded-3xl panel "floats" over the hero's tail. Signature move of the whole site.
