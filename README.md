# Türkçe Kurumsal Yazım

`turkish-corporate-writing`, Türkçe metinlerin sade, doğal ve profesyonel bir kurumsal üslupla hazırlanması için tasarlanmış bir skill'dir. Yeni metin oluşturma ve mevcut metni düzenleme çalışmalarında, kaynak anlamını koruyan bir yazım süreci tanımlar.

Belirli bir markaya veya sektöre bağlı değildir. Hedef kitlenin bilgi düzeyine ve metnin kullanım amacına göre anlatımı uyarlar. Kurumsal dilin ağır kelimeler ve uzun cümlelerle değil, açık anlam ve tutarlı ifadelerle kurulmasını esas alır.

## Kullanım alanları

| Alan | Kullanım örneği |
| --- | --- |
| Web sitesi | Ürün sayfası veya hizmet açıklaması |
| E-posta | Müşteri bilgilendirmesi veya görüşme talebi |
| Broşür ve tanıtım afişi | Kısa tanıtım metni |
| Uygulama arayüzü | İşlem durumunu açıklayan mesaj |
| Teknik doküman | Sistem davranışının açıklanması |
| Kullanım kılavuzu | Bir işlemin ön koşullarıyla birlikte anlatılması |

## Temel yazım yaklaşımı

**Anlamın korunması:** Düzenleme sırasında kaynakta bulunan bilgiler ve kapsam sınırları korunur. Yeni özellik veya doğrulanmamış vaat eklenmez. Doğru ve doğal ifadeler yalnızca farklı görünmeleri için yeniden yazılmaz.

**Emir kipi:** Yeni yazılan metinlerde emir kipi yalnızca düğme etiketlerinde kullanılabilir. Diğer metinlerde açıklayıcı anlatım benimsenir. Mevcut bir arayüz adı, emir biçiminde olsa bile açıklama içinde aynen korunur; bu istisna yeni menü veya bağlantı adlarına uygulanmaz.

**Sıralama yoluyla anlatım:** Sıralamadan kaçınma en yüksek yazım önceliğidir. Tanıtım metinlerinde kaynak özellikleri tek tek tekrarlanmaz; ana mesaj ortak bir kavramla anlatılır. Yalnızca açık bir eksiksiz liste talebi veya somut işlevsel gereklilik varsa dar kapsamlı istisna uygulanır. Anlamı koruyan toplulaştırma bilgi kaybı sayılmaz; yeni iddia eklenmez ve gerekli koşullar gizlenmez.

**Teknik içeriğin korunması:** Kodlar ve diğer teknik tanımlayıcılar izinsiz değiştirilmez. Bu koruma mevcut arayüz etiketlerini de kapsar. Zorunluluk bildiren bir ifade, isteğe bağlı öneriye dönüştürülmez.

**Açıklık:** Arayüz açıklamalarında bir öğe yalnızca rengi veya konumuyla tarif edilmez; mevcut adı kullanılır. Olumlu anlatım tercih edilirken hata ve sınırlamalar gizlenmez.

**Doğal üslup:** Gereksiz resmî fiil biçimleri ve dolaylı isimleştirmeler sadeleştirilir. “Çalışmalar sürmektedir” yerine “Çalışmalar sürüyor” gibi doğal ifadeler tercih edilir. İşi yapan önemliyse ve kaynakta belliyse özne açıkça belirtilir; doğal edilgen anlatım korunur. Sadeleştirme sırasında zaman ve olanak anlamı değişmez. Bu özellikler son kalite kontrolünde de değerlendirilir.

Sıralama kaldırılırken cümle yapısı ağırlaştırılmaz. Üst kavram kısa ve somut tutulur; gerektiğinde bilgi, anlam ilişkisini ve kapsam sınırlarını koruyan iki cümlede anlatılır.

