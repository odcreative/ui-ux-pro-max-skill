# Venüs Sigorta — Design System v1.0

**Yön:** Kurumsal Güven + Sıcak Koruma · **Kapsam:** Kurumsal web sitesi · **Stack:** HTML + Tailwind CSS v4

Beyaz/siyah kurumsal iskelet üzerine yumuşatılmış köşeler, sıcak nötr yüzeyler ve logodan türetilmiş
"Koruma Kemeri" motifi. Sigortada hem güven hem yaklaşılabilirlik gerekir; sistem bu ikisini dengeler.

## Dosyalar

| Dosya | Rol |
|---|---|
| `theme.css` | **Tek doğruluk kaynağı.** Tailwind v4 `@theme` token'ları + base katman. |
| `styleguide.html` | Canlı stil rehberi. Bağımsız çalışır, token değerleri `theme.css` ile birebir aynıdır. |
| `README.md` | Bu doküman — kurallar ve kullanım. |

## Kurulum

```bash
npm i -D tailwindcss @tailwindcss/cli
npx @tailwindcss/cli -i ./design-system/theme.css -o ./dist/site.css --watch
```

```html
<link rel="stylesheet" href="/dist/site.css">
```

<details>
<summary>Tailwind v3 kullanıyorsanız</summary>

```js
// tailwind.config.js
export default {
  content: ['./**/*.html'],
  theme: {
    extend: {
      colors: {
        brand: { DEFAULT:'#E02420', hover:'#B81A14', press:'#96150F', tint:'#FDF1F0', line:'#F7D5D3' },
        ink:   { DEFAULT:'#1A1A1A', strong:'#0E0E0E' },
        muted: '#6B6560', subtle: '#8A837D',
        canvas:'#FFFFFF', warm:'#FAF8F7', surface:'#FFFFFF', sunk:'#F4F1EF',
        line:  { DEFAULT:'#E7E2DF', strong:'#D3CCC7' },
        success:'#067647', warning:'#B54708', danger:'#9F1239', info:'#175CD3',
      },
      fontFamily: { heading:['Lexend','sans-serif'], body:['Source Sans 3','sans-serif'] },
      borderRadius: { md:'10px', lg:'14px', xl:'20px' },
    },
  },
}
```
</details>

---

## 1. Renk

### Marka
| Token | Hex | Beyaz üzerinde | Kullanım |
|---|---|---|---|
| `brand` | `#E02420` | **4.73:1** (AA) | Birincil CTA, eyebrow, aktif durum, motif |
| `brand-hover` | `#B81A14` | 6.57:1 (AA) | Hover / active |
| `brand-press` | `#96150F` | 8.9:1 | Basılı durum |
| `brand-tint` | `#FDF1F0` | — | İkon kabı, vurgu bloğu, seçili satır |
| `ink` | `#1A1A1A` | 17.4:1 (AAA) | Başlık, nav, footer, koyu bant |

### Yüzey ve metin
`canvas #FFFFFF` · `warm #FAF8F7` (alternatif bölüm) · `surface #FFFFFF` (kart) · `sunk #F4F1EF` (disabled)
`line #E7E2DF` · `line-strong #D3CCC7`
`ink #1A1A1A` (17.4:1) · `muted #6B6560` (5.74:1) · `subtle #8A837D` (3.73:1 — **yalnız 18px+**)

> Token adları Tailwind v4 yardımcı sınıflarına doğrudan dönüşür: `bg-brand`, `text-ink`,
> `text-muted`, `bg-warm`, `border-line`, `bg-brand-tint`. Başlık ve gövde metni **tek bir siyah**
> (`ink`) kullanır — iki ayrı yakın siyah tutmak sistemde gereksiz karar yükü yaratır.

### Durum
| Token | Hex | Beyaz üzerinde | Anlam |
|---|---|---|---|
| `success` | `#067647` | 5.7:1 | Poliçe aktif, ödeme başarılı |
| `warning` | `#B54708` | 5.4:1 | Yenileme yaklaşıyor, eksik belge |
| `danger` | `#9F1239` | 8.0:1 | Hata, iptal, red |
| `info` | `#175CD3` | 6.0:1 | Bilgilendirme, süreç adımı |

---

## 2. Sistemin ana kuralı — kırmızının iki işi karışmaz

