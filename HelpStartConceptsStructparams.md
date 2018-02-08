# Yapısal Parametreler #

Yapısal parametreler, kullanıcı verilerinin yerine uygulama yapısını temsil eden parametreleri tanımlayan bir [Yapısal Değiştirici][Yap_sal De_i_tirici] türüdür.


'Geleneksel' web uygulamalarında, uygulamanın yapısı genellikle URL yolları ile tanımlanır ve veriler URL parametrelerinde ve POST verisi içinde yer alır.
URL 'ler gibi:

 *  https://www.example.com/app/aaa?ddd=eee
 *  https://www.example.com/app/aaa?ddd=fff
 *  https://www.example.com/app/aaa?ddd=ggg

içinde sunulur [Siteler sekmesi][] ağaçtaki tek 'ağ' olarak:

 *  Siteler
    
     *  https://www.example.com
        
         *  uygulama
            
             *  GET:aaa(ddd)

ZAP'ın uygulama yapısının anlamını siteler ağacı yansıttığı için önemlidir.
Eğer yapının iyi bir temsili yoksa ZAP uygulamaya etkin bir biçimde saldırması mümkün değildir.

Mantıksal 'sayfa' gösterimi için 'tekli' sayfa uygulamalarında bir parametre kullanılır:

 *  https://www.example.com/app/aaa?page=p1&ddd=eee
 *  https://www.example.com/app/aaa?page=p2&ddd=fff
 *  https://www.example.com/app/aaa?page=p3&ddd=ggg

bu 3 URL farklı mantıksal sayfaları temsil eder, ancak varsayılan olarak ZAP onları bir düğüm olarak temsil edecektir:

 *  Siteler
    
     *  https://www.example.com
        
         *  uygulama
            
             *  GET:aaa(ddd,page)

Bu bir problem çünkü artık ZAP tüm uygulama işlevlerine saldırmayacak.

ZAP terimleri içinde 'sayfa' URL parametresi 'yapısal bir parametre' - uygulama yapısının bir bölümünü tanımlayan bir parametredir.
Yapısal parametreleri, uygulamayı ekleyerek tanımlayabilirsiniz [İçerik][erik] ve sonra onları yapılandırmayla [Oturum Bağlam Yapısı ekranı][Oturum Ba_lam Yap_s_ ekran].
Bunu tamamladığınız anda, sayfa düğümleri 3 olarak doğru bir şekilde gösterilecektir:

 *  Siteler
    
     *  https://www.örneğin.com
        
         *  uygulama
            
             *  aaa
                
                 *  GET:p1(ddd,page)
                 *  GET:p2(ddd,page)
                 *  GET:p3(ddd,page)

## Üzerinden erişildi ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsSessionContext-struct" rel="nofollow">İ&ccedil;erik Yapısı Oturumu ekranı</a></td>
  </tr> 
 </tbody>
</table>

## Ayrıca bakınız ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiOverview" rel="nofollow">Kullanıcı Aray&uuml;z&uuml;ne Genel Bakış</a></td>
   <td>kullanıcı aray&uuml;z&uuml; i&ccedil;in genel bir bakış</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpStartConceptsConcepts" rel="nofollow">&Ouml;zellikler</a></td>
   <td>ZAP tarafından sağlanmıştır</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpStartConceptsStructmods" rel="nofollow">Yapısal D&uuml;zenleyiciler</a></td>
   <td>ZAP'ın uygulamanın yapısını nasıl temsil ettiğini ayarlayan kontroller</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpStartConceptsDdc" rel="nofollow">Veri G&uuml;d&uuml;ml&uuml; İ&ccedil;erik</a></td>
   <td>veriyi temsil eden URL yollarını belirleyen</td>
  </tr> 
 </tbody>
</table>


[Yap_sal De_i_tirici]: HelpStartConceptsStructmods
[Siteler sekmesi]: HelpUiTabsSites
[erik]: HelpStartConceptsContexts
[Oturum Ba_lam Yap_s_ ekran]: HelpUiDialogsSessionContext-struct