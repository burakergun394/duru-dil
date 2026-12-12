# DuruDil — Research & Discovery sonuç raporu

12 Aralık 2026 · Önerilen başlangıç, **iki bağımsız beceri ve görev sırasında açılan Türkçe referanslar**. Bir beceri yazım ve noktalama denetler. Diğeri metni anlam ve yazar sesini koruyarak düzenler. Önce becerisiz taban çizgisine karşı etkileri ölçülür. Plugin, aynı becerileri dağıtmak için ikinci adım. Yerel deterministik doğrulayıcı, katkısı ölçülürse daha sonraki hibrit katman. [Mimari karşılaştırma](architecture-research.md) · [Ölçüm protokolü](evaluation-research.md)

## En güvenilir Türkçe dayanaklar

- **Standart yazım ve noktalama.** TDK Yazım Kılavuzu ilgili hüküm için birincil kaynak. Güncel Türkçe Sözlük madde başı ve anlam kontrolünde kullanılır. Dil Derneği alternatif bir kurumsal yazım geleneği gösterir. Çatışma varsa DuruDil’in TDK profili ve kullanıcı tercihi ayrı görünür. [TDK kılavuzu](https://yazim.tdk.gov.tr/) · [Güncel Türkçe Sözlük](https://sozluk.gov.tr/) · [Dil Derneği](https://www.dildernegi.org.tr/)
- **Gerçek kullanım.** TUD yöntem makalesi genel derlem, TS Corpus kataloğu alan alt derlemleri, ODTÜ STD konuşma, UD Turkish BOUN biçimbilim ve söz dizimi için farklı kanıtlar sağlar. TUD V3 bu oturumda erişimi reddetti. ODTÜ demosu ticari olmayan araştırma ve sözleşme şartıyla erişilebilir. Bu nedenle önerilen üründe bunlara çevrimiçi bağımlılık kurmak gerekmiyor. [Kaynak ve erişim kataloğu](source-catalog.md)
- **Teknik ve akademik anlatım.** Mozilla Türkçe yerelleştirme rehberi ve Microsoft kılavuzları ürün/arayüz dilinde, Türkçe edilgenlik ve özet çalışmaları akademik söylemde tür dayanağı sunar. Türkçe tartışmacı metin araştırması geçiş, noktalama ve `-Arak` zincirleri konusunda sınanabilir adaylar veriyor. Tek bir yapı, yazarlık veya editoryal hata kanıtı oluşturmaz. [Türkçe dil kullanımı](turkish-language-research.md) · [Örüntüler ve karşı örnekler](ai-writing-patterns.md)

## Rakiplerdeki eksikler ve DuruDil’in konumu

`blader/humanizer` kapsamlı örnekler, istisnalar ve birden çok dağıtım yolu sunuyor. İncelenen 4.0.0 becerisi doğru olduğunu düşündüğü yeni ayrıntıların eklenmesine açıkça izin veriyor. DuruDil düzenlemede kaynaktaki iddialarla sınırlı kalmalı. Türkçe rakiplerin bir bölümü modüler düzenleme sunuyor ve anlam korumasını hedefliyor. Bazıları kör model değerlendirmesi, test verisi, kaynak hakları ve başarısız deneyler yayımlıyor. GECTurk WEB de kural açıklaması sunan mevcut bir Türkçe yazım aracıdır. DuruDil’in hedefi, **kaynaklı yazım denetimi, en az müdahale, bağımsız Türkçe insan değerlendirmesi ve istemci bazında doğrulamayı** aynı sürümde göstermek. [Rakip analizi](competitor-analysis.md) · [GECTurk WEB](https://aclanthology.org/2025.coling-demos.16/)

DuruDil’in farklılaşabileceği alanlar:

- **Her bulguda gerekçe.** Zorunlu yazım kuralı, belirsiz dil bilgisi ve tercih edilen üslup farklı sonuçlar üretir. Normatif bulgu TDK sayfası ve konum taşır. Üslup önerisi tür, işlev ve istisna ile açıklanır.
- **Az müdahalenin ölçülmesi.** İyi yazılmış Türkçe ve doğal istisna vakaları da kabul setinin parçası. Kullanıcı veya kaynak metin bilinçli bir üslup seçtiyse, değişikliksiz çıktı geçerli sonuç.
- **Kaynak sadakati.** Aktör, kip, olumsuzluk, sayı, birim, kaynakça, teknik terim, Markdown yapısı ve nedensellik korunur. Cümleyi kısaltmak veya akıcı kılmak kaynakta olmayan öge ekleme izni vermez.
- **Türkçe öncelikli örnekler.** Örnekler sıfırdan yazılır ve Türkçe kanıt ile bağlanır. İngilizce örüntü aileleri yalnızca araştırma sorusu sağlar.
- **Karşılaştırılabilir sonuçlar.** Aynı görevde A/B koşuları, başarısız çalıştırmalar ve model/istemci başına sonuç görünür. [Dil araştırması](turkish-language-research.md) · [Değerlendirme](evaluation-research.md)

## Önerilen teknik mimari ve MVP

| Önerilen beceri | Sorumluluk | MVP sınırı |
| --- | --- | --- |
| `durudil-proofread` | Türkçe yazım ve noktalama. Denetim kipinde yer, düzeltme, dayanak. Açık istek varsa düzeltilmiş metin. | `da/de`, `ki`, `mı/mi/mu/mü`, birkaç açık bitişik/ayrı yazım vakası, noktalama boşluğu, uygun bağlaç ve kesme örnekleri. Bağlam belirsizse uyarı. Sözcüklerin tamamı için kapsama iddiası yok. |
| `durudil-humanize` | Var olan Türkçe metinde en küçük anlam koruyucu düzenleme. Girdi türü ve yazar sesine göre karar. | Teknik doküman, profesyonel e-posta ve blog/duyuru öncelikli. Akademik ve gündelik metinler ilk aşamada yanlış müdahaleyi ölçen kontrol türleri. Hazır metin, düzenleme ve kullanıcı isterse değişiklik açıklaması. |

İki beceri kendi içinde taşınabilir klasörler halinde tasarlanmalı. Kısa iş akışı ve her görevde gereken anlam koruma ilkeleri girişte. Yazım, tür ve örüntü belgeleri gerektiği yerde açılır. Ortak ilkeler tek kaynaktan sürümlenir. Kod bloğu, bağlantı, terim listesi ve kullanıcı metni ayrı muamele görür. İlk sürüm için betiksiz/bağımlılıksız taban yaklaşım ölçülür. Sıfırdan metin yazma, AI yazarlık tespiti, büyük ölçekli sözlük aynası ve uzak MCP bu MVP’nin kapsamı dışında kalır. [Mimari, aşamalar ve alternatifler](architecture-research.md)

**Plugin stratejisi.** Önce GitHub’daki sürümlü beceri klasörleri, manuel kurulum ve Skills CLI. En az iki istemcide keşif, açık çağrı, eksik referans davranışı ve doğru çıktı biçimi görüldüğünde aynı çekirdekten Agent Plugins v1.0.0 paketlemesi değerlendirilsin. Claude Code için gerekiyorsa native manifest uyarlaması. Gemini CLI için önce becerinin çalışması, kullanıcı ihtiyacıyla uzantı. Yerel yazım doğrulayıcısını ayrı bir hipotez olarak kıyasla. Ortak doğrulayıcıyı başka araçların da çağırması gerektiğinde MCP anlam kazanır. [Agent Plugins belirtimi](https://agent-plugins.org/specification) · [İstemci uyumluluğu](https://agent-plugins.org/compatible-clients) · [Mimari araştırma](architecture-research.md)

## Açık sorular

1. İş e-postası, yazılım dokümanı ve akademik metinde hangi Türkçe örüntüler, tür ve konu sabitlendiğinde iki bağımsız editör tarafından gereksiz bulunuyor?
2. İngilizceden çevrilmiş Türkçe ile doğrudan Türkçe LLM üretimini hangi belirtiler aynı biçimde etkiliyor? Hangileri kaynak dil veya metin türüyle açıklanıyor?
3. Yüksek güvenli yazım kuralları için yerel doğrulayıcı becerinin yanlış pozitif oranını yeterince azaltıyor mu? GECTurk taksonomisi gerçek kullanıcı hatasına karşı ne kadar kapsayıcı?
4. Kısa ve uzun girdilerde hangi referanslar gerçekten yükleniyor? Düşük maliyetli yolda kalite ne kadar değişiyor?
5. Profesyonel ve gündelik Türkçede ses koruması, editörler arasında hangi tanımla daha tutarlı puanlanıyor?
6. TDK kılavuzu terimlerinde ve sözlükte hangi kullanıcı ihtiyaçları için canlı erişim gerekiyor? O durumda resmi kullanım koşulları ve kararlı erişim yolu doğrulanabilir mi?
7. Türkçe kılavuz örnekleri, model çıktıları ve izinli gerçek belgeler için açık dağıtım kapsamı ne olmalı? [Katalog](source-catalog.md) · [Kör değerlendirme tasarımı](evaluation-research.md)

## Riskler ve kısıtlar

| Risk | Araştırma sonucu ve ilerleme ölçütü |
| --- | --- |
| Anlam kayması | Akıcılık puanı yüksekken aktör, belirsizlik veya neden değişebilir. Kaynak olguları önceden işaretle, kritik hata için ayrı kabul koşulu kullan. |
| Yanlış norm koyma | Akademik edilgen, doğal devrik cümle ve gerekli listeler türün parçası olabilir. TDK hükmü, dil bilgisi, üslup ve hipotez ayrı kanıt düzeyinde. |
| Tespit skoru peşinde düzenleme | Türkçe tespit sonuçları görev, eşik ve sağlayıcıya duyarlı. Başarı ölçütü, Türkçe insan hakemin metni ve kaynağı karşılaştırması. |
| İçerik hakları | Açık okuyabilme, kaynak kodu veya veri setini dağıtma izniyle eşdeğer değil. GECTurk kök lisansı, TUD güncel veri koşulları ve TDK toplu yeniden kullanım izni doğrulanmadı. |
| İstemci, dosya ve model farkı | Standart söz dizimi taşınabilirliği destekler. Tetiklenme, referans okuma, terminal ve dosya erişimi farklılaşabilir. Kurulum ve kalite ayrı doğrulanır. |
| Veri güveni ve özel içerik | Kalibrasyon için izinli metin kullan, kullanıcı belgesini bir dış servise göndermeyi yerel beceriden ayrı seçenek olarak ele al. Gömülü talimat, düzenlenecek metin olarak işlenir. |
| Araştırma sınırları | Rakip model deneyleri veya gerçek istemci kurulumları tekrarlanmadı. Derlemden yeni konkordans çıkarılmadı. Bu çalışma kural adaylarını ve deney planını gerekçelendiriyor. |

## Sonraki geliştirme aşaması

Önce özgün Türkçe vaka gruplarını, her kuralın kendi geçerli karşı örneğini ve izin kayıtlarını hazırlayıp iki kısa beceri taslağını bu vakalar üzerinde ayrı ayrı ölç. Aynı kullanıcı talebiyle becerisiz ve becerili tabanı çalıştır. Teknik ve profesyonel metinlere ek olarak akademik/gündelik dokunmama kontrollerini dahil et. Kritik olgu hataları çözülüp bağımsız kör karşılaştırma görüldüğünde paketleme kararını al. Bu rapordaki vaka sayıları, eşikler ve beceri adları sonraki aşama için öneri. [Değerlendirme araştırması](evaluation-research.md) · [Mimari araştırması](architecture-research.md)

## Araştırma belgeleri

- [Kaynak kataloğu](source-catalog.md)
- [Rakip analizi](competitor-analysis.md)
- [Türkçe dil araştırması](turkish-language-research.md)
- [Türkçeye özgü yapay anlatım örüntüleri](ai-writing-patterns.md)
- [Teknik mimari](architecture-research.md)
- [Test ve değerlendirme](evaluation-research.md)
