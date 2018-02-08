# Sürüm 2.7.0 #

Bu, en azından Java 8 gerektiren bir hata düzeltme ve geliştirme sürümüdür.

Daha önemli geliştirmelerden bazıları şunları içerir:

 *  Varsayılan tarayıcı olarak başlatılır - bu, ZAP üzerinden Proxy de önceden yapılandırılmış ZAP tarayıcılarını başlatmanıza ve ZAP kök sertifikanız nedeniyle sertifika uyarılarını yoksaymanıza izin verir.
 *  ZAP'ın birden çok adres / bağlantı noktasında dinlemesine izin ver
 *  Destek Sunucu Adı Göstergesi
 *  Güncellenmiş NTLM motoru uygulaması - Bu, alanların doğrulandığı durumları düzeltir ve diğer (sunucular) NTLM uygulamaları ile birlikte çalıştırılabilirliği geliştirir
 *  Bir sürü yeni API bitiş noktası - ayrıntılar için aşağıya bakın

Bu sürümle ilgili herhangi bir sorun yaşarsanız, sağladığınız tüm sorunlara eklemeniz gereken ZAP kurulumunuz hakkında önemli bilgiler sağlayan, yeni bir 'Yardım/Destek Bilgisi...' menü öğesi olduğunu da unutmayın.

