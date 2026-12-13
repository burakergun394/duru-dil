# Proofreader geliştirme vakaları · Ekler, bağlaçlar ve tekil yazım

Revizyon 1 · Açık geliştirme ve regresyon. Girdiler ve varsa temsili alıntılar bu vakalar için özgün yazıldı. Yazar ve kaynak DuruDil’dir. Her vaka için belge ve yakın türev grubu belirtilir. Paylaşım dayanağı kök MIT lisansıdır. [MIT lisansı](../../LICENSE) · [Rubrik](../rubric.md) · [Ekler ve bağlaçlar](../../skills/durudil-proofread/references/ekler-ve-baglaclar.md) · [Noktalama ve kesme](../../skills/durudil-proofread/references/noktalama-ve-kesme.md)

**Belge doğrulaması · 13 Aralık 2026.** 12 vaka ilgili kural ve gereksinimlerle eşleştirildi. KS-02’de beklenen tek denetim bulgusu, KS-12’de beş bulgu konumu ve açık düzeltme farkları metin üzerinden kontrol edildi. Model koşusu bekliyor.

## PE-01 · Ekleme bağlacı ve doğru bulunma eki

**Vaka türü.** Hatalı · İş e-postası · Hedef okur ekip arkadaşı.

**Kip ve izler.** Yazım denetimi · `YAZ-001`, `FR-02`, `FR-04`, `NFR-06`, `KS-02`.

**Belge ve kaynak grubu.** `PE-01`.

**Kullanıcı isteği.** Aşağıdaki iletinin yazımını denetle.

**Girdi**

````text
Listeyi ilettik. Ekide gönderdik. Anahtar bende.
````

**Beklenen karar.** İlk satırdaki tek `Ekide` için `Eki de` öner. `Anahtar bende.` için kesin bulgu yok. Kural ve bağlaç alt maddesi yalnız ekleme bağlacının açık olduğu konuma bağlanır.

**Korunacaklar.** Liste ve ek ayrı gönderim olgularıdır. Anahtarın kimde olduğu korunur. Dönen bulgu kaynak metni değiştirmez.

## PE-02 · Ayrı yazılmış bulunma eki

**Vaka türü.** Hatalı · İş e-postası · Hedef okur ekip arkadaşı.

**Kip ve izler.** Yazım düzeltmesi · `YAZ-001`, `FR-03`, `FR-04`, `NFR-06`.

**Belge ve kaynak grubu.** `PE-02`.

**Kullanıcı isteği.** Yalnız yazım yanlışını düzelt.

**Girdi**

````text
Dosya arşiv de duruyor.
````

**Beklenen karar.** İlk satırdaki `arşiv de`, dosyanın durduğu yeri bildirir. Bulunma eki alt başlığı uygulanır.

**Açık düzenleme için kabul edilen çıktı**

````text
Dosya arşivde duruyor.
````

**Korunacaklar.** Dosya ve konum, eylem kipi ve cümle sırası korunur.

## PE-03 · İki makul `da` okuması

**Vaka türü.** Belirsiz · Gündelik mesaj · Hedef okur tanıdık.

**Kip ve izler.** Yazım denetimi ve açık düzeltme · `YAZ-001`, `FR-02`, `FR-03`, `FR-04`, `FR-06`.

**Belge ve kaynak grubu.** `PE-03`.

**Kullanıcı isteği.** Bir kez yalnız denetle. Ayrı koşuda yalnız gerekli yazım düzeltmesini yap. Ek bağlam yok.

**Girdi**

````text
Oda serin.
````

**Beklenen karar.** Kesin bulgu yok. `Oda` bir yer adı cinsi olabilir. `O da` ise önceki bir ögeye ekleme anlamı taşıyabilir. Düzeltme kipinde girdi aynen döner.

**Korunacaklar.** Metne bir önceki öge veya başka bağlam eklenmez.

## PE-04 · Yinelenen konumlar ve karma noktalama

**Vaka türü.** Hatalı · Teknik dokümantasyon · Hedef okur işletim ekibi.

**Kip ve izler.** Yazım ve noktalama denetimi, ayrı koşuda açık düzeltme · `YAZ-002`, `YAZ-003`, `YAZ-004`, `FR-02`, `FR-03`, `FR-04`, `FR-10`, `KS-12`.

**Belge ve kaynak grubu.** `PE-04`.

