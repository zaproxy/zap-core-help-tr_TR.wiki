# Kimlik Doğrulama #

ZAP, web siteleri / web uygulamaları için kullanılabilen birden çok kimlik doğrulama türü ( **Kimlik Doğrulama Yöntemleri olarak adlandırılır) ile ilgilenir. Her [ Bağlam , kimlik doğrulamanın nasıl işleneceğini belirleyen bir Kimlik Doğrulama Yöntemi içerir. Kimlik doğrulama, kimliği doğrulanmış web uygulamasına karşılık gelen Web Oturumu oluşturmak için kullanılır ][Ba_lam _ kimlik do_rulaman_n nas_l i_lenece_ini belirleyen bir Kimlik Do_rulama Y_ntemi i_erir. Kimlik do_rulama_ kimli_i do_rulanm_ web uygulamas_na kar_l_k gelen Web Oturumu olu_turmak i_in kullan_l_r][ Kullanıcılar . ][Kullan_c_lar .]**

[Web sunucularından gelen yanıt mesajlarının ne zaman karşılık verildiğini, kimliği doğrulanmış talepler için bir dizi gösterge yapılandırılabilir. Bir yanıt mesajında (üstbilgi veya gövde) mevcut olduğunda  **Girişlenen göstergesi , yanıt mesajının kimliği doğrulanmış bir talebe karşılık geldiğini gösterir (ör. Bir 'çıkış bağlantısı' veya 'Çıkış bağlantısı varlığı' geri, Kullanıcı X 'deseni). Benzer şekilde, Oturum kapatıldı göstergesi doğrulanmamış bir isteği gösterir (örneğin bir 'oturum açma linkinin' varlığı). ZAP, oturum kapatma göstergesini algılarsa, yeniden kimlik doğrulaması yapar, aksi takdirde zaten kimliğin doğrulandığını ve her zamanki gibi devam edeceğini varsayar. Doğru işlevsellik için iki (2) göstergeden yalnızca biri (1) gereklidir. Göstergelerden hiçbiri belirtilmediğinde, tüm mesajlar varsayılan olarak kimliği doğrulanmış sayılır.** ][Kullan_c_lar .]

 **Giriş/Çıkış Göstergeleri** 'den birini ayarlamak için, regex'i doğrudan*[Oturum Özellikleri][Oturum _zellikleri]iletişim kutusu -> Kimlik doğrulama paneli -> Oturum Açılmış/Çıkışı Göstergesi alan*  'ın da yazın, Siteler Ağacında kimliği doğrulanmış bir mesaj bulun, onu seçin, Yanıt Görünümü'nü açın ve fareyi kullanarak gösterge olarak tanımlamak istediğiniz metni seçin ve *Bağlam olarak İşaretle... seçeneğini seçin... Oturum açıldı/kapatıldı göstergeci* sağ tık menü seçeneği.

Bir web sitesindeki / webapp'teki bir kullanıcının kimlik doğrulamasını gerçekleştirmek için Kimlik Doğrulama Yöntemi, gerekli kimlik bilgileri (tam tanımlayıcılar) kullanıcıya bağımlı iken kimlik doğrulama işleminin nasıl yapılacağını ise (işlem) tanımlar; dolayısıyla ZAP'ta, kullanıcılar içinde yapılandırılır.

Jenerik **ana adımlar** bir web uygulaması için kimlik doğrulamayı yapılandırmak için gerekli olan şudur:

1.  web uygulaması için bir ZAP [İçeriğini][Ba_lam _ kimlik do_rulaman_n nas_l i_lenece_ini belirleyen bir Kimlik Do_rulama Y_ntemi i_erir. Kimlik do_rulama_ kimli_i do_rulanm_ web uygulamas_na kar_l_k gelen Web Oturumu olu_turmak i_in kullan_l_r] uygun şekilde yapılandır
2.  uygulamanızda kullanılan birine bağlam için [oturum yönetim metodunu][oturum y_netim metodunu] kur
3.  durumlar için kimlik doğrulama yöntemini ayarlaryın:
    
    1.  yukarıda açıklandığı gibi, *Oturum Açma Göstergeci* veya *Oturum Kapatma Göstergeci*nin en az birini kur
    2.  tüm gereksinimleri belirterek (aşağıda görüldüğü gibi) uygulamanız için kimlik doğrulama yöntemini yapılandırın
4.  bağlam için, bağlamın kimlik doğrulama yöntemine doğrudan karşılık gelen bir dizi [ kullanıcı yapılandırın ][Kullan_c_lar .]
5.   

[Kimlik doğrulama yöntemleri, ZAP'ın etrafında birden fazla yerde kullanılabilir. Örneklerden bazıları şunlardır:

kullanıcıları tanımlama ve otomatik giriş

kimliği doğrulanmış / kimliği doğrulanmayan durumların tespiti

otomatik yeniden kimlik doğrulama işlemini uygulama

Çoklu kimlik doğrulama yöntemleri uygulanmış ve sistem, kullanıcı ihtiyaçlarına göre yeni yöntemlerin kolay eklenmesini desteklemektedir. Bunların ana hatları aşağıda açıklanmaktadır.][Kullan_c_lar .]

###  Manuel Kimlik Doğrulama ###

Bu yöntem, kullanıcıların kimlik doğrulamasını manuel olarak gerçekleştirmesine (örneğin, ZAP üzerinden proxy yaparken tarayıcıda kimlik doğrulama yapmaya) ve ardından karşılık gelen HTTP oturumunu seçmesine olanak tanır. Gerçek kimlik doğrulama sizin tarafınızdan gerçekleştirildiğinden, webapp bir kullanıcıyı dışarıda bırakması durumunda bu yöntem yeniden kimlik doğrulamayı desteklemez.

Bu kimlik doğrulama yöntemini kullanırken, bir Kullanıcı'nın içeriği için yapılandırılması, kimliği doğrulanmış bir HTTP oturumu seçilmesini gerektirir.

### Form-Merkezli Kimlik Doğrulama ###

Bu yöntem, kimlik doğrulama işleminin kimlik bilgileri 'kullanıcı adı / şifre' çifti kullanılarak bir 'giriş URL'si' için bir form gönderilmesi veya bir GET isteği gerçekleştirilmesi yoluyla gerçekleştirildiği web siteleri / web uygulamaları için kullanılır. Yeniden kimlik doğrulama mümkündür. Yapılandırma [Oturum Bağlam Diyaloğu][Oturum _zellikleri] veya bağlamsa Açılır Menü kullanılarak yapılabilir:*Gibi bayrakla... Form-Merkezli Kimlik Doğrulama Oturum Açma İsteği*.

Bu kimlik doğrulama metodunu kullanırken, bağla için bir kullanıcı yapılandırılması form merkezli kimlik doğrulama iççin kullanılan *kullanıcı adı/şifre* çifti kimlik bilgilerinin kurulumunu gerektirir.

### HTTP/NTLM Doğrulama ###

Bu yöntem, kimlik doğrulamanın HTTP ileti üstbilgilerini kullanan HTTP veya NTLM Kimlik Doğrulama mekanizmalarını kullanarak uygulandığı web siteleri / web uygulamaları için kullanılır. Desteklenen üç kimlik doğrulama şeması vardır: Temel, Özet ve NTLM. Kimlik doğrulama başlıkları, kimliği doğrulanmış her istekte gönderildiğinden, yeniden kimlik doğrulama mümkündür. Doğrulama [Oturum Bağlam Diyaloğu][Oturum _zellikleri] kullanılarak yapılabilir.

Bu kimlik doğrulama yöntemini kullanırken, bir Kullanıcı'nın içerik için yapılandırılması, HTTP / NTLM kimlik doğrulaması için kullanılan kimlik bilgilerinin  *kullanıcı adı / parola çifti ayarlamasını gerektirir.*

### Script-Merkezli Kimlik Doğrulama ###

Bu yöntem, kimlik doğrulamasının daha karmaşık olduğu ve kimlik doğrulama işlemini gerçekleştiren bazı özel komut dosyalarının yararlı olduğu web siteleri / web uygulamaları için yararlıdır. Bu yöntemi kullanabilmek için önce web uygulaması tarafından mesaj gönderen veya gereken diğer eylemleri yapan bir Kimlik Doğrulama komut dosyası tanımlamanız gerekir. Bu metin daha sonra belirli bir Bağlam için kullanılmak üzere seçilir ve bir kimlik doğrulama gerçekleştirildiğinde çağrılır. Yeniden kimlik doğrulama mümkündür. Yapılandırma, [ Oturum Bağlamları İletişim Kutusu 'nu kullanarak yapılabilir ve Scripts Console ZAP Eklentisinin Marketplace'den kurulmasını gerektirir. ][Oturum _zellikleri]

[Bu kimlik doğrulama yöntemini kullanırken, bir Kullanıcıyı durum için yapılandırmak, komut dosyasında tanımlanan bir parametre setini ayarlamayı gerektirir. Daha fazla ayrıntı için, verilen Kimlik Doğrulama Komut Dosyası örneklerine bakın.

Yapılandırma örneği

Kullanılan bir web uygulamasının nasıl tamamen yapılandırılacağını gösteren bir yapılandırma örneği *form tabanlı kimlik doğrulama* ve *çerez-merkezli oturum yönetimi* aşağıda görülüyor:][Oturum _zellikleri]

1.  web uygulaması için bir durum ayarla
    
    *Cookie-based Session Management* ile oturum yönetme yöntemini kurmak
    
    tarayıcınızın her şeyi ZAP aracılığıyla yetkilendirdiğinden emin olun ve tarayıcıyı kullanarak uygulamanıza giriş yapın
    
    ZAP'a gidin ve oturum açma işlemi için yapılan talebi saptayın (genellikle kullanıcı adı ve şifreyi içeren bir HTTP POST isteği ve muhtemelen başka öğelerdir)
    
    isteği sağ tıklatın ve Bağlam Olarak İşaretle... Form Tabanlı Kimlik Doğrulama İsteği
    
    zaten istek URL'sini ve parametreleri (varsa) içeren bir pencere açılacaktır. Parametrelerden hangisinin kullanıcı adına ve şifresine karşılık geldiğini seçmek için açılır menü seçeneklerini kullanın
    
    ondan sonra bir kimlik doğrulamanın başarılı olup olmadığını belirlemek için Zap'a bildirmeniz gerekir. Yapabilirsin bu oturum açma veya oturum kapatma göstergelerini ayarlayarak. Bunlar, bir yanıtta bulunursa,bunlar doğrulanmış olup olmadığını ZAP'a söyleyen regex kalıplarıdır (ör. Bir http://example.com/logout bağlantısı varlığı veya bir "Hoş Geldiniz, Kullanıcı X" varlığı). Sadece bir tanesi gerekli. Bunlardan birini ayarlamak için regex'i doğrudan Oturum Özellikleri ->      Kimlik Doğrulama -> Oturum Açma Göstergesi, Siteler Ağacı'nda kimliği doğrulanmış bir mesaj bulun,       onu seçin, Yanıt Görünümü'nü açın ve kullanarak gösterge olarak tanımlamak istediğiniz metni seçin      fareyi tıklayın ve Bağlam Olarak İşaretle 'yi seçin... Oturum açma göstergesi sağ-tık meni seçeneğinde.
    
    oturum Özellikleri -> Kullanıcılar bölümünde istediğiniz kadar çok kullanıcı tanımlayın.
    
    bu adımdan sonra ZAP'ta çeşitli eylemler yapılabilir. Örneğin, şimdi [örümcek diyaloğunda][r_mcek diyalo_unda] kullanıcıyı seçebilirsiniz. Ya da, Zorunlu Kullanıcı Modu'nu kullanarak belirli bir Bağlam için ZAP yoluyla geçen tüm etkileşimleri bir Kullanıcı'nın perspektifinden zorlayabilirsiniz. Kullanıcı Zorla Modu, araç çubuğundaki (kullanıcı ve kilitle birlikte) önceki düğme aracılığıyla etkinleştirilir ve Oturum Özellikleri -> Zorunlu Kullanıcı Modu aracılığıyla yapılandırılır.

Yukarıdaki adımların çoğu diğer kimlik doğrulama yöntemleri için de geçerlidir. Farklı bir yöntemi kullanarak kimlik doğrulamasını yapılandırmaya çalışırken değişen tek şey 3., 4., 5. ve 6. adımlardır. Bunun yerine, açılır listeden gerekli kimlik doğrulama yöntemini seçin ve gerektiği gibi yapılandırın. Her kimlik doğrulama türünü yapılandırmayla ilgili daha fazla bilgi, yukarıda ve [burada][].

## Via Yapılandırması ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsSessionContexts#auth" rel="nofollow">Oturum &Ouml;zellikleri diyaloğu</a></td> 
   <td></td> 
  </tr> 
 </tbody>
</table>

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="https://youtu.be/cR4gw-cPZOA" rel="nofollow">Youtube &ouml;ğretici</a></td> 
   <td>ZAP'ın Kimlik Doğrulama, Oturum Y&ouml;netimi ve Kullanıcı Y&ouml;netimi &ouml;zellikleri [harici https://youtu.be/cR4gw-cPZOA bağlantısı].</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiOverview" rel="nofollow">UI Genel Bakış</a></td> 
   <td>kullanıcı ara y&uuml;z&uuml; i&ccedil;in bir genel g&ouml;r&uuml;n&uuml;m</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsConcepts" rel="nofollow">&Ouml;zellikler</a></td> 
   <td>ZAP tarafından sağlanır</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsSessionContexts" rel="nofollow">Oturum Bağlam Diyaloğu</a></td> 
   <td>Oturum &Ouml;zellikleri'ne genel bakış i&ccedil;in</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsUsers" rel="nofollow">Kullanıcılar</a></td> 
   <td>Kullanıcıların bir genel g&ouml;r&uuml;n&uuml;m&uuml;</td> 
  </tr> 
 </tbody>
</table>


[Ba_lam _ kimlik do_rulaman_n nas_l i_lenece_ini belirleyen bir Kimlik Do_rulama Y_ntemi i_erir. Kimlik do_rulama_ kimli_i do_rulanm_ web uygulamas_na kar_l_k gelen Web Oturumu olu_turmak i_in kullan_l_r]: HelpStartConceptsContexts
[Kullan_c_lar .]: HelpStartConceptsUsers
[Oturum _zellikleri]: HelpUiDialogsSessionContexts#auth
[oturum y_netim metodunu]: HelpStartConceptsSessionManagement
[r_mcek diyalo_unda]: HelpUiDialogsSpider
[burada]: HelpUiDialogsSessionContexts