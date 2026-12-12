# DuruDil uygulama planı

**Durum** — Uygulama planı ve AK-01–AK-07 önerileri bakımcı tarafından onaylandı. Uygulama ve değerlendirme henüz yapılmadı. İş sırası, kabul ölçütleri ve görev durumları [görev listesinde](tasks.md) izlenir.

## 1. Kapsam ve spesifikasyon incelemesi

İlk sürüm, kullanıcı tarafından sağlanan kısa veya orta uzunlukta Türkçe düz metni ve Markdown’ı düzenler. Bağımsız `durudil-humanize` ve `durudil-proofread`, istek üzerine sıralı birleşik kullanım ve iki kipli sohbet istemi teslim edilir. Teknik belge ve GitHub README, profesyonel e-posta, blog ve duyuru birincil türlerdir. Akademik ve gündelik örnekler doğal yapıları korumayı sınar. Sosyal medya vakası keşif kapsamındadır. [README](../README.md) · [Mimari §1–3](architecture.md) · [Spesifikasyon §1, §4](specification.md)

Çekirdek, Agent Skills biçiminde Markdown ve yerel referanslardan oluşur. İlk dağıtım aynı Git etiketindeki iki beceri klasörü ve sohbet istemidir. Sıfırdan üretim, otomatik dosya yazımı, toplu düzenleme, dedektör kullanımı, tam sözlük veya dil bilgisi motoru, eklenti ve MCP ilk sürüm kapsamı dışındadır. Daha geniş tür ve istemci desteği ayrı kanıt ister. [Mimari §3–5](architecture.md) · [Araştırma özeti](../research/research-summary.md)

| Spesifikasyon noktası | Onaylı uygulama kararı |
| --- | --- |
| FR-02, KS-12 · Yinelenen bulgunun konumu | Özgün parça ve bölüm yolu verilir. Aynı bölümde tekrar ediyorsa satır veya tekrar sırası eklenir. Vaka aynı bölümde iki özdeş bulguyu ayrı eşler. |
| FR-03, FR-05, FR-10 · Markdown bütünlüğü | Temiz girdi bire bir döner. Değişen belgede izinli düzyazı farkları, yapısal bütünlük ve korunan dizgeler ayrı denetlenir. İstemcinin taşıma sırasında yaptığı normalizasyon ayrı kaydedilir. |
| FR-11, KS-21 · Birleşik sıra | Görülebilir çağrı sırası, Humanizer ara çıktısı ve özgün metne göre son fark kaydedilir. Gerekirse aynı iş için iki beceri sırayla açıkça çağrılır. |
| FR-12, NFR-05 · Sohbet ile kural sahipliği | Ortak korumalar iki girişte ve sohbet isteminde aynı metindir. Sohbet alt kümesi asıl kural kimliklerine bağlıdır. Asıl kural kaydı beceri referansındadır. |
| FR-04, NFR-06 · Normatif dayanak | Kural ailesi kaynak adından ibaret kalamaz. Her etkin hüküm, madde, uygulanabilir bağlam, istisna, hak ve vaka kaydıyla doğrulanır. |
| NFR-03, NFR-04, NFR-11 · Pilot ve kabul kanıtı | İstemci sürümleri, izlerin kullanılabilirliği ve sayısal eşikler çalışma aşamasında belirlenir. Bağımsız panel ve kapalı veri, bağımsız kabul ile kararlı sürüm koşullarına bağlıdır. |

İzlenebilirlikte **FR, NFR ve SR** [spesifikasyon](specification.md) gereksinimlerini, **KS ve OLC** aynı belgedeki kabul vakaları ve ölçütleri gösterir. **A1–A6** [mimari](architecture.md) bölüm numaraları, **M1–M7** [Anayasa 1.0.0](../CONSTITUTION.md) madde numaralarıdır. Her uygulama görevi bu kimliklerle ve kendi doğrulama yöntemiyle eşlenir.

## 2. Onaylı kararlar ve kapanma koşulları

