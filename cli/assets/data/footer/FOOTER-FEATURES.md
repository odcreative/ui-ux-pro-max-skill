# Footer Features — Reference Library

22 real production footers captured, analysed, and rebuilt as faithful self-contained HTML/CSS clones. Same 22 sites as the hero/header library (mostly Penta Yazılım builds + live Turkish B2B/industrial). This is the consolidated footer intelligence: structures, cross-cutting patterns, and copy-paste layout recipes.

- Captures: `captures/<slug>/` (footer-desktop.jpg, footer-mobile.jpg, footer.json, footer.html)
- Rebuilds: `rebuilds/<slug>/footer.html` (self-contained; responsive; working back-to-top / accordion / tabs where present)
- Companion: `SLIDER-FEATURES.md` (the hero/header half of the library).

---

## 1. Master table — footer anatomy

| # | Site | Sector | Bg | Link cols | Newsletter | Social | Map | Back-to-top | Notable |
|---|------|--------|----|-----------|-----------|--------|-----|-------------|---------|
| 1 | kozlusan | Stove/heating | dark (black) | 3 | — | — | — | ✓ | inline product search bar in footer |
| 2 | nurtel | Steel wire | dark | 1 + links | — | fb | — | ✓ (circle) | centered wordmark, angular light streaks |
| 3 | ikra-kuyumculuk | Jewelry | dark navy | 2 | ✓ | wa | — | ✓ | category **pill tags** + newsletter bar |
| 4 | teknim | Security systems | light | 3 | — | 6 | — | ✓ | catalog card + 24/7 card + 6 socials |
| 5 | vabs | Machining | brand blue | 1 + stmt | — | 5 | — | ✓ | vertical social stack, big statement block |
| 6 | merkezmotor | Electric motors | light | 2 | — | 5 | — | ✓ (big circle) | **accordion** contact block |
| 7 | mrzholding | Holding | slate | 0 | — | — | — | ✓ | **minimal** — 3 legal links only |
| 8 | asiselektronik | Electronics | brand blue | 4 (cards) | — | 5 | — | ✓ | column **cards**, one highlighted |
| 9 | group-auto | Automotive | brand blue | ~4 | — | ✓ | **✓** | ✓ | **Google Map embed** + partner logos |
| 10 | mskforge | Forging | dark | 2 | — | 3 | — | — | arc line pattern, rounded top |
| 11 | iabtr | Ad body | dark | ~4 | ✓ | ✓ | — | ✓ | E-Bülten newsletter + TECH LAB mark |
| 12 | papirusahsap | Arch. wood | **light/cream** | 1 (horiz) | — | 4 | — | ✓ | serif, AWI cert badge, bronze legal bar |
| 13 | beket | Industrial | dark→blue | 1 (horiz) | — | ✓ | — | ✓ | gradient dark→blue band |
| 14 | contempocarpets | Carpets | light | 4 | ✓ | 2 | — | ✓ | dark navy legal sub-bar |
| 15 | chemplast | Packaging | light | 3 | — | 5 | — | ✓ | **Merkez/Fabrika tab** toggle |
| 16 | trendbayrak | Flags | dark navy | 1 | — | 6 | — | — | FR/YUKARI **vertical rail** + red notch |
| 17 | wepadbol | Padel sport | brand blue | **6** | — | 5 | — | — | rotated vertical logo, multi-office |
| 18 | gullseye | TOS software | dark navy | 3 | ✓ | 2 | — | ✓ | **ISO cert badges** + floating contact pill |
| 19 | bilge | Fire systems | dark | 3 | — | 5 | — | — | blueprint bg, centered tagline |
| 20 | sarmakina | Machinery | dark | 2 | ✓ | 5 | — | ✓ | floating **newsletter pill** |
| 21 | dtsis | Transport-tech | dark | 3 | ✓ | 2 | — | ✓ | newsletter pill + red **action rail** |
| 22 | net-components | Components | light | 4 | — | ✓ | — | ✓ | product-category columns first |

