# Sürüm 2.6.0 #

Bu sürüm, özellikle ZAP API'sinde çok sayıda değişiklik içeriyor.
ZAP'ı API aracılığıyla tamamen kontrol edilebilir hale getirme hedefimize yönelik olarak, önemli sayıda yeni API son nokta ekledik. Ayrıca mevcut bitiş noktalarının bazılarını değiştirdik ve her durumda bu değişiklikler geriye dönmeye uyumludur.

Tam sürüm, ayrıca çeşitli tarayıcılar aracılığı ile ZAP etkileşimini daha da kolaylaştırmak amacıyla platforma özgü ağ sürücüsü ile birlikte yeni bir JxTarayıcı eklentisi içerir.

## API güvenlik değişiklikleri ##

[hata ödenek programı][hata _denek program] ile bize bildirilen konular karşısında APİ güvenliğini değiştirdik. Güvenlik Açıkları ayrıntıları aşağıda belirtilmiştir.
Güvenli ortamda ZAP kullanırsanız, devre dışı bırakmanız için seçenek eklememize rağmen, güvenlik değişiklikleri zorunlu olarak geriye dönük uyumlu değildir.

Varsayılan olarak, tüm API çağrıları artık API anahtarını veya bir nonce'ı gerektirir. Bunlar, URL parametreleri, POST parametreleri veya başlıklar aracılığıyla sağlanabilir. Desteklenen ZAP API istemcileri (Java ve Python da dahil olmak üzere) bir üstbilgi aracılığıyla API anahtarını sağlamak üzere güncellendi. Nonces, ZAP tarafından üretilir ve ZAP API'sine erişmesi gereken ZAP eklentileri tarafından kullanılmak üzere tasarlanmıştır. Tüm ayrıntılar için [APİ ekran seçenekleri][AP_ ekran se_enekleri] bakınız.

Bunlar güvenlik ile ilgili yeni APİ seçenekleri serisidir:

 *  UI Etkin - Etkinleştirildiğinde, API Web Kullanıcı Arayüzü, ZAP'ı proxy olarak kullanabilen tüm makinelerde kullanılabilir. Bu varsayılan olarak etkindir.
 *  API kullanımına izin verilen IP adresleri - Varsayılan olarak yalnızca ZAP çalışan makine ZAP API'sine erişebilir. Uygun regex kalıpları ekleyerek diğer makinelere API'ye erişime izin verebilirsiniz. Sadece güvendiğiniz İP adreslerini eklemelisiniz.
 *  Güvenli işlemler için bir API anahtarı gerektirmeyin - Etkinleştirildiğinde, API anahtarı, Görünümler veya 'güvenli' olarak kabul edilen diğer işlemler için gerekli değildir, başka bir deyişle ZAP'ta herhangi bir değişiklik yapmayan işlemler. Bu tür işlemler, uyarı, mesajlar ve dosya sistemi yolları gibi ZAP verilerine erişebilirler. ZAP'ın varlığını saptamak için web uygulamaları tarafından da kullanılabilirler.
 *  İzin hatalarını API ile bildirin - Etkinleştirilirse, ZAP, API aracılığıyla izin hataları bildirir; bu, ZAP'ın varlığını tespit etmek için web uygulamaları tarafından kullanılabilir. Bu güvenli bir ortamda ciddi bir sorun değildir, ancak potansiyel olarak kötü amaçlı sitelere karşı ZAP kullanıyorsanız, etkinleştirmemelisiniz.

Bütün ZAP ayarları komut satırıyla ZAP'ı başlattığında özel olabilir - bkz [SSS(Sıkça Sorulan Sorular) API Anahtarı][SSS_S_k_a Sorulan Sorular_ API Anahtar] tüm detayları için.
Güçlü bir İçerik Güvenlik Politikası ile birlikte API'ye çok daha fazla güvenlik üstbilgisi ekledik.