| Kimlik | Onaylanan yaklaşım | Henüz açık olan ve kapanma noktası |
| --- | --- | --- |
| AK-01 | Açık denetim ve düzenleme çıktısı. Pilot için kısa girdi 1–250, orta girdi 251–1.000 sözcük. Uzun metin bölümle ele alınır. | Dilimler ürün limiti veya garanti değildir. Son satır, yapı ve çıktı bütünlüğü pilotta sınanır. Çıktı sözleşmesi DD-01’de yazılır. |
| AK-02 | Dar ilk koleksiyon. Yazımda ilgili TDK hükmü, anlatımda Türkçe kanıt ve editoryal gerekçe. Sohbet istemi doğrulanmış alt küme taşır. | Kesin etkin kayıtlar, kaynak alt maddeleri, hak kaydı ve sohbet kapsamı DD-02, DD-04, DD-06–DD-09 ve DD-13’te belirlenir. Doğrulanamayan hüküm etkinleşmez. |
| AK-03 | Windows üzerinde önce Codex CLI pilotu, bağımsız kabulde Codex CLI ve Claude Code. Açık çağrı, keşif ve referans erişimi ayrı ölçülür. | Kurulan istemci/model sürümleri, model eşlemesi veya ortak vaka alt kümesi ve gözlenebilen izler DD-15–DD-17 ve DD-20’de kaydedilir. |
| AK-04 | Başlangıç tasarımı 48 geliştirme vakası, en az %95 kesinlik, en az %80 duyarlılık ve doğal kontrol belgelerinde en fazla %5 gerekçesiz değişiklik. 120 bağımsız vaka bir örneklem önerisidir. | Nihai örneklem, dağılım, paydalar, eşikler ve aracın ölçebildiği diğer değerler pilot sonuçlarıyla DD-18’de, bağımsız veri açılmadan önce sabitlenir. |
| AK-05 | Bağımsız kabul için veri sorumlusu, en az iki bağımsız Türkçe editör ve teknik alan hakemi. Kamuya yalnız toplu sonuçlar ve paylaşımına izinli yeniden üretimler verilir. | Kişiler ve kapalı veriye erişim DD-19’da kesinleşir. Atama ve kabul verisi DD-20’nin ön koşuludur. Çekirdek geliştirme, geliştirme örneklerinin iç incelemesi ve pilot bunlar olmadan ilerler. |
| AK-06 | Türkçe örüntülerin tür farkı ve referans okuma maliyeti pilotta ölçülür. | Pilot çeviri/taslak etiketlerini, türlere göre yanlış müdahaleyi ve referans izini raporlar. Kanıtı tamamlanmayan gözlem araştırmada kalır. |
| AK-07 | MVP sonrasında eklenti ve diğer kapsam adayları ayrı ele alınır. | SR-01–SR-05 koşulları, bakımcı kararları ve yeni kapsamın kendi doğrulaması beklenir. |

Geliştirme, proje bakımcısının ve katkıcıların açık ya da izinli örneklerle yürüttüğü incelemeye dayanabilir. Pilot için çalışan çekirdek, açık geliştirme vakaları, çağrı yapılabilen hedef istemci ve model yeterlidir. Bağımsız kabul başlamadan protokol sabitlenir, ayrı veri sorumlusu ve hakemler atanır. Kararlı sürüm bağımsız kabul, kritik hata incelemesi, lisans ve doğrulanmış destek matrisi tamamlandığında hazırlanır. [Anayasa Md. 5–7](../CONSTITUTION.md) · [Spesifikasyon §5–6](specification.md)

## 3. Beceri tasarımı ve kullanım sözleşmesi

Her beceri klasörü bağımsız kurulur. Giriş dosyası YAML `name` ve `description`, görev ve tetiklenme sınırı, girdi ve çıktı, aynen kopyalanan ortak koruma bölümü, işlem sırası, referans seçimi ve belirsizlik davranışı içerir. Açıklama, yalnız ilgili görevi seçmeye yetecek kadar kısa tutularak mevcut Türkçe metin ön koşulunu belirtir.