**Palette split:** 12 dark · 6 light · 4 brand-colour (blue). **Newsletter in 6/22. Back-to-top in ~16/22. Social row in ~14/22.** Contact (phone/email/address) is near-universal.

---

## 2. Cross-cutting patterns

**Layout skeleton (the Penta/Turkish-B2B convention)**
Almost every footer follows the same vertical stack:
1. **Utility/brand row** — logo + contact (phone/email) + social + (sometimes) language/search.
2. **Newsletter bar** — optional, full-width, right after the brand row (ikra, iabtr, contempo, gullseye, sarmakina, dtsis).
3. **Link columns** — 2–6 columns (product/corporate/services/policies). 3 is the mode.
4. **Legal sub-bar** — copyright + KVKK/Gizlilik/Çerez legal links + a **"WEB TASARIM" / "WEB DESIGN" credit** (the agency/Penta signature — present in ~all).

**Recurring devices**
- **Back-to-top** button — usually a circle with ↑, often centered (nurtel, merkezmotor) or bottom-right; smooth-scroll.
- **Newsletter as a floating pill** — a rounded capsule (input + button) that overlaps the top edge of the footer (sarmakina, dtsis, gullseye contact-pill). Reads more "designed" than an inline field.
- **Column cards** — columns wrapped in bordered cards, one highlighted (asiselektronik). Adds structure to a link-heavy footer.
- **Accordion columns** — collapse contact/links on desktop too (merkezmotor), always on mobile.
- **Vertical rails** — language + "YUKARI/scroll" text pinned to the footer's side edge (trendbayrak), or an icon action-rail (dtsis) — echoes the site's header rails.
- **Cert/trust badges** — ISO seals (gullseye), certificate link lists (asiselektronik, sarmakina, wepadbol) — trust signal for B2B/industrial.
- **Category pills / tabs** — product tags as pills (ikra) or a location tab toggle Merkez/Fabrika (chemplast).
- **Map embed** — full-width Google Map at the top of the footer (group-auto).
- **Minimal footer** — for cinematic brand sites, just a tall bar with 2–3 legal links (mrzholding). Restraint as a style.

**Colour & type**
- Dark footers dominate B2B/industrial (authority); light footers for cleaner corporate (teknim, chemplast, contempo, net-components); brand-colour footers for identity-forward sites (vabs, asis, wepadbol, group-auto).
- Accent used for link-hover + primary button (newsletter). Muted grey body links → full-white/accent on hover.
- Same brand fonts as the hero (see SLIDER-FEATURES.md typography table): Reddit Sans, Satoshi, Manrope, Inter, Montserrat, Mulish on Google/Fontshare; PP Neue Montreal / Gilroy / Roobert / Neue Haas / Euclid substituted.

---

## 3. Layout recipes (copy-paste, HTML/CSS)

**A. Standard 4-region footer** (brand → columns → legal):
```html
<footer class="ft">
  <div class="ft-brand"><a class="logo">…</a><div class="ft-contact">…phone/email…</div><ul class="ft-social">…</ul></div>
  <div class="ft-cols">
    <nav class="ft-col"><h4>Kurumsal</h4><ul>…</ul></nav>
    <nav class="ft-col"><h4>Ürünler</h4><ul>…</ul></nav>
    <nav class="ft-col"><h4>Servisler</h4><ul>…</ul></nav>
  </div>
  <div class="ft-legal"><span>© 2026 Brand</span><nav>KVKK · Gizlilik · Çerez</nav><a class="credit">WEB TASARIM</a></div>
</footer>
```
```css
.ft{background:#0b0f14;color:#cbd2da;font-family:Inter,system-ui}
.ft-cols{display:grid;grid-template-columns:repeat(3,1fr);gap:32px;max-width:1200px;margin:0 auto;padding:48px 24px}
.ft-col a{color:#9aa4b0;text-decoration:none}.ft-col a:hover{color:#fff}
.ft-legal{display:flex;justify-content:space-between;align-items:center;border-top:1px solid rgba(255,255,255,.1);padding:18px 24px}
@media(max-width:768px){.ft-cols{grid-template-columns:1fr}.ft-legal{flex-direction:column;gap:12px}}
```