Yüklem tekrarının oluşturduğu tekdüzelik, cümlenin işlevine uygun zaman seçimiyle azaltılır. Genel işlevlerde geniş zaman, devam eden çalışmalarda şimdiki zaman tercih edilir; gerektiğinde doğal isim cümleleri kullanılır. Çeşitlilik uğruna anlam değiştirilmez ve doğal tekrarlar zorunlu olarak kaldırılmaz.

## Çalışma yöntemi

Noktalı virgül, iç virgüllü yapıları ayırma veya tanımlı koşullarda özneyi belirginleştirme amacıyla kullanılır. Kısa bağımsız cümlelerde nokta tercih edilir. Ayrıntılı kurallar ve karşılaştırmalı örnekler `references/kurumsal-dil-bilgisi.md` dosyasının H bölümündedir.

| Yöntem | Skill içindeki işlevi |
| --- | --- |
| Progressive Disclosure | Ana dosya çalışma akışını tanımlar; ayrıntılı referanslar ihtiyaç duyulduğunda okunur. |
| Few-shot Prompting | İlgili kullanım alanından seçilen girdi–çıktı örnekleri anlatıma rehberlik eder. |
| Contrastive Examples | Kaçınılan ve tercih edilen anlatımlar karşılaştırılır. |
| Self-Refinement | İlk taslak değerlendirilir; gerekirse en fazla iki düzeltme turu uygulanır. |
| Rubric-based Evaluation | Nihai metin, tanımlı kalite ölçütlerine göre değerlendirilir. |

Kalite kontrolünde toplam puanın en az **85/100**, her ölçütün en az **3/4** olması gerekir. Doğruluk ile dil bilgisi ölçütleri için **4/4** zorunludur. Bilinen ve düzeltilebilir bir dil hatası, toplam puan yüksek olsa bile geçişi engeller. Kritik hatalar giderilmeden metin onaylanmaz.

Puanlama, modelin editoryal değerlendirmesidir; bağımsız doğrulama veya hatasızlık garantisi değildir. Örnekler de güncel ürün bilgisi olarak kullanılmaz.

## Kullanım örnekleri

Skill'in yüklü olduğu bir ortamda kullanılabilecek örnek istekler:

**Web sitesi metni**

```text
$turkish-corporate-writing
Aşağıdaki metin bir ürün sayfasında kullanılacak. Hedef kitle küçük işletme
yöneticileri. Anlamı koruyan, sade ve kurumsal bir metin hazırlanması isteniyor.
Metin: [Düzenlenecek metin]
```

**Arayüz mesajı**

```text
$turkish-corporate-writing
Kaydetme isteği zaman aşımına uğradı. İşlemin tamamlanıp tamamlanmadığı
bilinmiyor. Bu durum için en fazla 150 karakterlik bir açıklama gerekiyor.
Mevcut düğme adı “Durumu kontrol et”; bu ad değişmeyecek.
```

**Teknik açıklama**

```text
$turkish-corporate-writing
Aşağıdaki teknik açıklamanın dil açısından düzenlenmesi isteniyor.
Kodlar, parametreler ve birimler aynen korunacak. Kapsamı açıklayan
listeler eksiksiz kalacak.
Metin: [Düzenlenecek açıklama]
```

Varsayılan çıktı, yalnızca nihai metindir. Kullanıcı istemedikçe alternatif sürümler ve değerlendirme puanları gösterilmez. Doğruluğu etkileyen eksik bilgi varsa gerekli kısa soru sorulur. Taslak talebinde görünür yer tutucular kullanılabilir.

## Öncesi ve sonrası — Tanıtım metni örneği

Aynı tanıtım isteği iki bağımsız ajana verildi. “Öncesi” skill kullanılmadan, “Sonrası” güncel skill kullanılarak üretilen metni gösterir. Metinler son test çıktılarından değiştirilmeden aktarılmıştır.

### Ortak prompt