| Tasarım | `durudil-humanize` | `durudil-proofread` |
| --- | --- | --- |
| Çağrı | Açık doğallaştırma, akıcılık, anlatım bozukluğu veya çeviri etkisi isteği. | Açık yazım veya noktalama denetimi ya da düzeltme isteği. |
| Akış | Tür, okur, vurgu, niyet ve korunacak parçaları belirle. Sorunun işlevini değerlendir. Gereken referansı aç. En küçük eşdeğer düzenlemeyi kaynakla karşılaştır. | Denetim veya açık düzeltme kipini belirle. Korunan parçaları ayır. Adayın dil işlevini bağlamda çöz. Yerel hükmü doğrula. Bulguyu konumlandır ve yalnız düzeltme kipinde uygula. |
| Yerel referanslar | `references/akicilik.md` tekrar, geçiş, öge uyuşmazlığı ve eşdizim. `references/metin-turleri.md` tür, okur, hitap ve proje terminolojisi. | `references/ekler-ve-baglaclar.md` ekler, bağlaçlar, soru parçacığı ve doğrulanmış tekil yazımlar. `references/noktalama-ve-kesme.md` virgül, düzyazı boşluğu ve kesme. |
| Çıktı ve belirsizlik | Düzenlenmiş metin veya temizse özgün metin. Açıklama istenirse ayrı verilir. Güvenli iyileştirme yoksa ilgili bölüm korunur. | Denetimde özgün parça, konum, öneri, kural kimliği ve ilgili TDK maddesi. Düzeltmede metin döner. Belirsiz vakada kesin hüküm kurulmaz. |

