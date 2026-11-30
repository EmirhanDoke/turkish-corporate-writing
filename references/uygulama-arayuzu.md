# Uygulama arayüzü metinleri

## Kanal kuralları

- Alan etiketlerinde veri adını, düğmelerde yapılacak işlemi belirt. Emir kipini yalnızca “Kaydet”, “Yeniden dene” gibi düğme etiketlerinde kullan. Başlık, açıklama, ipucu, hata, uyarı, boş durum ve başarı mesajlarında emir kipi kullanma; menü, alan ve bağlantı etiketlerini de bu istisnaya dahil etme.
- Kullanıcı tüm metinde emir istemiyorsa “Kayıt”, “Yeniden deneme” gibi ad biçimlerini bağlama göre seç; etiketin işlemi hâlâ açıkça anlattığını kontrol et.
- Hata mesajında ne olduğunu ve bilinen sonraki adımı açıkla. Kullanıcıyı suçlama; teknik hata kodunu ancak gerekli ve anlamlıysa göster.
- Boş durum ile bağlantı hatasını, yetki hatası ile oturum hatasını birbirine dönüştürme.
- Sonucu bilinmeyen işlem için “kaydedilmedi” veya “kaydedildi” deme. Yeniden deneme yinelenen kayıt üretebilecekse önce doğrulanmış kontrol adımını belirt.
- Gerçek arayüz etiketlerini kullanım bağlamında aynen koru. Mevcut menü, alan veya bağlantı adının emir biçiminde olması, adı açıklama içinde aynen anmaya engel değildir. Bu korumayı yeni etiket önerilerine uygulama: yeni etiketlerde emir istisnası yalnızca düğmeler içindir. Yeniden adlandırma açıkça istenirse bu kurallarla tutarlı bir öneri sun.

## Few-shot Prompting

### Örnek 1 — Geçici bağlantı hatası

**İstek:** Bir hata başlığı, açıklaması ve düğme etiketi yaz.

**Girdi:** Kayıt listesi yüklenemedi; bağlantı yok. Bu işlem yalnızca okuma yapıyor. Yeniden deneme düğmesi mevcut.

**Nihai çıktı:**

> Başlık: Kayıtlar yüklenemedi
>
> Açıklama: Bağlantı kurulamadı. İnternet bağlantınızı kontrol edip yeniden deneyebilirsiniz.
>
> Düğme: Yeniden dene

### Örnek 2 — Kaydetme sonucu belirsiz

**İstek:** Kısa durum mesajı yaz; emir kipi kullanma.

**Girdi:** Kaydetme isteğinde yanıt zaman aşımına uğradı. İşlemin sunucuda tamamlanıp tamamlanmadığı bilinmiyor. Kullanıcı kayıt listesinden kontrol edebiliyor.

**Nihai çıktı:**

> Kaydetme sonucu doğrulanamadı. Yeniden denemeden önce kaydın listede bulunup bulunmadığını kontrol edebilirsiniz.

### Örnek 3 — E-ticaret: Sepette stok değişikliği

**İstek:** Sepet için uyarı ve düğme etiketi yaz. Hangi ürünün etkilendiği ekranda gösteriliyor; diğer ürünler sepet içinde kalıyor.

**Girdi:** Sepetteki bir ürünün stok adedi sıfıra düştü. Ödeme işlemine devam etmek için bu ürün sepetten çıkarılmalı. Düğme yalnızca stokta bulunmayan ürünü çıkarıyor.

**Kaçınılan anlatım:** “Sepetiniz geçersiz. Baştan başlayın.”

**Nihai çıktı:**

> Uyarı: Bu ürün artık stokta bulunmuyor. Ödemeye devam etmek için sepetten çıkarılması gerekiyor. Diğer ürünler sepetinizde kalır.
>
> Düğme: Ürünü sepetten çıkar

### Örnek 4 — Gayrimenkul: Randevu talebi

**İstek:** Konut gösterimi için randevu talebi gönderildikten sonra gösterilecek durum mesajını yaz.

**Girdi:** Talep alındı. Seçilen saat henüz onaylanmadı. Danışman onayladığında uygulamada bildirim gösterilecek.

**Kaçınılan anlatım:** “Randevunuz kesinleşti, seçtiğiniz saatte sizi bekliyoruz.”

**Nihai çıktı:**

> Randevu talebiniz alındı. Seçtiğiniz saat için danışman onayı bekleniyor. Onaylandığında uygulama üzerinden bildirim alacaksınız.

## Contrastive Examples

| Kaçınılan anlatım | Tercih edilen anlatım | Karar ilkesi |
| --- | --- | --- |
| Bir şeyler ters gitti! | Kayıtlar yüklenemedi. | Bilinen başarısız işlemi adlandır. |
| Yanlış bilgi girdiniz. | E-posta adresi geçerli biçimde değil. | Sorun e-posta biçimiyse alanı belirt; kullanıcıyı suçlama. |
| İşleminiz başarıyla gerçekleştirilmiştir. | Değişiklikler kaydedildi. | Yalnızca başarı doğrulanmışsa somut sonucu yaz. |
| Yetkiniz yok. | Bağlantı kurulamadı. | Neden bağlantıysa yetkisizlik mesajı üretme. |
| Bir daha deneyin. | Yeniden denemeden önce kaydın listede bulunup bulunmadığını kontrol edebilirsiniz. | Yazma sonucunun belirsizliğinde yinelenen işlem riskini dikkate al. |

Hata nedenini bilmeden bu örneklerden bir neden seçme. Sadece bilinen durumu ifade et.
