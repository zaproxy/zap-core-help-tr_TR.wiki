# Yerel Proxy'ler Ayarlar Ekranı #

Bağlantı Ayarları ekranı, adresleri ve bağlantı noktalarını yapılandırmanıza imkan verir; ZAP'ın gelen bağlantıları kabul ettiklerini.


## Yerel Proxy ##

Varsayılan olarak, ZAP bir yerel adres ve bağlantı noktasını dinleyecektir ve bu adres ve bağlantı noktaları tarayıcınızı proxy olarak kullanmak üzere yapılandırmanız gereken adres ve bağlantı noktalarıdır.

### Adres ###

ZAP'in kullanacağı yerel adres. Geçerli adreslerin tümü otomatik olarak tespit edilir.

### Bağlantı noktası ###

ZAP'ın dinleyeceği bağlantı noktası.

### NAT'ın arkasında ###

Yerel Proxy'nin (ZAP) NAT'ın arkasında olduğunu gösterir. Seçildiğinde, ZAP genel IP adresini belirlemeye, düzgün algılar oluşturmaya ve kamusal istekleri işlemeye çalışacaktır. IP adresi (örneğin, ZAP API tarafından sunulacak).

**Not:** Bu seçenek yalnızca ZAP AWS EC2 örneğinde çalışırken destekleniyor. ZAP genel IP'yi şuradan elde edecek [AWS EC2 örneğinin metaverisi][AWS EC2 _rne_inin metaverisi].
API erişiminin, genel IP adresi üzerinden yapılması gerekiyorsa, ZAP'ın bu seçenek etkin halde iken başlatılması gerekir:

> zap.sh -daemon -port 8080 -host 0.0.0.0 -config proxy.behindnat=true

Ayrıca, [API][] 'nin harici IP adreslerini kabul edecek şekilde yapılandırılması gerekir (örneğin ZAP'ın üzerinden erişiminin olduğu IP adresleri).

### Desteklenmeyen kodlamaları kaldır ###

Proxy'nin desteklenmeyen kodlamaları "Accept-Encoding" üst bilgi istek kısmından kaldırmasına olanak verir, böylece (desteklenmeyen) dönüt içerisinde kodlama dönüştürmeleri yapılmaz.
Kodlama dönüşümleri test edilmiyorsa, bu seçenek her zaman etkin olmalıdır.
Desteklenmeyen kodlamalarla kodlanmış mesajlar doğru şekilde taranmayacaktır. (tarayıcı pasif ya da aktif olsa da).

### Güvenlik Protokolleri ###

Gelen bağlantılar için gelen bağlantılar için SSL/TLS versiyonlarını seçebilmeye izin verir(örneğin, tarayıcılardan). En azından bir versiyon etkin olmalı, JRE tarafından desteklenmeyen versiyonlar seçilmemiş olarak işaretlenecek ve etkinliği kaldırılacaktır.
SSLv2Hello seçeneği, en az bir SSL / TLS sürümü ile birlikte seçilmelidir.
Güvenlik ayarları ana ve ilave proxy'lerin tamamına uygulanır.

## Ek Proxy'ler ##

ZAP'ın dinlemesi için dilediğiniz gibi bağlantı noktaları ve ek adresler ekleyebilirsiniz.
Bu, mobil uygulamarı test ederken yararlı olabilir - örneğin bir mobil uygulamayı, bir mobil kullanıcı aracısını taklit eden ZAP üzerinden, proxy sunucu tarayıcısı kullanarak, direkt olarak, arka uç sitesini kullanırken bir Wi-Fi arabirimi vasıtasıyla proxy haline getirebilirsiniz.

## Ayrıca Bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">UI Genel bakış</a></td>
   <td>kullanıcı aray&uuml;z&uuml;ne genel bir bakış i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsOptionsOptions" rel="nofollow">Se&ccedil;enekler diyalogları</a></td>
   <td>diğer Se&ccedil;enekler diyalog ekranlarının detayları i&ccedil;in</td>
  </tr> 
 </tbody>
</table>


[AWS EC2 _rne_inin metaverisi]: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-instance-addressing.html#working-with-ip-addresses
[API]: HelpUiDialogsOptionsApi