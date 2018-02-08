# Sürüm 2.1.0 #

Bu sürümde aşağıdaki değişiklikler yapılmıştır:

## Küçük değişiklikler: ##

### Konu 355: duruma bağlı Fuzzinge izin vermek ###

### Konu 475: Http oturumları özel cookie değeri ###

### Konu 484: zap.sh dosyasında java versiyonları kontrol etmek ###

### Ana menü ekranında, talep ve cevabı aynı anda görmek için izin ###

### Konu 505: Http oturumu API uygulaması ###

### Konu 515: otomatik mesaj yüklemesini kullanmak için eklentileri değiştirmek ###

### Benzersiz ön eke sahip olmak için eklenti ileti tuşlarını değiştirin ###

### Konu 518: OData desteği eklemek ###

### Konu 537: kullanıcı tanımlı uzantılara sahip dosyaları / kaynakları tarama seçeneği ###

### Konu 538: Geçmiş günlüğündeki ardışık olmayan satırların seçilmesine izin ver ###

### Konu 542: etkinleştirmek için api(yazılım programlama arayüzü)-komut sistemi penceresine gözat ###

### Konu 551: Anti csrf tokenların listesi için csrfmiddlewaretoken ekle ###

### Sorun 552: ZapNumberSpinner 'ın bir alt sınıfını ZapPortNumberSpinner yapmak ###

### Konu 553: İkazları amacına göre filtrelemek için seçenek ekle ###

### Konu 561: Sağa tıklama seçeneğiyle URLleri ( internet adresi sayfasının kaynağı) kopyalama ###

### Konu 566: Genel açılır pencereler oluşturmak için sınıflara ayırmak ###

### Konu 568: Uzantıların komut satırından çalıştırılmasına izin ver ###

### Konu 569: Örümcek ağ taramasının önceden ziyaret etmeden başlatılmasına izin ver ###

### Sorun 587: JBroFuzz 2.5' e güncelle ###

### Eğer açılan menü öğeleri görünmüyorsa ana açılır menüyü gösterme ###

### Sorun 597: Mevcut eklentiler üzerinde "Yazar" alanı gösterilmesi (''Pazaralanı'' sekmesi) ###

### Konu 602: URL'leri( adresi sayfasının kaynağı) dosyaya gönderirken dosya türünü seçmesine (açıkça) izin ver ###

### Sorun 605: Üstbilgi üzerinden zorla kesişmeler ###

### Sorun 621: Vekil URL'ye yönelik istekleri işlemek (ve bir PAC dosyası oluşturmak) ###

### Konu 638: Onları kaydetmek yerine sürekli ve anlık oturumlar ###

## Düzeltilen hatalar: ##

### Sorun 150: org.owasp.jbrofuzz.system.Logger.checkOrCreateDirs da java.io.IOException ###

### Sayı 205: "Başlatıldığı zaman proxy kimlik bilgilerini iste" işaretli olduğunda önceden kaydedilmiş bir seçenek olan (Araç Çubuğu) başlatıldığı sırada ayarlanmaz. ###

### Konu 317: Çöp sepeti düğmesini taşımak (ya da korumak) ###

### Konu 452: API'nın (yazılım programlama arayüzü)- eş zamanlı olmayan kapanması ###

### Sorun 488: Varsayılan kategori için, bir eklenti yükledikten / kaldırdıktan sonra güncellenmeyen mevcut Fuzz kategorileri (fuzz dosyaları ile) ###

### Konu 490: Yeniden kimlik doğrulama sadece aktif tarayıcıyla çalışır ###

### Konu 499: Elle yapılan istek düzenleyicisiyle bir eklenti kaldırırken NullPointerException( java ortamında, bir nesne değişkenine \* bir değer atanmazsa ve bu değişken kullanılmaya çalışılırsa; örneğin bu nesnenin bir metodu kullanılmaya çalışılırsa oluşan hata) oluştu ###

### Konu 500: El ile yüklenen bir eklentiyi kaldırırken NullPointerException( java ortamında, bir nesne değişkenine bir değer atanmazsa ve bu değişken kullanılmaya çalışılırsa; örneğin bu nesnenin bir metodu kullanılmaya çalışılırsa oluşan hata) oluştu ###

### Sayı 501: ExtensionFactory, kurulumu kaldırılan eklentilere (uzantılarla birlikte) referanslar sağlar ###

### Konu 502: El ile yüklenen eklentiler kurulu kalmıyor ###

### Konu 504: Eklentileri manuel olarak yükledikten sonra yüklü eklentilerin tablosu güncelleşmeyebilir ###

### Konu 507: Hızlı başlangıç sekmesi bir kaydırma bölmesine sahip değil ###

### Konu 508: Bazı eklentiler kaldırıldığında tüm bileşenlerini boşaltmıyor ###

