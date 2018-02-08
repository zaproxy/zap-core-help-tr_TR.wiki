# Sürüm 1.0.0 #

Bu sürümde aşağıdaki değişiklikler yapılmıştır:

## Önemli değişiklikler: ##

### Yardım ekranları ###

Yardım ekranları şimdi ZAP tarafından sağlanan işlevlerin tümü için eklendi.
Böylece F1 tuşuna ardından seçtiğiniz sekme ile ilişkili yardım ekranı bastığınızda görüntülenecek içerik duyarlı yardım de uygulamaya konmuştur.

### Durma Noktaları ###

Uygulanması [Kırılma Noktaları][K_r_lma Noktalar] tarafından sağlanana daha yakın olacak şekilde değiştirildi. yazılım Entegre Geliştirme Ortamları.
Kesme noktası denetimleri yeni [Üst Düzey Araç Çubuğu][st D_zey Ara_ _ubu_u].
Kırılma noktaları artık sağdaki düğmelere tıklayarak da ayarlanabilir. [Siteler][] ve [Geçmiş sekmeleri][Ge_mi_ sekmeleri].

### Rapor menüsü ###

, [Rapor menüsü][Rapor men_s] önemli ölçüde değişti ve şimdi aşağıdaki menü öğeleri:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Rapor oluştur...</td>
   <td>Şu anda talep &uuml;zerine raporlar &uuml;reten</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>İletileri Dosyaya Ver ...</td>
   <td><a href="HelpUiTlmenuFile" rel="nofollow"> Dosya Men&uuml;s&uuml;nden taşındı</a></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tepki Dosyaya Ver...</td>
   <td>Taşındı <a href="HelpUiTlmenuFile" rel="nofollow">Dosya men&uuml;s&uuml;</a></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>T&Uuml;M URL'leri Dosyaya Ver...</td>
   <td>Yeni işlevsellik</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Başka bir oturumla karşılaştırın...</td>
   <td>Yeni işlevsellik</td>
  </tr> 
 </tbody>
</table>

### Geliştirilmiş geçmiş araştırması ###

Yeni [Arama sekmesi][] düzenli ifadeleri aramanıza izin verir tüm URL'lerde, isteklerde ve yanıtlarda.
Sonraki ve önceki düğmeler, bulunan arama terimlerini [Talep][] ve [Yanıt sekmeleri][Yan_t sekmeleri].


### Geçmiş filtresi ###

[Geçmiş Filtresi Araç Çubuğu][Ge_mi_ sekmeleri] eklemişsiniz ki hangi istekler görüntülenir.
İstekler, HTTP yöntemlerine, HTTP sonuç kodlarına, Ve herhangi biri [etiketler][], [uyarılar][uyar_lar]veya [notlar][] uygulanmış.

### Notlar ###

Şimdi ilişkilendirebilirsiniz [notlar][] herhangi bir istekle.

### Birden Fazla Etiket ###

Artık birden çok kişiyi ilişkilendirebilirsiniz [etiketler][] herhangi bir istekle.

### Uyarılar üzerinde daha fazla kontrol ###

, [Uyarı iletişim Ekle][Uyar_ ileti_im Ekle] el ile eklemek veya bir uyarı değiştirmek sağlar.

### Yeni kodlayıcı/çözücü ###

Yeni bir [Kodlama/Kod Çözme/Hash][Kodlama_Kod _zme_Hash] önceki kodlayıcı/kod çözücü yerini aldı.

### Pasif tarayıcı ###

[Pasif tarayıcı][Pasif taray_c] eklendi.
Bu sürümde ZAP sadece pasif tarama otomatik olarak eklemek için kullanılır [etiketler][].
Gelecek sürümlerde de neden olabilir [uyarılar][uyar_lar] olası sorunları için.

## Küçük değişiklikler: ##

### Üst Düzey Araç Çubuğu ###

[Üst Düzey Araç Çubuğu][st D_zey Ara_ _ubu_u] genellikle düğme için bir kurulum sağlayan işlevler kullanılan eklendi.

### Uyarı altbilgi özetleri ###

Yüksek, orta, düşük ve bilgi sayar [uyarılar][uyar_lar] şimdi görüntülenir [altbilgi][].

### Yeni görünüm ###

Yeni bir görünüm ve izlenim 'Nur' kullanılır.

### Proxy parolası işleme ###

[Seçenekler bağlantı ekranını][Se_enekler ba_lant_ ekran_n] "Üstünde başlamak proxy kimlik bilgileri için sor" için yeni bir seçenek vardır.
Bu seçenek seçili ise, proxy parolasını sabit diskinde depolanmaz.

### Siteleri sekmesinden yeniden gönderin ###

, [Siteler sekmesini][Siteler] yeni bir istek için istediğin için herhangi bir değişiklik yaptıktan sonra yeniden göndermek sağlar menü öğesini sağ tıklayın vardır.

### Oturumlar arasında tutulan kullanıcı dizini ###

Oturumlar arasında korunur böylece kullanıcı tarafından kullanılan son dizin Şimdi yapılandırma dosyasında depolanır.

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Başlatma</a></td>
   <td>zAP'a giriş</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">S&uuml;r&uuml;m b&uuml;ltenleri</a></td>
   <td>b&uuml;ltenleri tam set</td>
  </tr> 
 </tbody>
</table>


[K_r_lma Noktalar]: HelpStartConceptsBreakpoints
[st D_zey Ara_ _ubu_u]: HelpUiTltoolbar
[Siteler]: HelpUiTabsSites
[Ge_mi_ sekmeleri]: HelpUiTabsHistory
[Rapor men_s]: HelpUiTlmenuReport
[Arama sekmesi]: HelpUiTabsSearch
[Talep]: HelpUiTabsRequest
[Yan_t sekmeleri]: HelpUiTabsResponse
[etiketler]: HelpStartConceptsTags
[uyar_lar]: HelpStartConceptsAlerts
[notlar]: HelpStartConceptsNotes
[Uyar_ ileti_im Ekle]: HelpUiDialogsAddalert
[Kodlama_Kod _zme_Hash]: HelpUiDialogsEnc_dec
[Pasif taray_c]: HelpStartConceptsPscan
[altbilgi]: HelpUiFooter
[Se_enekler ba_lant_ ekran_n]: HelpUiDialogsOptionsConnection