## Geliştirmeler: ##

 *  Konu 1015 : Destek Sunucu Adı Göstergesi
 *  Konu 1313 : Örümcek - Ayrıştırılabilir yanıtların boyut sınırını yapılandırmaya izin ver
 *  Konu 1604 : Politika dosyasını API ile içe aktarma
 *  Konu 1620 : Risk seviyesine göre gruplandırılmış uyarıların sayısını bulmak için bitiş noktası ekle
 *  Konu 1681 : 'Aktif Tarama' seçeneğini, son n isteğini ilk olanlar yerine göstermek için değiştirin
 *  Konu 2411 : Dinamik SSL kök CA sertifikasının süresi dolduysa uyar
 *  Konu 2615 : Yüksek Riskli Öğeleri Göstermek için ZAP Raporlarını Filtrelemek
 *  Konu 3040 : Parametre sekmesi içeriğini dışa aktar
 *  Konu 3101 : Eklentilerin Semantik Sürüm Oluşturma'yı kullanmasına izin ver
 *  Sorun 3156: Varsayılan atık veri toplayıcısı olarak G1 kullanın
 *  Sorun 3253 : Her Bağlam Başına URL'leri Dışa Aktar
 *  Sorun 3365 : Arttırılma : Ekstra Global Dışa Aktarma varsayılan yollar
 *  Sorun 3367 : ZAP'ın ana sayfa dir yolunu ZAP API vasıtasıyla açıklama
 *  Sorun 3374 : Daha fazla kullanıcı için uygun sütun genişlikleri ayarlamak
 *  Sorun 3381 : i18n Ana Eklenti İsimleri
 *  Sorun 3387 : Esc tuşunun AbstractFormDialog 'u kapatmasına izin ver
 *  Sorun 3392 : Ağ tarafından gönderilen bütün mesajları göster
 *  Sorun 3395: Bir oturum ile anonim olarak taramak için seçenek ekle
 *  Sorun 3398 : Küresel komut dosyası değişkenlerinin değerinin limitini arttırma
 *  Sorun 3404 : OWASP CSRF Guard için yeni Varsayılan CSRF Tokeni ekleme
 *  Sorun 3408 : Seçenekler sıfırlanırken hata işlemeyi iyileştirme
 *  Sorun 3443 : Uyarılar seçeneklerini ZAP API vasıtasıyla açıklama
 *  Sorun 3446 : Geliştirme: Bağlam Menüsü aracılığı ile bir Site Haritasını dışa aktarma kabiliyeti ekleme
 *  Sorun 3457 : Ana görünüm "url'lerini" temel URL'ye göre filtrelemeye izin vermek
 *  Sorun 3460 : Geliştirme: Kullanıcı Ara biriminde Günlük dizini bulma konusunda yardım sağlamak
 *  Sorun 3461 : Arttırılma : Tarayıcı API'si ZAP'yi proxy olarak kullanmadığında çalışmıyor
 *  Sorun 3476: İletilerin türünü seçmek için pasif kurallara izin ver
 *  Konu 3481: Tabloları kullanıcı arayüzünden dışa aktar
 *  Sorun 3498 : Küçük Geliştirme: Arama Sonuçlarında Aynı Sütunları Geçmiş Sekmesinde Desteklemek
 *  Sorun 3500 : İletilerin etiketlerini birden fazla sekmede yönetmeye izin vermek
 *  Sorun 3508 : Eğer mevcutsa, daha yeni ECMAScript motorunu kullanın
 *  Konu 3514: Kimlik tarafından çok mesaj sağlamaya izin ver
 *  Konu 3521: İyileştirme İsteği: Pasif Tarama Kuralları Seçenekler Paneline Filtre Ekle
 *  Sorun 3527 : Python 3'ü desteklemek için temel komut dosyasını güncelleyin
 *  Sorun 3529 : Pasif Kurallarla etiketler eklemeye izin vermek
 *  Sorun 3533 : Ek Tablo İhracat Düğmeleri
 *  Sorun 3539 : Geliştirme: Aktif taramadan önce taranacak mesajları toplamak
 *  Konu 3552: Mesajların etiketlerini ZAP API vasıtasıyla ortaya çıkar
 *  Konu 3559: JSON formatında çıkış raporu için ZAP API seçeneği
 *  Sorun 3574 : Uzantılar ekranında eklentinin adını göster
 *  Sorun 3587 : Biçimlendirmek için sistemin yerel ayarlarını kullanmasına izin vermek
 *  Sorun 3594 : API'ın çalışacağı ZAP API'ın alan/adres belirleme yeteneği
 *  Sorun 3595 : argümanları çözümleme başarısız olduğunda argüman ve hata mesajı yazdır
 *  Sorun 3599 : Veriye dayalı ağlara her zaman saldır
 *  Sorun 3619 : Eklentiyi devre dışı bıraktıysanız poliçe panellerinde KAPALI olarak gösterin
 *  Sorun 3626 : Klavye kısa yoluyla iletileri silmeye izin vermek
 *  Sorun 3676 : Geliştirme: Api'yi kullanarak tekli Uyarıyı silin
 *  Sorun 3681 : Bağlantı zaman aşımı için sayı çeviriciyi kullanın
 *  Konu 3686: Uyarıların CWE/WASC Kimliklerini ve Kaynaklarını seçmeye izin ver
 *  Konu 3688: Tarayıcının Kimliğini/ismini Uyarı sekmesinde göster
 *  Sorun 3691 : Modernleştirilmiş ve işlenmiş HTML raporları
 *  Sorun 3700 : Doğrulama hataları olan panelin görünür olduğundan emin olun
 *  Sorun 3714 : Örümcek - yeni keşfedilen bitiş noktalarının rapor \#'su
 *  Konu 3727 : Siteler Ağacı Alfa Sınıfı HTTP Metodunu yok saymalı
 *  Sorun 3733 : Ascan API - Her tarayıcı için uyarı sayısı döndür
 *  Sorun 3739 : Bekleyen tarayıcıları atlamaya izin ver
 *  Sorun 3765 : Tarama İlerleme diyaloğunda uyarı sayısını göster
 *  Sorun 3769 : Güncelleştirmeleri Kontrol Et eklentisini araç çubuğu düğmesine ekle
 *  Sorun 3770 : dockerfiles 'ı temizle
 *  Sorun 3782 : Aktif tarama API görüntülerine mesaj ve uyarı sayısı ekle
 *  Sorun 3787 : Pasif tarama zaman aşımı eklendi
 *  Sorun 3793 : Klavye seçenekleri panelini filtrelemeye izin ver
 *  Sorun 3808 : açık liman görüntü dosyası eklendi
 *  Sorun 3810 : Zap-full-scan.py'ye JSON çıktı desteği ekleyin
 *  Sorun 3818 : Sağ-tık "Yeniden Gönder..." i "Manüel İstek Editör" üne değiştir
 *  Konu 3836: IPv6 geri döngü adresinin API'ye erişimine varsayılan olarak izin ver
 *  Konu 3837 : anticsrf token adı olarak anoncsrf ekle
 *  Konu 3851 : Spider Yeni Tarama Kullanıcı Arayüzü Uyumluluğu
 *  Sorun 3871 : Başlangıçta güncellemeleri kontrol etme varsayılan
 *  Sorun 3878 : API'teki kalıcı bağlantıları destekleyin
 *  Sorun 3910 : API aracılığıyla tarayıcıları atlamaya izin vermek
 *  Sorun 3918 : geliştirilmiş docker dosyası
 *  Sorun 3922 : Docker komut dosyalarına hedef erişimini yeniden düzenle
 *  Sorun 3931 : Çok büyük tepki gövdesi mesajları için Küçük Geliştirmeler
 *  Sorun 3977 : Oturumları karşılaştırırken bağlantı mesajlarını ekleyin
 *  Konu 3983 : ZAP'in çoklu adreslerde/portlarda dinlemesine izin ver
 *  Sorun 3992 : Gövde metin görünümlerinde kod katlama özelliğini etkinleştirmesine izin verin
 *  Sorun 3993 : Geri arama seçeneğinin iletişim kutusuna güvenli onay kutusu eklendi.
 *  Sorun 4001 : Klavye kısa yoluyla bir Kaynağı silmeye izin vermek
 *  Sorun 4049 : Klavye kısa yoluyla uyarıları silmeye izin vermek
 *  Konu 4053 : AlertViewPanel satır sarımı
 *  Sorun 4055 : Yeni açılış ekranı
 *  Sorun 4061 : NTLM altyapısı uygulamasını güncelleştirmek
 *  Sorun 4063 : -cmd ve -daemon 'un ikisinin de belirlenmiş olmadığını doğrula
 *  Sorun 4066 : Komut dosyası API'sındaki hata mesajını iyileştirmek

