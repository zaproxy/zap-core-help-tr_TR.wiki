# Örümcek #

Örümcek yeni keşfetmek için kullanılan bir araçtır yeni Belirli bir Sitedeki kaynakları (URL'ler). URL'lerin bir listesiyle başlar ziyaret etmek, Örümcek Örümcek'in nasıl olduğuna bağlı olan tohumları çağırmak başladı. Örümcek daha sonra bu URL'leri ziyaret eder, sayfadaki köprüleri kaldırıp ziyaret edecekleri URL'lerin listesine ekler ve süreç, yeni kaynaklar bulunduğu sürece tekrar tekrar devam eder.

Spider, [ örümcek diyalogunu kullanarak konfigüre edebilir ve başlatabilir.][_r_mcek diyalogunu kullanarak konfig_re edebilir ve ba_latabilir.]

[Bir URL'nin işlenmesi sırasında örümcek, kaynağı getirin ve ardından yanıtı ayrıştırarak köprüler. İşlem şu anda şu davranışa sahiptir: yanıt türleri:

HTML

Belirli etiketleri işler, yeni kaynaklara olan bağlantıları belirler: ][_r_mcek diyalogunu kullanarak konfig_re edebilir ve ba_latabilir.]

 *  Taban - Doğru kullanım
    
    A, Bağlantı, Alan - 'href' özniteliği
    
    Çerçeve, IFrame, Komut Dosyası, Img - 'src' özniteliği
    
    Meta - 'konum' ve 'yenileme' için 'http-equiv'
    
    Form - GET ve POST ile Formların doğru kullanımı yöntem. Alan değerleri geçerli olarak üretilir; bunlara [ HTML 5.0 giriş türleri . ][HTML 5.0 giri_ t_rleri .]
 *   
 *  Yorumlar - Yorumlarda bulunan geçerli etiketler de analiz edilir, eğer [ Seçenekleri'nde belirtilen Örümcek ekranı ][Se_enekleri_nde belirtilen _r_mcek ekran_]
 *   

[Robots.txt dosyası

Ayarlanmışsa ][Se_enekleri_nde belirtilen _r_mcek ekran_][Seçenekler Örümcek][Se_enekleri_nde belirtilen _r_mcek ekran_]ayrıca 'Robots.txt' dosyasını analiz eder ve belirtilen kaynakları kullanarak yeni kaynaklar. Sözü edilmelidir ki Örümcek, 'Robots.txt' bölümünde belirtilen kurallara uymaz; dosya.

#### OData Atom biçimi ####

OData içeriği Atom biçimini kullanarak şu anda desteklenmektedir. Dahil olan tüm bağlantılar (göreceli veya mutlak) işlenir.

#### HTML Olmayan Metin Yanısı ####

Metin yanıtları, URL kalıbı için tarama ayrıştırılır

#### Html Olmayan Metin Yanısı ####

Şu anda Spider bu tür kaynakları işleyemiyor.

## Diğer görüşler ##

 *  Bir URL'nin daha önce ziyaret edilip edilmediğini kontrol ederken, Örümcek Seçenekleri ekranında yapılandırılabilen parametreler işlenir.
 *  Bir URL'nin daha önce ziyaret edilip edilmediğini kontrol ederken, birkaç ortak parametre var yok sayılır: jsessionid, phpsessid, aspsessionid, utm\_ \*
 *  Örümceklerin çerezlerle ilgili davranışı, örümkenin nasıl başlatıldığına ve hangi seçeneklerin etkinleştirildiğine bağlıdır. Daha fazlası için ayrıntılar Örümcek Seçenekleri ekranına bakın.

Http Oturumları aracı, [ Http Oturumu kullanılarak yapılandırılmıştır Seçenekler ekranı . ][Http Oturumu kullan_larak yap_land_r_lm_t_r Se_enekler ekran_ .]

[Ayrıca bakınız

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiOverview" rel="nofollow">UI Genel Bakış</a></td> 
   <td>kullanıcı ara y&uuml;z&uuml;ne genel bakış i&ccedil;in</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsConcepts" rel="nofollow">&Ouml;zellikler</a></td> 
   <td>zAP tarafından sağlanmaktadır</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsOptionsSpider" rel="nofollow">&Ouml;r&uuml;mcek Se&ccedil;enekler ekranı</a></td> 
   <td>aracın Se&ccedil;eneklerine genel bakış i&ccedil;in</td> 
  </tr> 
 </tbody>
</table>][Http Oturumu kullan_larak yap_land_r_lm_t_r Se_enekler ekran_ .]


[_r_mcek diyalogunu kullanarak konfig_re edebilir ve ba_latabilir.]: HelpUiDialogsSpider
[HTML 5.0 giri_ t_rleri .]: http://www.w3schools.com/html5/html5_form_input_types.asp
[Se_enekleri_nde belirtilen _r_mcek ekran_]: HelpUiDialogsOptionsSpider
[Http Oturumu kullan_larak yap_land_r_lm_t_r Se_enekler ekran_ .]: HelpUiDialogsOptionsHttpsessions