# Sürüm 2.4.1 #

Bu sürüm önemli güvenlik düzeltmelerini içeriyor - kullanıcıların en kısa sürede güncellemesi gerekmektedir.

Değişikliklerden biri, varsayılan olarak bir API anahtarı oluşturulduğu anlamına gelir; ZAP API'sini kullanan tüm uygulamaların bu anahtarı uygulayacak şekilde güncelleştirilmediği sürece başarısız olacağı demektir.
API Anahtarı bulunabilir [API seçenekleri ekranında][API se_enekleri ekran_nda]
Ayrıca bir seçenek gibi kullanarak komut satırından ayarlayabilirsiniz:

``````````
-config api.key=change-me-9203935709
``````````


Daha fazla ayrıntı için https://github.com/zaproxy/zaproxy/wiki/FAQapikey


Bu sürümde aşağıdaki değişiklikler yapıldı:

## Geliştirmeler: ##

 *  Sorun 321: Çoklu veritabanı desteği
 *  Sorun 1459: HTTP Gönderici alıcı kodu eklendi
 *  Sorun 1500 : Bouncy Castle kütüphanelerini güncelle
 *  Sorun 1566: Aktif taramanın rapor süreci geliştirildi
 *  Sorun 1573 : Tüm Ascan istekleri için header'da eklenti kimliğini yerleştirmek için seçenek ekle
 *  Sorun 1607: Test sürecini Uygulama arayüzü ile kayıt edememe
 *  Sorun 1621: AScan API - bir kullanıcı olarak taramaya izin verme
 *  Sorun 1625: Üst düzey düğümlerde tekli ve çoklu yapısal parametreleri destekleme
 *  Sorun 1653 : Ağaçlar için bağlam menüsü anahtarını destekleyin
 *  Sorun 1655 : Oturum İşaretçisini Http Oturumları sekmesinden panoya kopyalamak
 *  Sorun 1662 : Varsayılan Rails anti-CSRF belirteci parametresini eklemek
 *  Sorun 1664: Istemci sekmeleri otomatik kaydırma
 *  Sorun 1684: Uygulama arayüzü ile teknoloji ayarlanması yapılamaması
 *  Sorun 1688 : Python Client API ile owasp/zap2docker resim güncelleme
 *  Sorun 1690 : (Proxy) güven zincirindeki tüm sertifikalar için Bump anahtar çifti boyutunu 2048 yapın
 *  Sorun 1695 : SSL sertifikası imza algoritmasını "SHA-256 with RSA Encryption" 'a değiştir
 *  Sorun 1699 : ApiImplementors'un özel header'lar eklemesine izin ver
 *  Sorun 1715 : Mac OS X 'te komut satırından ZAP başlatıldoğı zaman bağımsız değişken açılamıyor
 *  Sorun 1728: JRE MacOS için 1.7u79 (CPU) güncellendi

## Düzeltilen hatalar: ##

 *  Sorun 444 : Eğer getCN()==null ise NPE, AliasCertificate.getName() fonksiyonunda garantiye alınır
 *  Sorun 1442 : Yukarı / Aşağı ok tuşları yansıtılırsa işlemin durmasıyla sonuçlanır
 *  Sorun 1473 : Spider meta etiketlerden ayıklanan URL'leri doğru şekilde işlemez
 *  Sorun 1497 : Spider yorumlardan bağlantı çıkarıyor ve yorumluyor - etkinlik talimat verildiği zaman öyle yapmıyor
 *  Sorun 1598 : Başlangıç senaryosunun FreeBSD desteğinin olmaması
 *  Sorun 1615: "Tümü" arama seçeneği çalışmıyor
 *  Sorun 1617 : ZAP 2.4.0 başsız makinedeki daemon modunda çalışırken HeadlessExceptions'u atar
 *  Sorun 1618 : Hedef Teknolojinin Onurlandırılmaması
 *  Sorun 1619 : Arama düzeni onaylanmamış olabilir
 *  Sorun 1624: ZAP 2.4.0 yüklenirken görülen hata
 *  Sorun 1626 : Yapısal parametreler, içerik dışa aktarıldığında ve API aracılığıyla kullanılamadığında kaydedilmez
 *  Sorun 1636 : Kullanıcılar (otomatik) ve Zorunlu Kullanıcı oturumdan yüklenmiyor
 *  Sorun 1647 : Zest Sonucundaki Yanlış Örnek
 *  Sorun 1674 : Ajax spider parametre almak için düşünülmüyor
 *  Sorun 1677 : Fuzzers OS X de genişletilemez
 *  Sorun 1694 : Dosya var olduğu halde "Error: setting file is missing. Program will exit." hatası
 *  Sorun 1698: API istisnalarından çıkış
 *  Sorun 1700 : Drop-Down 2.4.0 'da zorla gözatma listeleri eksik
 *  Sorun 1706: Uygulama arayüzü güvenlik seçenekleri eklendi
 *  Sorun 1708 : Bağlamın teknoloji ağacı senkronize edilemez
 *  Sorun 1709 : Uygulamalar başladıktan sonra (hemen) gösterilmez
 *  Sorun 1714 : PNH, kullanıcı tarafından despeklenmedikçe API anahtarını yansıtmamalıdır
 *  Sorun 1716 : CORS header'ının pnh'de kullanımını kısıtla
 *  Sorun 1720: JSONP uygulama arayüzü için daha fazla güvenlik seçeneği eklendi
 *  Sorun 1724 : HTML çıktısında API bileşen adlarının kurtulduğundan emin olmak
 *  Sorun 1735 : Geçersiz kılınmadığı sürece aktif tarama kapsamında kullanılmayan bağlayıcı teknolojiler

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpIntro" rel="nofollow">Tanıtım</a></td>
   <td>ZAP tanıtımı</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpReleasesReleases" rel="nofollow">S&uuml;r&uuml;mler</a></td>
   <td>s&uuml;r&uuml;mlerin tam seti</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpCredits" rel="nofollow">Katkıda bulunanlar</a></td>
   <td>serbest bırakmayı ger&ccedil;ekleştiren insanlar ve gruplar</td>
  </tr> 
 </tbody>
</table>


[API se_enekleri ekran_nda]: HelpUiDialogsOptionsApi