## Düzeltilen hatalar: ##

 *  Konu 765 : Ctrl-F anahtarı Tekrar Gönderme / Manuel İstek Düzenleyici diyaloglarında çalışmaz
 *  Konu 1222 : Yanlış pozitif: XSS tarama
 *  Sorun 1984 : Uyarılar API her zaman 'kanıt' (ve diğer tüm anahtarları) döndürmeli
 *  Sorun 2375: Ana araç çubuğu olmadan Mod değiştirilemiyor
 *  Sorun 2496 : ZAP alarmı sadece dizide rapor eder
 *  Sorun 2744 : Ana araç çubuğu olmadan Zorunlu Kullanıcı modunu etkinleştirmek/devre dışı bırakmak mümkün değil
 *  Sorun 2756 : API çağrısından ve ağdan httpsender komut dosyasını yüklerken sınıf yükleme kilitlenmesi
 *  Sorun 2989 : Yeniden gönderme talebi kaydedildiğinde yeniden yönlendirme geçmişi kaydedilmez
 *  Sorun 3154 : Tarama İlerleme Detaylarında, İlerleme Sekmesinde Görüntülenen Eklentilerin Yürütme Emri
 *  Sorun 3207 : Oturum devam edince geçmiş sekmesi silindi
 *  Sorun 3284 : Ana makine isimlerinde alt çizgiyi kabul etmek
 *  Konu 3289: Proxy harici tutulan URL'ler hala ZAP tarafından işleniyor
 *  Konu 3350 : HttpMessage sınıfının queryEquals() metodunda HTTP mesajların yanlış karşılaştırılması
 *  Sorun 3351 : tıkladığımda url kayboluyor
 *  Konu 3353 : ZAP API Görünümü:contextList metodu JSON listesinin yerine bir dizi getirir
 *  3359 sayı: Yardım ayrıntıları seçenekleri bağlantı ekranı eksik
 *  Sorun 3363 : Ağ Mesajları Görünümü Yetersiz Kullanılmış Etiketler Sütunu İçeriyor
 *  Sorun 3377 : ZAP UTF8 olmayan betikleri artık yükleyemez
 *  Konu 3382 : ScriptAPI'de "dahili hata"yı düzelt
 *  Oturumu Takip Etmeyi Etkinleştir (Çerez) seçeneği kalıcı değildir
 *  Konu 3397 : Artık mevcut değilse bir dosya kaldırma
 *  Konu 3411 : Kök CA sertifikası ayarlanırken ön belleğe alınan sertifikaları temizle
 *  Sorun 3440 : Sağlanan yapılandırma dosyası çözümlenemediğinde günlük olağan dışı durumu
 *  Sorun 3456 : Hata: Duraklatılmış Taramalar Oturum Devam Edilirken Kayboldu
 *  Sorun 3459 : Geliştirme: Prescan Çıkışı Kafa karıştırıcıdır. Lütfen açıklayın.
 *  Sorun 3490 : Linux'ta zayıf yazı tipi oluşturmak
 *  Sorun 3531 : Docker komut dosyaları "Pasif tarama kayıtları" na görünüşte süresiz olarak yapışabilir
 *  Sorun 3555 : Oturum adını değiştirme, Pencere adını güncellemez
 *  Sorun 3571 : Uzantı yüklemesi sırasında eklentinin bağımlılıklarını gerekli kılmak
 *  Sorun 3590 : Yükleme durumunu pazar eklentilerine ayarlamak
 *  Sorun 3591: Depoda güncelleme eklentilerini doğru olarak denetle
 *  Konu 3620 : Eksik doğrulama parametrelerinde doğru hatayı getir
 *  Konu 3621 : HistoryReference ön belleğini ExtensionHistory'de senkronla
 *  Sorun 3632 : Özellikleri değiştirilirken oturumu kapatma
 *  Konu 3633 : "Anti-CSRF Test Formu Oluşturma" çalışmıyor
 *  Konu 3648 : Spider diyaloğunda gelişmiş seçeneğin durumunu düzelt
 *  Sorun 3667 : Markdown rapor başlıklı yayın biçimi
 *  Konu 3673 : API: Yönlendirmeler doğruysa hatada sendHarRequest sonuçları
 *  Sorun 3675 : Siteler ağacı seçeneği Yalnızca kapsamdaki URL ler çalışmadığında görünür
 *  Sorun 3692 : zap-api-scan.py doğru yol idaresi
 *  Sorun 3696 : Giden proxy değişiklikleri için doğru API yanıtı
 *  Sorun 3703 : org.parosproxy.paros.db.DatabaseException: java.sql.SQLException: Seçimler için executeUpdate () veya executeLargeUpdate () işlemi yapılamıyor
 *  Sorun 3711 : Oturum anlık görüntüleri çalışan taramaları "bozabilir"
 *  Sorun 3723 : Veritabanı seçenekleri panelini düzgün şekilde sıfırlayın
 *  Sayı 3748: Bağımsız tarayıcıları otomatik olarak atla
 *  Sorun 3759: Güncelleme sürümü, Java 9 için zap.sh komut dosyasında kontrol edildi
 *  Sorun 3771 : Daha yeni ZAP/çekirdek sürümü çalışırken güncellenmeyen eklenti dosyaları
 *  Sorun 3779 : Yeniden gönderilmiş pencereyi açamaz, çünkü font eksik
 *  Sorun 3799 : ExtensionDynSSL i destek zayıf bellek olarak tanımlayın
 *  Sorun 3825: Sertifika etkinleştirme başarısız olursa hata göster
 *  Sorun 3827 : Madde içindeki mysql NULL değeri
 *  Sorun 3832 : Giriş Vektör Şablonlarındaki Hatalar
 *  Sorun 3849 : Pscanrule Content Type Missing Ağ iletilerle çalışmıyor
 *  Sorun 3854 : Api kullanırken hata - HATA ExtensionUserManagement - Kullanıcılar devam edemiyor
 *  Sorun 3889 : Uyarı kaynağını her zaman baştan başlatın
 *  Sorun 3895 : Dizede, tırnak içine alınmış karakterler varsa JSON Giriş Vektörü başarısız oluyor
 *  Sorun 3907 : Form tabanlı oturum açma URL doğrulamasını/kullanımını normalleştir
 *  Sorun 3912 : VariantDirectWebRemotingQuery sonsuz döngüde askıda kalabilir
 *  Sorun 3914 : Docker resimlerinde ZapVersions.xml dosyası kullanın
 *  Sorun 3927 : Docker üzerinde zap-tam-tarama, harici ağa erişmeye çalışıyor
 *  Sorun 3955 : Büyük giriş istek gövdelerini halletmek için veritabanı çok küçük
 *  Sorun 3965: Boş Çerez başlığı hatalara neden oluyor
 *  Sorun 3969 : Oturup açma / kapama göstergeleri temizlendiğinde kalıcı değil
 *  Sorun 4004 : zap.bat , %HOMEDRIVE%%HOMEPATH% yerine %USERPROFILE% ı kullanmalı
 *  Sorun 4013 : Proxy sunucu, ZAP üzerinden hatalarını günlüğe kaydederken Geri Çağrı Sonlandırma Noktasına gönderiliyor
 *  Sorun 4014 : URL için tüm kuralları görmezden gelmeye çalışırken sorun
 *  Sorun 4028 : Güncelleme başarısızlıkları için kontrol edildiğinde uyar
 *  Sorun 4056 : NTLM kimlik doğrulaması için yetki alanını domain olarak kullan
 *  Sorun 4065 : Geçmiş sekmesinde ebeveyn URL'i silmek, tüm çocuk URL'leri silmemeli

