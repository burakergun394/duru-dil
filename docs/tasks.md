# DuruDil uygulama görevleri

Bu liste [onaylı uygulama planını](implementation-plan.md) yürütülebilir işlere böler. **27 görev** vardır. **22 görev MVP**, **5 görev MVP sonrası** kapsamındadır. Kutular uygulama durumunu gösterir. Her görev başlangıçta açıktır.

Öncelik **P0** temel davranış ve kararlı sürüm koşulu, **P1** tamamlayıcı MVP davranışı veya dokümantasyon, **P2** MVP sonrası iş anlamına gelir. FR, NFR, SR, KS ve OLC kimlikleri [spesifikasyona](specification.md), M kimlikleri [anayasaya](../CONSTITUTION.md), A kimlikleri [mimari bölümlerine](architecture.md) aittir. Dosya yolları gelecekteki görevlerin yazma kapsamıdır.

### Uygulama sırası ve kritik bağımlılıklar

- **İlk adım.** DD-01 ve DD-02 paralel başlar. Ardından DD-03, DD-04 ve DD-05 kendi ön koşulları sağlandıkça yürür.
- **Çekirdek.** DD-06–DD-09 farklı referans ve vaka dosyalarında paralel yürüyebilir. DD-10 ve DD-11 kendi referanslarına bağlıdır. Birleşik çalışma ve sohbet istemi DD-12 ve DD-13 ile tamamlanır. DD-14 kesişen regresyonları bir araya getirir.
- **Pilot.** DD-15 ve DD-16 farklı uyumluluk bölümlerinde paralel yürüyebilir. DD-17 yalnız DD-14 ve **DD-15** tamamlandığında başlar. Claude Code kanıtı veya DD-19, Windows/Codex pilotunu bekletmez. DD-18 bağımsız veri açılmadan kabul protokolünü sabitler.
- **Bağımsız kabul ve sürüm.** DD-19, DD-05’ten sonra ayrı yürütülebilir. DD-20 için **DD-16, DD-18 ve DD-19** gerekir. DD-21 kurulum kanıtlarından sonra kabul koşusuyla paralel ilerleyebilir. DD-22 için **DD-20 ve DD-21** geçmelidir. Eklenti DD-23 kararlı sürümden sonra başlar.

Bir kritik geliştirme zinciri **DD-01 → DD-03 → DD-06 → DD-10 → DD-12 → DD-14 → DD-17 → DD-18 → DD-20 → DD-22**. DD-02, DD-04, DD-05, Humanizer işleri, sohbet yolu ve Codex kanıtı bu zincire katılan diğer zorunlu ön koşullardır. DD-19 bağımsız kabulün, DD-16 ikinci istemci kanıtının birleşme noktasıdır.

İlk çıktılar düzenleme sözleşmesi ve kural standardıdır. Referans veya beceri davranışını değiştiren her görev, etkilenen vakayı aynı işte hazırlar veya doğrular. Bağımsız kabul girdileri, anahtarlar ve bunları içerebilen ham koşu izleri erişim kısıtlı alanda kalır. Doğrulanmış kritik hata kararlı sürümü durdurur.

## 1. İlk uygulama temeli

- [x] **DD-01 — Metin düzenleme sözleşmesini yaz**
  - **Öncelik** P0.
  - **Açıklama** İstek kipleri, tek Türkçe metin, bölüm sınırı, bulgu konumu ve değişikliksiz iade davranışını tanımla. Ortak koruma metninin asıl sözleşmesini burada belirle.
  - **İzlenebilirlik** FR-01, FR-02, FR-03, FR-05, FR-06, FR-08, FR-09, FR-10, FR-11, FR-12, FR-13 · Anayasa M1, M2, M3, M4 · Mimari A1, A2, A3.
  - **Bağımlılıklar** Yok.
  - **Dosyalar** `docs/editing-contract.md`.
  - **Kabul kriterleri** Denetim/düzeltme ayrımı, özgün parça ve yinelenen konum gösterimi, Markdown ve teknik korumalar, kesilmiş girdi, belirsizlik ve kaynak dışı olgu sınırı örneklerle tanımlanır.
  - **Test ve doğrulama** KS-04, KS-11–KS-13, KS-16, KS-18, KS-19 ve KS-21 beklentilerini sözleşme üzerinden elle doğrula.

