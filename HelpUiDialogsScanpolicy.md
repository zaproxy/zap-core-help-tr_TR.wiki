# Tarama Politikası İletişim Kutusu #

Bu, [etkin tarama][]gerçekleştirirken çalıştırılan kuralları etkinleştirmenizi veya devre dışı bırakmanızı sağlar.
İlk ekran, belirli bir kategorideki tüm kuralların seviyelerinin yanı sıra varsayılan seviyeleri tanımlamanıza izin verir.

Kategori ekranları, her bir kural için seviyeleri tanımlamanıza izin verir.


[Pasif tarama][] kuralları artık bu iletişim kutusu aracılığıyla yönetilmez, bunun yerine [Pasif Tarama Kuralları Seçenekleri][Pasif Tarama Kurallar_ Se_enekleri] aracılığıyla yönetilir.

### Eşik ###

Bu, ZAP'ın olası açıkları bildirme olasılığını denetler.


 *  Kapalı'yı seçerseniz, tarayıcı çalışmaz.
 *  Düşük seçeneği kullanmanız yalnış pozitif sayısını arttıracak potansiyel problemler çıkarabilir.
 *  Yüksek'i seçerseniz, daha az olası sorun çıkacaktır ve bu da bazı gerçek konuların kaçırılması anlamına gelebilir (yanlış negatifler).

### Güç ###

ZAP'ın gerçekleştireceği saldırı sayısını kontrol eder.
Düşük seçeneği daha az saldırı ve daha hızlı demektir, ama belli problemleri atlayabilir.
Yükseği seçerseniz daha çok saldırı olacaktır ve bu daha çok problem yaratabilir, ama daha uzun sürer.
Çılgın seviyesi aplikasyonun küçük kısımlarında kullanılmalıdır çünkü çok fazla saldırı kullanımına açıktır, bu çok uzun sürebilir.

## Üzerinden erişildi ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsScanpolicymgr" rel="nofollow">Tarama İlkesi Y&ouml;neticisi diyaloğu</a></td>
   <td></td>
  </tr> 
 </tbody>
</table>

## Bunada bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Aray&uuml;z&uuml;ne genel bakış</a></td>
   <td>kullanıcı ara y&uuml;z&uuml;n&uuml;n genel g&ouml;r&uuml;n&uuml;m&uuml; i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Diyaloglar</a></td>
   <td>pencere ya da a&ccedil;ılır pencerelerin detayları i&ccedil;in </td>
  </tr> 
 </tbody>
</table>


[etkin tarama]: HelpStartConceptsAscan
[Pasif tarama]: HelpStartConceptsPscan
[Pasif Tarama Kurallar_ Se_enekleri]: HelpUiDialogsOptionsPscanrules