# DuruDil mimarisi

Bu belge, DuruDil’in ilk sürümü için seçilen mimariyi ve sonraki genişleme koşullarını kaydeder. Ürün hedefleri README’de, değişiklik ve yayın kuralları proje anayasasında yer alır. Araştırma raporları tasarımın gerekçesini, bu belge uygulanacak kararı gösterir. [README](../README.md) · [Proje anayasası](../CONSTITUTION.md) · [Araştırma özeti](../research/research-summary.md)

## 1. Bileşenler ve sorumlulukları

| Bileşen | Sorumluluk | Çıktı ve sınır |
| --- | --- | --- |
| `durudil-proofread` | Türkçe yazım ve noktalama. İlk kural kümesi `da/de`, `ki`, `mı/mi/mu/mü` ile kapsamı açık virgül, boşluk ve kesme işareti vakalarını içerir. Bitişik ve ayrı yazım örnekleri ilgili madde veya tekil sözlük kaydı doğrulandıkça eklenir. | Denetimde özgün parça veya konum, öneri ve TDK dayanağı. Açık düzeltme talebinde düzeltilmiş metin. Birden çok geçerli okuma varsa kesin düzeltme uygulanmaz. |
| `durudil-humanize` | Var olan Türkçe metinde işlevsiz tekrar, geçiş ve akış sorunlarına bağlama göre müdahale eder. Tür, okur, kullanıcı talebi ve yazar örneği kararı yönlendirir. | Varsayılan çıktı düzenlenmiş metindir. Düzenleme gerekmiyorsa metin aynen döner. Açıklamalar kullanıcı istediğinde eklenir. Kaynak iddiaları, yazarın değerlendirmesi, hitabı ve vurgu korunur. |
| Sohbet istemi | Beceri veya dosya erişimi olmayan sohbetler için tek dosyadan kopyalanabilir kullanım. Kullanıcı yazım denetimi veya anlatım düzenlemesini seçer. | Ortak koruma ilkelerini ve doğrudan isteme sığan doğrulanmış bir kural alt kümesini içerir. Beceriyle aynı kapsamı karşıladığı varsayılmaz. Ayrı test edilir ve kapsamı belirtilir. |

İki bağımsız giriş noktası, “yalnızca yazımı düzelt” isteğinin görev sınırını belirgin kılar ve yazım ile anlatım sonuçlarının ayrı değerlendirilmesini sağlar. Tek dosyalık iki kip, sohbet isteminde kurulum kolaylığı sağlar. Kullanıcı iki görevi de isterse önce anlatım düzenlenir, sonra yazım denetlenir ve sonuç özgün girdiyle karşılaştırılır. Bu sıra birleşik bir test vakası olarak ölçülür. Üçüncü bir yönlendirici beceri gerekmez. [Mimari alternatifler](../research/architecture-research.md) · [Rakip davranışları](../research/competitor-analysis.md)

## 2. Beceri dosyaları ve referanslar

