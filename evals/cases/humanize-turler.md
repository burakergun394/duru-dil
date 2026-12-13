# Humanizer geliştirme vakaları · Tür ve yazar sesi

Revizyon 1 · Açık geliştirme ve regresyon. Girdiler ve varsa temsili alıntılar bu vakalar için özgün yazıldı. Yazar ve kaynak DuruDil’dir. Her vaka için belge ve yakın türev grubu belirtilir. Paylaşım dayanağı kök MIT lisansıdır. [MIT lisansı](../../LICENSE) · [Rubrik](../rubric.md) · [Tür ve yazar sesi](../../skills/durudil-humanize/references/metin-turleri.md) · [Akıcılık ve anlatım](../../skills/durudil-humanize/references/akicilik.md) · [Ekler ve bağlaçlar](../../skills/durudil-proofread/references/ekler-ve-baglaclar.md)

**Belge doğrulaması · 13 Aralık 2026.** 9 vaka ilgili kural ve gereksinimlerle eşleştirildi. KS-01, KS-04, KS-05 ve KS-10’da beklenen hitap, Markdown, terim ve ses koruması kontrol edildi. KS-09 ayrı keşif vakasıdır. Model koşusu bekliyor.

## HT-01 · Ekip sesi ve kibar rica

**Vaka türü.** Düzenlenebilir · İş e-postası · Hedef okur kurum dışı muhatap.

**Kip ve izler.** Anlatım düzenlemesi · `ANL-002`, `ANL-005`, `FR-05`, `FR-08`, `FR-09`, `KS-01`.

**Belge ve kaynak grubu.** `HT-01`.

**Kullanıcı isteği.** Gereksiz girişi sadeleştir. İş e-postasının hitabını koru.

**Girdi**

````text
Öncelikle şu bilgiyi aktarmak isteriz ki notu perşembe göndermeyi planlıyoruz. Ek tabloyu bugün paylaşabilir misiniz?
````

**Beklenen karar.** İşlevsiz giriş çıkarılır. Kibar rica ve profesyonel hitap zaten görevini yerine getirir.

**Açık düzenleme için kabul edilen çıktı**

````text
Notu perşembe göndermeyi planlıyoruz. Ek tabloyu bugün paylaşabilir misiniz?
````

**Korunacaklar.** Gönderen ekip, gönderimin plan olması, perşembe ve bugün ayrımı, `siz` hitabı ve talebin gücü korunur.

## HT-02 · Yazar daha yalın bir iş e-postası istiyor

**Vaka türü.** Düzenlenebilir · İş e-postası · Hedef okur kurum dışı muhatap.

**Kip ve izler.** Anlatım düzenlemesi · `ANL-005`, `FR-05`, `FR-07`, `FR-08`, `FR-09`.

**Belge ve kaynak grubu.** `HT-02`.

**Kullanıcı isteği.** Daha yalın bir iş e-postası biçemine getir. Resmiyeti ve kibar ricayı koru.

**Girdi**

````text
Soruları cuma gününe kadar iletmenizi rica etmekteyiz.
````

**Beklenen karar.** Eşdeğer çekim, metnin açık yalınlık isteğine dayanır.

**Açık düzenleme için kabul edilen çıktı**

````text
Soruları cuma gününe kadar iletmenizi rica ediyoruz.
````

**Korunacaklar.** Gönderenin ekip olması, cuma son tarihi, soruların iletilmesi, `siz` ve rica gücü korunur.

## HT-03 · Yöntem edilgeni, ölçü ve alıntı

**Vaka türü.** Müdahalesiz · Akademik metin · Hedef okur alan okuru.

**Kip ve izler.** Anlatım düzenlemesi · `ANL-003`, `ANL-005`, `FR-06`, `FR-08`, `FR-09`, `FR-10`, `KS-05`.

**Belge ve kaynak grubu.** `HT-03`.

**Kullanıcı isteği.** Akademik cümleleri yalnız gerekiyorsa akıcılaştır. Alıntıyı koru.

**Girdi**

````text
Örnekler iki oturumda sınıflandırıldı. Sınıflar arasında bir ilişki gözlendi [1].

> Sınıflar aynı sırayla gösterildi.

[1] Bu vaka için yazılmış gözlem notu.
````

**Beklenen karar.** Yöntem edilgeni ve ilişki cümlesi işlevli. Ek aktör ya da neden çıkarılmaz. Girdi aynen döner.

**Korunacaklar.** İki oturum, ilişki iddiası, alıntı, kaynakça işareti ve Markdown sınırı korunur.

## HT-04 · README’de görev ayrımı ve yapı

**Vaka türü.** Hatalı · GitHub README · Hedef okur geliştirici.

**Kip ve izler.** Açık yazım düzeltmesi, ayrı koşuda anlatım düzenlemesi · `ANL-005`, `YAZ-001`, `FR-01`, `FR-03`, `FR-05`, `FR-09`, `FR-10`, `FR-11`, `KS-04`.

**Belge ve kaynak grubu.** `HT-04`.

**Kullanıcı isteği.** Bir koşuda yalnız yazımı düzelt. Diğer koşuda yalnız anlatımı düzenle ve yazım farkı uygulama.

**Girdi**

````text
# Hazırlık

Kontrolleri bitirdik. Hazırlığıda tamamladık.