Sigorta arayüzünde kırmızının varsayılan anlamı "tehlike"dir. Marka renginiz de kırmızı. Ayrım şöyle kurulur:

**Marka kırmızısı `#E02420` = eylem ve kimlik.**
**Durum kırmızısı `danger #9F1239` = hata ve olumsuzluk.** Bordoya kayan tonu marka kırmızısıyla karışmaz.

### ✓ Yapılır
- Birincil CTA: "Teklif Al", "Hemen Başla"
- Eyebrow / bölüm etiketi — logodaki `SİGORTA` dizgisinin doğrudan yankısı
- Aktif menü göstergesi, seçili sekme alt çizgisi
- Koruma Kemeri motifi ve ikon kapları
- Sayfa başına **tek** birincil kırmızı eylem

### ✕ Yapılmaz
- Hata mesajı, form doğrulama, iptal durumu için marka kırmızısı
- Uzun gövde metni rengi olarak (4.73:1 — AA geçer, AAA geçmez)
- Geniş dolu kırmızı zemin — kırmızı, görünür alanın **%10'unu** aşmamalı
- Yıkıcı eylem butonu ("Poliçeyi İptal Et") — bu `danger` kullanır
- Tek başına anlam taşıyıcı olarak — her zaman ikon + metin eşlik eder

### ⚠ Koyu zemin uyarısı
`brand` üzerinde `ink` zemin kontrastı yalnızca **3.68:1**. Koyu bölümlerde kırmızıyı
24px+ başlık, büyük rakam veya grafik öğe dışında kullanmayın; koyu zeminde gövde metni her zaman beyazdır.

---

## 3. Tipografi

**Lexend** (başlık) + **Source Sans 3** (gövde) — veritabanındaki "Corporate Trust" eşleşmesi.
Lexend okuma hızı için tasarlanmış yuvarlak geometrik bir sans; logonun harf formuna en yakın Google Fonts karşılığı.
Source Sans 3 uzun poliçe metinlerinde yormaz.

| Rol | Font / ağırlık | Boyut | Satır | Tracking |
|---|---|---|---|---|
| display | Lexend 700 | `clamp(40→64px)` | 1.05 | −0.03em |
| h1 | Lexend 700 | `clamp(32→48px)` | 1.10 | −0.02em |
| h2 | Lexend 700 | `clamp(26→36px)` | 1.15 | −0.02em |
| h3 | Lexend 600 | 24px | 1.25 | −0.02em |
| h4 | Lexend 600 | 20px | 1.30 | — |
| lead | Source Sans 3 400 | 18px | 1.65 | — |
| body | Source Sans 3 400 | 16px | 1.65 | — |
| small | Source Sans 3 400 | 14px | 1.55 | — |
| eyebrow | Source Sans 3 600 | 13px | 1.2 | +0.14em, uppercase, `brand` |

Gövde metni satır uzunluğu **max 70ch**. Başlıklarda `text-wrap: balance`, paragraflarda `text-wrap: pretty`.

---

## 4. Ölçekler

- **Boşluk:** 4px tabanlı. Bölüm dikey boşluğu mobil **80px**, masaüstü **128px**.
- **Konteyner:** max 1200px, kenar boşluğu 20px (mobil) / 32px (masaüstü).
- **Radius:** `sm 6` rozet · `md 10` buton+input · `lg 14` kart · `xl 20` panel/görsel · `pill` chip.
- **Gölge:** `xs` durağan kart · `sm` sticky nav · `md` kart hover · `lg` modal. Hepsi sıcak tonlu, düşük opaklık.
- **Hareket:** `150ms` mikro (hover) · `250ms` giriş (dropdown/modal) · `450ms` scroll reveal.
  Easing `cubic-bezier(.16,1,.3,1)`. `prefers-reduced-motion` base katmanda karşılanıyor.

---

## 5. Koruma Kemeri motifi

Logodaki fırça darbeli çatı, sistemin imza öğesi. Tek bir SVG `<symbol>`'den türetilir:

```html
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <symbol id="arch" viewBox="0 0 120 32">
    <path d="M2 30.5C28 6.5 44 3 60 3s32 3.5 58 27.5l-6-1.2C90 11.6 76 9 60 9S30 11.6 8 29.3z"/>
  </symbol>
</svg>

<svg viewBox="0 0 120 32" width="80" height="21" fill="currentColor" aria-hidden="true">
  <use href="#arch"/>
</svg>
```

