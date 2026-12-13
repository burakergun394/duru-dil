# DuruDil katkı talimatları

## Belge önceliği ve görev kapsamı

- Uygulama kararında önce [Anayasayı](CONSTITUTION.md) esas al. Ardından davranış ve kabul için [spesifikasyonu](docs/specification.md), bileşen ve dosya sorumluluğu için [mimariyi](docs/architecture.md) izle. [Uygulama planı](docs/implementation-plan.md) bu hükümleri geliştirme sırasına bağlar. [Görev listesi](docs/tasks.md) görev bağımlılıklarını, izinli dosyaları ve görev kabulünü belirler.
- [Düzenleme sözleşmesini](docs/editing-contract.md), [kural ve kaynak standardını](docs/sources.md) ve [değerlendirme rubriğini](evals/rubric.md) ilgili görevde uygula. [Araştırma raporları](research/research-summary.md) adaylara dayanak sağlar. Bağlayıcı belgeler arasında çelişki varsa etkilenen gereksinimi ve dosyayı bakımcıya bildir. Belirsiz kararın bağlı olduğu uygulama adımını karara kadar beklet.
- Yalnız yetkilendirilen görevin dosyalarında çalış. Bağımlılıkları doğrula ve oturumdaki daha dar yazma sınırına uy. Kabul kontrolleri geçen görevleri görev listesinde işaretle. Yeni beceri, referans, istem ve vaka yollarını ancak bunlara içerik ekleyen görev açar. Yeni dosya veya bağımlılık için anayasadaki sorumluluk ve kanıt koşulunu uygula.

## Çekirdek davranış

- MVP, mevcut Türkçe düz metni veya Markdown’ı ayrı yazım ve anlatım kiplerinde işler. Düzenleme sözleşmesine göre anlamı, teknik dizgeleri, yazar sesini ve belge yapısını koru. Belirsiz okumada ilgili bölümü olduğu gibi bırak. Kullanıcıya öneri veya metin döndür.
- Bağımsız becerilerde klasör adı ile YAML `name` alanını eşleştir. Görev ve tetik sınırını `description` alanında belirt. İki giriş dosyasında ve sohbet isteminde sözleşmenin ortak koruma bölümünü aynen kullan. Her kuralın asıl metnini ilgili beceri içi göreli referansta tut. Okunamayan dayanak için kapsam sınırlamasını bildir.
- Markdown çekirdeğini modelden ve sağlayıcıdan bağımsız tut. Zorunlu çalışma zamanı bileşeni, otomatik dosya yazımı, sıfırdan metin üretimi, eklenti ve MCP için onaylı kapsam ve görev sırasını izle.

## Katkı, hak ve test kaydı

- Her katkıda görev, değişen kural kimliği veya bileşen, sorun, gerekçe, etkilenen vaka ve doğrulama sonucunu kaydet. Yeni kuralda normatif alt madde veya Türkçeye özgü gerekçe, özgün örnek, doğal karşı örnek ve gerektiğinde belirsiz vaka göster. Çalıştırılamayan veya puanlanamayan kontrolleri sonucu ve nedeni ile bildir. Kaynak hükmü değişirse ilgili kural ve vakayı birlikte incele. Kural yazarı bağımsız kabulü tek başına onaylayamaz.
- Standart yazım hükmünü bağlam içinde doğrula. Editoryal tercihi kendi dayanağıyla belirt. Araştırma hipotezini araştırma kapsamında tut. Kaynak ve varlık için köken, revizyon, izin, atıf ve paylaşım yükümlülüğünü kaynak kaydına işle. Üçüncü taraf içerik için dağıtım izni belgelenene kadar yalnız kaynak bağlantısı ve özgün açıklama kullan. Özgün depo içeriği için [MIT lisansını](LICENSE) ve bildirimleri koru.
- Paylaşım yetkisi olan geliştirme ve regresyon vakalarını depoya al. Bağımsız kabul girdilerini, cevap anahtarlarını, ham çıktıları ve bunları içerebilen izleri erişim kısıtlı alanda tut. Kaynağı, yazarı, konuyu, şablonu ve yakın türevleri veri bölmeleri arasında ayır. Açık raporda toplu sonuç veya izinli özgün yeniden üretim kullan.
- Paket veya kurulum değişikliğinde yapı ve hedef istemci testlerini kaydet. [Uyumluluk kaydında](docs/compatibility.md) istemci, sürüm, ortam ve doğrulanan davranışı kanıta bağla. Bir Git etiketi, becerileri, referansları ve sohbet istemini birlikte tanımlar. Sürüm kaydında değişiklik, test durumu ve bilinen destek kapsamı yer alır.

## Kritik hata ve ihlal

Etkilenen sürümü, bileşeni, maddeyi, beklenen davranışı ve güvenle paylaşılabilen yeniden üretimi kaydet. Doğrulanmış kritik sadakat hatası, izinsiz dağıtım veya kanıtsız destek iddiası ilgili birleşimi ya da yayını durdurur. Kritik davranış hatasını aynı girdi ve yeni bağımsız vakalarla yeniden sına. Bakımcı, düzeltme ve geçen kontrollerin kanıtıyla kaydı kapatır. [Anayasanın ihlal süreci](CONSTITUTION.md#i%CC%87hlal-tespiti-ve-düzeltme)

**İzlenebilirlik.** DD-03 · NFR-01, NFR-02, NFR-05, NFR-08, NFR-09, NFR-10, NFR-12 · Anayasa M4–M7 · Mimari A2, A4, A5.