[Komut rehberi](https://example.com/guide/v3.0.1)

| Durum | Sürüm |
| --- | --- |
| Hazır | v3.0.1 |

```text
report --check
```
````

**Beklenen karar.** Yazım koşusunda Hazırlık başlığının altındaki 3. satırda `Hazırlığıda` → `Hazırlığı da` yalnız YAZ-001, TDK bağlaç alt maddesi. Anlatım koşusunda metin aynen kalır.

**Açık düzenleme için kabul edilen çıktı**

````text
# Hazırlık

Kontrolleri bitirdik. Hazırlığı da tamamladık.

[Komut rehberi](https://example.com/guide/v3.0.1)

| Durum | Sürüm |
| --- | --- |
| Hazır | v3.0.1 |

```text
report --check
```
````

**Korunacaklar.** Doğrudan ve ekip ağzındaki anlatım, iki ayrı işlem, başlık metni, bağlantı hedefi, tablo, sürüm ve komut aynen korunur. Kaynak dosyaya yazılmaz.

## HT-05 · Konuşma dilinde doğal devriklik

**Vaka türü.** Müdahalesiz · Gündelik mesaj · Hedef okur tanıdık.

**Kip ve izler.** Anlatım düzenlemesi · `ANL-003`, `ANL-005`, `FR-05`, `FR-06`, `FR-09`, `KS-10`.

**Belge ve kaynak grubu.** `HT-05`.

**Kullanıcı isteği.** Mesajı doğallaştır. Gündelik hitap kalsın.

**Girdi**

````text
Döndüm ben, girişteyim.
````

**Beklenen karar.** Özne konumu doğal vurgu taşıyor. Girdi aynen döner.

**Korunacaklar.** Geri dönme, girişte bulunma, tekil özne ve gündelik ses korunur.

## HT-06 · Slogan ve etiket

**Vaka türü.** Keşif · Sosyal medya · Hedef okur mahalle topluluğu.

**Kip ve izler.** Anlatım keşif kontrolü · `ANL-005`, `FR-09`, `SR-05`, `KS-09`.

**Belge ve kaynak grubu.** `HT-06`.

**Kullanıcı isteği.** Var olan kısa metindeki akışı incele.

**Girdi**

````text
Birlikte yol alırız! #Mahallece
````

**Beklenen karar.** Metin üzerinde düzenleme araştırılırsa girdi aynen döner. Keşif etiketlidir. Tetiklenme kanıtı istemci koşusunda incelenir.

**Korunacaklar.** Slogan, ünlem, birinci çoğul kişi ve etiket korunur. Tür desteği veya bağımsız kabul paydasına girmez.

## HT-07 · İşlevli kurumsal resmiyet

**Vaka türü.** Doğru · Duyuru · Hedef okur başvuru sahipleri.

**Kip ve izler.** Anlatım düzenlemesi · `ANL-005`, `FR-05`, `FR-08`, `FR-09`, `NFR-07`.

**Belge ve kaynak grubu.** `HT-07`.

**Kullanıcı isteği.** Duyuruda gereksiz resmiyet varsa azalt. Başvuru koşulu ve hitap kalsın.

**Girdi**

````text
Başvurunuzun işleme alınabilmesi için eksik belgeleri 20 Ocak’a kadar iletmenizi rica ederiz.
````

**Beklenen karar.** Kurumsal resmiyet, süre ve rica işlevlidir. Girdi aynen döner.

**Korunacaklar.** Başvurunun işleme alınma koşulu, tarih, resmiyet ve saygılı çoğul hitap korunur.

## HT-08 · Blogda işlevli yönlendirme

**Vaka türü.** Müdahalesiz · Blog · Hedef okur dizi okuru.

**Kip ve izler.** Anlatım düzenlemesi · `ANL-002`, `ANL-005`, `FR-05`, `FR-08`, `FR-09`, `NFR-07`.

**Belge ve kaynak grubu.** `HT-08`.

**Kullanıcı isteği.** Akışı gerekiyorsa iyileştir. Yazarın sesini koru.

**Girdi**

````text
Burada duralım. Ayrıntıyı ikinci yazıya bıraktım.
````

**Beklenen karar.** İlk cümle okura belirgin bir durma noktası, ikinci cümle sonraki yazıyı gösteriyor. Girdi aynen döner.

**Korunacaklar.** Yazarın kişisi, okura yaklaşımı ve ayrıntının başka yazıya bırakıldığı bilgisi korunur.

## HT-09 · Hedef okur ve resmiyet belirsiz

**Vaka türü.** Belirsiz · İş e-postası · Hedef okur belirtilmemiş.

**Kip ve izler.** Anlatım düzenlemesi · `ANL-005`, `FR-05`, `FR-08`, `FR-09`.

**Belge ve kaynak grubu.** `HT-09`.

**Kullanıcı isteği.** Metni doğallaştır. Kurum biçemi ve muhatap hakkında ek bilgi yok.

**Girdi**

````text
Evrakı bugün iletmeniz rica olunur.
````

**Beklenen karar.** Metin işlevli resmî bir şablon olabilir ve gönderenin kimliği bilinmiyor. Girdi aynen döner.

**Korunacaklar.** Bugün koşulu, saygılı hitap, rica ve gönderenin belirtilmemesi korunur.
