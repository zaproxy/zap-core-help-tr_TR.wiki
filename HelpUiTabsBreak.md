# Break sekmesi #

Break sekmesi, bir istek cevabı ZAP break point tarafından yakalandığı zaman [onun değiştirilmesini sağlar][onun de_i_tirilmesini sa_lar].
Bu normalde tarayıcınız aracılığıyla değiştiremeyeceğiniz elementleri değiştirmenize izin verir, şunlar buna dahildir:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Başlık</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Gizli Alanlar</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Engelli alanlar</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>İllegal karakterleri filtrelemek i&ccedil;in javascript kullanan alanlar</td>
  </tr> 
 </tbody>
</table>

Bu özellik, uygulamanızı pen testing yapmak için anahtar bir özelliktir.

2 panel sadece ZAP bir talep ya da yanıt yakaladığı zaman bir şeyler içerir.
Bu 2 paneldeki herhangi bir şeyi değiştirebilir ve sonrasında talebi ya da yanıtı [En Üst Seviye Araç Çubuğunu][En _st Seviye Ara_ _ubu_unu] kullanarak yönlendirebilirsiniz.

Pull down'lar istek veya header, body cevabı için farklı [Views][] seçmenize izin verir.

Kesme sekmesi kullanılmadığı halde simgesi gri bir çizgidir:   ![101grey.png][] .
Bir [kırılma noktası][onun de_i_tirilmesini sa_lar] olduğunda sekme simgesi değişir kırmızı bir işaretçiye:  ![101.png][] .


## Sağ tık menüsü ##

Bir node'a sağ tıklamak size şunları yapmanıza izin veren bir menü getirecek:

### Bul... ###

Bu size, şunu getirecek [Diyalog bul][].

### Encode/Decode/Hash... ###

Bu, Encode/Decode/Hash dialog'u [Getirecektir][].
Eğer herhangi bir metni vurguladıysanız, bu otomatik olarak iletişim kutusuna eklenecektir.

### Kopyala ###

Bu, seçilen stringleri, clipboard'a kopyalamanızı sağlar.

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">UI Genel Bakış</a></td>
   <td>kullanıcı aray&uuml;z&uuml;n&uuml;n genel bir g&ouml;r&uuml;n&uuml;m&uuml; i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTabsBreakpoints" rel="nofollow">Break Points sekmesi</a></td>
   <td>break pointlerin nasıl silineceği ve değiştileceği ile ilgili detaylı bilgi i&ccedil;erir</td>
  </tr> 
 </tbody>
</table>


[onun de_i_tirilmesini sa_lar]: HelpStartConceptsBreakpoints
[En _st Seviye Ara_ _ubu_unu]: HelpUiTltoolbar
[Views]: HelpUiViews
[101grey.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/101grey.png
[101.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/101.png
[Diyalog bul]: HelpUiDialogsFind
[Getirecektir]: HelpUiDialogsEnc_dec