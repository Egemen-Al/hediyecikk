# ADR-0001: Tek HTML dosyası + Canvas 2D nokta bulutu

**Durum:** Kabul edildi
**Tarih:** 2026-12-05

## Bağlam
Hediye olarak gönderilecek, kodla çizilmiş bir zambak buketi istiyoruz (referans: "Send them this code instead of flowers" videoları). Alıcı dosyayı telefonda ya da bilgisayarda hiçbir kurulum yapmadan açabilmeli. Görsel olarak tüylü kenarlı, benekli, 3 boyutlu çiçekler ve gri ışık izleriyle oluşan bir açılış gerekiyor.

## Karar
Bağımlılığı olmayan tek bir `index.html` yazılacak. Sahne prosedürel nokta bulutu olarak üretilecek ve Canvas 2D `ImageData` tamponuna kendi z-buffer'ımızla basılacak.

## Değerlendirilen seçenekler

| | A: Canvas 2D + kendi z-buffer'ımız | B: Three.js / WebGL | C: Önceden çizilmiş görsel/video |
|---|---|---|---|
| Karmaşıklık | Orta | Orta | Düşük |
| Bağımlılık | Yok | CDN ya da paket | Yok |
| Çevrimdışı açılış | Evet | CDN olmadan hayır | Evet |
| Dosya boyutu | ~20 KB | +600 KB | MB'larca |
| "Kodla yapıldı" hissi | Tam | Tam | Yok |

**A — seçildi:** Tek dosya, her yerde açılır. 300 bin noktayı 60 fps'de çizebiliyor. Bunun bedeli, ışıklandırmanın noktalara bir kez işlenmesi; döndürünce değişmiyor.
**B:** Daha güçlü bir ışıklandırma sunardı ama dış kütüphane ve internet bağlantısı gerektirir.
**C:** Hediyenin "kod" olma fikrini ortadan kaldırır.

## Sonuçlar
- Kolaylaşan: paylaşmak (tek dosya), çiçek türü ya da renk eklemek (`lily()`, `bud()`, `leaf()` fonksiyonları).
- Zorlaşan: gerçek zamanlı ışık ve gölge, çok büyük ekranlarda doluluk (çözünürlük ~2,4 MP ile sınırlandı).
- İleride bakılacak: farklı çiçek türleri, kişiye özel renk paletleri, paylaşım linki.
