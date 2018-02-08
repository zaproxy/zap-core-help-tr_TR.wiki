# Sürüm 2.2.0 #

Bu sürümde aşağıdaki değişiklikler yapıldı:

## Büyük değişiklikler: ##

### Sayı 717: Komut dosyaları: birden fazla komutu destekleme ve ZAP bileşenleri içine gömme ###

### Mozilla Zest için destek: https://developer.mozilla.org/en-US/docs/Zest ###

### Mozilla Plug-n-Hack için destek: https://developer.mozilla.org/en-US/docs/Plug-n-Hack ###

### Başıkları taramanın yanı sıra JSON ve XML için destek ###

## Küçük değişiklikler: ##

### Sorun 711 : XML tarama taleplerine destek ###

### Sorun 713 : Sorunlara CWE ve WASC numaraları ekle ###

### Sorun 719 : Daha fazla seçenek içeren özel http kesme noktaları ###

### Sorun 738: Sekmeleri / Pencereleri gizlemek için seçenekler ###

### Sorun 750 : Metin tabanlı olmayan komut dosyası dillerini desteklemek için komut konsolunu iyileştirin ###

### Sorun 752 : İlk çalıştırıldığında yeni bir CA kökü oluşturun ###

### Sorun 775 : Ana makinenin komut satırından ayarlanmasına izin ver ###

## Hata Düzeltmeleri: ##

### Sorun 555: Http panelleri varsayılan olarak onaltılı görünümündedir ###

### Sayı 599: Kaydetme oturumu api'si, aynı isme sahip farklı bir oturumun üzerine yazmasına izin vermiyor ###

### Sayı 630: URLCanonicalizer.getCanonicalURL, URL'leri 'yarı' deşifre edilmiş şekilde üretir ###

### Konu 631: URLCanonicalizer.buildCleanedParametersURIRepresentation URL'leri yüzde-kodlanmış formda ve deşifreli getirir ###

### Sorun 652: Büyük tarama çok uzun sürdüğünde kapatma (Ascan kayıtlarını silerek) ###

### Sorun 655: API kodlama sorunları ###

### Sayı 665: Boş yol bileşeni olan bir URI ile proxy işlemi uygularken oluşan Boş İşaretleyici Harici Durumu ###

### Sayı 666: JSONException, gerekli parametre(ler) olmadan bir API eylemi ararken ###

### Sayı 669: Java 1.7'de bulunan sertifika algoritması kısıtlamaları ###

### Sayı 674: ApiGeneratorUtils'e HttpSessionAPI ekleyin ###

### Konu 685: "Fuzzers" dizinine taklit dosya ekle ###

### Konu 686: ProxyThread'de HttpException (hata olarak) logla ###

### Sayı 687: HTTP yanıt üstbilgi ayrıştırıcısını daha az katı olacak şekilde düzenleme ###

### Sayı 690: İçerik Doğrulama URL'leri üzerine manuel olarak yazma konusunda başarısız olmaz. ###

### Sorun 691: Eski eklentileri tanıma ###

### Sorun 692: zap.sh tarafından bulunan java versiyonlarını raporla ###

### Sayı 693: Komut satırı tüm seçenekleri göstermelidir ###

### Sorun 694 : Internet Explorer'daki API arayüzü hataları ###

### Sayı 695: Siteler ağacı, API tarafından yaratılan yeni oturumu temizlemiyor ###

### Sayı 696: Zap Numara Değiştiricisini kullanmak için "Ajax Örümcek" eklenti seçeneklerini değiştirin ###

### Sayı 697: Bir API eylemi olan "proxy.pac" yanlış etki alanı / bağlantı noktası meydana getirebilir ###

### Sayı 698: Pasif Tarayıcı API görünümü "recordsToScan" iletilerini taramayı tamamladıktan sonra tekrar -1'e döner ###

### Sorun 699 : Yardım sayfalarındaki HTML hatalarını düzelt ###

