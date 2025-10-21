# 🗺️ Tarla Değerleme Uygulaması (MapToPrice)

OpenStreetMap üzerinde tarla sınırlarını çizerek alan hesaplayan ve m² fiyatına göre toplam değer çıkaran web uygulaması.

## 🌟 Özellikler

- ✅ **Tamamen Ücretsiz**: API Key gerektirmez, hemen kullanıma hazır
- 📐 **Kare/Dikdörtgen Çizim**: Basit tarla sınırları için hızlı çizim
- 🔷 **Serbest Poligon Çizim**: Düzensiz şekilli tarlalar için hassas sınır belirleme
- 📊 **Otomatik Alan Hesaplama**: Turf.js ile m² cinsinden hassas alan hesaplama
- 💰 **Değer Hesaplama**: Girilen m² fiyatına göre toplam tarla değeri
- 🛰️ **Uydu Görüntüsü**: Esri World Imagery ile gerçek arazi görüntüsü
- ✏️ **Düzenlenebilir Şekiller**: Çizilen şekilleri hareket ettirme ve düzenleme imkanı
- 🎨 **Modern Arayüz**: Kullanıcı dostu, responsive tasarım

## 🚀 Kurulum

### 1. Uygulamayı Çalıştırma

API Key gerekmez! `index.html` dosyasını tarayıcınızda açmanız yeterli:

```bash
# Tarayıcıda açmak için:
open index.html

# veya Live Server kullanıyorsanız:
# VS Code'da sağ tık > Open with Live Server
```

## 📖 Kullanım

1. **Çizim Aracı Seçin**
   - Kare/dikdörtgen çizmek için "📐 Kare/Dikdörtgen Çiz" butonuna tıklayın
   - Serbest şekil için "🔷 Serbest Poligon Çiz" butonuna tıklayın

2. **Tarla Sınırlarını Çizin**
   - Harita üzerinde tarlanızın sınırlarını çizin
   - Dikdörtgen: İki köşe noktasına tıklayın
   - Poligon: Her köşe noktasına tıklayın, bitirmek için ilk noktaya tıklayın

3. **M² Fiyatını Girin**
   - Yan paneldeki "Metrekare Fiyatı" alanına m² başına fiyatı girin

4. **Hesapla**
   - "💰 Hesapla" butonuna tıklayın
   - Sonuçlar otomatik olarak gösterilecektir:
     - Alan (m²)
     - M² Fiyatı
     - Toplam Değer

5. **Yeni Hesaplama**
   - Yeni bir alan çizmek için tekrar çizim aracını seçin
   - Tüm şekilleri temizlemek için "🗑️ Şekilleri Temizle" butonuna tıklayın

## 🛠️ Teknik Detaylar

- **Teknoloji**: Vanilla JavaScript (Framework kullanılmadı)
- **Harita**: Leaflet.js + OpenStreetMap
- **Uydu Görüntüsü**: Esri World Imagery
- **Çizim**: Leaflet.draw Plugin
- **Alan Hesaplama**: Turf.js (jeospatial analiz kütüphanesi)
- **API Key**: Gerekmiyor! Tamamen ücretsiz
- **Responsive**: Mobil ve masaüstü uyumlu

## 📝 Not

- Alan hesaplamaları Turf.js tarafından yapılır ve oldukça hassastır
- Çizilen şekiller düzenlenebilir (köşe noktalarını sürükleyin)
- Haritanın sağ üst köşesindeki düzenleme ikonları ile şekilleri düzenleyebilir/silebilirsiniz
- Tek seferde bir şekil üzerinde çalışılır (yeni şekil çizdiğinizde önceki otomatik kaldırılır)
- İnternet bağlantısı gereklidir (harita tile'ları CDN'den yüklenir)

## 📄 Lisans

Bu proje kişisel kullanım için geliştirilmiştir.

## 🤝 Katkıda Bulunma

Önerileriniz ve katkılarınız için pull request gönderebilirsiniz!

---

**Geliştirici Notu**: Bu uygulama basit HTML/CSS/JavaScript kullanılarak geliştirilmiştir ve herhangi bir backend veya veritabanı gerektirmez.