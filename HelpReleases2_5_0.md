# Sürüm 2.5.0 #

Bu sürümde aşağıdaki değişiklikler yapıldı:

## ZAP Uygulama Programlama Arayüzü değişiklikleri: ##

### GetAuthorizationDetectionMethod / VIEW yetkilendirme ###

AuthorizationDetectionMethod adlı gizli dosyaları bir nesneye sarılmış verileri döndür:

``````````
{"authorizationDetectionMethod":{"statusCode":"-1"..."headerRegex":""}}
``````````

yerine:

``````````
{"statusCode":"-1"..."headerRegex":""}
``````````

### VIEW context / context + technologyList ###

Gizli dosyaları şimdi dönüş verileri "içerik" adı verilen bir nesneye sarılmış olarak dönüştür:

``````````
{"bağlantı":{"id":"1", ..., "inScope":"gerçek","loggedOutPattern":""}}
``````````

yerine:

``````````
{"bağlantı":{"id":"1", ..., "inScope":"gerçek","loggedOutPattern":""}}
``````````

### ACTION spider / scan + scanAsUser ###

İkisi de bağlantıyı belirtilen alt ağa sınırlayan yeni bir isteğe bağlı 'alt başlık' parametresini destekler. Geçerli bir 'içerik' parametresi sağlandığı sürece 'url' parametresi artık isteğe bağlıdır

### Yeni 'istatistik' öğesi ###

API bileşeni içinde yeni 'istatistikler' [istatistikler][] ZAP tarafından korunuyor.

Mevcut bileşenlere de yeni işlemler yapılacağını unutmayın [API Web Kullanıcı Arayüzü][API Web Kullan_c_ Aray_z] daha fazla ayrıntı için.

## Geliştirmeler: ##

 *  Konu 266 : Çerezleri ayıklamak için otomatik etiketleme ekleyin, json
 *  Konu 646 : Giden proxy şifresi ekranda düz metin halinde görünür
 *  Konu 1171 : Site verilerini kaldırmak için 'Yeni site / yeni düğüm' gir
 *  Konu 1229 : Yeni Güven Ölçeğinden Yararlanacak Eklentileri Güncelleyin
 *  Konu 1341 : Element bölümünde isim çakışmasını yok etmek için XML uyarısı şemasını güncelle
 *  Konu 1590 : Daemon çalışırken uygulanacak mod
 *  Sorun 1713: Kaynak kodu açıklaması SVN yanlış yada doğrudur
 *  Sorun 1864: Tarama sürecini panoya yazı olarak kopyala
 *  Konu 1958 : (HSQLDB) Veritabanı günlüğünü devre dışı bırakmaya izin ver
 *  Konu 1959 : Etkin olan tüm isteklerin etkin tarama başlıklarına izin ver
 *  Sorun 1980 : ZAP CLI yi Docker görüntülere ekleme
 *  Konu 2068 : Kimlik doğrulama dosyalarında oturum açıp ve çıkış yapılmış gösterge
 *  Konu 2070 : Kimlik doğrulama dosyaları, iletilerin gönderilme şeklini yapılandırması mümkün olmalıdır
 *  Konu 2121 : "Expand Full" konumundayken Req / Resp sekmelerinin konum seçeneklerini devre dışı bırak
 *  Sorun 2127: Eğer rapor dosyası oluşturma başarısız olursa uyar
 *  Sorun 2162 : ekle-pazaryeri-sınıflandırma
 *  Sorun 2171 : Api, cli ile yönetilen eklentiler
 *  Konu 2174 : ExpressionLanguageInjectionPlugin - Günlüğe kayıt edilmeli
 *  2177. sayı: SourceCodeDisclosureSVN - DB temp yazmıyor
 *  Konu 2183 : API: kaliteyi azaltıp/çoğaltma ayarla
 *  Konu 2237 : Cmdline'da java max belgesini geçersiz kılmasına izin ver
 *  Konu 2238 : Bağlantı: URL bulunamazsa, HTML yorumlarını düz metin olarak ayrıştırmak için geri dönüştür
 *  Sorun 2272: SQLInjectionHypersonic (Beta) - istisnai durumlarda
 *  Sorun 2273 : Destek Sitesi Düzey İstatistikleri
 *  Konu 2274 : Sadece bir sitenin alt bağlantısına izin verin
 *  Konu 2275 : bağlantı: bağlantıda konum varsa API aracılığıyla bir URL gerekmez
 *  Konu 2277 : Bağlantı: soru parametrelerinin içeriğini korurken URL'yi canonicalising ile sorgulayın
 *  Konu 2289 : Sayfanınyanıt süresi bilgilerini kaydedin
 *  Konu 2324 : API Tarayıcılarının kalitesini görünümlerine dahil edin
 *  Sorun 2330: Kimlik doğrulama istatistikleri eklendi
 *  Sorun 2335 : Giden Proxy ye En Yüksek Şifre Ekleme
 *  Konu 2342 : API'leri kullanarak ZAP'taki Sayfaları yönetme
 *  Konu 2347 : Bağlantı faktörlerini Görüntü/Model'den kaldırmaya izin ver
 *  Konu 2361 : Araç çubuğunu yeniden adlandırma seçeneğinde görünümünü Tam Düzeye Çıkar
 *  Konu 2362 : Tüm bağlantı sonuçlarını izlemesine izin verin
 *  Konu 2367 : ZAP'ı yeniden başlatmadan kesme düğmelerinin konumunu değiştir
 *  Konu 2368 : Genel araç çubuğunu göstermek yada gizlemek için yeniden başlatma gerekmez
 *  Konu 2381 : Açık okunur dosyalara kaydedilmesine / yazılmasına izin verme
 *  Konu 2400 : Proxy den kaynaklanan okuma zaman aşımları hakkında daha bilgilendirici bir ileti göster
 *  Sorun 2410: HTTP mesajlarını Örümcek sekmesinden göster
 *  Konu 2413 : Mesaj geçerli değilse "Geçmişi Göster sekmesindeki" göstergeyi devre dışı bırak
 *  Konu 2418 : Bağlantı: dakika cinsinden maksimum süreyi destekleme seçeneği
 *  Konu 2420 : Etkin tarayıcıların bir mesaj gönderildiğinde bildirmesine izin ver
 *  Konu 2422 : Statsd'yi destekleyin ve istatistikleri yeni ext'e taşıyın
 *  Konu 2465 : ZAP'in ClientApi ile başlaması için beklemeye izin ver
 *  Konu 2466 : API üzerinden bir URL'ye ZAP erişime izin ver
 *  Konu 2479 : Hatalar olsa bile arama bölümünde Kullanıcı Kılavuzunu gösterin
 *  Sorun 2481: Linux'te doğru uygulama ismi ayarlandı
 *  Konu 2482 : "Hariç tut" oturumuyla diyalog tablolarını normalleştir
 *  Sorun 2484 : Dairesel Yönlendirmeler
 *  Konu 2486 : Oturum değişikliği hakkında Clear ScriptVars
 *  Konu 2494 : ZAP Proxy, HTTP CONNECT İsteği Geçmiş sekmesinde gösterilmiyor.
 *  Konu 2504 : Sitelerin listesine manuel olarak HTTP isteklerini açıkça ekleyin
 *  Konu 2506 : Dosya tabanlı veritabanı oluşturmak için oturumu boşa çıkarmayın
 *  Konu 2512 : HSQLDB bilgi dosyasını 2.3.4 sürümüne güncelleyin
 *  Konu 2519 : Yardım eklentisi yüklendiğinde menü / düğmesini etkinleştirin

