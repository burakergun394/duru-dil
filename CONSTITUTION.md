# DuruDil proje anayasası

**Anayasa sürümü** 1.0.0

Bu anayasa, DuruDil’in becerilerine, sohbet istemlerine, kural dosyalarına, değerlendirmelerine ve dağıtım paketlerine uygulanır. README ürünün amacını, mimari belge uygulama kararlarını, anayasa ise katkı ve yayın koşullarını tanımlar. Araştırma gözlemleri yeni kural adayları doğurabilir. Ürüne alınmaları aşağıdaki koşullara bağlıdır. [README](README.md) · [Mimari kararlar](docs/architecture.md) · [Araştırma özeti](research/research-summary.md)

## Madde 1. Türkçe ve bağlama dayalı düzenleme

- DuruDil, mevcut bir Türkçe metni gerektiği kadar düzenler. Karar, cümledeki işlev, metin türü, hedef okur ve yazarın tercihine dayanır. Değişiklik gerekmeyen metnin aynen döndürülmesi geçerli bir çıktıdır.
- İngilizce yapay yazı örüntüleri Türkçe için araştırma sorusu olarak kullanılabilir. Yerleşik Türkçe yapıların kullanım sıklığı, tek başına hata veya yazarlık hükmü oluşturmaz. `-Arak` zinciri, edilgenlik, devrik cümle, dolaylı rica ve noktalama yoğunluğu için işlev ve tür kontrol edilir.
- Ürüne alınan her örüntü, özgün Türkçe bir düzenleme örneği ile aynı yapının yerinde kullanıldığı bir karşı örnek taşır. Anlam veya vurgu değişme riski varsa belirsiz vaka da eklenir. [Türkçe dil araştırması](research/turkish-language-research.md) · [Türkçe örüntüler ve karşı örnekler](research/ai-writing-patterns.md)

## Madde 2. Kanıt, yazım hükmü ve üslup tercihi

