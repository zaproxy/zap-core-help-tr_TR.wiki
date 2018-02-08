# Dosya menüsü #

Bu menü geçerli oturumu ele alır. Varsayılan olarak aşağıdaki öğeler sunulacaktır:


### Yeni oturum ###

Yeni bir oturum yaratır.
Eğer geçerli oturumu kaydetmediyseniz bir uyarı gösterilir.
Geçerli oturumu kaydetmeden yeni bir oturum başlatmak, bu oturumdaki tüm verileri kaybedecektir.

### Oturum Aç... ###

Önceden kaydedilen bir oturumu açar.
Geçerli oturumu kaydetmeden yeni bir oturum başlatmak, bu oturumdaki tüm verileri kaybedecektir.

### Oturumu Sürdür... ###

Şu anki oturumu sürdürür.
Oturum her zaman bir veritabanında diskte saklanırken, ZAP devam ettirilmediği sürece ZAP durdurulduğunda kaybolur.
Bütün değişiklikler kayıt edildikten sonra - sadece bir kez devam ettirmeniz gerek.

### Oturum Anlık Görünümü olarak... ###

Bu, zaten devam eden bir oturumun anlık görüntüsünü kaydeder.
Bir tarih-saat dizgesi eklenmiş devam eden oturum ile aynı dosya adını önerecek ve kullanıcının seçtiği adları ayarlamasına izin verecektir.


### Oturum Özellikleri... ###

Bu görüntüler [Oturum Özellikleri][Oturum _zellikleri] diyalog.
Bu oturum adını ve açıklamasını düzenlemenizi sağlar.

### İçeriği içe aktar... ###

İçe aktarmaya izin verir [Bağlam][Ba_lam].

### Bağlamı dışa aktar... ###

Bir Bağlamı dışa aktarmaya izin verir.

### Eklenti dosyası yükle... ###

Bir yerel yükle [eklenti][] dosya.
Eklentiler genelde ... aracılığıyla yüklenir [Eklentileri Yönet][Eklentileri Y_net] diyaloğu, ancak bu seçenek eğer eklentiyi manuel olarak indirdiyseniz ya da kendi geliştirdiğiniz bir taneyi test ediyorsanız kullanışlı olabilir.
Eklentiler kullanıcı tarafından kaldırılana kadar yüklü kalır.

### Çıkış Yap ve Oturumu Sil... ###

Bu, önceden devam ettirmiş olsanız bile oturumu siler ve ZAP'tan çıkış yapar.
ZAP'ı tekrardan başlattığınızda aldığınız tüm snapshot'ların hala kullanılabilir olmasına rağmen, o oturuma tekrar ulaşmanız mümkün olmayacaktır.
Gerçekten bu seçeneği seçmek istediğinizden emin olmak için bir uyarı diyaloğu gösterilecektir.

### Çıkış Yap ###

ZAP'tan çıkacaktır.
Eğer geçerli oturumu kaydetmediyseniz, kaydetmeniz için bir seçenek sunulacaktır.

[eklentilerin][eklenti] ek menü ögeleri ekleyebildiğini unutmayın.

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTlmenuTlmenu" rel="nofollow">En &uuml;st seviye men&uuml;</a></td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">UI Genel Bakış</a></td>
   <td>kullanıcı aray&uuml;z&uuml;ne genel bir bakış i&ccedil;in</td>
  </tr> 
 </tbody>
</table>


[Oturum _zellikleri]: HelpUiDialogsSessionSessprop
[Ba_lam]: HelpStartConceptsContexts
[eklenti]: HelpStartConceptsAddons
[Eklentileri Y_net]: HelpUiDialogsManageaddons