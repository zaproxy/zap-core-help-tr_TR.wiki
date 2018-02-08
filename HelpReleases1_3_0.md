# Sürüm 1.3.0 #

Bu sürümde aşağıdaki değişiklikler yapılmıştır:

## Önemli değişiklikler: ##

### Bulandırmak ###

Güvenlik açıklarını bulmak için dizeler cevap olarak şimdi sıkıştırılabilir.
Anti CSRF belirteçleri, fuzzing sırasında algılanabilir ve otomatik olarak yeniden oluşturulabilir.
Bu işlevsellik OWASP JBroFuzz projesinin koduna dayanır.

### Dinamik SSL sertifikaları ###

SSL bağlantıları için destek geliştirildi ve basitleştirildi.
Kullanıcılar artık kendi kök sertifikasını oluşturabilir ve bunu HTTP istemcilerine dağıtabilir.
Bak [Seçenekler: Dinamik SSL Sertifikaları][Se_enekler_ Dinamik SSL Sertifikalar] daha fazla ayrıntı için.

### Daemon modu ve API ###

ZAP'yi "-daemon" komut satırı seçeneğiyle başlatmak, arka planda 'headless' modunda çalışmasına neden olur, yani herhangi bir kullanıcı arayüzü görüntülenmez.
Başlangıç API'si, XML, JSON ve HTML üzerinde uygulanmıştır.
ZAP bir daemon olarak çalışıyorsa, API otomatik olarak etkinleştirilir, aksi takdirde API, hiçbir Seçenek Ekranı görüntülenmediğini belirten Seçenekler API'sı ekranı aracılığıyla etkinleştirilmelidir.
API, ZAP üzerinden proxy yaparken tarayıcınızda http: // zap / 'ı açarak gezinebilirsiniz.

### Beanshell entegrasyonu ###

The [BeanShell][] beanShell komut dosyalarını yürütmek için kullanılabilen interaktif bir Java kabuğu.
Bu komut dosyaları Java dilinden birçok öğe kullanan basitleştirilmiş bir Java formudur, ama daha basit bir komut dosyası biçimindedir.
Tüm Java kodlarında geçerli BeanShell kodudur.
OWASP ZAP BeanShell uyumu, ZAP fonksiyonlarını ve veri setini kullanarak komut yazabilmenizi sağlar.
Web uygulamaları analizi için çok güçlü bir özellik olabilir.


### Tamamen uluslararası hale gelme ###

Tüm görüntü dizisi şimdi tamamen uluslararası halde.

### Yerelleştirme ###

Aşağıdaki diller paket desteği dışında:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>İngilizce</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Brezilya Portekizcesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>&Ccedil;ince</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Fransızca</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Almanca</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Yunanca</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Endonezya dili</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Japonca</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Polonya dili</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>İspanyolca</td>
  </tr> 
 </tbody>
</table>

## Küçük değişiklikler: ##

### Altı köşeli görüntü ###

The [Talep][], [Yanıt][Yan_t] sekmeler şimdi istek ve cevap gövdelerini hex formatında görüntülemeye olanak sağlayan bir 'Hex View' seçeneği sağlarlar.

### Arama sonuçları ###

The [Arama sekmesi ][Arama sekmesi] şimdi tüm isteklerde veya cevaplarda sadece ilk örneği değil, bulunan dizenin tüm örneklerini görüntüler.

### URL'ler Dahil değil ###

URL'ler aktif tarayıcı, örümcek ve proxy'den açıkça hariç tutulabilir.

### Kopya desteği ###

Panellerin çoğu artık Port Scan ve Brute Force panelleri de dahil olmak üzere bir 'sağ tıklama' 'Kopyala' menü seçeneğini sunuyor.

### Geri alma/Tekrarlama destek ###

Tüm giriş alanları işletim sistemindeki varsayılan Geri alma/Tekrarlama hızlandırıcılarını kullanarak Geri alma/Tekrarklama eylemlerini desteklemektedir:

 *  Windows/Linux: Ctrl+Z / Ctrl+Y
 *  Mac OS X: Cmd+Z / Cmd+Shift+Z

### Veri kanalı tarayıcı proxy desteği ve zaman aşımı seçeneği ###

Artık Veri kanalı Tarayıcı giden proxy'yi (yapılandırılmışsa) kullanabilir ve milisaniye cinsinden zaman aşımı da ayarlanabilir.

### İstek ve cevap durdurma düğmeleri ###

Artık tüm taleplerde ve tüm cevaplarda bağımsız olarak izin verilmesi için 2 'Set Break' tuşu var.

### Siteler ve bilgileri genişletmek için sekme butonları ###

Artık Siteler ve Bilgi sekmelerinin genişletilmesi arasında geçiş yapmanıza izin veren 2 düğme var.

### Kesme noktası simgesi, kesme noktası isabeti olduğunda renk değiştirir ###

Break sekmesi kullanılmıyorken, simgesi gri bir çizgi şeklindedir:   ![101grey.png][] .
Ne zaman bir [kırılma noktası][k_r_lma noktas] vurulduğunda sekme simgesi kırmızı çarpıya dönüşür: & nbsp; ![101.png][] .


### Ayarlanabilen zaman aşımı ###

The [Seçenek: Bağlantı][Se_enek_ Ba_lant] yavaş uygulamaların testini kolaylayştırmak için ekranda saniye cinsinden zaman aşımını ayarlamanıza olanak verir.

### Kütüphane güncellemeleri ###

ZAP tarafından kullanılan kitaplıkların çoğu son sürümlerine güncellendi.

### Yeni bir simge :) ###

Simon Egli ve tüm kullanıcılara havalı ikon önerileri için teşekkürler.

## Bilinen hatalar: ##

### Mac OS X: Dinamik SSL ve Google Chrome ###

Google Chrome kullanırken şuan Dinamik SSL çalışmıyor. Sebebi Google Chrome ve Mac OSX anahtar zincirinde çözümlenmemiş bir hata olmasıdır. OWASP ZAP'ın Kök CA'sını anahtarlığa içe aktarırken ve bir SSL web sitesi talep ederken, "Geçersiz sertifika" hata iletisi gösterilir.

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Tanıtım</a></td>
   <td>ZAP'e giriş</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">S&uuml;r&uuml;mler</a></td>
   <td>s&uuml;r&uuml;mlerin tam seti</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Jenerik</a></td>
   <td>bu serbest bırakmayı meydana getiren insanlar ve gruplar</td>
  </tr> 
 </tbody>
</table>


[Se_enekler_ Dinamik SSL Sertifikalar]: HelpUiDialogsOptionsDynsslcert
[BeanShell]: http://www.beanshell.org/
[Talep]: HelpUiTabsRequest
[Yan_t]: HelpUiTabsResponse
[Arama sekmesi]: HelpUiTabsSearch
[101grey.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/101grey.png
[k_r_lma noktas]: HelpStartConceptsBreakpoints
[101.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/101.png
[Se_enek_ Ba_lant]: HelpUiDialogsOptionsConnection