> Kurgusal “RotaMasa” kurumsal seyahat hizmeti için tanıtım broşüründe kullanılacak, 5–6
> cümlelik tek paragraf yaz. Hedef kitle, çalışanlarının iş seyahatlerini düzenleyen
> şirket yöneticileri. Metin profesyonel ve ilgi çekici olsun. Yalnızca aşağıdaki
> bilgilerden yararlan; başlık veya ek açıklama ekleme.
>
> Uçak bileti, otel rezervasyonu ve havalimanı transferi talepleri aynı danışman üzerinden
> yürütülüyor. Danışman, şirketin belirttiği bütçeye uygun seçenekler sunuyor.
> Rezervasyonlar şirketin onayından sonra kesinleştiriliyor. Hizmet yalnızca yurt içi
> seyahatleri kapsıyor. Destek hafta içi 09.00–18.00 saatleri arasında veriliyor. Çevrim
> içi talep panelinin hazırlıkları devam ediyor; panel henüz kullanıma açık değil ve
> açılış tarihi belirlenmedi.

### Çıktılar

| Öncesi — Skill kullanılmadan | Sonrası — Skill kullanılarak |
| --- | --- |
| RotaMasa, çalışanlarının yurt içi iş seyahatlerini düzenleyen şirket yöneticilerine danışman eşliğinde seyahat hizmeti sunar. Uçak bileti, otel rezervasyonu ve havalimanı transferi talepleriniz aynı danışman üzerinden yürütülür. Danışmanınız, şirketinizin belirttiği bütçeye uygun seçenekleri sunarak seyahat planınızı oluşturmanıza yardımcı olur. Rezervasyonlar yalnızca şirketinizin onayından sonra kesinleştirilir. Hafta içi 09.00–18.00 saatleri arasında destek alabilirsiniz. Çevrim içi talep panelinin hazırlıkları devam etmektedir; panel henüz kullanıma açık değildir ve açılış tarihi belirlenmemiştir. | RotaMasa, yalnızca yurt içi iş seyahatlerinde rezervasyon taleplerinizi aynı danışman üzerinden yürütür. Danışmanınız, şirketinizin belirttiği bütçeye uygun seçenekler sunar. Rezervasyonlar şirketinizin onayından sonra kesinleşir. Hafta içi 09.00–18.00 saatleri arasında destek alabilirsiniz. Çevrim içi talep panelinin hazırlıkları devam ediyor. Panel henüz kullanıma açık değil ve açılış tarihi belirlenmedi. |

## Dosya yapısı

| Dosya | İçerik |
| --- | --- |
| [SKILL.md](SKILL.md) | Ana kurallar ve çalışma akışı |
| [agents/openai.yaml](agents/openai.yaml) | Skill'in görünen adı ve örnek çağrı metni |
| [kurumsal-dil-bilgisi.md](references/kurumsal-dil-bilgisi.md) | Kurumsal dilin özellikleri ve anlatım biçimleri |
| [kelime-tercihleri.md](references/kelime-tercihleri.md) | Bağlama göre kelime ve fiil tercihleri |
| [siralama-yoluyla-anlatim.md](references/siralama-yoluyla-anlatim.md) | Gereksiz sıralamadan kaçınma kuralları ve istisnalar |
| [kalite-rubrigi.md](references/kalite-rubrigi.md) | Puanlama ve geçiş koşulları |
| [web-sitesi.md](references/web-sitesi.md) | Web sitesi yazım kuralları ve örnekleri |
| [e-posta.md](references/e-posta.md) | E-posta yazım kuralları ve örnekleri |
| [brosur-afis.md](references/brosur-afis.md) | Tanıtım materyallerine yönelik kurallar ve örnekler |
| [uygulama-arayuzu.md](references/uygulama-arayuzu.md) | Arayüz metinlerine yönelik kurallar ve örnekler |
| [teknik-dokuman.md](references/teknik-dokuman.md) | Teknik anlatım kuralları ve örnekleri |
| [kullanim-kilavuzu.md](references/kullanim-kilavuzu.md) | İşlem açıklamaları ve kılavuz örnekleri |

Bu README, skill'in kullanımını açıklar. Çalışma talimatlarının kaynağı `SKILL.md` ve ilgili referans dosyalarıdır.
