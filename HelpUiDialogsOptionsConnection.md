# Bağlantı Ayarları Ekranı #

Seçenekler Bağlantısı ekranı ZAP bağlantı seçeneklerini yapılandırmanızı sağlar:

### Saniye olarak zaman aşımı ###

Yavaş uygulamaları test etmeyi kolaylaştırır.

### Varsayılan Kullanıcı Aracı ###

ZAP'ın HTTP mesajları oluştururken kullanması gereken kullanıcı aracı (örneğin, örümcek mesajlar ya da gönderilen proxy'e BAĞLANTI istekleri).

### Tekil Çerez Talep Başlığı ###

ZAP'ın yönetilen çerezlerini kontrol eder ([Oturum Takibini Etkinleştir(Çerez)][Oturum Takibini Etkinle_tir_erez]) sunucuya bir HTTP isteği gönderirken, tek bir "Çerez" istek başlığına veya birden fazla "Çerez" istek başlığına ayarlanmalıdır.

### DNS ###

#### TTL Başarılı Sorguları ####

Başarılı DNS sorgularının önbelleğe alınması gereken süreyi tanımlar:

 *  Negatif sayı, sonsuza dek önbellekte tut;
 *  Sıfır, ön belleğe alınımı etkisiz kılar;
 *  Pozitif sayı, sorguların ön belleğe alınacağı saniye sayısı.

**Not:** Bir tekrar başlatmadan sonra değişiklikler uygulanır.

Bu ayar ayrıca şunu kullanarak da kurulabilir `-config` anahtar ile komut satırı argümanı `connection.dnsTtlSuccessfulQueries`.

### Güvenlik Protokolleri ###

Gönderilen bağlantılar için etkin SSL/TLS veriyonlarının seçimini mümkün kılar (örneğin, sunuculara) En azından bir versiyon etkin olmalıdır. JRE tarafından desteklenmeyen versiyonlar seçilmemiş olarak işaretlenecek ve etkinliği kaldırılacaktır.
SSLv2Hello seçeneği, en az bir SSL / TLS sürümü ile beraber seçilmelidir.

### Proxy zinciri kullan ###

Bu bölüm giden bağlantılar için başka proxy'e bağlanmanıza olanak sağlar.
Bu genellikle kurumsal bir ortamda gereklidir.

### Proxy kimlik doğrulaması ###

Bu bölüm giden proxy kimlik doğrulamasını yapılandırmanıza izin verir.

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
   <td> <a href="HelpUiDialogsOptionsOptions" rel="nofollow">Se&ccedil;enekler diyalogları</a></td>
   <td>diğer se&ccedil;enekler diyalog ekranlarının detayları i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCmdline" rel="nofollow">Komut Satırı</a></td>
   <td>Komut Satırının detayları i&ccedil;in</td>
  </tr> 
 </tbody>
</table>


[Oturum Takibini Etkinle_tir_erez]: HelpUiTlmenuEdit