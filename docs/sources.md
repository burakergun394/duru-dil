# DuruDil Türkçe kural ve kaynak kayıt standardı

Bu belge, Türkçe kuralların dayanağını, kaynak ve hak kanıtını, örneklerini ve etkinleşme koşullarını kaydetme biçimini tanımlar. Kuralın asıl metni ve kalıcı kimliği ilgili beceri referansında tek yerde tutulur. Bu belge, kural kimliğiyle eşlenen kaynak ve hak kayıtlarının yeridir. Beceri referansı, çalışma sırasında kendi klasöründe okunabilecek doğrulanmış kural açıklamasını ve ilgili kaynak bağlantısını taşır. Bulguyu vermek için dış bağlantıyı çalışma sırasında açmak gerekmez. Sohbet istemine alınan doğrulanmış alt küme asıl kimliklere bağlanır. İki beceri girişinde ve sohbet isteminde kullanılan ortak koruma metni düzenleme sözleşmesinden aynen alınır. [DD-02](tasks.md) · [Ortak koruma bölümü](editing-contract.md#3-ortak-koruma-bölümü) · [Mimari, §2 ve §4](architecture.md) · [Uygulama planı, §4](implementation-plan.md#4-kural-standardı-ve-ilk-koleksiyon)

## 1. Dayanak sınıfları

| Sınıf | Gerekli dayanak | Kullanım sınırı |
| --- | --- | --- |
| **Standart yazım** | İlgili TDK Yazım Kılavuzu hükmü veya tekil sözcük yazımı için doğrulanmış Güncel Türkçe Sözlük maddesi. | İlgili hüküm bu kullanıma açıkça uygulanıyorsa standart yazım profilinde kesin bulgu verilir. Ek, bağlaç, kalıplaşmış biçim veya teknik kimlik gibi okumalar cümle içinde ayırt edilir. |
| **Bağlama bağlı dil bilgisi** | Türkçe öge, yüklem, ek işlevi veya gönderim çözümlemesi. Varsa dil bilgisi kaynağı veya türü bilinen betimleyici Türkçe araştırma belirtilir. | Kaynak metin tek bir okumayı doğruluyor ve değişiklik eşdeğer kalıyorsa anlatım düzenlenebilir. Aktör, öge veya aidiyet belirsizse ilgili parça korunur. |
| **Editoryal tercih** | Kullanıcı veya yazar tercihi, tür, hedef okur veya kurum biçemiyle ilişkilendirilmiş Türkçe gerekçe. Varsa rehberin ilgili bölümü belirtilir. | Bağlamda okuma sorununu gideren, eşdeğer ve en küçük müdahaleye izin verir. Kurum biçemi ve kullanıcı tercihi kendi dayanağıyla sunulur. |
| **Araştırma hipotezi** | İncelenen gözlem, örneklem ve tür, kanıt sınırı ve gereken doğrulama. | Araştırmada kalır ve metin düzenlemesini tetiklemez. Etkin bir kural önerilebilmesi için ilgili sınıfın Türkçe dayanağı, kullanım koşulları ve vakaları sağlanır. |

Derlem sıklığı ve İngilizce örüntüler Türkçe araştırma adayı üretebilir. Çeviri etkisi, Türkçe eşdizim ve tür içinde incelenir. Edilgenlik, devriklik, dolaylı rica, `-Arak` yapısı ve noktalama yoğunluğu için metindeki işlev aranır. [Türkçe dil araştırması](../research/turkish-language-research.md) · [Türkçe örüntüler ve karşı örnekler](../research/ai-writing-patterns.md)

## 2. Kural kaydının alanları

| Alan | Kayıt koşulu |
| --- | --- |
| **Kalıcı kimlik, kategori ve sahiplik** | Yazım için onaylı `YAZ`, anlatım için `ANL` ailesinde benzersiz kimlik. Alt kategori, ilgili beceri ve asıl referans konumu. Kimlik ile kayıt revizyonu ayrı alanlardır. |
| **Durum ve kural revizyonu** | Taslak, etkin veya kaldırılmış durumlarından biri. Kayıt revizyonu ve değişiklik gerekçesi. Etkinleşmeyi engelleyen eksik bilgi taslakta görünür. |
| **Dayanak ve kanıt** | §1’deki sınıf. Kuralın neyi, hangi gerekçeyle önerdiği. Standart yazımda kesin bağlantı ve normatif alt madde veya tekil sözlük maddesi. Diğer sınıflarda denetlenebilir Türkçe çözümleme veya editoryal gerekçe, varsa ilgili kaynak konumu. |
| **Eser, sürüm ve tarih** | Her dış kaynak için eser, kurum veya yazar, baskı/sürüm/revizyon ve doğrulama tarihi. Salt editoryal gerekçede gerekçenin kayıt revizyonunu ve inceleme tarihini belirt. Uygulanan kuralın doğrulama tarihi kaynak erişim tarihinden ayrı tutulur. |
| **Hak ve izin** | Kullanılan her kaynak ve örnek için §3’teki hak kaydına bağlantı. Kayıt, yalnız atıf verilen kaynağı ve dağıtıma giren içeriği açıkça gösterir. |
| **Uygulanma koşulu ve istisna** | Görev ve profil, Türkçe bağlam işaretleri, hedef tür, en küçük izinli fark ve korunacak parçalar. Doğal karşı okumaları ve müdahaleyi durduran istisnaları yaz. |
| **Örnekler ve vaka kimlikleri** | Özgün bir hatalı ya da düzenlemeye elverişli girdi ve beklenen çıktı, doğal bir karşı örnek ve aynen koruma sonucu. Anlam, vurgu veya işlev belirsizliği varsa koruma beklenen bir vaka daha ekle. Her örneğin değerlendirme vaka kimliğini ve beklenen sonucu kaydet. Belirsiz vaka gerekmiyorsa gerekçesini belirt. |
| **Doğrulama ve değişiklik izi** | Etkilenen gereksinim, kural ve vaka kimlikleri, çözülmek istenen sorun, gerekçe ve çalıştırılan kontrollerin durumu ve sonucu. Davranış değişikliğinde etkilenen regresyonlar ve ilgili sürüm kaydı belirtilir. |

## 3. Kaynak ve hak kaydı

- **Köken ve erişim.** Kural kimliğini, kurum veya yazarı, eser adını, doğrudan URL’yi veya doğrulanabilir belge konumunu ve madde, bölüm, sayfa ya da sözlük madde başını kaydet. Basılı eser için baskı ve sayfayı, çevrimiçi eser için mevcut baskı, yayın sürümü ya da revizyonu belirt. Sürümü yayımlanmayan yaşayan sayfada bu durumu belirt ve erişim tarihini kesin kaynak konumuyla birlikte ver. Ana sayfa, HTTP yanıtı veya arama sonuçları madde düzeyinde doğrulamanın yerini tutmaz.
- **Doğrulama.** Kaynağın ilgili bölümünün hangi iddiayı, koşulu ve istisnayı desteklediğini özgün ifadelerle yaz. Erişim veya kontrol tarihini kaydet. Varsa yayın tarihini ayrı göster. Kaynak içeriği veya uygulanabilirliği doğrulanamadıysa eksik kanıtı ve bekleyen doğrulamayı kaydet.
- **Hak ve izin.** Her varlık için köken, revizyon, kullanım biçimi, hak durumu, dağıtım izninin dayanağı, gereken atıf ve paylaşım yükümlülüğü kaydedilir. Lisans veya yazılı izin varsa kanıt konumunu belirt. İzin koşulları varlığa özgüdür. Telifli kaynağa yalnız bağlantı verildiğinde “yalnız bağlantı ve özgün açıklama” kullanımını, dış metnin dağıtıma alınmadığını ve varsa bilinen lisans durumunu yaz.
- **Örnekler ve veri.** DuruDil için özgün yazılan açıklamalar ve örnekler kök MIT lisansına ve gerekli bildirimlere bağlanır. Üçüncü taraf kaynak metni, derlem çıktısı, sözlük dökümü, rakip kataloğu ve dış örnek ancak dağıtım izni belgelenince pakete ya da açık vakaya girer. Kullanıcı metninde paylaşım yetkisi aranır. Yetki yoksa özgün bir yeniden üretim kullanılır. Bağımsız kabul girdileri, cevap anahtarları ve bunları içerebilen izler erişim kısıtlı alanda kalır. Kaynak ve yakın türevleri geliştirme ve bağımsız kabul arasında tekrar kullanılmaz. [Kök MIT lisansı](../LICENSE) · [Anayasa, Madde 6–7](../CONSTITUTION.md) · [Araştırma kaynak kataloğu](../research/source-catalog.md) · [Değerlendirme araştırması](../research/evaluation-research.md)

## 4. Etkinleşme, çakışma ve sürümleme

1. **Kaydı denetle.** Kimlik benzersiz, asıl referans belirli, zorunlu alanlar dolu ve ilgili dayanak doğrulanmış olmalıdır. Normatif kapsamda hükmün koşulu ve istisnası asıl kaynağa bağlanır. Editoryal gerekçe görev, tür, okur veya tercihle somut olarak açıklanır. Kayda alınan her varlığın hak durumu ve kullanım biçimi belirlenir. Dağıtıma giren üçüncü taraf içerik için belgeli izin gerekir. Çevrimiçi kaynak yalnız bağlantı ve özgün açıklamayla kullanılıyorsa hak kaydına bu kapsam yazılır.
2. **Vakaları doğrula.** Kural revizyonunu ilgili hatalı veya iyileştirilebilir örneğe, doğal karşı örneğe ve gerekiyorsa belirsiz vakaya bağla. Beklenen izinli farkı ve korumaları denetle. Geçen kontrollerin kanıtını kaydet. Eksik veya başarısız kontrol, eksik hak ya da dayanak, çözülemeyen çakışma ve araştırma hipotezi etkin kural üretmez.
3. **Uygulama sırasını çöz.** Önce korunacak öğeleri ve kaynak sadakatini, ardından kullanıcı görevi ve seçilen profili uygula. Standart yazım profilinde bağlama uygulanabilir TDK hükmü editoryal tercihten önce gelir. Açık kurum veya yazar biçemi kendi adıyla değerlendirilir. Kaynaklar aynı bağlam için çelişiyorsa geçerli maddeyi, kapsamı ve istisnayı incele. Sonuç belirsizse metni koru ve kesin hükmü beklet. Çakışan etkin kayıtlar aynı parçaya farklı sonuç öneriyorsa kimliklerini, çakışma koşulunu ve çözümü kaydet. Çözüm doğrulanana kadar etkilenen bağlamda değişiklik uygulama.
4. **Kimliği ve geçmişi koru.** Dosya yeri veya açıklama değişse de kalıcı kimliği koru. Aynı kimlik için iki asıl kayıt varsa çakışmayı çözmeden bu kimliği etkinleştirme. Kaldırılan kimliği tarihçede sakla ve tekrar kullanma. Kural değiştiğinde revizyonu, değişikliğin nedenini ve etkilenen vakaları kaydet. Davranış veya dayanak değişikliğinde regresyonu ve sürüm kaydını güncelle. Git sürüm etiketi aynı beceri, referans ve sohbet istemi bütününü gösterir. Katkı sahibi kendi kuralının bağımsız kabulünü tek başına onaylayamaz. [Anayasa, Madde 2 ve 4–7](../CONSTITUTION.md)

## 5. Biçim incelemesi için kayıt taslakları

Bu iki taslak, alanların yazım ve editoryal kayıtlar için yeterliliğini sınar. Asıl kayıtlar ilgili yerel referanslarda yer alır. `DD-02-` ile başlayan örnek kimlikleri bu biçim incelemesine aittir. Etkinleşme için her örnek, kendi değerlendirme vaka kimliğine ve koşu kaydına bağlanır. Burada iki kural da taslak durumundadır.

| Alan | Yazım taslağı | Editoryal taslak |
| --- | --- | --- |
| Kimlik, kategori ve sahiplik | `YAZ-001`, bağlaç ve ek yazımı, `skills/durudil-proofread/references/ekler-ve-baglaclar.md`. | `ANL-002`, işlevsiz kapanış, `skills/durudil-humanize/references/akicilik.md`. |
| Durum ve kural revizyonu | Taslak, revizyon 1. İlk biçim örneği. Alt hüküm ve hak incelemesi DD-04’te, kural ve vaka doğrulaması DD-06’da tamamlanır. | Taslak, revizyon 1. İlk biçim örneği. Gerekçe ve hak incelemesi DD-04’te, kural ve vaka doğrulaması DD-08’de tamamlanır. |
| Dayanak ve kanıt | Standart yazım. Aday alt hüküm, “Bazı Kelime ve Eklerin Yazılışı” bölümünde bağlaç işlevindeki `da/de` için ayrı yazımı düzenleyen maddedir. [TDK Yazım Kılavuzu, ekler bölümü](https://yazim.tdk.gov.tr/content/03-bazi-kelime-ve-eklerin-yazilisi.html) | Editoryal tercih. Blogun son cümlesi yalnız metnin bittiğini duyuruyorsa ve sonuç, işlem veya vurgu taşımıyorsa çıkarılması okurun metni yazarın asıl değerlendirmesiyle bitirmesini sağlar. [Türkçe örüntü araştırması, giriş ve sonuç](../research/ai-writing-patterns.md#aday-örüntüler) |
| Eser, sürüm ve tarih | TDK Yazım Kılavuzu, uygulama planında bildirilen çevrimiçi 2026 baskısı. Araştırma kataloğunun erişim kaydı 12 Aralık 2026. Bu taslakta alt maddenin doğrulama tarihi bekliyor. [Araştırma kataloğu](../research/source-catalog.md#türkçe-dil-kaynakları) | DuruDil editoryal gerekçesi, taslak revizyon 1. Bağlam araştırması 12 Aralık 2026 tarihli. Taslak biçimi 13 Aralık 2026’da incelendi. Kural doğrulaması bekliyor. |
| Hak ve izin | Özgün açıklama ve örneklerin kökeni DuruDil taslak revizyon 1. Lisans ve bildirim dayanağı kök MIT lisansıdır. TDK kılavuzu, kurum adı ve madde bağlantısıyla anılır. Üçüncü taraf metni veya örneği dağıtıma girmez. [Kök MIT lisansı](../LICENSE) | Özgün gerekçe ve örneklerin kökeni DuruDil taslak revizyon 1. Lisans ve bildirim dayanağı kök MIT lisansıdır. Araştırmaya depo içi bağlantı verilir. Dış rehber veya örnek dağıtıma girmez. [Kök MIT lisansı](../LICENSE) |
| Koşul ve istisna | Düzyazıda, ekleme anlamındaki bağlaç bağlamdan açıkça anlaşılıyorsa uygulanır. Bulunma eki, korunan teknik dizge ve belirsiz çözümleme kapsam dışında kalır. | Anlatım düzenlemesi istenen bir blogda son cümle anlam ve vurgu taşımadan bitiş duyuruyorsa uygulanır. Çıkarım, vurgu veya iş adımı taşıyan kapanış korunur. |
| Özgün örnek | `DD-02-YAZ-01`. “Raporu gönderdik. Özetide paylaştık.” için “Raporu gönderdik. Özeti de paylaştık.” | `DD-02-ANL-01`. “Yedekleri ayrı tutmak işimizi kolaylaştırdı. Burada yazımızı bitirelim.” için “Yedekleri ayrı tutmak işimizi kolaylaştırdı.” |
| Doğal karşı örnek | `DD-02-YAZ-02`. “Rapor bende kaldı.” aynen kalır. | `DD-02-ANL-02`. “Yedekleri tek yerde topladık. Böylece dosyalara arşivden ulaşabildik.” cümlelerindeki sonuç bağı korunur. |
| Belirsiz örnek | `DD-02-YAZ-03`. Tek başına “Oda hazır.” ifadesinde “oda” ve “o da” arasındaki niyet kesinleşmez. Mevcut yazım korunur. | `DD-02-ANL-03`. “Son olarak kontrolü kapatalım.” ifadesi belge akışı veya gerçek işlem adımı olabilir. İşlevi çözülene kadar cümle korunur. |
| Vaka ve doğrulama izi | `FR-04`, `NFR-06` ve `KS-04` ile ilişkili. Bu örnekler üzerinde kayıt alanları incelendi. Değerlendirme vaka kimlikleri ve koşu sonuçları bekliyor. | `FR-07`, `NFR-06` ve `KS-07` ile ilişkili. Bu örnekler üzerinde kayıt alanları incelendi. Değerlendirme vaka kimlikleri ve koşu sonuçları bekliyor. |

| Etkinleşme kontrolü | §4’e göre karar |
| --- | --- |
| Bir anlatım kaydına, dağıtım izni belgelenmemiş bir rehber örneği eklenir. | Kayıt taslak kalır. İzin belgelenir veya örnek, hak kaydı olan özgün bir örnekle değiştirilir. |
| Bir yazım kaydında normatif alt madde yerine yalnız kılavuzun ana sayfası verilir. | Kayıt taslak kalır ve kesin bulgu üretmez. İlgili madde ve uygulanabilir bağlam doğrulanır. |
| Aynı `YAZ` kimliği iki farklı asıl referansa atanır. | Çakışan kimlik etkinleşmez. Asıl referans ve değişiklik izi düzeltilir. |

## 6. Gereksinim izleri

| Dayanak | Bu standarttaki karşılık |
| --- | --- |
| FR-04, FR-06, FR-07 · M1, M2 · A2 | §1–2 ve §4. TDK hükmü, Türkçe bağlam çözümlemesi, işlevli anlatım ve çakışma. |
| NFR-05 · M4 · A2, A4 | Giriş, §2 ve §4. Tek asıl kural kaydı, ortak koruma metni, yerel kullanım ve kalıcı kimlik. |
| NFR-06, NFR-08 · M1, M2, M6 · A2, A4 | §2–5. Dayanak, kaynak ve hak kanıtı, uygulama sınırı ve vakalar. |
| NFR-09 · M7 · A4 | §2 ve §4. Katkı gerekçesi, doğrulama, sürüm ve bağımsız kabul sorumluluğu. |