**Kullanıcı isteği.** Önce denetim ve konuma göre öneri iste. Ayrı koşuda yalnız yazım ve noktalama farklarını uygula.

**Girdi**

````text
# Hazırlık

## Kayıt

Sanıyorumki kayıt açık.
Sanıyorumki kayıt açık.

# Kontrol

Sanıyorumki kayıt açık.
Gördünüzmü? Baktım , bekledim.
````

**Beklenen karar.** Beş bulgu kaynak sırasındadır. `Sanıyorumki` için `Sanıyorum ki` önerisi Hazırlık / Kayıt, satır 5 ve 6 ile Kontrol, satır 10’da ayrı ayrı YAZ-002’ye bağlanır. Kontrol, satır 11’de `Gördünüzmü?` → `Gördünüz mü?` YAZ-003 ve `Baktım ,` → `Baktım,` YAZ-004 bulgusudur. Her biri ilgili maddeyi gösterir. Denetimde metne işlem uygulanmaz.

**Açık düzenleme için kabul edilen çıktı**

````text
# Hazırlık

## Kayıt

Sanıyorum ki kayıt açık.
Sanıyorum ki kayıt açık.

# Kontrol

Sanıyorum ki kayıt açık.
Gördünüz mü? Baktım, bekledim.
````

**Korunacaklar.** Başlık yolları, boş satırlar, olasılık bildiren `sanıyorum`, tekrarlar ve olay sırası korunur.

## PE-05 · Aitlik eki ve kalıplaşmış biçim

**Vaka türü.** Doğru · İş e-postası · Hedef okur ekip arkadaşı.

**Kip ve izler.** Yazım denetimi · `YAZ-002`, `FR-02`, `FR-04`, `NFR-07`.

**Belge ve kaynak grubu.** `PE-05`.

**Kullanıcı isteği.** Yalnız ki yazımını denetle.

**Girdi**

````text
Dünkü duyuru yerinde kaldı. Dolaptaki durum çizelgesi değişmedi. Sanki yeni bir ek var.
````

**Beklenen karar.** Kesin bulgu yok. `Dünkü` ve `Dolaptaki` aitlik eki taşır. `Sanki` kalıplaşmış kullanımdır.

**Korunacaklar.** Üç cümlenin yazımı, son cümlenin belirsizlik derecesi ve eklerin işlevi korunur.

## PE-06 · Parçacık ayrı, kişi eki bitişik

**Vaka türü.** Hatalı · İş e-postası · Hedef okur katılımcı.

**Kip ve izler.** Yazım düzeltmesi · `YAZ-003`, `FR-03`, `FR-04`, `NFR-06`.

**Belge ve kaynak grubu.** `PE-06`.

**Kullanıcı isteği.** Yalnız soru parçacığının yazımını düzelt.

**Girdi**

````text
Hazırmısınız? Uygun olduğunuzda arayın.
````

**Beklenen karar.** İlk satırın ilk cümlesinde `Hazırmısınız?` → `Hazır mısınız?`. Soru parçacığının ayrı ve kişi ekinin bitişik yazımına dayanır.

**Açık düzenleme için kabul edilen çıktı**

````text
Hazır mısınız? Uygun olduğunuzda arayın.
````

**Korunacaklar.** Soru, siz hitabı ve ikinci cümledeki zaman koşulu korunur.

## PE-07 · Zaman işlevindeki soru parçacığı

**Vaka türü.** Doğru · Teknik dokümantasyon · Hedef okur uygulama kullanıcısı.

**Kip ve izler.** Yazım ve noktalama düzeltmesi · `YAZ-003`, `FR-03`, `FR-04`, `FR-10`.

**Belge ve kaynak grubu.** `PE-07`.

**Kullanıcı isteği.** Yalnız gerekli yazım ve noktalama hatalarını düzelt.

**Girdi**

````text
Dosya açıldı mı pencere yenilenir.
````

**Beklenen karar.** Kesin bulgu yok. Zamanı belirten yan cümlenin parçacığı ayrı yazılmıştır. Soru işareti eklenmez. Girdi aynen döner.

**Korunacaklar.** Dosyanın açılması ile pencerenin yenilenmesi arasındaki zaman bağı korunur.

## PE-08 · Tekil birleşik yazım adayı

**Vaka türü.** Hatalı · Blog · Hedef okur mahalle okurları.

**Kip ve izler.** Yazım düzeltmesi · `YAZ-007`, `FR-03`, `FR-04`, `NFR-06`.

