# Teknik şartname (taslak)

"Kesin" dışındaki maddeler öneridir ve ölçüm sonuçlarına göre değişebilir.

## Kesin
- Platform: Android
- Öncelik: en düşük pil ve kaynak tüketimi
- Düşük yenileme hızında da akıcı görünen hareket
- Duvar kağıdını üreten kişi yönlendirilir, zorlanmaz: önerilen ayarlar varsayılandır, değiştirilebilir

## Runtime (öneri)
- `WallpaperService` üzerinde çalışır.
- Görünmezken CPU ve GPU işi yapmaz. Bu, üreticinin değiştiremediği tek kuraldır; kimse görmediği için bir kaybı yoktur.
- Sahne değişmiyorsa yeni frame üretmez.
- Önerilen davranış: kısa süre oynat, yavaşlat, dur. Üretici sürekli oynatmayı da seçebilir.
- Hareket küçük bir alandaysa yalnızca değişen bölge çizilir (`EGL_KHR_partial_update`, destekleyen cihazlarda).
- Jiroskop yalnızca duvar kağıdı görünürken ve sahne kullanıyorsa dinlenir; telefon sabitken frame üretilmez.
- FPS hareket hızına göre seçilir; frame aralıkları ekran hızına eşit bölünür.

## Sahne formatı (öneri)
- Temel: katman, parçacık, parallax ve hazır efektler. Özel shader desteği sonradan değerlendirilecek.
- Her katmanın bir derinlik sırası vardır.

## Pil analizi ve uyarı (öneri)
- Sahne dosyası okunarak tahmin yapılır: oynama süresi, tetiklenme sıklığı, FPS, çizilen alan, üst üste binen katmanlar, sensör kullanımı.
- Sonuç üreticiye editörde, kullanıcıya uygulamadan önce gösterilir. Örnek: "Bu duvar kağıdı sürekli çalışıyor, normalden fazla pil tüketebilir."
- Uyarı engellemez.
- Tahmin katsayıları ölçüm uygulamasının sonuçlarından gelir; o zamana kadar yüzde veya saat değeri gösterilmez.

## Derinlik (öneri)
- Arka plan, saat ve ön plan nesnesi ayrı katmanlardır; saat ikisinin arasına çizilir.
- Fotoğraftan nesne ayırma yalnızca duvar kağıdı oluşturulurken, bir kez yapılır.
- Uygulamanın kendi saati ana ekran içindir. Saat, durağan sahnede dakikada bir frame ister.
- Sistemin saat widget'ı launcher'a aittir ve duvar kağıdının üstünde çizilir; nesnenin arkasına alınamaz.

## Kilit ekranı modları (öneri)
- **Derinlik modu (varsayılan):** kilit ekranında sahnenin ilk karesi sabit görsel olarak durur, derinliği telefon uygular. Kilit açılınca ana ekrandaki canlı duvar kağıdı aynı kareden başlar, yumuşakça hızlanır, yavaşlar, durur.
- **Hareket modu:** animasyon kilit ekranında oynar, kilit açılınca yavaşlayıp durur. Sistem derinliğinin çalışmadığı varsayılır.
- Her duvar kağıdı kendi varsayılan modunu belirtir; kullanıcı değiştirebilir.
- Tetikleyiciler hazır bir listeden seçilir (ekran açılınca, kilit açılınca, ana ekrana dönünce). Süre ve sıklık için öneri gösterilir, sınır konmaz.
- Risk: kilit ve ana ekranın kırpma, yakınlaştırma veya karartma farkı geçişte sıçrama yaratabilir.

## İlk örnek sahne (öneri)
- Barok, koyu arka planlı bir tablo; figürler ön plan katmanı.
- Geliştirme testi içindir, ürünün genel tarzını belirlemez.
- Hareket: jiroskopla figür ve arka plan katmanları arasında küçük parallax; isteğe bağlı ışık değişimi ve toz parçacıkları. Figürler deforme edilmez.
- Figürün arkasında açılan boşluk, oluşturma sırasında bir kez doldurulur.
- Yalnızca kullanım hakkı açık görseller kullanılır.
