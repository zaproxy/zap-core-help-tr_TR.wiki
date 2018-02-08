# Seçenekler Aktif Tarama Giriş Vektörleri ekranı #

Bu ekran yapılandırmanıza olanak sağlar [aktif tarama][] giriş vektörleri.
Bunlar aktif tarayıcının saldırıya uğrayacağı unsurlardır.
Desteklenen tüm öğelerde tarama daha uzun sürer, fakat bazı öğelerin taranmaması durumunda bazı güvenlik açıkları ortaya çıkabilir.

### Yerleştirilebilen Hedefler ###

Aktif tarayıcının hedeflediği istek öğeleri:

#### URL Sorgu Dizesi ve Veri Tabanlı Düğümler ####

İstek URL sorgusundaki anahtar değer çiftleri, yani `?`.
Sorgu parametresi yoksa, rastgele bir tanesi test edilir [Veri Sürücüsü Düğümleri][Veri S_r_c_s_ D_mleri] test edilecekleri bir Ortam içerisinde tanımlanır.

#### POST Verisi ####

İstek POST verilerinde anahtar değer çiftleri.

#### URL Yolu ####

Stek URL'sindeki yol öğeleri, yani tarafından ayrılmış öğeler `/`.

#### HTTP Başlıkları ####

HTTP Başlıklarını iste.

##### Tüm İstekler #####

Tüm isteklerin HTTP Üstbilgilerini taramaya izin verir. Sorgu veya talep gövdesi aracılığıyla parametre gönderme isteklerini değil.

#### Çerez verisi ####

Çerezleri iste.

### Yerleşik Girdi Vektörü Yöneticileri ###

Etkin tarayıcının hedeflediği veri biçimleri:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>&Ccedil;ok Katmanlı Form Verisi</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>XML Etiketi/&Ouml;z niteliği</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>JSON</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Google Web Ara&ccedil; Takımı</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>OData kimlik/filtre</td>
   <td></td>
  </tr> 
 </tbody>
</table>

### Komut Dosyası Girişi Vektörlerini Etkinleştir ###

Bu seçenek seçilirse aktif tarayıcı etkin komut dosyası giriş vektörlerini kullanır.
Komut dosyası girdi vektörleri, ZAP'a yazdığınız veya içe aktardığınız ve sizin de öğeleri hedeflemenize izin veren komut dosyalarıdır. varsayılan olarak desteklenmemektedir.

Bu ekran aynı zamanda aktif tarayıcı tarafından gözardı edilen parametreleri yapılandırmanıza izin verir.

## Ayrıca Bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiOverview" rel="nofollow">UI Genel Bakış</a></td>
   <td>kullanıcı aray&uuml;z&uuml;ne genel bakış i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsOptionsOptions" rel="nofollow">Se&ccedil;enek diyalogları</a></td>
   <td>diğer Se&ccedil;enekler iletişim kutusu ekranlarının ayrıntıları i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsOptionsAscaninput" rel="nofollow">Aktif tarama girdi vekt&ouml;rleri</a></td>
   <td></td>
  </tr> 
 </tbody>
</table>


[aktif tarama]: HelpStartConceptsAscan
[Veri S_r_c_s_ D_mleri]: HelpStartConceptsDdc