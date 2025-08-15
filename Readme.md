# 🌦️ Hava Durumu Uygulaması

Bu proje, **OpenWeatherMap API** kullanarak herhangi bir şehir için güncel hava durumu bilgisini getiren basit bir web uygulamasıdır.  
HTML, CSS ve JavaScript ile geliştirilmiştir.

## 🚀 Özellikler
- Şehir adı girerek anlık hava durumu sorgulama
- **OpenWeatherMap API** entegrasyonu
- Hava durumu simgesi, sıcaklık, hissedilen sıcaklık, nem ve rüzgar hızı bilgileri
- Türkçe dil desteği (`lang=tr`)
- Responsive (mobil uyumlu) tasarım
- **Enter** tuşu ile sorgulama desteği

## 📂 Proje Dosyaları
- **index.html** → Uygulamanın HTML, CSS ve JavaScript kodları tek dosyada yer alıyor.
- Harici kütüphane kullanılmamaktadır.

## 🔑 API Anahtarı
Bu proje **OpenWeatherMap** üzerinden çalışmaktadır.  
API anahtarınızı almak için:
1. [OpenWeatherMap](https://openweathermap.org/) sitesine gidin.
2. Ücretsiz hesap oluşturun.
3. "API Keys" bölümünden anahtarınızı kopyalayın.
4. `apikey` değişkenine kendi API anahtarınızı yazın:
   ```javascript
   const apikey = "BURAYA_KENDİ_API_ANAHTARINIZ";
📦 Kurulum ve Kullanım
Bu projeyi indirin veya kopyalayın.

API anahtarınızı apikey değişkenine ekleyin.

index.html dosyasını tarayıcıda açın.

Şehir adını girip Sorgula butonuna tıklayın veya Enter tuşuna basın.

📸 Ekran Görüntüsü

⚠️ Notlar
API ücretsiz sürümünde dakika başına istek limiti vardır.

Şehir adı yanlış girildiğinde hata mesajı gösterilir.

Mobil cihazlarda da sorunsuz çalışır.

📄 Lisans
Bu proje MIT lisansı ile paylaşılmıştır.