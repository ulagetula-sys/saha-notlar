# Saha Notu — Android Studio Projesi

Bu, "Sahadaki Fazla Malzemeler" web uygulamasını gerçek bir Android uygulamasına
dönüştüren tam bir Android Studio projesidir. Uygulama tamamen çevrimdışı çalışır
(Excel/PDF kütüphaneleri dahi uygulamanın içine gömülüdür), sadece Google Fonts
yazı tiplerini indirmek için internet ister — internet yoksa sistem yazı tipine
otomatik düşer, uygulama yine çalışır.

## Kurulum

1. **Android Studio**'yu bilgisayarına kur (https://developer.android.com/studio) — ücretsizdir.
2. Bu klasörü (içindeki `app` klasörüyle birlikte) bir yere çıkar.
3. Android Studio'yu aç → **File > Open** → çıkardığın `android-project` klasörünü seç.
4. Android Studio ilk açılışta Gradle'ı senkronize edecek (internet ister, birkaç
   dakika sürebilir). Eğer "Gradle wrapper eksik / Use Gradle from..." gibi bir
   uyarı çıkarsa, **"OK"** ya da **"Fix"** diyerek Android Studio'nun bunu kendi
   kendine ayarlamasına izin ver.
5. Senkronizasyon bitince üstteki yeşil ▶ **Run** butonuna basarak telefonuna
   (USB ile bağlı, "Geliştirici seçenekleri > USB hata ayıklama" açık) doğrudan
   yükleyip deneyebilirsin.

## APK dosyası almak için

Menüden **Build > Build Bundle(s) / APK(s) > Build APK(s)** seçeneğine tıkla.
Derleme bitince sağ altta çıkan bildirimden **"locate"** linkine tıklayarak
`app/build/outputs/apk/debug/app-debug.apk` dosyasını bulabilirsin. Bu dosyayı
telefonuna atıp kurabilirsin (kurulumda "bilinmeyen kaynaklara izin ver"
demen gerekebilir).

## Bu projede neler var

- `app/src/main/assets/index.html` — uygulamanın tamamı (senin hazırladığımız
  saha notu aracı). Not/malzeme ekleme, fotoğraf, arama, kaydetme mantığının
  tamamı burada.
- `app/src/main/assets/libs/` — Excel ve PDF oluşturma kütüphaneleri, internet
  gerekmeden çalışsın diye uygulamanın içine gömülü.
- `MainActivity.kt` — WebView'ı kurar, kamera/galeri seçimini native olarak
  yönetir, ve `window.AndroidBridge` üzerinden JavaScript'e "gerçek dosya
  kaydetme" ve "gerçek Android paylaşım menüsü açma" yeteneği verir. Böylece
  "Kaydet ve İndir", "Excel", "PDF" butonları dosyayı telefonun gerçek
  İndirilenler klasörüne yazar; "WhatsApp'a Paylaş" butonu telefonun native
  paylaşım penceresini açar (sadece WhatsApp değil, yüklü tüm uygulamalar
  arasından seçim sunar).

## Uygulama içeriğini güncellemek istersen

`app/src/main/assets/index.html` dosyasını yeni bir sürümle değiştirip
projeyi tekrar derlemen yeterli — kodun geri kalanına dokunmana gerek yok.

## Paket adını / uygulama adını değiştirmek istersen

- Uygulama adı: `app/src/main/res/values/strings.xml` içindeki `app_name`.
- Paket adı (applicationId): `app/build.gradle` ve `AndroidManifest.xml`
  içindeki `com.sahanotu.app` — ikisini birden aynı şekilde değiştirmelisin,
  ayrıca `MainActivity.kt` içindeki `FILE_PROVIDER_AUTHORITY` sabitini de
  (`com.sahanotu.app.fileprovider`) güncellemen gerekir.
