# YBS105 Genel İktisat — Final ve Tüm Dönem Çalışma Portalı

Üniversite 1. sınıf **YBS105 Genel İktisat** dersi final sınavı (tüm dönem konuları: Hafta 1–7 Mikroekonomi + Hafta 9–15 Makroekonomi + Bonus Bölüm 6 & 10) için hazırlanmış çevrimdışı, tek başına çalışabilen etkileşimli çalışma ve sınav simülasyon portalı.

## İçerik Modülleri

1. **`index.html`** — Ana portal, tüm dönem ilerleme takibi, hızlı formül/grafik/sembol başvuru tabloları ve ders kitabı baskı hatası uyarıları.
2. **`konu_calisma_rehberi.html`** — 14 haftalık + bonus bölümlü (Bölüm 1–12) eksiksiz ders notları, vurgulu anahtar kavramlar, tablolar, sınav tuzakları ve hafta sonu kontrol soruları.
3. **`grafik_cizim_atolyesi.html`** — 20 Mikro + 12 Makro olmak üzere toplam **32 adet** 4 adımlı animasyonlu SVG grafik, renk kodlu sembol sözlüğü ve boş kâğıt klasik çizim kampı (Bölüm 6 ve Bölüm 10 çekirdek grafikleri dâhil).
4. **`bosluk_ve_hesap_atolyesi.html`** — 20 set (100 cümle) kelime havuzlu boşluk doldurma simülatörü + 8 canlı formül ve hesap istasyonu.
5. **`final_deneme_sinavi.html`** & **`final_soru_bankasi.js`** — Dengeli 5 şıklı **200 soruluk** tüm dönem soru bankası (120 Makro + 80 Mikro), 20 klasik grafik sorusu (SVG çözüm ve rubrikli) ve 5 sabit 100 puanlık final provası.

## Kullanılan Kaynak Yapısı

- *Tek Dönem İçin İktisada Giriş*, 3. Baskı, Palme Yayınevi (2025) — Bölüm 1–12.
- Tüm ilerleme verileri tarayıcının yerel hafızasında (`localStorage: ybs105_final_progress`) saklanır.
- Harici CDN veya sunucu bağımlılığı yoktur; doğrudan tarayıcıda ve GitHub Pages üzerinde çalışır.
