# Sürüm 1.3.1 #

Bu sürümde aşağıdaki değişiklikler yapıldı:

## Hata düzeltmleri: ##

### Sorun 97: Uygulamalar için Çalışma Dizini ###

### Sorun 98: Güncellemeleri kontrol etmeyi iptal etmek mümkün değil ###

### Sayı 100: Uyarılar sekmesinde 2 adet 'Yeniden Gönder...' sağ tıkla açılan pencereler var ###

### Sorun 104: Herhangi bir kökün CA sertifikası mevcutsa, uyarı penceresini görüntüle ###

### Sorun 110: İlk başlatıldığında kullanıcı dilini varsayılan olarak seçmek ###

### Sorun 112: Mac OS'de dil paketlerini uygulamak için bir yol sağlayın ###

### Sorun 121: Firefox 3'de oturum karşılaştırma raparu javascript bozuk ###

### Sayı 123: Eğer başka bir http eşdeğeri bulunuyorsa aktif tarama penceresinden yeni bir https sitesi seçilemez, ###

### Sorun 127: CSRF token özelliği fuzz'da çalışmıyor - kısmi düzeltme için yardım açıklaması eklendi ###

### Sayı 140: Ekran seçeneklerinde gelişmiş seçenekler yada pencere yöneticisi seçeneklerini bulunmamalı ###

### SSL bağlantılarının herhangi bir tarayıcıda kurulmasını engelleyen SSL hatası ###

## Bilinen hatalar: ##

### Mac OS X: Dinamik SSL ve Google Chrome ###

Şu anda Google Chrome'u kullanırken Dinamik SSL çalışmıyor. Bunun sebebi, Google Chrome ve Mac OS X Anahtarlığı'nda çözülmemiş bir problemin olmasıdır. OWASP ZAP'ın Kök CA'sını anahtarlığa içe aktarırken ve bir SSL web sitesi talep ederken, "Geçersiz sertifika" hata iletisi gösterilir.

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Tanıtım</a></td>
   <td>ZAP tanıtımı</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">S&uuml;r&uuml;mler</a></td>
   <td>s&uuml;r&uuml;mlerin tam seti</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Katkıda bulunanlar</a></td>
   <td>bu serbest bırakmayı sağlayan insan ve gruplar</td>
  </tr> 
 </tbody>
</table>