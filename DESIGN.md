# DESIGN.md — Kagami Ren · Konohagakure Shinobi Arşivi

Etkileşim seviyesi: **L1 (zarif statik)**, Raiton efektleri korunur.

## 1. Görsel tema ve atmosfer
Fırtınalı bir Konoha gecesi. Koyu lacivert zemin, parşömen dokulu notlar, tek ışık kaynağı Raiton yıldırımı.

## 2. Renk paleti ve roller (CSS değişkenleri)
- `--ink #050813` zemin, `--ink-2 #080d1d`, `--panel #0c1430`, `--panel-2 #101a3a`
- `--bolt #43c6ff` / `--bolt-hi #bfeaff` Raiton vurgusu, bağlantılar, odak
- `--ember #ff8a1f` / `--ember-2 #ff5e1a` Konoha turuncusu, yalnızca vurgu ve birincil buton
- `--paper #eadfc3` parşömen notlar (koyu mürekkep `#21190b`)
- `--text #e9eefc`, `--muted #9fb1d1`

## 3. Tipografi
- Başlık: Oswald 500-700, büyük harf, hafif harf aralığı. İsim ve marka alanında `lang="en"` (Türkçe büyük harf kuralı "İ" üretmesin).
- Gövde: DM Sans 400-700, 16-16.5 px, satır aralığı 1.75-1.85.
- Etiket/kod: Fira Code 500-600, geniş harf aralığı.
- Kanji süsleri: Noto Serif JP 700-900.
- Yasak: Inter, Roboto, Arial'a bağımlı tasarım; yazı tipleri yüklenmezse sistem yedekleri kullanılır.

## 4. Bileşen stilleri
- Buton/etiket/filtre: eğik köşeli (clip-path) "hitai-ate" formu. Birincil: turuncu gradyan; ikincil: mavi çerçeve.
- Kart: koyu panel + dönen elektrik kenar akımı (`.zap`), hover'da akım hızlanır.
- Parşömen notları: açık kâğıt, koyu mürekkep, sol kenarda renkli şerit.
- Slider: 01-16 numara şeridi, oklar, sayaç; aktif kart tam opak, komşular soluk.
- Amblem: özgün yaprak + yıldırım damarı, metal plaka üzerinde. Seri logosu kullanılmaz.

## 5. Düzen ilkeleri
- Kapsayıcı 1200 px, yan boşluk 24 px. Bölüm dikey boşluğu 96 px.
- Galeri: 12 sütun (6+6, 4+4+4). Özgeçmiş: 4/8 sütun, sol sütun yapışkan.
- Gelişim: tam genişlik yatay slider, kart genişliği min(1020px, 88vw).

## 6. Derinlik
Koyu gölge + mavi parlama (`box-shadow`). Cam efekti (`backdrop-filter`) en fazla 10 px.

## 7. Animasyon ve etkileşim (L1)
- Korunur: hero yıldırım kanvası (görünmezken durur), kart kenar akımı, "REN" parlaması, SVG yıldırım çizgileri, okuma ilerleme çubuğu, slider kaydırması.
- Kaldırıldı: kaydırmayla beliren bölümler, paralaks, dönen/sallanan öğeler, yağmur katmanı, fare takibi, kart zıplama/ölçek efektleri.
- `prefers-reduced-motion: reduce` tüm animasyonları kapatır.

## 8. Yap'lar ve yapma'lar
Yap:
1. Metin en az 16 px, kontrast yüksek.
2. Turuncuyu yalnızca vurgu için kullan.
3. Slider klavye (←/→), dokunma ve fare sürüklemesiyle çalışsın.
4. Görseller `assets/` altında, yerel dosya olarak.
5. Efektler okunabilirliğin altında kalsın.

Yapma:
1. Seri logosunu veya karakterlerini çizme/kopyalama.
2. Hareketli öğelerde `filter: blur()` kullanma.
3. Metnin üstüne yoğun efekt bindirme.
4. Mor-pembe gradyan kullanma.
5. Mobilde ağır efektleri koruma.

## 9. Duyarlı davranış
- Kırılma noktaları: 960 px (hero/özgeçmiş tek sütun), 860 px (alt menü, slider tek sütun).
- Dokunma hedefleri en az 42 px. Telefonda menü alta sabitlenir.
