# Aktif Tarama iletişim kutusu #

Bu iletişim kutusu aşağıdakileri başlatır [aktif tarayıcı][aktif taray_c].


### Kapsam ###

İlk sekme, başlangıç noktasını seçmenize veya değiştirmenize izin verir.
Eğer daha fazlasına sahipseniz [tarama ilkeleri][] o zaman kullanılacak olanı seçebileceksiniz.
Eğer başlangıç noktası bir veya birden fazla ise [İçerikler][erikler] o zaman içlerinden birini seçebilirsiniz.
Eğer bağlam hiçbirini içermiyorsa [Kullanıcılar][Kullan_c_lar] tanımladığınızda bunlardan birini seçebilirsiniz.
Kullanıcılardan birini seçerseniz, o zaman aktif tarama o kullanıcı olarak gerçekleştirilir ve ZAP (tekrar) bu kullanıcı olarak gerektiğinde kimlik doğrulaması yapar.

'Tekrarlamalı'yı seçerseniz, seçilen grubun altındaki tüm düğümler de taranır.
Özel giriş vektörleri yalnızca bu seçenek seçili değilse desteklenir.

'Gelişmiş seçenekleri göster'i seçerseniz, etkin tarama işlemi üzerinde ince tanecik kontrolü sağlayan aşağıdaki sekmeler gösterilir.

'Sıfırla' düğmesine tıklamak, tüm seçenekleri varsayılana sıfırlar.

### Giriş Vektörleri ###

Giriş Vektörleri sekmesi, varsayılan giriş vektörlerini geçersiz kılmanıza izin verir [Seçenekler Aktif Tarama Giriş Vektörleri ekranı][Se_enekler Aktif Tarama Giri_ Vekt_rleri ekran].
'Sıfırla' düğmesini tıklamak, giriş vektörlerini varsayılan seçeneklere sıfırlar.

### Özel Vektörler ###

Özel Vektörler sekmesi saldırı talebine karşı belirli bölgeleri belirtmenize olanak tanır.
Özel Vektörler yalnızca ilk sekmedeki 'recurse' seçeneği seçilmezse kullanılabilir.
Özel giriş vektörleri eklemek için, isteğinize saldırmak istediğiniz karakterleri vurgulayın ve 'Ekle' düğmesini tıklayın.
İstediğiniz kadar çok sayıda özel giriş vektörü ekleyebilirsiniz.
Özel giriş vektörlerini kaldırmak için seçili karakterlerden herhangi birini vurgulayın ve 'Kaldır' düğmesini tıklayın.
'Özel giriş vektörlerini devre dışı bırak' kutusunu işaretleyerek, bu sekmede manuel olarak tanımladığınız giriş vektörleri hariç tüm giriş vektörleri devre dışı bırakırsınız.

### Teknoloji ###

Teknoloji sekmesi hangi teknolojilerin taranacağını belirlemenizi sağlar.
Hedef uygulamada bulunmayan tanıdığınız teknolojileri seçmemek, taramayı, o teknolojinin bu testleri atlayabileceğini hedefleyen kurallar olarak hızlandırabilir.

### İlke ###

İlke sekmesi seçilen ayarlarda belirtilen ayarların tümünü geçersiz kılmanızı sağlar [tarama ilkesi][tarama ilkeleri].



## Şununla erişildi ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsAscan" rel="nofollow">Aktif Tarama sekmesi</a></td>
   <td>'Yeni Tarama' butonu</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTlmenuTools" rel="nofollow">Yukarı seviye Ara&ccedil;lar men&uuml;s&uuml;</a></td>
   <td>'Aktif Tarama...' menu &ouml;ğesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsSites" rel="nofollow">Siteler sekmesi</a></td>
   <td>'Atak / Aktif Tarama... sağ tıklama men&uuml; &ouml;ğesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsHistory" rel="nofollow">Ge&ccedil;miş sekmesi</a></td>
   <td>'Atak / Aktif Tarama...' sağ tıklama men&uuml; &ouml;ğesi</td>
  </tr> 
 </tbody>
</table>

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Kullanıcı Aray&uuml;z&uuml;ne Genel Bakış</a></td>
   <td>kullanıcı aray&uuml;z&uuml;ne genel bakış i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">İletişim kutuları</a></td>
   <td>iletişim kutularının ve a&ccedil;ılır pencerelerin detayları i&ccedil;in </td>
  </tr> 
 </tbody>
</table>


[aktif taray_c]: HelpStartConceptsAscan
[tarama ilkeleri]: HelpStartConceptsScanpolicy
[erikler]: HelpStartConceptsContexts
[Kullan_c_lar]: HelpStartConceptsUsers
[Se_enekler Aktif Tarama Giri_ Vekt_rleri ekran]: HelpUiDialogsOptionsAscaninput