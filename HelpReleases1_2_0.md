# Sürüm 1.2.0 #

Bu sürümde aşağıdaki değişiklikler yapılmıştır:

## Önemli değişiklikler: ##

### Bellek Sızıntıları ###

Bellek kayıplarının düzeltilmesi [aktif tarayıcı][aktif taray_c] ve [örümcek][r_mcek].

### Uygulamaları çağır ###

Artık harici uygulamalar siteler ve geçmiş sekmesinden çağırılabilir.

### Pasif Tarayıcı ###

The [pasif tarayıcı][pasif taray_c] güvenlik açıkları gözüküyor, örneğin:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Parola kısımlarını otomatik tamamlama formları</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>'HttpOnly' bayrağı bulunmayan &ccedil;erezler</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>'g&uuml;venlik' bayrağı bulunmayan SSL &ccedil;erezleri</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>G&uuml;&ccedil;s&uuml;z kimlik doğrulama</td>
  </tr> 
 </tbody>
</table>

## Küçük değişiklikler: ##

### XML Raporları ###

Yeni bir 'XML Raporu Oluşturma' öğesi menüde en üstte bulunmaktadır [Raporlar][] menü.

### El ile İstek Düzenleyici ve Yeniden iletişim kurma ###

Tarafından gönderilen talepler [El ile Talep Düzenleme][El ile Talep D_zenleme] ve [Tekrar gönder][Tekrar g_nder] diyaloglar şimdi içinde gösterilir [Siteler][] ve [Tarihçe][Tarih_e] sekmeler.
Yeni bir 'Yöntem' açıldı, HTTP yöntemleri arasında geçiş yapmanızı sağlar, bu POST yöntemi seçildiğinde veya seçimi iptal edildiğinde URL ile gövde arasında otomatik olarak parametreleri taşır.

### UI Uyarıları ###

The [Siteler][] sekme herhangi bir uyarıyı düğüm adının sağ tarafında bayraklar olarak gösterir.
Uyarı sayar [altbilgi][] örneklerin toplam sayısı yerine artık farklı uyarıların toplam sayısını gösterir.

### Aktif tarayıcı erteleme seçeneği ###

Aralarındaki milisaniye cinsinden gecikme [aktif tarayıcı][aktif taray_c] istek şimdi üzeriden ayarlanabilir [Aktif tarayıcı ekran Ayarları][Aktif taray_c_ ekran Ayarlar]. Bu etkin bir tarama süresini artıracak ama hedef üzerindeki yükü azaltacaktır.

### UI Değişiklikleri ###

The [Siteler][] sekme şimdi sol tarafın tamamını kaplıyor- bu, şunun aracılığıyla değiştirilebilir: [Görüntü Seçenekler ekranı][Aktif taray_c_ ekran Ayarlar] gerekliyse.

'deki 'araç çubuğu' [İstek][stek], [Yanıt][Yan_t] ve [Kırık][K_r_k] sekmeler ve [Manuel İstek Düzenleyici][El ile Talep D_zenleme] ve [Tekrar gönder][Tekrar g_nder] artık diyaloglar üst yerine alt tarafta.

Tarayıcı sayımı [altbilgi][] şimdi sağ tarafta görüntüleniyor.



## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Tanıtım</a></td>
   <td>ZAP tanıtımı</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">S&uuml;r&uuml;mler</a></td>
   <td>s&uuml;r&uuml;mlerin tam seti</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Katkıda bulunanlar</a></td>
   <td>bunu serbest bırakmayı m&uuml;mk&uuml;n kılan insanlar ve gruplar</td>
  </tr> 
 </tbody>
</table>


[aktif taray_c]: HelpStartConceptsAscan
[r_mcek]: HelpStartConceptsSpider
[pasif taray_c]: HelpStartConceptsPscan
[Raporlar]: HelpUiTlmenuReport
[El ile Talep D_zenleme]: HelpUiDialogsMan_req
[Tekrar g_nder]: HelpUiDialogsResend
[Siteler]: HelpUiTabsSites
[Tarih_e]: HelpUiTabsHistory
[altbilgi]: HelpUiFooter
[Aktif taray_c_ ekran Ayarlar]: HelpUiDialogsOptionsAscan
[stek]: HelpUiTabsRequest
[Yan_t]: HelpUiTabsResponse
[K_r_k]: HelpUiTabsBreak