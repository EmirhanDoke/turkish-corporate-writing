# Teknik doküman

## Kanal kuralları

- Amaç, kapsam, koşullar ve sistem davranışını nesnel anlat. Pazarlama sıfatlarını çıkar; teknik ayrıntıyı sırf sadeleştirmek için eksiltme.
- Kurulum, yapılandırma ve sorun giderme açıklamalarında da emir kipi kullanma. İşlem sırasını bildirme cümleleriyle anlat; zorunlulukları “gerekir” gibi açık ifadelerle koru. Kod, komut sözdizimi ve tırnak içindeki mevcut arayüz adlarını bu dil düzenlemesi nedeniyle değiştirme; bunların özgün biçimini emir ihlali sayma.
- Gerekli terimi ilk kullanımda açıkla; uzman kitle için her temel terimi tekrar tanımlama.
- API yolları, kod, parametreler, hata kodları, birimler, sürümler ve sınır değerleri aynen koru.
- “Olabilir”, “varsayılan”, “zorunlu”, “en fazla”, “en az” ve olumsuzluk gibi anlam belirleyen ifadeleri değiştirme.
- Güncel teknik davranışın doğrulanması isteniyorsa yetkili kaynağa başvur. Yalnızca dil düzenlemesinde verilen bilgiyi doğrulanmış dış bilgi gibi sunma; kaynağa dayanmayan açıklama ekleme.
- Akışı veya sözleşmeyi bilmeden yeniden deneme, yetki, güvenlik ve performans önerisi üretme.

## Few-shot Prompting

### Örnek 1 — API açıklaması

**İstek:** API davranışını kısa teknik doküman paragrafına dönüştür.

**Girdi:** Uç nokta `GET /v1/records`. `limit` sadece 10, 20, 50 kabul ediyor. Varsayılan 20. Diğer değerlerde 422. Kimlik doğrulama gerekli.

**Nihai çıktı:**

> `GET /v1/records` uç noktası kimlik doğrulama gerektirir. `limit` parametresi 10, 20 veya 50 olabilir; varsayılan değer 20’dir. Diğer değerlerde sunucu 422 yanıtı döndürür.

### Örnek 2 — Süre kuralı

**İstek:** Bu davranışı anlaşılır ve kesin bir teknik dille yaz.

**Girdi:** Görev, planlanan saatten 30 dakika önce açılıyor. Kapanış planlanan saat + kurumun belirlediği kayıt süresi. Bu sürenin varsayılanı 120 dakika. Erteleme kapanışı değiştirmiyor.

**Nihai çıktı:**

> Görev, planlanan saatten 30 dakika önce açılır. Kapanış zamanı, planlanan saate kurumun belirlediği kayıt süresinin eklenmesiyle hesaplanır. Kayıt süresinin varsayılan değeri 120 dakikadır. Erteleme, kapanış zamanını değiştirmez.

### Örnek 3 — Muhasebe yazılımı: Dosya içe aktarma

**İstek:** Verilen dosya işleme davranışını kısa bir teknik açıklamaya dönüştür. Alan adlarını ve sınırları aynen koru.

**Girdi:** İşlem UTF-8 kodlamalı CSV dosyası kabul ediyor. Zorunlu sütunlar `invoice_no` ve `amount`. Üst sınır 1.000 veri satırı; başlık bu sayıya dahil değil. Herhangi bir satır geçersizse dosyanın tamamı reddediliyor; hiçbir kayıt içe aktarılmıyor.

**Kaçınılan anlatım:** “Fatura dosyaları sınırsız olarak yüklenir, hatalı satırlar otomatik düzeltilir.”

**Nihai çıktı:**

> İçe aktarma işlemi, UTF-8 kodlamalı CSV dosyalarını kabul eder. `invoice_no` ve `amount` sütunları zorunludur. Dosya, başlık satırı dışında en fazla 1.000 veri satırı içerebilir. Herhangi bir satır geçersizse dosyanın tamamı reddedilir ve hiçbir kayıt içe aktarılmaz.

## Contrastive Examples

| Kaçınılan anlatım | Tercih edilen anlatım | Karar ilkesi |
| --- | --- | --- |
| Kullanıcı istediği kadar kayıt çağırabilir. | `limit` parametresi 10, 20 veya 50 olabilir. | Kesin değer kümesini belirsizleştirme. |
| Kayıt süresi 120 dakikadır. | Kayıt süresinin varsayılan değeri 120 dakikadır. | Yapılandırılabilir değeri sabit kural gibi sunma. |
| Sistem çok hızlı şekilde yanıt verir. | Performans ölçümü verilmemişse bu iddiayı çıkar. | Ölçümsüz hız iddiası yerine değer uydurma. |
| Erteleme ile kayıt süresi yeniden başlar. | Erteleme, kapanış zamanını değiştirmez. | Kaynaktaki olumsuzluk ve zaman kuralını koru. |

Üçüncü satırda tercih edilen hücre bir editoryal işlemdir; belgeye yazılacak örnek cümle değildir.
