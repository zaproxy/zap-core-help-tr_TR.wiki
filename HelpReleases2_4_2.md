# Sürüm 2.4.2 #

Bu sürümde aşağıdaki değişiklikler yapıldı:

## Geliştirmeler: ##

 *  Sorun 1306 : Java 8'de Java PermSize komut satırı işareti kaldırıldı
 *  Sorun 1593: Ağ sekmesine otomatik kaydırma
 *  Sorun 1600 : 403 ve 404 sayfalarda X-Frame-Options uyarılarını rapor etmeme
 *  Sorun 1654 : httpSessions/createEmptySession daha önce ziyaret edilmeyen bir siteyi başlatmalıdır
 *  Sorun 1702 : Spider API 'sine "recurse" seçeneği ekleme
 *  Sorun 1715 : Mac OS X 'te komut satırından ZAP başlatıldığı zaman bağımsız değişken açılamıyor
 *  Sorun 1766 : API ile içeriği kaldır
 *  Sorun 1768 : Daha yeni bir kullanıcı aracısı kullanmak için güncelle
 *  Sorun 1778 : Pasif tarama AJAX spider istekleri
 *  Sorun 1790 : Arabellek taşması tarayıcısını Beta'dan Release'e taşı
 *  Sorun 1793 : Aktif tarama komut dizilerinin taramanın durdurulup durdurulmadığını kontrol etmesine izin vermek
 *  Sorun 1795 : GUI aracılığıyla JVM seçeneklerinin yapılandırılmasına izin vermek
 *  Sorun 1799 : Ufak Özellik İsteği : Spider iletişim kutusunun başlamasında URL'nin yapıştırılmasına izin ver.
 *  Sorun 1802 : Küçük Geliştirme: Aktif Duraklat Düğmesini bir Oynat düğmesiyle değiştirmek
 *  Sorun 1849 : İlgili sorunları raporlarda birleştirme seçeneği
 *  Sorun 1857: Güncellenen kütüphaneler
 *  Sorun 1865 : Maksimum db boyutunu artırın

## Düzeltilen hatalar: ##

 *  Sorun 1760 : Home dizini başlatılamadı! xml/config.xml (Böyle bir dosya ya da dizin yok)
 *  Sorun 1763 : Güncellemeler, otomatik kontrollerin yeni sürümlerini bildirmek için başarısız olur
 *  Sorun 1770 : Daemon modunda (bazı) kaynaklardaki API eylemlerini çağırırken istisnalar oluşur
 *  Sorun 1771 : OSX için çekirdekteki zap.sh'yi indirmek, kodu doğrudan ilgili java konumuna gömer
 *  Sorun 1772 : OS X 'de java sürüm yanlışları bulundu
 *  Sorun 1777 : "Active Scan" iletişim kutusu açtıktan sonra "null.policy yapılandırma kaynağı bulunamaz"
 *  Sorun 1781 : ZAP, OS X 'de "Unsupported option '-psn\_x\_xxxxxxx'" hatası veriyor
 *  Sorun 1784: Düzen içermeyen bir hedefle API üzerinden etkin tarama yaparken NullPointerException
 *  Sorun : Bağımlılıklar olmasa bile etkinleştirilmiş eklenti "aktif" taramayı "askıda" bırakır
 *  Sorun 1787 : Bağlam Spider tarafından seçilse bile kullanılmıyor
 *  Sorun 1788 : Tarama İşlem Bölmesi Değişimi Sınıflandırmayı Gerektirir
 *  Sorun 1789 : Zorla Gözat/AJAX Ağ mesajları Siteler sekmesine restore edilmedi
 *  Sorun 1792 : Rapor, daemon modunda oluşturulmadı
 *  Sorun 1798 : Saldırı Özelliğini Durdurmak ZAP'ı Kitler Mi?
 *  Sorun 1804 : XML harici öğelerinin varsayılan olarak işlenmesini devre dışı bırak
 *  Sorun 1805 : ZAP API, hataları istenen biçimde yanıtlayamayabilir
 *  Sorun 1858: Ağ bittikten sonra yanlış süreci rapor ediyor olabilir
 *  Sorun 1872 : Daemon modunda EDT'ye erişildi

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpIntro" rel="nofollow">Giriş</a></td>
   <td>ZAP'a giriş</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpReleasesReleases" rel="nofollow">S&uuml;r&uuml;mler</a></td>
   <td>B&uuml;t&uuml;n s&uuml;r&uuml;mler</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpCredits" rel="nofollow">Katkıda bulunanlar</a></td>
   <td>bu s&uuml;r&uuml;m&uuml; m&uuml;mk&uuml;n kılan insanlar ve gruplar</td>
  </tr> 
 </tbody>
</table>