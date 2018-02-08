# Güncellemeler ekranı için Seçenek Denetimi #

Bu ekran ZAP'in başlatıldığında son sürümü kullanıp kullanmadığınızı kontrol etmesini, ve son sürüm ise ne yapar özelliğini yapılandırmanızı sağlar.

### Başlangıçta güncellemeleri kontrol et ###

Eğer seçiliyse, ZAP başlatıldığında tüm uygulamanın ve eklentilerin güncellemelerini otomatik olarak kontrol edecektir.
Bu kutuyu işaretlemeniz şiddetle tavsiye edilir.
Herhangi bir sebepten dolayı bunu yapmamayı seçerseniz o zaman güncellemeleri el ile sıkça kontrol etmelisiniz.
ZAPA sadece tek istekte bulunur, ve içinde ki bilgi şu anda kullandığınız mevcut sürüm olur.

### ZAP sürümlerini otomatik olarak indir ###

Eğer seçilirse, ZAP otomatik olarak yeni ZAP sürümleri kullanılabilir olduğunda onları indirir ve yüklemenizi ister.

### Yüklü olan eklentiler için güncellemeleri otomatik olarak yükle ###

Eğer seçiliyse, ZAP yüklü olan eklentilerin güncellemelerini otomatik olarak indirir ve kurar.

### Yüklü olan tarayıcı kuralları güncellemelerini otomatik olarak yükle ###

Eğer seçiliyse, ZAP yüklü olan tarayıcı kuralları güncellemelerini otomatik olarak indirir ve yükler.
Bunlar yüklü eklentiler setinin bir alt kümesidir.

### Yeni sürüm kalite eklentilerini bildirin ###

Eğer seçilirse, herhangi bir eklenti ne zaman yayın kalitesine yükseltilirse ZAP sizi bilgilendirecek.
Bu eklentiler tamamen test edilecek ve gözden geçirilecek ve onların en yüksek kalitede olduğundan emin olabilirsin.

### Yeni beta kalitesi eklentilerini bildirin ###

Eğer seçilirse, herhangi bir eklenti ne zaman ikinci derece kaliteye yükseltilirse ZAP sizi bilgilendirecek.
Bu eklentiler tamamen test edilecek, gözden geçirilecek ve uygun bir kalitede olduğu ve amaca neredeyse tamamen uygun olduğu kabul edilecek.
Ancak tamamlanmamış olabilirler ya da daha fazla test yapılması gerekebilir.
ZAP ile varsayılan olarak dahil edilmiş olan bazı eklentiler hala beta seviyesindedir.

### Yeni alfa kalitesi eklentileri bildirin ###

Eğer seçilirse, herhangi bir eklenti ne zaman birinci derece kaliteye yükseltilirse ZAP sizi bilgilendirecek.
Bu eklentiler gözden geçirilecek ancak bunlar genel anlamda gelişimin erken döneminde.
Tamamlanmamış olabilir, önemli problemler içerebilir veya denge problemlerine yol açabilirler.

### Eklenti dizinleri ###

ZAP şuradan bütün eklentileri yükleyecek [varsayılan `eklenti` dizinleri][varsay_lan _eklenti_ dizinleri].
Ayrıca buraya ekleyerek ihtiyaç duyduğunuz kadar ek eklenti dizini ekleyebilirsiniz.
Bir makinede birden fazla ZAP örneği açıkken bu çok işinize yarayabilir, örnek olarak CI ortamı.
Daha sonra yeni ya da güncellenmiş eklentileri bir kere indirebilir ve çabucak birden fazla örnek arasında paylaşabilirsiniz.
Paylaşılan dizinlere indirilen eklentiler, eklentiyi gerçekten indiren örnek dışında, yalnızca çalışmakta olanlara değil, yeni ZAP örneklerinede eklenecektir.

### İndirme dizini ###

Bu ZAP'ın yeni veya güncellenmiş eklentileri indireceği dizindir.
Varsayılan olarak yerel dizin olacaktır, fakat bu ZAP örneği yazılabileceği sürece paylaşılan dizinlerden bir tanesini seçebilirsiniz.
Bunlar tamamen indirildikten sonra ZAP sadece eklentileri kaylaşılan hedefe taşıyacaktır bu yüzden diğer ZAP oluşumları tamamlanmamış eklentileri yüklemeyi denemez.

## Ayrıca Bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Kullanıcı Aray&uuml;z&uuml;ne Genel Bakış</a></td>
   <td>bir kullanıcı aray&uuml;z&uuml;ne genel bakış i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsOptionsOptions" rel="nofollow">Se&ccedil;enekler penceresi</a></td>
   <td>diğer se&ccedil;enekler diyalog ekranlarının ayrıntıları i&ccedil;in</td>
  </tr> 
 </tbody>
</table>


[varsay_lan _eklenti_ dizinleri]: HelpStartConceptsAddons