# Araştırma notları

Son güncelleme: 2026-12-31. Bulgular arama sonuçlarının özetlerinden geliyor; kaynakların tam metni henüz okunmadı.
"Çıkarım" yazanlar kaynaklı bilgi değil, denenecek hipotez.

## 1. macOS hareketli duvar kağıtları neden akıcı?

- MacBook Air 60 Hz sabit, 14/16 inç MacBook Pro 120 Hz'e kadar değişken. [AppleInsider][ai]
- Duvar kağıtları gerçek zamanlı render değil, hazır video. Topluluk incelemesine göre HEVC Main 10, 4K, 240 fps, yaklaşık 5 dk. Apple'ın resmi belgesi bulunamadı. [sunpaper][sun]
- 240 fps kaynağın sebebi, ağır çekim oynatabilmek ve yavaşlayarak durabilmek. [Aerial FAQ][aer]
- Kilit ekranında hareket ediyor, kilit açılınca yavaşlayıp masaüstünde sabit görüntü olarak kalıyor. [Cult of Mac][com]
- Eski Intel Mac'lerde takılma şikayetleri var. [MacRumors][mr]

Judder hareket hızıyla artıyor ([patent][jud]). Kare başına kayma = hız / fps:

| Hız | 60 fps | 30 fps | 15 fps |
|---|---|---|---|
| 60 px/sn | 1 px | 2 px | 4 px |
| 600 px/sn | 10 px | 20 px | 40 px |

### Bizim için çıkarımlar
1. Yavaş hareket tasarla; hız arttıkça fps artsın, yavaşladıkça düşsün.
2. Eşit frame aralığı: 60 Hz'de 30/20/15, 120 Hz'de 60/40/30/24. 60 Hz'de 24 fps eşit bölünmez.
3. Yavaş harekette konumları tam piksele yuvarlama (sub-pixel), yoksa titrer.
4. Kilit açılınca kısa süre oynat, yavaşlat, dur. Durunca sıfır frame.

## 2. Android tarafı

- Görünmezken CPU kullanmamak resmi dokümanda "çok önemli" diye geçiyor: `onVisibilityChanged`. [Engine][eng]
- `Surface.setFrameRate()` (Android 11+) istenen fps'i bildirir, garanti değildir; sistem katını seçebilir. [Frame rate][fr]
- Android 15 ARR, destekleyen cihazlarda yüksek yenileme hızında kalma süresini azaltır. [ARR][arr]
- Ekranı Hardware Composer ve/veya GPU birleştirir. Ekran değişmiyorken overlay her zaman daha verimli değildir. [HWC][hwc]
- Mali ve Adreno karo tabanlı (tile-based) GPU'lardır; bellek bant genişliği güç bütçesinin büyük parçası olabilir. [Arm][arm]

- `EGL_KHR_partial_update` ile GPU'da yalnızca değişen bölge çizilebilir; Arm bunu `buffer_age` yerine öneriyor. [Arm][pu]
- Çıkarım: toz gibi küçük hareketlerde işe yarar; tüm ekranı etkileyen parallax veya ışık değişiminde yaramaz.

## 3. Mevcut ölçümler

- Hareketli duvar kağıdında fps başına tüketimi ölçen bir çalışma bulunamadı.
- 30/60/120 Hz karşılaştırması: 60 Hz gücü yalnızca %3,7 artırmış, en yüksek hız YouTube'da %16,3'e kadar. Preprint. [arXiv 2604.25587][arx]
- Galaxy S20 bekleme gücü: 60 Hz'de 472 mW, 120 Hz'de 656 mW. [SamMobile][sam]
- Google'ın video örneği (WLAN+CPU+bellek): 4K 1352 mW, düşük kalite 741 mW. Yayın akışı testi, duvar kağıdı değil. [Android Developers][ab]

## 4. Ölçüm planı

- Pixel 9 (Pixel 6+ destekli): Android Studio Power Profiler / ODPM ile güç hattı bazında ölçüm. [Power Profiler][pp]
- Nothing Phone (3): CPU/GPU kullanımı, Batterystats, uzun süreli pil düşüşü; daha kaba.
- Senaryolar: statik görsel (referans), 15/30/60 fps basit sahne, video döngüsü, oynat-yavaşla-dur.
- Sabit tut: parlaklık, yenileme hızı, uçak modu, sıcaklık; her senaryoyu tekrarla.

