# Diyalog filtresi #

**NOT: Filtreler fiilen Replacer eklentisi ve daha güçlü ve esnek olan komut dosyaları ile değiştirilmiştir.
Filtreler ZAP'ın gelecekteki bir sürümünde kaldırılacaktır.**

Bu, isteklere ve yanıtlara uygulanan [filtreler][]i ayarlamanızı sağlar.

Aşağıdaki filtreler varsayılan olarak desteklenir.

## Kullanıcı aracısını diğer tarayıcılara değiştirir ##

## HTTP yanıtlarında güvensiz veya potansiyel olarak kötü amaçlı içeriği algıla ##

## Düzenlemek için, HTTP yanıtındaki 'Set-cookie'girişimini algıla ve uyar ##

## Tarayıcı önbelleğini önle(ifModifiedSince çıkar) ##

## Tarayıcı tarafından gönderilen kayıt çerezleri ##

## Günlük özgün, sorgulamaları dosyaya AL ##

## Günlük özgün, sorgulamaları dosyaya AL ##

## Günlük talebi ve cevabı dosya içine ##

## Tanımlanmış deseni kullanarak HTTP istek gövdesini değiştirin ##

## Tanımlanmış deseni kullanarak HTTP istek üstbilgisini değiştirin ##

## Tanımlanmış deseni kullanarak HTTP yanıt gövdesini değiştirin ##

## Tanımlanmış deseni kullanarak HTTP yanıt başlığını değiştirin ##

## ZAP oturum istek kimliği gönderme ##

Bu filtre sunucuya gönderilen her istek için özel bir başlık etiketi ekleyecektir. Böylece kendi web uygulamanızı araştırırken ZAP'ın isteklerini takip edebilirsiniz. Ayrıştırmak icin belirgin bir id'ye sahip olmak kullanışlıdır örneğin HTTP sunucuları log dosyalari.

İstek başlığı şu şekilde değiştirilir(örneğin):

``````````
X-ZAP-RequestID: <sessionName>–<number>
``````````

 *  `oturumAdı`, oturumun URL kodlu adıdır
 *  `number` 1'den başlar; her istekte artar; sadece her oturum başına geçerli

## Üzerinden erişildi ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTlmenuTools" rel="nofollow">&Uuml;st seviye Ara&ccedil;lar men&uuml;s&uuml;</a></td>
   <td>'Filtre...' men&uuml; &ouml;ğesi</td>
  </tr> 
 </tbody>
</table>

## Ayrıca bakın ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Kullanıcı Aray&uuml;z&uuml;ne Genel Bakış</a></td>
   <td>kullanıcı aray&uuml;z&uuml;ne genel bakış i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Diyaloglar</a></td>
   <td>diyalogların ve a&ccedil;ılır pencerelerin ayrıntıları i&ccedil;in </td>
  </tr> 
 </tbody>
</table>


[filtreler]: HelpStartConceptsFilters