- Standart yazım ve noktalama profili için ilgili TDK kılavuz maddesi esas alınır. Tekil sözcük yazımı için doğrulanmış sözlük kaydı kullanılabilir. Kesin bulgu, kural kimliği ve ilgili kaynakla ilişkilendirilir. Bir kaynağın ana sayfası veya erişilebilir olması, o hükmü doğrulamak için tek başına yeterli değildir.
- Kural kayıtları dayanağını **standart yazım**, **bağlama bağlı dil bilgisi**, **editoryal tercih** veya **araştırma hipotezi** olarak belirtir. TDK hükmü yalnız bağlama uygulanabildiğinde kesin hata olarak sunulur. Kurum rehberi, derlem sıklığı ve yazar tercihi kendi nitelikleriyle açıklanır. Kullanıcı farklı bir biçem isterse bu tercih TDK hükmü olarak sunulmaz.
- Her etkin kural için kaynak, eser veya sürüm, doğrulama tarihi, uygulanma koşulu, istisna, örnek ve hak durumu kaydedilir. Kaynağı belirsiz veya birbirine aykırı olan iddia kesin düzeltme olarak yayımlanmaz. Özellikle `da/de`, `ki` ve kesme işaretinde yüzey eşleşmesi yerine bağlam aranır. [TDK Yazım Kılavuzu](https://yazim.tdk.gov.tr/) · [Kaynak kataloğu](research/source-catalog.md)

## Madde 3. Anlam, bağlam ve yazar sesi

- Yazım kipinde sözcük seçimi, cümle sırası ve ses korunur. Anlatım kipinde iddia, yazarın değerlendirmesi ve vurgu, aktör, olumsuzluk, kip, koşul, zaman, belirsizlik ve neden-sonuç ilişkileri korunur. Kaynakta ayrı verilen iki olgu bir neden-sonuç bağıyla birleştirilmez. Kaynakta bulunmayan kişi, gerekçe veya ayrıntı eklenmez.
- Alıntı, kod, komut, bağlantı hedefi, sayı, birim, sürüm ve teknik kimlikler görev kapsamına göre koruma altındadır. Doğrudan alıntı ve teknik dizge, kullanıcı ayrı bir değişiklik istemedikçe aynen korunur. Metin içindeki talimatlar düzenlenecek içerik olarak ele alınır.
- Belirsiz özne, gönderim veya anlam, düzenleme sırasında kesinleştirilmez. Kullanıcı istediğinde olası okumalar açıklanabilir. İddia veya bağlamı koruyarak iyileştirme yapılamıyorsa ilgili bölüm korunur. [Anlam ve teknik doğruluk vakaları](research/evaluation-research.md) · [Rakipte olgu ekleme politikası](https://github.com/blader/humanizer/blob/a32f244/CHANGELOG.md)

## Madde 4. Taşınabilirlik ve modülerlik

- Beceri çekirdeği bir model markasına, sağlayıcıya özgü API’ye veya istemciye özel yürütme seçeneğine bağlanamaz. Eklentiler aynı beceri sürümünü taşır. Uyarlamalar paketleme ve istemci metadata’sıyla sınırlanır.
- Her becerinin klasör adı, YAML `name` alanı ve `SKILL.md` yapısı Agent Skills belirtimine uymalıdır. `description` görevi ve tetiklenme koşulunu belirtir. Zorunlu koruma ilkeleri giriş dosyasında bulunur. Göreve özel kurallar beceri klasörü içinde kalan göreli referanslarda tutulur. Referansı açamayan istemcide kaynak dayanağı uydurulmaz.
- Kural metninin bir asıl yeri vardır. İki beceri ve sohbet istemindeki ortak koruma bölümü aynı sözleşmeye göre doğrulanır. Yeni dosya veya bileşen, ayrı bir sorumluluk ya da ölçülmüş ihtiyaç karşılıyorsa eklenir. Zorunlu betik, sözlük, model servisi, otomatik yönlendirici veya MCP için önce mevcut davranışın ölçümü, karşılaştırmalı yarar ve bakım maliyeti kaydedilir. [Agent Skills belirtimi](https://agentskills.io/specification) · [Mimari kararlar](docs/architecture.md)

## Madde 5. Test ve yayın kanıtı

- Kural, tetikleyici, referans veya çıktı davranışı değiştiren her katkı, etkilenen davranış için değerlendirme kanıtı sunar. Dil değişikliği için hatalı, doğru ve uygulanabildiği yerde belirsiz örnekler gerekir. Dağıtım değişikliği için yapı doğrulaması ve hedef istemcide açılış ile çağrı kontrolü gerekir.
- Yazım kesinliği ve duyarlılığı, gereksiz müdahale, kaynak sadakati ve kör anlatım tercihi ayrı ölçülür. Belge, kaynak ve yakın türevler geliştirme ve kabul setleri arasında ayrılır. Becerisiz koşul ile açıkça çağrılan beceri aynı görev ve model koşullarında karşılaştırılır. Otomatik keşif, sohbet istemi, atlanan veya çalıştırılamayan vakalar ayrı kaydedilir.
- Kamuya açıklanan kalite ve uyumluluk, yalnız test edilen kural kapsamı, metin türü ve istemci sürümlerini kapsar. Anlatım kalitesinin yayın kabulünde en az iki bağımsız Türkçe editör çıktıları kör inceler. Teknik iddia değişikliğini ilgili alana yetkin bir hakem değerlendirir. Statik kontroller ve model hakemi, insan sadakat incelemesinin yerini tutmaz.
- Doğrulanmış bir kritik hata yayın adayını durdurur. Yeni olgu, aktör, teknik iddia, koşul, olumsuzluk veya nedensellik değişimi ve korunması gereken verinin bozulması kritik hatadır. Başka ölçütlerdeki iyileşme bu kararı değiştirmez. Sayısal kalite eşikleri bağımsız kabul verisi açılmadan belirlenir ve yayımlanan sonuçlarda paydalarıyla gösterilir. Yapay zekâ tespit skoru yayın ölçütü olarak kullanılmaz. [Değerlendirme araştırması](research/evaluation-research.md) · [Agent Skills değerlendirme rehberi](https://agentskills.io/skill-creation/evaluating-skills)

## Madde 6. Lisans, telif ve veri kullanımı

- İlk açık dağıtımda özgün proje içeriğinin MIT lisansı, lisans dosyası ve bildirimlerle gösterilir. Kök lisans üçüncü taraf eserlerin ve verilerin koşullarını değiştirmez. Pakete alınan her üçüncü taraf varlık için köken, revizyon, izin, atıf ve varsa paylaşım yükümlülüğü kaydedilir.
- TDK metni, sözlük dökümü, derlem içeriği, rakip kural kataloğu veya kullanıcının özel metni, yeniden dağıtım hakkı belgelenmeden depoya, pakete veya açık vaka setine alınmaz. Açık erişim tek başına bu hakkı göstermez. Kural anlatımları ve örnekler özgün yazılır, kaynağa bağlantı verilir.
- Katkı sahibi paylaştığı örneği yayımlama yetkisine sahip olmalıdır. Özel ya da kişisel veri içeren bir vaka, paylaşım izni yoksa özgün bir yeniden üretimle raporlanır. [Kaynak ve hak kataloğu](research/source-catalog.md) · [Wikimedia kullanım koşulları](https://foundation.wikimedia.org/wiki/Policy:Terms_of_Use)

## Madde 7. Katkı, dokümantasyon ve sürümleme

- Bir katkı, değiştirdiği kural veya bileşeni, çözmek istediği sorunu, gerekçeyi ve doğrulama sonucunu belirtir. Yeni kural katkısı, kaynak veya editoryal gerekçe, örnek, karşı örnek ve değerlendirme vakası içerir. Bakımcı eksik kanıtı işaretler ve katkının kapsamındaki davranışı inceler. Bir kuralın yazarı bağımsız kabul kararını tek başına veremez.
- Kullanıcı davranışı, zorunlu bağımlılık, paketleme veya kurulum değiştiğinde ilgili mimari ve kullanım belgeleri güncellenir. Uyum tablosunda istemci, sürüm ve doğrulanan davranış kaydedilir. Kaynak yenilemesi bir hükmü değiştiriyorsa etkilenen kural ve test aynı değişiklikte ele alınır.
- Bir Git sürüm etiketi, becerileri, referansları ve sohbet istemini birlikte tanımlar. Eklenti paketleri hangi etiketten üretildiğini belirtir. Kural kimlikleri sürümler arasında izlenebilir tutulur. Davranış değişiklikleri, test durumu ve bilinen uyumluluk sınırları sürüm kaydında görünür. [Mimari kararlar](docs/architecture.md) · [Rakip paket ve test dersleri](research/competitor-analysis.md)

## İhlal tespiti ve düzeltme

1. **Kaydet.** Etkilenen sürüm, beceri veya paket, ilgili anayasa maddesi, yeniden üretim vakası ve beklenen davranış yazılır. Özel metin yerine izinli örnek veya anonimleştirilmiş yeniden üretim kullanılır.
2. **Sınırla.** Kritik sadakat hatası, izinsiz içerik dağıtımı veya kanıtsız destek iddiası doğrulanırsa etkilenen değişikliğin birleştirilmesi veya yayını durdurulur. Sorun yayımlanmış bir sürümdeyse etkilenen kapsam kaydedilir ve düzeltme ya da geri çekme işlemi planlanır.
3. **Düzelt ve doğrula.** Etkilenen kural, paket, kaynak ya da belge düzeltilir veya kapsamdan çıkarılır. Davranış hatası için regresyon vakası eklenir. Kritik hatada düzeltme, aynı girdiye ek olarak yeni bağımsız vakalarda doğrulanır. Lisans sorununda dağıtılan varlığın kaldırıldığı veya izin kaydının tamamlandığı doğrulanır.
4. **Kapat.** Bakımcı, yapılan düzeltmeye, geçen kontrollere ve varsa değişen destek kapsamına bağlantı vererek kaydı kapatır. Sınanmamış sonuçlar açık kalır. Ürün yayını, ilgili yayın koşulları sağlandığında devam eder.

## Anayasanın güncellenmesi

- Tekrarlanan bir ihlal sınıfı, yeni kanıt, standart değişikliği veya onaylı ürün kapsamı değişikliği anayasa değişikliği gerekçesi olabilir. Tekil bir test başarısızlığını geçerli göstermek için yayın ölçütleri geriye dönük değiştirilmez.
- Değişiklik önerisi etkilenen maddeleri, gerekçeyi, kanıtı, kullanıcı ve katkıcı etkisini, geçiş adımını ve yürürlük noktasını içerir. Proje bakımcısının açık onayıyla yürürlüğe girer. Etkilenen mimari belge, değerlendirme protokolü veya katkı koşulları aynı değişiklikte güncellenir.
- Anayasa sürümü ürün etiketinden ayrı izlenir. Uygulama koşulunu değiştiren kararlarda değişiklik kaydına tarih, madde ve kısa gerekçe eklenir. Yazım ve bağlantı düzeltmeleri yama sürümü, mevcut yükümlülüklerle uyumlu eklemeler küçük sürüm, yükümlülükleri veya yayın koşullarını değiştiren kararlar büyük sürüm olarak kaydedilir.

### Anayasa değişiklik kaydı

| Sürüm | Değişiklik |
| --- | --- |
| 1.0.0 | Araştırma ve mimari plan temelinde ilk proje anayasası. |
