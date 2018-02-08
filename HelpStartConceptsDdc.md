# Veri Güdümlü İçerik #

Veri güdümlü içerik veri ifade eden URL yollarını tanımlayan [Yapısal Düzenleyici][Yap_sal D_zenleyici]'nin türüdür.


'Geleneksel' web uygulamalarında, uygulamanın yapısı genellikle URL yolları ile tanımlanır ve veriler URL parametrelerinde ve POST verisi içinde yer alır.
URL 'ler gibi:

 *  https://www.örneğin.com/app/aaa?ddd=eee
 *  https://www.örneğin.com/app/aaa?ddd=fff
 *  https://www.örneğin.com/app/bbb?ddd=eee

içinde gösterilir [Siteler sekmesi][] iki 'ağ' Ağaçtaki düğümler olarak:

 *  Siteler
    
     *  https://www.örneğin.com
        
         *  uygulama
            
             *  GET:aaa(ddd)
             *  GET:bbb(ddd)

Siteler ağacı ZAP'ın uygulama yapısının anlamını yansıttığı için önemlidir.
Eğer yapının iyi bir temsili yoksa ZAP uygulamaya etkin bir biçimde saldırması mümkün değildir.

Bazı uygulamalar URL yollarında veri içerir.
Örneğin:

 *  https://www.example.com/app/company1/aaa?ddd=eee
 *  https://www.example.com/app/company2/aaa?ddd=fff
 *  https://www.example.com/app/company3/aaa?ddd=ggg

Bu 3 URL aynı sayfayı temsil etmektedir ama farklı verilerle, ancak varsayılan olarak ZAP onları üç ayrı düğüm olarak temsil edecektir:

 *  Siteler
    
     *  https://www.örneğin.com
        
         *  uygulama
            
             *  şirket1
                
                 *  GET:aaa(ddd)
             *  şirket2
                
                 *  GET:aaa(ddd)
             *  şirket3
                
                 *  GET:aaa(ddd)

Bu bir problem çünkü sadece onlardan birine saldırması gerektiği zaman ZAP şimdi 3 sayfaya birden saldıracak.
Bu durumda 3 defa aynı sayfaya saldırması büyük bir problem değil, ama eğer yüzlerce yada binlerce varsa gibi sayfalar, uygulamayı taramak için gereken süreyi önemli ölçüde artıracaktır.

ZAP terimlerinde 'şirket' düğümleri 'veri odaklı içerik''tir - Uygulama yapısının bir bölümünü temsil etmek yerine veri içeren URL yolu öğeleri.
Veri odaklı içeriği, uygulamayı ekleyerek tanımlayabilirsiniz [İçerik][erik] ve daha sonra onları yapılandırma [Siteler sekmesi][] 'İçerik olarak İşaretle > *İçerik Adı* Veriye dayalı ağ' sağ tık menü öğesi
Bunu tamamladığınız anda, sayfa düğüm 1 olarak doğru bir şekilde gösterilecektir:

 *  Siteler
    
     *  https://www.örneğin.com
        
         *  uygulama
            
             *  «kuruluş»
                
                 *  GET:aaa(ddd)

Karakterler « ve » bu 'özel' bir düğüm ve düğüm adı (Bu durumda 'şirket') sizin tarafınızdan bu düğümü temsil eder belirtmek için ayarlanabilir belirtmek için kullanılır.

## Üzerinden erişildi ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsSites" rel="nofollow">Siteler sekmesi</a></td>
   <td>'Bağlam olarak bayrakla' - &gt;<i>Bağlam Adı</i> Veri g&uuml;d&uuml;ml&uuml; node'un sağ tık men&uuml; &ouml;ğesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsHistory" rel="nofollow">Ge&ccedil;miş sekmesi</a></td>
   <td>'Bağlam olarak bayrakla' - &gt;<i>Bağlam Adı</i> Veri g&uuml;d&uuml;ml&uuml; node'un sağ tık men&uuml; &ouml;ğesi</td>
  </tr> 
 </tbody>
</table>

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiOverview" rel="nofollow">UI Genel Bakış</a></td>
   <td>kullanıcı ara y&uuml;z&uuml;ne genel bakış i&ccedil;in</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpStartConceptsConcepts" rel="nofollow">&Ouml;zellikler</a></td>
   <td>ZAP tarafından sağlanmaktadır</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpStartConceptsStructparams" rel="nofollow">Yapısal Parametreler</a></td>
   <td>kullanıcı verisi yerine uygulama yapısını temsil eden parametreleri belirleyen</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsSessionContext-struct" rel="nofollow">Oturum Bağlam Yapısı Ekranı</a></td>
  </tr> 
 </tbody>
</table>


[Yap_sal D_zenleyici]: HelpStartConceptsStructmods
[Siteler sekmesi]: HelpUiTabsSites
[erik]: HelpStartConceptsContexts