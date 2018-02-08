# Sürüm 2.3.0 #

Bu sürümde aşağıdaki değişiklikler yapılmıştır:

## Önemli değişiklikler: ##

### ZAP 'lite' sürümü ###

Bu sürüm için bir *'hafif'* Zap sürümüne ek olarak *'tam'* sürüm. Bu, tam olarak aynı çekirdek kodunu içerir, ancak yalnızca varsayılan eklentileri daha az içerir. Tabii ki, lite sürümünü tam sürümüne yükseltmek için eksik olan tüm eklentileri ZAP pazarından indirebilirsiniz.
\- *'hafif'* sürümü, başlangıçtaki işlevselliği daha az olan ve yeni başlamak daha kolay olacak güvenlik konusundaki yeni insanlara yöneliktir. Ayrıca, daha küçük bir indirme arayan veya tam olarak hangi eklentilerin yüklendiğini ayarlamak isteyenler için de geçerli olacaktır.

### İstemci tarafında (tarayıcı) etkinlikler için destek ###

Artık, etkinliklerini görüntüleyebilir, onları izleyebilir, değiştirebilir, olayları yeniden gönderebilir **müşteri tarafından**. Bu, post mesajlar içerir, böylece postMessages'da DOM tabanlı XSS güvenlik açıklarını tespit edebilirsiniz. Bu, AJAX ve HTML5 uygulamalarının testlerini daha etkili bir şekilde desteklemek için planlanan değişiklikler dizisinin ilk aşamasıdır.

### Geliştirilmiş kimlik doğrulama desteği ###

ZAP'ın kimlik doğrulama desteği, karmaşık türdeki öğeleri kolayca yönetmek için tamamen modernize edilerek yenilenmiştir **kimlik doğrulama yöntemleri ve senaryoları**. Özel kimlik doğrulama şemalarını işleme imkânı tanıyan, kullanıcı tanımlı komut dosyaları için destek de eklenmiştir. Buna ek olarak, ZAP şimdi sizi anlar ve yapılandırmanıza izin verir **web uygulamaları' Kullanıcılar** dolayısıyla tanımlı kullanıcılar açısından ZAP boyunca çeşitli eylemler yapılabilir. Başlamak için, yenilikleri kontrol edin *Doğrulama* ve *Kullanıcılar* tanımlı Bağlamların her biri için Oturum Özellikleri'ndeki paneller.

### Standart olmayan uygulamalar için destek ###

Bu sürümde destek dahil edilir **'single page' uygulamaları** ve **Standart olmayan key-value ayırıcıları**Şimdi bu ayarları yeni kaynaktan kontrol edebilirsiniz *Yapı* Oturum Özelliklerindeki panel.

### Kullanıcı tanımlı komut dosyalarına yeni giriş vektörleri dahil edilir ###

Yeni destek seçenekleri için ZAP tanımlanır **giriş vektörleri** Elementlerin istekleri Zapı atağa geçirecektir. Yeni seçenekler uygundur *Aktif Tarama Girdi Vektörleri* seçenekler paneli. Yeni girdi vektörlerini tanımlayan özel komut dosyalarını tanımlamak için destek de eklendi.

### Tarama tedbiri - ince taneli kontrol ###

Şimdi tarama güvenliğine sahiptir **ince taneli kontrol** Bireysel tarayıcı kurallarını değiştirmenize izin verir. Tarama politikalarını tanımlayabilir, yükleyebilir ve kaydedebilir, farklı koşullarda iyi çalışan bir dizi politikayı korumanıza izin verebilirsiniz.
Buna ek olarak, varsayılan olarak ZAP, artık bilinen tarama parametrelerini (ör. \_\_VIEWSTATE) taramayacak ve böylece tarama sürecinin tamamı hızlanacaktır. Bu tamamen kullanıcı tarafından yapılandırılabilir, bu şekilde ZAP'ın hangi parametreleri yok sayması gerektiğini belirtebilirsiniz.

### Gelişimiş Aktif Tarama dialogu ###

Yeni bir *'Advanced Active Scan'* iletişim kutusu, etkin tarayıcının tam olarak nasıl çalışacağını belirlemenizi sağlar. Belirtmenizi sağlar **‘custom vectors’** bunlar saldırı için açıkça tanımladığını dizelerdir. Ayrıca, test edilen uygulama için tanımladığınız Kullanıcılardan herhangi biri gibi tarama seçeneğini de destekler. Başlatın *Gelişmiş Aktif Tarama* kaynak *Araçlar* menu ya da kaynak *Saldırı* sağ bölümde popup menusune tıklayın.

### Genişletilmiş komut satırı seçenekleri ###

