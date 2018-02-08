# Oturum İçerik Doğrulama ekranı #

Bu şunlardan biridir [Oturum Bağlam Ekranları][Oturum Ba_lam Ekranlar] içinde yolu takip etmenizi sağlayan [Doğrulama][Do_rulama] içerik için yapılıyor. Kullanıcılar belirlendikten sonra doğrulama metotlarını değiştirmek metotların silinmesine neden olacağını unutmayın, çünkü kullanıcı bilgileri türlerinin doğrulama şemasıyla eşleşmesi gerekmektedir. Doğrulama metodunu seçtikten sonra Doğrulama metoduna göre ayarlar düzenlenmelidir.

#### Manuel kimlik doğrulama ####

Bu doğrulama metodu için düzenleme gerekmemektedir. [daha çok][daha _ok] oku...

#### Form-Tabanlı Doğrulama ####

Bu doğrulama metodunu yapılandırmak için şunu sağlamanız gereklidir **giriş url'si**, oturum açma isteği yapıldığı için, **istek gövdesi** (POST verisi), gerekli ise, ve tanımlayın **parametreler** öncesinde 'kullanıcı adı' ve 'şifre' sağlardı. Eğer istek gövdesi sağlanmadıysa giriş isteği bir HTTP GET olarak yapılır, aksi taktirde bir HTTP POST kullanılır. Kimlik bilgileri kendi kendilerine şunun içinde yapılandırılırlar [Kullanıcılar][Kullan_c_lar] sekme. [daha çok][daha _ok 1] Oku...

#### HTTP/NTLM Doğrulama ####

Bu doğrulama metodunu yapılandırmak için şunu sağlamanız gereklidir **sunucu adı** ve **port** sunucu kimlik doğrulaması yapılır ve **erişim Alanı** kimlik bilgileri uygulanır. Kimlik bilgileri kendilerini şunu içinde yapılandırır [Kullanıcılar][Kullan_c_lar] sekme. [Daha çok][Daha _ok] Oku...

#### Komut Dosyası Tabanlı Doğrulama ####

Bu doğrulamayı kullanmanız için **ilk** bir adet yazmanız (kaydetmeniz) gerekiyor **Doğrulama komut dosyası** kullanarak **Komutlar** sekme(Komutlar sekmesinde bu komut tipi için sağlanan örnekleri ve şablonlara bakınız). Sonra açılan listedeki komutun adını sağlamanız gerekir. Komutu seçtikten sonra şu tuşa basmanız gerekir **Yükle** buton, komut dosyasının tüm gereksinimleri yükleyerek, şu şekilde belirttiğiniz tüm parametreleri *gerekli* veya *opsiyonel* komut dosyası içinde arayüzde tanımlı olarak gösterilecek. Doğrulama Komutları için sağlanan örneklerde de görüldüğü üzere, doğrulama sırasında, değerleri komut dosyasının içinde kullanmak mümkündür. Doğrulama komut dosyası için gereken parametrelerde herhangi bir değişiklik yaptıktan sonra komut dosyasını yeniden yüklediğinizden emin olun. Aksi halde arayüzde görülen parametreler kimlik doğrulama sırasında kullanılanlardan olmayabilir ve hata meydana gelebilir. , *kimlik bilgileri* doğrulama işlemi sırasında her bir Kullanıcı için kullanılan dosya, aynı zamanda Doğrulama Komut Dosyasında özelleştirilebilir ve şurada yapılandırılabilir [Kullanıcılar][Kullan_c_lar] sekme. [Daha çok][Daha _ok 1] Oku...

## Üzerinden erişildi ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTlmenuFile" rel="nofollow">&Uuml;st Seviye Dosya men&uuml;s&uuml;</a></td>
   <td>'&Ouml;zellikler...' men&uuml; &ouml;ğesi</td>
  </tr> 
 </tbody>
</table>

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiOverview" rel="nofollow">UI Genel Bakış</a></td>
   <td>kullanıcı aray&uuml;z&uuml;ne genel bakış i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsDialogs" rel="nofollow">Diyaloglar</a></td>
   <td>diyalogların ve a&ccedil;ılır pencerelerin detayları i&ccedil;in </td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsSessionContexts" rel="nofollow">Oturum İ&ccedil;erik Ekranları</a></td>
   <td>diğer İ&ccedil;erik Ekranlarının detayları i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpStartConceptsAuthentication" rel="nofollow">Doğrulama</a></td>
   <td>doğrulamaya genel bakış i&ccedil;in </td>
  </tr> 
 </tbody>
</table>


[Oturum Ba_lam Ekranlar]: HelpUiDialogsSessionContexts
[Do_rulama]: HelpStartConceptsAuthentication
[daha _ok]: HelpStartConceptsAuthentication#manual
[Kullan_c_lar]: HelpUiDialogsSessionContexts#users
[daha _ok 1]: HelpStartConceptsAuthentication#formBased
[Daha _ok]: HelpStartConceptsAuthentication#httpAuth
[Daha _ok 1]: HelpStartConceptsAuthentication#scriptBased