## Hata düzeltmeleri: ##

 *  Konu 1529 : Kullanma Durumu Eksik, artı Performans FP Geliştirmeleri ile TestExternalRedirect
 *  Sorun 1597: Java 8 - Mac OS/X paketi
 *  Konu 1639 : HTTP üstbilgisine komut dosyası ekleme istemi XSS olumsuz sonuçlandı
 *  Sorun 1786 : Activescan Komut Dizileri Sessiz Hatası
 *  Konu 1801 : URL StandardParameterParser QueryString dosyası düzgün çalışmıyor
 *  Konu 1848 : VariantURLQuery etkin taramada istisnalar buluyor
 *  Konu 1874: Bir http gönderici komut dosyası ile çerez eklerken ve etkin bir tarama yaparken başlık ikinci çerez satırında
 *  Konu 1875 : Tarayıcı kapandığında temp geçmişi temizlenmedi
 *  Konu 2090 : Bağlantı: Kullanıcıyı Yeniden Adlandır, Zorunlu Kullanıcı Panelinde seçilemiyor
 *  Sorun 2110 : SQL Enjeksiyon atlandı
 *  Sorun 2112 : Aktif Taramada yanlış ilke
 *  Sorun 2115: Python API bağlantı.bağlantı("MyContext") bozuldu
 *  Konu 2119 : Bağlantı bilgisi aktarılmadı
 *  Konu 2122 : Tarama işlemini çalıştırırken boş bağlantı adlarını atlamak için SpiderAPI'yi değiştirin
 *  Konu 2125 : Oturum dosyasını açarken özel oturum ve ileti ayrılığını uluslararası bir mesaja dönüştürün
 *  Konu 2126 : Hatalı bağlantıyı, kimlik doğrulama komut dosyasında ki NullPointerException'ı düzelt
 *  Sorun 2132 : Zap Raporu Sayma Hatası
 *  Sorun 2142 : Fuzzer istisnaları atıyor
 *  Sorunu 2144: "AWT-EventQueue-0" Java.lang.NullPointerException
 *  Konu 2151 : AJAX Bağlantısında, seçeneklerde ayarlanan tüm öğeleri tıklatmaz
 *  Konu 2153 : 2.4.3 ayrıştırma başarısız oldu POST Verisi ayracı var
 *  Konu 2193 : Başlangıç Teknolojisi diyaloğunda seçilen içeriğe sahip Aktif Tarama sekmesi
 *  Konu 2197 : Dosyaları addunupdate ile indirdikten sonra eklentilerin yeni sürümlerini yükleyin
 *  Konu 2199 : ZAP Güvenli (veya Korumalı) modda iken bağlantı taramalarına izin verme
 *  Konu 2203 : Bug bulma uyarılarını düzelt
 *  Konu 2208 : Etkin tarayıcı durumu % 100'ün üzerinde olduğunda bildir
 *  Konu 2226 : ZAP, HttpSessionsSite'ın çerez hatalarını detaylı bir şekilde incele
 *  Konu 2246 : Belirteçlerdeki hata oturum görünümünde
 *  Konu 2259 : VariantCookie uygulamasında NullPointerException'u düzelt
 *  Sorun 2281 : Belirli bir site için parametreleri filtrele
 *  Sorun 2282 : Örümcek bütün bir bağlamı tek seferde
 *  Sorun 2292 : alertFingerPrint'i geliştirin
 *  Konu 2297 : AWT engelleyicisi etkinleştirici kesintiye uğradı - java.lang.InterruptedException
 *  Konu 2307 : API işlemlerini taramak için "scanPolicyName" eksik olan parametresini ekleyin
 *  Konu 2312 : "Klavye Kısayolunu Düzenle" kurmaya odaklanın
 *  Konu 2313 : Geçersiz (eski) dış proxy alanlarını doğru bir şekilde dönüştürme
 *  Konu 2314 : Fuzzer'a farklı emirler eklenemiyor (NullPointerException)
 *  Sorun 2323 : ZAP API istek döngüsünü düzelt (güvenilir)
 *  Konu 2328 : İsimlendirilmiş uzantı kaldırılırken sorunu çöz
 *  Konu 2329 : Bağlantıyı çalıştırmadan hemen önce ilk girişleri filtreleyin
 *  Konu: 2331 : Özel Bağlam Panelleri eklentisi yüklendikten sonra mevcut bağlantılarda ayrı olarak gösterilmelidir
 *  Konu 2336 : BadLocationException Fuzzer kullanılırken atılsın
 *  Konu 2357 : Panel devreleri arasında geçiş yaparken uyumsuzluklar var
 *  Konu 2363 : Mod değiştirmede bağlantıyı koparan düğmeleri senkronize et
 *  Konu 2366 : Kırılma düğmelerinde gösterilen tutarsızlıklar
 *  Konu 2373 : Bilgi sekmeleri için sekmelerin tam düzgün çalışmadığını göster
 *  Konu 2374 : Cevap sekmesinin konumu ana araç çubuğu olmadan değiştirilemiyor
 *  Konu 2390 : README Headles içeriğine ihtiyaç duyuyor ve HeadlessException daha dikkatli bir şekilde ele alınmalı
 *  Konu 2394 : API Nesnesini kaydırmak için yetkilendirme görünümünü değiştirin
 *  Sorun 2399: Zaman aşımı isteklerinin ZAP'ta gözükmemesi
 *  Konu 2421 : Aktif tarayıcıda istek sayısının uyuşmazlığı
 *  Konu 2428 : Oturum oluşturma / yükleme sırasında bellekte açık var
 *  Konu 2429 : Kullanıcı kimlik doğrulaması örüntüsü ile durdur InterruptedExceptions
 *  Konu 2435 : Kullanılmadığı zaman bağlantılı görev kaynaklarını temizle
 *  Konu 2436 : WebSocket eklentisi tam olarak kaldırılamadı
 *  Konu 2440 : Etkin Tarama da iletişim kutusunu özel aç
 *  Konu 2451 : Bu bağlam içine yalnızca tek bir Veri Sürücü Bağlantısı kaydedilebilir
 *  Konu 2463 : WebSockette dışa giden proxy ayarlandığında geçerli değil
 *  Konu 2469 : Bağlantı durduğunda daima% 100 geri dönün
 *  Konu 2472 : Dosyadan kuralları yüklenirken dosya adı örneğini kullanın
 *  Konu 2474 : Birden çok bağlamsal URL ekleyin/çıkarın
 *  Konu 2475 : Pasif Tarama Kurallarının seçeneklerini bulmak için doğru yardım sayfası
 *  Sorun 2487 : HTTP gövdesinde kullanılan hatalı karakter seti
 *  Konu 2516 : Sürekli kullanılmayan auth ve bağlantı görev türleri eklemek

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpIntro" rel="nofollow">Giriş</a></td>
   <td>ZAP'a giriş</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpReleasesReleases" rel="nofollow">S&uuml;r&uuml;mler</a></td>
   <td>s&uuml;r&uuml;mlerin tamamı</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpCredits" rel="nofollow">Katkıda bulunanlar</a></td>
   <td>bu s&uuml;r&uuml;m&uuml; kullanan insanlar ve gruplar</td>
  </tr> 
 </tbody>
</table>


[istatistikler]: HelpStartConceptsStats
[API Web Kullan_c_ Aray_z]: HelpStartConceptsApi