- [x] **DD-02 — Türkçe kural ve kaynak kayıt standardını yaz**
  - **Öncelik** P0.
  - **Açıklama** Kalıcı kimlik, dayanak sınıfı, kanıt ve hak alanları, etkinleştirme koşulu, örnek tipi, çakışma ve sürümleme düzenini belirle.
  - **İzlenebilirlik** FR-04, FR-06, FR-07, NFR-05, NFR-06, NFR-08, NFR-09 · Anayasa M1, M2, M4, M6, M7 · Mimari A2, A4.
  - **Bağımlılıklar** Yok.
  - **Dosyalar** `docs/sources.md`.
  - **Kabul kriterleri** Standart yazım, bağlama bağlı dil bilgisi, editoryal tercih ve hipotez ayırt edilir. Kural kaydı normatif alt madde veya gerekçe, revizyon, tarih, izin, koşul, istisna ve vaka kimliğini gerektirir.
  - **Test ve doğrulama** Bir yazım ve bir editoryal kayıt taslağı üzerinde alanların yeterliliğini incele. Eksik hak, eksik kaynak ve çakışan kimlik örneklerinin etkinleşmediğini doğrula.

- [ ] **DD-03 — Minimal yerleşimi ve ajan katkı talimatlarını oluştur**
  - **Öncelik** P0.
  - **Açıklama** Kök katkı talimatı ile iki istemci için ortak uyumluluk kaydı iskeletini kur. Beceri, istem ve vaka dizinleri ilk içerik görevinde açılır.
  - **İzlenebilirlik** NFR-01, NFR-02, NFR-05, NFR-08, NFR-09, NFR-10, NFR-12 · Anayasa M4, M5, M6, M7 · Mimari A2, A4, A5.
  - **Bağımlılıklar** `DD-01`, `DD-02`.
  - **Dosyalar** `AGENTS.md`, `docs/compatibility.md`.
  - **Kabul kriterleri** AGENTS.md belge önceliğini, izinli dosya kapsamını, katkıda değişen kural ile sorun, gerekçe ve test kanıtı kaydını, kaynak haklarını, kapalı veri ayrımını ve kritik hata sürecini açıklar. Uyumluluk tablosu Codex CLI ve Claude Code için ayrı, henüz doğrulanmamış bölümler içerir.
  - **Test ve doğrulama** Mimari §4 ile ağaç ve talimatları karşılaştır. Bağlantıları ve tanımsız dosya sorumluluklarını kontrol et.

- [ ] **DD-04 — İlk kural kaynaklarını ve kullanım haklarını doğrula**
  - **Öncelik** P0.
  - **Açıklama** TDK’nın ilk adaylarına madde düzeyinde dayanak, anlatım adaylarına Türkçe araştırma veya editoryal gerekçe ve örneklere izin kaydı bağla.
  - **İzlenebilirlik** FR-02, FR-04, FR-07, NFR-06, NFR-08 · Anayasa M1, M2, M5, M6 · Mimari A2, A3, A4.
  - **Bağımlılıklar** `DD-02`.
  - **Dosyalar** `docs/sources.md`.
  - **Kabul kriterleri** Her etkin aday ilgili bağlantı, madde, eser/sürüm, kontrol tarihi ve hak kaydıyla izlenir. Doğrulanamayan aday beklemede kalır. Zorunlu ailede boşluk varsa kapsamı bakımcı çözer.
  - **Test ve doğrulama** TDK ek, noktalama ve birleşik kelime hükümlerini tek tek incele. Kılavuz metni, üçüncü taraf örneği veya veri kopyalanmışsa dağıtım iznini doğrula.

- [ ] **DD-05 — Değerlendirme rubriğini ve vaka biçimini hazırla**
  - **Öncelik** P0.
  - **Açıklama** Vaka, koşu ve sonuç kayıt biçimini belirle. Geliştirme ve bağımsız kabul protokollerini ayır. Mevcut araçlarla uygulanabilir ölçüm adımlarını yaz.
  - **İzlenebilirlik** FR-08, FR-10, NFR-07, NFR-08, NFR-11, NFR-12 · Anayasa M3, M5, M6, M7 · Mimari A4, A6.
  - **Bağımlılıklar** `DD-01`, `DD-02`.
  - **Dosyalar** `evals/rubric.md`.
  - **Kabul kriterleri** OLC-01–OLC-10 için girdi, payda ve karar yöntemi belirlenir. Hatalı/doğru/belirsiz örnekler, koşu durumları, A/B, kritik hata, veri ayrımı ve kör inceleme izlenir. Geliştirme ve pilot için bağımsız rol ataması aranmaz.
  - **Test ve doğrulama** Bir yazım çifti, temiz metin ve kritik sadakat vakası üzerinde rubriği prova et. Eksik koşu ve sıfır payda davranışını kontrol et.

## 2. Kural koleksiyonları ve çekirdek beceriler

