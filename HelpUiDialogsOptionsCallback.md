# Geri Arama Adresi ekran seçenekleri #

Geri Arama Adres ekranı, bir saldırganın uzak URL'leri çağırmasına izin veren güvenlik açıklarını tespit etmek için kullanılan adresi yapılandırmanıza izin verir.
Önceki sürümlerde bu amaçla ZAP API kullanıldı, ancak 2.6.0'dan itibaren ayrı bir uç nokta kullanıldı, böylece hedef sistemlerin artık API'ya erişimi gerekmiyor.

### Yerel Adres (örn. 0.0.0.0) ###

ZAP'ın gelen bağlantıları dinleyeceği yerel adres. '0.0.0.0' değerinin varsayılan değeri, ZAP'ın mevcut tüm yerel adresleri dinleyeceği anlamına gelir.

### Uzak Adres ###

Ilgili saldırılarda belirtilecek adres. Bu adres hedef sistemde erişilebilir olmalıdır. bu şekilde olup olmadığını kontrol etmek için Test URL'sini kullanabilirsiniz.

### Rasgele Bağlantı Noktası ###

Varsayılan olarak ZAP, her çalıştırıldığında farklı bir port kullanacaktır. Aynı bağlantı noktasını kullanmanız gerekiyorsa (örneğin güvenlik duvarları üzerinden erişime izin vermek için) bu seçeneğin işaretini kaldırın.

### Bağlantı Noktası Belirtin ###

Rastgele Bağlantı Noktası seçeneği işaretli değilse, bu, ZAP'ın dinleyeceği bağlantı noktasıdır. ZAP'in kullandığı diğer bağlantı noktalarına, örneğin bağlantıları proxy oluşturmak için kullandığı bağlantı noktasına göre farklı olmalıdır.

### URL ' test et ###

Uzaktaki sistemlerden erişmeyi deneyebileceğiniz test URL'si. Test URL'sine yapılan erişimler bilgi düzeyinde ZAP günlük dosyasında kaydedilir. ZAP UI'sını kullanıyorsanız, ayrıca erişimlerde gösterilir [Çıkış sekmesi][k_ sekmesi].

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">UI Genel Bakış</a></td>
   <td>kullanıcı aray&uuml;z&uuml;ne genel bakış i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsOptionsOptions" rel="nofollow">Se&ccedil;enekler pencereleri</a></td>
   <td>diğer se&ccedil;enekler iletişim kutusu ekranlarının ayrıntıları i&ccedil;in</td>
  </tr> 
 </tbody>
</table>


[k_ sekmesi]: HelpUiTabsOutput