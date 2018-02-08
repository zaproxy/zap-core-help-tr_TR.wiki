# Başlamak #

ZAP ile başlamak için en hızlı yol, varsayılan olarak yüklenen Hızlı Başlangıç eklentisini kullanmaktır.
Bu, ZAP'ın ilk önce [örümcek][r_mcek]ve daha sonra [aktif tarama][] olacak bir bağlantı girmenize izin verir.
Daha ayrıntılı bir test için ZAP üzerinden proxy yaparken uygulamanızı tarayıcınızı veya otomatik regresyon testlerini kullanarak incelemelisiniz.

Kalbinde ZAP[Ortadaki adam vekilidir][].
ZAP'ı en iyi şekilde kullanmak için tarayıcınızı veya işlevsel testlerinizi, ZAP üzerinden test etmek istediğiniz web uygulamasına bağlanacak şekilde yapılandırmanız gerekir.
Gerekirse, ZAP'ı başka bir proxy vasıtasıyla bağlanacak şekilde yapılandırabilirsiniz - bu sıklıkla kurumsal bir ortamda gereklidir.


Hızlı Başlangıç sekmesini kullanarak ZAP vekiline önceden yapılandırılmış tarayıcıları hızlı ve kolay bir şekilde başlatabilirsiniz. Bu, yeni profillerle birlikte yüklediğiniz en yaygın tarayıcıların herhangi birini başlatabilir.
Tarayıcınızdan herhangi birini mevcut bir profil ile kullanmak isterseniz, örneğin diğer tarayıcı eklentileri yüklüyse, tarayıcınızı ZAP üzerinden proxy olarak el ile yapılandırmanız gerekir.
Web tarayıcınızda proxy'leri nasıl kuracağınızı biliyorsanız, devam edin ve başlayın!
Emin değilseniz, [Yapılandırma vekilleri][Yap_land_rma vekilleri]bölümüne bir göz atın.

ZAP'ı tarayıcınızın proxy'si olarak yapılandırdıktan sonra, web uygulamasına bağlanmayı deneyin. test edeceksin. <0 /> Eğer bağlanamıyorsanız, proxy ayarlarınızı tekrar kontrol edin. Kontrol etmeniz gerekecek tarayıcının proxy ayarları ve ayrıca ZAP'ın proxy ayarları.
Ayrıca test etmeye çalıştığınız uygulamanın çalışıp çalışmadığını kontrol etmeye de değer!

Tarayıcınız aracılığıyla uygulamanıza başarıyla bağlandığınızda ZAP'a göz atın. tekrar. Şimdi, [Siteler][] 'te bir veya daha fazla satır görmelisiniz ve [Geçmiş][Ge_mi] sekmeleri.
Eğer öyleyse biz işteyiz. Değilse Proxy ayarlarını tekrar kontrol etmeniz gerekir.

Sonraki yapılacak bir [ temel penetrasyon testi başlatmaktır .
][temel penetrasyon testi ba_latmakt_r .]

[Ayrıca bakınız

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartProxies" rel="nofollow">Yakınlıkları Yapılandırma</a></td>
   <td>zAP'ı web tarayıcınızda proxy olarak nasıl ayarlayacağınıza ilişkin ayrıntılar i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Giriş</a></td>
   <td>ZAP'a giriş</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartConceptsConcepts" rel="nofollow">&Ouml;zellikler</a></td>
   <td>zAP tarafından sağlandı</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartChecks" rel="nofollow">Tarayıcı Kuralları</a></td>
   <td>varsayılan olarak destekleniyor</td>
  </tr> 
 </tbody>
</table>][temel penetrasyon testi ba_latmakt_r .]


[r_mcek]: HelpStartConceptsSpider
[aktif tarama]: HelpStartConceptsAscan
[Ortadaki adam vekilidir]: HelpStartConceptsIntercept
[Yap_land_rma vekilleri]: HelpStartProxies
[Siteler]: HelpUiTabsSites
[Ge_mi]: HelpUiTabsHistory
[temel penetrasyon testi ba_latmakt_r .]: HelpPentestPentest