Zap 'inline' şu an çalıştırabilirsin. **Bununla beraber ZAP UI ya da deamon başlatınız**. Bu modda basit saldırılar çalıştırabilir veya tüm ZAP fonksiyonlarına erişebilen komut dosyalarını çalıştırabilirsiniz. Ayrıca, komut satırı parametreleri aracılığıyla yapılandırma dosyasında tanımlanan seçeneklerin herhangi birini geçersiz kılabilirsiniz.

### Daha fazla API desteği ###

ZAP işlevselliğini daha fazla desteklemek için API genişletildi.

### Uluslararası yardım dosyası ###

Yardım dosyası uluslararası bir üründü ve şu yoluyla birçok başka dile tercüme edildi https://crowdin.net/project/owasp-zap-help. ZAP'ı desteklediğimiz birçok dilden birinde kullanırsanız, yardım dosyaları o dile ait tüm çevirileri içerecek ve henüz çevrilmemiş cümleler için İngilizce'ye geri dönülmesini sağlayacaktır.
Dillerle beraber önemli çeviri miktarı yardımcı sayfalarda dahil edilir:

 *  Boşnakça
 *  Fransızca
 *  Japonca
 *  İspanyolca

### Klavye kısayolları ###

Tüm menü öğeleri artık klavye kısayolları kullanılarak çağrılabilir. Varsayılanlar neredeyse tüm durumlarda tanımlanır, ancak kendi tercihlerinizi *Klavye* Seçenekler paneli.

### Yeni arayüz seçenekleri ###

Yeni seçenekleri değiştirmek için görüntüle böylece seçtiğimiz sekme açılır **tam ekran**ZAP küçük ekranlarda kullanışlıdır. Ayrıca seçenekler **sekme adları görünürülüğü geçişi**  daha çok yerden tasarruf eder.

Çoğu UI listesi, sütun genişliklerini değiştirmenize ve tam olarak hangi sütunların görüntüleneceğini ve tabloların nasıl sıralanacağını belirlemenize izin veren tablolara dönüştürülmüştür.

### Daha işlevsel değişim ekle ###

Temel işlevlerin daha fazlası eklentilere taşındı, bu da yeni tam sürüm gerektirmeden ZAP Pazaryeri yoluyla dinamik olarak güncelleme sunmamızı sağlar.
Bu, dil paketlerini içerir; bu nedenle, https://crowdin.net/project/owasp-zap üzerinden ZAP UI'ya yapılan çeviriler ZAP içerisinde indirilebilir veya otomatik olarak yüklenebilir.

### Yeni ve gelişmiş aktif ve pasif tarama kuralları ###

Çoğu aktif ve pasif kuralları nitelikli serbest bırakılması geliştirildi. Yeni alfa ve beta nitelik kuralları ve çoğu kurallar alfa ve beta tarafından yükseltidi ve serbest bırakıldı.