## Geliştirmeler ##

 *  Sorun 368 : API - Sadece örümcek bulunduğunda URL'leri raporla
 *  Sorun 689 : Kapsam yönetimini geliştirme
 *  Sorun 958 : Java için çevresel değişkenler çıktığındaki Java sürüm kimlik saptaması
 *  Sorun 1853 : ZAP API aracılığıyla bir İçeriği aktif taramaya izin ver
 *  Sorun 1952 : Aynı isimli içeriklere izin verme
 *  Sorun 2117 : Bir tarama ilkesi için varsayılan eşik ve gücü ayarlama/güncelleme
 *  Sorun 2334 : ZAP Eklenti Pop-Up'larında aramayı etkinleştir
 *  Sorun 2415 : Aktif bir tarayıcının neden atlandığını göster
 *  Sorun 2559 : Kaydedilmemiş oturumları(dosya tabanlı) temizleme
 *  Sorun 2570 : Desteklenmeyen kodlamayı kaldırmak için proxy ayarlarını değiştir
 *  Sorun 2592 : Uyarıların kaynağını ayrıştır
 *  Sorun 2611: HTTP kesme noktası diyaloglarını şekle çevir
 *  Sorun 2633 : İstemci Sertifika Dosyası Seçicisini geliştir
 *  Sorun 2647 : a/ptarama kuralı yapılandırmasını destekle
 *  Sorun 2655 : Komut Dosyası Aktif Tarama Kuralları için atlama nedeni oluştur
 *  sorun 2682: Sıralama (ana) yardım eklenti TOC girişleri
 *  Sorun 2690 : CSRF güvenlik açıklarını ararken ihmal edilen belirli formları destekle
 *  Sorun 2699: Geliştirme Talebi: SSL Müzakere Başarısızlığı Hata İşleme Geliştirme
 *  Sorun 2707 : Geliştirme İsteği: Fabrika Ayarları
 *  Sorun 2773 : API işlemleri için POST isteklerini destekle
 *  Sorun 2728 : Örümcek ayrıştırıcı ve filtreleyicilerini kaldırmaya izin ver
 *  sorun 2742: Java'nın "networkaddress.cache.ttl" değerinin geçersiz kılınmasına / özelleştirilmesine izin ver
 *  Sorun 2750 : API'e makul guclukte CSP ekle
 *  ZAP diyaloglarını okumak/yazmak için UTF-8 kullanın
 *  Sorun 2782: -configfile cmdline parametresini destekleme
 *  Sorun 2825 : JS şablonları için ilave yorumlar
 *  Sorun 2853 : Geçersiz Kılma Uyarısı detayları
 *  Sorun 2855 : API'da kesme işlevselliğini destekle
 *  Sorun 2865 : Dahili/Harici içerik panellerini normalleştirme
 *  Sorun 2886 : Markdown biçiminde raporlar meydana getirme seçenği
 *  Sorun 2891 : Skriptin neden yüklü değil göster
 *  Sorun 2936 : Her zaman Java hafızasının 1/4'ü uygun olarak ayarla (512Mb üzerinde)
 *  Sorun 2937 : Gövde isteğinde ZAP API'yi oku/kullan olarak değiştir
 *  Sorun 2939 : Temel HTML elementlerinde kesin olmayan URI örümceği kullan
 *  Sorun 2951 : Aktif tarama kuralını ve azami tarama süresini desteklemek
 *  Durum menüsüne durumları doğrudan ihraç etmeye izin ver
 *  Sorun 2966 : JVM argümanları aracılığıyla belirtilen L& 'ı kullan
 *  sorun 2970: Yeni / yüklenen komut dosyalarının etkin durumunu, komut dosyası türüne göre yapılandırmaya izin ver
 *  Sorun 2982 : Varsayılan standart çıktı kayıtlarını devre dışı bırakmaya izin ver
 *  Sorun 2994: sütun 'Boyutu Resp. Body' tarihin bayt cinsinden göster
 *  Sorun 3004: Pasif taramada sadece HTTP mesajlarının taranmasına izin ver
 *  Sorun 3028 : Değer Üreteci (önceki Form Kullanımı)
 *  Sorun 3038: ZAP API ile istek türünü geri gönder
 *  Sorun 3042 : Parametreler sekmesinde birden çok parametre seçmek için izin verin
 *  Sorun 3050: ZAP API ile isteklerin timestamp/RTT geri gönder
 *  Sorun 3058 : Alanları her zaman örümcek kapsamında (Spider API) yapılandırmak için izin verin
 *  Sorun 3061 : API bitiş noktalarını onaylanmamış hale getirmeye izin ver
 *  Sorun 3069 : Bağlam yapısal parametresi yalnızca alfasayısal grafikleri kabul eder
 *  Sorun 3079 : FP'leri azaltmak için çerez göz ardı listesi kuralı eklendi ve inc uykusu varsayılan olarak 20'ye ayarlandı
 *  Sorun 3081 : Varsayılan zamanı 15 olarak değiştirin ve herkes tarafından erişilebilir yapın
 *  Sorun 3090 : Eklentinin dosya adı biçiminde daha hoşgörülü olun
 *  Sorun 3098 : ZAP 'satır içi' çalışsa bile dosyaya kaydet
 *  Sorun 3118 : Oluşturulan sertifikalara subjectAlternativeName uzantısını ekleyin
 *  Sorun 3123 : Anti CSRF jetonlarına ihtiyaç duymayan formlar için güvenlik notları eklendi
 *  Sorun 3130 : Otomatik güncelleştirme API çağrıları eklendi
 *  Sorun 3146 : Anahat: Bağlam dosyasını ve devam etmekte olan sorunları destekle
 *  Sorun 3159 : esc pazar yeri diyaloglarını kapatmak için izin verir
 *  Sorun 3163 : İçe Aktarılan Sertifikayı Otomatik Seç
 *  Sorun 3176 : Geçmiş sekmesinde daha fazla talep verisi göstermeye izin ver
 *  Sorun 3195 : Android emülatörü için yerel proxy'e geçici çözüm ekleyin
 *  Sorun 3226 : Başlık aracılığıyla API anahtarı veya tek seferlik anahtarları tedarik etme seçeneği
 *  Sorun 3227 : Beyaz listeye eklenen IP adreslerine API erişimini sınırlandır
 *  Sorun 3229 : ZAP API'da Başvuran-İlkesini kullan
 *  Sorun 3232 : Aktif Tarama API'sı - Taramaları yapraksız düğümlerle başlatmaya izin ver
 *  Sorun 3238 : CSPid Sanal Akıllı Kartlar için sürücü girdileri ekleyin
 *  Sorun 3261: İstemci Sertifikası PKCS\#11 - Kullanıcı Arayüzü/İstisna İdaresi
 *  Sorun 3285 : Uyarı Artışlarını Düzenle
 *  Sorun 3290 : Örümcek sekmesinde I/O hatalarıyla birlikte istekleri göster
 *  Sorun 3296 : Ev dizini başlatılıyorken komut dosyası dizinleri oluşturun
 *  Sorun 3297 : Daemon modundayken komut satırı argümanlarını işledikten sonra yerel proxy'yi başlat

