# Akıllı Kampüs – Fotoğraflı ve Konum Tabanlı Sorun Bildirim Uygulaması

Kampüs içerisindeki altyapı, elektrik, internet, temizlik ve sınıf donanımı gibi sorunların fotoğraflanarak GPS konum ve açık adres bilgisiyle cihazda kalıcı olarak kaydedilmesini sağlayan React Native (Expo) mobil uygulamasıdır.

## Özellikler

- **Kamera ve Galeri Erişimi:** `expo-image-picker` ile anlık fotoğraf çekme veya galeriden görsel seçme ve izin yönetimi.
- **Konum ve Adres Çözümleme (Reverse Geocoding):** `expo-location` ile GPS koordinatlarının (enlem, boylam) alınması ve açık adrese dönüştürülmesi.
- **Hibrit Kalıcı Depolama:** Bildirim metinlerinin `AsyncStorage`, fotoğraf dosyalarının ise `expo-file-system` ile kalıcı uygulama dizininde saklanması.
- **Listeleme, Arama ve Kategori Filtreleme:** Kayıtlı bildirimler arasında anahtar kelime ile arama ve kategori bazlı filtreleme.
- **Harita Üzerinde Konum Gösterimi:** `react-native-maps` (`MapView` & `Marker`) ile bildirim detayında konum işaretleme ve harici harita uygulamasına yönlendirme.
- **Dokunsal Geri Bildirim:** `expo-haptics` ile kayıt sonrası titreşim geri bildirimi.

## Kullanılan Teknolojiler

- React Native & Expo
- Expo Router (Dosya tabanlı navigasyon)
- `expo-image-picker`
- `expo-location`
- `expo-file-system`
- `@react-native-async-storage/async-storage`
- `react-native-maps`
- `expo-haptics`

## Kurulum ve Çalıştırma

```bash
# Bağımlılıkları yükleyin
npm install

# Expo geliştirme sunucusunu başlatın
npx expo start --go --clear