### Dİğer çeşitli değişimler ve ekler ###

 *  Tüm taramayı durdurmadan tek tek tarama kurallarını durdurmak için yeni bir seçenek
 *  Zest komut dizilerini çabuk ve kolayca kaydetmeyi sağlayan yeni araç çubuğu düğmesi.
 *  ZAP komut dizilerini paylaşmak için yeni grup kuruldu. (https://groups.google.com/group/zaproxy-scripts).
 *  Bir web sunucusu aracılığıyla yayınlanan kaynak denetim meta verilerine (SVN ve Git) dayalı örümcek uygulamaları yapma olanağı
 *  Proxy komut dosyaları ile beraber kuvvet yeteneği sonlandırıldı

## Değişikliklerin tam listesi: ##

 *  Sorun 122 : ProxyThread oturumu zaman aşımı hatalı kaynaklarla beraber
 *  Konu 207 : Geliştirme: Kısayol tuşları
 *  Sorun 362 : İzin verilen Uyarı siteleri bölmesine seçim tarafından filtreleme uygulanır
 *  Sorun 399 : zap.sh rehber kullanımı
 *  Sorun 412: Güvensiz SSL / TLS yeniden müzakere seçeneğinin etkinleştirilmemesini sağlayın
 *  Sorun 416: ZAP boyunca birden fazla ilgili seçeneğin nasıl yönetildiğini normalleştirin ve bazı seçeneklerin kullanılabilirliğini artırın Kullanılabilirlik
 *  Sorun 485 : Dil paketleri yapmak eklentilerin yakınında
 *  Sorun 503: Verileri listeler yerine tablolarla görüntülemek için altbilgi sekmelerini değiştirin Kullanılabilirlik
 *  Sorun 572 : Python API' deki generate\_root\_ca property özelliğini değiştirin
 *  Sayı 575: Bir girdili bir sözlük yerine Python API'teki uyarıların listesini döndürüyor
 *  Sorun 585 : Proxy - "502 Bad Gateway" hatalarını çözmek için "504 Gateway Timeout"
 *  Sorun 589 : Değişim Reveal uzantısını ZAP uzantısı projesi
 *  Sorun 590: Varsayılan olmayan port kullanan güvenli (HTTPS) bağlantısı üzerinden bir siteye "saldırıda", Forced Browse, yanlış şema kullanıyor
 *  Sorun 591: Kullanılabilir siteler/sunucular (altbilgi panellerinde) mod "Güvenli" olarak değiştirildiğinde kayboluyor
 *  Sorun 595: Spider, varsayılan olmayan bağlantı noktasından işlemeyen güvenli bir bağlantı (HTTPS) üzerinden erişilen bir sitede başlatılamıyor (altbilgi paneli)
 *  Konu 606 : "--Site Seç--" seçeneği seçildiğinde taramayı "Başlat" butonunu devre dışı bırak
 *  Sorun 607: Manuel olarak istenen siteler, alt panelde "Siteler" sekmesinde seçili olduğunda tarandığı gibi görünüyor
 *  Sorun 609: Durumu sorgulamak ve sekmelerde görüntülenen verilere (HttpMessage ve HistoryReference) erişmek için ortak bir arabirim sağlayın
 *  Sorun 613 : Değişim Kayıt Etme Raw HttpMessage uzatma ZAP uzantısı projesi
 *  Sorun 619 : Değişim Kuvvet Araştırma uzantısı ZAP projesine taşıma
 *  Sorun 620 : Değişim Kuvvet Araştırma dosyaları ZAP projesine taşıma
 *  Sorun 783 : python zap.core api metoduyla kapatmalıdır
 *  Sorun 788 : Mac için Java sürümünü bırakın
 *  Sorun 793: Kimlik Doğrulama / Oturum Yönetimi Yöntemleri, API'lerde dinamik yüklemede güvenilir değil
 *  Sorun 799 : HttpAuthentication gibi Kimlik Doğrulama Yöntemi ekle
 *  Konu 803 : /trunk/src/help/zaphelp/zaphelp/credits.html için yol
 *  Konu 804 : Bir bağlam için Doğrulamanın çeşitli türleri için Destek Ekle
 *  Konu 805 : Bir bağlam için Oturum Yönetiminin çeşitli türleri için Destek Ekle
 *  Sorun 806 : Webapp kullanıcıları için Destek Ekle
 *  Sorun 807 : ZAP yüklenirken Hızlı Başlat Sekmesi kapatıldığında hata oluştu
 *  Sorun 816: Sağ tıklamayla Kopyala/Yapıştır & iletişim kutusunda Kodlama/Kod Çözme/Karma seçeneklerini bulun
 *  Konu 817 : Python API "diğer" işlemleri doğru şekilde ele almıyor
 *  Konu 822 :Java API: ApiResponseSet.getAttributes() çalışmıyor
 *  Konu 825 : Kütüphane dizinine dahil edilen Rhino'nun eski sürümü
 *  Konu 827 : Varsayılan oturum tokenları seçenekler diyaloğu vasıtasıyla eklendiğinde küçük harfli olmaz
 *  Sorun 828: HttpSessions API görünümüne erişirken NullPointerException, site yoksa veya belirteç yoksa "sessionTokens"
 *  Sayı 829: JSON İstisnası, bir API görünümü gerekli parametre(ler) olmadan çağırılırken
 *  Sorun 830: ZAP API'ye istek gönderirken, Java İstemci API'sı sorgu parametrelerini kodlamıyor
 *  Sorun 832: Yeni bir oturum oluşturulduğunda, Http Oturumu sekmesi silinmelidir
 *  Güncelleştirme, her zaman HTTP talep edildi sent / foward ZAP tarafından istenildi
 *  Sorun 837 : HTTP mesajlarını döndüren arama API ekleyin
 *  Konu 839 : Arama API'si - Mesajları HTTP Arşiv formatında getiren arama görünümleri ekleyin
 *  Sorun 840 : Çekirdek API- İletileri HTTP Arşiv biçiminde almaya izin verin
 *  Sorun 841: ExtensionHistory devre dışı bırakılmışken, manuel olarak HTTP isteği gönderdikten sonra NullPointerException
 *  Sorun 842 : Aktif ExtensionAntiCSRF devre dışı bırakıldığında etkin tarama yapmak NullPointerException
 *  Sorun 843: ExtensionAntiCSRF devre dışı bırakıldığında, bir HTTP isteği gönderim/proxy'lik sonrası NullPointerException
 *  Sorun 844: ExtensionPassiveScan devre dışı bırakılmışken "Tarama ilkesi" diyalogu çağırılırken NullPointerException oluşuyor
 *  Sorun 845 : AbstractPanel iki kere ekledi : TabbedPanel2 içinde ExtensionLoader\#addTabPanel
 *  Sorun 846 : ExtensionScript ile etkin tarama devre dışı bırakılırken NullPointerException oluştu
 *  Sorun 849 : ExtensionHistory devre dışı bırakılırken kimlik doğrulaması yapılır NullPointerException
 *  Sorun 852 : Arama API - URL' nin görünümleri aynı URL'yi birkaç kez döndürür
 *  Sorun 853: Core API - Bir çok uyarı vermesi için izin ver
 *  Sorun 854: Core API - ileti sayısını almak için izin ver
 *  Sorun 855: Core API - Kimlik ile mesaj almak için izin ver
 *  Sorun 856: Core API - Kimlik ile uyarı almak için izin ver
 *  Sorun 857: Core API - Sayfa numaralandırma kullanıldığında "Uyarılar" beklenmedik uyarıları geri getirebilir
 *  Sorun 858: Core API - Sayfa numaralandırma kullanıldığında "İletiler" beklenmedik iletilerle geri dönebilir
 *  Sorun 859: PScan API - Pasif taramayı aktif/deaktif hale getirmeye izin ver
 *  Sorun 860: PScan API - Pasif tarayıcıları listeleme/getirme için izin ver
 *  Sorun 861: PScan API - Bütün pasif tarayıcılar için aktif/deaktif etmeye izin ver
 *  Sorun 862 : PScan API - Verilen bir pasif tarayıcıyı etkinleştirmeye / devre dışı bırakmaya izin ver
 *  Sorun 863: AScan API - Aktif tarayıcıları listelemeye/getirmeye izin ver
 *  Sorun 864 : AScan API - Bütün aktif tarayıcıları aktif/deaktif etmek için izin ver
 *  Sorun 865 : AScan API -Verilen bir etkin tarayıcıyı etkinleştirmeye / devre dışı bırakmaya izin ver
 *  Sorun 866: HistoryReference ayarı yapıldığında / kullanılabilir olduğunda HttpMessage'ı alarmı istenenden uzun sürebilir
 *  Sorun 867: İstek gövdesi "x-www-form-urlencoded" değilse HttpMessage\#getFormParams boş bir TreeSet döndürmelidir
 *  Konu 868 : Çekirdek API - "mesajlar" görünümü dahili/geçici mesajları getirmemeli
 *  Konu 869 : Proxylenmiş istekleri (ZAP) kullanıcı isteklerinden ayırt et
 *  Sorun 870: MainToolbarPanel'in genişleyen butonlarını ButtonGroup ve Action'i kullanarak değiştir
 *  Sorun 871: Ana araç çubuğundaki "Oturum Özellikleri ..." düğmesi üzerinden oturum adı değiştirildiğinde başlık güncellenmiyor
 *  Sorun 872: Core API - Manuel talep göndermeye izin ver
 *  Sorun 873: Core API - HAR formatinda manuel sorgu göndermeye izin ver
 *  Sorun 874: BreakPanelToolbarFactory'yi Actions kullanarak değiştir
 *  Sorun 875 : i18n dizinini kaldır
 *  Konu 876 : FuzzerPanel\#PANEL\_NAME'e karşı çık
 *  Sorun 877: ExtensionPopupMenuItem\#isEnableForComponent, her seferinde bazı açılır menülerde iki kez çağrılırken MainPopupMenu kullanılarak gösterilir
 *  Konu 878 : MainPopupMenu içinde etkisiz olarak ExtensionPopupMenuItem\#getMenuIndex()
 *  Sorun 879: ExtensionSpider devre dışı olsa bile "Spider Context ..." açılır menüsü kullanılabilir durumda
 *  Sorun 880: Özel fuzz dosyaları eklerken son seçilen dizini hatırla
 *  Sorun 881: zapdb.script dosyası bulunamazsa hemen hata ver
 *  Sorun 882: "Forced Browse" kısmında gösterilen "Copy" açılır kapanır menüsünü kaldır
 *  Sorun 884 : Aşama 2 Plug-n-Hack
 *  Konu 885 : API - Eylemlerin yanıtları HTML formatı kullanırken gösterilmez
 *  Sorun 886: Ana açılır kapanır menü aynı birleşenlerle iki kez çağırıldı
 *  Sorun 887 : seçme/etkinleştirme durumu ile tarayıcı durdurma butonu tutarsız
 *  Konu 888 : Arama API'si - URL görünümleri sayfa numarası koyma kullanılırken beklenmedik URL'leri getirebilir
 *  Sorun 889 : Gerekli parametre(ler) olmadan bir "diğer" API çağrılırken JSONException
 *  Sorun 890 : "Çıktı" sekmesinin temizlenmesine izin ver
 *  Sorun 891: Hedef oluşturma "generate-javadocs", SVN mime-type özelliğiyle oluşturulan tüm dosyalara uygulanmalıdır
 *  Konu 892 : HistoryReference içindeki yanıt gövde uzunluğunun ön belleği doğru olmayabilir
 *  Sorun 896 : PnH: DOM XSS oracle'a vuran fuzz saldırılarını bayrak altına al
 *  Sorun 897: Düğmenin durumuna dayalı bir araç ipucu metni belirlemenize izin veren bir JToggleButton ekleme
 *  Sorun 898: ZapToggleButton'la düğmenin durumuna dayalı bir araç ipucu metni belirleyen tüm geçiş düğmelerini değiştir
 *  Sorun 899 :Düğme durumu temelinde geçiş düğmelerinin simgesinin "manuel" güncellemesini kaldır
 *  Sorun 900: Yüksek menü indeksli süper menüler ve ya ana açılı menü çağrıldığında, IllegalArgumentException
 *  Sorun 901: MainPopupMenu'de alt menü kullanılırken, açılan menü "başarılı" ayracı eklenmiyor
 *  Sorun 902: Temel uygulamayı çağırmak için tüm ExtensionAdaptor\#hook (ExtensionHook) geçersiz kılma yöntemlerini değiştirin
 *  Sorun 903 : Seçenekleri değiştirerek 'dış kaydırıcıları aynı bileşeni kullanmak için değiştirin
 *  Konu 904 : Seçilen butonu geri almayı sağlayan bir buton grubu ekle
 *  Sorun 905 : Hatalı link içinde "Break tab" yardım sayfaları
 *  Sorun 910 : Zorunlu Kullanıcı değiştirilemez
 *  Sorun 911: AScan API - "tarayıcılar" görünümünü, aktif tarayıcının durumunu içerecek şekilde değiştirin
 *  Sorun 912: PScan API - "tarayıcılar" görünümünü, pasif tarayıcı durumunu içerecek şekilde değiştirin
 *  Konu 913 : AScan API - Aktif tarayıcı politikalarının listelenmesine/alınmasına izin ver
 *  Konu 914 : AScan API - Aktif tarayıcı politikalarının etkinleştirilmesinin ayarlanmasına izin ver
 *  Sorun 915 : Dinamik olarak geçmiş siteler penceresindek filtre seçimine dayalı
 *  Sorun 919 : vulnerabilities.xml izin verilip yerelleştirilmesi IdealFirstBug
 *  Sorun 920 : Geçmişe filtre modelleri eklemek / hariç tutmak url kalıpları ekleyin
 *  Sorun 921 : PnH2: izlenen url olarak aç
 *  Sorun 923 : bireysel kurallar eşikleri ve güçlü yönlerle GUI aracılığıyla ayarlanabilmesine izin verir
 *  Sorun 925: HTML rapor sorunları
 *  Sorun 929: AScan API - Aktif tarayıcı ilkelerinin ve aktif tarayıcıların alarm seviyesini ve saldırı gücünü ayarlamanıza izin verir
 *  Konu 930 : AScan API - Aktif tarayıcıların politika kimliği tarafından listelenmesine/alınmasına izin ver
 *  Konu 931 : Uzantıların GUI modunda komut satırı argümanlarını toplamasına izin ver
 *  Konu 932 : Scriptlerin komut satırında belirtilmesine izin ver
 *  Konu 933 : Kurulum dizinini otomatik olarak belirle
 *  Konu 934 : Komut satırındaki dosyaları uzantı üzerinden ele al
 *  Konu 935 : Java sürümün kimlik tespitini iyileştir
 *  Konu 939 - ZAP standart olmayan portlardaki SSL bağlantılarını otomatik olarak kabul etmeli
 *  Konu 947 : Usulsuz karakterlerle URL'lerdeki spider başarısızlıkları
 *  Sorun 950 : Doğrudan eklentiler dizinine kopyalanan dosyaları içeren eklentilerle mücadele edin
 *  Konu 951 : TLS'nin sürümleri 1.1 ve 1.2 varsayılan olarak etkinleşmedi
 *  Sorun 954 :Tamam / Devam tıklatıldıktan sonra GUI'deki belirli alanlardaki değişiklikler kaydedilmez
 *  Sorun 955 : büyük gövde bulunduğunda klavye odağı kaybolur
 *  Sorun 956 : Kopya URLler birden çok kopyalanmaz
 *  Sorun 957: Uyarı "X içeriği türü seçenekleri üstbilgi eksik" için başvuru
 *  Sorun 963: Eğer eklenti güncelleme sırasında silinemezse engellenen listesine eklenir
 *  Sorun 965 : Destek 'tek sayfa' appi ve 'standart olmayan 'parametre ayırıcıları
 *  Konu 966 : Hızlı başlangıç komut satırı seçeneği
 *  Sorun 967 : "Komut Dosyası Konsolu" eklentisini güncellerken InvalidParameterException oluşur
 *  Sorun 968 :etkin SSL / TLS protokolleri seçmek için izin verin
 *  Sorun 969: Proxy - Başarısız HEAD isteklerine cevap verdiğiniz zaman yanıt gövdesini dahil etmeyin
 *  Sorun 970 : Gövdeyi SİLMEK için talepler gönderilmeli / iletilmelidir
 *  Konu 974 : Tarama URL'si yolu öğeleri
 *  Sorun 975: Fuzz Results Buggy Ters arama
 *  Sorun 976 : Örümcek içerik saldırısı, içeriğin dışında taramaya sebep oluyor
 *  Konu 979 : Siteler ve Uyarılar ağaçları bozulabilir
 *  Sorun 981: Yardım dosyasını uluslararsı hale getirme
 *  Sorun 982: API anahtarı
 *  Sorun 986 : Yeni ScanProgress iletişim uygulaması ve eklenti atlama işlevselliği
 *  Konu 987 : Komut satırı üzerinden keyfi yapılandırma dosya değerlerinin ayarlanmasına izin ver
 *  Konu 988 : ZAP Help başlangıçtan önce çöküyor
 *  Konu 989 : Bir HTTP oturumuna bir sağ tık seçeneği "Kullanıcı ekle" ekle
 *  Sorun 991: Eklenti/Tarama kuralı gözden geçirme isteği - Kalıcı XSS
 *  Konu 996 : ESC tuşuna basıldığında tüm diyalogların kapanmasını sağla
 *  Sorun 997: Session.open addPath'in hatalı kullanımını bildiriyor
 *  Sorun 998: Gereksiz regexp arama ZAP'i durdurur
 *  Sorun 999 : Geçmiş yanlış sırada yüklendi
 *  Sorun 1002: Betikler aracılığıyla Kimlik doğrulama için destek ekleme
 *  Konu 1003 : XXE Güvenlik Açığı Test Eklentisi
 *  Sorun 1004 : Git meta-datasını kullanarak kaynak kod açığa çıkartılır
 *  Sorun 1005: Subversion meta verisini kullanarak Kaynak Kodu açığa çıkarma
 *  Sorun 1006: Git meta verisini kullanarak web uygulamalarını tarama
 *  Sorun 1007 : Subversion (SUV) meta-verisini kullanarak web uygulamalarını tarama
 *  Konu 1010 : Fuzz sonuçlarının sınıflandırılmasına izin ver
 *  Sorun 1012 : Kodlama / Kod çözme diyaloğu - HTML ve JavaScript kodlamayı destekler IdealFirstBug
 *  Sorun 1016 : Credits.html'de HTML kodlama görüntüleme sorunu
 *  Sorun 1017: 0.0.0.0'a ayarlanmış proxy yanlış PAC dosyası oluşturulmasına neden olur
 *  Sayı 1018: AbstractAppParamPlugin uygulamalarının parametre türüne erişmesine izin verir
 *  Sorun 1019: Kötü JAVA\_HOME ile ZAP'in başlatılması karışık bir hata mesajı gösterir
 *  Sorun 1020 : Request/Break sekmelerinde eklenti yapabilme görünümü için tekrarlı "Gövde: Tablo"
 *  Sorun 1021: Aktif Tarayıcı çalışırken OutOutOfMemoryError hatası
 *  Sayı 1022: Proxy - Proxy işlemi görmüş bir mesajı geçersiz kılmayı sağlar
 *  Sorun 1023: Komut Dosyası Konsolu sekmesi - Tutarsız durumdaki Çalıştır/Durdur butonları
 *  Sayı 1024: Büyük Yanıt görünümü, yanıt gövdesi olmasa bile gösterilecektir.
 *  Sorun 1025 : "Script Console" seçilen metin alanlarıyla bir anahtar girerken NullPointerException
 *  Sorun 1030 : Yükleme ve kaydetme tarama politikaları
 *  Sorun 1031 : Aktif Tarayıcıya Parametre Hariç Tutma özelliklerini ekleme
 *  Sorun 1032 : Komut Dosyası Tabanlı Kimlik Doğrulaması için API desteği ekleyin
 *  Sorun 1033 : org.zaproxy.clientapi.core.Alert equals() metod geçersiz kılmaz
 *  Sorun 1037 : JSON RPC parametreleri doğru ayarlanmaz
 *  Sorun 1039 : Dış Yönlendirme eklentisi Doğruluğunu geliştirin
 *  Sorun 1041 :127.0.0.1 Site, yerel olarak çalışıyorsa Etkin Tarama eklentileri başlatılmaz
 *  Sorun 1042 : Önemli olan sorunlar bir önceki oturum açılacak
 *  Sorun 1043 : Özel etkin tarama iletişim kutusu
 *  Sorun 1044 : Zorunlu kullanıcı modu oturum boyunca kaydedilmez / yükler
 *  Sorun 1046: HttpResponseHeader'daki getHttpCookies () yöntemi, alan adını doğru bir şekilde ayarlamıyor
 *  Sorun 1047: Yedek dosyalar Zap tarafından tespit edilemedi
 *  Sorun 1049 :Hızlı çoklu model arama bileşeni
 *  Sorun 1050 : Komut Dosyası tabanlı Giriş Vektörleri
 *  Sorun 1051 : Zap tüm ağ arayüzlerine hizmetlerine bağlayabilir
 *  Sorun 1052 :Etkin tarama eklentileri için Geri Arama API'sı
 *  Sorun 1053 : Bağ benzerliği ve LCS algoritması bileşeni
 *  Sorun 1055 : Eklentilerden önce uzantıları yükle
 *  Sorun 1057 :Yükleme sonrası işlemleri için bir Extension.postInstall () yöntemi ekleyin
 *  Sorun 1059 : Komut Dosyası Tabanlı Kimlik Doğrulaması için Jython desteğini ekleyin
 *  Sorun 1060 :Komut Dosyası Tabanlı Kimlik Doğrulaması için JRuby desteğini ekleyin
 *  Sorun 1061 :Yeni komut dosyası oluştururken uygun Komut Türü, Motor ve Şablon seçin
 *  Sorun 1603 : Gzipped içerik ekleme kodunu çözme seçeneği (komut dosyaları için işleme sıkıştırma yöntemi)
 *  Sorun 1065 : ExtensionScript'leri ExtensionScriptsConsole'e yeniden adlandırın
 *  Sorun 1066 : Komut dizileri kullanıcı arayüzünden Komut Tabanlı Kimlik Doğrulamasını hızlı bir şekilde ayarlamak için destek ekleyin
 *  Sorun 1068 : Zap yanıtlarda kaynak kodu algılamaz
 *  Sorun 1069 : Destek .-: Zest değişken adlarında
 *  Sorun 1071: Zest komut dosyasını kullanırken, "Yanıt gövdesinde değiştir" yanlış İçerik-Uzunluk başlığını gönderiyor.
 *  Sorun 1072 :SQLDataException:veri istisnası: dize verileri, sağ kesme
 *  Sorun 1074 : Eklenen seçenekler sadece gösterilen komut dosyasından çıktı
 *  Sorun 1075 : Değişken TableHistory için toplu kayıtlar Performans silinir
 *  Sorun 1076: Oluşturulan geçici iletileri silmek için etkin tarayıcı değiştirin. Performans
 *  Sorun 1077: Oluşturulan geçici iletileri silmek için (HTTP) bulanıklaştırıcıyı değiştir Performans
 *  Sorun: 1078: Temel ileti türü kesme noktası yöneticisi uygulamasına geçmek için ExtensionBreak'i değiştirin
 *  Sorun 1079 : Yanlış yerleştirilen ana açılan menü ayırıcılarını kaldırın
 *  Sorun 1080 : Kullanıcı Kılavuzu HTML sayfaları yanlışlıkla platform varsayılan kodlamasına dayanıyor
 *  Sorun 1081: Açılır pencere çağırdığında ExtensionPopupMenu, ExtensionPopupMenu (ve ExtensionPopupMenuItem) alt öğesini "bildirmelidir"
 *  Sorun 1082 : Arama URL'si yanlış konumda vurgulanıp eşleşir
 *  Sorun 1083 : Karşı çıkma methodu ExtensionPopupMenuItem\#isSuperMenu()
 *  Sorun 1084 : "Siteler" sekmesinde bir düğüm seçilirken NullPointerException oluştu
 *  Sorun 1085 : Ekleme/Kaldırma pop up menu yöntemle öğeler açılır View\#getPopupMenu()
 *  Sorun 1086 : Dinamik olarak ekleme/değiştirme pasif tarayıcıları kaldırmak için izin ver
 *  Sorun 1087 : Pasif tarayıcıları dinamik olarak eklemek için uzantıları değiştirin
 *  Sorun 1088 : ExtensionPopupMenu\#prepareShow Yöntemi elden çıkarın
 *  Sorun 1089 : Değişim ExtensionPopupMenu uzantıyı onurlandırmak için yöntemler açılır
 *  Sorun 1090 : Hedef uzantı etkin değilse, açılır menüler eklemeyin
 *  Sorun 1091 :CoreAPI- Geçici tarih kayıtlarının kimliklerini alamayınız
 *  Sorun 1092 : SearchThread - Silinmiş iletilerin IDs almazsın
 *  Sorun 1093 : Büyük gövde uyarısı yapan bir HTTP isteği gövde görünümü ekleyin
 *  Sorun 1094: ExtensionManualRequestEditor'u yalnızca GUI modunda ise görüntüleme bileşenlerini eklemek için değiştirin
 *  Sorun 1095 : ExtensionPopupMenu uygunken Ana pop up sub menü beraberinde değiştirilir
 *  Sorun 1096 : AddOnLoader hatalı isimlendirilir yöntemi bildirildikten sonra eklenti dosyalarını kaldırır
 *  Sorun 1097 : Değiştirmek "Run applications" (çağırmak) zap-uzantılar projesi
 *  Sorun 1098 : Değiştirmek AJAX Spider yardımcı sayfalarda " Ajax Spider" eklemek ( ve onları güncelemek)
 *  Sorun 1099 : ZAP API için görmezden gelmek seçenek metodları açıklama ekle
 *  Sorun 1100 : ZAP API'sinde açıklanmaması gereken seçenek yöntemlerine açıklama yapın.
 *  Sorun 1101 : Pasif tarayıcıları değiştirmek için IDs ortaya koy
 *  Sorun 1102 : Ajax Spider - Değiştirir ajax spider proxy beraber çekirdek proxy
 *  Sorun 1103 : Komut Konsol - "Çalıştırmada temizle" etkinleştirildiyse bile çıktıyı temizlemeye izin ver
 *  Sorun 1104: Zip ToggleButton (eklenti) ile düğme durumuna dayalı bir araç ipucu metni belirleyen tüm geçiş düğmelerini değiştirin
 *  Sorun 1105: Düğmenin durumu (eklenti) temel alınarak geçiş düğmelerinin 'manuel' güncellemesini kaldır
 *  Sorun 1106: Geçmiş kaydı silindiğinde, HistoryList'in geçmiş ID indeksiyle eşleştirilirken güncellenemiyor
 *  Sorun 1110 : : Spider API'yı kullanarak parametrelerin nasıl işlendiğini API- ayarlanamıyor
 *  Sorun 1111: "Seçenekler" diyaloguna erişirken, başlangıçta (otomatik olarak) Güncellemeleri Al opsiyonunun devre dışı bırakılıp bırakılmadığını kontrol et
 *  Sorun 1112 : Değişken ZAP ( core ) yeni ekleri yapısı üzerinde desteklemektedir
 *  Sorun 1113 : Değişken yapı eklenti dir ( yardım ve kaynaklar)
 *  Sorun 1118 : Uyarı Sekmesi senkronize etmemezsiniz
 *  Sorun 1119 :Spider Benzer URL'den birden fazla form algılamaz
 *  Sorun 1120 : Kurallar kaldırmada ileti paketi kullanıyorsa kaldırma eklentisi başarısızdır
 *  Sorun 1121: Tarama süreci penceresi Arayüz donmalarına sebep olabiliyor
 *  Sorun 1122: Eklenti ek bilgileri
 *  Sorun 1125: Jython betiki Proxy betiki olarak tekrar alınamadı
 *  Sorun 1126: Kırılma noktaları filtrelerindeki hatalar
 *  Sorun 1127 : Özellik isteği: Komut dosyalarının ara çalıştırmasına izin verir
 *  Sorun 1131 : Eklenti içerisindeki Zest Intercept eylemlerini destekleyin
 *  Sorun 1132 : HttpSender '' Bir çerez bağlantısı isteği gönderilir'' seçeneği yok sayar
 *  Sorun 1134 : Pasif Tarama Kuralı regexes onaylanmaz
 *  Sorun 1135 : Eğer cfu başlatmak için çalıştırsanız Marketplace sekmesi kendini yükseltemez
 *  Sorun 1137 : Ağları sildiğin zaman ZAP kilitler
 *  Sorun 1138 : Pasif Tarama Kuralı değişiklikleri kaydedilemedi
 *  Sorun 1145 : Eğer virgül kulanırsanız çerez ayrıştırması hata verir.

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Tanıtım</a></td>
   <td>ZAP'a giriş</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">S&uuml;r&uuml;mler</a></td>
   <td>s&uuml;r&uuml;mlerin tam seti</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Katkıda bulunanlar</a></td>
   <td>bu s&uuml;r&uuml;m&uuml; m&uuml;mk&uuml;n kılan insanlar ve gruplar</td>
  </tr> 
 </tbody>
</table>