## Bug düzeltmeler ##

 *  Sorun 1107 : Komut Dizisi Şablonları/Örnekleri için Ek Yorum gereklidir
 *  Sorun 1152 : Pasif CSRF Algılayıcı, yalnızca Anti-CSRF Belirteçleri eksik POST İsteklerini değil, tüm Formlar için CSRF Belirteç Eksiklerini Rapor Etmiştir
 *  Sorun 1212 : SQLi testlerinde yanlış pozitifler
 *  Sorun 2176 : Zapbot WAVSEP taramaları sırasında NPE'ler
 *  Sorun 2218 : Sürekli Oturumlar, yapılandırılmamış Varsayılan Bağlamı kaydetmez
 *  Sorun 2546 : Kapsam dışı olan ZAP erişim URL'leri
 *  Sorun 2550 : Tarama İlerleme diyaloğu açılırken GUI donar
 *  Sorun 2561 : HTML Raporu yazmak için UTF-8 kullanın
 *  Sorun 2578 : İkincil Kullanılabilir Sorun: Satır seçmek için Seçenekler sütunundaki metne tıklamanız gerekir
 *  Sorun 2585 : Oturum temizlemesinde geçici sıralama isteklerini kaldır
 *  Sorun 2586 : Aktif Tarama diyaloğu için Tüm Talepler seçeneğini kullanın
 *  Sorun 2605 : Geçmişe iletiler eklendiği zaman GUI 'nin asılı kalmasını engeller
 *  Sorun 2608 : Bir DDN' i İçerikten Kaldırma, Siteler sekmesine Güncelleştirmeyi tetiklemiyor gibi görünüyor
 *  Sorun 2637 : Bir çerçevede yüklenen API kullanıcı arayüzünü önleyin
 *  Sorun 2642 : Site ağacında yavaş fare çarkı kaydırma
 *  Sorun 2657 : Engellenmiş uzantıların devamlılığını doğrula
 *  Sorun 2674 : HTTP Oturumları sekmesinde gösterilen otomatik kimlik doğrulama istekleri
 *  Sorun 2681 : API aracılığıyla komut dosyası eklerken özel durumu düzelt
 *  Sorun 2694 : Dahil Edilmeyen Parametreleri API'dan ayarlama özelliği
 *  Sorun 2696 : Tüm mesajlar için Kopya URL'leri açılan menü öğesini etkinleştir
 *  Sorun 2707 : Manuel eklenti kurulumuna daha anlamlı diyalog mesajları gerekiyor
 *  Sorun 2735 : Wiki: ModesAndScope, SALDIRI modunu kapsamaz
 *  Sorun 2736 : Yazılım Hatası: Kaydedilmiş oturum verisinden raporlar oluşturamıyor
 *  Sorun 2737 : Eksik komut dosyası parametrelerinde doğru API hatası mesajı
 *  Sorun 2745 : sitemap.xml bulunamadığında Ağ Kural Dışı Durumu
 *  Sorun 2748 : Birden fazla gönder tuşlu ZAP Ağ' lı HTML Formları
 *  Sorun 2757 : Farklı istek metodlarına sahip uyarılar aynı kabul edilmiş
 *  Sorun 2774 : Birleşik görünümle seçildiğinde, gövde metni için fuzz konumunda gösterilen yanlış değer
 *  Sorun 2792 : Fuzz (HTTP) konumlarını çakıştırabilme
 *  Sorun 2793 : Bağlantı isteğinin son aşamasıyla birleşmiş görünümde yanlış vurgulama
 *  Sorun 2810 : Aktif tarayıcı uyarıları, Grafiksel Kullanıcı Arayüzü ile iken iki kez devam etti
 *  Sorun 2836 : Temizleme sırasında kayıt silinirken ZAP hsqldb OutOfMemoryError
 *  Sorun 2862 : Parametre bulunmayan sayfadaki url' de XSS bulunamadı
 *  Sorun 2874 : Yazı bağlantı görünümünde offset hesaplamalarını düzelt
 *  Sorun 2898 : URL'ler çevresinde eşleşen parantezleri yoksaymak / bölmek için örümcek bölümleyicisini ayrıştır
 *  Sorun 2935 : Eğer karakter kümesi yoksa, yanıt hacminde yanlış karakter kümesi kullanılmıştır
 *  Sorun 2977 : HTTP500 from JSON/httpSessions/view/sessions/?site=FOO
 *  Sorun 3002 : Onay kutusu ağacındaki tüm düğümlerin doğru işlenmesi
 *  Sorun 3041 : ZAP olaylarını yayınlarken eşzamanlılık sorunlarını düzelt
 *  Sorun 3052 : Uzantıların etkin durumlarının dolumunu düzelt
 *  Sorun 3054 : Bir oturum dolarken, her zaman, eski içerikleri temizle
 *  Sorun 3073 : HTTP Oturumları sekmesi için otomatikleştirilmiş mesajları işlemeyi atla
 *  Sorun 3100 : Faaliyet alanı değişikliğindeki içerikler uygulanmayabilir
 *  Sorun 3142 : ZAP API aracılığıyla dahil edilmeyen parametreleri uygun şekilde gösterin
 *  Sorun 3157 : Oturum Karşılaştırma Olağandışılığı
 *  Sorun 3175 : Kaçış anahtarında StandardFieldsDialog'u iptal et/kaydet
 *  Sorun 3192: Bağlamda bulunan URL'ler örümcek tarafından göz ardı edilir
 *  Sorun 3211 : Windows'ta zap.bat kullanılırken %HOMEPATH% ile .ZAP\_JVM.properties bulunamıyor
 *  Sorun 3215 : Geçmiş Filtreleme diyaloğu ölçeklenemedi
 *  Sorun 3221 : Bazı ikonlar doğru ölçeklenemedi
 *  Sorun 3224 : "Uyarı" sekmesinde HTML injeksiyonu
 *  Sorun 3275 : Küresel Hariç Tutulmuş URL (beta) - kapatma ve yeniden açma işleminden sonra URL' leri hariç tutmak için eklenen düzenli ifadeleri almıyor
 *  Sorun 3278 : Yeni oturumda proxy tarafından dışlanmış URL' leri sıfırlama
 *  Sorun 3309 : Ön tarama aşamasında düğüm sayımını geliştirin
 *  Sorun 3320 : Git/SVN ağ temellerinin doğru oluşturulması
 *  Sorun 3330 : Yapılandırma değişkenlerini belirtilen sırada uygula

