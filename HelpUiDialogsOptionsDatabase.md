# Veritabanı Seçenekleri ekranı #

Bu ekran veritabanı seçeneklerini yapılandırmanızı sağlar:

### Kompakt (Çıkarken) ###

ZAP kapatıldığında veri tabanının sıkıştırılmasına izin verir, veri tabanını sıkıştırma minimum boş bellek kullanımını sağlar fakat ZAP'tan çıkış süresini uzatır.

### Kurtarma Günlüğü ###

Veritabanının kurtarma günlüğünün etkinleştirilip etkinleştirilmediğini denetler.
Etkinsizleştirildiğinde veri tabanı performansını arttırır fakat ZAP'tan ani çıkışlarda veri kaybına yol açabilir.
Not: şu anki oturum etkilenmeyecek, değişiklikler yeni ve açılmış oturumlar üzerinde etki gösterecek.

### Maksimum İstek Gövde Boyutu ###

ZAP'ın izin vereceği byte cinsinden en geniş istek bütünü boyutu.

### Maksimum Yanıt Gövde Boyutu ###

ZAP'ın izin vereceği en büyük yanıt gövde boyutu.

### Yeni oturumda kalıcılık seçeneklerini sor ###

Eğer işaretlenmiş ise o zaman [Oturuma Devam Etme penceresi][] yeni bir oturum oluşturulduğunda gösterilir.

### Varsayılan seçenek ###

Yeni oturumlar için varsayılan seçenek - Yukarıdaki komut istemi etkinse o zaman varsayılan seçenek seçilecek.
Komut istemi etkin değilse, o zaman yapılacak eylem budur.

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Kullanıcı Aray&uuml;z&uuml;ne Genel Bakış</a></td>
   <td>bir kullanıcı aray&uuml;z&uuml;ne genel bakış i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsOptionsOptions" rel="nofollow">Se&ccedil;enekler penceresi</a></td>
   <td>diğer se&ccedil;enekler diyalog ekranlarının ayrıntıları i&ccedil;in</td>
  </tr> 
 </tbody>
</table>


[Oturuma Devam Etme penceresi]: HelpUiDialogsPersistsession