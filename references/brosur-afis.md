# Broşür ve tanıtım afişi

## Kanal kuralları

- Başlıkta tek ana faydaya, açıklamada somut işlevlere yer ver. Afişte bir ana mesajla yetin; broşürde içerik alanlarına göre kısa bölümler kullan.
- Broşür ve afişin başlık, gövde, iletişim alanı ve QR etiketi dahil bütün metinlerinde emir, baskılı satış dili ve birlikte eylem çağrısı kullanma. Dijital sürümde gerçek bir işlem düğmesi varsa yalnızca onun etiketi emir kipinde olabilir. “Başlayalım”, “inceleyelim” gibi ifadeler dil bilgisel olarak istek kipi olsa da bu tercihte çağrı sayılır.
- İletişim bölümünde “İletişim ve ayrıntılı bilgi” gibi tarafsız başlıklar kullan. QR etiketi bağlantının hedefini anlatsın; bağlantının gerçekten açtığı sayfayla uyumlu olsun.
- Sunulan ve planlanan işlevleri açıkça ayır. Olumlu anlatım uğruna henüz kullanılamayan özelliği kullanılabilir gösterme.
- Tasarım ölçüsü veya karakter sınırı verilmişse buna uy. Kısa metni sırf alan doldurmak için uzatma.
- Sıralamadan kaçınmayı en yüksek yazım önceliği olarak uygula; modül ve özellik adlarını saymak yerine ortak amacı veya doğrulanmış faydayı anlat. Yalnızca açıkça istenen tam paket içeriği ya da ücret kapsamını doğru bildirmek için gerekli ayrıntılar gibi somut gerekçelerle dar istisna uygula. Genel bir tanıtım paragrafı talebini eksiksiz özellik listesi talebi sayma.

## Few-shot Prompting

### Örnek 1 — Son sayfa iletişim alanı

**İstek:** “Birlikte başlayalım. Kurumunuzun işleyişine birlikte bakalım.” yerine başlık, kısa açıklama ve QR etiketi yaz. Emir veya birlikte eylem çağrısı olmasın.

**Girdi:** Bu alan ürün hakkında bilgi alma ve tanıtım görüşmesi için. QR kodu ürün tanıtım sayfasına gidiyor.

**Nihai çıktı:**

> İletişim ve ayrıntılı bilgi
>
> Ürün hakkında bilgi ve kurumunuza yönelik tanıtım görüşmesi için iletişim bilgileri aşağıda yer alıyor.
>
> QR etiketi: Ürün tanıtımı

### Örnek 2 — Planlanan özellik

**İstek:** Bu açıklamayı daha olumlu ve kurumsal yaz; bilgi kaybı olmasın.

**Girdi:** Aile portalı geliştirme aşamasında, henüz kullanılmıyor. Kapsam, cihaz desteği ve sunulma zamanı değişebilir.

**Nihai çıktı:**

> Aile portalının geliştirme çalışmaları sürüyor. Özellik henüz kullanıma sunulmadı; kapsam, cihaz desteği ve sunulma zamanı değişebilir.

### Örnek 3 — Turizm: Konaklama tanıtımı

**İstek:** Otel broşürü için kısa başlık ve açıklama yaz. Emir kipi kullanma; ücret kapsamını açık tut.

**Girdi:** Otel denize 300 metre uzaklıkta. Kahvaltı oda ücretine dahil. Havalimanı transferi talep üzerine ve ek ücretle sunuluyor.

**Kaçınılan anlatım:** “Denize sıfır otelimizde tüm hizmetlerin keyfini çıkarın!”

**Nihai çıktı:**

> Denize 300 metre mesafede konaklama
>
> Kahvaltı oda ücretine dahildir. Havalimanı transferi, talep üzerine ek ücretle sunulur.

### Örnek 4 — Enerji: Güneş enerjisi hizmeti

**İstek:** Tanıtım afişi için başlık ve iki kısa cümle yaz. Tasarruf oranı veya kesin sonuç ekleme.

**Girdi:** İşletmeler için çatı tipi güneş enerjisi sistemi projelendirme hizmeti sunuluyor. Uygunluk, saha incelemesi ve tüketim verileri değerlendirilerek belirleniyor. Kurulum hizmeti bu kapsamda değil.

**Kaçınılan anlatım:** “Enerji maliyetlerinizi sıfırlayın, anahtar teslim çözüme geçin!”

**Nihai çıktı:**

> İşletmeler için güneş enerjisi projelendirme
>
> Çatı tipi sistemlere uygunluk, saha incelemesi ve tüketim verileriyle değerlendirilir. Hizmet kapsamına kurulum dahil değildir.

## Contrastive Examples

| Kaçınılan anlatım | Tercih edilen anlatım | Karar ilkesi |
| --- | --- | --- |
| Personelinizi kolayca yönetin. | Personel vardiyaları için düzenli planlama. | Verilen işlev vardiya planlamasıysa kapsamı genişletmeden açıkla. |
| Kurumunuzu birlikte dönüştürelim. | Kurumunuza yönelik tanıtım görüşmesi. | Eylem çağrısını tarafsız bölüm adına dönüştür. |
| Planlanan özellikler çok yakında hizmetinizde. | Planlanan özelliklerin geliştirme çalışmaları sürüyor. | Yalnızca gelişimin sürdüğü doğrulanmışsa yaz; belirsiz takvime yakınlık vaadi ekleme. |
| İlaçlar asla unutulmaz. | İlaç uygulamalarının takibi. | İşlev biliniyorsa takipten söz et; klinik sonuç veya hatasızlık sözü verme. |

Son satır bir başlık örneğidir; paragraf isteniyorsa kaynağın desteklediği işlevle tam cümle kur.