### Sayı 702: Çalışan ZAP sürümü için hedeflenmemişlerse yeni eklenti sürümleri yüklemeyin ###

### Sayı 703: "önceden yüklenmemiş" ve "sürümden olmayan" eklentili ZAP sürüm kısıtlamaları, zaten "yüklü" eklentiler için saygı göstermez ###

### Sayı 706: ZAP API, doğru sorgu parametrelerini "&" karakterleri ile doğru şekilde ayrıştırmıyor ###

### Sayı 710: URLCanonicalizer.getCanonicalURL, sorgu parametrelerini "&" ve "=" karakterleri ile ayrıştırma konusunda sorun yaşıyor ###

### Sayı 712: HttpSessions API eylemi olan "setSessionTokenValue", sitenin oturum simgelerine oturum belirten bir isim eklemelidir ###

### Sorun 720: standart olmayan http metodlarını gönderememe ###

### Sayı 721: Sunucu, bir istek gövdesi beklediğinde, POST olmayan ve PUT istekleri bir 504 uyarısı alıyorlar ###

### Sorun 724 : Mesaj panelinde gösterilecek olan uyarı mesajını klonlama ###

### Sorun 725 : Uyarı panel bölgesini temizle ###

### Sayı 726: Aktif tarayıcı değişkenlerinin özel durumlarını yakalama ###

### Sorun 727: Otomatik olarak oluşturulan HTTP oturumlarının adı her zaman İngilizce'dir ###

### Sorun 728: HttpSessions API'si aracılığıyla belirli bir adla bir oturum oluşturmaya izin ver ###

### Sorun 729 : NTLM kimlik doğrulama kodunu güncelle ###

### Sayı 730: (eklenti üzerindeki) "Eklentiler" seçenekleri panelinde devre dışı bırakılan bir uzantı seçildiği sırada ortaya çıkan MissingResourceException ###

### Konu 731: MissingResourceException ve ExtensionFuzz etkin ve ExtensionBruteForce devre dışı ###

### Sayı 736: Eklenti sınıfı yükleme stratejisini son aileye doğru değiştir ###

### Sayı 737: "Ajax örümcek" eklenti bağlılıklarını tekrar yükleyin ###

### Sayı 756: İçerik Panoların aralarında iletişim kurmasına izin verir ###

### Sayı 763: Hayalet modunda kullanılırken XML raporu boştur ###

### Konu 764: HTTP fuzz sonuçları sağ tık menüleri desteklemez ###

### Konu 766: Fuzz sonuçları aramaya başlık dahil değil ###

### Sayı 767: HTTP oturumu API'si daha az sıkı olabilirdi ###

### Sayı 772: İçerik bilgisini yüklerken / kaydederken yeniden yapılandırma ###

### Sorun 774 : Sürüm betik dizinini kapsamıyor ###

### Sorun 776 : Eklentilere ZAP'ı kaydedilmemiş kaynaklar varken kapatılmak istenirse uyarı ekle ###

### Sayı 777: Bağlama dahil et veya bağlamdan dışarıya çıkar işlemlerini yaparken kullanılan değişiklikler iptal edilemiyor ###

### Sayı 782: Bir WebSocket kanal URL'si içerikten ayrı tutulduğunda verilen NoSuchMethod hatası ###

### Sorun 785 : Java 1.8 ile uyumlu olabilmesi için zap.sh'yi değiştir ###

### Sayı 786: Anlık görüntü oturumu menü parçası çalışmıyor ###

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Giriş</a></td>
   <td>zAP'a giriş</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">S&uuml;r&uuml;mler</a></td>
   <td>b&uuml;t&uuml;n s&uuml;r&uuml;mler</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Jenerik</a></td>
   <td>bu serbest bırakmayı m&uuml;mk&uuml;n kılan insanlar ve gruplar</td>
  </tr> 
 </tbody>
</table>