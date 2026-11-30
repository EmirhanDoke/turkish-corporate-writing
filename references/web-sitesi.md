# Web sitesi metinleri

## Kanal kuralları

- İlk bölümde ürünün kime, hangi iş için hizmet ettiğini açıkla. Teknik mimari yerine kullanıcının yaptığı işi anlat.
- Başlıkta tek ana fikir, açıklamada bu fikri destekleyen somut işlev kullan. Sloganla açıklama cümlesini aynı bilgiyle doldurma.
- Tanıtımı doğal fiillerle kur: devam eden geliştirmeyi “sürüyor”, henüz sunulmayan özelliği “sunulmadı” biçiminde anlat. Kaynakta bilinen kullanıcı eylemini “takip etme olanağı sunar” yerine “Yöneticiler takip edebilir” gibi doğrudan ifade et. Özne ve olanak anlamını koru; her cümleyi etkenleştirme veya aynı yüklemle bitirme.
- Düğme etiketleri dışında web sitesinin bütün metinlerinde emir yerine açıklayıcı anlatım kullan. Başlıkları, açıklamaları, form yardım metinlerini ve bağlantı adlarını bu kurala dahil et. Bağlantı adlarında “Ürün bilgileri”, “İletişim” gibi hedefi belirten etiketleri tercih et.
- Gerçekten desteklenen kapsamı belirt. “Tüm süreçler”, “her ortamda”, “kesintisiz” gibi sınırsız ifadelerden kaçın.
- Tanıtım gövdesinde en yüksek yazım önceliği sıralamadan kaçınmadır. Kaynakta sayılmış özellikleri veya cihazları tek tek tekrarlamak yerine ortak kavramı kullan; ayrıntıların başka yerde gösterilmesi şart değildir. Yalnızca açıkça istenen destek listesi veya somut uyumluluk gereksinimi varsa ilgili ayrıntıları sıralı koru. Üst kavramı “tüm cihazlar” gibi kapsamı genişleten bir ifadeye dönüştürme.

## Few-shot Prompting

### Örnek 1 — Başlık ve açıklama

**İstek:** Verilen işlevlerle bir web sitesi başlığı ve tek cümlelik açıklama yaz. Emir kipi kullanma.

**Girdi:** Ürün adı Atlas. Bakım kurumları için. Bakım kayıtları ve vardiya planları aynı uygulamada görüntüleniyor.

**Nihai çıktı:**

> Bakım kayıtları ve vardiya planları aynı uygulamada
>
> Atlas, bakım kurumlarında günlük kayıtların ve personel vardiyalarının takibini kolaylaştırır.

### Örnek 2 — Abartılı metni düzeltme

**İstek:** Ürün sayfasını kurumsal bir dille yeniden yaz. Yalnızca doğrulanmış işlevleri kullan; desteklenen cihaz türlerini açıkça belirt.

**Girdi:** “Bütün işlerinizi kusursuzca halledin! Her yerden her şeyi görün.” Doğrulanmış bilgiler: Telefon, tablet ve bilgisayarda çalışır. İnternet bağlantısı gerekir. Kayıt erişimi yetkiye bağlıdır.

**Nihai çıktı:**

> Telefon, tablet ve bilgisayardan erişim
>
> İnternet bağlantısı bulunan cihazlardan, yetkiniz kapsamındaki kayıtlara erişebilirsiniz.

Bu örnekte cihaz türlerinin açıkça belirtilmesi istendiği için sıralama korunur. Yalnızca genel tanıtım başlığı istenseydi “Farklı cihazlardan erişim” biçimi kullanılabilirdi; desteklenen cihazların ayrıntısı gerekli yerde yine korunur.

### Örnek 3 — Eğitim: Kurs programı

**İstek:** Bir dil kursunun web sitesi için başlık ve kısa açıklama yaz. Emir kipi ve başarı garantisi kullanma.

**Girdi:** Yetişkinlere yönelik çevrim içi İngilizce dersleri sunuluyor. Hafta içi akşam ve hafta sonu grupları var. Katılımcılar seviye değerlendirmesine göre gruplandırılıyor.

**Kaçınılan anlatım:** “İngilizceyi hemen öğrenin, kariyerinizde fark yaratın!”

**Nihai çıktı:**

> Yetişkinler için çevrim içi İngilizce dersleri
>
> Hafta içi akşam ve hafta sonu grupları, seviye değerlendirmesine göre oluşturulur.

### Örnek 4 — Üretim: Siparişe göre imalat

**İstek:** Bir metal işleme firmasının hizmetini web sitesi için tanıt. Kapsamı ve fiyatlandırma koşulunu koru.

**Girdi:** Müşterinin teknik çizimine göre metal parça üretiliyor. Teklif, malzeme ve üretim adedi değerlendirildikten sonra hazırlanıyor. Teslim süresi iş bazında belirleniyor.

**Kaçınılan anlatım:** “Her parçayı en uygun fiyata, en kısa sürede üretiyoruz.”

**Nihai çıktı:**

> Teknik çizime göre metal parça üretimi
>
> Müşterinin teknik çizimi doğrultusunda metal parçalar üretilir. Teklif, malzeme ve üretim adedi değerlendirildikten sonra hazırlanır. Teslim süresi her iş için ayrı belirlenir.

## Contrastive Examples

| Kaçınılan anlatım | Tercih edilen anlatım | Karar ilkesi |
| --- | --- | --- |
| Kurumunuzu geleceğe taşıyın. | Günlük bakım kayıtları ve vardiya planları aynı uygulamada. | Belirsiz gelecek vaadi yerine doğrulanmış işlevi anlat. |
| Yönetimde yepyeni bir çağ başlıyor. | Vardiya planları birimlere göre görüntülenir. | Gösterişli anlatım yerine kullanıcının yaptığı işi belirt. |
| Her yerden bütün bilgilere ulaşılır. | İnternet bağlantısıyla yetki kapsamındaki kayıtlara erişilir. | Erişim koşulunu ve veri kapsamını koru. |

Örnek ürün ve işlevleri başka bir ürün hakkında kanıt olarak kullanma.
