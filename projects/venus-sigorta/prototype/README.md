# Hero + Hızlı Teklif Formu — Prototip

Design system v1 ile üretilmiş, gerçek Tailwind v4 derlemesi kullanan çalışır prototip.

## Çalıştırma

```bash
npm install
npm run dev     # prototype/prototype.css --watch
```

Ardından `prototype/index.html` dosyasını tarayıcıda açın. `prototype.css` repoda derlenmiş
halde bulunduğu için kurulum yapmadan da açılabilir.

## Kapsam

- Sticky nav (scroll'da 72px → 64px daralma), mobil menü
- Hero: eyebrow + H1 + lead + güven maddeleri + Koruma Kemeri filigranı
- Hızlı teklif kartı: Trafik / Kasko / DASK / Sağlık sekmeleri (`role="tablist"`, ok tuşu navigasyonu)
- Alan doğrulama:
  - **Plaka** — yazarken otomatik biçimlendirme (`34abc123` → `34 ABC 123`), il kodu 01–81,
    harf/rakam kombinasyon kuralı
  - **TC Kimlik** — resmî kontrol algoritması (sunucuya gitmeden yazım hatasını yakalar),
    10 haneli vergi numarası da kabul edilir
  - Hata yalnız alandan çıkınca gösterilir, yazarken temizlenir
- KVKK açık rıza onayı
- Başarı durumu: girilen veriler özetlenir, forma dönüş
- Mobil sabit CTA (form ekrandan çıkınca `IntersectionObserver` ile belirir)

## Bilinen açık konular

1. **KVKK onay hatası, başka alanlar da hatalıyken görünmüyor.** Onay kutusu tek başına
   hatalıyken mesaj doğru çıkıyor; plaka/TC de hatalıysa yalnız o ikisinin mesajı görünüyor.
   Sebep henüz izole edilmedi — `index.html` içindeki submit akışında `fields.forEach` /
   `showError` etkileşimi incelenmeli. Doğrulamanın kendisi doğru çalışıyor: onay verilmeden
   form gönderilemiyor, odak ilk hatalı alana taşınıyor.
2. **Mobilde form katlamanın oldukça altında kalıyor.** Dönüşüm için kart, başlık ve
   spot metinden hemen sonra gelmeli; güven maddeleri kartın altına alınmalı
   (grid'de `lg:row-start` ile yeniden sıralama).
3. **Hero filigranı** şu anki konumunda kemerden çok eğik bir bant gibi okunuyor;
   apeksi görünecek şekilde büyütülüp ortalanmalı.
4. Şirket logoları, telefon numarası, "27 yıl / 48.000+ poliçe" gibi rakamlar **yer tutucudur**;
   gerçek verilerle değiştirilmeli.
