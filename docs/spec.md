# Teknik şartname (taslak)

"Kesin" dışındaki maddeler öneridir ve ölçüm sonuçlarına göre değişebilir.

## Kesin
- Platform: Android
- Öncelik: en düşük pil ve kaynak tüketimi
- Düşük yenileme hızında da akıcı görünen hareket

## Runtime (öneri)
- `WallpaperService` üzerinde çalışır.
- Görünmezken CPU ve GPU işi yapmaz.
- Sahne değişmiyorsa yeni frame üretmez.
- Kısa süre oynat, yavaşlat, dur (tetikleyici kilit ekranı moduna bağlı).
- FPS hareket hızına göre seçilir; frame aralıkları ekran hızına eşit bölünür.

## Sahne formatı (öneri)
- Serbest kod veya shader yok: katman, parçacık, parallax ve hazır efektler.
- Her katmanın bir derinlik sırası vardır.
- Editör duvar kağıdı başına tahmini pil maliyeti gösterir.

## Derinlik (öneri)
- Arka plan, saat ve ön plan nesnesi ayrı katmanlardır; saat ikisinin arasına çizilir.
- Fotoğraftan nesne ayırma yalnızca duvar kağıdı oluşturulurken, bir kez yapılır.
- Uygulamanın kendi saati ana ekran içindir. Saat, durağan sahnede dakikada bir frame ister.
- Sistemin saat widget'ı launcher'a aittir ve duvar kağıdının üstünde çizilir; nesnenin arkasına alınamaz.

## Kilit ekranı modları (öneri)
- **Derinlik modu (varsayılan):** kilit ekranında sahnenin ilk karesi sabit görsel olarak durur, derinliği telefon uygular. Kilit açılınca ana ekrandaki canlı duvar kağıdı aynı kareden başlar, yumuşakça hızlanır, yavaşlar, durur.
- **Hareket modu:** animasyon kilit ekranında oynar, kilit açılınca yavaşlayıp durur. Sistem derinliğinin çalışmadığı varsayılır.
- Her duvar kağıdı kendi varsayılan modunu belirtir; kullanıcı değiştirebilir.
- Tetikleyiciler hazır bir listeden seçilir (ekran açılınca, kilit açılınca, ana ekrana dönünce). Süre ve sıklık sınırını runtime koyar.
- Risk: kilit ve ana ekranın kırpma, yakınlaştırma veya karartma farkı geçişte sıçrama yaratabilir.

## İlk örnek sahne (öneri)
- Barok, koyu arka planlı bir tablo; figürler ön plan katmanı.
- Hareket: yavaş ışık değişimi, hafif toz parçacıkları, çok küçük parallax. Figürler deforme edilmez.
- Yalnızca kullanım hakkı açık görseller kullanılır.
