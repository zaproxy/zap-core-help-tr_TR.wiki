# Oturum Özellikleri diyaloğu #

Bu aşağıdaki ekranlardan oluşmuştur ve oturum özellikleri ayarlamanıza izin verir:

### Genel ###

Bu oturum adını ve açıklamasını düzenlemenize olanak verir.

### Proxy'den Hariç Tut ###

Bu yerel proxyler tarafından reddedilecek URL'leri yönetmenize olanak sağlar.

### Tarayıcıdan çıkar ###

Bu tarayıcı tarafından reddedilecek URL'leri yönetmenize olanak sağlar.

### Ağdan çıkar ###

Bu ağlar (standart ve AJAX) tarafından reddedilecek URL'leri yönetmenize olanak sağlar.

### İçerikler ###

Yönetim için bir ekran kümesi [içerikler][i_erikler]

## URL regexleri ##

İçinde *\* dan hariç* diyalogta, hariç tutulan URL'leri tanımlamak için normal ifadeler girebilirsiniz. Bir tek bir ters eğik çizgiyle meta karakter kaçabilir, Ayrıca şunu kullanabilirsiniz **\\Q...\\E** çıkış sırası. bunların arasındaki bütün karakterler **\\Q** ve **\\E** doğru karakterler olarak çevrilir.Örneğin Q\*\\d+\*\\E doğru karakterde \*\\d+\* ile eşleşir. Bu çıkış sırası ZAP tarafından bazı içerik menüleri ile URL'leri çıkardığınızda kullanılır.
**Not:** Eğer URL'niz bir "\\E" içeriyorsa, bunu kullanırken aşağıdaki adımları yapmak zorundasınız **\\Q...\\E** çıkış sırası:

 *  Çıkış sırası aç
 *  ''karakter'' \\E den önce çıkış sırasını kapatın.
 *  Ters eğik çizgi çıkışı
 *  "\\E"den sonra başka bir çıkış sırası aç;
 *  Normal olarak yapılacağı gibi çıkış sırasını kapat.


Örnek: subdomain.example.com/path?a=**\\E**& moredata = 2 olarak görünmelidir *\\Qsubdomain.example.com/path?a=\\E***\\\\E***\\Q & moredata = 2\\E*

## Üzerinden erişildi ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTlmenuFile" rel="nofollow">&Uuml;st Seviye Dosya men&uuml;s&uuml;</a></td>
   <td>'&Ouml;zellikler...' men&uuml; &ouml;ğesi</td>
  </tr> 
 </tbody>
</table>

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">UI Genel Bakış</a></td>
   <td>kullanıcı aray&uuml;z&uuml;ne genel bir bakış i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Diyaloglar</a></td>
   <td>diyalogların ve a&ccedil;ılır pencerelerin detayları i&ccedil;in </td>
  </tr> 
 </tbody>
</table>


[i_erikler]: HelpStartConceptsContexts