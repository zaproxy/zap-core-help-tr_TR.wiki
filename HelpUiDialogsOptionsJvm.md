# JVM Seçenekleri Ekranı #

Bu ekran, ZAP başlatılırken kullanılan JVM seçeneklerini yapılandırmanıza izin verir.

### JVM Seçenekleri ###

Zap.sh veya zap.bat üzerinden ZAP çağrıldığında Java komut satırı çağrısına eklenecek serbest metin alanı.

Seçenek eklendi, böylece maksimum Java belleği ayırma havuzu boyutu ayarlanabilir, şu biçimdeki: - Xmx*n* nerede *n* bitler olarak uzunluk belirttiği.
Bu alan için güzel iyi değerler şöyle olabilirdi:

 *  \-Xmx256m
 *  \-Xmx512m
 *  Xmx1024m

Diğer ZAP seçeneklerinden farklı olarak bunlar, kullanılan OS'ye bağlı olan kullanıcının varsayılan ZAP dizinindeki ".ZAP\_JVM.properties" dosyasında tutulur:

 *  Windows 7/8: C:\\Users\\*<username>*\\OWASP ZAP
 *  Windows XP: C:\\Documents and Settings\\*<username>*\\OWASP ZAP
 *  Linux: ~/.ZAP
 *  Mac OS: ~/Library/Application Support/ZAP

Eğer bu ayarları kurarken bir hata yaparsanız, ZAP başlamayı başaramayabilir.
Eğer bu olursa, dosyayı silmek sıkıntıyı çözecektir.

ZAP'i Windows exe aracılığıyla başlatırken bu seçeneklerin kullanılmadığını unutmayın.

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiOverview" rel="nofollow">UI Genel Bakışı</a></td>
   <td>kullanıcı aray&uuml;z&uuml;ne genel bir bakış i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsOptionsOptions" rel="nofollow">Diyaloglar Se&ccedil;enekleri</a></td>
   <td>diğer diyalog se&ccedil;enekleri ekranlarının detayları i&ccedil;in</td>
  </tr> 
 </tbody>
</table>

## Harici bağlantılar ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="https://docs.oracle.com/javase/8/docs/technotes/tools/windows/java.html#BABDJJFI" rel="nofollow">Java 8 se&ccedil;enekleri</a></td>
  </tr> 
 </tbody>
</table>