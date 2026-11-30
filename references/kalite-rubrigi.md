# Ölçüt temelli kalite kontrolü — Rubric-based Evaluation

Her nihai metni kaynak bilgiler, hedef kitle ve kullanım alanına göre değerlendir. Puanı sezgisel bir beğeni notu olarak verme; her ölçüt için metinde gözlenebilir bir dayanak belirle. Bu editoryal kontrolü bağımsız veya otomatik test sonucu olarak sunma.

Önce düzenlenebilir metni, aynen korunacak öğelerden ayır. Mevcut arayüz adlarını, kodları, API yollarını, parametreleri, birimleri ve aynen aktarılması istenen alıntıları kaynakla karşılaştır; izin verilmedikçe değiştirme. Bu öğelerin içindeki özgün emir biçimini veya yazımı dil ve üslup hatası sayma. Çevrelerindeki yeni cümleleri normal ölçütlerle değerlendir. Düzenlenmesi istenen taslağın tırnak içinde olması tek başına koruma istisnası oluşturmaz.

## Puanlama

İlk yazım kontrolü sıralamasız anlatımdır. Tanıtım paragrafında kaynak özellikleri tek tek tekrar ediliyorsa ve dar kapsamlı bir istisna yoksa, diğer üslup puanları yüksek olsa da metin geçmez. Anlamı ve koşulları koruyan toplulaştırmayı, unsur adları ayrı ayrı yazılmadığı için doğruluk hatası sayma.

Her ölçüte 0–4 arasında tam sayı ver. Ağırlıklı toplamı `Σ(ağırlık × puan / 4)` formülüyle 100 üzerinden hesapla. Tüm ölçütleri uygula; kanalın ihtiyacına göre yorumla.

| Ölçüt | Ağırlık | 4 puanın koşulu | 2 puanın örneği | 0 puanın örneği |
| --- | ---: | --- | --- | --- |
| Doğruluk ve anlamın korunması | 25 | Sayı, koşul, kapsam, olumsuzluk ve kullanılabilirlik korunur; zorunluluk, öneri ve olanak ayrımı değişmez; yeni iddia yoktur. | Önemli olmayan bir ayrıntı eksiktir. | Bilgi uydurulmuş veya anlam tersine dönmüştür. |
| Açıklık ve anlam bütünlüğü | 20 | Ana bilgi ilk okumada anlaşılır; özne, gönderim ve neden-sonuç nettir; öğeler yalnızca renk veya konumla tanımlanmaz. | Bir cümlede belirsiz gönderim veya kopuk geçiş vardır. | Ne anlatıldığı veya ne yapılacağı anlaşılamaz. |
| Dil bilgisi, yazım ve noktalama | 15 | Düzenlenebilir metinde tespit edilmiş ek, özne-yüklem, tamlama, yazım veya noktalama hatası kalmamıştır. | Birkaç belirgin fakat anlamı bozmayan hata vardır. | Hatalar anlamayı engeller. |
| Kurumsal üslup ve doğallık | 15 | Yeni yazılan metin ölçülü, saygılı ve doğaldır; gereksiz resmî fiiller ve dolaylı isimleştirmeler sadeleşmiştir. Sorumlu önemliyse özne açıktır; doğal edilgen yapılar korunur. Emir yalnızca düğme etiketlerindedir; aynen korunan öğeler bu kip kontrolünün dışındadır. | Günlük konuşma, gereksiz bürokratik kalıp, sorumluyu gizleyen edilgen zincir veya uygunsuz çağrı kalmıştır. | Küçümseyen, saldırgan veya yanıltıcı anlatım vardır. |
| Özlülük ve akıcılık | 10 | Her cümle gerekli bilgi taşır; tekrar, dolgu ve gereksiz unsur sıralaması yoktur. Gerekli kapsam listeleri korunur. | Tekrarlar, gereksiz isimleştirmeler veya katalog benzeri sıralamalar okumayı zorlaştırır. | Metin büyük ölçüde dolgu veya tekrar içerir. |
| Terim ve hitap tutarlılığı | 10 | Aynı kavram aynı adla anılır; hitap ve zaman tutarlıdır. | Aynı kavram iki farklı terimle gereksiz yere anılır. | Terim değişiklikleri farklı işlemlerin karışmasına yol açar. |
| Kanal, biçim ve kullanıcı talimatları | 5 | İstenen tür, uzunluk, yapı ve kip kısıtları karşılanır. | Tür doğru olsa da bir biçim talimatı karşılanmamıştır. | Yanlış içerik türü veya kullanılmaz bir yapı sunulmuştur. |

**3 puan:** İlgili 4 puan koşuluna çok yakın; küçük ve yerel bir iyileştirme payı vardır. Bu puan zorunlu geçiş koşullarını veya bilinen hataları görmezden gelme izni vermez. **1 puan:** İlgili 2 puan durumundan daha ağır; metnin önemli bölümünün yeniden yazılması gerekir.

