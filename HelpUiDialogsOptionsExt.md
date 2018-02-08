# Seçenek Uzantıları ekranı #

Bu ekran ZAP için çekirdek veya [eklentiler][] tarafından eklenmiş olan, mevcut uzantıları Aktifleştirmeye/ Devre dışı bırakmaya izin verir,.

### Uzantıları Etkinleştir/Devre dışı bırak ###

Etkinleştirilmiş uzantılar ZAP tarafından yüklenecek, böylece bu uzantılar tarafından sağlanan işlevleri eklenecektir. Devre dışı bırakılmış uzantılar yüklenmeyecektir.

### Çekirdek Uzantılar ###

Çekirdek uzantıları, devre dışı bırakıldıklarında ZAP'ın en düşük işlevselliğini zayıflatacak uzantılardır. Çekirdek olarak işaretlenmiş uzantılar devre dışı bırakılamaz.

*Not: Çekirdek uzantıları yapılandırma dosyası aracılığıyla devre dışı bırakılabilir, ama önerilmez.*

### Uzantıların Bağlılıkları ###

Uzantılar çalışmak için başka uzantılara bağlı olabilir. Bu uzantılardan biri (bağlılıklar) devre dışı bırakıldığında, ZAP kendisine bağlı olan bütün uzantıları otomatik olarak devre dışı bırakacaktır. Bu nedenle, bir uzantıyı devre dışı bırakmak (bağlı olan) diğer uzantıları da devre dışı bırakılabilir. Otomatik olarak devre dışı bırakılan uzantıların, tüm bağımlılıkları etkinleştirilene kadar etkinleştirilmesine izin verilmez.

*Not: Değişikliklerin etkili olması için ZAP'i yeniden başlatmanız gerekecek.*

## Ayrıca bakın ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiOverview" rel="nofollow">Kullanıcı aray&uuml;z&uuml;ne genel bakış</a></td> 
   <td>kullanıcı aray&uuml;z&uuml;n&uuml;n genel bir g&ouml;r&uuml;n&uuml;m&uuml; i&ccedil;in</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsOptionsOptions" rel="nofollow">Se&ccedil;enekler Diyaloglar</a></td> 
   <td>diğer se&ccedil;eneklerin diyalog ekranlarının ayrıntıları i&ccedil;in</td> 
  </tr> 
 </tbody>
</table>


[eklentiler]: HelpStartConceptsAddons