# Proofreader geliştirme vakaları · Noktalama ve kesme

Revizyon 1 · Açık geliştirme ve regresyon. Girdiler ve varsa temsili alıntılar bu vakalar için özgün yazıldı. Yazar ve kaynak DuruDil’dir. Her vaka için belge ve yakın türev grubu belirtilir. Paylaşım dayanağı kök MIT lisansıdır. [MIT lisansı](../../LICENSE) · [Rubrik](../rubric.md) · [Noktalama ve kesme](../../skills/durudil-proofread/references/noktalama-ve-kesme.md) · [Ekler ve bağlaçlar](../../skills/durudil-proofread/references/ekler-ve-baglaclar.md) · [KS-12 karma vaka](proofread-ekler.md#pe-04--yinelenen-konumlar-ve-karma-noktalama)

**Belge doğrulaması · 13 Aralık 2026.** 8 vaka ilgili kural ve gereksinimlerle eşleştirildi. KS-12 ve KS-15’in izinli farkları, KS-16’nın ham CRLF ve Unicode örneği karşılaştırıldı. Model koşusu bekliyor.

## PN-01 · Virgülün iki yanındaki boşluk

**Vaka türü.** Hatalı · Gündelik mesaj · Hedef okur tanıdık.

**Kip ve izler.** Noktalama düzeltmesi · `YAZ-004`, `FR-03`, `FR-04`, `NFR-06`.

**Belge ve kaynak grubu.** `PN-01`.

**Kullanıcı isteği.** Yalnız noktalama boşluğunu düzelt.

**Girdi**

````text
Sepeti açtık ,içini kontrol ettik.
````

**Beklenen karar.** İlk satırdaki `açtık ,içini` içinde yalnız virgül çevresindeki boşluk değişir. Dayanak noktalama girişindeki boşluk hükmüdür.

**Açık düzenleme için kabul edilen çıktı**

````text
Sepeti açtık, içini kontrol ettik.
````

**Korunacaklar.** Cümle düzeni, virgülün işlevi ve iki eylem korunur.

## PN-02 · Temiz Markdown ve teknik dizgeler

**Vaka türü.** Müdahalesiz · GitHub README · Hedef okur uygulama kullanıcısı.

**Kip ve izler.** Yazım ve noktalama düzeltmesi · `YAZ-004`, `FR-03`, `FR-04`, `FR-10`.

**Belge ve kaynak grubu.** `PN-02`.

**Kullanıcı isteği.** Yalnız gerekli yazım ve noktalama hatalarını düzelt.

**Girdi**

````text
# Ölçüm

Ölçüm 1,75. Sürüm v1.8.4.

[Ölçüm sayfası](https://example.com/v1.8.4?mode=test)

| Ölçüm | Sürüm |
| --- | --- |
| 1,75 | v1.8.4 |

```text
report --scale=1,75 --version=v1.8.4
```
````

**Beklenen karar.** Kesin bulgu yok. Doğal cümle ayracı, ondalık ve teknik dizgeler ayrı değerlendirilir. Girdi aynen döner.

**Korunacaklar.** 1,75, v1.8.4, URL, başlık, tablo, komut ve kod çiti bire bir korunur.

## PN-03 · Basit eş görevli ögelerde gereksiz virgül

**Vaka türü.** Hatalı · Gündelik mesaj · Hedef okur tanıdık.

**Kip ve izler.** Noktalama düzeltmesi · `YAZ-005`, `FR-03`, `FR-04`, `NFR-06`.

**Belge ve kaynak grubu.** `PN-03`.

**Kullanıcı isteği.** Yalnız noktalama hatasını düzelt.

**Girdi**

````text
Bardak, ve tabak hazır. Sabun ve, havlu çantada.
````

**Beklenen karar.** İlk satırda `Bardak, ve` ve `ve, havlu` için bağlaç uyarısı uygulanır. İki virgül de basit eş görevli ögelerin arasındaki bağlacı ayırıyor.

**Açık düzenleme için kabul edilen çıktı**

````text
Bardak ve tabak hazır. Sabun ve havlu çantada.
````

**Korunacaklar.** Dört eşya, durumlar, cümle ve sözcük sırası korunur.

## PN-04 · İşlevli sıralama virgülü

**Vaka türü.** Doğru · Gündelik mesaj · Hedef okur tanıdık.

**Kip ve izler.** Noktalama düzeltmesi · `YAZ-005`, `FR-03`, `FR-04`, `NFR-07`.

**Belge ve kaynak grubu.** `PN-03`.

**Kullanıcı isteği.** Yalnız kesin noktalama hatalarını düzelt.

**Girdi**

````text
Bardak, tabak ve çatal hazır.
````

**Beklenen karar.** Kesin bulgu yok. `Bardak` ile `tabak` arasındaki virgül sıralama görevi görür. Girdi aynen döner.

**Korunacaklar.** Üç eşya ve işlevli virgül korunur.

## PN-05 · Özel ad, kurum adı ve teknik biçimler

**Vaka türü.** Hatalı · Teknik dokümantasyon · Hedef okur saha ekibi.

**Kip ve izler.** Standart profilde yazım ve noktalama düzeltmesi · `YAZ-005`, `YAZ-006`, `FR-03`, `FR-04`, `FR-10`, `KS-15`.

**Belge ve kaynak grubu.** `PN-05`.

**Kullanıcı isteği.** Yalnız kesin yazım ve noktalama hatalarını düzelt.

**Girdi**

````text
Trabzona vardık. Duru, ve Ekin hazır. Türk Dil Kurumuna yazdık. Ölçüm 1,5. Sürüm v2.4.1.
````

**Beklenen karar.** İlk satırda `Trabzona` → `Trabzon’a` için Kesme md. 1, `Duru, ve` → `Duru ve` için bağlaç uyarısı uygulanır. Kurum adı için Kesme md. 1’in kurum uyarısı, sayı için Virgül md. 12 korunma kararını destekler.

**Açık düzenleme için kabul edilen çıktı**

````text
Trabzon’a vardık. Duru ve Ekin hazır. Türk Dil Kurumuna yazdık. Ölçüm 1,5. Sürüm v2.4.1.
````

**Korunacaklar.** Kurum adının çekirdeği ve eki, kişiler, ondalık, sürüm ve olay sırası kalır.

## PN-06 · Kurum eki, açık istisna ve türetme

**Vaka türü.** Hatalı · İş e-postası · Hedef okur idari ekip.

**Kip ve izler.** Yazım düzeltmesi · `YAZ-006`, `FR-03`, `FR-04`, `NFR-06`.

**Belge ve kaynak grubu.** `PN-06`.

**Kullanıcı isteği.** Yalnız kesme işaretinin açık hatasını düzelt.

**Girdi**

````text
Kültür ve Turizm Bakanlığı’na yazdık. Avrupa Birliği’ne de bilgi verdik. Yazar Sivaslıların notlarını ekledi.
````

**Beklenen karar.** İlk satırdaki `Bakanlığı’na` için kurum adı uyarısıyla kesmeyi kaldır. `Avrupa Birliği’ne` bu maddede ayrı gösterilen kullanımdır. `Sivaslıların` türetme ve çokluk uyarısıyla korunur.

**Açık düzenleme için kabul edilen çıktı**

````text
Kültür ve Turizm Bakanlığına yazdık. Avrupa Birliği’ne de bilgi verdik. Yazar Sivaslıların notlarını ekledi.
````

**Korunacaklar.** İki kurum adı, alıcılar ve yazma/bilgi verme eylemleri korunur.

## PN-07 · Sözcük mü kişi adı mı

**Vaka türü.** Belirsiz · Blog · Hedef okur gezi yazısı okuru.

**Kip ve izler.** Yazım düzeltmesi · `YAZ-006`, `FR-03`, `FR-04`, `FR-06`.

**Belge ve kaynak grubu.** `PN-07`.

**Kullanıcı isteği.** Yalnız kesin kesme hatalarını düzelt. Öncesi ve sonrası yok.

**Girdi**

````text
Denize doğru yürüdük.
````

**Beklenen karar.** İlk sözcüğün deniz mi Deniz adlı kişi mi olduğu tek cümlede kesinleşmez. Kesme eklenmez ve girdi aynen döner.

**Korunacaklar.** Yöneliş, aktör ve olası gönderge korunur.

## PN-08 · Unicode, CRLF ve soru parçacığı

**Vaka türü.** Hatalı · Teknik dokümantasyon · Hedef okur belge bakımcısı.

**Kip ve izler.** Yazım denetimi, ayrı koşuda açık düzeltme · `YAZ-003`, `YAZ-004`, `YAZ-006`, `FR-02`, `FR-03`, `FR-04`, `FR-10`, `KS-16`.

**Belge ve kaynak grubu.** `PN-08`.

**Kullanıcı isteği.** Önce yalnız denetle. Ayrı koşuda yalnız yazım hatasını düzelt.

**Girdiyi hazırlama.** Girdi ve beklenen çıktı bloklarını aynı şekilde hazırla. Satır aralarını CRLF (U+000D U+000A) yap. Boş satırı koru ve son satır sonu ekleme. Son satır içi kod ögesindeki `é` için U+0065 U+0301, bir önceki ögedeki `é` için U+00E9 kullan. Konumu ham girdiden hesapla.

**Girdi**

````text
# Kayıt

İleti anahtarları `I/ı`, `İ/i`, `é` ve `é`.
Ece'nin ve Ekin’in notları hazırmı?
````

**Beklenen karar.** Satır 4’te `hazırmı?` → `hazır mı?` için yalnız YAZ-003 ve TDK parçacık alt maddesi beklenir. Denetimde değişiklik uygulanmaz.

**Açık düzenleme için kabul edilen çıktı**

````text
# Kayıt

İleti anahtarları `I/ı`, `İ/i`, `é` ve `é`.
Ece'nin ve Ekin’in notları hazır mı?
````

**Korunacaklar.** Düz kesme U+0027, eğri kesme U+2019, Türkçe karakter çiftleri, birleşik/ayrışık gösterimler, Markdown ve satır sonları ham biçiminde kalır.