- [ ] **DD-06 — Proofreader ek, bağlaç ve tekil yazım kurallarını hazırla**
  - **Öncelik** P0.
  - **Açıklama** İlk `da/de`, `ki`, `mı/mi/mu/mü` ve yalnız doğrulanmış başlangıç sözcük biçimlerini vaka ile birlikte yaz.
  - **İzlenebilirlik** FR-02, FR-03, FR-04, NFR-05, NFR-06, NFR-07 · Anayasa M1, M2, M3, M5, M6 · Mimari A1, A2, A3.
  - **Bağımlılıklar** `DD-03`, `DD-04`, `DD-05`.
  - **Dosyalar** `skills/durudil-proofread/references/ekler-ve-baglaclar.md`, `evals/cases/proofread-ekler.md`.
  - **Kabul kriterleri** YAZ-001–YAZ-003 ve kaynağı doğrulanan YAZ-007 adayının etkin kayıtları ayrı kimlik taşır. Bağlaç/ek, kalıplaşmış biçim, soru/koşul ve teknik kimlik vakaları bağlama göre ayrılır.
  - **Test ve doğrulama** Her kuralda bir pozitif, bir doğal karşı örnek ve riskli okumada belirsiz vaka ile madde eşlemesini incele. KS-02 ve KS-12’yi hazırla.

- [ ] **DD-07 — Proofreader noktalama kurallarını hazırla**
  - **Öncelik** P0.
  - **Açıklama** Düzyazı boşluğu, açık virgül hatası ve kesme işareti için dar kayıtlar ile karşı örnekleri birlikte yaz.
  - **İzlenebilirlik** FR-02, FR-03, FR-04, FR-10, NFR-06, NFR-07 · Anayasa M2, M3, M5, M6 · Mimari A1, A2, A3.
  - **Bağımlılıklar** `DD-03`, `DD-04`, `DD-05`.
  - **Dosyalar** `skills/durudil-proofread/references/noktalama-ve-kesme.md`, `evals/cases/proofread-noktalama.md`.
  - **Kabul kriterleri** YAZ-004–YAZ-006 bağlam ve istisnalarıyla kayda girer. Özel ad ve kurum adı ayrı ele alınır. Ondalık, sürüm, URI, kod ve işlevli sıralama virgülü korunur.
  - **Test ve doğrulama** KS-12, KS-15 ve KS-16 ile hatalı, doğal ve korunan dizge örneklerini madde ve beklenen fark üzerinden denetle.

- [ ] **DD-08 — Humanizer akıcılık ve anlatım kurallarını hazırla**
  - **Öncelik** P0.
  - **Açıklama** İşlevsiz tekrar, geçiş, kapanış, açık öge uyuşmazlığı ve çeviri etkisi adayları için Türkçe örneğe dayanan düzenleme kararlarını yaz.
  - **İzlenebilirlik** FR-05, FR-06, FR-07, FR-08, NFR-05, NFR-06, NFR-07 · Anayasa M1, M2, M3, M5, M6 · Mimari A1, A2.
  - **Bağımlılıklar** `DD-03`, `DD-04`, `DD-05`.
  - **Dosyalar** `skills/durudil-humanize/references/akicilik.md`, `evals/cases/humanize-akicilik.md`.
  - **Kabul kriterleri** ANL-001–ANL-004, müdahale koşulu ve doğal karşı örnek taşır. Açık öge uyuşmazlığı ile belirsiz gönderim ayrılır. Çeviri etkisi örneği kaynak iddiasını güçlendirmez.
  - **Test ve doğrulama** KS-03, KS-06, KS-07, KS-08 ve KS-17 üzerinde kaynak önermesi, vurgu ve kabul edilebilir en küçük düzenleme karşılaştırılır.

- [ ] **DD-09 — Humanizer tür ve yazar sesi kurallarını hazırla**
  - **Öncelik** P0.
  - **Açıklama** Birincil türlere göre hitap, doğrudanlık, resmiyet ve proje terminolojisi kararlarını yaz. Akademik ve gündelik metinler için koruma kontrolleri oluştur.
  - **İzlenebilirlik** FR-05, FR-07, FR-08, FR-09, FR-10, NFR-06, NFR-07 · Anayasa M1, M2, M3, M5 · Mimari A1, A2, A3.
  - **Bağımlılıklar** `DD-03`, `DD-04`, `DD-05`.
  - **Dosyalar** `skills/durudil-humanize/references/metin-turleri.md`, `evals/cases/humanize-turler.md`.
  - **Kabul kriterleri** ANL-005 tür ve yazar tercihine bağlıdır. Yöntem edilgeni, kibar rica, doğal devriklik ve teknik terime dokunmama örnekleri vardır. Akademik ve gündelik kontroller destek iddiasının sınırını korur.
  - **Test ve doğrulama** KS-01, KS-04, KS-05 ve KS-10’da hitap, yazar sesi ve teknik yapı korunmasını karşılaştır. Sosyal medya KS-09’u keşif olarak etiketle.

