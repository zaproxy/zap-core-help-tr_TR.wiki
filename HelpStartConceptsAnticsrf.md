# Anti CSRF Token'ları #

Anti CSRF belirteçleri, Siteler Arası Talep Sahteciliği (CSRF) saldırılarına karşı koruma sağlamak için kullanılan (sahte) rastgele parametrelerdir.
Bununla birlikte, özellikle bir form talep edildiğinde simgeler yeniden oluşturulursa, penetrasyon testi görevlilerini daha zora sokuyorlar.


ZAP, anti CSRF belirteçlerini tamamen nitelik adlarıyla saptar - anti CSRF belirteçleri olarak düşünülen özellik adlarının listesi [Seçenekler Anti CSRF ekranı][Se_enekler Anti CSRF ekran] kullanılarak yapılandırılmıştır.
ZAP bu tokenları algıladığında, token değerini ve hangi bağlantının tokenını oluşturduğunu kaydeder.
[aktif tarayıcı][aktif taray_c] gibi diğer tarayıcılarda, ZAP'ın gerekli olduğunda belirteçleri otomatik olarak yeniden oluşturmasına neden olan seçenekler bulunur.

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">UI Genel Bakış</a></td>
   <td>kullanıcı ara y&uuml;z&uuml;n&uuml;n bir genel g&ouml;r&uuml;n&uuml;m&uuml; i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartConceptsConcepts" rel="nofollow">&Ouml;zellikler</a></td>
   <td>ZAP tarafından sağlanır</td>
  </tr> 
 </tbody>
</table>


[Se_enekler Anti CSRF ekran]: HelpUiDialogsOptionsAnticsrf
[aktif taray_c]: HelpStartConceptsAscan