## ZAP API Değiştirilmiş Bitiş Noktaları: ##

### EYLEM ascan / scan ###

Url parametresi isteğe bağlıdır ve isteğe bağlı bir contextId parametresi eklenmiştir. Bunlardan birini sağlamanız gerekir.

### EYLEM ascan / scanAsUser ###

Url ve contextId parametreleri artık opsiyoneldir. Bunlardan birini sağlamanız gerekir.

### EYLEM ascan / addScanPolicy ###

İsteğe bağlı alertThreshold ve attackStrength parametreleri eklendi.

## ZAP API Yeni Bitiş Noktaları: ##

### GÖRÜNÜM ascan / optionMaxRuleDurationInMins ###

Sıfırın sınırsız olduğu bir tarama kuralının çalışabileceği maksimum süreyi dakika cinsinden verir.

### GÖRÜNÜM ascan / optionMaxScanDurationInMins ###

Tam bir taramanın çalışabileceği maksimum süreyi dakika cinsinden döndürür, sıfır sınırsızdır.

### EYLEM ascan / setOptionMaxRuleDurationInMins ###

Bir tarama kuralının çalışabileceği maksimum süreyi dakika cinsinden ayarlar, sıfır sonsuzdur.

### EYLEM ascan / setOptionMaxScanDurationInMins ###