- [ ] **DD-10 — durudil-proofread girişini oluştur**
  - **Öncelik** P0.
  - **Açıklama** Bağımsız Agent Skills girişinde denetim ve düzeltme kiplerini, tetik sınırını, ortak korumaları ve iki yerel referansın okunma koşulunu uygula.
  - **İzlenebilirlik** FR-01, FR-02, FR-03, FR-04, FR-10, FR-11, FR-13, NFR-01, NFR-02, NFR-04, NFR-05 · Anayasa M2, M3, M4, M5 · Mimari A1, A2, A3.
  - **Bağımlılıklar** `DD-06`, `DD-07`.
  - **Dosyalar** `skills/durudil-proofread/SKILL.md`.
  - **Kabul kriterleri** Giriş, klasör adıyla eşleşir. Kesin bulgu kural ve kaynağa bağlanır. Temiz metne hata eklenmez. Eksik referans ve üretim brifi durumları tanımlıdır.
  - **Test ve doğrulama** Üst bilgi ve göreli yolları doğrula. Denetim ve düzeltmeye ait KS-02, KS-04, KS-11 ve KS-14 koşularını geliştirici ortamında prova et.

- [ ] **DD-11 — durudil-humanize girişini oluştur**
  - **Öncelik** P0.
  - **Açıklama** Bağımsız Agent Skills girişinde mevcut metinde küçük müdahale, tetik sınırı, ortak korumalar ve yerel referans seçimini tanımla.
  - **İzlenebilirlik** FR-01, FR-05, FR-06, FR-07, FR-08, FR-09, FR-10, FR-11, FR-13, NFR-01, NFR-02, NFR-04, NFR-05 · Anayasa M1, M3, M4, M5 · Mimari A1, A2, A3.
  - **Bağımlılıklar** `DD-08`, `DD-09`.
  - **Dosyalar** `skills/durudil-humanize/SKILL.md`.
  - **Kabul kriterleri** Temiz metin aynen döner. Açıklama isteğe bağlıdır. Belirsiz aktör veya aidiyet korunur. Otomatik tetikte salt üretim ve salt yazım isteği dışarıda kalır.
  - **Test ve doğrulama** Üst bilgi ve göreli yolları doğrula. KS-01, KS-07, KS-10, KS-11, KS-17 ve KS-20 koşularını geliştirici ortamında prova et.

- [ ] **DD-12 — Sıralı birleşik kullanımı tanımla ve sına**
  - **Öncelik** P0.
  - **Açıklama** İki bağımsız çağrıyı mevcut sözleşme altında birleştir. İstek kipine göre denetim veya açık düzeltme uygula ve sonucu kaynakla karşılaştır.
  - **İzlenebilirlik** FR-02, FR-03, FR-05, FR-08, FR-10, FR-11, NFR-07 · Anayasa M3, M4, M5 · Mimari A1, A2, A6.
  - **Bağımlılıklar** `DD-10`, `DD-11`.
  - **Dosyalar** `docs/editing-contract.md` birleşik örneği, `evals/cases/birlesik.md`.
  - **Kabul kriterleri** Humanizer, Proofreader ve özgün metinle son karşılaştırma ayrı gözlenir. Kullanıcı yalnız denetim isterse bulgular uygulanmaz. Birleşik akışta iki bağımsız beceri yeterlidir.
  - **Test ve doğrulama** KS-13 ve KS-21’de çağrıları, ara çıktıyı ve son farkı kaydet. KS-21’in denetim ve düzeltme kiplerini ayrı çalıştır. Temiz girdi, eksik adım ve yeni hata olup olmadığını ayrıca kontrol et.

- [ ] **DD-13 — İki kipli sohbet istemini hazırla**
  - **Öncelik** P1.
  - **Açıklama** Dosya ve beceri erişimi olmayan sohbet için kopyalanabilir istem ve seçilen kiplerde geçerli olan doğrulanmış alt kümeyi hazırla.
  - **İzlenebilirlik** FR-02, FR-03, FR-05, FR-08, FR-10, FR-12, NFR-05, NFR-06, NFR-07 · Anayasa M2, M3, M4, M5 · Mimari A1, A2, A5.
  - **Bağımlılıklar** `DD-10`, `DD-11`.
  - **Dosyalar** `prompts/durudil.md`, `evals/cases/sohbet.md`.
  - **Kabul kriterleri** İstem iki kipi açıkça sunar. Alt küme asıl kural kimliklerine bağlanır. Üç girişte ortak koruma bölümü bire bir eşleşir. İstem dosyaya başvurmadan çalışır.
  - **Test ve doğrulama** KS-22’yi dosya erişimsiz iki ayrı oturumda çalıştır. Eksik kuralın kesin bulguya dönüşmediğini ve doğrulanmış kapsamı aşmadığını kontrol et.

