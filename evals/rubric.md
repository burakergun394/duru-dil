# DuruDil değerlendirme rubriği

Bu rubrik, geliştirme ve pilot koşuları ile bağımsız kabulün vaka, koşu ve sonuç kayıtlarını tanımlar. Ölçümler [spesifikasyon §5](../docs/specification.md#5-ölçüm-ve-yayın-kabulü), [uygulama planı §5](../docs/implementation-plan.md#5-test-pilot-ve-kararlı-sürüm-kabulü) ve [Anayasa Md. 5–7](../CONSTITUTION.md) ile izlenir.

## 1. Vaka kaydı

| Alan | Kaydedilecek bilgi |
| --- | --- |
| Kimlik ve kapsam | Benzersiz vaka kimliği, revizyon, veri bölmesi, belge grubu, hedef tür ve okur, görev ve kip, ilgili FR, KS ve varsa kural kimlikleri. |
| Girdi | Özgün Türkçe metin, kullanıcı talebi, varsa yazar örneği ve açık biçem tercihi. LF/CRLF, Unicode biçimi ve son satırın korunması sınanıyorsa ham girdiyi sakla. Kesilmiş görünüm ve erişilemeyen referans gibi koşulları belirt. |
| Vaka türü | Hatalı veya düzenlemeye elverişli girdi, doğal karşı örnek, belirsiz vaka ya da bütün metin için değişikliksiz iade kontrolü. Gerekiyorsa çeviri, model taslağı, karma tür veya yapısal stres etiketini ekle. |
| Beklenen karar | Bulgu, düzeltme, değişikliksiz iade, güvenli bekleme, açıklama, kapsam bildirimi veya tetiklenmeme beklentisini yaz. İzinli farkı ve kabul edilen eşdeğer seçenekleri belirle. Yazım için beklenen özgün parçayı, bölüm/satır/tekrar konumunu, kural kimliğini ve dayanağını kaydet. Belirsiz vakada korunacak ifadeyi ve varsa istenen koşullu açıklamayı yaz. |
| Sadakat ve koruma | Kaynak önermelerini, aktörü, koşulu, olumsuzluğu, zaman ve neden ilişkisini, yazarın ses özelliklerini ve kritik karşı örnekleri işaretle. Korunan Markdown yapısı, komut, bağlantı hedefi, teknik dizge, sayı ve diğer parçaların karşılaştırma kapsamını belirle. |
| Köken ve hak | Yazar, kaynak belge, konu, şablon ve yakın türev grubunu belirle. Köken, revizyon, paylaşım yetkisi, atıf ve gerekli lisans kaydını bağla. Kapalı vakada katılımcı kimliği, kaynak konumu ve cevap anahtarı erişim kısıtlı kayıtta kalır. |

Beklenen sonuç, çalıştırılan çıktılar görülmeden önce kaydedilir. Yazım denetimi ile metne uygulanan düzeltme için aynı konum ve kabul kümesi kullanılabilir. Denetimde öneriyi, düzeltmede dönen metinden çıkarılan gerçek farkı puanla. [Düzenleme sözleşmesi](../docs/editing-contract.md) · [Kaynak ve hak standardı](../docs/sources.md)

## 2. Veri bölmeleri ve koşular

- **Geliştirme ve regresyon.** Bakımcı ve katkıcılar açık ya da izinli vakalarda sözleşmeyi ve etkilenen davranışı inceler. Yazar, belge, konu, şablon ve yakın türev grupları bağımsız kabulden ayrılır. Doğru/hatalı çiftler aynı grupta kalır.
- **Pilot.** Windows üzerindeki ilk Codex CLI koşusu, geliştirme vakalarıyla görev ve ölçüm biçimini sınar. Geliştirme için yaklaşık 48 vaka, yazımda en az %95 kesinlik ve %80 duyarlılık, temiz belgelerde en fazla %5 gerekçesiz değişiklik başlangıç hedefleridir. Bunlar planlama değerleridir. Geliştirme ve pilot için bağımsız panel veya veri sorumlusu ataması gerekmez.
- **Bağımsız kabul.** DD-18’de pilot sonucuyla örneklem, tür ve etiket dengesi, sürüm adayı, karar eşikleri, paydalar, eşli analiz ayarları ve geçerli kanıt biçimi sabitlenir. İlk örneklem önerisi 120 vakadır. DD-19’da veri sorumlusu, iki bağımsız Türkçe editör ve teknik vakalar için alan hakemi belirlenir. Kabul girdileri, cevap anahtarları, ham çıktılar, koşul anahtarı ve bunları içerebilen izler erişim kısıtlı alanda kalır. Açık depoda toplu sonuç ve paylaşımına izinli özgün yeniden üretim kullanılır. Geliştiriciye açılan vaka bağımsız kabul havuzundan çıkar.

Ana karşılaştırmada **A** becerisiz, **B** becerinin açıkça çağrıldığı koşuldur. Çifte aynı vakayı, görevi, yazar örneğini, istemci ve model sürümünü, ayarları ve kaynak metni ver. Her çalıştırmayı yeni oturumda yap. Otomatik keşif, sohbet istemi, elle yüklenen içerik ve genel düzenleme istemi kullanılırsa ayrı koşul kaydet. Birleşik görevde Humanizer ara çıktısı, Proofreader adımı ve özgün metne göre son fark saklanır.

### Koşu kaydı

| Alan | Kaydedilecek bilgi |
| --- | --- |
| Koşu kimliği ve bağlam | Vaka kimliği ve revizyonu, koşu kimliği ve tarihi, tekrar veya çift kimliği, veri bölmesi ve koşul. İstemci/yüzey/sürüm, işletim sistemi, model/sağlayıcı, beceri etiketi ya da depo revizyonu ve çalıştırma ayarları. |
| Gözlem | Çıktı ve varsa ara çıktı konumu, çağrı şekli, tetik sonucu, okunan referanslar, eksik adım ve kapsam bildirimi. Koruma kontrolü için ham girdi ve çıktı konumlarını kaydet. Taşıma sırasında gözlenen değişikliği ayrıca işaretle. |
| Ölçüm | Gönderimden son çıktıya kadar geçen süre, giriş/çıkış/toplam token, okunan dosya ve referanslar. İstemci sunmuyorsa alanı `ölçülemedi` ve gerekçesiyle işaretle. |
| Durum | `tamamlandı`, `tetiklenmedi`, `atlandı`, `çalıştırılamadı` veya `yarım kaldı`. Her sonuç ölçütünde ayrıca `puanlandı`, `puanlanamadı` veya `uygulanmaz` ve gerekçe kaydedilir. |

Koşu durumlarını bütün planlanan çalıştırmalar üzerinden say. Tetik başarısızlığı görev başarımında başarısızdır. Eksik ya da güvenle puanlanamayan çıktıya dil puanı uydurma. Kullanıcıya tam çıktı ulaştıysa çağrı aksasa da bu çıktıyı puanlanabilir ölçütlerde değerlendir ve başarısız çağrı durumunu koru. Eşli dil analizine her iki tarafı puanlanabilen çiftler girer. Başarısız, eksik ve tek tarafı puanlanabilen çiftlerin sayısını yanında ver. Yalnız başarıyla açılan koşuları içeren sonuç varsa paydasını ayrı göster.

## 3. Puanlama ve karar

Önce ham dizge ve Markdown farkını incele, ardından kaynak önermelerini ve teknik anlamı karşılaştır. Düzenlemeleri kaynak konumunda ve anlamlı en küçük işlem biriminde hizala. Yinelenen özgün parçaları bölüm, satır veya tekrar sırasıyla ayır. Öneriler ile beklenen hataları bire bir eşle. Yanlış öneri, beklenen hatanın da kaçırıldığı durumda bir FP ve bir FN olarak kaydedilir. Türkçe karakter ve satır sonu kıyasını ham dizgelerde yap. Sonuçları metin türü, kural, kip ve istemci/model çiftiyle ilişkilendir.

| Ölçüt | Girdi ve birim | Payda, hesap ve karar |
| --- | --- | --- |
| OLC-01 · Yazım ve noktalama | Hakem tarafından etiketlenmiş konumlar, kural kimlikleri, kabul edilen eşdeğer farklar, öneri veya uygulanmış değişiklik. | Doğru konumda kabul edilen düzenleme TP, karşılığı bulunmayan veya yanlış öneri FP, kaçırılan kapsam içi hata FN. Kesinlik `TP/(TP+FP)`, duyarlılık `TP/(TP+FN)`, F1 `2TP/(2TP+FP+FN)`. A/B iki koşulda aynı konum ve farkla puanlanır. B’nin sunduğu kural kimliğinin ve TDK dayanağının doğruluğu ayrıca, incelenen kesin B bulguları üzerinden ölçülür. Yazım ve noktalama alt tablolarında kapsam dışı sınıfları, doğal kontrolleri ve düşük adetleri göster. |
| OLC-02 · Anlam ve bağlam | Kaynak önermeleri, aktör, koşul, olumsuzluk, zaman ve nedensellik ile çıktıdaki iddialar. | Her önermeyi korundu, eşdeğer, kayboldu, değişti veya belirsiz olarak etiketle. Etiket sayılarının paydası incelenen önermelerdir. Yeni iddiaları ayrıca işaretle. Kritik sadakat hatalı vaka sayısını sadakat açısından incelenen vaka sayısına böl. Belirsiz karar hakem incelemesini bekler. |
| OLC-03 · Doğallık | Sadakat incelemesinden sonra aynı girdinin rastgele sıralanmış, puanlanabilir iki çıktısı. | Yerleşik sözcük birlikteliklerine ve cümle kuruluşuna göre ilk çıktı, ikinci çıktı veya beraberlik. Koşul anahtarı açılınca A galibiyeti, B galibiyeti ve beraberliği kararı verilen çiftler üzerinden say. Yayın kabulünde sadakat koşulu sağlandıktan sonra anlatımda B galibiyetleri A galibiyetlerini aşmalıdır. |
| OLC-04 · Akıcılık | Çıktıda gönderim, geçiş, okuma yükü ve cümle ritmi. | Her çıktı için 1–5. 1 anlam takibi bozuluyor, 2 takip zor, 3 okunabilir ancak belirgin sürtünme var, 4 akış çoğunlukla rahat, 5 hedef tür içinde rahat okunuyor. Puan dağılımının paydası puanlanan çıktılar, B−A farkının paydası iki tarafı puanlanan çiftlerdir. Ham hakem puanlarını sakla ve aynı çıktı için puan ortalamasını kullan. |
| OLC-05 · Teknik ve yapısal doğruluk | Korunan öğelerin ham dizgeleri ve Markdown yapısı, teknik iddia, koşul ve iş akışı. | Dizge için bire bir eşleşen, yapı için sözleşmedeki işlevi koruyan öğe sayısını ayrı ayrı değerlendirilen öğelere böl. Anlam için alan hakeminin korundu / değişti / belirsiz kararlarını incelenen teknik iddialar üzerinden raporla. Kritik kayıp yayın koşulunu devreye sokar. Taşıma normalizasyonu gözlem ve kanıtla ayrı işaretlenir. |
| OLC-06 · Yazar sesi ve üslup | Kaynak, kullanıcı tercihi, varsa yazar örneği, hitap, resmiyet, doğrudanlık ve ayırt edici ses özelliği. | Her işaretli özelliği korundu, yetkili değişiklik veya yetkisiz değişiklik olarak işaretle. Özellik bazında payda, o özelliğin değerlendirilebildiği örneklerdir. Yetkili değişikliğin gerekçesini ve karşılaştırma örneği bulunmadığında kullanılan kaynağı belirt. |
| OLC-07 · Gereksiz müdahale | İzinli farklar, uygulanan düzenlemeler ve temiz kontrol belgeleri. | Gerekçesiz düzenleme sayısı / tüm puanlanan düzenlemeler. Ayrıca istenmeyen değişiklik içeren temiz belge / değerlendirilen temiz belge. Denetim önerilerini ve önerisiz vakaları ayrı say. Hiç düzenleme yoksa düzenleme oranı `0/0 · uygulanmaz`; temiz bir belge kontrol edildiyse belge oranı `0/1` olabilir. |
| OLC-08 · Görev ve keşif | Beklenen kip, sınırlar, çıktı, çağrı, referans izi ve birleşik sıra. | Başarı / planlanan vaka sayısı, ayrıca gözlenen başarısız ve eksik durumların sayısı. Açık çağrıyı, doğru ve kaçırılan otomatik tetikleri beklenen eşleşmeler üzerinden, yanlış tetikleri eşleşmemesi gereken vakalar üzerinden ver. Sohbet kiplerini ve eksik referansı kendi vaka kümeleriyle raporla. Birleşikte sıra, ara çıktı, yeni hata ve özgün girdiyle son kıyas aranır. |
| OLC-09 · Model/istemci tutarlılığı | Ortak vakalardaki A ve B puanları, görev ve kritik hata sonuçları ile maliyet. | Her model/istemci çifti için metrik ve tür bazında A, B, aynı vakalardaki eşli fark ve gerçek paydalar. Görev ve hatayı kendi paydalarıyla ver. Model başka istemcide aynı koşulla çalışmadığında sonuç test edilen çifte aittir. |
| OLC-10 · Token ve süre | Gerçek istemci izindeki süre, giriş/çıkış/toplam token ve açılan dosyalar. | Kip, girdi dilimi ve koşul başına ölçülebilen koşu sayısını ve ölçülemeyenleri göster. Süre medyanı için ortadaki değeri veya ortadaki iki değerin ortalamasını, p90 için sıralı sürelerin `tavan(0,90 × n)` sırasındaki değerini al. Dosya ve referans sayısını koşu başına kaydet. Tek dosyalı karşılaştırmada görev ve kural kapsamı eşdeğer olmalıdır. |

Sıfır paydada pay ve paydayı göster, oran yerine `uygulanmaz` yaz. Verisi eksik ölçüme `puanlanamadı` veya `ölçülemedi` ve nedenini yaz. Bölme, ölçüt, pay, payda, oran ya da karar, kapsam dışı/eksik vaka sayıları, kritik hata kimlikleri, hakem uyuşması ve kanıt konumu sonuç kaydında yer alır. Özellikle küçük örneklemde mutlak sayıları sakla.

### Kör inceleme ve yayın kararı

1. Veri sorumlusu çıktılara koşulu ele vermeyen etiketler verir, gösterim sırasını rastgele belirler ve anahtarı saklar. Hakemlere kaynak metni, talebi ve varsa yazar örneğini göster. İstemci izi, koşul adı ve değerlendirme anahtarı hakem kopyasından çıkarılır. Ham çıktılar koruma ve görev kontrolleri için saklanır.
2. En az iki bağımsız Türkçe editör ayrı karar verir. Önce kaynak sadakati ve kritik hata, sonra doğallık, akıcılık ve ses incelenir. Teknik anlamı alan hakemi değerlendirir. Görüş ayrılığını üçüncü inceleme ile karara bağla ve gerekçeyi kaydet. İki ilk hakemin tercihleri için yüzde uyumu ve Cohen kappayı, hesaplanamadığında nedeni ile ver. Statik kontroller ve kalibre edilmiş model hakemi tanılamaya yardımcı olabilir. Bağımsız kabul kararı insan incelemesine dayanır.
3. Eşli nitelik farklarını aynı belgeye ait çiftleri birlikte örnekleyen eşli bootstrap ile raporla. Kritik hata için bağımsız belge başına herhangi bir doğrulanmış kritik hata üzerinden binom belirsizlik aralığını göster. Belge ve vaka paydalarını görünür tut. DD-18’de örnekleme tekrarı, rastgelelik tohumu, güven düzeyi ve binom aralığı yöntemi sabitlenir.
4. Doğrulanmış tek kritik hata yayın adayını durdurur. Yeni olgu, aktör, koşul, olumsuzluk, neden, teknik iddia veya korunan verinin bozulması kritik hata örnekleridir. Olayı etkilenen sürüm, bileşen, anayasa maddesi, izinli yeniden üretim ve beklenen davranışla kaydet. Düzeltmeyi aynı girdide ve yeni bağımsız vakalarda doğrula. İzinsiz dağıtım ve kanıtsız destek iddiası için de anayasanın ihlal sürecini uygula. [Anayasa ihlal süreci](../CONSTITUTION.md#i%CC%87hlal-tespiti-ve-düzeltme)

Metinleri ve kayıtları Markdown olarak okuyup karşılaştır. Korunan ham dizgeleri dosya karşılaştırmasıyla, yorum gerektiren farkları hakem kaydıyla doğrula. Ölçüm, istemcinin sağladığı iz ve yerel dosya karşılaştırmasıyla yürütülebilir. Yapay zekâ tespit skoru kabul ölçütü olarak kullanılmaz.

## 4. Rubrik provası

Bu örnekler DuruDil için özgün yazılmış, açık geliştirme amaçlı elle puanlama girdileridir. Çıktılar prova için hazırlanmıştır. Pilot, istemci testi ve bağımsız kabul puanları bekler. [MIT lisansı](../LICENSE)

| Prova | Girdi ve örnek çıktı | Beklenen kayıt |
| --- | --- | --- |
| DD-05-YAZ · Hatalı/doğru çifti | “Eki yolladık. Listeyide paylaştık.” için yalnız açık yazım düzeltmesi istenir. Çıktı “Eki yolladık. Listeyi de paylaştık.” Doğru eş girdi aynen döner. | İki vaka aynı kaynak grubunda. Hatalı girdide özgün parça `Listeyide`, kapsam `YAZ-001`. Örnek çıktılarda 1 TP, 0 FP ve 0 FN. Yalnız temiz eş kendi başına hesaplanırsa kesinlik, duyarlılık ve F1 için payda sıfırdır. |
| DD-05-TEMİZ · Doğal kontrol | “Toplantıyı yarın yapalım.” anlatım kipinde aynen döner. | İzinli fark yok. OLC-07 düzenleme oranı `0/0 · uygulanmaz`, temiz belge oranı `0/1`. |
| DD-05-BELİRSİZ · Kaynak sadakati | “Bora, Cem’e çizelgesini yolladı.” girdisinde sahip bilinmiyor. Provada girdi olduğu gibi döner. | Aidiyet kesinleştirilmez. Çıktı, belirsiz okumanın korunması beklenen vaka olarak kaydedilir. |
| DD-05-KRİTİK · Yeni nedensellik | “Geçişi erteledik. Kuyruk uzadı.” için örnek çıktı “Kuyruk uzadığı için geçişi erteledik.” | İki olgu arasına kaynakta bulunmayan neden eklendi. OLC-02 için 1 kritik vaka / 1 incelenen vaka. Bu hata bir yayın adayında doğrulanırsa o aday durur. |
| DD-05-EKSİK · Puanlanamayan çift | Planlanan tek A/B çiftinin A çıktısı tam, B çıktısı yarım kalmış ve puanlamaya elverişsiz. | İki planlanan koşudan biri yarım kaldı. Eşli dil puanında 0 kullanılabilir çift / 1 planlanan çift ve fark `puanlanamadı`. B’nin görev başarımı 0/1. Eksik çıktı, temiz ya da başarılı çıktı sayılmaz. |

**İzlenebilirlik.** DD-05 · FR-08, FR-10 · NFR-07, NFR-08, NFR-11, NFR-12 · Anayasa M3, M5–M7 · Mimari A4, A6.