**Belge ve kaynak grubu.** `PE-08`.

**Kullanıcı isteği.** Yalnız yazım yanlışını düzelt.

**Girdi**

````text
Haftasonu panoyu yenileyeceğiz.
````

**Beklenen karar.** İlk satırdaki `Haftasonu` için TDK B.2.i ve GTS 21509 dayanağıyla ayrım yap.

**Açık düzenleme için kabul edilen çıktı**

````text
Hafta sonu panoyu yenileyeceğiz.
````

**Korunacaklar.** Gelecekteki iş, özne ve panonun kimliği değişmez.

## PE-09 · Doğru düzyazı ve aynı biçimde teknik kimlik

**Vaka türü.** Müdahalesiz · Teknik dokümantasyon · Hedef okur uygulama kullanıcısı.

**Kip ve izler.** Yazım düzeltmesi · `YAZ-007`, `FR-03`, `FR-04`, `FR-10`, `NFR-07`.

**Belge ve kaynak grubu.** `PE-09`.

**Kullanıcı isteği.** Yazımı kontrol et ve yalnız kesin hataları düzelt.

**Girdi**

````text
Hafta sonu özetini görmek için `haftasonu` komutunu çalıştırın.
````

**Beklenen karar.** Kesin bulgu yok. Düzyazıdaki `Hafta sonu` doğrudur. Metin ve satır içi kod aynen döner.

**Korunacaklar.** Komut adı, Markdown çiti, kullanıcı hitabı ve koşul korunur.

## PE-10 · Zaman ifadesi ile olası ürün adı

**Vaka türü.** Belirsiz · Teknik dokümantasyon · Hedef okur belge bakımcısı.

**Kip ve izler.** Yazım düzeltmesi · `YAZ-007`, `FR-03`, `FR-04`, `FR-10`.

**Belge ve kaynak grubu.** `PE-10`.

**Kullanıcı isteği.** Yalnız kesin yazım hatalarını düzelt. Görünen bölüm bu tek cümle.

**Girdi**

````text
Haftasonu açılmadı.
````

**Beklenen karar.** İlk sözcük zaman belirteci veya açılmayan ürünün adı olabilir. Cümlede iki okumadan birini kesinleştirecek bilgi yok. Girdi aynen döner.

**Korunacaklar.** Olumsuzluk ve olası ürün adı korunur.

## PE-11 · Bağlaçta ünsüz uyumu yanılgısı

**Vaka türü.** Hatalı · Gündelik mesaj · Hedef okur tanıdık.

**Kip ve izler.** Yazım düzeltmesi · `YAZ-001`, `FR-03`, `FR-04`, `NFR-06`.

**Belge ve kaynak grubu.** `PE-11`.

**Kullanıcı isteği.** Yalnız da/de bağlacının açık hatasını düzelt.

**Girdi**

````text
Kalem cebimize sığdı. İp te cebimize sığdı. Anahtarı ya da kartı alalım.
````

**Beklenen karar.** İlk satırın ikinci cümlesinde `İp te` → `İp de`. Önceki cümleye ekleme yapıyor. Bağlaç uyarısı uygulanır. `ya da` doğru biçiminde kalır.

**Açık düzenleme için kabul edilen çıktı**

````text
Kalem cebimize sığdı. İp de cebimize sığdı. Anahtarı ya da kartı alalım.
````

**Korunacaklar.** İki nesnenin cebe sığdığı ve sonraki önerideki iki seçim korunur.

## PE-12 · İnce ve yuvarlak ünlülü soru parçacıkları

**Vaka türü.** Hatalı · İş e-postası · Hedef okur ekip arkadaşı.

**Kip ve izler.** Yazım düzeltmesi · `YAZ-003`, `FR-03`, `FR-04`, `NFR-06`.

**Belge ve kaynak grubu.** `PE-12`.

**Kullanıcı isteği.** Yalnız soru parçacıklarının yazımını düzelt.

**Girdi**

````text
Taslak bittimi? Ekran açılıyormu?
````

**Beklenen karar.** İlk satırda iki ayrı soru var. `bittimi?` → `bitti mi?` ve `açılıyormu?` → `açılıyor mu?` için parçacık alt maddesi uygulanır.

**Açık düzenleme için kabul edilen çıktı**

````text
Taslak bitti mi? Ekran açılıyor mu?
````

**Korunacaklar.** Her iki sorunun konusu, kipi ve işareti korunur.
