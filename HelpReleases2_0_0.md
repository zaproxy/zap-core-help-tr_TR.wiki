# Sürüm 2.0.0 #

Bu sürümde aşağıdaki değişiklikler yapıldı:

## Önemli değişiklikler: ##

### Entegre eklentiler piyasası ###

ZAP, tüm ZAP içeriklerine tam erişime sahip eklentilerle genişletilebilir. Herkes eklenti yazabilir ve bunları ZAP Eklenti Marketplace'e yükleyebilir (tamam, zap-uzantıları adı verilen bir Google kod projesi, ancak fikri anladınız).
Daha da önemlisi, artık bu eklentileri ZAP içinden tarayabilir, indirebilir ve yükleyebilirsiniz. Çoğu eklenti dinamik olarak yüklenebilir (ve kaldırılabilir), böylece yeniden başlatmanız gerekmez.
Güncellemelerden haberdar edilmeyi seçebilirsiniz, hatta otomatik olarak güncelleme de yapılabilir. Tarama kuralları şimdi eklenti olarak uygulandığından, en son çıkan kuralları yayınlandıkları anda alabilirsiniz.

### 'standart' örümcek için bir yedek ###

'Eski' Örümcek yaşını gösteriyordu, bu yüzden tamamen yeniden yazıldı ve şimdi eskisinden çok daha hızlı ve daha kapsamlı. Bu, halen bulabileceği herhangi bir bağlantı için HTML kodunu analiz eden 'geleneksel' bir örümcek.

### Yeni bir 'Ajax' örümceği ###

'Geleneksel' tarama örümceğine ek olarak, JavaScript'i yoğun şekilde kullanan uygulamalarda daha etkili olan bir Ajax tarama örümceği ekledik. Bu, bir tarayıcıyı (Selenyum kullanarak) yönlendiren Crawljax projesini kullanır ve böylece, bir uygulamanın ürettiği, hatta istemci tarafında üretilen tüm bağlantıları yakalayabilir.

### Web Soketi desteği ###

ZAP şimdi WebSocket'i destekliyor, bu nedenle ZAP, tarayıcınıza gelen ve gönderen tüm WebSocket iletilerini görebiliyor. HTTP tabanlı mesajlarda olduğu gibi, ZAP da WebSocket mesajlarını engelleyebilir ve onları anında değiştirmenize izin verir.
Ayrıca, ZAP'a dahil olan projelerden JBroFuzz ve fuzzdb'de olduğu gibi tüm bulanık yükleri, WebSocket mesajları olarak kullanabilirsiniz. Ve elbette kendi bulanık dosyalarınızı kolayca ekleyebilirsiniz.

### Hızlı Başlangıç sekmesi ###

Şimdi göreceğiniz ilk ana sekme, bir URL yazmak ve tek bir tıklamayla taramanıza izin veren bir 'Hızlı Başlangıç' sekmesidir.
Bu, uygulama güvenliği konusunda yeni kişiler için ideal bir başlangıç noktasıdır, ancak uzmanlar bunu dikkat dağıtıcı buluyorsa kolayca kaldırabilir.

### Oturum bilinci ###

ZAP şimdi oturum bilinci oluşturuyor, böylece ZAP birden fazla oturumu tanıyor ve takip edebiliyor. Bu, Yeni oturumlar oluşturmanıza, aralarında geçiş yapmanıza ve Örümcek ve Aktif Tarayıcı gibi diğer tüm bileşenler için geçerli olmasına olanak tanır.

### Kullanıcı tanımlı içerikler ###

Artık, bir uygulamayı oluşturan 'bağlamlar' ile ilişkili URL setlerini istediğiniz sayıda tanımlayabilirsiniz. Daha sonra, örneğin Örümcek veya Aktif Tarayıcıyı kullanarak tüm URL'leri bir bağlamda hedefleyebilirsiniz. Bağlamları alanınıza ekleyebilir ve kimlik doğrulama gibi diğer bilgileri ilişkilendirebilirsiniz.

### Oturum kapsamı ###

Oturum kapsamı hangi bağlamlarla ilgilendiğinizi istediğiniz zaman belirlemenizi sağlar. Çeşitli sekmelerde gördüklerinizi yalnızca kapsamdaki URL'lerle sınırlayabilirsiniz ve Korumalı modu kullanarak rasgele olmayan URL'lere yanlışlıkla saldırıya mani olabilirsiniz.

### Farklı modlar ###

ZAP'ın şimdi desteklediği 3 mod:

 *  Güvenli, tehlike potansiyeli olan hiçbir işleme izin verilmez
 *  Koruma altında, URL'lerin alanında gerçekleştirebileceğiniz herhangi bir işlem
 *  Standart, herhangi bir URL'ye herşeyi yapabilirsiniz