## ZAP API Son Değişiklikler: ##

### ACTION authentication / setAuthenticationMethod ###

"formBasedAuthentication" doğrulama türü oturum açma URL'sini artık kodlanmış biçimde ister. Değişiklik, oturum açma URL'sinin belirtildiği gibi kullanılmasını / gönderilmesini sağlar. Daha önce kısmen kodlanmış URL'leri kabul eder, ancak kullanıldığında yeniden kodlanarak potansiyel olarak farklı bir URL'nin kullanılmasına / gönderilmesine neden olur.

### Içerik / içerikListesi ni görüntüle ###

Bu değişiklik, dizeleri manuel olarak ayrıştırma / ayıklama olan tüketicilere zarar verecektir. Döndürülen verilerin yapısı, her adın doğru şekilde ayrılması için değiştirildi:

> ``````````
> {"contextList":["Context 1","Context 2"]}
> ``````````

ve:

> ``````````
> <contextList type="list">
>     <contextName>Context 1</contextName>
>     <contextName>Context 2</contextName>
> </contextList>
> ``````````

yerine:

> ``````````
> {"contextList":"[Context 1, Context 2]"}
> ``````````

ve:

> ``````````
> <contextList>[Context 1, Context 2]</contextList>
> ``````````

### Çekirdeği görüntüle / setOptionUseProxyChain ###