Bütün taramanın çalıştırabileceği maksimum süreyi dakika cinsinden ayarlar, sıfır sonsuzdur.

### EYLEM ascan / updateScanPolicy ###

Belirtilen tarama ilkesini alertThreshold veya attackStrength ile günceller.

### Görünüm Sonu / isBreakAll ###

Eğer ZAP, hem istekleri hem de yanıtları keserse Doğru'ya döner.

### Görünüm Sonu / isBreakRequest ###

Eğer ZAP taleplerde kesintiye uğrarsa Doğru'ya döner.

### Görünüm sonu / isBreakResponse ###

Eğer ZAP cevapları keserse doğruya döner.

### Görünüm Sonu / httpMessage ###

Halihazırda engellenen HTTP iletisini döndürür (varsa).

### EYLEM kesme / kesme ###

Küresel ara işlevselliğini kontrol eder. Türü aşağıdakilerden biri olabilir: http-hepsi http-isteği veya http-yanıtı. Durum (Belirtilen türde arayı açmak için) doğru veya (arayı kapatmak için) yanlış olabilir. Faaliyet alani şu anda kullanılmıyor.

### EYLEM sonu / setHttpMessage ###

Sağlanan verileri şu anda engellenen mesajın üzerine yazar.

### EYLEM kesme / devam etme ###

