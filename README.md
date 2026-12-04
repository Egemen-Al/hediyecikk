# hediyecik 🌸

**Canlı:** https://egemen-al.github.io/hediyecikk/

Çiçek yerine kod: siyah ekranda kendi kendine oluşan bir stargazer zambak buketi.

## Nasıl açılır
`index.html` dosyasına çift tıkla, tarayıcıda açılır. Kurulum ya da internet bağlantısı gerekmez.

## Mesaj eklemek
Adresin sonuna `?mesaj=` yaz:

```
index.html?mesaj=Seni seviyorum
```

Buket tamamlanınca mesaj alt kısımda belirir.

## Etkileşim
- **Sürükle / parmakla kaydır:** buketi döndür
- **Çift tıkla / çift dokun:** animasyonu baştan oynat

## Telefon
Telefonda nokta sayısı yarıya iner ve çizim çözünürlüğü düşer. Cihaz yine de yavaşsa sayfa kaliteyi kendiliğinden biraz daha düşürür. Buket dikey ekranı dolduracak şekilde büyür.

## Nasıl çalışıyor
- Bütün sahne yaklaşık 290 bin 3B noktadan oluşur: taç yapraklar, benekler, kenar tüyleri, erkek ve dişi organlar, saplar, yapraklar ve tomurcuklar.
- Geometri açılışta bir kez üretilir. Her karede noktalar döndürülür ve z-buffer ile tek bir piksel tamponuna basılır (WebGL ya da kütüphane kullanılmaz).
- Her nokta 3 anahtar karede saklanır: kapalı tomurcuk, yarı açık ve açık. Çiçek açılırken nokta bu kareler arasından geçen bir eğri üzerinde ilerler.
- Açılış sırası: sap aşağıdan yukarı büyür, yapraklar kıvrık halden açılır, tomurcuklar belirip çiçeğe döner. Ardından erkek organlar uzar, tüyler filizlenir ve polen saçılır.
- Sürekli hareket: buket rüzgârda sallanır, yaprak uçları titrer, çiçekler hafifçe nefes alır, havada polen tanecikleri süzülür.

Mimari kararlar: `docs/adr/0001-tek-dosya-nokta-bulutu.md`