### Kimlik doğrulama işlemi ###

Artık, kimlik doğrulama ayrıntılarını herhangi bir bağlamla ilişkilendirebilirsiniz; bu, ZAP'ın, oturumunuzdan çıkıp çıkmadığınızı ve ne zaman otomatik olarak tekrar oturum açtığınızı algılama gibi işlemleri yapmasına izin verir. Bu özellikle güvenlik regresyon testlerinde API aracılığıyla kullanıldığında yararlıdır.

### Daha fazla API desteği ###

REST API, ZAP'ın sağladığı işlevselliğe çok daha fazla erişmenizi sağlayacak şekilde önemli ölçüde genişletildi.

### İnce taneli tarama kontrolleri ###

Aktif tarama kuralları artık güçlerini (gerçekleştirdikleri saldırıların sayısı) ve potansiyel sorunları bildirdikleri eşiğin ayarlanması için ayarlanabilir.

### Yeni ve gelişmiş aktif ve pasif tarama kuralları ###

ZAP 2.0.0'ı çalıştıran sonuçlarımızı wavsep'e (bildiğimiz en kapsamlı açık kaynak değerlendirme projesi) karşı ZAP wiki'ye yükledik: https://github.com/zaproxy/zaproxy/wiki/Testing TODO ;)

## Değişikliklerin tam listesi: ##

### Sorun 43: Filtreleme için kapsam seçeneği ###

### Sorun 163: Aktif tarayıcı DVWA'ya karşı başarısız \[yüksek; yanlış pozitifler/doğru negatifler, oranı\] ###

### Sorun 175: Daha iyi kabakuvvet sözlüğü ###

### Sorun 240: Bulanıklaştırma işlemi doğru şekilde gerçekleşmediği halde SocketException. ###

### Sorun 278: Bazı platformlarda ExtendeKeyUsage uzantısı nedeniyle Dinamik SSL için Kök CA Sertifikası geçersiz oluyor ###

### Sayı 281: Uyarı sınıfındaki JSON bağlılığı ###

### Sorun 299: Özellik isteği: Örümcek çalışırken bulunan URI sayısını göster ###

### Sorun 305: TODO ve FIXME gibi şüpheli yorumlar için pasif tarayıcı kuralı ###

### Sayı 326: Manuel isteğin yanıt süresi ve toplamdaki uzunluğu ###

### Sorun 330: robots.txt ayrıştırma ###

### Sorun 332: Modlar için destek ###

### Sayı 333: Her şeyi tarayabilmek için örümcek - ekle seçeneği ###

### Sayı 335: Web Yuvaları - Modlar ve Kapsam için destek ekleyin ###

### Sayı 342: HttpSenderListener eklemek ###

### Sorun 350: Kimlik doğrulama yönetimi ###

### Sorun 354: Gösterilmeyen Fuzzer saldırı dizeleri ###

### Sayı 356: CSRF test formu yaratma ###

### Sorun 358: "XFO Başlığı Kurulmadı" çözümündeki yazı tipi ###

### Sayı 360: kaba kuvvet uygulayan alt dizinler ###

### Sorun 361: HttpRequestHeader üzerindeki getHostPort, HTTPS CONNECT istekleri için yanlış bağlantı noktasını döndürüyor ###

### Sayı 370: API - daha iyi hata işlemek için oturum kaydını kaydetme ###

### Sayı 374: API - oturum senkronizasyonunu kaydet yada durumu destekle ###

### Sayı 376: Kimlik doğrulaması için sağlanan şifrelerin maskelenmesi ###

### Sorun 385: İçerik desteği ###

### Sayı 386: API Web UI - izlemelerle birlikteki destek parametreleri ###

### Sorun 388: Kullanıcıya, hangi teknolojilerin bir bağlam için geçerli olduğunu belirtmesine izin ver ###

### Sorun 390: Tarama-Ekle seçeneği tüm tarama içeriği içinde ###

### Sorun 391: ZAP Performans iyileştirmeleri ###

### Sorun 393: Menüden daha fazla online bağlantı ###

### Sayı 397: Haftalık yapıları destekleyin ###

### Sorun 400: Yeni bir CA sertifikası üretmek, her zaman aynı seri numarasıyla sertifika üretiyor ###

### Sorun 401: (yeni) Örümcek, API aracılığıyla başlatıldığında, hariç tutma ###

### Sorun 402: GUI/Grafik Ara Yüzü etiketleri Linux'ta düzgün görüntülenmiyor (dil Polonya dili olarak ayarlandığında) ###

### Sayı 403: API aracılığıyla yansımaları kullanarak seçenekleri ayarlama ###

### Sorun 404: Dil Farsça seçildiğinde etiketler düzgün görüntülenmiyor ###

### Sorun 406: Parametrelerin ziyaret edilen URL'ler üzerindeki etkisini kontrol etmek için Örümceğe seçenek ekle ###

