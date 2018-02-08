# HTTP Oturumları sekmesi #

Bu sekme size,[HTTP Sessions eklentisi][]tarafından tespit edilen, her Site için tanımlanmış HTTP oturumlarını gösterir.

Geçerli Site bilgilerinin değindiği araç çubuğundan veya [Siteler sekmesi][] yolu ile seçilebilir.

Bu araç çubuğu size ("Yeni Oturum") butonunu sağlar ki bu dışarı giden tüm istek iletilerini oturum belirteci olmadan gitmeye zorlar bu yüzden sunucu bunu yeni bir oturum olarak algılar böylece sizin yeni bir oturum açmanıza izin verir. Bu eskisini yok etmeden yeni bir oturum yaratılmasına izin verir.

Oturumlar masasındaki girilerin her biri (her oturum) başlangıçta üretilen bir isme sahiptir fakat bu, 'İsim' birimi seçilerek değiştirilebilir ve düzenlenebilir.

Oturumlar masasındaki girilerin her biri sağ tıklanabilir, böylece şu seçeneklerle birlikte açılır menü aktifleşir:

 *  Oturumu Kaldır - oturumu siler
 *  Etkin olarak ayarla (sadece etkin olmayan oturumlar üzerinde kullanılabilir) - bu oturumu aktif olarak işaretler. Eğer herhangi bir oturum önceden aktif olarak ayarlanmışsa bu aktif olarak ayalanmayacak ve eğer bu herhangi bir belirteç değeri belirlemezse silinir.
 *  Aktif olarak ayarlamama (ancak aktif bir oturum üzerinde mümkün) - bu oturumu bundan sonra aktif olmayan olarak işaretler. Eğer oturum herhangi bir belirteç değeri belirlemezse silinir.

*Etkin oturumla ilgili olarak, [HTTP Oturum Genişletmesi][HTTP Sessions eklentisi], genel kavramlar yardım sayfasında daha fazla ayrıntı okunabilir* 

Görebileceğiniz her talep için:

 *  Aktif - Bu aktif bir oturum olsun ya da olmasın
 *  İsim - Oturum ismi
 *  Session Tokens 'Values - her bir oturum belirteci ile ilişkili değerlerin listesi. Girişler ';' sembolüyle ayrılır.
 *  Eşleşmiş Mesajlar - bu oturumdaki uzantıya göre eşleşen HTTP mesajlarının sayısı

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiOverview" rel="nofollow">Kullanıcı Aray&uuml;z&uuml;ne Genel Bakış</a></td> 
   <td>kullanıcı aray&uuml;z&uuml;ne genel bakış i&ccedil;in</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsHttpsessions" rel="nofollow">HTTP Oturumları Uzantısı</a></td> 
   <td>uzantılara genel bir bakış i&ccedil;in</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsOptionsHttpsessions" rel="nofollow">HTTP Oturumları Se&ccedil;enekler ekranı</a></td> 
   <td>uzantıların Se&ccedil;eneklerine genel bir bakış i&ccedil;in</td> 
  </tr> 
 </tbody>
</table>


[HTTP Sessions eklentisi]: HelpStartConceptsHttpsessions
[Siteler sekmesi]: HelpUiTabsSites