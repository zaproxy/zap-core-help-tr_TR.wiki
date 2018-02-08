# Örümcek sekmesi #

Örümcek sekmesi size taramalar sırasında [Örümcek][r_mcek] tarafından bulunan eşsiz URL'lerin kümesini gösterir.

'Yeni Tarama' butonu tam olarak taranması gereken şeyi belirtmenizi sağlayan [Örümcek diyaloğu][r_mcek diyalo_u]'unu açar.
Örümcek paralel olarak birden fazla Site üstünde çalıştırılabilir ve her taramanın sonucu 'İlerleme' çekmeli menüsü aracılığıyla gösterilir.

Araç çubuğu tarama hakkında bilgileri gösterir ve onu kontrol etmenizi sağlar. Bir takım butonlar bulundurur ve şunlara yararlar:

 *  ![durdurma tuşu][durdurma tu_u] seçili örümcek taramasını Durdur (ve ![devam etme tuşu][devam etme tu_u] devam ettir);
 *  ![durdurma tuşu][durdurma tu_u 1] Seçili örümcek taramasını durdur;
 *  ![tarama tuşunu temizle][tarama tu_unu temizle] Tamamlanan taramaları temizle;
 *  ![mesajları göster butonu][mesajlar_ g_ster butonu] Mesajları Göster/Gizle - seçili örümcek taraması tarafından gönderilen tüm HTTP mesajlarını gösteren sekmeyi (Mesajlar denen) gösterir/gizler;
 *  ![örümcek seçenekleri tuşu][r_mcek se_enekleri tu_u] [Örümcek Seçenekleri ekranını][r_mcek Se_enekleri ekran_n] aç.

İlerleme göstergesi, seçilen örümcek taramasının ne kadar ilerlediğini gösterir. Ayrıca aktif örümcek taramalarının sayısını ve seçilen taramada bulunan URI sayısı gösterilir.

Bulunan her URL için şunu görebilirsiniz:

 *  İşlendi - URL'nin Örümcek tarafından işlendiğini ya da bir kural nedeniyle (örneğin kapsama dışındaydı) getirilmesinin atlandığını
 *  Metod - HTTP metodu, örneğin GET ya da POST, erişilmesi gereken kaynağın içinden
 *  URI - kaynak bulundu
 *  Bayraklar - URI hakkında bilgiler (örn. tohum olması ya da niye işleme alınmadığı)

Mesajlar sekmesinde gösterilen her örümcek mesajı için, talep ve cevap detaylarını görebilir hatta sütunlar işaretlidir `İşlendi`mesajın işleme alınıp alınmadığı (yanıtın başarılı bir şekilde alınıp çözümlendiği).

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiOverview" rel="nofollow">Kullanıcı aray&uuml;z&uuml;ne genel bakış</a></td> 
   <td>kullanıcı aray&uuml;z&uuml;ne genel bakış i&ccedil;in</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsSpider" rel="nofollow">Ağ</a></td> 
   <td>&ouml;r&uuml;mceğe genel bir bakış i&ccedil;in</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsOptionsSpider" rel="nofollow">Ağ Se&ccedil;enekleri Ekranı</a></td> 
   <td>&Ouml;r&uuml;mcek Se&ccedil;eneklerine genel bir bakış i&ccedil;in</td> 
  </tr> 
 </tbody>
</table>


[r_mcek]: HelpStartConceptsSpider
[r_mcek diyalo_u]: HelpUiDialogsSpider
[durdurma tu_u]: https://github.com/zaproxy/zap-core-help/wiki/images/16/141.png
[devam etme tu_u]: https://github.com/zaproxy/zap-core-help/wiki/images/16/131.png
[durdurma tu_u 1]: https://github.com/zaproxy/zap-core-help/wiki/images/16/142.png
[tarama tu_unu temizle]: https://github.com/zaproxy/zap-core-help/wiki/images/fugue/broom.png
[mesajlar_ g_ster butonu]: https://github.com/zaproxy/zap-core-help/wiki/images/16/178.png
[r_mcek se_enekleri tu_u]: https://github.com/zaproxy/zap-core-help/wiki/images/16/041.png
[r_mcek Se_enekleri ekran_n]: HelpUiDialogsOptionsSpider