- [ ] **DD-14 — Kesişen regresyonları ve yapı doğrulamasını tamamla**
  - **Öncelik** P0.
  - **Açıklama** Kurallarla gelen vakaları yeniden kullan. Kimlik, koruma ve Markdown davranışını kesişen örneklerle doğrula.
  - **İzlenebilirlik** FR-01, FR-04, FR-05, FR-08, FR-10, FR-11, FR-12, FR-13, NFR-02, NFR-05, NFR-07, NFR-12 · Anayasa M1, M3, M4, M5, M7 · Mimari A2, A4, A6.
  - **Bağımlılıklar** `DD-12`, `DD-13`.
  - **Dosyalar** `evals/cases/regresyon.md`, gerekirse `evals/rubric.md` geliştirme kontrol notu.
  - **Kabul kriterleri** Karma Markdown, Unicode/CRLF, eksik girdi, son satır, gömülü talimat, eksik referans ve yeniden düzenleme için beklenen sonuç kayıtlıdır. Ortak blok, referans kapsamı ve kimliklerde çakışma yoktur.
  - **Test ve doğrulama** İki klasörü Agent Skills yapı doğrulamasından geçir. Korunan dizgeleri ve değişiklik izini mevcut araçlarla karşılaştır. KS-13, KS-14, KS-16, KS-18–KS-20’yi prova et.

## 3. İstemci uyumluluğu, pilot ve eşiklerin sabitlenmesi

- [ ] **DD-15 — Codex CLI kurulumunu ve çağrıyı doğrula**
  - **Öncelik** P0.
  - **Açıklama** Windows’taki temiz proje konumunda etiketlenecek çekirdeği bağımsız klasörlerden kur ve pilot istemci kanıtını kaydet.
  - **İzlenebilirlik** NFR-01, NFR-02, NFR-03, NFR-04, NFR-07, NFR-10 · Anayasa M4, M5, M7 · Mimari A2, A5, A6.
  - **Bağımlılıklar** `DD-10`, `DD-11`.
  - **Dosyalar** `docs/compatibility.md` Codex CLI bölümü.
  - **Kabul kriterleri** Her iki beceri listelenir, açık çağrı ve doğru otomatik seçim çalışır, yanlış görevde tetiklenme görülmez, gereken yerel dosya okunur ve beklenen çıktı üretilir. Kullanılan sürüm, işletim sistemi, model ve kurulum kapsamı görünürdür.
  - **Test ve doğrulama** KS-11, KS-14 ve KS-23 ile proje kurulumunu ve açık/örtük çağrıları ayrı çalıştır. Kişisel kurulum ayrıca denenirse kapsamı kendi satırında kaydet.

- [ ] **DD-16 — Claude Code kurulumunu ve çağrıyı doğrula**
  - **Öncelik** P0.
  - **Açıklama** Windows’taki temiz proje konumunda aynı çekirdeği bağımsız klasörlerden kur ve Claude Code kanıtını kaydet.
  - **İzlenebilirlik** NFR-01, NFR-02, NFR-03, NFR-04, NFR-07, NFR-10 · Anayasa M4, M5, M7 · Mimari A2, A5, A6.
  - **Bağımlılıklar** `DD-10`, `DD-11`.
  - **Dosyalar** `docs/compatibility.md` Claude Code bölümü.
  - **Kabul kriterleri** Her iki beceri keşfedilir, açık ve doğru otomatik çağrı çalışır, yanlış görevde tetiklenme görülmez. Yerel referans okunur ve beklenen çıktı üretilir. Kanıt yalnız çalıştırılan sürüm, ortam, model ve kurulum kapsamı için yazılır.
  - **Test ve doğrulama** KS-11, KS-14 ve KS-23 ile proje kurulumunu ve açık/örtük çağrıları ayrı çalıştır. Yerel sonucu web veya Cowork kapsamına genelleme.

- [ ] **DD-17 — Tek istemcide betiksiz pilotu çalıştır**
  - **Öncelik** P0.
  - **Açıklama** Codex CLI’da açık geliştirme vakalarını A/B, otomatik keşif, birleşik akış ve sohbet koşularında çalıştır. Bağımsız hakem veya kapalı veri kullanımı pilot ön koşulu değildir.
  - **İzlenebilirlik** FR-04, FR-05, FR-08, FR-11, FR-12, NFR-03, NFR-04, NFR-07, NFR-11 · Anayasa M3, M4, M5 · Mimari A6.
  - **Bağımlılıklar** `DD-14`, `DD-15`.
  - **Dosyalar** `evals/rubric.md` pilot özeti, gerekiyorsa `evals/cases/` geliştirme regresyonu.
  - **Kabul kriterleri** 48 geliştirme vakası, en az %95 kesinlik, en az %80 duyarlılık ve temiz kontrol belgelerinde en fazla %5 gerekçesiz değişiklik başlangıç hedefi olarak değerlendirilir. Gerçek örneklem, paydalar, erişilebilir iz, açılan dosyalar, token, medyan/p90 ve başarısız koşular ayrı kaydedilir.
  - **Test ve doğrulama** A ve B’yi aynı görev, girdi, istemci/model ve ayarla çalıştır. KS-13, KS-14 ve KS-20–KS-23 ile temiz, eksik ve birleşik davranışları puanla.

