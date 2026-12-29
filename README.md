# Terekli Kask · Çevrimdışı haritalar

Terekli Kask Navigasyon uygulamasının indirdiği çevrimdışı harita paketleri.
Uygulamada **Ayarlar → Haritalar** ekranından indirilir; bu sayfadan elle indirmeye gerek yoktur.

- `haritalar.json`: uygulamanın okuduğu harita listesi (ad, tarih, boyut, adres, SHA-256 özeti).
- Harita dosyaları (`.pmtiles`) [sürümlerde](https://github.com/tereklikask/tereklikask-haritalar/releases) durur.

## Yeni harita eklemek ya da güncellemek

1. Bölgeyi [Protomaps](https://docs.protomaps.com/basemaps/downloads) günlük dosyasından kes
   (köşeler: batı, güney, doğu, kuzey):

   ```bash
   pmtiles extract https://build.protomaps.com/YYYYAAGG.pmtiles trakya-istanbul.pmtiles --bbox=25.90,40.00,30.00,42.15 --maxzoom=15
   ```

2. Dosyayı `<id>-<tarih>` etiketli yeni bir sürüme ekle. Dosya 2 GB'tan küçük olmalı.
3. `haritalar.json` içinde `tarih`, `url`, `boyut` ve `sha256` değerlerini güncelle ya da yeni kayıt ekle.
   `id` bir kez belirlendikten sonra değişmemeli; uygulama güncellemeyi buna göre bulur.

Önce dosyayı yayınla, sonra listeyi değiştir. Eski sürümü bir süre silme; indirmesi süren cihazlar olabilir.

## Kaynak ve lisans

Harita verisi © [OpenStreetMap katkıda bulunanlar](https://www.openstreetmap.org/copyright), [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) lisansıyla.
Paketler [Protomaps Basemap](https://github.com/protomaps/basemaps) dosyalarından kesilmiştir; Natural Earth verisi de içerir.
