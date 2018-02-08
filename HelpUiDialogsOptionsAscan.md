# Aktif Tarayıcı Ekran Ayarları #

Bu ekran şunu düzeltmenize izin verir [aktif tarama][] seçenekler:

### Eş zamanlı olarak taranan ana bilgisayarların sayısı ###

Aynı anda taranacak ana bilgisayar sayısının maksimum sayısı. Bunu arttırmak ZAP'ın çalıştığı bilgisayara ek yük yükleyebilir.

### Ana bilgisayar başına eş zamanlı taranan iş parçacığı ###

Tarayıcının ana bilgisayar başına kullanacağı iş parçacığı sayısı.
Konu sayısının artırılması taramayı hızlandıracaktır, ancak ZAP'ın çalıştığı bilgisayarda ve hedef bilgisayar üzerinde ilave yük bindirebilir.

### Listelenecek maks. sonuç ###

Aktif tarama sekmesinde gösterilecek sonuçların sayısı.
Fazla sayıda sonuç görüntüleme, bir taramanın süresini önemli ölçüde artırabilir.

### Maksimum kural süresi (dk, 0 ise sınırsız) ###

Herhangi bir kuralın birkaç dakika içinde başlayabileceği maksimum süre. Sıfır limitsiz demektir. Bu, aşırı zaman alan kuralları önlemek için kullanılabilir.

### Maksimum tarama süresi (dk, 0 ise sınırsız) ###

Taramanın maksimum tarama süresi dakika olarak. Sıfır limit yok demektir. Bu özellik taramanın belirlenen sürede tamamlanması için kullanılır.

### Tarama sırasındaki milisaniye cinsinden gecikme ###

Milisaniye olarak her istek arasındaki gecikme.
Bunu sıfırdan farklı bir değere ayarlamak, etkin bir tarama süresini artıracaktır, ancak hedef ana bilgisayara daha az yük bindirecektir.

### Tüm etkin tarama istekleri için başlığa eklenti kimliği ekleyin ###

Bu seçimle aktif tarama istenilen başlığı ekler `X-ZAP-Tarama_ID` hTTP isteklerini gönderen tarayıcı kimliğiyle birlikte.

### Anti CRSF tokenlerini yönet ###

Bu seçenek seçilirse, etkin tarayıcı otomatik olarak istekte bulunmaya çalışacaktır [anti CSRF][] gerektiği zaman belirtir.
Bunun deneysel fonsiyon olduğunu ve tarama sürecini yavaşlatacağına dikkat edin, çünkü anti CSRF belirteci isteklerinin aşama aşama uygulanmaması için yalnızca bir iş bölümü kullanılacaktır.

### Saldırı modunda, kapsam değiştirildiğinde düğümleri yeniden taramayı istersiniz ###

Saldırı'yı seçtiğinizde eğer bu seçenek seçilirse, [mod][] kapsamdaki düğümleri yeniden tarayıp taramayacağınızı seçmeniz istenir.
Seçenek seçilmemişse, aşağıdaki seçenekler düğümlerin yeniden taranıp taranmayacağını kontrol edecektir.

### Atak modunda, kapsam değiştirildiğinde daima düğümleri yeniden tara ###

Saldırı sırasında eğer bu seçenek seçilirse [mod][] kapsam değişirse kapsamdaki tüm düğümler yeniden taranır.
Büyük siteler için uzun sürebileceği için bu önerilmez.

### Varsayılan etkin tarama ilkesi ###

O [Tarama Yönetmeliği][Tarama Y_netmeli_i] bu, etkin bir tarama başlattığınızda varsayılan olarak kullanılır.

### Saldırı modu tarama yönetmeliği ###

O [Tarama Yönetmeliği][Tarama Y_netmeli_i] bu taramayı Saldırıda kullanır [mod][].

### Dakika olarak maksimum ilerleme grafiği ###

Tepki kodlarının dakika olarak maksimum listelenme zamanı [Tarama İlerlemesi diyaloğu][Tarama _lerlemesi diyalo_u].
Grafiği devre dışı bırakmak için bu seçenek sıfır dakikaya ayarlanmalıdır.

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiOverview" rel="nofollow">Aray&uuml;z Genel Bakışı</a></td>
   <td>kullanıcı aray&uuml;z&uuml;ne genel bakış i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsOptionsOptions" rel="nofollow">Se&ccedil;enek diyalogları</a></td>
   <td>diğer Se&ccedil;enekler diyalog ekranlarının detayları i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsOptionsAscan" rel="nofollow">Aktif Tarama se&ccedil;enekleri</a></td>
   <td></td>
  </tr> 
 </tbody>
</table>


[aktif tarama]: HelpStartConceptsAscan
[anti CSRF]: HelpStartConceptsAnticsrf
[mod]: HelpStartConceptsModes
[Tarama Y_netmeli_i]: HelpStartConceptsScanpolicy
[Tarama _lerlemesi diyalo_u]: HelpUiDialogsScanprogress