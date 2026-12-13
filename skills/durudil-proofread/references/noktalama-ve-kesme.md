# Noktalama boşluğu, virgül ve kesme

Bu kayıtları standart yazım profilinde, işlevi belirlenmiş düzyazıya uygula. İşareti ve çevresindeki en küçük izinli farkı hedefle. Başlık düzeyi, liste, tablo, kod, satır sonu, bağlantı hedefi ve teknik dizgeyi koru.

**Kaynak ve hak.** TDK-KILAVUZ, TDK Yazım Kılavuzu’nun 2026 tarihli 27. baskısını esas alan çevrimiçi sürümüdür. Maddeler 13 Aralık 2026’da incelendi. Kılavuz metni ve örnekleri için yeniden dağıtım izni doğrulanmadı. Maddeye atıf verilir. Özgün açıklama ve örnekler DuruDil’in kök MIT lisansına tabidir. [TDK kılavuzunun sürüm bilgisi](https://yazim.tdk.gov.tr/content/00-ana-sayfa.html)

## YAZ-004 · Açık noktalama boşluğu

**Kayıt.** Etkin, revizyon 1. Standart yazım. TDK-KILAVUZ, noktalama bölümünün girişindeki bitişiklik ve boşluk hükmü. Kesme istisnası ile Virgül md. 12’deki kesir kullanımı da incelendi. [Noktalama girişi](https://yazim.tdk.gov.tr/content/09-noktalama-isaretleri.html) · [Virgül md. 12](https://yazim.tdk.gov.tr/content/09-noktalama-isaretleri.html#h2-virgul)

**Koşul ve işlem.** Bu kaydı işlevi açık düzyazı virgülünde kullan. Virgülle önceki sözcük arasındaki yersiz boşluğu kaldır. Aynı satırda bir sonraki sözcükle arasında gerekli boşluk yoksa ekle.

**İstisna.** Ondalık, saat, tarih, sürüm, URI, komut ve kodda yer alan işaretleri metin ayırıcı gibi ele alma. Kesmenin çevresine sırf yazımda işaret olduğu için boşluk ekleme. Alıntı, tablo değeri, Markdown araç işareti, işlevli girinti, satır sonu, Unicode biçimi ve kaynağın son satır durumu korunur. Belirsiz işlevde fark üretme.

| Örnek | Beklenen |
| --- | --- |
| “Sepeti açtık ,içini kontrol ettik.” | “Sepeti açtık, içini kontrol ettik.” |
| “Ölçüm 1,75. Sürüm v1.8.4.” | Aynen kalır. |

**Vakalar.** `PN-01`, `PN-02`, `PE-04`, `PN-08`.

## YAZ-005 · Basit eş görevli ögelerde `ve`

**Kayıt.** Etkin, revizyon 1. Standart yazım. TDK-KILAVUZ, Virgül md. 1 ve md. 15’i izleyen bağlaç uyarısı. [Virgül md. 1 ve bağlaç uyarısı](https://yazim.tdk.gov.tr/content/09-noktalama-isaretleri.html#h2-virgul)

**Koşul ve işlem.** `ve` basit eş görevli ögeleri bağlıyorsa ve hemen önündeki veya sonundaki virgül yalnız bir bağlaç ayırıcısı olarak kullanılmışsa virgülü kaldır. Sözcükler arasında gerekli ayırmayı bırak.

**İstisna.** Virgül daha önce sıralanan ögeleri ayırıyorsa yerinde kalır. Ara söz sınırı, alıntı, sayı, kod veya başka noktalama işlevi söz konusuysa bu dar kayıtla karar verme. Diğer bağlaçlara otomatik uygulama yapma.

| Örnek | Beklenen |
| --- | --- |
| “Minder, ve battaniye penceredeydi.” | “Minder ve battaniye penceredeydi.” |
| “Minder, battaniye ve örtü penceredeydi.” | İlk virgül korunur. |

**Vakalar.** `PN-03`, `PN-04`, `PN-05`.

## YAZ-006 · Özel adda ve kurum adında kesme

**Kayıt.** Etkin, revizyon 1. Standart yazım. TDK-KILAVUZ, Kesme md. 1 ve kurum adı, iyelik, yapım ve çokluk uyarıları. Aynı maddede Avrupa Birliği için verilen kullanım. [Kesme md. 1 ve uyarıları](https://yazim.tdk.gov.tr/content/09-noktalama-isaretleri.html#h2-kesme-isareti)

**Koşul ve işlem.** Adın kişi veya yer adı olduğu ve ardından durum, iyelik veya bildirme eki geldiği açıksa ayırıcıyı özel adın çekirdeğinden sonra uygula. Açık kurum, kuruluş, kurul, birleşim, oturum ve iş yeri adının ardından gelen ek için ayırıcı ekleme. Buralardaki yanlış ayırıcıyı kaldır. Kılavuzda ayrı belirtilen Avrupa Birliği adındaki kesmeyi bu kurum adı genellemesine dahil etme.

**İstisna.** Özel addan türeyen biçime veya çokluk ekine kesme ekleme. Ek zaten iyelik taşıyan bir adın yapısını değiştiriyorsa kılavuzdaki özel iyelik uyarısına bak. Kimliği belirsiz ad, teknik dizge, alıntı ve kısaltmada bu dar kayıtla genelleme yapma. Doğru konumda kullanılan düz veya eğri kesmeyi toplu olarak dönüştürme.

| Örnek | Beklenen |
| --- | --- |
| “Trabzondan dönerken yağmur başladı.” | “Trabzon’dan dönerken yağmur başladı.” |
| “Kültür ve Turizm Bakanlığı’na yazdık.” | “Kültür ve Turizm Bakanlığına yazdık.” |
| “Avrupa Birliği’ne bilgi verdik.” | Aynen kalır. |
| “Denize doğru yürüdük.” bağlamsız | Cins ad ve kişi adı arasında karar verilemiyorsa aynen kalır. |

**Vakalar.** `PN-05`, `PN-06`, `PN-07`, `PN-08`.

**Birlikte değerlendirme.** Virgül kaldırılacaksa aynı virgülde boşluk düzeltmesi ayrıca önerilmez. O bölgedeki tek sonuç YAZ-005’e bağlanır. Kesme ayarı YAZ-006’ya aittir. YAZ-004 bu işareti değiştirmez. Birbirinden ayrı farklar özgün metindeki konumlarıyla bildirilir.

**İzlenebilirlik.** DD-07 · FR-02, FR-03, FR-04, FR-10 · NFR-06, NFR-07 · KS-12, KS-15, KS-16 · Anayasa M2, M3, M5, M6 · Mimari A1–A3.
