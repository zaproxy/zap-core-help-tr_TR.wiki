# Komut Satırı #

Komut satırı aracılığıyla ZAP'i çalıştırmak için, Zap başlatma komutlarını bulmanız gerekir.
**Windows:**


``````````
C: \ Program Dosyaları (x86) \ OWASP \ Zed Attack Proxy \ zap.bat
``````````

**Mac:**


``````````
/ Uygulamalar / OWASP \ ZAP.app/Contents/Java/zap.sh
``````````

**Linux:**
`zap.sh` ZAP yüklendiği zaman dizinin altında olacaktır.

Alternatif olarak, JAR dosyasını doğrudan çalıştırabilirsiniz:


``````````
java -jar zap.jar
``````````

Aşağıdaki tüm seçenekler bunlardan herhangi birine geçirilebilir.

## Seçenekler ##

ZAP takip eden komut satırı seçeneklerini destekler:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-versiyon</td>
   <td>ZAP versiyonunu rapor et</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-cmd</td>
   <td>Satır i&ccedil;inde &ccedil;alıştırır (komut satırı se&ccedil;enekleri tamamlandığında &ccedil;ıkar)</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-daemon</td>
   <td>ZAP'i hayalet modunda başlat, &ouml;rn bir aray&uuml;z olmadan</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-config &lt;kvpair&gt;</td>
   <td>Yapılandırma dosyasındaki belirli anahtar=değer &ccedil;iftini ge&ccedil;ersiz kılar. <code>-config</code> komut satırı se&ccedil;enekleri belirtildikleri sırada uygulanır.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-configfile &lt;path&gt;</td>
   <td>Belirtilen &ouml;zellikler dosyasında olanlar ile anahtar=değer &ccedil;iftlerini ge&ccedil;ersiz kılar</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-dir &lt;dir&gt;</td>
   <td>Varsayılan dizin yerine belirtilen dizini kullanır</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-installdir &lt;dir&gt;</td>
   <td>Belirtilen dizinle ZAP'in nerede y&uuml;klendiğini algılayan kodu ge&ccedil;ersiz kılar</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-h</td>
   <td>Eklentiler tarafından eklenenmiş olanlar dahil kullanılabilir t&uuml;m komut satırı se&ccedil;eneklerini g&ouml;sterir</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-yardım</td>
   <td>-h ile aynı</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-newsession &lt;path&gt;</td>
   <td>Belirtilen konumda yeni bir oturum oluşturur</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-session &lt;path&gt;</td>
   <td>ZAP'ı başlattıktan sonra verilen oturumu a&ccedil;ar</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-host &lt;host&gt;</td>
   <td>Yapılandırılan dosya i&ccedil;inde belirtilen, proxy i&ccedil;in kullanılan ana makinayı ge&ccedil;ersiz kılar</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-port &lt;port&gt;</td>
   <td>Yapılandırma dosyasında belirtilen proxy i&ccedil;in kullanılan bağlantı noktasını ge&ccedil;ersiz kılar</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-lowmem</td>
   <td>Bellek yerine veritabanını m&uuml;mk&uuml;n olduğunca kullanın - bu hala deneyseldir</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-experimentaldb</td>
   <td>Deneysel genel veritabanı kodunu kullanın, bu da beklendiği gibi hala deneyseldir</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-addoninstall &lt;addon&gt;</td>
   <td>ZAP Pazaryeri'nden belitilen eklentiyi y&uuml;kle</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-addoninstallall</td>
   <td>ZAP Pazaryeri'nden t&uuml;m m&uuml;sait eklentileri y&uuml;kle</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-addonuninstall &lt;addon&gt;</td>
   <td>Belirtilen eklentiyi kaldırır</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-addonupdate</td>
   <td>ZAP Pazaryeri'nden t&uuml;m değişmiş eklentileri g&uuml;ncelle</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-addonlist</td>
   <td>Y&uuml;klenen eklentilerin t&uuml;m&uuml;n&uuml; listeler</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-script &lt;script&gt;</td>
   <td>Eğer komut satırı/hayalet modu ise belirtilen komut dosyasını (dosya sistemi yolu) &ccedil;alıştırın ya da eğer grafik kullanıcı aray&uuml;z&uuml; ise sadece y&uuml;kleyin</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-last_scan_report &lt;path&gt;</td>
   <td>'Son Tarama Raporu'nu' belirtilen yolda oluşturun</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-suppinfo</td>
   <td>ZAP s&uuml;r&uuml;m&uuml;, java s&uuml;r&uuml;m&uuml; gibi: y&uuml;kl&uuml; eklentileri ve s&uuml;r&uuml;m&uuml;, yerel ayar bilgileri, işletim sistemi, vb Destek ve sorun giderme ile ilgili detayları verir (Konsol &ccedil;ıktısına).</td>
  </tr> 
 </tbody>
</table>


Seçenekler `-session` ve `-newsession` birbirini dışlayan komutlardır. İki seçenek de ayarlandığında bir hata gösterilecek ve ZAP kapanacaktır (eğer grafik kullanıcı arayüzünde değilse).
Oturum dosyasına göreceli yollar, ZAP'ın ana dizininde bulunan "oturum" dizinine karşı (varsayılan veya belirtilen) karşı çözümlenir `-dir` option).
Yapılandırma anahtarları, yapılandırma dosyasını XML'indeki konumlarına göre nokta gösterimi kullanılarak belirtilmelidir, örn:


``````````
<zap-script> -config api.key=12345 -config connection.timeoutInSecs=60
``````````

Unutmayın bu eklentiler ilave komut satırı seçenekleri ekleyebilir.

Örnekler:

 *  Verilen yolda oluşturulmuş yeni bir oturum ile ZAP'i 'hayalet' modunda başlatın:
    
    ``````````
    <zap-script> -daemon -newsession session
    ``````````
 *  Mevcut bir oturumda son taramadan rapor yarat ve ZAP yüklenmeden çık:
    
    ``````````
    <zap-script> -last_scan_report /full/path/to/save/report.xml -session /full/path/to/existing/session -cmd
    ``````````

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Giriş</a></td>
   <td>ZAP'e giriş</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartConceptsApi" rel="nofollow">API</a></td>
   <td>programlı olarak ZAP'ı denetleme</td>
  </tr> 
 </tbody>
</table>