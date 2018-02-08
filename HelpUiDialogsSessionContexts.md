# Oturum İçerik Ekranları #

Bu ekranlar [içerikler][i_erikler] i yönetmenizi sağlar.

Tanımladığınız her bağlam için bir ekran dizisi vardır.

### Üst Ekran ###

Bu, bağlam adını ve açıklamasını düzenlemenizi sağlar.

### İçeriğe dahil et ###

Bu, bağlama dahil edilecek URL'leri yönetmenize olanak verir.
Düzenli ifadelerden herhangi biriyle eşleşmeyen URL'ler bağlama dahil edilmez.

### İçerikten hariç tut ###

Bu, bağlamdan hariç tutulacak URL'leri yönetmenize olanak verir.
İçermesini istemediğiniz fakat bir ya da birden fazla 'içeren' regexlerle eşleşenler için sadece URL ler için regexleri özelleştirmeniz gerekir.

### Yapı ###

Bakınız [Oturum Bağlamı Ekranı][Oturum Ba_lam_ Ekran].

### Teknoloji ###

Bu, eğer belliyse, içerikte kullanılan teknolojileri belirtmenize olanak sağlar.
Varsayılan olarak tüm teknolojiler dahil edilmiştir.
Kulanılmadığını bildiğiniz teknolojileri hariç tutarsanız, hızlanabilir [aktif tarama][] özel kurallarda dışlanan teknolojiler atlanabilir.

### Doğrulama ###

Bakınız [Oturum İçerik Doğrulama ekranı][Oturum _erik Do_rulama ekran].

### Oturum Yönetimi ###

Bu size İçerik için Oturum Yönetimi yapılan yerdeki yöntemi yönetmenize olanak sağlar. Oturum Yönetme Metot tipini seçtikten sonra Oturum Yönetim Metotuna göre ayarların yeniden düüzenlenmesi gerekebilir.

#### Çerez Temelli Oturum Yönetimi ####

Bu oturum yönetimi metodu için düzenleme gerekmemektedir. [Daha çok][Daha _ok] Oku...

#### HTTP Doğrulama Oturum Yönetimi ####

Bu oturum yönetimi metodu için düzenleme gerekmemektedir. [Daha çok][Daha _ok 1] Oku...

### Kullanıcılar ###

Bu size uygulama dahilinde daha farklı aksiyonlar için de kullanılabilecek bir Kullanıcı kümesi düzenlemeye izin verir.

Kullanıcıların kimlik bilgileri bölümü İçerik için düzenlenen Doğrulama Metotuna bağlıdır.

## URL regexleri ##

İçinde *Dahil \**, *\* dan hariç* paneller ve *Giriş/Çıkış göstergeleri* 'nun *Doğrulama* panelde, hariç tutulan URL'leri tanımlamak için normal ifadeler girebilirsiniz. Bir tek bir ters eğik çizgiyle meta karakter kaçabilir, Ayrıca............... kullanabilirsiniz **\\Q...\\E** çıkış sırası..... arasındaki bütün karakterler **\\Q** ve **\\E** doğru karakterler olarak çevrilir.Örneğin Q\*\\d+\*\\E doğru karakterde \*\\d+\* ile eşleşir. Bu çıkış sırası ZAP tarafından bazı içerik menüleri ile URL'leri çıkardığınızda kullanılır.
**Not:** Eğer URL'niz bir "\\E" içeriyorsa, onu kullanırken aşağıdaki adımları yapmak zorundasınız **\\Q...\\E** çıkış sırası:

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
   <td> <a href="HelpUiOverview" rel="nofollow">UI'ya Genel Bakış</a></td>
   <td>kullanıcı aray&uuml;z&uuml;ne genel bakış i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Diyaloglar</a></td>
   <td>diyalogların ve a&ccedil;ılır pencerelerin ayrıntıları i&ccedil;in </td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartConceptsAuthentication" rel="nofollow">Doğrulama</a></td>
   <td>doğrulamaya genel bakış i&ccedil;in </td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartConceptsSessionManagement" rel="nofollow">Oturum Y&ouml;netimi</a></td>
   <td>Oturum Y&ouml;netimine bir bakış i&ccedil;in </td>
  </tr> 
 </tbody>
</table>


[i_erikler]: HelpStartConceptsContexts
[Oturum Ba_lam_ Ekran]: HelpUiDialogsSessionContext-struct
[aktif tarama]: HelpStartConceptsAscan
[Oturum _erik Do_rulama ekran]: HelpUiDialogsSessionContext-auth
[Daha _ok]: HelpStartConceptsSessionManagement#cbsm
[Daha _ok 1]: HelpStartConceptsSessionManagement#hasm