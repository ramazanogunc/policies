# Sudoku Gizlilik Politikası

**Son güncelleme:** 2 Aralık 2026
**Yürürlük tarihi:** 2 Aralık 2026
**Uygulama:** Sudoku (Android / iOS)
**Paket adı:** `com.ramo.sudoku`
**Geliştirici / Veri Sorumlusu:** Ramazan Ogunc
**İletişim:** [ramazanogunc@hotmail.com](mailto:ramazanogunc@hotmail.com)

Bu Gizlilik Politikası, Sudoku uygulamasını ("Uygulama") kullandığınızda hangi
verilerin işlendiğini, bu verilerin hangi amaçlarla kullanıldığını, kimlerle
paylaşıldığını ve haklarınızı açıklar. Uygulamayı kullanarak bu politikada
açıklanan uygulamaları kabul etmiş olursunuz.

## 1. Kısa Özet

- Oyun ilerlemeniz, istatistikleriniz ve tercihleriniz **cihazınızda yerel
  olarak** saklanır.
- Uygulamada **hesap oluşturma, üyelik veya giriş** yoktur. Adınız, e-posta
  adresiniz, telefon numaranız, kişileriniz, fotoğraflarınız veya konumunuz
  istenmez.
- Uygulama; hizmet kalitesini ölçmek ve hataları gidermek için **Firebase
  Analytics** ve **Firebase Crashlytics**, reklam göstermek için **Google
  AdMob** kullanır.
- Reklamların kişiselleştirilmesi cihaz ayarlarınızdan ve Google reklam
  ayarlarınızdan yönetilebilir.
- Verileriniz **satılmaz**.

## 2. Cihazınızda Saklanan Veriler

Aşağıdaki bilgiler yalnızca cihazınızda, uygulamaya özel yerel depolama alanında
(`shared_preferences`) tutulur ve tarafımızca bir sunucuya aktarılmaz:

- Tema tercihi (aydınlık / karanlık)
- Devam eden oyun durumu (tahta, süre, hata sayısı, ipucu hakkı)
- Oyun istatistikleri (oynanan/tamamlanan oyun sayısı, en iyi süreler, gün serisi)
- Son 50 oyunun özet geçmişi (zorluk, süre, hata sayısı, tarih, kazanma durumu)
- Ses, titreşim, süre gösterimi, hata sınırı ve vurgulama tercihleri

Bu veriler siz uygulama verilerini temizleyene veya Uygulamayı cihazınızdan
kaldırana kadar cihazınızda kalır. Uygulama üzerinden bu verileri
temizleyebilirsiniz.

## 3. Toplanan ve İşlenen Veriler

### 3.1 Firebase Analytics (kullanım analizi)

Uygulama, özelliklerin nasıl kullanıldığını anlamak ve deneyimi iyileştirmek
için Firebase Analytics kullanır. Kaydedilen olaylar şunlardır:

| Olay | Kaydedilen parametreler |
| --- | --- |
| `game_start` | Zorluk seviyesi |
| `game_continue` | Zorluk seviyesi |
| `game_complete` | Zorluk, süre (saniye), hata sayısı, kullanılan ipucu sayısı |
| `game_over` | Zorluk, süre (saniye), hata sayısı, kullanılan ipucu sayısı |
| Ekran görüntüleme | Açılan ekranın adı |

Ayrıca Firebase Analytics, SDK'sı aracılığıyla otomatik olarak şu teknik
bilgileri toplayabilir:

- Uygulama örneği kimliği (app instance ID)
- Cihaz modeli, işletim sistemi ve sürümü
- Uygulama sürümü ve dili
- Yaklaşık konum (IP adresinden türetilen ülke/şehir düzeyinde)
- Oturum süresi ve uygulama içi etkileşimler

Bu veriler kişisel kimliğinizle doğrudan ilişkilendirilmez; anonim veya
sözde-anonim kullanım istatistikleri olarak işlenir.

### 3.2 Firebase Crashlytics (hata raporlama)

Uygulama çöktüğünde veya beklenmeyen bir hata oluştuğunda, hatayı tespit edip
gidermek için Firebase Crashlytics kullanılır. Bu kapsamda şunlar işlenebilir:

- Hata mesajı ve yığın izi (stack trace)
- Hatanın oluştuğu ekran ve uygulama durumu
- Cihaz modeli, işletim sistemi sürümü, uygulama sürümü
- Çökme anındaki teknik tanılama bilgileri

Crashlytics raporları kişisel veri içermeyecek şekilde yapılandırılmıştır;
kullanıcı adı, e-posta veya oyun içeriği hata raporlarına eklenmez.

### 3.3 Google AdMob (reklamlar)

Uygulama, ücretsiz kalabilmek için Google AdMob üzerinden banner ve geçiş
(interstitial) reklamları gösterir. AdMob ve reklam ortakları şunları
işleyebilir:

- Reklam kimliği (Android Advertising ID / iOS IDFA)
- IP adresi ve IP'den türetilen yaklaşık konum
- Cihaz türü, işletim sistemi, dil ve uygulama sürümü
- Gösterilen reklamlar, reklam tıklamaları ve görüntüleme verileri
- Reklamların kişiselleştirilmesi ve sıklık sınırlaması için kullanılan teknik veriler

Reklamlar, yürürlükteki mevzuata ve geçerli izinlerinize göre kişiselleştirilmiş
veya kişiselleştirilmemiş olarak sunulabilir.

### 3.4 Uzak yapılandırma

Uygulama, reklamların etkin olup olmadığını öğrenmek için GitHub üzerinde
barındırılan bir yapılandırma dosyasını (`config.json`) indirir. Bu istek
sırasında GitHub, standart sunucu günlüklerinin bir parçası olarak IP adresinizi
ve istek bilgilerini kendi gizlilik politikası kapsamında işleyebilir. Bu
dosyada kişisel veriniz gönderilmez veya saklanmaz.

## 4. İşleme Amaçları ve Hukuki Dayanaklar

| Amaç | Hukuki dayanak (KVKK / GDPR) |
| --- | --- |
| Oyunun çalışması, ilerlemenin cihazda saklanması | Sözleşmenin ifası / meşru menfaat |
| Kullanım istatistikleriyle ürünü iyileştirme | Meşru menfaat (GDPR md. 6/1-f) |
| Çökme ve hata raporlarını inceleme, güvenliği sağlama | Meşru menfaat |
| Reklam gösterme ve reklam performansını ölçme | Meşru menfaat / geçerli izinler |
| Kişiselleştirilmiş reklam sunma | Açık rıza (rıza gereken bölgelerde) |

Kişiselleştirilmiş reklamlara ilişkin rızanızı cihaz ayarlarınızdan veya Google
reklam ayarlarından geri çekebilirsiniz. Rızanın geri çekilmesi, geri çekme
öncesinde yapılan işlemlerin hukukiliğini etkilemez.

## 5. Üçüncü Taraf Hizmet Sağlayıcılar

Veriler, aşağıdaki Google hizmetleri aracılığıyla işlenebilir. Bu hizmetlerin
kendi gizlilik politikaları geçerlidir:

| Sağlayıcı | Hizmet | Gizlilik politikası |
| --- | --- | --- |
| Google LLC | Firebase Analytics | https://firebase.google.com/support/privacy |
| Google LLC | Firebase Crashlytics | https://firebase.google.com/support/privacy |
| Google LLC | Google AdMob | https://policies.google.com/privacy |
| GitHub, Inc. | Yapılandırma dosyası barındırma | https://docs.github.com/site-policy/privacy-policies/github-privacy-statement |

Bu sağlayıcılar verileri kendi altyapılarında ve kendi saklama süreleri boyunca
işleyebilir. Verileriniz reklam amacıyla üçüncü taraflara **satılmaz**.

## 6. Reklamlar ve Kişiselleştirme Tercihleri

- **Android:** Google Ayarlar → Google → Reklamlar bölümünden reklam kimliğini
  sıfırlayabilir veya kişiselleştirilmiş reklamları kapatabilirsiniz.
- **iOS:** Ayarlar → Gizlilik ve Güvenlik → İzleme bölümünden uygulamaların
  izleme iznini yönetebilirsiniz. Ayrıca Ayarlar → Gizlilik ve Güvenlik →
  Apple Reklamcılık bölümünden kişiselleştirilmiş reklamları sınırlayabilirsiniz.
- Google reklam ayarları: https://adssettings.google.com

