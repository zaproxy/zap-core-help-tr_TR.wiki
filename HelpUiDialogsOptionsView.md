# Görüntü Seçenekleri ekranı #

Görüntü ekranı yapılandırmanızı sağlar:

### Görüntüler ###

ZAP görüntülerini işleyecekse.

### (Yerel) BAĞLANTI isteklerini göster ###

Tarafından gelen HTTP CONNECT istekleri [Yerel Proxyler][] mevcut durumda devam etmelidir [oturum][] ve geçmiş sekmesinde [gösterilen][g_sterilen]. Varsayılan değer şudur: Bu istekleri göstermemek için sıkça gerçekleşir (TLS / SSL, WebSocket ... bağlantılarına hazırlık amacıyla) ve, teftiş edilmedikçe istemci uygulamanın davranışı, (genellikle) çok fazla ilgi çekici değildir.

### Görünüm ###

3 ana panelin yerleşimi.
Aşağıdaki seçenekler mevcuttur:

 *  Sola sığdır (Siteler) sekmesi - Siteler sekmesini içeren 'ağaç' paneli genişler sol tarafın tam uzunluğu olması için. Bu, 'bilgi' panelinde kullanılabilen alan miktarını azaltacaktır.
 *  Alt sekmeleri (Geçmiş vb.) maksimize et - 'Bilgi' paneli alt kısmın tam uzunluğu boyunca genişler. Bu 'ağaç' paneli için kullanılabilecek alanın miktarını azaltacaktır.
 *  Tam Düzenleme - Seçilen sekme tüm ekranı kaplar. Bu küçük ekranlar üzerinde ZAP kullanıldığı zaman yararlıdır.

### Yanıt Kontrol Panosu Konumu ###

İstek sekmesine göre cevap sekmesinin konumunun yapılandırılmasına izin ver.
Aşağıda ki seçenekler kullanılabilir:

 *  Sekmeler yan yana - Talep ve yanıt sekmeleri yan yana. Bu görğntğlenen bilgiyi arttırır ama talep ve cevabı aynı anda göremezsiniz.
 *  Yan Yana Paneller - Talep paneli Yanıt panelinin sol tarafında gösterilir. Bu gösterilebilen bilgileri azaltır fakat istek ve cevabın ikisini de aynı anda görebilirsiniz.
 *  Talep Üzerinde Gösterilen Talep - Talep paneli Yanıt Paneli'nin üzerinde gösterilir. Bu görüntülenen bilgiyi azaltır ama talep ve cevabı aynı anda görmenizi sağlar.

Görüntüleme seçeneği Tam Düzen olarak ayarlandığı zaman Yanıt Paneli Konumu seçeneği geçerli olmaz.

### Ara düğmelerini göster ###

Ara düğmelerinin yerleri.

### Büyük talep görüntüsü min boyutu ###

Gerçek bütün yerine 'büyük bütün isteği' iletisi gösterildiği zaman byte cinsinden istek bütününün minimum boyutu.
Bu çok büyük bütünlerin kullanıcı arayüzünü yavaşlatmasını engellemek içindir.
Bu değeri -1 yapmak talebin boyutuna bakmaksızın gösterilmesini sağlar.

### Büyük cevap görünümü min boyut ###

Gerçek bütün yerine 'büyük cevap bütünü' iletisi gösterildiği zaman byte cinsinden cevap bütününün minimum boyutu.
Bu, çok büyük gövdelerin UI'yı yavaşlatmasının önüne geçmek içindir.
Bu değeri -1 olarak ayarladığınız takdirde, yanıt ne kadar büyük olursa olsun, her zaman görüntülenecektir.

### Çıkış Sekmeleri Zaman Damgası Seçenekleri ###

Çıktı sekmesi üzeride zaman damgalarını bir kez etkinleştirdiğiniz zaman artık içinde zaman damgalarının görünmesini istediğiniz formatı yapılandırabilirsiniz. Ya aşağı açılır listeden önceden tanımlanmış bir format seçin ya da kendi seçtiklerinizden birini girin. Bu format, Java'nın SimpleDateFormat'ını temel alır. Zaman damgası formatını seçtikten ya da girdikten sonra girişe basarsanız sağdaki örnek sizin seçiminizi yansıtacak şekilde güncellenir. Eğer ZAP girmiş olduğunuz formatı kullanamazsa o zaman örnek Varsayılan format şeklinde gösterilecek.

<table> 
 <tbody>
  <tr> 
   <td> Uzun &amp; Varsayılan </td> 
   <td> yyyy-AA-gg SS:dd-ss </td> 
  </tr> 
  <tr> 
   <td> ISO8601 </td> 
   <td> yyyy-MM-dd'T'HH:mm:ssZ </td> 
  </tr> 
  <tr> 
   <td> Sadece Zaman </td> 
   <td> SS:dd:ss </td> 
  </tr> 
 </tbody>
</table>

### Yazı Tipi Boyutu ###

ZAP ekranında kullanılan varsayılan metin boyutu. Bunu -1 olarak ayarlarsanız, sistem varsayılan boyutu kullanılacaktır.
'Yazı Tipi Örneki' alanı varsayılan metnin ne kadar büyük görüntüleneceğini gösterir.
ZAP yeniden başlatıldığında bu ayar yalnızca etkindir.

## Ayrıca Bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Kullanıcı aray&uuml;z&uuml;ne genel bakış</a></td>
   <td>kullanıcı aray&uuml;z&uuml;n&uuml;n genel g&ouml;r&uuml;n&uuml;m&uuml; i&ccedil;in.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsOptionsOptions" rel="nofollow">Se&ccedil;enekler diyalogları</a></td>
   <td>diğer Se&ccedil;enekler diyalog ekranlarının ayrıntıları i&ccedil;in.</td>
  </tr> 
 </tbody>
</table>

## Dış bağlantılar ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html" rel="nofollow">Java'nın SimpleDataFormat detayları i&ccedil;in</a></td>
  </tr> 
 </tbody>
</table>


[Yerel Proxyler]: HelpUiDialogsOptionsLocalproxy
[oturum]: HelpUiTlmenuFile
[g_sterilen]: HelpUiTabsHistory