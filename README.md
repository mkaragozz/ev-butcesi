# Ev Bütçesi

Gelir, gider, kredi, kredi kartı, fatura, alışveriş ve araç masraflarını takip eden ev bütçesi uygulaması. Telefona ve bilgisayara kurulur, internetsiz çalışır. Kayıtlar yalnızca kurulu olduğu cihazda, şifreli durur.

<p>
<img src="ekranlar/1-ozet.png" width="190" alt="Özet ekranı">
<img src="ekranlar/2-rapor.png" width="190" alt="Rapor ve yıllık grafik">
<img src="ekranlar/3-kartlar.png" width="190" alt="Kredi kartları">
<img src="ekranlar/4-cikti.png" width="190" alt="Çıktı ekranı">
</p>
<p><img src="ekranlar/6-bilgisayar.png" width="780" alt="Bilgisayarda özet ekranı"></p>

Görüntülerdeki bütün bilgiler örnektir.

## Kurulum

### **[Uygulamayı aç: mkaragozz.github.io/ev-butcesi](https://mkaragozz.github.io/ev-butcesi/)**

Dosya indirmek gerekmez. Adresi açıp ana ekrana ekleyin; sonra internetsiz de çalışır.

- **Android:** Chrome'da açın, **⋮** menüsünden **Uygulamayı yükle** veya **Ana ekrana ekle** deyin.
- **iPhone / iPad:** Safari'de açın, **Paylaş** düğmesinden **Ana Ekrana Ekle** deyin. Kayıtlara eklediğiniz simgeden açtıktan sonra başlayın.
- **Bilgisayar:** Chrome veya Edge'de açın, adres çubuğundaki **Yükle** simgesine tıklayın.

Tarayıcının site verilerini silmek kayıtları da siler. Ayda bir Ayarlar'dan yedek alın.

<details><summary>Kurulum dosyasıyla yüklemek isteyenler için</summary>

- [Android dosyası (APK, 4 MB, sürüm 1.5)](https://github.com/mkaragozz/ev-butcesi/raw/main/Ev-Butcesi.apk): Android 8.0 ve üstü. Telefon "bilinmeyen kaynak" izni ister. Uygulama kapalıyken de ödeme bildirimi verir.

İki yolla kurulan uygulamaların kayıtları ayrıdır. Geçmek için yedek alıp ötekine içe aktarın.
</details>

İlk açılışta bir parola belirlersiniz ve kurtarma kodu alırsınız. **Kodu bir kâğıda yazın.** Parola ve kod birlikte kaybolursa kayıtlar açılamaz.

## Neler yapar?

- Gelir ve giderleri aya göre toplar, kalanı gösterir; yılı grafikle özetler.
- Kredi kartı harcaması, taksit, ekstre ve kredi takibi yapar.
- Kira, fatura gibi düzenli ödemeleri tekrarlar ve hatırlatır.
- MTV, muayene, sigorta gibi araç giderlerini izler.
- Alışveriş listesi tutar, birikim hedeflerini gösterir.
- Fiş ve faturayı fotoğraftan okur, ürünleri fiyatıyla kaydeder, fişi arşivler. Google Lens'ten metin de alır.
- **Çıktı:** seçilen bölümleri yazdırır veya PDF, Excel, Word dosyası olarak kaydeder.
- Şifreli yedek alır ve yedekten geri yükler.
- Kategoriler, sekme adları, renk ve yazı boyu değiştirilebilir. Her sayfada yardım vardır.

## Güvenlik

- Kayıtlar ve fiş fotoğrafları AES-256-GCM ile şifrelenir. Anahtar, paroladan PBKDF2 (600.000 tur) ile türetilen anahtarla korunur.
- Hesap istemez, veri göndermez. İnternet adresinden kurulan sürüm yalnızca kendi dosyalarını indirmek ve güncellemek için bağlanır.
- Yedek dosyası şifrelidir. PDF, Excel, Word ve CSV çıktıları **şifresizdir**.

## Lisans

Bütün hakları saklıdır. Uygulama serbestçe kullanılabilir; kodu kopyalanamaz, değiştirilip dağıtılamaz. Kullanılan hazır parçaların lisansları `lisanslar/` klasöründedir.