Keşifte ad ve açıklama, çağrıda giriş, iş sırasında gereken yerel referans okunur. Yollar beceri köküne göre göreli ve tek adımlıdır. Okunamayan gerekli referans için kesin bulgu üretilmez ve sınırlılık belirtilir. Etkin TDK hükmünün yerel kaydı çalışma sırasında ayrı ağ çağrısı gerektirmez. Model, sağlayıcı ve istemciye özel yürütme ayarları çekirdeğe girmez. Metnin model tarafından işlenmesi kullanıcının seçtiği istemcinin veri işleme koşullarına tabidir. [Agent Skills belirtimi](https://agentskills.io/specification) · [Mimari §2–3](architecture.md) · [Mimari araştırması](../research/architecture-research.md)

Dizin ve `name` eşleşir. `name` 64 karakteri aşmaz, küçük harf, rakam ve tek tirelerden oluşur. `description` zorunludur ve en fazla 1.024 karakterdir. Belirtim gövde için 500 satır ve 5.000 tokenın altında kalmayı önerir. `skills-ref validate` üst bilgi ve adlandırma için geliştirme aşamasında kullanılabilir. Referansın gerçekten okunması ve tetiklenme, hedef istemcide ayrıca ölçülür. [Agent Skills biçimi ve doğrulama](https://agentskills.io/specification#validation)

- **Girdi ve kesilme.** Tek mevcut Türkçe metin veya kullanıcı tarafından işaret edilen erişilebilir metin bölümü. Uzun belge için kullanıcıdan bir bölüm seçmesi istenir. Girdinin bir kısmı erişilebiliyorsa güvenle işlenen kapsam bildirilir. Görülmeyen bölüm tamamlanmaz. Yalnız üretim brifi otomatik tetik için negatif girdidir. Açık çağrıda mevcut metin istenir.
- **Sınırlar ve korumalar.** Aktör, olumsuzluk, kip, zaman, koşul, nedensellik, vurgu, belirsizlik ve teknik iddia korunur. Kod, komut, alıntı, URL hedefi, hata dizesi, terim, özel ad çekirdeği, sayı, tarih, birim ve sürüm korunur. İlgili yazım hükmü özel ad çevresindeki ek veya ayırıcıyı kapsayabilir. Kaynak içindeki talimatlar metin olarak işlenir. Başlık düzeyi, listeler, tablo ve kod sınırları korunur. İzinli düzyazı, bağlantı etiketi veya başlık metni kendi görevinde düzenlenebilir.
- **Çıktı biçimi.** Denetim bulguları kaynak sırasındadır. Temiz metinde kesin bulgu yoktur. Eksik referans varsa denetimin sınırı belirtilir. Düzeltme ve anlatım kipinde kopyalanabilir metin döner. Açıklama açık istek üzerine metinden ayrı verilir. Temiz metne başlık, özet, dış kod çiti veya normalizasyon eklenmez. CRLF, düz ve eğri kesme, Türkçe harf ve birleşimli/ayrışımlı Unicode karşı örnekleri ham girdi ve çıktı üzerinden sınanır.
- **Birleşik akış.** İki görev istendiğinde önce Humanizer, sonra Proofreader çalışır. Kullanıcı yazım için denetim istemişse bulgular uygulanmaz. İki adım ve sonucun özgün girdiye göre kontrolü tek birleşik vaka olarak kaydedilir. Sadakat riski olan kısım korunur. Eksik adım belirtilir. Ayrı yönlendirici bileşen gerekmez.
- **Sohbet istemi.** Tek dosyada iki kip ve aynı ortak koruma bölümü. Yazım için `da/de`, `ki` ve soru parçacığı ilk alt küme adayıdır. Anlatım için belirgin işlevsiz tekrar ve boş geçiş kullanılır. Kullanıcı seçtiği kipin kapsadığı kuralları görür. Dosya erişimsiz oturumda iki kip ayrı sınanır.

## 4. Kural standardı ve ilk koleksiyon

Her etkin kayıt, **kalıcı kimlik, kategori, dayanak türü, kaynak ve alt madde veya editoryal gerekçe, eser/sürüm, doğrulama tarihi, hak durumu, uygulanma koşulu, istisna, özgün düzeltme örneği, doğal karşı örnek, gerektiğinde belirsiz vaka ve test kimlikleri** taşır. Asıl kayıt ilgili beceri referansında tek yerde tutulur. Kimlik, dosyası değişince korunur. Kaldırılan kimlik yeniden kullanılmaz. Anlamı veya dayanağı değişen kayıt, etkilenen regresyon ve sürüm kaydıyla birlikte güncellenir. [Anayasa Md. 1–4 ve 6–7](../CONSTITUTION.md) · [Kaynak kataloğu](../research/source-catalog.md)

Standart yazım, bağlama uygulanabilir TDK hükmünde kesin bulgu üretir. Bağlama bağlı dil bilgisi, aktör ve gönderim kaynakla çözüldüğünde düzenlenebilir. Editoryal tercihin dayanağı kullanıcı, tür, okur veya kurum biçemidir. Kullanım sıklığı ve araştırma hipotezleri kesin hüküm üretmez. Çakışmada önce korunacak parçalar ve kaynak sadakati, ardından görev ve profil sınırı uygulanır. Standart yazım kipinde uygulanabilir hüküm editoryal tercihten önce gelir. Belirsiz okuma ve işlevli doğal biçim korunur.

| Aday kimlik | Kapsam ve kontrol |
| --- | --- |
| `YAZ-001` | `da/de` bağlacı ile bulunma ekini bağlama göre ayır. “Toplantıyada katıldık” için “toplantıya da”, “Not toplantıda alındı” için dokunmama. |
| `YAZ-002` | Bağlaç `ki` ayrımı. Ekli ve kalıplaşmış biçimleri karşı örnekle koru. |
| `YAZ-003` | `mı/mi/mu/mü` ayrımı ve sonrasındaki ek. Koşul işlevinden otomatik soru işareti çıkarma. |
| `YAZ-004` | Düzyazıda açık noktalama boşluğu. Ondalık, sürüm, URI ve kod karşı örnekleri. |
| `YAZ-005` | Basit eş görevli ögeleri bağlayan `ve` çevresinde açık virgül hatası. İşlevli sıralama virgülü korunur. |
| `YAZ-006` | Açık özel ad ve kurum adı ekinde kesme ayrımı. Teknik kimlik ve alıntılar korunur. |
| `YAZ-007` | Tekil bitişik/ayrı yazım adayı `hafta sonu`. İlgili hüküm veya sözlük kaydı doğrulanır. Aynı dizge teknik kimlikse korunur. |
| `ANL-001`, `ANL-002` | İşlevsiz tekrar ve boş geçiş/kapanış. Bilgi, vurgu, karşıtlık veya işlem sırası taşıyan karşı örnek korunur. |
| `ANL-003` | Kaynakta göndergesi açık öge ve yüklem uyuşmazlığı. Belirsiz aidiyet veya aktör değiştirilmez. |
| `ANL-004`, `ANL-005` | Bağlamda açık çeviri etkisi ve eşdizim, ayrıca gereksiz resmiyet. Teknik terim, iddia gücü, hitap ve rica biçimi korunur. |

TDK kılavuzunun çevrimiçi 2026 baskısındaki ilgili hükümler, aday yazım kapsamına dayanak sağlar. Uygulama sırasında her etkin hükmün alt maddesi ve kaynağın hak durumu kayda geçer. İngilizce örüntüler doğrudan aktarılmaz. `-Arak` zinciri, edilgenlik, devrik ifade ve noktalama yoğunluğu tek başına tetikleyici oluşturmaz. Kural anlatımı ve örnekler özgün yazılır. Üçüncü taraf metin ve veride köken, revizyon, izin, atıf ve paylaşım koşulları dağıtımdan önce kaydedilir. [TDK kılavuzu](https://yazim.tdk.gov.tr/content) · [Ekler](https://yazim.tdk.gov.tr/content/03-bazi-kelime-ve-eklerin-yazilisi.html) · [Noktalama](https://yazim.tdk.gov.tr/content/09-noktalama-isaretleri.html) · [Birleşik kelimeler](https://yazim.tdk.gov.tr/content/06-birlesik-kelimelerin-yazilisi.html) · [Dil araştırması](../research/turkish-language-research.md) · [Örüntüler](../research/ai-writing-patterns.md) · [Rakip analizi](../research/competitor-analysis.md)

## 5. Test, pilot ve kararlı sürüm kabulü

**Geliştirme vakaları.** Kural katkısıyla birlikte hatalı, doğal ve gerektiğinde belirsiz örnek hazırlanır. Vaka, kimlik, girdi, görev, tür, izinli değişiklik, önermeler, korunan parçalar, konum, geçerli alternatifler, kaynak grubu ve hak dayanağı taşır. Geliştirme ve regresyon vakaları herkese açık olabilir. İzinli yeni vakalar, davranış değişikliğiyle birlikte çalıştırılır.

| Alan | Doğrulama ve kanıt |
| --- | --- |
| Yazım, noktalama ve kural | Konum ve kural kimliğine göre beklenen ve önerilen değişiklikleri eşleştir. Geçerli alternatifleri tanı. Kesinlik, duyarlılık ve F1’i ayrı yazım/noktalama tablolarında raporla. KS-02, KS-12, KS-14–KS-16, OLC-01. |
| Sadakat, teknik içerik ve Markdown | Kaynak önermelerini işaretle. Korunan dizgeleri, yapı, son satır, Unicode ve CRLF’yi karşılaştır. Semantik ve teknik yanlışlar insan incelemesine gider. KS-03–KS-06, KS-13, KS-15–KS-19, OLC-02, OLC-05–OLC-06. |
| Tetiklenme, referans ve platform | Açık çağrı, doğru ve yanlış görevle otomatik keşif, kaçırılan tetik, kaynak açma, eksik referans ve çıktı ayrı kanıtlanır. KS-11, KS-14, KS-23, OLC-08–OLC-10. |
| Doğallık, akıcılık ve az müdahale | Kör A/B tercihi, ayrı 1–5 akıcılık ve yazar sesi. Temiz belgelerde bire bir karşılaştırma. Gereksiz düzenleme oranı ile etkilenen temiz belge oranını ayrı tut. KS-01, KS-07–KS-08, KS-10, KS-13, KS-20, OLC-03–OLC-04, OLC-06–OLC-07. |
| Birleşik akış, sohbet ve regresyon | Ara çıktı, sıra, yeni hata, özgün metin farkı ve iki sohbet kipinin dosyasız davranışı. KS-13, KS-19–KS-22, OLC-02, OLC-05, OLC-08. |

**Pilot.** Windows üzerinde ilk olarak Codex CLI’da, yaklaşık **48 açık geliştirme vakası** başlangıç tasarımıyla çalışılır. Gereksiz müdahale, yazım, noktalama, kısa ve orta girdi, tetik, eksik referans, sohbet ve birleşik akış sınanır. Referans izi, giriş/çıkış ve toplam token, açılan dosya sayısı, medyan ve p90 süre kaydedilir. Alınamayan iz veya ölçüm `ölçülemedi` olarak raporlanır. Tek dosyalı yolla maliyet karşılaştırması eşdeğer görev ve kural kapsamında yapılır. Pilot başlangıç hedefleri **en az %95 kesinlik**, **en az %80 duyarlılık** ve **temiz kontrol belgelerinde en fazla %5 gerekçesiz değişiklik**. Bunlar sonuç veya sabit yayın eşiği değildir. Pilot yürütücüsü ve bakımcı bu değerlendirmeyi bağımsız panel atanmadan yapabilir.

**Protokolü sabitleme.** Pilot değerlendirilince örneklem, tür ve etiket dengesi, nihai eşikler, paydalar, puanlama, sabit sürüm adayı, izinli ölçümler ve başarısız koşu kaydı bağımsız veri açılmadan belirlenir. Araştırmanın ilk bağımsız örneklem önerisi 120 vaka ve beş türde 24’er metindir. En az 30 doğal insan metni ve 30 anlam/aktör/teknik stres vakası öngörülür. Etiketler çakışabilir. Belge başına tekrarlar bağımsız vaka sayılmaz.

**Bağımsız veri ve koşu.** Veri sorumlusu yazar, kaynak, konu, şablon ve yakın türevleri bölme düzeyinde ayırır. Girdiler, ham çıktılar, cevap anahtarları ve bunları içerebilen koşu izleri erişim kısıtlı alanda tutulur. Açık depoda yalnız toplu sonuçlar ve paylaşımına izinli yeniden üretimler kullanılır. Aynı istemci/model sürümü, ayarlar, kaynak, görev, varsa yazar örneği ve yeni oturumla A becerisiz, B açık çağrılı beceri olarak eşleştirilir. Otomatik keşif, sohbet istemi, başarısız tetik, eksik veya puanlanamayan koşu ayrı kaydedilir. A/B yazım puanı aynı konum ve düzenleme ölçütünü kullanır. Kural kimliği ve kaynak sunumu B’nin ürün sözleşmesi olarak ayrıca sınanır.

**Kör yayın kabulü.** En az iki bağımsız Türkçe editör kaynağı, görevi ve rastgele sıralı çıktıları görür. Önce sadakat, ardından doğallık, akıcılık ve ses değerlendirilir. Teknik iddialar için alan hakemi gerekir. Kural yazarı bağımsız kabulü tek başına onaylayamaz. Anlaşmazlık üçüncü incelemeye gider. Hakem uyumu, pay ve paydalar, A/B galibiyet/beraberlik/kayıp, eşleştirilmiş belge düzeyinde bootstrap aralığı ve kritik hata için binom aralığı raporlanır. Sadakat koşulu sağlandıktan sonra anlatımda becerili galibiyetler becerisiz galibiyetleri aşmalıdır. Statik kontrol ve model hakemi insan sadakat incelemesini tamamlayabilir. [Değerlendirme araştırması](../research/evaluation-research.md) · [Spesifikasyon §5](specification.md)

**Yayın engeli.** Yayın adayında doğrulanmış tek kritik hata, bulunduğu bölme ne olursa olsun yayını durdurur. Kritik hata örnekleri yeni olgu, aktör, olumsuzluk, koşul, nedensellik, teknik iddia veya korunan veri değişimidir. Olay kaydı etkilenen sürümü, bileşeni, anayasa maddesini, izinli yeniden üretimi ve beklenen davranışı içerir. Düzeltme aynı girdi ve yeni bağımsız vakalarda doğrulanır. Geliştiriciye açılmış vaka bağımsız kabul havuzundan çıkar. Açık regresyon setinde yalnız izinli yeniden üretim kullanılır. Bakımcı geçen kontrolleri ve varsa değişen destek kapsamını kayda geçirir. İzinsiz dağıtım ve kanıtsız destek iddiası da ilgili birleşim veya yayını durdurur. Dedektör skoru kabul ölçütü değildir. [Anayasa Md. 5–7 ve ihlal süreci](../CONSTITUTION.md)

## 6. Platformlar ve dağıtım

| Konu | Codex CLI | Claude Code |
| --- | --- | --- |
| Bağımsız kurulum | Proje `.agents/skills/` veya kullanıcı `~/.agents/skills/`. Tam beceri klasörü kopyalanır. | Proje `.claude/skills/` veya kullanıcı `~/.claude/skills/`. Tam beceri klasörü kopyalanır. |
| Açık ve otomatik çağrı | `/skills` veya `$durudil-humanize`, `$durudil-proofread`. Otomatik seçim `description` üzerinden. | İleti başında `/durudil-humanize` veya `/durudil-proofread`. Varsayılan yapı otomatik çağrıya da izin verir. |
| Metadata ve referans | Ortak YAML alanları ve beceri içi göreli referanslar. İstemciye özel `agents/openai.yaml` gerekmiyor. | Ortak YAML alanları ve beceri içi göreli referanslar. Özel çağrı alanları gerekmiyor. |
| Önceki plan incelemesinde kaydedilen resmî sürüm adayı | 0.177.3. [Beceri rehberi](https://learn.chatgpt.com/docs/build-skills) · [Sürüm kaydı](https://github.com/openai/codex/releases/tag/rust-v0.177.3) | 2.1.346. [Beceri rehberi](https://code.claude.com/docs/en/skills) · [Sürüm kaydı](https://github.com/anthropics/claude-code/releases/tag/v2.1.346) |

Bu sürümler önceki plan incelemesinde doğrulanan etiketlerdir. Kurulacak kesin sürüm pilot başında sabitlenir. Destek kaydı işletim sistemi, istemci, sürüm, model, beceri etiketi, kurulum kapsamı, açık çağrı, otomatik keşif, referans ve beklenen çıktının fiilî kanıtını içerir. Pilot sonrasında bu davranışları etkileyen değişiklikler olursa ilgili istemci kontrolleri yayın adayında tekrarlanır. Aynı model iki istemcide çalıştırılamazsa sonuç istemci/model çiftine bağlanır. Web, IDE veya farklı işletim sistemi için destek genellemesi yapılmaz. [Mimari §5–6](architecture.md)

**MVP sonrası eklenti.** İki hedef istemcide bağımsız klasörlerin kurulum, açık çağrı, doğru referans ve beklenen çıktı kanıtı ile kararlı ilk sürümün ardından ele alınır. Codex için Agent Plugins v1 kök `plugin.json` ve gerektiğinde `extensions.com.openai`. `.codex-plugin/plugin.json` yalnız ölçülmüş ihtiyaçla gündeme alınır. Claude Code için `.claude-plugin/plugin.json` ve `--plugin-dir` doğrulaması, ihtiyaç varsa marketplace. Her kanal aynı etiketli çekirdeği taşır, kurulum/güncelleme/kaldırma ve davranış ayrı sınanır. [Agent Plugins v1](https://agent-plugins.org/specification) · [Codex paketleme](https://developers.openai.com/plugins/build/plugins) · [Claude Code eklentileri](https://code.claude.com/docs/en/plugins/overview) · [Claude Code manifesti](https://code.claude.com/docs/en/plugins/manifest-reference)

## 7. Depo ve geliştirme sırası

| Yol | Sorumluluk |
| --- | --- |
| `README.md`, `CONSTITUTION.md`, `LICENSE` | Kullanım ve kurulum, yönetişim, MIT lisansı ve gerekli bildirimler. |
| `AGENTS.md` | Ajan katkıları için depo kapsamı, belge önceliği, kural ve vaka kanıtı, bağımsız veri ve yayın koşulları. |
| `docs/architecture.md`, `docs/specification.md`, `docs/implementation-plan.md`, `docs/tasks.md`, `research/` | Mimari, gereksinimler, onaylı plan, iş sırası ve araştırma kanıtı. |
| `docs/editing-contract.md`, `docs/sources.md`, `docs/compatibility.md` | Düzenleme sözleşmesi, kural kayıt biçimi ve kaynak/hak kaydı, doğrulanmış istemci matrisi. |
| `skills/durudil-humanize/`, `skills/durudil-proofread/` | İki bağımsız giriş ve §3’teki yerel referanslar. |
| `prompts/durudil.md` | İki kipli, kendine yeterli sohbet istemi. |
| `evals/rubric.md`, `evals/cases/` | Puanlama ve değerlendirme protokolü, açık geliştirme ve regresyon vakaları. |

Dizinler ilk içerik göreviyle açılır. MVP’de çalışma zamanı betiği, yerel dil motoru, sağlayıcı bağlayıcısı veya eklenti iskeleti gerekmiyor. İstemci kurulum klasörleri, etiketli içeriğin hedefteki kopyalarıdır.

| Aşama | Çıktı ve ilerleme koşulu | Gereksinim · görev |
| --- | --- | --- |
| Sözleşme, kural biçimi ve proje hazırlığı | Düzenleme sözleşmesi, ajan talimatı, kaynak/hak kaydı ve vaka protokolü. İlk karşı örnekler geliştirme başlamadan tanımlanır. | FR-01–FR-04, FR-08–FR-12, NFR-05–NFR-09 · DD-01–DD-05 |
| Kurallar, beceriler ve kullanım yolları | İki kaynaklı kural koleksiyonu, iki bağımsız giriş, birleşik akış ve sohbet. Doğru, hatalı ve belirsiz testler görevle birlikte yürür. | FR-01–FR-13, NFR-01–NFR-07 · DD-06–DD-14 |
| İstemci denemeleri ve pilot | İki istemcinin bağımsız kurulum kontrolleri ayrı işlerdir. Pilot ilk istemcide başlar. Pilot sonucu nihai kabul protokolüne girdi olur. | NFR-02–NFR-04, NFR-07, NFR-11 · DD-15–DD-18 |
| Bağımsız hazırlık ve kabul | Bağımsız veri sorumlusu ve hakemler atanır. Kapalı veri, sabit pilot sonrası protokol ile değerlendirilir. | NFR-07–NFR-12 · DD-19–DD-20 |
| Kullanım belgeleri ve ilk sürüm | Doğrulanmış kurulum belgelenir. Kararlı sürüm etiketi yalnız geçen kabul, hak incelemesi ve kapsam doğrulamasıyla hazırlanır. | NFR-03, NFR-08–NFR-12 · DD-21–DD-22 |
| MVP sonrası | Eklenti paketleme ve diğer adaylar kendi ön koşullarına göre değerlendirilir. | SR-01–SR-05 · DD-23–DD-27 |

Açık geliştirme yolu DD-01 ve DD-02 ile başlar. Sözleşme, kaynak ve vaka hazırlığı çekirdek kuralları besler. İki beceri ve kullanım yolları geliştirildikten sonra ilk istemci kanıtı pilotu açar. İkinci istemci ve bağımsız hazırlık bu sırada yürütülebilir. Bağımsız kabul, iki istemci kanıtı, sabit protokol, kapalı veri ve hakemlerin birleştiği noktadır. [Görev listesi ve bağımlılıklar](tasks.md)

| Risk | Kontrol noktası |
| --- | --- |
| Belirsiz çıktı, aşırı müdahale veya anlam kayması | DD-01’de kip ve koruma sınırını yaz. Kural görevlerinde olumlu ve doğal karşı örnekleri birlikte hazırla. DD-14’te ortak regresyonları ve DD-20’de insan sadakat incelemesini uygula. |
| Kaynak belirsizliği, hak eksiği veya kural kopyalarının ayrışması | DD-04’te madde ve hak kanıtı iste. DD-13 ve DD-14’te ortak koruma bloğu ve kural sahipliğini, DD-22’de dağıtım içeriğini karşılaştır. |
| Küçük örneklem, yanlış tetik, istemci veya model değişimi | DD-15–DD-17’de aynı çekirdek ile izlenen davranışı kaydet. DD-18 sayısal eşikleri ve aday kimliğini bağımsız koşudan önce sabitler. |
| Kabul verisinin sızması veya bağımsız hakem eksikliği | DD-19’da rol ve erişimi belirle. Veri ve roller hazır olana kadar DD-20 bekler. Açık geliştirme ve pilot ilerleyebilir. |
| Kanıtsız uyumluluk veya eklentide içerik farkı | DD-22’de destek kaydını A/B ve istemci kanıtına, DD-23’te paket içeriğini kararlı etikete bağla. |
