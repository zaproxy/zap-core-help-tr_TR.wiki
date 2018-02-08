# Proxy'leri yapılandırma #

Tarayıcınızı, ZAP sunucusu olarak kullanacak şekilde yapılandırmanız gerekecektir.
Varsayılan olarak ZAP, Port of '8080' ve 'localhost' adresini kullanır, bunlar [Seçenekler Yerel Sunucular ekranı][Se_enekler Yerel Sunucular ekran] aracılığıyla değiştirilebilir. En sık kullanılan tarayıcıların en son sürümleri için talimatlar:

### Chrome (Windows'ta) ###

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşuna basın</td>
   <td> 'Google Chrome 'u &ouml;zelleştirme ve denetleme' tuşu (sağ &uuml;st)</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> 'Se&ccedil;enekler..' men&uuml; &ouml;ğesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşuna basın</td>
   <td> 'vekil sunucu ayarlarını değiştir' tuşu</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşuna basın</td>
   <td> 'LAN Ayarları' tuşu</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Takip et</td>
   <td> 'Windows LAN Ayarları' aşağıdaki b&ouml;l&uuml;m</td>
  </tr> 
 </tbody>
</table>

### Firefox (Windows'ta) ###

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> 'Ara&ccedil;lar' men&uuml;s&uuml; </td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> 'Se&ccedil;enekler..' men&uuml;s&uuml; &ouml;ğesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşuna basın</td>
   <td> 'Gelişmiş' tuşu</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> 'Ağ' sekmesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşuna basın</td>
   <td> 'Ayarlar...' d&uuml;ğmesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> 'Manuel proxy yapılandırması' radyo d&uuml;ğmesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Girin</td>
   <td> Yapılandırdığınız 'Adres' adresinin 'HTTP Proxy:' alanına girin. <a href="HelpUiDialogsOptionsLocalproxy" rel="nofollow">Se&ccedil;enekler Yerel Proksiler ekranı</a></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Girin</td>
   <td> 'HTTP Proxy' alanının sağındaki 'Port' alanı, yapılandırdığınız 'Port' <a href="HelpUiDialogsOptionsLocalproxy" rel="nofollow">Se&ccedil;enekler Yerel Proksiler ekranı</a></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşa basın</td>
   <td> Bağlantı Ayarı 'OK' d&uuml;ğmesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşa basın</td>
   <td> Se&ccedil;enekler 'Tamam' d&uuml;ğmesi</td>
  </tr> 
 </tbody>
</table>

### Firefox (Linux'ta) ###

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td>'D&uuml;zenle' men&uuml;s&uuml;</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td>'Tercihler' men&uuml; &ouml;ğesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Takip et</td>
   <td>yukarıdaki talimatlar 'Gelişmiş' d&uuml;ğmesinden</td>
  </tr> 
 </tbody>
</table>

### Firefox (OS X'de) ###

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> 'Firefox' men&uuml;s&uuml; </td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> 'Tercihler...' men&uuml; &ouml;ğesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşa basın</td>
   <td> 'Gelişmiş' d&uuml;ğmesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Takip et</td>
   <td> yukarıdaki talimatlar 'Gelişmiş' d&uuml;ğmesinden</td>
  </tr> 
 </tbody>
</table>

### Internet Explorer 7 ve 8 ###

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> 'Ara&ccedil;lar' men&uuml;s&uuml; </td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> 'İnternet Se&ccedil;enekleri' men&uuml; &ouml;ğesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> 'Bağlantılar' sekmesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşuna basın</td>
   <td> 'LAN Ayarları' d&uuml;ğmesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Takip et</td>
   <td> 'Windows LAN Ayarları' b&ouml;l&uuml;m&uuml;</td>
  </tr> 
 </tbody>
</table>