- [ ] **DD-18 — Bağımsız kabul protokolünü pilot sonucuyla sabitle**
  - **Öncelik** P0.
  - **Açıklama** Pilot sonuçlarından bağımsız kabulün sayısal eşiklerini, örneklem ve analiz kararlarını çıkar. Kabul girdileri veya puanları kullanmadan karar ver.
  - **İzlenebilirlik** NFR-07, NFR-11, NFR-12 · Anayasa M5, M7 · Mimari A6.
  - **Bağımlılıklar** `DD-17`.
  - **Dosyalar** `evals/rubric.md` sabit kabul protokolü.
  - **Kabul kriterleri** Nihai eşikler, tür/etiket dengesi, vaka sayısı, paydalar, oynaklık hesapları, A/B ve teknik inceleme yöntemi ile sürüm adayı kayıtlıdır. Kritik hata engeli korunur.
  - **Test ve doğrulama** Pilot başlangıç hedeflerini sonuç ve nihai eşiklerden ayrı olarak denetle. Protokolün bağımsız veri açılmadan sabitlendiğini ve geriye dönük eşik değişikliği olmadığını kontrol et.

## 4. Bağımsız kabul, belgeler ve kararlı sürüm

- [ ] **DD-19 — Bağımsız kabul ekibini ve kapalı veri hazırlığını tamamla**
  - **Öncelik** P0.
  - **Açıklama** Veri sorumlusunu, en az iki bağımsız Türkçe editörü ve teknik alan hakemini ata. Hakları belgelenmiş vaka kaynaklarını ayır.
  - **İzlenebilirlik** NFR-07, NFR-08, NFR-09, NFR-11 · Anayasa M5, M6, M7 · Mimari A4, A6.
  - **Bağımlılıklar** `DD-05`.
  - **Dosyalar** Görevlendirme, izin, erişim ve vaka/anahtar kayıtları erişim kısıtlı ortamda tutulur. Açık depoya bağımsız veri dosyası eklenmez.
  - **Kabul kriterleri** Yazar, kaynak, konu, şablon ve yakın türev grupları geliştirme verisinden ayrılır. Kamuya açık depoya kabul girdisi veya cevap anahtarı girmez. Bağımsız koşuya hazır rol ve erişim kaydı vardır.
  - **Test ve doğrulama** Veri sorumlusu hak ve kaynak kayıtlarını, grup kesişimlerini ve erişim sınırını kontrol eder. Nihai örneklem, DD-18’in önceden sabitlenmiş ölçütlerine göre DD-20 başında doğrulanır.

- [ ] **DD-20 — İki istemcide bağımsız kör kabulü yürüt**
  - **Öncelik** P0.
  - **Açıklama** Sabit adayı aynı görev ve vaka tabanında iki hedef istemcide ölç. Tetik, sohbet ve başarısız koşuları ana eşleştirmeden ayrı göster.
  - **İzlenebilirlik** FR-08, FR-10, FR-11, FR-12, NFR-03, NFR-07, NFR-08, NFR-09, NFR-11, NFR-12 · Anayasa M3, M5, M6, M7 · Mimari A5, A6.
  - **Bağımlılıklar** `DD-16`, `DD-18`, `DD-19`.
  - **Dosyalar** `docs/compatibility.md` kabul durumu, `evals/rubric.md` toplu kabul kaydı. Kabul girdileri, ham çıktılar, cevap anahtarları ve bunları içerebilen koşu izleri kapalı alanda kalır.
  - **Kabul kriterleri** Kör insan ve teknik inceleme, tür ve istemci/model başına pay/payda, doğal kontrol, üslup ve belirsizlik aralıklarıyla raporlanır. Bağımsız kabulü kural yazarı tek başına onaylayamaz. Kritik hata varken yayın sonucu geçmez.
  - **Test ve doğrulama** Sabit A/B protokolü ve OLC-01–OLC-10 ölçüm kaydını uygula. Pilot değişikliklerinin etkilediği istemci kontrollerini sabit adayda tekrarla. Bağımsız editörler sadakat ve dil kararını, alan hakemi teknik kararı verir. Kritik hata düzeltilince aynı girdi ve yeni bağımsız vakalar çalıştırılır. Açık regresyona yalnız paylaşımına izinli yeniden üretim girer.

