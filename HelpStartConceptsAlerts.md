# Uyarılar #

Uyarı, olası bir güvenlik açığı olup, belirli bir istekle ilişkilidir.
Bir isteğin birden fazla uyarısı olabilir.


Uyarılar UI'de riski belirten bir bayrakla gösterilir:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><img src="https://github.com/zaproxy/zap-core-help/wiki/images/16/071.png" align="bottom" width="16" height="16" />&nbsp; Y&uuml;ksek</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><img src="https://github.com/zaproxy/zap-core-help/wiki/images/16/076.png" align="bottom" width="16" height="16" />&nbsp; Orta</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><img src="https://github.com/zaproxy/zap-core-help/wiki/images/16/074.png" align="bottom" width="16" height="16" />&nbsp; D&uuml;ş&uuml;k</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><img src="https://github.com/zaproxy/zap-core-help/wiki/images/16/073.png" align="bottom" width="16" height="16" />&nbsp; Bilgilendirici</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><img src="https://github.com/zaproxy/zap-core-help/wiki/images/16/072.png" align="bottom" width="16" height="16" />&nbsp; Yalnış pozitif</td>
   <td></td>
  </tr> 
 </tbody>
</table>

Uyarılar, bunlarla sınırlı olmamakla beraber, çeşitli ZAP bileşenleri tarafından eklentiler (uzantılar) veya [Add Alert dialog][] (uyarı ayrıntılarını / bilgileri güncellemenize yada değiştirmenize izin veren) aracılığıyla geliştirilebilir: [active scanning][], [passive scanning][],.

Uyarılar [Geçmiş sekmesinde][Ge_mi_ sekmesinde] en yüksek tehlike uyarısını gösteren bir bayrak ile işaretlenir.
[Uyarılar sekmesindeki][Uyar_lar sekmesindeki] tüm uyarılar, ve tehlikeye göre toplam uyarı sayısı [alt bilgide][] gösterilir.

## Uyarı geçersiz kılmaları ##

ZAP tarafından ortaya atılan uyarılarda, ortaya çıkan uyarılar hakkında genel ve özel bilgiler bulunur. Spesifik bilgiler, URL ve etkilenen parametre gibi doğrudan potansiyel sorunlarla ilgilidir. Genel bilgi, bir açıklama ve ilgili çevrimiçi kaynaklara bağlantılar gibi şeyleri içerir.

Bir 'uyarı geçersiz kılma' yapılandırma dosyası kullanarak jenerik bilgileri değiştirebilir veya ekleyebilirsiniz. Bu, zorunlu politikalar, dahili bağlantılar veya kullandığınız belirli teknolojilere ilişkin tavsiyeler gibi şirketinize özgü bilgileri eklemenize izin verir.

Bir uyarıyı geçersiz kılma yapılandırma dosyası, sadece değiştirmek istediğiniz bilgileri içeren bir UTF-8 özellik dosyasıdır. '\#' ile başlayan satırlar yorum olarak kabul edilir ve göz ardı edilirler.

Format şöyledir:

``````````
<alertid>.<property> = [ + | - ] <your information>
``````````

Aşağıdaki özellikler desteklenir:

 *  isim
 *  açıklama
 *  çözüm
 *  diğer bilgi
 *  referans

Örneğin

``````````
# 40012 = Yansıtılan XSS 
40012.çözümü için = http://internet.example.com/xss.html adresindeki firmamıza ait özel yönergeleri takip edin
``````````

Değer '+' ile başlarsa o zaman mevcut bilgiye eklenir.
Eğer bir '-' ile başlarsa o zaman mevcut bilginin başına eklenir.
Eğer bir '+' veya '-' ile başlamıyorsa o zaman var olan bilgiyi yenisiyle değiştirir.

Uyarıyı geçersiz olarak ayarlama dosya yolu ile yapılabilir [API][], [Seçenek Uyarı ekranı][Se_enek Uyar_ ekran] veya [komut satırı][komut sat_r] seçenek:

``````````
-config alert.overridesFilename=<filename> kullanın
``````````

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


[Add Alert dialog]: HelpUiDialogsAddalert
[active scanning]: HelpStartConceptsAscan
[passive scanning]: HelpStartConceptsPscan
[Ge_mi_ sekmesinde]: HelpUiTabsHistory
[Uyar_lar sekmesindeki]: HelpUiTabsAlerts
[alt bilgide]: HelpUiFooter
[API]: HelpStartConceptsApi
[Se_enek Uyar_ ekran]: HelpUiDialogsOptionsAlert
[komut sat_r]: HelpCmdline