Kişiselleştirilmiş reklamları kapattığınızda reklamlar gösterilmeye devam
edebilir; ancak bunlar ilgi alanlarınıza göre kişiselleştirilmez.

## 7. Çocukların Gizliliği

Uygulama 13 yaşın altındaki çocuklara yönelik değildir ve bilerek 13 yaşın
altındaki çocuklardan kişisel veri toplamaz. Yürürlükteki mevzuatın daha yüksek
bir yaş sınırı öngördüğü bölgelerde (örneğin AEA'da 16 yaş), bu sınır esas
alınır. Bir çocuğun bize kişisel veri sağladığını düşünüyorsanız bizimle
iletişime geçin; ilgili verileri makul süre içinde sileriz.

## 8. Veri Saklama Süreleri

- **Cihazdaki veriler:** Uygulama verilerini temizleyene veya Uygulamayı
  kaldırana kadar.
- **Firebase Analytics:** Google'ın varsayılan saklama ayarlarına göre en fazla
  14 ay (yapılandırmaya bağlı olarak 2 ay da olabilir).
- **Firebase Crashlytics:** Çökme raporları varsayılan olarak yaklaşık 90 gün
  saklanır.
- **AdMob:** Google'ın kendi saklama politikalarına tabidir.
- **E-posta iletilerse:** Talebinizin sonuçlandırılması için gerekli makul süre
  boyunca saklanır.

Saklama süresi dolan veriler silinir veya anonim hale getirilir.

## 9. Veri Güvenliği

Verilerin korunması için makul teknik ve idari önlemler alınır:

- Tüm üçüncü taraf hizmetlerle iletişim HTTPS üzerinden şifrelenir.
- Yalnızca hizmetin çalışması için gerekli veriler işlenir.
- Firebase ve AdMob erişimleri Google'ın güvenlik altyapısı ve hesap
  güvenliği önlemleriyle korunur.

Bununla birlikte, internet üzerinden hiçbir iletimin veya elektronik saklamanın
%100 güvenli olduğu garanti edilemez.

## 10. Haklarınız

KVKK (Türkiye) ve GDPR (Avrupa Ekonomik Alanı) kapsamında, geçerli olduğu
ölçüde aşağıdaki haklara sahipsiniz:

- Kişisel verilerinizin işlenip işlenmediğini öğrenme
- İşlenen veriler hakkında bilgi talep etme
- Verilerin düzeltilmesini veya silinmesini isteme
- İşlemeye itiraz etme ve kısıtlama talep etme
- Veri taşınabilirliği
- Rızanızı geri çekme
- Yetkili denetim makamına şikâyette bulunma

Talepleriniz için **ramazanogunc@hotmail.com** adresine yazabilirsiniz.
Cihazınızdaki tüm yerel verileri, cihaz ayarlarından uygulama verilerini
temizleyerek veya Uygulamayı kaldırarak silebilirsiniz. Firebase tarafındaki
verilerin silinmesi için de aynı adresten talep gönderebilirsiniz; talebinizi
doğrulamak için ek bilgi isteyebiliriz.

## 11. Uluslararası Veri Aktarımı

Google ve GitHub, verileri Türkiye ve Avrupa Ekonomik Alanı dışındaki
sunucularda işleyebilir. Bu aktarımlar, sağlayıcıların standart sözleşme
hükümleri ve yürürlükteki mevzuatın öngördüğü güvenceler kapsamında yapılır.
Verilerinizin işlendiği ülkelerdeki koruma seviyesi bulunduğunuz ülkeden farklı
olabilir.

## 12. Politika Değişiklikleri

Bu Gizlilik Politikası zaman zaman güncellenebilir. Önemli değişikliklerde
güncel politika, yeni yürürlük tarihiyle birlikte bu sayfada yayımlanır.
Uygulamayı kullanmaya devam etmeniz, güncellenmiş politikayı kabul ettiğiniz
anlamına gelir.

## 13. İletişim

Gizlilikle ilgili soru, talep veya şikâyetleriniz için:

**E-posta:** [ramazanogunc@hotmail.com](mailto:ramazanogunc@hotmail.com)
**Geliştirici:** Ramazan Ogunc
**Uygulama:** Sudoku (`com.ramo.sudoku`)
