# Sürüm 1.4.0 #

Bu sürümde aşağıdaki değişiklikler yapıldı:

## Önemli değişiklikler: ##

### Sorun 133: Yanıt Paneline Sözdizimi vurgalama ekleme ###

HTML panelleri şimdi değiştirilebilir sözdizimi vurgulamasını destekliyor.

### Sorun 153: fuzzdb birleştirme ###

Fuzzer, fuzzdb (https://github.com/fuzzdb-project/fuzzdb) fuzz dosyaları içeriyor.
Bazı fuzzdb dosyalarının virüsten koruma amaçlı ortak anti virüs tarayıcılarına neden oldukları için bırakıldığını unutmayın.
Bunları değiştirebilir ve fuzzdb'nin en son sürümünü indirip 'fuzzers' kitaplığında genişleterek fuzzdb'yi yükseltebilirsiniz.

### Sorun 212: Parametre analiz ###

Yeni bir Params sekmesi bir sitenin kullandığı tüm parametrelerin özetini gösterir.

### Sorun 228: Geliştirilmiş XSS tarayıcı ###

Çapraz Site Senaryosu aktif tarayıcısı, muhtemel XSS sorunlarını bulmak ve daha az yanlış pozitif rapor vermek için baştan yeniden yazıldı.

### Sorun 244: Veri kanalı pasif izleyiciyi kontrol edin ###

Aşağıdaki kontroller Watcher tarafından aktarıldı (buna bakmamıza olanak sağlayan Chris Weber'e teşekkürler):

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Pasif Kesişen Domain Komut Dizisi Belgesini Kontrol Edin .cs</td>
   <td>alanlar arası javascript dosyalarının dahil edilmesini denetler.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Pasif &Uuml;stbilgi Cache Control' &uuml;n&uuml; Kontrol Edin .cs</td>
   <td>HTTP &ouml;nbelleğini kontrol eder-SSL sayfalarındaki başlığı kontrol eder.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Pasif &Uuml;stbilgi Eksik İ&ccedil;erik T&uuml;r&uuml;n&uuml; Kontrol Edin .cs</td>
   <td>content-Type HTTP &uuml;stbilgisinin eksik olmadığını kontrol eder.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Pasif &Uuml;stbilgi &Ccedil;er&ccedil;eve Se&ccedil;eneklerini Kontrol Edin .cs</td>
   <td>x-FRAME-OPSİYONLARININ eksik veya yetersiz olduğunu kontrol eder.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Pasif &Uuml;stbilgi ieXss Korumasını Kontrol Edin .cs</td>
   <td>x-XSS-Protection'ın IE'nin XSS korumasını devre dışı bırakacak şekilde ayarlanmadığını denetler.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Pasif &Uuml;stbaşlık Mime &Ccedil;&ouml;z&uuml;mleyicisini Kontrol Edin .cs</td>
   <td>x-CONTENT-TYPE-OPTIONS'ın ayarlandığını kontrol eder.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Pasif Bilgi Gizliliği Veri Tabanı Hatalarını Kontrol Edin .cs</td>
   <td>veritabanındaki hata mesajlarını denetler.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Pasif Bilgi Gizliliği Hata Ayıklama Sorununu Kontrol Edin .cs</td>
   <td>hata mesajlarının ayıklanmasını denetler.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>URL' deki Pasif Bilgi Gizliliğini Kontrol Edin .cs</td>
   <td>uRL parametrelerindeki bilginin ortaya &ccedil;ıkarılmasını denetler.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Check.Pasv.InformationDisclosure.ReferrerLeak.cs</td>
   <td>bilgiyi ortaya &ccedil;ıkarmak i&ccedil;in HTTP Y&ouml;nlendirici başlığını denetler.</td>
  </tr> 
 </tbody>
</table>

### Sorun 253: Uygulanabilir uzantılar ###

Tam uzantılar artık ZAP'ın tüm özelliklerine tam erişime sahip dinamik olarak ZAP'a uygulanabilir.

## Küçük değişiklikler: ##

### Sorun 54: Temiz kapatma ###

### Konu 90: Güvenli olmayan SSL / TLS yeniden görüşümü için GUI desteği ekleyin ###

### Konu 102: İşlenmemiş tepki ve isteği kaydedin ve yanıt ve istek bölümünü kaydedin ###

### Konu 126: Çalışma dizini ve yapılandırma dosyasının cmd satırı üzerinden ayarlanmasına izin ver ###

### Konu 154: Raporlara parametre kimliği ekleme ###

### Sorun 164: Araç çubuğu yapılandırma butonu ###

### Konu 168: Web sayfalarında gizli alanları göster ###

### Konu 192: Kesme noktalarını etkinleştir / devre dışı bırak ###

### Konu 193: Dizin traversal güvenlik açıklarını algıla ###

### Konu 194: Geliştirme: Arama panelinde istek kimliğini göster ###

### Konu 200: CSRF güvenlik açıklarını tespit etme ###

### Konu 230: Zap.sh dosyasını sembolik bağlarla başa çıkmak için geliştirin ###

### Konu 236: URLencoding arasında geçiş yapma seçeneği ###

### Sayı 242: Sağ tıklama ile düğüm / istek / cevap dışa aktarılır ###

### Sayı 248: Uyarıları sil / özellik testi talebini tekrarla ###

### Sayı 251: Uyarı kodlarının tekrar yapılandırılması ###

### Konu 253: Uzantıların bağımlılıkları tanımlamalarına izin ver ###

### Sorun 270: Simge değişiklikleri ###

### Sorun 277: Sağ tıklama menü öğelerini mantıklı hale getirme ###

### Sorun 279: Çekirdek uzantıları ###

### Sorun 282: Uzantılara yazar, açıklama ve URL ekleme ###

## Hata düzeltmeleri: ##

### Sorun 42: Gelişigüzel Yönlendirme ###

### Sorun 94: PKCS\#11 sürücüsü ###

### Sayı 107: Tutulan son talep / yanıt kırma penceresinde kalır ###

### Sayı 135: Siteler Panelindeki kırık URL'ler ###

### Sayı 148: Yeni HTTP Paneli Geri Al / Yenile yöneticisini kırdı ###

### Sayı 180: GET talebi için tablo şeklindeki görünüm ###

### Sorun 187: Şifreleme sorunları ###

### Sorun 197: Kod çözücü base64 girdisini satır sonları olmadan işleyemiyor ###

### Sayı 198: "NULL" karakterli bir "Parametre müdahale" uyarısı ortaya çıkarsa rapor oluşturulmaz ###

### Sorun 210: Aktif bir tarama sırasında "Yol Geçişi" seçeneğini kullanırken gerçekleşen bir istisna ###

### Sayı 223: Hiçbir düğüm ağacı seçilemediği zamanlarda, "Siteler" sekmesinde bir pop-up seçeneği seçerken, yada "Görünümden sil" veya "DB'den Sil" komutlarında istisna gerçekleşebilir ###

### Sorun 224: geçerli alan dışında bir proxy port numarasından kurtarmak çok fazla zaman alır ###

### Sayı 225: Bir seçenek değeri, å, ä, ö gibi genişletilmiş karakterler içeriyorsa, ZAP başlarda ortaya çıkar ###

### Sorun 226: proxy port numarası düzenleme kutusu milyonlarca karaktere izin vermemeli ###

### Sayı 227: Aletler ve Seçenekler bir önceki zaman gittiğiyle aynı sekmeye gitmelidirler ###

### Sorun 237: Hata: HTTP Panelleri ile İlgili Sorunlar ###

### Sorun 238: Özel Fuzz Dosyası kullanırken ki olağan dışı durum ###

### Sorun 241: sabit performans için zap.sh Xmx değeri ###

### Sayı 243: DynamicLoader yerel kavanozdan yüklendiği zaman, paket adını pek önemsemez ###

### Sorun 246: Pragma Başlığı, HTTP/1.1 istekleri için Önbellek Kontrol Başlığı gerektiriyor ###

### Sorun 255: XML bağlamında yasadışı karakterden dolayı API'daki istisna ###

### Sayı 256: HttpMessage.setGetParams looses'ın çağrılması bağlantı noktasının kaybedilmesine sebep olur ###

### Sorun 260: Silinirken istisna ("Sil" (DB'den)")" Geçmiş" sekmesi girdileri ###

### Sorun 261: Kısmi dil eşleşmesi çalışmıyor ###

### Sayı 262: "Zayıf kimlik doğrulama" uyarıları örümcek ile gösterilmemektedir ###

### Sayı 263: "güvenlik bayrağı içermeyen çerez" uyarıları örümcek ile birlikte gösterilmiyor ###

### Sayı 264: "Manuel İstek Düzenleyicisi" / "Tekrar Gönder" diyaloglarındaki istisnalar ###

### Sorun 268: ZAP Rapor XML'sini Değiştir ###

### Sorun 269: Örümcek derinlik parametresi ###

### Sayı 274: Silme / Boşaltma seçeneklerini düzenleme ###

### Sayı 280: Sitelerin ağacındaki kaçış URL'leri ###

### Sayı 283: RFE: Yazı tipi kenar yumuşatması, istek / yanıt içerisinde varsayılan olarak etkinleştirilmemiş ###

### Sorun 284: İstek/yanıt vb. başlık panelleri çok küçük ###

### Sorun 286: Fuzz sonuçları için vurgulanmamış arama dizisi ###

### Sorun 287: Pasif tarayıcı yeni anticsrf simgelerini almaz ###

### Sorun 289: Virüs uyarılarına neden olan fuzzdb dosyaları ###

### Sorun 291: Yol Geçişi 'param' boş ancak param adına 'saldırı' ###

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Tanıtım</a></td>
   <td>ZAP tanıtımı</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">S&uuml;r&uuml;mler</a></td>
   <td>s&uuml;r&uuml;mlerin tam seti</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Katkıda bulunanlar</a></td>
   <td>bu serbest bırakmayı m&uuml;mk&uuml;n kılan insanlar ve gruplar</td>
  </tr> 
 </tbody>
</table>