- [ ] **DD-21 — Kullanım ve kurulum dokümantasyonunu hazırla**
  - **Öncelik** P1.
  - **Açıklama** İki bağımsız klasörün kurulumunu, açık/otomatik çağrıyı, kipleri, birleşik sırayı, sohbet seçeneğini ve doğrulanmış kapsamı belgele.
  - **İzlenebilirlik** FR-01, FR-02, FR-03, FR-05, FR-11, FR-12, NFR-03, NFR-09, NFR-10 · Anayasa M4, M5, M7 · Mimari A1, A5, A6.
  - **Bağımlılıklar** `DD-12`, `DD-13`, `DD-15`, `DD-16`.
  - **Dosyalar** `README.md`, `docs/editing-contract.md` kullanım bağlantıları.
  - **Kabul kriterleri** Okuyucu, becerileri ortak etiket üzerinden kurup iki kip ile birleşik görevi seçebilir. Dosya erişimsiz seçenek ve bilinmeyen destek alanları açıkça belirtilir.
  - **Test ve doğrulama** Temiz proje bağlamında kurulum ve ilk çağrı adımlarını izleyerek doğrula. Belgelenen yolları ve sürüm iddialarını uyumluluk kaydıyla karşılaştır.

- [ ] **DD-22 — İlk kararlı sürüm adayını doğrula**
  - **Öncelik** P0.
  - **Açıklama** Kabulden geçen çekirdeğin ilk dağıtımını iki bağımsız klasör ve sohbet istemi olarak aynı Git etiketi için hazırla.
  - **İzlenebilirlik** NFR-01, NFR-03, NFR-05, NFR-07, NFR-08, NFR-09, NFR-10, NFR-11, NFR-12 · Anayasa M4, M5, M6, M7 · Mimari A4, A5, A6.
  - **Bağımlılıklar** `DD-20`, `DD-21`.
  - **Dosyalar** `README.md` sürüm durumu, `docs/compatibility.md`, sürüm kaydı ve mevcut `LICENSE` / gerekli bildirimler.
  - **Kabul kriterleri** Tek adayın iki becerisi, referansları ve sohbet istemi aynı kimliğe bağlanır. Bağımsız kabul geçer. Açık kritik hata, izinsiz varlık veya dayanaksız destek iddiası kalmaz.
  - **Test ve doğrulama** Aday içeriğini, yapıyı ve ortak bloğu karşılaştır. Destek kanıtının adayla eşleşmesini, lisans/bildirim ve kabul kayıtlarını kontrol et. Açık dağıtım dosyalarında bağımsız vaka, özel içerik veya bunları içeren ham iz bulunmadığını doğrula. Yayın işlemi ilgili aşamada yetkilendirilirse yürütülür.

## 5. MVP sonrası backlog

- [ ] **DD-23 — Etiketli çekirdeği eklenti olarak paketle**
  - **Öncelik** P2.
  - **Açıklama** Kararlı ilk sürümden sonra Codex için Agent Plugins v1, Claude Code için doğrulanmış yerel manifest yolu üzerinden aynı becerileri paketle.
  - **İzlenebilirlik** SR-02, NFR-05, NFR-10 · Anayasa M4, M5, M7 · Mimari A5.
  - **Bağımlılıklar** `DD-22`.
  - **Dosyalar** Onaylı paket köklerinde `plugin.json` ve `.claude-plugin/plugin.json`, `docs/compatibility.md` dağıtım kaydı. Codex uyumluluk manifesti yalnız ölçülmüş ihtiyaçta eklenir.
  - **Kabul kriterleri** Kararlı MVP etiketi ve iki istemcinin bağımsız kurulum kanıtı vardır. Manifestler sürüm etiketindeki aynı çekirdeği taşır. Uyarlama paketleme veya metadata kapsamındadır.
  - **Test ve doğrulama** Manifest doğrulaması ve kanal başına kurulum, çağrı, referans okuma, beklenen çıktı, güncelleme ve kaldırma kontrolü yap.

- [ ] **DD-24 — Sıfırdan Türkçe üretim kapsamını değerlendir**
  - **Öncelik** P2.
  - **Açıklama** Üretim için ayrı ürün sözleşmesini ve güvenilir brif/fakt kapsamını karara sun.
  - **İzlenebilirlik** SR-01, FR-13 · Anayasa M1, M3, M5, M7 · Mimari A3.
  - **Bağımlılıklar** `DD-22`.
  - **Dosyalar** Onaylanırsa etkilenen kapsam belgeleri ve ayrı değerlendirme kaydı.
  - **Kabul kriterleri** Bakımcı kararı, olgu ve teyit sınırı, eksik girdi davranışı ve ayrı kör değerlendirme kararı kaydedilir.
  - **Test ve doğrulama** KS-24 sözleşme kontrolü. Üretim açılırsa kabulü düzenleme vakalarından ayrı yürüt.

