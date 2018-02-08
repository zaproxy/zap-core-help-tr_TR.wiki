# Siteler sekmesi #

Siteler sekmesi, ağaç yapısındaki tüm ziyaret edilen URL leri gösterir.
URL'deki istek ve yanıtı görmek için ağaçtaki nodelardan herhangi birini seçebilirsiniz.


## Sağ tık menüsü ##

Node'a sağ tıkladığınızda bir menü oluşacaktır ve bu menüden şunları yapabilirsiniz:

### Saldırı ###

Saldırı menüsü şu alt menülerden oluşur:

#### Aktif tarama... ####

Bu, [Active Scan][] dialogunu çalıştıracaktır, buda active scan'i başlatmanızı sağlacaktır [başlangıç noktasıda][ba_lang_ noktas_da] sizin belirlediğiniz olacaktır.


#### Örümcek... ####

Bu, [Örümcek][r_mcek] dialogunu başlatacaktır, buda belirlediğiniz bir noktaya göre örümceği başlatacaktır [örümcek][r_mcek 1] seçtiğiniz talebi başlangıç noktası alarak.


### İçeriğe dahil et ###

Bu menü, seçtiğiniz node'ları ve bunların astlarını içeriğe eklemenizi [sağlar][sa_lar].
Ayrıca, yeni bir içerik oluşturma seçeneğiniz vardır.
The [Session Contexts][] dialogu gösterilecektir buradan daha fazla değişiklik yapabilirsiniz.

### İçeriği Dışarıda Tut ###

Bu menü, seçilen nodeların ve onların astlarının, seçilmiş tüm içerikten dışarıda kalmasını sağlar [içerik][sa_lar].
The [Session Contexts][] dialogu gösterilecektir buradan daha fazla değişiklik yapabilirsiniz.

### İçerik olarak işaretle ###

Bu menü, bir sonraki gösterilen içeriklerden hepsi için [bir alt kategoriye][sa_lar] sahiptir:

#### *Context name* Form tabanlı kimlik doğrulama otuurm açma isteği ####

Bu belirtilen node, belirtilen içerik için bir oturum açma isteği olarak tanımlar.
Böyle bir bağlamda belirlenmiş yanlızca bir node'a sahip olabilirsiniz.
Session Context Authentication [Ekranı, değişiklik yapmanız için][Ekran_ de_i_iklik yapman_z i_in] gösterilecektir.

#### *Context name* Veri odaklı node ####

Bu, seçilen node'u [Veri yönelik içerik][Veri y_nelik i_erik] olarak tanımlar.
Session Context Structe [Ekranı, daha fazla değişiklik yapabilmeniz için][Ekran_ daha fazla de_i_iklik yapabilmeniz i_in] gösterilecektir.

### Dışında tut ###

Bu menü, aşağıdaki alt menülere sahiptir:

#### Proxy ####

Bu, seçilen node'ları proxyden ayıracaktır. Bunlar hala ZAP sayesinde sağlanacaktır ama başka bir sekmede görünmeyecektir.
Bu, test ettiğiniz sistemle alakalı olmadığını bildiğiniz URL'leri yoksaymak için kullanılabilir.
Bu node'lar Session Properties dialog kullanılarak [Içeriğe eklenebilir][I_eri_e eklenebilir] pencere

#### Tarayıcı ####

Bu seçili node'ların etkin olarak taranmasını engeller.
Node'lar , Sessıon Properties dialog kullanılarak [Tekrar eklenebilir][I_eri_e eklenebilir] diyalog

#### Örümcek ####

Bu, seçili node'ların örümceklenmesini engeller.
Node'lar Session Property dialog kullanılarak [Tekrar dahil edilebilir][I_eri_e eklenebilir] diyalog

### Kaldır ###

Bu node'u ve onun tüm çocuklarını ZAP üzerinden kaldırır.
Bununla birlikte, bunlar tekrardan eklenebilir, bunu engellemek için 'Dışında bırak' menülerini kullanın.

### Kırılma... ###

Bu yeni bir pencere açarak [kırılma noktasını Url olarak ayarlamanızı sağlar][k_r_lma noktas_n_ Url olarak ayarlaman_z_ sa_lar] o URL ile.
Kesme noktası, düzenli bir ifade yoluyla tanımlanır. Eğer bununla eşleşen bir URL ' yi ziyaret ederseniz ifade o zaman ZAP onu durdurur ve talebinizi ve/veya yanıtınızın ikisini de değiştirmenize izin verir.

### Bu node için uyarılar ###

Eğer seçili URL, onunla ilgili olan bir alarma sahipse [bu][] menu altında listelenir.
Bu alarmlardan birini seçme, bunların gösterilmesine sebep olacaktır.

### Tekrar gönder... ###

Bu şunu açar [Diyaloğu tekrar gönder][Diyalo_u tekrar g_nder] yapmak istediğiniz değişiklikleri yaptıktan sonra talebi tekrar göndermenizi sağlar.

### Yeni Uyarı... ###

Bu şunu öne çıkaracak [Uyarı diyaloğu ekle][Uyar_ diyalo_u ekle] manuel olarak yeni bir... kaydetmenizi sağlar [uyarı][bu] bu talebe karşı.

### Geçmiş sekmesinde göster ###

Bu seçilmiş düğümü şurada gösterecektir [Geçmiş sekmesi][Ge_mi_ sekmesi].

### Tarayıcıda URL aç ###

Bu varsayılan tarayıcınızda seçilen node'un URL'sini açacak.

### Anti CSRF test formu oluştur ###

Bu CSRF sorunları testi için size verilecek oluşturulan bir formun bir URL'sini açacak.
Eğer API etkin ise ve eğer Java platformunuz üzerindeki browser'da URL'lerin açılmasını destekliyorsa bu sadece POST istekleri için etkinleştirilecektir.

### Site ağacını yenile ###

Ara sıra Site ağacı hatalı görüntülenebilir - bu seçenek onu yeniden düzenleyecek.

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Kullanıcı Arabirimine Genel bakış</a></td>
   <td>kullanıcı arabirimine genel bakış i&ccedil;in</td>
  </tr> 
 </tbody>
</table>


[Active Scan]: HelpUiDialogsAdvascan
[ba_lang_ noktas_da]: HelpStartConceptsAscan
[r_mcek]: HelpUiDialogsSpider
[r_mcek 1]: HelpStartConceptsSpider
[sa_lar]: HelpStartConceptsContexts
[Session Contexts]: HelpUiDialogsSessionContexts
[Ekran_ de_i_iklik yapman_z i_in]: HelpUiDialogsSessionContext-auth
[Veri y_nelik i_erik]: HelpStartConceptsDdc
[Ekran_ daha fazla de_i_iklik yapabilmeniz i_in]: HelpUiDialogsSessionContext-struct
[I_eri_e eklenebilir]: HelpUiDialogsSessionSessprop
[k_r_lma noktas_n_ Url olarak ayarlaman_z_ sa_lar]: HelpStartConceptsBreakpoints
[bu]: HelpStartConceptsAlerts
[Diyalo_u tekrar g_nder]: HelpUiDialogsResend
[Uyar_ diyalo_u ekle]: HelpUiDialogsAddalert
[Ge_mi_ sekmesi]: HelpUiTabsHistory