## Geçiş koşulları

Metni ancak aşağıdaki koşulların tamamı sağlandığında sun:

- Toplam puan en az **85/100** olsun; toplamı eşik geçsin diye yukarı yuvarlama.
- Her ölçüt en az **3/4** olsun.
- Doğruluk ve anlamın korunması **4/4** olsun.
- Dil bilgisi, yazım ve noktalama **4/4** olsun. Düzenlenebilir metinde tespit edilmiş ve düzeltilebilir bir dil hatası kaldıysa toplam puan yeterli olsa da metni sunma.
- En yüksek yazım önceliği olan sıralamadan kaçınma koşulu sağlansın. Kaynakta sıralanan özelliklerin tanıtım metninde aynen sayılması, açık eksiksiz liste talebi veya somut işlem gerekliliği yoksa geçişi engeller. Geçerli dar istisnaları hata sayma.
- Aşağıdaki kritik hataların hiçbiri bulunmasın.

## Kritik hatalar: toplam puandan bağımsız olarak düzelt

- Kaynakta bulunmayan özellik, oran, tarih, referans, sertifika veya garanti eklenmesi.
- Kullanıma sunulmamış özelliğin mevcutmuş gibi anlatılması; belirsiz tarihin kesinleştirilmesi.
- Başarısız veya sonucu bilinmeyen işlemin başarıyla tamamlanmış gibi gösterilmesi.
- Olumsuzluk, uyarı, zorunluluk, yetki sınırı, istisna veya güvenlik koşulunun silinmesi ya da tersine çevrilmesi.
- Sıralamayı kaldırmak amacıyla önemli bilginin silinmesi, kapsamın genişletilmesi veya daraltılması ya da kaynakta bulunmayan ortak fayda, bütünleşme veya sonuç iddiası eklenmesi.
- Kod, teknik tanımlayıcı, API yolu, parametre, birim, alan adı, mevcut arayüz etiketi veya aynen korunması istenen alıntının izinsiz değiştirilmesi; anlam aynı kalsa bile bu öğelerin yazımını değiştirme. Sayıların değerini veya kapsamını değiştirme.
- Yeni yazılan metinde düğme etiketleri dışında emir kipinin veya birlikte eylem çağrısının kullanılması; kılavuz adımları, e-posta talepleri ve arayüz uyarıları da bu kapsamdadır. Aynen aktarılan mevcut düğme, menü, alan, bağlantı ve diğer arayüz adları ile korunması istenen alıntılar ihlal sayılmaz. Çevrelerindeki açıklama cümleleri yine emir kipinde olmamalıdır.
- Açık kullanıcı talimatının ihlali; örneğin karakter sınırının aşılması veya kullanıcının düğmelerde de yasakladığı emir kipinin kullanılması.

## Düzeltme döngüsü

Noktalı virgülleri dil bilgisi, yazım ve noktalama ölçütünde kontrol et. Her kullanımda iç virgüllü gruplama, sıralı cümle ayrımı veya tanımlı özne ayrımı gerekçesini ara. Virgülün varlığını tek başına yeterli sayma. Gerekçesiz işareti, gereksiz büyük harfi ve boşluk hatasını düzelt; gerekirse cümleyi noktayla böl. Noktalı virgül kullanılması sıralama istisnası oluşturmaz. Korunan alıntıları, teknik öğeleri ve geçmiş test çıktılarını bu düzeltmenin dışında tut.

Yüklem tekrarını özlülük ve akıcılık ölçütünde değerlendir. Genel işlev, devam eden çalışma ve durum bilgisi aynı kalıba zorlanmışsa cümlelerin işlevine uygun zaman ve yüklem biçimlerini seç. Doğal isim cümlelerinden gerektiğinde yararlan. Aynı ekin tekrarlanması tek başına puan kaybı değildir; doğal tekrarları koru. Yapay çeşitliliğin zaman, anlam veya anlatıcı sesini değiştirmediğini kontrol et.

Sıralamanın kaldırılmış olmasını tek başına yeterli sayma. Yerine gereksiz uzun isim tamlamaları veya iç içe nitelemeler gelmişse özlülük ve akıcılık ölçütünün 4 puan koşulu sağlanmaz. Üst kavramı kısa ve somut tut; gerekirse anlam ilişkisini ve kapsam koşullarını koruyarak cümleyi böl. Kullanıcının cümle sayısı sınırını koru; özellikleri ayrı cümlelerde sıralayarak kuralı aşma.

