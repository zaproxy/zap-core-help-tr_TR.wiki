# Mola Noktaları #

Bir kesme noktası, tarayıcınızdan gelen bir isteği engellemenizi ve daha önce değiştirmenizi test ettiğiniz web uygulamasına göndermenizi sağlar.
Ayrıca, uygulamadan alınan yanıtları değiştirebilirsiniz
İstek veya yanıt, [Break tab][] sekmesinde görüntülenir. devre dışı bırakılmış veya gizli alanları değiştirmenize olanak tanır ve sizi bypass etmenize izin verir istemci tarafında doğrulama (sıklıkla javascript kullanımına zorlar).
Bu temel bir penetrasyon test tekniğidir.

[üst düzey araç çubuğundaki][st d_zey ara_ _ubu_undaki] düğmeleri kullanarak isteklerde ve/veya yanıtlarda 'genel' bir kesme noktası belirleyebilirsiniz.
Tüm talepler ve/veya yanıtlar daha sonra ZAP tarafından engellenecek ve daha önce herhangi bir şeyi değiştirmeniz mümkün olmayacaktır isteğin veya cevabın devam etmesine izin verilir.

Kesme noktalarını "Break..." kullanarak belirli kriterlere göre de ayarlayabilirsiniz. [Siteler][] ve [Geçmiş sekmeleri][Ge_mi_ sekmeleri] ve [araç çubuğunun en üst sekmesinde][st d_zey ara_ _ubu_undaki] 'Özel HTTP kesme noktası ekle' düğmesini tıklayın.
Sadece bu kriterlere uyan talepler ve cevaplar ZAP tarafından engellenecektir.
Özel kırılma noktalarını [Kırılma Noktaları sekmesinde][K_r_lma Noktalar_ sekmesinde] bulabilirsiniz

Kesme noktası seçeneği [Options Break Points screen][] kullanarak yapılandırılmış.


## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">UI genel bakış</a></td>
   <td>kullanıcı aray&uuml;z&uuml;ne genel bakış i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartConceptsConcepts" rel="nofollow">&Ouml;zellikler</a></td>
   <td>UI tarafından sağlanmaktadır</td>
  </tr> 
 </tbody>
</table>


[Break tab]: HelpUiTabsBreak
[st d_zey ara_ _ubu_undaki]: HelpUiTltoolbar
[Siteler]: HelpUiTabsSites
[Ge_mi_ sekmeleri]: HelpUiTabsHistory
[K_r_lma Noktalar_ sekmesinde]: HelpUiTabsBreakpoints
[Options Break Points screen]: HelpUiDialogsOptionsBreakpoints