Dönmek için değişti `HATA` eğer giden proxy etkinleştirilmediyse (çünkü gerekli adres/sunucu adı daha önceden ayarlanmış değilse), geri dönmeden önce her zaman `Tamam`.

## ZAP API Değiştirilmiş Uç Noktalar: ##

### Çekirdek Bellek / Uyarılar'ı görüntüle ###

Risk filtrelemeyi kolaylaştırmak için isteğe bağlı riskId parametresi eklendi. riskId Bilgi için 0 ve Yüksek için 3 aralığında olduğu yerde.

### Çekirdek Bellek / UyarıSayısı'nı görüntüle ###

Risk filtrelemeyi kolaylaştırmak için isteğe bağlı riskId parametresi eklendi. riskId Bilgi için 0 ve Yüksek için 3 aralığında olduğu yerde.

### Çekirdek Bellek / url'leri görüntüle ###

İsteğe bağlı eklendi `baseurl` geri döndürülen URL'lere filtre uygulamak için parametre.

### AktifTarama / Taramalar'ı görüntüle ###

Her tarama sırasında bildirilen toplam uyarı ve gönderilen toplam mesaj sayısını da döndürmesi için değiştirildi.

### AktifTarama / taramaİlerlemesi'ni görüntüle ###

Her tarayıcı tarafından bildirilen toplam uyarı sayısını da döndürmesi için değiştirildi.

## ZAP API Yeni Bitiş Noktaları: ##

### Çekirdek Bellek / UyarılarÖzeti'ni görüntüle ###

Uyarılar için, risk seviyesi başına uyarıları sayan yeni özet görüntüsü. Opsiyonel olarak, baseurl değeri ile filtrelenmiş.

> ``````````
> {"High":0,"Low":132,"Medium":39,"Informational":153}
> ``````````

### Görüntü çekirdek / messagesById ###

Kimlikleri belirtilen HTTP mesajlarını alır.

### Görüntü çekirdek / messagesHarById ###

Kimlikleri belirtilen HAR formatındaki HTTP mesajlarını alır.

