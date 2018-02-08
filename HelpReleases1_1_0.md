# Sürüm 1.1.0 #

Bu sürümde aşağıdaki değişiklikler yapılmıştır:

## Önemli değişiklikler: ##

### OWASP yeniden markalandırma ###

ZAP, bir OWASP projesi olarak kabul edildi.
Şu anki ana sayfası: https://www.owasp.org/index.php/OWASP\_Zed\_Attack\_Proxy\_Project

### Kaba Kuvvet ###

Dosyaların ve dizinlerin OWASP DirBuster projesinin koduna bağlı olarak güç uygulama yeteneği.
Yeni Kaba Kuvvet sekmesi bulunan dosyaları ve dizinleri gösterir.

### Port Tarama ###

Bağlantı noktası tarama yetenekleri.
Yeni Port Tarama sekmesi bulunan portları gösterir.

### Aktif Tarama sekmesi ###

Yeni [Aktif Tarama sekmesi][] etkin bir site taramasının sonuçları olarak istek ve yanıtları gösterir.

### Örümcek sekmesi ###

The [Örümcek sekmesi][r_mcek sekmesi] şimdi bir siteyi tararken ZAP kullanmaya devam etmenize olanak verir.
Ayrıca örümceği durdurabilir ve devam ettirebilirsiniz.

### Akıllı kart desteği ###

Andiparos projesinde c/o'ya akıllı kart desteği eklenmiştir.
Aşağıdaki akıllı kart aygıtları Windows'ta test edilmiştir:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Koruma</td>
   <td>Aladdin eToken</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td></td>
   <td>Aladdin eToken Pro</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Omnikey</td>
   <td>Omnikey 3121</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td></td>
   <td>CardMan 6121</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Gemalto</td>
   <td>Reflex 20 V2</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td></td>
   <td>Swiss Stick</td>
  </tr> 
 </tbody>
</table>

Aşağıdaki akıllı kart aygıtlarının çalıştığı bildirildi:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Omnikey</td>
   <td>CardMan 4040</td>
  </tr> 
 </tbody>
</table>

### Saldırı menüsü ###

Yeni [Siteler sekmesi][] 'Saldırı' menüsüne sağ tıklamak çeşitli taramaları başlatmanızı imkan verir.

### Daha fazla uluslararasılaştırma ###

Ana sekmelerin ve menü öğelerinin tümü artık daha fazla uluslararasılaştırıldı.

### Yerelleştirme ###

Aşağıdaki dilleri için dil desteği bu sürüme dahil edilmiştir:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>İngilizce</td>
   <td>Varsayılan dil</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Brezilya Portekizcesi</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Almanca</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Leh&ccedil;e</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>İspanyolca</td>
   <td></td>
  </tr> 
 </tbody>
</table>

### Dil seçimi ###

Başlangıçta, kullanılacak dili seçmeniz istenir.
Zap dizininde Messages\_<locale>.properties formların adları olarak dosyaların yapısı olarak yeni diller otomatik olarak tespit edilir.

## Küçük değişiklikler: ##

### 'varsayılan dosya' eklentileri devredışı ###

Eklentiler varsayılan dosyaları algılayarak yeni güç uygulama atağı tarayıcısı tarafından gereksiz hale getirildi.
Bunlar bu nedenle devredışı bırakıldı.

### Tarayıcı özetleri ###

Mevcut taramaların, sayılan sayı ve türleri şimdi görüntülenmektedir. [altbilgi][].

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
   <td>s&uuml;r&uuml;mleri tam seti</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Katkıda bulunanlar</a></td>
   <td>bu s&uuml;r&uuml;m&uuml; m&uuml;mk&uuml;n kılan kişiler ve gruplar</td>
  </tr> 
 </tbody>
</table>


[Aktif Tarama sekmesi]: HelpUiTabsAscan
[r_mcek sekmesi]: HelpUiTabsSpider
[Siteler sekmesi]: HelpUiTabsSites
[altbilgi]: HelpUiFooter