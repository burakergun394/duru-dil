# DuruDil istemci uyumluluk kaydı

İlk hedefler Codex CLI ve Claude Code’dur. Aşağıdaki satırlar kurulum ve davranış kanıtı için boş kayıtlardır. Windows üzerindeki Codex CLI pilotu DD-15 ve DD-17’ye, Claude Code kontrolü DD-16’ya bağlıdır. [Mimari §5](architecture.md#5-uyumluluk-ve-dağıtım) · [Uygulama planı §6](implementation-plan.md#6-platformlar-ve-dağıtım) · [Görevler](tasks.md)

Her doğrulamada tarih, işletim sistemi, istemci sürümü, model ve sağlayıcı, beceri etiketi veya denenen depo revizyonu, kurulum kapsamı, vaka kimliği, beklenen ve gözlenen sonuç ile kanıt konumunu kaydet. İki becerinin sonuçlarını ilgili vaka ve beceri adıyla belirt. İstemci/işletim sistemi/model birleşimi değiştiğinde ayrı kayıt kullan. Kanıt bağlantısı paylaşılabilir çıktı ya da toplu sonuca gitmelidir.

## Codex CLI

İlk pilot ortamı Windows. İstemci sürümü, model, depo revizyonu, kurulum kapsamı ve tarih koşuda doldurulur.

| Kontrol | Durum | Kanıt |
| --- | --- | --- |
| İki bağımsız beceriyi kurma ve her birini açıkça çağırabilme | Doğrulanmadı | — |
| İki beceriyi uygun görevde otomatik keşfetme | Doğrulanmadı | — |
| Yanlış görevde tetiklenmeme | Doğrulanmadı | — |
| Gerekli yerel referansı okuma ve eksik referansta kapsamı bildirme | Doğrulanmadı | — |
| İstenen kipte çıktı ve koruma koşullarını sağlama | Doğrulanmadı | — |

## Claude Code

İkinci hedef istemci. İşletim sistemi, istemci sürümü, model, depo revizyonu, kurulum kapsamı ve tarih koşuda doldurulur.

| Kontrol | Durum | Kanıt |
| --- | --- | --- |
| İki bağımsız beceriyi kurma ve her birini açıkça çağırabilme | Doğrulanmadı | — |
| İki beceriyi uygun görevde otomatik keşfetme | Doğrulanmadı | — |
| Yanlış görevde tetiklenmeme | Doğrulanmadı | — |
| Gerekli yerel referansı okuma ve eksik referansta kapsamı bildirme | Doğrulanmadı | — |
| İstenen kipte çıktı ve koruma koşullarını sağlama | Doğrulanmadı | — |

İstemci desteği, koşuda gözlenen işletim sistemi, istemci ve model sürümü, kural kapsamı ve davranış için kaydedilir. Açık çağrı ve otomatik keşif kanıtları ayrı raporlanır. [Spesifikasyon §2.2](specification.md#22-fonksiyonel-olmayan-gereksinimler)
