# UcuzaCebinde Android · v0.2

Bağımsız deneme sürümü. UcuzaCebinde ekibinin incelemesi için hazırlanmıştır. Resmî uygulama değildir.

Yazarken ürün önerileri, yaygın yazım hatalarını düzeltme, kategoriye göre filtreleme, mağaza fiyatları ve parça uyumluluğu tek uygulamada.

## Ekranlar

<img src="home.png" width="23%" alt="Keşfet"> <img src="search.png" width="23%" alt="Arama"> <img src="filters.png" width="23%" alt="Filtreler"> <img src="conflict.png" width="23%" alt="Uyumluluk">

Test ekranlarındaki fiyatlar örnek veri anına aittir. Gerçek cihaz testi yapılmadı.

Android 8.0 ve üzeri için Java ile geliştirilmiş deneme uygulaması. Paket adı `com.ucuzacebinde.mobil`. Android'in kendi arayüz bileşenlerini kullanır.

## Kullanım
Önce UcuzaCebinde-GitHub.zip dosyasını indirip çıkarın.

Keşfet veya Ürünler bölümünde bir parça arayın. Ürüne dokunarak mağaza fiyatlarını karşılaştırın. Mağaza ve paylaşım bağlantıları harici uygulamalarda açılır. Her kategoriden bir parça seçilebilir. PC Kur bölümündeki toplam son kaydedilmiş fiyatlardan hesaplanır. Uyumluluk bilgileri uygulamaya sitenin servisinden gelir. Tam sistem fiyatını siteden doğrulayın. Ürün görseli yüklenmezse kategori resmi görüntülenir.

Favoriler, sistem seçimi ve fiyat takibi bu cihazda saklanır. Fiyat takibi isteğe bağlıdır. Bildirimler açıldığında Android, internet bağlantısı varken yaklaşık 12 saatte bir kontrol planlar. İşletim sistemi çalışmayı erteleyebilir. Yeniden başlatmadan sonra takvimi yenilemek için uygulamayı açın. Bir ürünü favorilerden kaldırmak takibini durdurur.

## Teknik bilgi

Uygulama herkese açık www.ucuzacebinde.com/search ve /urun/ sayfalarını jsoup 1.18.3 ile okur. Site HTML yapısı değişirse Catalog.java içindeki seçiciler güncellenmelidir. Ürün görselleri sitenin CDN'inden alınır. Logo ile kategori görselleri UcuzaCebinde sitesinden alınmıştır. jsoup lisansı assets klasöründe bulunur.

## Derleme

Android Studio'da bu klasörü açın. JDK 17, Android SDK 35, Gradle 8.9 ve Android Gradle Plugin 8.7.3 ile yapılandırılmıştır. Gradle yüklüyse proje kökünde `gradle :app:assembleDebug` çalıştırın. Gradle sarmalayıcısı pakete dahil değildir.

Alternatif olarak Linux üzerinde ANDROID_HOME yolunu tanımlayıp Android SDK Platform 35, Build Tools 35.0.0, JDK 17 veya 21 ve zip kuruluyken `bash build.sh` komutunu çalıştırın. Bu betik deneme anahtarı oluşturur ve imzayı doğrular. Anahtar kaynak arşivinde bulunmaz. Kendi anahtarınızla imzalanmış paket farklı bir test anahtarının üstüne kurulamaz. Mağaza yayını için kendi kalıcı anahtarınızı ve farklı bir sürüm kodu kullanın.

## 0.2 değişiklikleri

Yazarken yerel öneriler görünür. İnternetle güncel arama sonuçları ve teklifler yüklenir. Yazım hatası düzeltmesi sınırlı bir sözlük kullanır. İstenmeyen düzeltmeyi “Yazdığımı ara” ile geri alabilirsiniz. Filtreler ekranında kategori seçerek teknik ölçütlere ulaşabilirsiniz. PC Kur bölümünde seçilen parçalar için uyumluluk bilgilerini genişletebilirsiniz. Site yalnızca veri dönen kuralları denetler. Veriler ve bağlantılar sitenin sayfa yapısı veya servisleri değiştiğinde güncelleme gerektirebilir.