**B. Floating newsletter pill** (sarmakina/dtsis):
```css
.ft-newsletter{display:flex;align-items:center;gap:16px;background:#fff;border-radius:999px;
  padding:10px 10px 10px 28px;box-shadow:0 20px 40px rgba(0,0,0,.25);margin-top:-36px} /* overlaps footer top */
.ft-newsletter input{flex:1;border:0;background:transparent;outline:none}
.ft-newsletter button{background:var(--accent);color:#fff;border:0;border-radius:999px;padding:12px 28px;font-weight:600}
```

**C. Back-to-top** (works standalone):
```html
<button id="toTop" aria-label="Yukarı çık">↑</button>
<script>
  const b=document.getElementById('toTop');
  addEventListener('scroll',()=>b.classList.toggle('show',scrollY>300));
  b.onclick=()=>scrollTo({top:0,behavior:'smooth'});
</script>
```

**D. Minimal legal-only footer** (mrzholding):
```css
.ft-min{background:#474e5f;min-height:360px;display:flex;align-items:flex-end}
.ft-min .links{display:grid;grid-template-columns:repeat(3,1fr);width:100%}
.ft-min a{color:rgba(255,255,255,.65);text-align:center;padding:28px;border-right:1px solid rgba(255,255,255,.08)}
.ft-min a:hover{color:#fff}
```

**E. Accessibility (apply to all):** `<footer>` landmark; `<nav aria-label>` per column; social links get `aria-label`; newsletter `<input>` has a real `<label>` (visually-hidden ok); back-to-top has `aria-label`; contrast ≥4.5:1 on muted link text (many source footers fail this — the rebuilds lift muted greys to pass).

---

## 4. What to steal (by need)

- **Trust-heavy B2B** → asiselektronik (column cards + highlighted), gullseye (ISO badges), sarmakina (cert list): make policies/certs a first-class footer column.
- **Lead capture** → sarmakina/dtsis/gullseye floating newsletter pill; ikra full-width bar + consent line.
- **Content/nav-dense** → wepadbol (6 columns), net-components (product-category columns first): group by product taxonomy, not just "corporate/legal".
- **Brand-forward minimal** → mrzholding: tall restrained legal bar; let the footer breathe.
- **Local/contact-first** → group-auto (map embed), teknim/trendbayrak (rich multi-channel contact block + multiple offices).
- **Utility flourishes** → back-to-top circle (nurtel), accordion (merkezmotor), Merkez/Fabrika tab (chemplast), vertical rail (trendbayrak) — small touches that read as "designed".

*Generated for the ui-ux-pro-max `footer` domain. Each rebuild is a standalone, responsive reference in `rebuilds/<slug>/footer.html`.*

## 5. Cevikbas addition (floating billboard footer — #23)

**Pattern: footer as a floating rounded-3xl navy billboard.** The panel keeps side margins (`margin:0 90px`, mobile 16px) so the light page bg frames it; the legal bar lives OUTSIDE the panel.

- Order inside: mission headline (brand promise, 2-tone: white + sky `#CAD6EA`) → brand + 3 address blocks → arrow-bulleted link columns → right rail of glass cards.
- Right rail = conversion + social proof: a "Right now **N** people browsing / 234,000 views to date" live counter card, and a "Want to see our facility? → Get Directions" card with a glowing red pill (`box-shadow:0 0 50px rgba(220,38,38,.8)`).
- Every link gets a red chevron that nudges right on hover (`svg{transition:transform .2s}` + `a:hover svg{transform:translateX(4px)}`).
- A machinery photo is blended into the panel top with `mix-blend-mode:screen` + low opacity — texture without a second color zone.
- Aurora glow via stacked radial-gradients on `::before` (sky top-right, faint red bottom-left).