### Opera ###

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> Sol &uuml;st k&ouml;şedeki 'Men&uuml;'</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> 'Ayarlar' men&uuml; &ouml;ğesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> 'Tercihler' men&uuml; &ouml;ğesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> 'Gelişmiş sekme</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> Sol listedeki 'Ağ' &ouml;ğesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşuna basın</td>
   <td> 'Vekil Sunucuları' tuşu</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> 'HTTP' kontrol kutusu</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Girin</td>
   <td> 'HTTP'nin 'adres' alanında yapılandırdığımız <a href="HelpUiDialogsOptionsLocalproxy" rel="nofollow">Options Local Proxies ekranı</a></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Girin</td>
   <td> HTTP 'Port' alanında yapılandırdığınız 'Port' <a href="HelpUiDialogsOptionsLocalproxy" rel="nofollow">Se&ccedil;enekler Yerel Proksiler ekranı</a></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşuna basın</td>
   <td> Vekil sunucuları 'OK' tuşu</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşuna basın</td>
   <td> Tercihler 'OK' tuşu</td>
  </tr> 
 </tbody>
</table>

### (OS X'te bulunan) Safari ###

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşuna basın</td>
   <td> Sağ &uuml;st k&ouml;şedeki 'Safari ayarları' d&uuml;ğmesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> 'Tercihler' men&uuml; &ouml;ğesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> 'Gelişmiş' sekme</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşuna basın</td>
   <td> 'Vekil sunucular' etiketinin hemen yanındaki 'Ayarları Değiştir' tuşuna tıklayın</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Takip et</td>
   <td> Aşağıdaki 'OS X Sistem Proxy ayarları' b&ouml;l&uuml;m&uuml;</td>
  </tr> 
 </tbody>
</table>

### Safari (Windows'ta) ###

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşuna basın</td>
   <td> Sağ &uuml;st k&ouml;şedeki 'Genel Safari ayarlarının bir men&uuml;s&uuml;n&uuml; g&ouml;r&uuml;nt&uuml;le' d&uuml;ğmesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> 'Tercihler' men&uuml; &ouml;ğesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> 'Gelişmiş' sekme</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşuna basın</td>
   <td> 'Vekil sunucular' etiketinin yanındaki 'Ayarları Değiştir' tuşuna tıklayın</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşuna basın</td>
   <td> 'Lan Ayarları' tuşu</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Takip et</td>
   <td> 'Windows LAN Ayarları' b&ouml;l&uuml;m&uuml;</td>
  </tr> 
 </tbody>
</table>

### OS X Sistem Proxy ayarları ###

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> 'Web Proxy (HTTP)</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Girin</td>
   <td> <a href="HelpUiDialogsOptionsLocalproxy" rel="nofollow">Se&ccedil;enekler Yerel Vekil Sunucular ekranı</a> i&ccedil;indeki 'Adres:' alanında yapılandırdığınız 'Adres'</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Girin</td>
   <td> 'Port' alanında yapılandırdığınız 'Port' <a href="HelpUiDialogsOptionsLocalproxy" rel="nofollow">Se&ccedil;enekler Yerel Proksiler ekranı</a></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşuna basın</td>
   <td> Vekil sunucular Ayarı 'OK' tuşu</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşuna basın</td>
   <td> Ağ Se&ccedil;enekleri 'Uygula' tuşu</td>
  </tr> 
 </tbody>
</table>

### Windows LAN Ayarları ###

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Se&ccedil;in</td>
   <td> 'LAN 'ınız i&ccedil;in bir proxy sunucusunu kullanın' onay kutusu</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Girin</td>
   <td> 'Adres:' alanını <a href="HelpUiDialogsOptionsLocalproxy" rel="nofollow">Options Local Proxies screen</a> ekranında yapılandırmış olduğunuz 'adres' alanına girin</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Girin</td>
   <td> 'Port' kısmı sizin konfig&uuml;re ettiğiniz 'Port' <a href="HelpUiDialogsOptionsLocalproxy" rel="nofollow">Options Local Proxies screen</a></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşuna basın</td>
   <td> Yerel B&ouml;lge Ağı (LAN) Ayarı 'Tamam' butonu</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tuşuna basın</td>
   <td> İnternet Se&ccedil;enekleri 'OK' tuşu</td>
  </tr> 
 </tbody>
</table>

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartStart" rel="nofollow">Başlarken</a></td>
   <td>ZAP' ı kullanmaya başlamanın ayrıntıları i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Giriş</a></td>
   <td>ZAP'a giriş</td>
  </tr> 
 </tbody>
</table>


[Se_enekler Yerel Sunucular ekran]: HelpUiDialogsOptionsLocalproxy