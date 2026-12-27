# Fatura Takip MVP

## Kurulum
1. ZIP dosyasını bilgisayarında aç.
2. `index.html`, `manifest.json` ve `sw.js` dosyalarını aynı klasörde tut.
3. Bu dosyaları HTTPS destekleyen bir statik siteye yayınla (ör. GitHub Pages).
4. iPhone'da Safari ile yayınlanan adresi aç.
5. Paylaş > Ana Ekrana Ekle seçeneğini kullan.

## Özellikler
- iPhone kamerasıyla fotoğraf çekme veya galeriden görsel seçme
- Tesseract.js ile tarayıcıda Türkçe + İngilizce OCR
- Tarih, fatura no, firma, açıklama, net, KDV, toplam ve para birimi için basit alan çıkarımı
- Okunan alanları elle düzeltme
- Excel (.xlsx) dışa aktarma

## Sınırlamalar
- Bu ilk prototiptir. OCR ve alan çıkarımı her faturada doğru sonuç vermez; kaydetmeden önce kontrol edin.
- PDF doğrudan okunmaz; görsel dosyası gerekir.
- Kayıtlar sadece açık oturumda bellekte tutulur. Sayfa yenilenirse veya kapanırsa liste kaybolur; Excel'i önce indirin.
- İlk açılışta OCR ve Excel kütüphaneleri CDN üzerinden yüklenir; internet gerekir.
- PWA olarak ana ekrana eklemek için HTTPS üzerinde yayınlanmalıdır.
- App Store uygulaması değildir.
