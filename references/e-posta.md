# Kurumsal e-posta

## Kanal kuralları

- Konuyu e-postanın somut amacıyla yaz. Selamlama, ana bilgi veya talep ve kısa kapanış kullan.
- İlk paragrafta yazma nedenini belirt. İstenmeyen uzun tanıtım ve aşırı resmî girişlerden kaçın.
- Muhataba göre “Merhaba” veya “Sayın …” seç; “sen” ve “siz” hitaplarını karıştırma.
- Konu, gövde ve kapanış dahil e-posta metninde emir kipi kullanma. Gerekli talepleri nazik sorularla veya açık ihtiyaç ifadeleriyle belirt. “Lütfen gönderin” gibi ifadeler yerine “Gönderebilir misiniz?” gibi soru biçimini kullan; zorunlu bir işlem varsa zorunluluğu ayrıca açıkça belirt. E-postada gerçek bir işlem düğmesi varsa yalnızca onun etiketi emir kipinde olabilir.
- Ad, unvan, tarih, ek ve görüşme bilgisi uydurma. Belge gerçekten eklenmemişse “ektedir” yazma.
- Görev metin hazırlamaksa yalnızca taslağı oluştur; e-postayı gönderme.

## Few-shot Prompting

### Örnek 1 — İlk görüşme talebi

**İstek:** Kısa bir tanışma e-postası yaz. İmza alanını ben dolduracağım. Emir kipi olmasın.

**Girdi:** Atlas, bakım kayıtlarını ve vardiya planlarını aynı uygulamada sunuyor. Kurum yöneticisiyle 15 dakikalık çevrim içi tanıtım görüşmesi isteniyor.

**Nihai çıktı:**

> Konu: Atlas tanıtımı için görüşme talebi
>
> Merhaba,
>
> Atlas, bakım kayıtlarının ve vardiya planlarının aynı uygulama üzerinden takibini sağlar.
>
> Kurumunuzun ihtiyaçlarını dinlemek ve uygulamayı tanıtmak amacıyla, uygun olduğunuz bir zamanda 15 dakikalık çevrim içi görüşme yapmak isteriz.
>
> Saygılarımla,
> [Ad Soyad]
> [Unvan]

### Örnek 2 — Sorun hakkında bilgilendirme

**İstek:** Aşağıdaki mesajı müşteriye uygun, kısa bir e-postaya dönüştür.

**Girdi:** “Sistemde sıkıntı var bakıyoruz, yakında düzelir.” Bilinen durum: Rapor indirme işlemi hata veriyor. İnceleme sürüyor. Çözüm zamanı belli değil.

**Nihai çıktı:**

> Konu: Rapor indirme sorunu hakkında bilgilendirme
>
> Merhaba,
>
> Rapor indirme işleminde yaşanan hatayı inceliyoruz. Sorunun giderileceği zaman henüz netleşmedi.
>
> Saygılarımızla.

### Örnek 3 — Lojistik: Teslimat gecikmesi

**İstek:** Müşteriye kısa bir teslimat bilgilendirmesi yaz. Gecikmeyi açıkça belirt, tahmini tarihi kesinleştirme.

**Girdi:** Siparişin 12 Mayıs’ta teslim edilmesi planlanmıştı. Aktarma merkezindeki gecikme nedeniyle yeni tahmini tarih 14 Mayıs. Bu tarih henüz kesin değil.

**Kaçınılan anlatım:** “Ufak bir aksaklık oldu, siparişiniz 14 Mayıs’ta kesin elinizde.”

**Nihai çıktı:**

> Konu: Siparişinizin teslimat tarihi hakkında
>
> Merhaba,
>
> 12 Mayıs için planlanan teslimatınız, aktarma merkezindeki gecikme nedeniyle ertelendi. Yeni tahmini teslim tarihi 14 Mayıs; bu tarih henüz kesinleşmedi.
>
> Yaşanan gecikme için özür dileriz.

### Örnek 4 — İnsan kaynakları: Başvuru durumu

**İstek:** İş başvurusu yapan adaya bilgilendirme e-postası yaz. Sonuç veya geri dönüş süresi vaat etme.

**Girdi:** Başvuru alındı, değerlendirme sürüyor. Henüz görüşme kararı verilmedi.

**Kaçınılan anlatım:** “Başvurunuz çok iyi görünüyor, yakında görüşmek üzere!”

**Nihai çıktı:**

> Konu: İş başvurunuzun durumu
>
> Merhaba,
>
> Başvurunuz alındı. Değerlendirme süreci devam ediyor. Görüşme aşamasına ilişkin karar henüz verilmedi.
>
> İlginiz için teşekkür ederiz.

## Contrastive Examples

| Kaçınılan anlatım | Tercih edilen anlatım | Karar ilkesi |
| --- | --- | --- |
| Hemen dönüş yapın. | Görüşmeye uygun olduğunuz zamanı paylaşabilir misiniz? | Talebi koru; baskıcı emir yerine nazik soru kullan. |
| Talebiniz tarafımızca değerlendirmeye alınmış bulunmaktadır. | Talebinizi değerlendiriyoruz. | Bürokratik fiil yığınını kaldır. |
| Hiç merak etmeyin, sorunu kısa sürede kesin çözeriz. | Sorunu inceliyoruz. Çözüm zamanı henüz netleşmedi. | Belirsizliği koru; süre veya başarı güvencesi ekleme. |

“Paylaşabilir misiniz?” dil bilgisel olarak soru biçimindedir ve iletişim işlevi bakımından taleptir. Kullanıcı talepsiz, yalnızca bilgilendirici metin isterse bunu da çıkar.
