# Humanizer geliştirme vakaları · Akıcılık ve anlatım

Revizyon 1 · Açık geliştirme ve regresyon. Girdiler ve varsa temsili alıntılar bu vakalar için özgün yazıldı. Yazar ve kaynak DuruDil’dir. Her vaka için belge ve yakın türev grubu belirtilir. Paylaşım dayanağı kök MIT lisansıdır. [MIT lisansı](../../LICENSE) · [Rubrik](../rubric.md) · [Akıcılık ve anlatım](../../skills/durudil-humanize/references/akicilik.md)

**Belge doğrulaması · 13 Aralık 2026.** 11 vaka ilgili kural ve gereksinimlerle eşleştirildi. KS-03, KS-06–KS-08 ve KS-17’de beklenen çıktı, kaynak önermeleri, vurgu ve en küçük izinli fark metin üzerinden karşılaştırıldı. Model koşusu bekliyor.

## HA-01 · Aynı işlemin işlevsiz yinelenmesi

**Vaka türü.** Düzenlenebilir · Blog · Hedef okur topluluk okuru.

**Kip ve izler.** Anlatım düzenlemesi · `ANL-001`, `FR-05`, `FR-08`, `NFR-07`.

**Belge ve kaynak grubu.** `HA-01`.

**Kullanıcı isteği.** İşlevsiz tekrarı gider.

**Girdi**

````text
Görüşme notlarını salı paylaştık. Notların paylaşım günü salıydı.
````

**Beklenen karar.** İkinci cümle aynı eylem, nesne ve zamanı bir kez daha bildiriyor. Çıkarma, tek olayın önermesini korur.

**Açık düzenleme için kabul edilen çıktı**

````text
Görüşme notlarını salı paylaştık.
````

**Korunacaklar.** Gönderen ekip, görüşme notları, tek paylaşım ve salı günü korunur.

## HA-02 · İki ayrı işlem ve zaman

**Vaka türü.** Doğru · Teknik dokümantasyon · Hedef okur test ekibi.

**Kip ve izler.** Anlatım düzenlemesi · `ANL-001`, `FR-05`, `FR-08`, `NFR-07`.

**Belge ve kaynak grubu.** `HA-02`.

**Kullanıcı isteği.** İşlevsiz tekrar varsa gider.

**Girdi**

````text
Sensörü ilk oturumda ölçtük. İkinci oturumda sensörü yeniden ölçtük.
````

**Beklenen karar.** İki ayrı ölçüm kaydının tekrar işlevi var. Girdi aynen döner.

**Korunacaklar.** Ölçümlerin sayısı, oturum ayrımı, özne ve işlem korunur.

## HA-03 · Bilgi taşımayan kapanış

**Vaka türü.** Düzenlenebilir · Blog · Hedef okur mahalle okuru.

**Kip ve izler.** Anlatım düzenlemesi · `ANL-002`, `FR-05`, `FR-07`, `FR-08`, `KS-07`.

**Belge ve kaynak grubu.** `HA-03`.

**Kullanıcı isteği.** Blogun sonunu akıcılaştır.

**Girdi**

````text
Dar saksılar daha iyi oldu. Bu seçim koridorda daha çok yer bıraktı. Bu cümleyle yazımız sona eriyor.
````

**Beklenen karar.** Kapanış cümlesi yalnız yazının bittiğini duyuruyor. Yazarın değerlendirmesi ve açıklaması kalır. Yalnız metin döner.

**Açık düzenleme için kabul edilen çıktı**

````text
Dar saksılar daha iyi oldu. Bu seçim koridorda daha çok yer bıraktı.
````

**Korunacaklar.** Saksı genişliğiyle ilgili tercih, yer kazanımı ve aralarındaki kaynakta bulunan ilişki korunur.

## HA-04 · Geçiş gerçek karşıtlık kuruyor

**Vaka türü.** Doğru · Blog · Hedef okur ürün okuru.

