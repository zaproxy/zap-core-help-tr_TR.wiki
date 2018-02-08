# Aktif tarama sekmesi #

Aktif Tarama sekmesi bir şey ortaya koymanızı sağlar [aktif tarama][].

'Tarama Politikası Yönetici' butonu ![equalizer.png][] gösterir [Tarama Politika Yöneticisi][Tarama Politika Y_neticisi] yapılandırmasını sağlayan diyalog [tarama ilkeleri][].

'Yeni Tarama' butonu şunu çalıştırır [Aktif Tarama iletişim kutusu][Aktif Tarama ileti_im kutusu] neyin taranması gerektiğini tam olarak belirlemenizi sağlar.

Araç çubuğu, seçilen taramayı başlatmanız, ve onları durdurmanıza, duraklatmanıza ve aynı zamanda devam ettirmenize izin veren bir düğmeler dizisi sağlar.
Bir ilerleme çubuğu, seçilmiş olan sitede yapılan taramanın ne kadar ilerlediğini gösterir.
'Geçerli taramalar' değeri şu anda kaç tane taramanın aktif durumda olduğunu ifade eder - Bu değerin üzerine gelindiği zaman, açılır pencerede taranmış olan sitelerin bir listesi gösterilir.
'Tarama ilerleme detaylarını göster' butonu ![system-monitor.png][] çalıştırır [Tarama İlerlemesi diyaloğu][Tarama _lerlemesi diyalo_u] hangi kuralların çalıştığını gösterir, tek kuralları atla ve tepki listesini göster.

## Sağ tık menüsü ##

Noda sağ tıklamak menüyü açar:

### Hariç tut ###

Bu menünün alt-menüleri şunlardır:

#### Proksi ####

Bu durum, seçilen düğümleri proxy dışında bırakacaktır. ZAP üzerinde hala proxylenmiş olarak kalacaklar ancak herhangi bir sekmede gösterilmeyecekler.
Bu, şu anda test ettiğiniz sistem ile ilgili olmadığı bilinen URL'leri yok saymak için kullanılabilir.
Düğümler tekrar şunun aracılığıyla dahil edilebilir [Oturum Özellikleri][Oturum _zellikleri] diyalog

#### Tarayıcı ####

Seçilen düğümlerin etkin olarak taranmasını engeller.
Düğümler tekrar şunun aracılığıyla dahil edilebilir [Oturum Özellikleri][Oturum _zellikleri] diyalog

#### Örümcek ####

Bu seçilen nodların örümceklenmesini önler.
Nodlar tekrar kulanılabilir [Oturum Özellikleri][Oturum _zellikleri] diyalog

### Tekrar gönder... ###

Bu size, şunu getirecek [Diyaloğu tekrar gönder][Diyalo_u tekrar g_nder] istediğiniz herhangi bir değişiklik yaptıktan sonra isteği tekrar göndermenizi sağlar.

### Yeni uyarı... ###

Bu size, şunu getirecek [Uyarı diyalog ekle][Uyar_ diyalog ekle] ki bu sizin elinizle yeni bir kayıt yapmanıza izin verir [uyarı][uyar] bu talebe karşı.

### Siteler sekmesinde göster ###

Bu seçilmiş mesajı şurada gösterecektir [Siteler sekmesi][].

### URL'yi Tarayıcıda Aç ###

Bu, varsayılan tarayıcınızda seçili düğümlerin URL'sini açar.

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">UI'ye Genel bakış</a></td>
   <td>kullanıcı aray&uuml;z&uuml;n&uuml;n genel bir g&ouml;r&uuml;n&uuml;m&uuml; i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsOptionsAscan" rel="nofollow">Se&ccedil;enekler Aktif Tarama ekranı</a></td>
   <td>aktif tarama yapılandırmasının detayları i&ccedil;in</td>
  </tr> 
 </tbody>
</table>


[aktif tarama]: HelpStartConceptsAscan
[equalizer.png]: https://github.com/zaproxy/zap-core-help/wiki/images/fugue/equalizer.png
[Tarama Politika Y_neticisi]: HelpUiDialogsScanpolicymgr
[tarama ilkeleri]: HelpStartConceptsScanpolicy
[Aktif Tarama ileti_im kutusu]: HelpUiDialogsAdvascan
[system-monitor.png]: https://github.com/zaproxy/zap-core-help/wiki/images/fugue/system-monitor.png
[Tarama _lerlemesi diyalo_u]: HelpUiDialogsScanprogress
[Oturum _zellikleri]: HelpUiDialogsSessionSessprop
[Diyalo_u tekrar g_nder]: HelpUiDialogsResend
[Uyar_ diyalog ekle]: HelpUiDialogsAddalert
[uyar]: HelpStartConceptsAlerts
[Siteler sekmesi]: HelpUiTabsSites