**Kullanım yerleri:** kart üst-şeridi (hover'da belirir) · bölüm ayracı · ikon kabı içinde beyaz kemer ·
hero arka plan filigranı (%4–6 opaklık) · adım göstergesi.

**Kurallar:** döndürülmez, aynalanmaz, 24px'ten dar kullanılmaz, metin kabı olarak kullanılmaz,
marka kırmızısı veya `border-strong` dışında renk almaz. Her zaman `aria-hidden="true"`.

---

## 6. Bileşen ölçüleri

| Bileşen | Ölçü |
|---|---|
| Buton | sm 40px · md 48px · lg 56px · radius 10px · font 600 |
| Input | 48px · radius 10px · focus `0 0 0 3px rgba(224,36,32,.16)` + `border: brand` |
| Kart | padding 26/24px · radius 14px · hover `translateY(-3px)` + `shadow-md` |
| Nav | 72px, scroll'da 64px'e daralır + `shadow-sm` |
| Dokunma hedefi | minimum 44×44px |
| Odak halkası | `2px solid brand`, `offset 2px` — tüm sistemde tek tip |

---

## 7. Ana sayfa bölüm sırası

"Trust & Authority + Conversion" deseni — önce güven, sonra kanıt, sonra tek net eylem yolu.

1. **Sticky nav** — logo · branşlar mega menü · kurumsal · hasar · iletişim · "Teklif Al" (kırmızı)
2. **Hero** — eyebrow + tek cümlelik vaat + hızlı teklif formu (plaka/TC) + kemer filigranı
3. **Güven şeridi** — çalışılan sigorta şirketi logoları + SEDDK/TSB rozetleri
4. **Branşlar** — 6'lı kart grid, hover'da kemer üst-şeridi
5. **Nasıl çalışır** — 3 adım: sorgula → karşılaştır → poliçeleş
6. **İstatistik bandı** — koyu mürekkep zemin, kırmızı vurgu rakamları, scroll'da sayaç
7. **Neden Venüs** — 2 kolon: metin + gerçek ekip/ofis fotoğrafı (stok görsel kullanma)
8. **Müşteri yorumları** — 3'lü kart, isim + branş. Yıldız puanı kullanma; sigortada abartı algısı yaratır
9. **SSS akordeon** — teminat/ödeme/hasar; SEO için `schema.org/FAQPage`
10. **Kapanış CTA** — kırmızı zemin değil, mürekkep zemin + beyaz buton
11. **Footer** — branş linkleri, kurumsal, yasal metinler, KVKK, adres + harita

Birincil CTA nav'da ve hero'da; mobilde alt sabit çubukta tekrar eder.

---

## 8. Erişilebilirlik kontrol listesi (WCAG 2.2 AA)

- [ ] Gövde metni ≥ 4.5:1, 18px+ başlık ≥ 3:1
- [ ] Renk tek başına anlam taşımıyor — durum bildirimlerinde ikon + metin zorunlu
- [ ] Hata mesajlarında `role="alert"` ve `aria-describedby`
- [ ] Tüm etkileşimli öğelerde görünür odak halkası, dokunma hedefi ≥ 44px
- [ ] Motif SVG'leri `aria-hidden="true"`, anlamlı SVG'lerde `<title>`
- [ ] SVG'lerde açık `width`/`height` — layout shift önlenir
- [ ] `prefers-reduced-motion` desteği
- [ ] Form alanlarında `<label>` görünür (placeholder etiket yerine geçmez)

---

## 9. Yasal not

Acente sitelerinde **SEDDK ruhsat bilgisi**, çalışılan sigorta şirketi listesi ve
"Sigorta Bilgilendirme Formu" bağlantısı footer'da bulunmak zorundadır. Tasarımda bu alan baştan ayrılmıştır.

---

## Açık kalan konular

- Marka kırmızısı logo görselinden okundu (`#E02420`). Resmî marka kılavuzundaki Pantone/CMYK değeriyle doğrulanmalı.
- Lexend, logo wordmark'ının birebir eşi değil — yaklaşık karşılığı. Wordmark her zaman SVG logo olarak kullanılmalı, fontla dizilmemeli.
- Koyu tema bu sürümde kapsam dışı; kurumsal site için gerekli görülmedi.