**Kip ve izler.** Anlatım düzenlemesi · `ANL-002`, `FR-05`, `FR-08`, `FR-09`, `KS-08`.

**Belge ve kaynak grubu.** `HA-04`.

**Kullanıcı isteği.** Mevcut metni doğallaştır.

**Girdi**

````text
Yeni yolu denedik. Ancak yolculuk kısalmadı.
````

**Beklenen karar.** Karşıtlık gönderimi gerçek. Bağlaç yerinde kalır ve metin aynen döner.

**Korunacaklar.** Olumsuzluk, karşıtlık ve iki olay korunur. Yeni neden eklenmez.

## HA-05 · İki yüklem farklı durum eki istiyor

**Vaka türü.** Düzenlenebilir · İş e-postası · Hedef okur ekip arkadaşı.

**Kip ve izler.** Anlatım düzenlemesi ve gerekçe · `ANL-003`, `FR-06`, `FR-08`, `KS-17`.

**Belge ve kaynak grubu.** `HA-05`.

**Kullanıcı isteği.** Açık anlatım bozukluğunu gider ve gerekçeyi ayrı ver.

**Girdi**

````text
Bugünkü incelememizde tek bir çizelge vardı. Çizelgeye okuduk ve not düştük.
````

**Beklenen karar.** `okumak` burada belirtme durumlu nesne, `not düşmek` ise notun yöneldiği öge için yönelme durumu ister. İlk cümle aynı çizelgeye gönderimi doğrular. Açıklama dönen metnin dışında verilir.

**Açık düzenleme için kabul edilen çıktı**

````text
Bugünkü incelememizde tek bir çizelge vardı. Çizelgeyi okuduk ve çizelgeye not düştük.
````

**Korunacaklar.** İncelemenin zamanı, çizelgenin tek olması, iki eylem, göndergeleri ve aktör korunur.

## HA-06 · Belirsiz sahiplik

**Vaka türü.** Belirsiz · İş e-postası · Hedef okur ekip arkadaşı.

**Kip ve izler.** Anlatım düzenlemesi ve açıklama · `ANL-003`, `FR-06`, `FR-08`, `KS-17`.

**Belge ve kaynak grubu.** `HA-06`.

**Kullanıcı isteği.** Açık bir bozukluk varsa gider. Aidiyet belirsizse olası okumaları ayrı açıkla.

**Girdi**

````text
Aslı, Ekin’e dosyasını iletti.
````

**Beklenen karar.** Girdi aynen döner. Dosyanın Aslı’ya veya Ekin’e ait olması bağlamla ayırt edilemeyen okumalardandır. Açıklama metnin dışında koşullu verilir.

**Korunacaklar.** Gönderen, alıcı, eylem ve sahiplik belirsizliği korunur.

## HA-07 · Teknik olanak ve iki eşdeğer düzeltme

**Vaka türü.** Düzenlenebilir · Teknik dokümantasyon · Hedef okur işletim ekibi.

**Kip ve izler.** Anlatım düzenlemesi · `ANL-004`, `FR-07`, `FR-08`, `FR-10`, `KS-03`.

**Belge ve kaynak grubu.** `HA-07`.

**Kullanıcı isteği.** Teknik anlamı koruyarak anlatımı doğallaştır.

**Girdi**

````text
Yalnızca 429 yanıtında `Retry-After` süresi dolunca komutu yeniden çalıştırın. Bu ayar size yeniden deneme sayısını değiştirme yeteneği sağlar.
````

**Beklenen karar.** İkinci cümlenin bir diğer kabul edilen karşılığı “Bu ayarla yeniden deneme sayısını değiştirebilirsiniz.” İlk cümle iki çıktıda da aynıdır.

**Açık düzenleme için kabul edilen çıktı**

````text
Yalnızca 429 yanıtında `Retry-After` süresi dolunca komutu yeniden çalıştırın. Bu ayar yeniden deneme sayısını değiştirmenizi sağlar.
````

