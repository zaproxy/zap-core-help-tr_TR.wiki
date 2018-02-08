# Örümcek Seçenekleri Ekranı #

Bu ekran size [örümcek][r_mcek] seçeneklerini yapılandırma imkanı verir.

Bu seçenekleri değiştirme ve özelleştirmenin çalışan Örümceği de etkileyeceği unutulmamalıdır.

### Taranacak maksimum derinlik ###

Parametre, bir sayfanın işlenebilmesi için bulunması gereken tarama işlemindeki maksimum derinliği tanımlar. Bu seviyeden daha derinlerde bulunan kaynaklar örümcek tarafından alınmaz ve ayrıştırılmaz.

Derinlik, kaynaklardan başlayarak hesaplanır; örümceğin taraması yalnızca tek bir URL ile başlarsa (örneğin. Örümcek URL'si) derinlik bundan itibaren hesaplanır. Ancak tarama birden fazla kaynakla başlarsa (örneğin. Örümcek Sitesi), kaynak, kaynakların *herhangi birine* göre derinliği tanımlananlardan daha düşükse işlenir.

### Kullanılan iplik sayısı ###

Örümcek çok ipliklidir ve bu sayı tarama sürecinde çalışan maksimum iplik sayısını tanımlayan sayıdır. Bu parametrenin değişmesinin o an devam etmekte olan taramalara hiçbir etkisi yoktur.

### Maksimum Süre ###

Örümceğin çalışması gereken maksimum süre, dakika cinsinden ölçülmüş olarak. Sıfır (varsayılan) örümceğin bulabileceği bütün bağlantıları bulana dek çalışacağı anlamına gelir.

### Tarama için en fazla çocuk ###

Bu parametre, ağacın her düğümünde taranacak çocuk sayısını sınırlar.
Bu, aslında tam olarak aynı kodu; ancak örneğin bir veri tabanından farklı verileri içeren ve çok sayıda 'sayfası' olan, veri odaklı uygulamalar için yararlıdır.
Varsayılan olarak bu sıfır olarak ayarlanmıştır; bu, taranan alt düğümlerin sayısına uygulanan herhangi bir sınırlama olmadığı anlamına gelir.

### Maksimum ayrıştırma boyutu ###

Bir yanıtın ayrıştırılması gereken maksimum boyutu (bayt cinsinden) tanımlar. Bu örümceğin büyük yanıtları/dosyaları atlamasına izin verir.

### Daima Kapsanan Alanlar ###

Örümceğin, kapsamındaki alan adlarını, dize ifadelerini veya normal ifadeleri yönetmesine izin verir. Örümceğin normal davranışı, yalnızca taramanın başladığı sayfa ile aynı alanda bulunan kaynakları izlemektir. Ancak, bu seçenek size, tarama işlemi süresince "kapsamda" olarak kabul edilecek birkaç ilave alan tanımlama izni verir. Bu alanlardaki sayfalar tarama sırasında işlenir.

### Sorgu parametrelerinin işlenmesi ###

Tarama esnasında, Örümcek kendi içindeki bir mekanizma zaten ziyaret edilmiş olan sayfaları işaretler, böylece o sayfalar tekrar işleme tabi tutulmaz. Bu kontrol yapıldığında URI parametrelerinin işlenme şekli bu seçenek kullanılarak ayarlanır. Kullanılabilecek 3 seçenek vardır:

 *  **Parametreleri tamamıyla yoksay** \- eğer www.example.org/?bar=456 ziyaret edildiyse, o zaman www.example.org/?foo=123 ziyaret edilmeyecek
 *  **Parametrenin sadece ismini göz önüne al** (parametrenin değerini yok say) eğer www.example.org/?foo=123 ziyaret edildiyse, o zaman www.example.org/?foo=456 ziyaret edilmeyecek, ancak www.example.org/?bar=789 ya da www.example.org/?foo=456&bar=123 ziyaret edilecek
 *  **Parametrenin değerini de ismini de göz önüne al** \- eğer www.example.org/?123 ziyaret edildiyse, farklı olan diğer her türlü url (örneğin,www.example.org/?foo=456 or www.example.org/?bar=abc) ziyaret edilecek

### "Yönlendirici" başlığı gönder ###

Örümcek istekleri "Yönlendirici" başlığı ile gönderilmelidir.

### Çerezleri Kabul Et ###

Örümcek taramaları, örümcekleme işlemi sırasında çerezleri kabul etmelidir. Etkinleştirildiğinde Örümcek, sunucudan alınan çerezleri düzgün bir şekilde işleyecek ve bunları buna göre geri gönderecektir. Seçenek devre dışı bırakılırsa, Örümcek istekleri içerisinde çerez göndermez. Örneğin Örümcek, örümcekleme taraması boyunca ayni oturumu kullanıp kullanmayacağını kontrol edebilir.
Çerezleri kabul ederken çerezler örümcek taramaları arasında paylaşılmaz, her taramanın kendi çerez kavanozu vardır.
Bu seçeneğin önceliği düşüktür, Örümcek HTTP durumuyla ilgili diğer (genel) seçeneklere saygı gösterir. Bu seçenek görmezden gelinir, eğer, örneğin seçenek [Oturum takibini Etkinleştir (Çerez)][Oturum takibini Etkinle_tir _erez] etkinse, örümcekleme yapan bir [Kullanıcı][Kullan_c] ya da [HTTP oturumu][] etkin durumda ise.

### Süreç formları ###

Tarama işlemi sırasında, örümcek HTML formlarıyla karşılaştığında sergileyeceği tavrı bu seçenek tanımlar. Devre dışı bırakılırsa, HTML formları hiç işlenmeyecektir. Eğer etkinleştirilirse, HTTP GET olarak tanımlanan yöntemle HTML formları bazı oluşturulan değerlerle birlikte gönderilir. HTTP POST olarak tanımlanan yöntemle formlarla karşılaşırken davranış, bir sonraki seçenek tarafından yapılandırılır.

### POST formları ###

Bir önceki paragrafta kısaca anlatıldığı gibi (Process Forms), bu seçenek örümceğin davranışını aşağıdaki gibi yapılandırır *Süreç Formları* etkinleştirildiğinde ve POST uygulanması gereken HTML formlarıyla karşılaşıldığında.

### HTML Yorumlarının Ayrıştırılması ###

Bu seçenek, örümcekin kaynaklara olan bağlantıları arayan HTML açıklamalarını da örümcek mi olup olmadığını tanımlar. Yalnızca yorumlanan geçerli HTML etiketlerinde bulunan kaynaklar işlenecektir.

### 'robots.txt' dosyasını çözümle ###

Bu seçenek, örümceğin web sitelerinde bulunan robots.txt dosyalarının örümcek olup olmadığını, kaynakları yönlendiren kaynakların araştırılıp araştırılmamasını belirler. Bu seçenek, örümceğin robots.txt dosyası tarafından verilen kurallara uyup uymamasını tanımlamaz.

### OData'ya özgü parametreleri işle ###

Bu seçenekler, Örümcek'in, "Sorgu parametreleri işleme" seçeneği tarafından tanımlanan kurala uygun olarak onları işlemek için OData'ya özgü parametreleri (yani, kaynak tanımlayıcıları) algılamaya çalışıp çalışmamasını belirtir.

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiOverview" rel="nofollow">UI genel bakış</a></td> 
   <td>kullanıcı aray&uuml;z&uuml;ne genel bir bakış i&ccedil;in</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsSpider" rel="nofollow">&Ouml;r&uuml;mcek</a></td> 
   <td>&ouml;r&uuml;mceğe genel bir bakış i&ccedil;in</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiTabsSpider" rel="nofollow">&Ouml;r&uuml;mcek Sekmesi</a></td> 
   <td>&ouml;r&uuml;mcek sekmesine genel bir bakış i&ccedil;in</td> 
  </tr> 
 </tbody>
</table>


[r_mcek]: HelpStartConceptsSpider
[Oturum takibini Etkinle_tir _erez]: HelpUiTlmenuEdit
[Kullan_c]: HelpStartConceptsUsers
[HTTP oturumu]: HelpStartConceptsHttpsessions