Halihazırda engellenen iletiyi gönderir ve genel istek/yanıt kesme noktalarını sıfırlar.

### EYLEM kesme / girme ###

Halihazırda engellenen iletiyi gönderir, bir sonraki istek veya cevap otomatik olarak engellenir.

### EYLEM kesme / düşme ###

Halihazırda engellenen mesajı bırakır.

### Çekirdeği Görüntüle / optionDnsTtlSuccessfulQueries ###

Başarılı DNS sorgularının TTL'lerini (saniyeler içinde) getirir.

### EYLEM çekirdek / Istekgonderme ###

Aşağıdaki yeniden yönlendirmelerle, isteğe bağlı olarak HTTP isteği gönderir. Eğer varsa, gönderilen istek ve alınan yanıt ve takip edilen yönlendirmeleri döndürür. İstek yollandığında (takip eden yeniden yönlendirmeyle) mod zorla kabul ettirilir, özel ayarlanan isteklere, kapsam dışındaysa 'Güvenli' modda veya ' Koruma' modunda izin verilmez.

### EYLEM çekirdek / setOptionDnsTtlSuccessfulQueries ###

Başarılı DNS sorgularının TTL'sını (saniyeler içinde) ayarlar (ZAP yeniden başlatıldıktan sonra).

### Diğer çekirdek / mdreport ###

Markdown formatında bir rapor oluşturur.

### Görüntüle httpSessions / sites ###

Oturumu olan bütün siteleri getirir.

### İNCELE ptarama / SadeceFaaliyetAlanındatarama ###

Pasif taramanın sadece kapsam alanındaki mesajlarda uygulanıp uygulanmaması gerektiğini söyler.

### EYLEM ptarama / SadeceFaaliyetAlanındatarama ###

Pasif taramanın sadece kapsam alanındaki mesajlarda uygulanıp uygulanmaması gerektiğini belirler.

### INCELE örümcek / butunUrl ###

Örümcek tarafından eklenen HTTP mesajlarına dayalı geçmiş tablosundan benzersiz URL'lerin bir listesini verir.

### Ağ görüntüle / optionMaxChildren ###

Taranabilecek maksimum alt düğüm sayısını (düğüm başına) alır, 0 limiti olmaz demektir.

### EYLEM Ağı / setOptionMaxChildren ###

Taranabilecek maksimum alt düğüm sayısını (düğüm başına) alır, 0 limit olmaz demektir.

## Güvenlik Açığı Detayları ##

Aşağıdaki güvenlik açıkları ZAP'ın önceki sürümlerinde bildirilmiştir. Ve elbette diğer daha az ciddi sorunlar da onarılmıştır.
Aracılığı ile bu sorunları etik bir şekilde bize bildiren tüm araştırmacılara teşekkürler [hata ödenek programı][hata _denek program]Eğer bu güvenlik açıkları ile ilgili daha fazla ayrıntıya ihtiyacınız varsa lütfen bizimle iletişime geçiniz.

### Anti CSRF Test Formu ve API Anahtar Açıklaması ile RCE ###

Eğer kullanıcı Anti CSRF Sinama Formu'nu, özel olarak hazırlanmış bir HTML sayfasına karşı kullanırsa, API anahtarı bu siteye sızdırılır. Site daha sonrasında ZAP APİ'e ulaşabilir ve ZAP komut dosyalarını yüklemek dahil bütün eylemleri gerçekleştirebilir. Komut dosyaları sadece 'yerel' dosya sistemlerinden yüklenebilir, ancak kullanıcı Windows'ta ZAP çalıştırıyorsa, saldırgan kamuya açık bir SMB paylaşımı yoluyla kötü amaçlı bir komut dosyası hazırlayabilir. Yerel bir dosya olmak için ZAP'a görünür ve bu nedenle komut dosyası APİ tarafından yükelenebilir ve çalıştırılabilir.
Değişken eklentilerde APİ anahtarının sızmasını önlemek amacıyla tek seferlik anahtar kullanımının olduğu gibi APİ anahtarı gereksinimi veya APİ operasyonlarında kullanmak üzere tek seferlik anahtar gereksinimi bu güvenlik açığının doğrudan bir sonucudur.