## 5. Test cihazları

| | Nothing Phone (3) | Pixel 9 |
|---|---|---|
| Çipset | Snapdragon 8s Gen 4 ([GSMArena][ngs]) | Tensor G4 |
| Ekran | 120 Hz uyarlanabilir; LTPS (tek kaynak: [Notebookcheck][nnb]) | 60-120 Hz ([Tom's Guide][ptg]) |
| Rol | Günlük kullanım testi | Güç hattı ölçümü (ODPM) |

Çıkarım: Pixel 9 1 Hz'e inmiyor, Nothing'in de inmesi beklenmiyor. Kazanç panelden çok, hiç render etmemekten gelecek.

## 6. Derinlik efekti

- Nothing OS 4.1, kilit ekranında saati öndeki nesnenin arkasına alabiliyor. [Beebom][bee]
- Phone (3) güncellemesinde Atmosphere duvar kağıtları da destekleniyor. [Nothing Community][nco]
- Bir geliştiriciye göre stock Android'de kilit ekranı saati her zaman duvar kağıdının üstünde çizilir; uygulama bunu root'suz değiştiremez. Çözümü, saati ana ekranda canlı duvar kağıdının içinde çizmek. [DepthClock][dc]
- Üçüncü taraf canlı duvar kağıtlarının sistem derinlik efektine katılabildiğini gösteren kaynak bulunamadı.

Çıkarımlar:
- Katmanlı sahnede nesne zaten ayrı olduğundan derinliğin ek maliyeti küçük olmalı.
- Düz videoda nesne hareket ediyorsa her kare için maske gerekir; bu pahalıdır.

## Açık sorular
- Aynı görüntü için video mu sahne render'ı mı daha ucuz?
- `setFrameRate()` duvar kağıdı surface'inde cihazlara göre nasıl davranıyor?

[ai]: https://appleinsider.com/articles/26/03/06/m5-13-inch-macbook-air-vs-m5-14-inch-macbook-pro----compared
[sun]: https://github.com/mduncs/sunpaper/issues/2
[aer]: https://aerialscreensaver.github.io/faq/
[com]: https://www.cultofmac.com/how-to/mac-screensaver-aerial
[mr]: https://forums.macrumors.com/threads/new-screensavers-are-incredibly-choppy-on-my-intel.2405324
[jud]: https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10368031
[eng]: https://developer.android.com/reference/android/service/wallpaper/WallpaperService.Engine
[fr]: https://developer.android.com/media/optimize/performance/frame-rate
[arr]: https://developer.android.com/develop/ui/views/animations/adaptive-refresh-rate
[hwc]: https://source.android.com/docs/core/graphics/hwc
[arm]: https://developer.arm.com/community/arm-community-blogs/b/mobile-graphics-and-gaming-blog/posts/how-low-can-you-go-building-low-power-low-bandwidth-arm-mali-gpus
[arx]: https://arxiv.org/html/2604.25587
[sam]: https://www.sammobile.com/news/galaxy-s20-120hz-screen-refresh-rate-taxing-battery-life/
[ab]: https://android-developers.googleblog.com/2024/04/how-to-effectively-ab-test-power-consumption-for-your-android-app-features.html
[pp]: https://developer.android.com/studio/profile/power-profiler
[ngs]: https://m.gsmarena.com/nothing_phone_(3)_5g-13969.php
[nnb]: https://www.notebookcheck.net/Nothing-Phone-3-smartphone-review-Top-class-hardware-combined-with-unrivaled-design-and-secondary-display.1096614.0.html
[ptg]: https://www.tomsguide.com/phones/google-pixel-phones/google-pixel-9-vs-pixel-9-pro
[bee]: https://gadgets.beebom.com/guides/nothing-os-4-1-features
[nco]: https://nothing.community/d/58487-nothing-phone-3-nothing-os-b41-260603-1221-changelog
[dc]: https://github.com/PebbleYYC/DepthClock
[pu]: https://developer.arm.com/community/arm-community-blogs/b/mobile-graphics-and-gaming-blog/posts/mali-performance-3-is-egl_5f00_buffer_5f00_preserved-a-good-thing
