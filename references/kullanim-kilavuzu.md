# Kullanım kılavuzu

## Kanal kuralları

- İşlemin amacını, gerekli ön koşulları, sıralı adımları ve doğrulanabilir sonucunu ver. Yalnızca ihtiyaç duyulan bölümleri kullan.
- Her numaralı adımda tek ana işlem anlat. Ekran, alan ve düğme adlarını gerçek arayüzle eşleştir.
- Kılavuz adımlarında ve sorun giderme açıklamalarında emir kipi kullanma. İşlemi yapan kişiyi ve sırayı açık tutan bildirme cümleleri kur. Mevcut düğme, menü, alan ve diğer arayüz adları tırnak içinde aynen kalır; bunları izleyen yüklem emir kipinde olmasın.
- Başarı sonucunu bilmeden “İşlem tamamlandı” yazma. Sorun giderme adımları doğrulanmış davranışa dayansın.
- Yetki, zorunlu alan, bağlantı ve onay gibi ön koşulları kısaltma uğruna silme.
- Tanıtım söylemi ekleme; kullanıcının işlemi tamamlaması için gerekli bilgiyi ver.

## Few-shot Prompting

### Örnek 1 — Bildirme cümleleriyle işlem adımları

**İstek:** Kayıt ekleme işlemi için kısa kullanım kılavuzu yaz.

**Girdi:** Kayıt ekleme yetkisi gerekli. Menü “Kayıtlar”. Düğme “Yeni kayıt”. Zorunlu alanlar “Ad” ve “Birim”. Son düğme “Kaydet”. Başarılı kaydetmeden sonra kayıt listede görünür.

**Nihai çıktı:**

> Kayıt ekleme
>
> Bu işlem için kayıt ekleme yetkisi gerekir.
>
> 1. Kullanıcı “Kayıtlar” sayfasını açar.
> 2. “Yeni kayıt” düğmesini seçer.
> 3. “Ad” ve “Birim” alanlarını doldurur.
> 4. “Kaydet” düğmesini seçer.
>
> Başarıyla kaydedilen kayıt listede görünür.

### Örnek 2 — Emir kipi olmadan işlem anlatımı

**İstek:** Rapor oluşturma işlemini emir cümlesi kullanmadan anlat. Gerçek düğme adlarını koru.

**Girdi:** Rapor görüntüleme yetkisi gerekli. “Raporlar” sayfasında başlangıç ve bitiş tarihi seçiliyor. “Rapor oluştur” düğmesi sonuçları aynı sayfada listeliyor.

**Nihai çıktı:**

> Rapor oluşturma
>
> Bu işlem için rapor görüntüleme yetkisi gerekir.
>
> 1. Kullanıcı “Raporlar” sayfasını açar.
> 2. Başlangıç ve bitiş tarihlerini seçer.
> 3. “Rapor oluştur” düğmesini seçer.
>
> Sonuçlar aynı sayfada listelenir.

Mevcut arayüz adındaki emir biçimi, etiketi koruma talimatı nedeniyle alıntı olarak kalır. Örneğin gerçek menü adı “Hemen Başla” ise “Kullanıcı ‘Hemen Başla’ menüsünü açar.” biçimini kullan; menüyü izinsiz yeniden adlandırma. Kullanıcı arayüz etiketlerini de yeniden yazmanı isterse etiket önerisini ayrı bir düzenleme olarak ele al.

### Örnek 3 — Kütüphane: Kitap ayırtma

**İstek:** Kitap ayırtma işlemini kısa bir kullanım kılavuzu olarak yaz. Gerçek ekran etiketlerini koru; adımlarda emir kipi kullanma.

**Girdi:** Aktif üyelik gerekiyor. “Katalog” sayfasında kitap adı aranıyor. Kitabın ayrıntı sayfasındaki “Ayırt” düğmesi talebi oluşturuyor. Başarılı talep “Ayırttıklarım” sayfasında görünüyor. Bu işlem kitabın hemen teslim alınabileceği anlamına gelmiyor; kitap hazır olduğunda e-posta geliyor.

**Kaçınılan anlatım:** “Kitabı seçin, ayırtın ve hemen teslim alın.”

**Nihai çıktı:**

> Kitap ayırtma
>
> Bu işlem için aktif üyelik gerekir.
>
> 1. Kullanıcı “Katalog” sayfasında kitap adını arar.
> 2. Kitabın ayrıntı sayfasını açar.
> 3. “Ayırt” düğmesini seçer.
>
> Başarıyla oluşturulan talep “Ayırttıklarım” sayfasında görünür. Kitap teslim alınmaya hazır olduğunda e-posta gönderilir.

## Contrastive Examples

| Kaçınılan anlatım | Tercih edilen anlatım | Karar ilkesi |
| --- | --- | --- |
| Buradan işlemi yapın. | Kullanıcı “Raporlar” sayfasında başlangıç ve bitiş tarihlerini seçer. | Konum ve eylemi emir vermeden somutlaştır. |
| Zorunlu alanları doldurun. | İşlemin tamamlanması için zorunlu alanların doldurulması gerekir. | Emir kipini kaldırırken zorunluluğu koru; “doldurulabilir” diyerek isteğe bağlı hâle getirme. |
| Sağdaki yeşil düğmeye basın. | İşlem, “Kaydet” düğmesiyle tamamlanır. | Gerçek düğme adı “Kaydet” ise renk ve konum yerine bu adı kullan. |
| Kayıt bilgileri girilir ve işlem tamamlanır. | Kullanıcı “Ad” ve “Birim” alanlarını doldurur. Ardından “Kaydet” düğmesini seçer. | Girdi ile kaydetme adımını bildirme cümleleriyle ayır. |
| Her kullanıcı rapor oluşturabilir. | Bu işlem için rapor görüntüleme yetkisi gerekir. | İşleme özgü yetki koşulunu koru. |
| Sistem sayesinde raporlarınızı zahmetsizce oluşturun. | Rapor oluşturma | Kılavuz başlığında pazarlama ve gereksiz çağrı kullanma. |
