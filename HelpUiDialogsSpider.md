# Spider diyaloğu #

Bu iletişim kutusu şunu başlatır [spider][].


## Kapsam ##

İlk sekme, başlangıç noktasını seçmenize veya değiştirmenize izin verir.
Eğer başlangıç noktası bir veya birden fazla ise [Bağlamlar][Ba_lamlar] sonra onlardan birini seçebilirsiniz.
Eğer bu bağlam herhangi bir [Kullanıcılar][Kullan_c_lar] tanımladığınızda bunlardan birini seçebilirsiniz.
Eğer kullanıcılardan birini seçerseniz, örümcek bu kullanıcı olarak görülecek ve gerektiğinde ZAP (tekrar) bu kullanıcı olarak kimlik doğrulaması yapacaktır.

'Tekrarlamalı' seçeneğini seçerseniz, seçilenin altındaki tüm düğümler örümceği tohumlamak için kullanılacaktır.

'Yalnızca Örümcek Alt Ağacı' nı seçerseniz örümcek, başlangıç noktasının (URI) altındaki kaynaklara erişir. Belirtilen alt ağacın içinde bir kaynak bulunup bulunmadığını değerlendirirken örümcek, URI'nin yalnızca şema, ana makine, port ve yol bileşenlerini dikkate alır.

Gelişmiş seçenekleri göster'i seçerseniz, örümcek süreci üzerinde ince doku kontrolü sağlayan sekme gösterilir.

'Sıfırla' düğmesine tıklamak, tüm seçenekleri varsayılan değerlerine sıfırlar.

## Gelişmiş ##

Bu sekmedeki parametreler, aynı sekme üzerindeki aynı parametrelere karşılık gelir [Örümcek Ekran Seçenekleri][r_mcek Ekran Se_enekleri].

## Üzerinden erişildi ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsSpider" rel="nofollow">Spider sekmesi</a></td>
   <td>'Yeni Tarama' butonu</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsSites" rel="nofollow">Siteler sekmesi</a></td>
   <td>'Atak / Ağ ...' sağ tık men&uuml; &ouml;ğesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsHistory" rel="nofollow">Ge&ccedil;miş sekmesi</a></td>
   <td>'Atak / Ağ ...' sağ tık men&uuml; &ouml;ğesi</td>
  </tr> 
 </tbody>
</table>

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
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Diyaloglar</a></td>
   <td>diyalogların veya a&ccedil;ılır pencerelerin detayları i&ccedil;in </td>
  </tr> 
 </tbody>
</table>


[spider]: HelpStartConceptsSpider
[Ba_lamlar]: HelpStartConceptsContexts
[Kullan_c_lar]: HelpStartConceptsUsers
[r_mcek Ekran Se_enekleri]: HelpUiDialogsOptionsSpider