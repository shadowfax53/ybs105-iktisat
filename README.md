# YBS105 Genel İktisat — Final ve Tüm Dönem Çalışma Portalı

Üniversite 1. sınıf **YBS105 Genel İktisat** dersi final sınavı (tüm dönem konuları: Hafta 1–7 Mikroekonomi + Hafta 9–15 Makroekonomi + Bonus Bölüm 6 & 10) için hazırlanmış çevrimdışı, tek başına çalışabilen etkileşimli çalışma ve sınav simülasyon portalı.

## İçerik Modülleri

1. **`index.html`** — Ana portal, tüm dönem ilerleme takibi, hızlı formül/grafik/sembol başvuru tabloları ve ders kitabı baskı hatası uyarıları.
2. **`konu_calisma_rehberi.html`** — 14 haftalık + bonus bölümlü (Bölüm 1–12) eksiksiz ders notları, vurgulu anahtar kavramlar, tablolar, sınav tuzakları ve hafta sonu kontrol soruları.
3. **`grafik_cizim_atolyesi.html`** — 20 Mikro + 12 Makro olmak üzere toplam **32 adet** 4 adımlı animasyonlu SVG grafik, renk kodlu sembol sözlüğü ve boş kâğıt klasik çizim kampı (Bölüm 6 ve Bölüm 10 çekirdek grafikleri dâhil).
4. **`bosluk_ve_hesap_atolyesi.html`** — 20 set (100 cümle) kelime havuzlu boşluk doldurma simülatörü + 8 canlı formül ve hesap istasyonu.
5. **`final_deneme_sinavi.html`** & **`final_soru_bankasi.js`** — **%100 test** final formatına göre güncellenmiş, **yalnızca Palme 2025 (3. Baskı)** ders kitabına uyumlu dengeli 5 şıklı **260 soruluk** tüm dönem soru bankası (**40 SVG grafikli soru** + 170 Makro / 90 Mikro), **5 sabit 40 soruluk** ağırlıklı final provası (`%20` Vize + `%80` son hafta ağırlıklı Final, her birinde **`5` grafikli soru**), **20 soruluk hızlı prova** (`2` grafikli), **Grafikli Test Kampı** ve **Son 3 Hafta (H.13–15)** hız kampı (`5` grafikli).

## Kullanılan Kaynak Yapısı

- *Tek Dönem İçin İktisada Giriş*, 3. Baskı, Palme Yayınevi (2025) — Bölüm 1–12.
- Tüm ilerleme verileri tarayıcının yerel hafızasında (`localStorage: ybs105_final_progress`) saklanır.
- Harici CDN veya sunucu bağımlılığı yoktur; doğrudan tarayıcıda ve GitHub Pages üzerinde çalışır.