### Sayı 509: Eklenti kaldırılacağında eklenti ResourceBundle'ı kaldırın ###

### Sorun 510: Eklenti kaldırılacağında eklenti HelpSet'i kaldırın ###

### Konu 511: Alt bilgi durum etiketlerini kaldırmak için eklentilere izin ver ###

### Konu 512: Tarama paneli tarafından eklenen alt bilgi durum etiketini kaldırmaya izin ver ###

### Konu 513: Eklenti yüklendiğinde hemen gösterilmeyen alt bilgi durum etiketleri ###

### Sorun 514: Zorlanmış arama motoru taban bilgisi durumu etiketi hala anahtar simgesi kullanıyor ###

### Konu 517: Eklentiler yüklendiğinde "ana" sınıf yükleyicisine eklenir ###

### Sayı 520: "Uyarılar" raporu oluşturulurken ortaya çıkan Kayıp Kaynak Harici Durumu ###

### Sayı 524: Ana bilgisayar kimlik doğrulaması, devre dışıyken bile kullanılabilir ###

### Konu 525: " Tüm URLleri(internet adresi sayfasının kaynağı) dosyaya aktar/raporla..." başarısız ###

### Konu 528: Tarama ilerleme penceresi negatif ilerleme zamanlarını gösterebilir ###

### Konu 533: varsayılan bağlantı noktaları 80 ve 443 numaralı site ağacına eklenir ###

### Konu 540: Yanıt sekmesi konumu değiştiğinde gizlenen çalışma sekmelerini en üst düzeye çıkar ###

### Konu 548: Diff mesajları "Diff" diyaloguna eklenir ###

### Konu 549: "Siteler" ağacı kök node ve bir küçük node seçildiğinde diff menü öğesi etkinleşir ###

### Konu 550: Fuzzer - Buffer Overflow java.sql.SQLDataException nedeniyle durur: veri istisnası: dizi verisi, sağ kesme ###

### Konu 558: Otomatik etiketleme bozuk ###

### Konu 564: Eğer destek dosyaları kullanılıyorsa etkin tarayıcı askıda kalabilir ###

### Konu 565: Pazar: İndirmeler, upstream proxy yapılandırmayı kullanmaz ###

### Konu 567: İmla hatası ###

### Konu 574: API(yazılım programlama arayüzü) üzerinden çağrıldığında örümcek ağı başarısız oluyor ###

### Konu 579: Bazı (inşa) hedefleri platformun varsayılan kodlamasına hatalı olarak güveniyor ###

### Konu 582: Hayalet program modunda bir oturum açılırken NullPointerException (java ortamında, bir nesne değişkenine bir değer atanmazsa ve bu değişken kullanılmaya çalışılırsa; örneğin bu nesnenin bir metodu kullanılmaya çalışılırsa oluşan hata) ###

### Sorun 583: "WebSockets" eklentisi yüklü olarak daemon modunda bir oturumu yönetirken NullPointerException oluştu ###

### Konu 588: Oturum değişirken ExtensionHistory.historyIdToRef temizlenmiş olmalı ###

### Sayı 593: Örümceğin bitirmesini beklemeden önce Hızlı Başlatma etkin taramayı başlatabilir ###

### Konu 614: SessionFixation etiketleri yanlış ###

### Sayı 616: Örümcek kolları yanlış parçaları içeren eylemlere doğru şekilde yaklaşamıyor. (\#) ###

### Konu 617: Bir bağlam spiderlanırken NullPointerExceptio ###

### Konu 622: Yerel proxy(vekil sunucu), istekleri kendisine doğru şekilde algılayamadı ###

### Konu 626: İkaz metin alanlarının kaydırma çubuğu her zaman alttadır ###

### Konu 627: Eklentilerin ana araç çubuğu düğmelerini / ayırıcılarını kaldırmasına izin verin ###

### Konu 628: Eklentilerin kayıtlı API'yı(yazılım programlama arayüzü) kaldırmasına izin verin ###

### Konu 632: Manuel İstek Düzenleyici diyalogu (HTTP) yapılandırmaları doğru kaydedilmedi ###

### Konu 633: Otomatik etiket tarayıcıları pasif tarayıcı tablolarında gösterilir ###

### Konu 634: Pasif tarayıcı tablolarında gösterilen boş pasif tarayıcı ###

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Giriş</a></td>
   <td>ZAP'a giriş</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">S&uuml;r&uuml;mler</a></td>
   <td>b&uuml;t&uuml;n s&uuml;r&uuml;mler</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Katkıda bulunanlar</a></td>
   <td>Bu s&uuml;r&uuml;m&uuml; m&uuml;mk&uuml;n kılan insanlar ve gruplar</td>
  </tr> 
 </tbody>
</table>