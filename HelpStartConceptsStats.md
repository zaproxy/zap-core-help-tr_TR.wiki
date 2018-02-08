# İstatistikler #

ZAP, büyük uygulamalarla etkileşimde bulunulduğunda, gerçekte neler olduğunu anlamanıza yardımcı olabilecek istatistikleri korur.

İstatistikler [API][] aracılığıyla kullanılmaya uygun ve ayrıca aşağıdaki durumlarda bir Statsd sunucusuna da gönderilebilir: [Seçenek İstatistikleri ekranı][Se_enek _statistikleri ekran]nda yapılanmış.

### Site tabanlı istatistikler ###

İstatistikler, site bazında tutulmuştur:

 *  response codes, eg:
    
     *  stats.code.200
     *  stats.code.302
 *  ms cinsinden yanıt süreleri (bir logaritmik ölçek kullanarak), örneğin:
    
     *  stats.responseTime.1
     *  stats.responseTime.2
     *  stats.responseTime.4
     *  stats.responseTime.8
     *  stats.responseTime.16
 *  içerik türleri, örnek:
    
     *  stats.contentType.text/css
     *  stats.contentType.text/html;charset=utf-8
 *  [etiketler][]Örneğin:
    
     *  stats.tag.Password
     *  stats.tag.Hidden
 *  anticsrf üretilen belirteçler:
    
     *  stats.acsrf.anticsrf
 *  kimlik doğrulama bilgi:
    
     *  stats.auth.success (başarılı doğrulama sayısı)
     *  stats.auth.failure (başarısız doğrulama sayısı)
     *  stats.auth.state.loggedin (çevrimiçi olmuş görünen yanıtların sayısı)
     *  stats.auth.state.loggedout (çevrimdışı olmuş görünen yanıtların sayısı)
     *  stats.auth.state.noindicator (göstergelerin ayarlandığı oturum açıp kapatmanın olmadığı yanıtların sayısı)
     *  (oturum açmış veya göstergeleri içermeyen yanıtların sayısı)

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiOverview" rel="nofollow">UI Genel Bakış</a></td>
   <td>kullanıcı ara y&uuml;z&uuml;ne genel bakış i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpStartConceptsConcepts" rel="nofollow">&Ouml;zellikler</a></td>
   <td>ZAP tarafından sağlanmaktadır</td>
  </tr> 
 </tbody>
</table>


[API]: HelpStartConceptsApi
[Se_enek _statistikleri ekran]: HelpUiDialogsOptionsStats
[etiketler]: HelpStartConceptsTags