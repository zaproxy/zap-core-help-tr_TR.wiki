# Kullanıcılar #

Kullanıcılar websitelerinin/webapps kullanıcılarının ZAP temsilcisidir. Belirlı eylemlerin, web uygulamalarının bir kullanıcı açısından bakılmasına izin veriyorlar. Her bir **[Bağlam][Ba_lam]**, daha sonra bağlamla ilişkili eylemlerde kullanılabilen bir Kullanıcılar grubu tanımlayabilir. Çoğu zaman, çeşitli taramalar sırasında istek mesajları bir kullanıcının bakış açısından gönderilebilir.

Kullanıcı kavramı, [Oturum Yönetimi][Oturum Y_netimi] ve [ Kimlik Doğrulama ][Kimlik Do_rulama] kavramlarıyla sıkı sıkıya bağlıdır. Bir Kullanıcı ilk olduğunda ZAP'ın herhangi bir yerinde kullanılan bir kimlik doğrulama gerçekleştirilir (buna göre Bağlam için tanımlanan Kimlik Doğrulama Yöntemi) ve bir Oturumu oluşturulan ve bu kullanıcı için yapılandırılır (oturuma göre Bağlam için tanımlanan yönetim). Bundan sonra bir Kullanıcı görüşlerini oluşturan istekler değiştirilir (gerekirse) ve web sunucusu tarafından kimliği doğrulanmış bir web uygulaması/web sitesi kullanıcısı tarafından gönderilmiş olarak tanımlanacak şekilde gönderilir. Eğer bir Kullanıcı görünümünden herhangi bir zamanda bir mesaj gönderilirse ve alınan cevabın doğruluğu ispatlanmamış gibi görünüyorsa (*Oturum Açıldığında* ve *Oturum Kapatıldığında* [Kimlik Doğrulama][Kimlik Do_rulama] göstergeleri kullanılarak tanımlanan şekliyle), yeni bir kimlik doğrulaması gerçekleştirilir ve Oturum buna göre güncelleştirilir.

Bir web sitesindeki / web uygulamasındaki kullanıcının kimlik doğrulamasını gerçekleştirmek için Kimlik Doğrulama Yöntemi, gerekli olan kimlik bilgileri (tam tanımlayıcılar) kullanıcıya bağlı iken kimlik doğrulama işleminin nasıl yapılacağını (işlem) tanımlar; dolayısıyla ZAP, kullanıcılar içinde yapılandırılır.

## Via Yapılandırması ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsSessionContexts#users" rel="nofollow">Oturum Bağlam Diyaloğu</a></td> 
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
   <td>ZAP Kimlik Doğrulama, Oturum Y&ouml;netimi ve Kullanıcı Y&ouml;netimi &ouml;zellikleri [https://youtu.be/cR4gw-cPZOA i&ccedil;in harici link].</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsAuthentication" rel="nofollow">Kimlik Doğrulama Genel Bakış</a></td> 
   <td>ZAP i&ccedil;erisindeki bir Kimlik Doğrulamaya genel bakış i&ccedil;in</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiOverview" rel="nofollow">Kullanıcı Aray&uuml;z&uuml;ne Genel Bakış</a></td> 
   <td>bir kullanıcı aray&uuml;z&uuml;ne genel bakış i&ccedil;in</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsConcepts" rel="nofollow">&Ouml;zellikler</a></td> 
   <td>ZAP tarafından sağlandı</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsSessionContexts" rel="nofollow">Oturum Bağlam Diyaloğu</a></td> 
   <td>Oturum &Ouml;zelliklerinin bir genel g&ouml;r&uuml;n&uuml;m&uuml; i&ccedil;in</td> 
  </tr> 
 </tbody>
</table>


[Ba_lam]: HelpStartConceptsContexts
[Oturum Y_netimi]: HelpStartConceptsSessionManagement
[Kimlik Do_rulama]: HelpStartConceptsAuthentication