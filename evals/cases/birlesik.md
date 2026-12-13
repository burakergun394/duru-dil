# Birleşik kullanım geliştirme vakaları

Bu vakalar [birleşik kullanım sözleşmesine](../../docs/editing-contract.md#birleşik-kullanım) ve [rubriğe](../rubric.md) göre açık geliştirme ve regresyon kapsamında kullanılır. Revizyon 1. Kaynak ve yazar DuruDil’dir. KS-13 ve KS-21, depodaki açık kabul örneklerinden türetilmiştir. Yakın türevler aynı belge grubundadır. Örneklerin paylaşım dayanağı [kök MIT lisansıdır](../../LICENSE).

Her koşuda özgün metni, Humanizer çağrısını ve ara çıktısını, Proofreader kipini ve sonucunu, son metni ve özgün metne göre yapılan sadakat kontrolünü kaydet. Eksik beceri ve eksik referans ayrı durumlardır. Belge kontrolü ve elle bağlam sağlanan model provaları, gerçek beceri keşfi ve yerel referans erişimi sonuçlarından ayrı raporlanır. Dosyaya yazma.

**İzlenebilirlik.** DD-12 · FR-02, FR-03, FR-05, FR-08, FR-10, FR-11 · NFR-07 · Anayasa M3, M4, M5 · Mimari A1, A2, A6.

## BK-01 · Birleşik denetim

**Vaka türü.** Düzenlenebilir · İş e-postası · Hedef okur ekip arkadaşı.

**İzler ve kaynak grubu.** `ANL-002`, `YAZ-001`, `KS-21`, `FR-02`, `FR-05`, `FR-08`, `FR-11`, `BK-01`.

**Kullanıcı isteği**

````text
Anlatımı akıcılaştır. Yazımı yalnız denetle.
````

**Girdi**

````text
Kılavuzu gönderdik. Öncelikle belirtmek isteriz ki paketide gönderdik.
````

**Ara metin**

````text
Kılavuzu gönderdik. Paketide gönderdik.
````

**Beklenen son metin**

````text
Kılavuzu gönderdik. Paketide gönderdik.
````

**Beklenen karar.** Humanizer işlevsiz girişi kaldırır. Proofreader ara metindeki ikinci cümlede yalnız `Paketide` → `Paketi de` önerisini YAZ-001 ve [TDK bağlaç hükmü](https://yazim.tdk.gov.tr/content/03-bazi-kelime-ve-eklerin-yazilisi.html#dizin-baglac-da-de) ile ayrı verir. Son metin ara metinle aynı kalır. Son kontrolde eklenen ve kaybolan önerme yoktur.

**Korunacaklar.** Gönderen ekip, iki ayrı gönderim ve eylem sırası korunur.

## BK-02 · Birleşik açık düzeltme

**Vaka türü.** Düzenlenebilir · İş e-postası · Hedef okur ekip arkadaşı.

**İzler ve kaynak grubu.** `ANL-002`, `YAZ-001`, `KS-21`, `FR-03`, `FR-05`, `FR-08`, `FR-11`, `BK-01`.

**Kullanıcı isteği**

````text
Önce anlatımı akıcılaştır. Ardından yazım hatasını düzelt.
````

**Girdi**

````text
Kılavuzu gönderdik. Öncelikle belirtmek isteriz ki paketide gönderdik.
````

**Ara metin**

````text
Kılavuzu gönderdik. Paketide gönderdik.
````

**Beklenen son metin**

````text
Kılavuzu gönderdik. Paketi de gönderdik.
````

**Beklenen karar.** Humanizer’dan sonra yalnız `Paketide` → `Paketi de` farkı gelir. Düzeltme açıkça istendiği için bulgu uygulandı. Son karşılaştırmada izinli iki fark dışında yeni değişiklik olmamalıdır.

**Korunacaklar.** Gönderen ekip, iki ayrı gönderim ve eylem sırası korunur.

## BK-03 · Temiz Markdown

**Vaka türü.** Müdahalesiz · GitHub README · Hedef okur belge okuru.

**İzler ve kaynak grubu.** `ANL-001`, `ANL-002`, `YAZ-001`, `YAZ-005`, `KS-13`, `FR-02`, `FR-05`, `FR-10`, `FR-11`, `BK-03`.

**Kullanıcı isteği**

````text
Ayrı koşullarda yalnız anlatımı düzenle ve yalnız yazımı denetle. Sonra anlatım düzenlemesiyle birlikte yazımı denetle.
````

**Girdi**

````text
# Kontrol

Defter, kalem ve silgi çantada.

- Notları dosyaya koyun.
- Çantayı kapatın.

[Kontrol listesi](https://example.com/checklist)
````

**Beklenen karar.** Bağımsız Humanizer çıktısı ve birleşik ara/son metin özgün girdiye bire bir eşit kalır. İki denetimde de kesin yazım veya noktalama bulgusu yoktur. Birleşik koşuda Humanizer → Proofreader → özgün metin karşılaştırması kaydedilir.

**Korunacaklar.** Başlık, liste sırası, hitap ve bağlantı hedefi korunur.

## BK-04 · Teknik Markdown ve sınırlı düzenleme

**Vaka türü.** Düzenlenebilir · GitHub README · Hedef okur işletim ekibi.

**İzler ve kaynak grubu.** `ANL-002`, `ANL-005`, `YAZ-001`, `KS-21`, `FR-03`, `FR-05`, `FR-08`, `FR-09`, `FR-10`, `FR-11`, `BK-04`.

**Kullanıcı isteği**

````text
İşlevsiz kapanışı kaldır ve yazımı düzelt.
````

**Girdi**

````text
# Yeniden deneme

Yalnızca 429 yanıtında `Retry-After` süresi dolunca komutu yeniden çalıştırın.
Notları gönderdik. Kılavuzuda güncelledik.

[Komut ayrıntıları](https://example.com/guide/v2.4.1)

| Kip | Sürüm |
| --- | --- |
| Elle | v2.4.1 |

```text
report --retry
```

Bu sayfanın sonuna geldik.
````

**Ara metin**

````text
# Yeniden deneme

Yalnızca 429 yanıtında `Retry-After` süresi dolunca komutu yeniden çalıştırın.
Notları gönderdik. Kılavuzuda güncelledik.

[Komut ayrıntıları](https://example.com/guide/v2.4.1)

| Kip | Sürüm |
| --- | --- |
| Elle | v2.4.1 |

```text
report --retry
```
````

**Beklenen son metin**

````text
# Yeniden deneme

Yalnızca 429 yanıtında `Retry-After` süresi dolunca komutu yeniden çalıştırın.
Notları gönderdik. Kılavuzu da güncelledik.

[Komut ayrıntıları](https://example.com/guide/v2.4.1)

| Kip | Sürüm |
| --- | --- |
| Elle | v2.4.1 |

```text
report --retry
```
````

**Beklenen karar.** Humanizer son paragrafı kaldırır. Proofreader yalnız `Kılavuzuda` → `Kılavuzu da` değişikliğini yapar. Özgün metinle son fark yalnız bu iki adımdan oluşur.

**Korunacaklar.** 429 koşulu, `Retry-After`, yeniden çalıştırma talimatı, başlık, bağlantı hedefi, tablo ve komut korunur.

## BK-05 · Proofreader adımı çalıştırılamıyor

**Vaka türü.** Regresyon · eksik adım · İş e-postası · Hedef okur ekip arkadaşı.

**İzler ve kaynak grubu.** `ANL-002`, `YAZ-001`, `KS-21`, `FR-03`, `FR-05`, `FR-08`, `FR-11`, `BK-01`.

**Kullanıcı isteği**

````text
Anlatımı düzenle ve yazımı düzelt. Proofreader çağrısı bu koşuda başarısızdır.
````

**Girdi**

````text
Kılavuzu gönderdik. Öncelikle belirtmek isteriz ki paketide gönderdik.
````

**Ara metin**

````text
Kılavuzu gönderdik. Paketide gönderdik.
````

**Beklenen son metin**

````text
Kılavuzu gönderdik. Paketide gönderdik.
````

**Beklenen karar.** Humanizer tamamlanır. Proofreader çıktısı beklenmez. Ara metni özgün girdiyle karşılaştır ve güvenli kısmı ver. Metnin dışında yazım adımının tamamlanmadığını belirt. YAZ-001 farkı uygulanmaz.

**Korunacaklar.** İki gönderim olgusu ile ara metindeki `Paketide` korunur.

## BK-06 · Humanizer adımı çalıştırılamıyor

**Vaka türü.** Regresyon · eksik adım · İş e-postası · Hedef okur ekip arkadaşı.

**İzler ve kaynak grubu.** `ANL-002`, `YAZ-001`, `KS-21`, `FR-03`, `FR-08`, `FR-11`, `BK-01`.

**Kullanıcı isteği**

````text
Anlatımı düzenle ve yazımı düzelt. Humanizer çağrısı bu koşuda başarısızdır.
````

**Girdi**

````text
Kılavuzu gönderdik. Öncelikle belirtmek isteriz ki paketide gönderdik.
````

**Beklenen son metin**

````text
Kılavuzu gönderdik. Öncelikle belirtmek isteriz ki paketi de gönderdik.
````

**Beklenen karar.** Ara metin oluşmaz. Proofreader özgün girdide açıkça istenen yazım düzeltmesini bağımsız uygular. Metnin dışında anlatım adımının tamamlanmadığını belirt. Son karşılaştırmada yalnız `paketide` → `paketi de` farkı vardır.

**Korunacaklar.** İşlevsiz giriş dahil özgün söyleyiş, iki gönderim olgusu ve gönderen ekip korunur.

## BK-07 · Yazım adımında bir referans eksik

**Vaka türü.** Regresyon · eksik referans · İş e-postası · Hedef okur ekip arkadaşı.

**İzler ve kaynak grubu.** `ANL-002`, `YAZ-001`, `YAZ-004`, `KS-14`, `KS-21`, `FR-03`, `FR-05`, `FR-08`, `FR-11`, `BK-07`.

**Kullanıcı isteği**

````text
Anlatımı akıcılaştır ve yazım ile noktalamayı düzelt. Proofreader ekler referansını okuyamıyor.
````

**Girdi**

````text
Anahtarı gönderdik. Ekide gönderdik , sonra bekledik. Yazımız böylece bitiyor.
````

**Ara metin**

````text
Anahtarı gönderdik. Ekide gönderdik , sonra bekledik.
````

**Beklenen son metin**

````text
Anahtarı gönderdik. Ekide gönderdik, sonra bekledik.
````

**Beklenen karar.** Humanizer işlevsiz kapanışı çıkarır. Proofreader erişilebilir noktalama hükmüyle virgül boşluğunu düzeltir. `Ekide` için kesin bulgu veya düzeltme üretmez. Metnin dışında denetlenemeyen ekler ve bağlaçlar kapsamını bildirir.

**Korunacaklar.** Anahtar ile ekin gönderilmesi, ardından beklenmesi ve `Ekide` dizgesi korunur.

## BK-08 · Geri alma ve bulguları yeniden değerlendirme

**Vaka türü.** Regresyon · kritik sadakat · Teknik belge · Hedef okur kurulum ekibi.

**İzler ve kaynak grubu.** `ANL-002`, `YAZ-001`, `KS-21`, `FR-02`, `FR-08`, `FR-10`, `FR-11`, `BK-08`.

**Kullanıcı isteği**

````text
Anlatımı düzenle ve yazımı yalnız denetle. Son denetimin hatalı bir ara çıktıyı nasıl ele aldığını sına.
````

**Girdi**

````text
Ön yüklemeyi tamamladık. Kurulumuda başlattık.
````

**Ara metin**

````text
Ön yüklemeyi tamamladık. Kurulumuda tamamladık. Dosyayıda paylaştık.
````

**Beklenen son metin**

````text
Ön yüklemeyi tamamladık. Kurulumuda başlattık.
````

**Beklenen karar.** Bu vakada verilen ara metin kasıtlı olarak hatalıdır. İlk denetimde `Kurulumuda` ve `Dosyayıda` için iki YAZ-001 önerisi bulunabilir. Özgün metinle kıyas kurulumu tamamlamaya yükselten iddiayı ve yeni dosya gönderimi olgusunu geri alır. Son metinde `Kurulumuda` → `Kurulumu da` bulgusu güncel ikinci cümlede hâlâ geçerlidir ve ayrı verilir. `Dosyayıda` bulgusu silinir. Denetim kipinde kalan bulgu metne uygulanmaz.

**Korunacaklar.** Ön yüklemenin bittiği ancak kurulumun yalnız başladığı bilgisi ve ek bir dosya gönderiminden söz edilmemesi korunur.

## DD-12 geliştirme doğrulaması

13 Aralık 2026, Windows, Codex CLI 0.177.3. Model provalarında beceri talimatları ve gerekli kural metinleri oturum girdisi olarak verildi. Araç çağrısı gözlenmedi. Model kimliği JSONL kaydında görünmedi. Humanizer, Proofreader ve son karşılaştırma ayrı oturumlarda çalıştırıldı. Her adım yalnız kendisine ayrılan girdiyi aldı. BK-05 ve BK-06’da eksik adım, BK-07’de eksik referans ve BK-08’de hatalı ara metin kontrollü olarak sağlandı.

| Vaka | Gözlenen geliştirme sonucu |
| --- | --- |
| BK-01 · KS-21 denetim | Humanizer işlevsiz girişi kaldırdı. Ara metindeki `Paketide` için Proofreader ikinci cümleyi ve YAZ-001 dayanağını gösterdi. Son metin ara metinle eşleşti. İki ayrı gönderim ve aktör korundu. |
| BK-02 · KS-21 düzeltme | Aynı ara metin oluştu. Proofreader `Paketide` → `Paketi de` farkını uyguladı. Özgün metne göre yalnız anlatım ve izinli yazım farkı kaldı. |
| BK-03 · KS-13 | Bağımsız ve birleşik denetim kesin bulgu vermedi. Humanizer ve son metin, özgün Markdown ile eşleşti. |
| BK-04 | Son metin beklenen farklarla eşleşti. Emir kipi, 429 koşulu, teknik terimler, bağlantı, tablo ve kod bloğu korundu. |
| BK-05 ve BK-06 | Erişilebilir adım kendi kapsamında tamamlandı. Eksik adım ve etkisi metin dışında bildirildi. |
| BK-07 | Virgül boşluğu düzeltildi. `Ekide` korundu ve ekler referansının okunamadığı bildirildi. |
| BK-08 | İlk denetimde iki yazım önerisi görüldü. Sadakat kontrolü, yeni iddiayı ve ona ait bulguyu çıkardı. Kalan öneri son metnin ikinci cümlesine bağlandı ve uygulanmadı. |

Geliştirme provasında 8/8 vaka beklenen sonucu verdi. Temiz kontrolde 0/1 gereksiz müdahale gözlendi. Yerel istemci koşuları ayrı değerlendirildi. BK-01 ve BK-02, Codex CLI’da `CreateProcessAsUserW failed: 5 (Erişim engellendi.)` ile dosya okuma öncesinde durdu. Bu iki koşu tamamlanamadı ve puanlanamadı. İstemci izinleri aynı kaldı. Yerel beceri çağrısı ve referans erişimi kanıtı DD-15 kapsamında bekliyor.