### Sayı 410: tırnak işaretleriyle çevrelenmiş karakter seti ###

### Sorun 411: Proxy bağlantı noktasının komut satırında belirtilmesine izin ver ###

### Sorun 417: Daemon modunda ExtensionHttpSessions'da IndexOutOfBoundsException ###

### Sayı 419: Kavanoz yükleme kodunu tekrardan yapılandırma ###

### Sayı 420: API - kesin oturum imkanlarını destekleme ###

### Sorun 421: Kapatma sırasında etkin tarama iş parçalarını temizce kapatma ###

### Sorun 422: zap.sh'de exec kullanın, bu sayede yeni bir işlem dağılmaz ###

### Sorun 423: Aktif tarayıcı ve örümcek çalışırken ZAP kapanırsa, kilitlenebilirler ###

### Sorun 424: Oturum açıldığı sıradaki Web yuvalarındaki istisnalar ###

### Sorun 425: Hızlı başlama sekmesi ekle ###

### Sayı 428: ZAP piyasa desteği ###

### Sorun 429: API üzerinden Aktif Tarama URL'si sadece belirtilen URL'den daha fazlasını tarıyor ###

### Sorun 433: API: zorunlu parametreleri ve isteğe bağlı açıklamaları tanıtım ###

### Sorun 435: Aktif tarama uyarıları, oturumu kaydettikten sonra "kaybolabilir" ###

### Sayı 436: API üzerinden oturum kaydetme veya kapatmanın kilitlenmesi ###

### Sayı 438: API geliştirmeleri ###

### Sorun 441: Daemon modunda iken birçok yerde yanlışlıkla başlatılmış görünümü ###

### Sayı 443: "Hiçbiri. Yalnızca Uyarı" olarak listelenen, "HTML gönderme formunda Anti-CSRF belirteci bulunamadı" ###

### Sorun 446: Bir PKCS \# 11 sağlayıcı zaten kayıtlıysa, kayıtlı bir PKCS \# 11 sağlayıcısının KeyStore'u alınmıyor ###

### Sayı 447: Uyarılar görüntülenirken gerçekleşen vurgulama saldırısı ###

### Sorun 448: Brute Force ext'i Zorunlu olarak yeniden adlandırın Gözatın ve URL'leri ağaca ekleyin ###

### Sorun 449: "Seçenekler" diyalogundaki "Uzantılar" paneli için yardım sayfası eksik ###

### Sorun 451: Güncellemelerin elle denetlenmesi en yeni haftalık güncellemelerde düzgün çalışmıyor ###

### Sayı 453: Eklentilerin dinamik olarak yüklenmesi ve boşaltılması ###

### Sorun 455: fuzzbd' yi yeni bir eklentiye bölme ###

### Sorun 456: Sistemin kasıtlı bozulmalarını idare eden ağ oturumu ###

### Sorun 457: Arama Sekmesi ok tuşu yardımı ###

### Sayı 459: Aktif tarayıcı kilitlemesi ###

### Sayı 460: Tarama ilerleme durumu için iletişim kutusu ekleme ###

### Sayı 461: Hızlı Başlangıç eklentisi için yardım dosyası ekleme ###

### Sorun 462: Gözden Geçirme: Yama / Gözden Geçirme: TLS etkin SSLSocketFactory ve varsayılan Cipher seçenekleri ###

### Sayı 466: Bağlantı Noktası Tarama uzantısını ZAP uzantıları projesine taşıma ###

### Sayı 468: SQL Enjeksiyon kuralını 'serbest' durumuna yükselt ###

### Sorun 469: API aracılığıyla anti csrf belirtecinin eklenmesine ve kaldırılmasına izin ver ###

### Sayı 471: BeanSell uzantısını ZAP uzantıları projesine doğru taşıma ###

### Sayı 472: Örümcek, hayalet modundayken kullanıcı arayüzüne erişiyor ###

### Sorun 473: Eklentilerin mesaj panellerine eklenen görünümleri/bileşenleri kaldırmasına izin ver ###

### Sorun 474: Sürüm durumu için hızlı başlangıcı teşvik edin ###

### Sorun 478: ZAP'ın yönettiği çerezleri tek bir Çerez isteği başlığında göndermeyi ve bunu varsayılan olarak ayarlamaya izin ver ###

## Ayrıca bakını ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Giriş</a></td>
   <td>ZAP tanıtımı</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">S&uuml;r&uuml;mler</a></td>
   <td>s&uuml;r&uuml;mlerin tam listesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Katkıda bulunanlar</a></td>
   <td>bu s&uuml;r&uuml;m&uuml; m&uuml;mk&uuml;n kılan insanlar ve gruplar</td>
  </tr> 
 </tbody>
</table>