### Görüntü çekirdeği / optionAlertOverridesFilePath ###

Uyarı geçersiz kılmalarının bulunduğu dosyanın yolunu getirir.

### Çekirdeği GÖRÜNTÜLE / optionMaximumAlertInstances ###

Rapora dahil edilecek uyarı örneklerinin maksimum sayısını getirir.

### Çekirdeği GÖRÜNTÜLE / optionMergeRelatedAlerts ###

İlgili uyarıların oluşturulan herhangi bir raporla birleştirilip birleştirilmeyeceğini alır.

### Çekirdeği GÖRÜNTÜLE / zapHomePath ###

ZAP'ın ana dizin yolunu alır.

### localProxies'i GÖRÜNTÜLE/ additionalProxies ###

Yapılandırılmış bütün ek proxyleri alır.

### Örümceği GÖRÜNTÜLE / optionAcceptCookies ###

Bir örümcek işleminin spidering sırasında çerezleri kabul edip etmeyeceğini getirir.

### EYLEM çekirdeği / deleteAlert ###

Belirlenmiş kimlik ile uyarıları siler.

### EYLEM çekirdeği / setOptionAlertOverridesFilePath ###

Uyarı geçersiz kılmaları içeren dosyaya dosya yolu ayarlar(veya eğer boşsa temizler).

### EYLEM çekirdeği / setOptionMaximumAlertInstances ###

Bir rapora dahil etmek için uyarı örneklerinin maksimum sayısını ayarlar. Sıfır değeri limitsiz olarak işlenir.

### EYLEM çekirdeği / setOptionMergeRelatedAlerts ###

Üretilen herhangi bir rapora alakalı uyarıların birleştirilip birleştirilmeyeceğini belirler.

### EYLEM taraması / importScanPolicy ###

Verilen, sistem dosya yolunu kullanarak bir Tarama İlkesi içeri alır.

### EYLEM taraması / skipScanner ###

Tarama ve tarayıcının ID'lerini kullanarak tarayıcıyı atlar.

### localProxies'i GÖRÜNTÜLE / addAdditionalProxy ###

Sağlanan bilgileri kullanarak yeni bir proxy ekler. Bakınız [Seçenekler Yerel Proxy'ler ekranı][Se_enekler Yerel Proxy_ler ekran] parametrelerin detayları için.

### localProxies'i GÖRÜNTÜLE / removeAdditionalProxy ###

Belirtilen adres ve port ile ek proxyi kaldırır.

### EYLEM örümceği / setOptionAcceptCookies ###

Örümcek işleminin internet taraması sırasında çerez kabul edip etmeyeceğini ayarlar.

## Açık Detayları ##

Aşağıdaki güvenlik açığı ZAP'in önceki bir sürümünde bildirilmiştir.
aracılığı ile sorunları etik bir şekilde bize bildiren tüm araştırmacılara teşekkürler [bug ödül programı][bug _d_l program].
Bu açıkla ilgili daha fazla detaya ihtiyacınız varsa o zaman bizimle iletişime geç.

### Windows Program Kaldırıcısı DLL Kaçırması'na karşı savunmasız ###

2.6.0 için ZAP Windows Uninstaller, Windows'da DLL hırsızlığına özelliğine açıktır. Bu, şimdi düzeltilen 3. parti yükleyici Install4j'deki bir güvenlik açığıydı.
Not olarak bu durum sadece kötü niyetli DLL dosya yolunda ise meydana gelir.

**Emeği geçen: Sajeeb Lohani (sml555) of Bulletproof ZDS**

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpIntro" rel="nofollow">Giriş</a></td>
   <td>ZAP'e giriş</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpReleasesReleases" rel="nofollow">S&uuml;r&uuml;mler</a></td>
   <td>s&uuml;r&uuml;mlerin tam k&uuml;mesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpCredits" rel="nofollow">Emeği ge&ccedil;enler</a></td>
   <td>bu s&uuml;r&uuml;m&uuml; m&uuml;mk&uuml;n kılan kişiler ve gruplar</td>
  </tr> 
 </tbody>
</table>


[Se_enekler Yerel Proxy_ler ekran]: HelpUiDialogsOptionsLocalproxy
[bug _d_l program]: https://bugcrowd.com/owaspzap