**Kredi: Artemy Bogdanov (@Abr1k0s)**
Bu gönderinin bir sonucu olarak Artemy 1000 dolar hata (yazılım hatası bulanlara verilen ödül) ikramiyesiyle ödüllendirildi. Bu bize ödenilen ilk hata ikramiyesiydi - tebrikler Artemy!

### Windows Yükleyicisi DLL Kaçırmasına karşı savunmasızdır ###

2.5.0 sürümüne kadarki (2.5.0 sürümü dahil) bütün versiyonlar için ZAP Windows Yükleyicisi'nin, Windows 7 ve daha önceki sürümlerindeki DLL Korsanlığına, güvenlik açığı vardır. Bu, 3. parti İnnoKurulum yükleyicide güvenlik açığına sahiptir. Artık 2.6.0 Yükleyiciler (bütün platformlarda) 4JYükle kullanılarak oluşturulur.

Herhangi bir nedenle Windows 7'ye veya daha eski sürümlerine ZAP'ın önceki sürümlerini yüklemek durumunda kalırsanız, kurucuyu çalıştırmadan önce temiz bir dizine taşımanızı öneririz.

Burp Suite'in Install4J'yi kullandığını ve böylece Install4j-üretilen yükleyicilerde gelecekteki güvenlik açıklarının Burp Suite hata ödül programı için geçerli olabileceğini unutmayın: https://hackerone.com/portswigger

**Jenerik: James Kettle (Burp Suite)**

### Başlangıç Uygulama Parametre Ekleme yoluyla Rastgele Kod Çalıştırma ###

Eğer kullanıcı hedeflenen uygulamayı ZAP lı parametre içermesini isteyerek başlatırsa, HTML parametreleri özellikle rastgele kod çalıştırmaya neden olacak şekilde yaratılabilir.
Eklenti Başlangıç Uygulamaları bu sorunları gidermek için güncellendi - Eklentiyi kullanmaya devam etmeden önce bütün ZAP kullanıcıları bu yeni versiyonu yüklemelidir.

**Jenerik: Artemy Bogdanov (@Abr1k0s)**

### Anti CSRF Test Formu üzerinden XSS ###

CSRF önleyici deneme formunun, özel olarak hazırlanmış HTML sayfasına karşı çalıştırılırsa, XSS saldırılarla karşı güvenlik açığı vardır.
APİ artık bu tarz sorunları önlemek amacıyla güçlü İçerik Güvenlik İlkesi'ni kullanır

**Kredi: g\_sato - [https://bugcrowd.com/g\_sato][https_bugcrowd.com_g_sato]**

### DNS Rebinding'e APİ'nin Güvenlik Açığı ###

APİ'nin DNS Rebinding saldırılarına karşı güvenlik açığı vardır. Şu anda sunucu bağlantıyı denetlemektedir ve beklenmedik sunuculardan olan bütün istekleri geri çevirir.

**Kredi: Artemy Bogdanov (@Abr1k0s)**

## Ayrıca bakın ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpIntro" rel="nofollow">Tanıtım</a></td>
   <td>ZAP'ın tanıtımı</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpReleasesReleases" rel="nofollow">S&uuml;r&uuml;mler</a></td>
   <td>s&uuml;r&uuml;mlerin tam seti</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpCredits" rel="nofollow">Katkıda bulunanlar</a></td>
   <td>bu s&uuml;r&uuml;m&uuml; m&uuml;mk&uuml;n kılan insanlar ve gruplar</td>
  </tr> 
 </tbody>
</table>


[hata _denek program]: https://bugcrowd.com/owaspzap
[AP_ ekran se_enekleri]: HelpUiDialogsOptionsApi
[SSS_S_k_a Sorulan Sorular_ API Anahtar]: https://github.com/zaproxy/zaproxy/wiki/FAQapikey
[https_bugcrowd.com_g_sato]: https://bugcrowd.com/g_sato