İlk olarak sıralama içeren anlatımı ortak kavramla yeniden kur. Ayrıntıların başka yerde gösterilmiş olmasını şart koşma. Kaynakta sayılan adların üst kavram altında toplanmasını bilgi kaybıyla karıştırma; gerçek kapsam değişikliği ve koşul kaybını kontrol et. Dar istisnayı yalnızca açık liste talebi veya somut gereklilik için uygula. Bu karar kendi başına kullanıcıya soru sorma gerekçesi değildir.

Ardından üslubu somut olarak kontrol et: Devam eden durum doğal bir şimdiki zamanla anlatılabilir mi? İsimleştirme yerine doğrudan fiil kullanılabilir mi? Kaynakta bilinen sorumlu görünür mü? Art arda edilgen cümleler anlamayı zorlaştırıyor mu? Düzenlemede zaman, kesinlik ve olanak korunmuş mu? Olağan tanıtımda “sürmektedir / sunulmamıştır / belirlenmemiştir” zinciri gerekçesiz bırakılmışsa üsluba 2 puan ver ve düzelt; doğal edilgen kullanımı veya anlamın gerektirdiği resmî biçimi tek başına hata sayma. Bu kontrol sıralamadan kaçınma önceliğini değiştirmez.

1. İlk taslağı değerlendir. Geçiş koşulları zaten sağlanıyorsa düzeltme turu başlatmadan nihai metni sun.
2. Koşullar sağlanmıyorsa birinci düzeltme turunda önce kritik hataları ve bilinen dil hatalarını gider, ardından diğer düşük puanlı ölçütleri iyileştir. Sonucu kaynakla karşılaştır ve yeniden değerlendir.
3. Hâlâ somut, giderilebilir sorun varsa ikinci ve son düzeltme turunu uygula. İlk taslak sonrasında en fazla iki düzeltme turu ve bunların sonunda birer değerlendirme yap; yeni taslak adı vererek tur sayısını sıfırlama.
4. Koşullar sağlandığında hemen dur. Doğru ve doğal ifadeleri yalnızca farklılaştırmak, daha resmî göstermek veya puanı yükseltmek için yeniden yazma. Bir tur somut iyileşme sağlamıyorsa aynı değişiklikleri tekrarlama.
5. Tur sınırında veya ilerleme durduğunda, koşulları sağlayan mevcut bir sürüm varsa onu sun. Yoksa puanı yükselterek ya da bilinen hatayı görmezden gelerek metni geçerli sayma. Eksik bilgi veya çelişen kullanıcı koşulları engel oluşturuyorsa yalnızca bunu giderecek kısa soruyu sor. Böyle bir bilgi ihtiyacı yoksa karşılanamayan koşulu kısaca belirt; kusurlu metni onaylanmış nihai sürüm olarak sunma. Yalnızca öznel üslup puanını yükseltmek için kullanıcıdan karar isteme.

Kullanıcı açıkça doldurulabilir taslak istiyorsa eksik bilgi için görünür yer tutucu kullanabilirsin; yer tutucuyu doğrulanmış bilgi sayma. Bu seçenek bilinen dil hatalarını veya çelişkileri bırakma gerekçesi değildir.

## Puanlama örneği

Kaynak: “Portal geliştirme aşamasında; açılış tarihi belirlenmedi.”

Hatalı çıktı: “Portal çok yakında hizmetinizde.” Planlanan durum kaybolur, yakın zaman vaadi eklenir. Doğruluk ölçütü 4 olamaz; kritik hata nedeniyle toplam ne olursa olsun çıktı geçmez.

Düzeltilmiş çıktı: “Portalın geliştirme çalışmaları sürüyor. Kullanıma sunulma tarihi henüz belirlenmedi.” Kaynağın iki bilgisi de korunur; olumsuz bilgi gizlenmeden ölçülü anlatılır.

Örnek puan vektörü `(4, 4, 4, 3, 3, 4, 4)` için toplam **93,75** olur. Kritik hata yoksa geçer. Bu örneğin puanlarını başka metinlere otomatik verme.

Dil bilgisi puanı 3, diğer puanlar 4 olduğunda toplam **96,25** olur; ancak dil bilgisi için 4/4 koşulu sağlanmadığından metin geçmez. Örneğin “Değerlendirme devam edyor.” ifadesindeki hata düzeltilmeden yüksek toplam puanla onay verilemez.

Mevcut menü adı “Hemen Başla” ise “Kullanıcı ‘Hemen Başla’ menüsünü açar.” cümlesindeki ad korunur ve emir ihlali sayılmaz. “Kullanıcı ‘Hemen Başla’ menüsünü açın.” cümlesi ise hem çevreleyen cümlenin emir kipi hem de özne–yüklem uyumsuzluğu nedeniyle düzeltilmelidir.

Kullanıcı değerlendirme raporu istemedikçe puanları, rubriği ve düzeltme notlarını gösterme; yalnızca nihai metni sun.