Her beceri kendi klasöründen kurulabilir. YAML ön bilgisi standart `name` ve `description` alanlarını içerir. Dizin adı `name` ile eşleşir. `SKILL.md` içinde görevin sınırı, ne zaman tetikleneceği, beklenen çıktı, korunacak öğeler, belirsizlikte davranış ve hangi referansın ne zaman açılacağı yer alır. İstemciye özel model, araç, alt ajan ve yürütme ayarları taşınabilir çekirdeğe girmez. [Agent Skills belirtimi](https://agentskills.io/specification)

Keşif sırasında kısa açıklama, çağrıldığında ana talimat, işlem sırasında yalnız gereken beceri referansı yüklenir. Ekler, noktalama, akıcılık ve metin türü referansları birer kural ailesi olarak tutulur. Referanslar becerinin kendi klasöründe, doğrudan ve göreli yollarla erişilebilir olmalıdır. Standart yazım bulgusu, paket içindeki doğrulanmış kural açıklamasına dayanır ve ilgili TDK bağlantısını taşır. Bu bağlantının işlem sırasında açılması gerekmez. Gerekli yerel referans yoksa veya okunamıyorsa ajan o kurala ilişkin kesin hüküm vermez. Bu durum eksik referans senaryosuyla test edilir. [Agent Skills belirtimi](https://agentskills.io/specification) · [Referans okuma maliyetine ilişkin rakip kaydı](https://github.com/durmazoguzhan/turkish-humanify/issues/12)

Kuralın asıl metni, ilgili becerinin referansındadır. Kayıt, sabit kural kimliği, dayanak türü, kesin kaynak bağlantısı veya editoryal gerekçe, uygulanma koşulu, istisna, özgün olumlu örnek ve karşı örnek içerir. Derlem gözlemi ve henüz sınanmamış hipotezler araştırma düzeyinde tutulur. Ortak düzenleme sözleşmesinin vazgeçilmez koruma bölümü iki giriş dosyasına ve sohbet istemine aynı metinle alınır. Sürüm doğrulaması bu bölümün eşleşmesini denetler. Bu yöntem ilk aşamada paket üreticisine ihtiyaç duymadan bağımsız kuruluma izin verir. [Türkçe dil araştırması](../research/turkish-language-research.md) · [Örüntü ve karşı örnekler](../research/ai-writing-patterns.md)

## 3. MVP kapsamı

- Girdi, kullanıcı tarafından sağlanan kısa veya orta uzunlukta Türkçe düz metin ya da Markdown’dır. Teknik doküman, profesyonel e-posta ve blog veya duyuru birincil kullanım türleridir. Akademik ve gündelik metinler ilk kabul setinde doğal kullanımın korunmasını sınar.
- İddialar, aktör, koşul, olumsuzluk, kip, zaman ilişkisi ve belirsizlik korunur. Kod, komut, bağlantı hedefi, alıntı, sayı, birim ve teknik kimlikler düzenleme sırasında korunacak alanlardır. Aynı parça birden çok yerde geçiyorsa bulgu bölüm ve özgün parça ile belirtilir. Dosyaya yazmak yerine öneri veya revize metin döndürülür.
- Beceri çekirdeği Markdown tabanlıdır. DuruDil’e ait API anahtarı, zorunlu betik, canlı sözlük, model servisi veya ayrı ağ çağrısı gerektirmez. Kullanıcının seçtiği istemci, model çalıştırma ve veri işleme koşullarını belirler.
- Sıfırdan metin üretme, yapay zekâ yazarlığı tespiti, toplu dosya düzenleme, otomatik dosya yazımı, tam sözlük ve dil bilgisi motoru, eklenti paketleri ve MCP ilk sürüm kapsamının dışındadır. Tekrarlayan bir yazım hatası sınıfında ölçülebilir doğruluk artışı sağlarsa yerel doğrulayıcı değerlendirilebilir. Aynı doğrulayıcıya farklı uygulamalardan erişmek için kanıtlanmış ihtiyaç varsa MCP gündeme alınır. [Mimari araştırması](../research/architecture-research.md) · [Değerlendirme araştırması](../research/evaluation-research.md)

## 4. Hedef depo yapısı

Bu ağaç ilk sürümün hedef yerleşimini gösterir. Ürün kapsamı ve geliştirme sırası, eşlik eden planlama belgelerinde kayıtlıdır. [Ürün spesifikasyonu](specification.md) · [Uygulama planı](implementation-plan.md) · [Görevler](tasks.md)

```text
duru-dil/
├── README.md
├── CONSTITUTION.md
├── LICENSE
├── research/
├── docs/
│   ├── architecture.md
│   ├── editing-contract.md
│   ├── sources.md
│   └── compatibility.md
├── skills/
│   ├── durudil-proofread/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── ekler-ve-baglaclar.md
│   │       └── noktalama-ve-kesme.md
│   └── durudil-humanize/
│       ├── SKILL.md
│       └── references/
│           ├── akicilik.md
│           └── metin-turleri.md
├── prompts/
│   └── durudil.md
└── evals/
    ├── cases/
    └── rubric.md
```

`docs/sources.md` kaynak ve hak kaydı, `docs/compatibility.md` istemci ve sürüm bazında doğrulama kaydı, `evals/` değerlendirme vakaları ile ölçüm sözleşmesi için ayrılır. Açık geliştirme ve regresyon vakaları depoda tutulabilir. Bağımsız kabul girdileri ve hakem cevap anahtarları, o değerlendirme tamamlanana kadar geliştiricinin eriştiği vaka kümesine veya herkese açık depoya konmaz.

## 5. Uyumluluk ve dağıtım

| Yüzey | İlk hedef | İlerleyen dağıtım |
| --- | --- | --- |
| Codex CLI | Bağımsız beceriyle açık çağrı, keşif ve gerekli referansın okunması. | Agent Plugins v1 biçimi. Eski Codex manifesti yalnız hedef sürümde ölçülmüş ihtiyaç varsa. [Codex becerileri](https://learn.chatgpt.com/docs/build-skills) · [OpenAI paketleme](https://developers.openai.com/plugins/build/plugins) |
| Claude Code | Bağımsız beceriyle aynı kontroller. | Gerektiğinde Claude Code’un belgelenen yerel manifesti. Yerel sonuçlar Claude web veya Cowork’a genellenmez. [Claude Code becerileri](https://code.claude.com/docs/en/skills) · [Manifest](https://code.claude.com/docs/en/plugins/manifest-reference) |
| Gemini CLI, Copilot CLI ve Cursor | Ek istemci adayları. Her ürün ve yüzeyde açık çağrı, keşif ve referans okuma ayrı doğrulanır. | Destek doğrulanırsa taşınabilir paket. Uyarlama gerektiğinde paketleme ve metadata değişebilir, dil kuralları aynı kalır. [Gemini CLI](https://geminicli.com/docs/cli/skills/) · [Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) · [Cursor beceri desteği](https://prod.cursor.com/changelog/2-4) · [Agent Plugins uyumluluğu](https://agent-plugins.org/compatible-clients) |

İlk dağıtım bir Git sürüm etiketinden bağımsız beceri klasörleri ve sohbet istemidir. Eklenti aşamasına geçiş için en az iki hedef istemcide kurulum, açık çağrı, ilgili referansı okuma ve beklenen çıktı kanıtlanmalıdır. Eklenti kanalları aynı etiketli beceri içeriğini taşır. Her yeni kanal kurulum, güncelleme, kaldırma ve davranış açısından ayrı doğrulanır. Özgün DuruDil içeriğinin MIT lisans metni deponun kökünde yer alır. Üçüncü taraf içerik kendi koşullarına tabidir. [Agent Plugins belirtimi](https://agent-plugins.org/specification) · [MIT lisansı](../LICENSE) · [Kaynak ve hak kataloğu](../research/source-catalog.md)

## 6. Değerlendirme ve geliştirme sırası

1. **Sözleşme ve vakalar.** İlk kural kümesini, çıktı kiplerini, koruma ölçütlerini ve kaynakları sabitle. Her etkin kural için doğru, hatalı ve yakın karşı örnek hazırla. Kaynak, yazar, şablon ve türevleri aynı veri bölmesinde tut.
2. **Betiksiz pilot.** Bağımsız becerileri ve sohbet yolunu geliştirme vakalarıyla değerlendir. Bir istemcide başlayarak tetiklenme, gereksiz müdahale, referans erişimi ve birleşik görevi ölç. Araştırmadaki 48 geliştirme ve 120 bağımsız vaka planlama sayılarıdır. Sayılar ve ölçütler, bağımsız set açılmadan önce pilot verisiyle kesinleştirilir.
3. **Bağımsız kabul.** Aynı model, istemci, girdi ve kullanıcı talebiyle becerisiz koşulu açıkça çağrılan beceriyle karşılaştır. Otomatik keşif, sohbet istemi ve başarısız çalıştırmaların sonuçlarını ayrı tut. En az iki bağımsız Türkçe editör eşleştirilmiş çıktıları kör değerlendirir. Teknik vakalarda ilgili alanı bilen bir hakem görev alır. Bir model birden fazla istemcide kontrol edilemezse sonuç model ve istemci çiftine bağlanır. [Agent Skills değerlendirme rehberi](https://agentskills.io/skill-creation/evaluating-skills) · [Araştırma protokolü](../research/evaluation-research.md)
4. **Yayın ve sonraki paketleme.** Yayın adayı üzerinde doğrulanmış her kritik anlam veya teknik koruma hatası, hatanın hangi sette bulunduğuna bakılmaksızın yayını durdurur. Yazım için pilot başlangıç hedefleri en az %95 kesinlik ve %80 duyarlılık, temiz metinde gerekçesiz müdahale için en fazla %5’tir. Anlatımda sadakat geçtikten sonra kör karşılaştırmada becerili galibiyetler becerisiz galibiyetleri aşmalıdır. Paydalar, kapsam ve belirsizlik aralıkları raporlanır. Bu eşikler pilotta sınanır. Raporlanan destek, doğrulanmış istemci ve kural kapsamıyla sınırlı tutulur. [Proje anayasası](../CONSTITUTION.md) · [Kabul koşullarının dayanağı](../research/evaluation-research.md)