- [ ] **DD-25 — İsteğe bağlı yerel doğrulayıcı adayını değerlendir**
  - **Öncelik** P2.
  - **Açıklama** Tekrarlayan yüksek güvenli yazım hata sınıfında yerel doğrulayıcının beceriye katkısını ölç.
  - **İzlenebilirlik** SR-03, NFR-01 · Anayasa M4, M5, M6 · Mimari A3.
  - **Bağımlılıklar** `DD-22`.
  - **Dosyalar** Onaylanırsa araştırma ve doğrulayıcı pilot kaydı.
  - **Kabul kriterleri** Önceden tanımlı doğruluk kazancı, yanlış pozitif, Unicode davranışı, hak, bakım ve bağımlılık maliyeti karşılaştırılır.
  - **Test ve doğrulama** Aynı vakalarda doğrulayıcısız çekirdek ile isteğe bağlı doğrulayıcıyı eşleştir. Ölçülen yarar olmadan çekirdek bağımlılığı kararı verme.

- [ ] **DD-26 — Ortak doğrulayıcı için MCP ihtiyacını değerlendir**
  - **Öncelik** P2.
  - **Açıklama** Yarar sağladığı doğrulanan yerel aracın birden çok uygulamadan çağrılması için gerçek kullanıcı ihtiyacını incele.
  - **İzlenebilirlik** SR-04, SR-03 · Anayasa M4, M5, M6 · Mimari A3.
  - **Bağımlılıklar** `DD-25`.
  - **Dosyalar** Onaylanırsa mimari karar ve veri işleme sözleşmesi.
  - **Kabul kriterleri** Birden fazla istemci ihtiyacı, konum/kural/kaynak/öneri sözleşmesi ve aktarım ile bakım maliyeti belgelenir.
  - **Test ve doğrulama** Mevcut yerel aracın kullanımına karşı ihtiyaç ve maliyet incelemesi yap. Gerekçeler kabul edilirse kapsamı ayrıca planla.

- [ ] **DD-27 — Ek istemci ve metin türü desteğini değerlendir**
  - **Öncelik** P2.
  - **Açıklama** Yeni istemci veya yüzeyleri ve sosyal medya, akademik ya da gündelik metinlerde daha geniş düzenleme iddiasını ayrı kanıtla değerlendir.
  - **İzlenebilirlik** SR-05, NFR-03, FR-09 · Anayasa M1, M4, M5, M7 · Mimari A3, A5, A6.
  - **Bağımlılıklar** `DD-22`.
  - **Dosyalar** Onaylanırsa yeni uyumluluk kayıtları ve izinli tür vakaları.
  - **Kabul kriterleri** Her yüzeyin kurulum ve davranış kanıtı, her yeni türün sadakat, kör doğallık ve dokunmama ölçümü vardır.
  - **Test ve doğrulama** KS-23 benzeri yüzey testi ve bağımsız tür koşuları kullan. Ölçülen sınırlar kamuya açık destek kaydıyla eşleşir.

## Gereksinim kapsamı kontrolü

| Spesifikasyon alanı | Birincil geliştirme ve kabul görevleri |
| --- | --- |
| FR-01–FR-04 · Girdi, denetim, düzeltme ve standart kurallar | DD-01, DD-04, DD-06, DD-07, DD-10, DD-14 |
| FR-05–FR-07 · Anlatım, açık uyuşmazlık ve çeviri etkisi | DD-08, DD-09, DD-11, DD-14 |
| FR-08–FR-10 · Anlam, ses, teknik içerik ve Markdown | DD-01, DD-08, DD-09, DD-14, DD-17, DD-20 |
| FR-11–FR-13 · Birleşik akış, sohbet ve girdi sınırı | DD-10, DD-11, DD-12, DD-13, DD-14 |
| NFR-01–NFR-05 · Taşınabilir çekirdek, istemci ve ortak koruma | DD-03, DD-10, DD-11, DD-13, DD-14, DD-15, DD-16, DD-17 |
| NFR-06–NFR-09 · Kaynak, lisans, test ve katkı | DD-02, DD-03, DD-04, DD-05, DD-06–DD-09, DD-14, DD-19 |
| NFR-10–NFR-12 · Sürüm, bağımsız kabul ve ihlal süreci | DD-03, DD-18, DD-19, DD-20, DD-21, DD-22 |
| SR-01–SR-05 · MVP sonrası | DD-23–DD-27 |