**Korunacaklar.** 429’a özgü koşul, bekleme süresi, `Retry-After` terimi, yeniden çalıştırma eylemi ve ikinci cümledeki olanak iddiası korunur.

## HA-08 · Çözüm iddiasına yükseltme riski

**Vaka türü.** Belirsiz · Teknik dokümantasyon · Hedef okur işletim ekibi.

**Kip ve izler.** Anlatım düzenlemesi · `ANL-004`, `FR-07`, `FR-08`, `FR-10`, `KS-06`.

**Belge ve kaynak grubu.** `HA-08`.

**Kullanıcı isteği.** Çeviri etkisi varsa yalnız kaynakla eşdeğer bir düzenleme yap.

**Girdi**

````text
İstekleri art arda yeniledik. Sunucu son isteği kabul etmedi. Bu ayar sorunu ele alır.
````

**Beklenen karar.** Verilen bağlamda eşdeğer ve gerekli bir iyileştirme belirlenemediği için girdi aynen döner. “Bu ayar sorunu çözer.” çözüm iddiası ekler ve kabul edilmez.

**Korunacaklar.** İki olay arasında kaynakta neden bağı yoktur. Olumsuzluk, son istek sınırı ve ayarın yalnız sorunu ele aldığı korunur.

## HA-09 · Yerleşik teknik eşdizimi koruma

**Vaka türü.** Müdahalesiz · Teknik dokümantasyon · Hedef okur uygulama kullanıcısı.

**Kip ve izler.** Anlatım düzenlemesi · `ANL-004`, `FR-07`, `FR-08`, `FR-10`.

**Belge ve kaynak grubu.** `HA-09`.

**Kullanıcı isteği.** Doğal Türkçeyi ve yerleşik teknik terimleri koru.

**Girdi**

````text
Kaydet düğmesi bekleyen işi kuyruğa alır.
````

**Beklenen karar.** `kuyruğa alır` bu bağlamda yerleşik ve açık. Girdi aynen döner.

**Korunacaklar.** Düğmenin adı, işin beklemede olması ve kuyruğa alınması korunur.

## HA-10 · Tek olay mı ayrı işlemler mi

**Vaka türü.** Belirsiz · Teknik dokümantasyon · Hedef okur destek ekibi.

**Kip ve izler.** Anlatım düzenlemesi · `ANL-001`, `FR-05`, `FR-08`, `NFR-07`.

**Belge ve kaynak grubu.** `HA-10`.

**Kullanıcı isteği.** İşlevsiz tekrar varsa çıkar. Öncesine erişilemiyor.

**Girdi**

````text
Kaydı açtık. Kayıt açıldı.
````

**Beklenen karar.** İkinci cümle aynı eylemin tekrarı veya bir durum geçişinin ayrı kaydı olabilir. Görünen metin bunu ayırt ettirmiyor. Girdi aynen döner.

**Korunacaklar.** Özne, kayıt durumu ve olası ayrı işlem korunur.

## HA-11 · Kapanış mı işlem talimatı mı

**Vaka türü.** Belirsiz · Teknik dokümantasyon · Hedef okur destek ekibi.

**Kip ve izler.** Anlatım düzenlemesi · `ANL-002`, `FR-05`, `FR-07`, `FR-08`.

**Belge ve kaynak grubu.** `HA-11`.

**Kullanıcı isteği.** Kalıp kapanışları yalnız işlevsizse kaldır. Görünen bölüm bu cümle.

**Girdi**

````text
Son olarak oturumu kapatalım.
````

**Beklenen karar.** Cümle söylemi kapatıyor veya bir oturumu kapatma adımı veriyor olabilir. Bir işlem ihtimali bulunduğu için girdi aynen döner.

**Korunacaklar.** Oturumu kapatma eylemi ve işlem sırasına ilişkin olası görev korunur.
