# Tarama İlerlemesi Diyaloğu #

Bu size şunun durumunu gösterir: [aktif tarama][].


### İlerleme sekmesi ###

Bu, taranan her bir ana makine için hangi tarama kurallarının çalıştığını ve ayrıca bunların hangi süre ile çalıştıklarını ve kural başına yapılan talep sayısını gösterir.
Ayrıca 'Geçerli çalışma aktif taramayı atla' butonuna tıklayarak çalışan kuralı atlamanıza izin verir ![137.png][] Durum sütununda.

### Yanıt Grafiği sekmesi ###

Bu bir siteyi aktif tarama yaparken ZAP tarafından alınan saniye başına yanıt sayısını gösterir.
Yanıtlar 'HTTP yanıt durumu kod grubu' başına çizelgede toplanır:

 *  1xx Bilgilendirici
 *  2xx Başarı
 *  3xx Tekrar Yönlendirme
 *  4xx İstemci Hatası
 *  5xx Sunucu Hatası

Fareniz kullanarak grafik üzerinde bir alanı seçerek büyütebilirsiniz.
Ayrıca daha fazla seçenek için grafiğe sağ tıklayabilirsin.
Diker barlar her tarama kuralı başlattığında belirtir (kesin olması çok zordur).
Grafik sadece açıkken güncellenecek, grafiği kapatırsanız ve tekrar açarsanız o zaman önceki veriler kaybolacak.
Varsayılan olarak grafiğin kaplayacağı maksimum zaman 10 dakikadır, bu şunun üzerinden değiştirebilirsiniz [Seçenekler Aktif Tarama ekranı][Se_enekler Aktif Tarama ekran].

## Üzerinden erişildi ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsAscan" rel="nofollow">Aktif Tarama sekmesi</a></td>
   <td></td>
  </tr> 
 </tbody>
</table>

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">UI'ye genel bir bakış</a></td>
   <td>kullanıcı aray&uuml;z&uuml;n&uuml;n genel bir g&ouml;r&uuml;n&uuml;m&uuml; i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Diyaloglar</a></td>
   <td>diyaloglar veya a&ccedil;ılır pencerelerin detayları i&ccedil;in </td>
  </tr> 
 </tbody>
</table>

## Harici Bağlantılar ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="https://en.wikipedia.org/wiki/List_of_HTTP_status_codes" rel="nofollow">https://en.wikipedia.org/wiki/List_of_HTTP_status_codes</a></td>
   <td></td>
  </tr> 
 </tbody>
</table>


[aktif tarama]: HelpStartConceptsAscan
[137.png]: https://github.com/zaproxy/zap-core-help/wiki/images/10/137.png
[Se_enekler Aktif Tarama ekran]: HelpUiDialogsOptionsAscan