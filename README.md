# Yapay Zekâ ile İş Arama: Claude'u Kişisel İş Bulma Asistanı Olarak Nasıl Kullandım?

2025'te Elektrik-Elektronik Mühendisliği'nden mezun olduktan sonra İstanbul'da ilk mühendislik işimi ararken **Claude**'u (Anthropic) iş arama asistanım olarak kullandım. Bu depo, sürecin nasıl işlediğini, hangi işleri yapay zekâya devrettiğimi ve hangi kararları kendim verdiğimi anlatıyor.

> *English summary:* How I used Claude as a personal job-search assistant as a new EE graduate: a live application tracker, company and contact research, cover letters and follow-up messages, interview preparation documents, an ATS-friendly CV and turning my projects into GitHub repositories.

## Kısaca rakamlar (Temmuz – Aralık 2026)

| | |
|---|---|
| Takip edilen firma / pozisyon | **67** |
| Kaydedilen adım (başvuru, mail, arama, cevap) | **195** |
| Kaydedilen iletişim kişisi (İK, yönetici, kurucu) | **31** |
| Mülakat / telefon görüşmesi | **6+** |
| Somut teklif | **1** (süreç devam ediyor) |

## İş akışı

```mermaid
flowchart LR
    A[İlan bulunur<br/>Kariyer.net, LinkedIn, İBB, İŞKUR] --> B[Claude ile değerlendirme<br/>uygun mu, engel var mı?]
    B -->|uygun| C[Ön yazı + mail<br/>+ LinkedIn notu]
    B -->|uygun değil| X[Geç / not al]
    C --> D[İK / yönetici / kurucu<br/>bulunur, mesaj atılır]
    D --> E[İş Paneli'ne kaydedilir]
    E --> F{Cevap?}
    F -->|yok| G[Takip tarihi gelince<br/>kısa hatırlatma]
    F -->|mülakat| H[Mülakat hazırlık dokümanı]
    F -->|olumsuz| I[Teşekkür mesajı,<br/>kapı açık bırakılır]
    G --> F
```

## Claude'a neler yaptırdım?

### 1. Canlı iş takip paneli
Claude'a, her başvurunun firma, pozisyon, aşama (hazır, başvuru, takip, mülakat, teklif, olumsuz), sonraki adım, notlar, iletişim kişileri ve zaman çizelgesiyle tutulduğu interaktif bir **İş Paneli** oluşturttum. Her yeni gelişmeyi sohbette söylüyorum ("gönderdim", "aradılar", "kapat"), Claude paneli kendisi güncelliyor. Hangi firmaya ne zaman ne yazdığımı, kimin ne cevap verdiğini, kime ne zaman tekrar yazmam gerektiğini tek ekranda görüyorum.

Panelde ilanlar dışında KPSS, ALES, askerlik planı ve yüksek lisans seçenekleri için ayrı kartlar da var.

### 2. İlan değerlendirme
İlanı kopyalayıp yapıştırıyorum. Claude uyan yanları ve engelleri (askerlik, ehliyet, deneyim, konum gibi) ayırıp başvurmaya değip değmediğini söylüyor. Gereksiz başvurularla vakit kaybetmiyorum, zorunlu şartı karşılamadığım ilanlarda da bunu ön yazıda dürüstçe belirtiyorum.

### 3. Ön yazı, mail ve mesajlar
- Firmaya özel ön yazılar ve başvuru mailleri
- LinkedIn bağlantı notları (200 karakter sınırına göre) ve InMail'ler
- WhatsApp takip mesajları, teşekkür ve kapanış mesajları

Kurallarımı bir kez söyledim, Claude her metinde uyguluyor: kısa ve Türkçe yaz, "Sayın Yetkili" ile başla, abartma, stajlarımı kendi anlattığım gibi yaz, İngilizceme "iyi seviyede" de.

### 4. Kime yazmalıyım?
Firmanın LinkedIn çalışan listesinin ekran görüntüsünü atıyorum, Claude kime yazmanın mantıklı olduğunu söylüyor (İK mı, birim yöneticisi mi, kurucu mu). Küçük firmalarda kurucuya yazmak birkaç kez dakikalar içinde cevap getirdi.

### 5. Mülakat hazırlığı
Teknik mülakatlar için firma ve konu bazlı hazırlık dokümanları: periyodik kontrol mevzuatı (İş Ekipmanları Yönetmeliği, TS EN ISO/IEC 17020), topraklama ve pano kontrolleri, UPS tipleri ve güç elektroniği, olası sorular ve cevap taslakları.

### 6. ATS uyumlu CV
İK'ların kullandığı yapay zekâ / ATS taramalarında okunabilen, tek sütunlu, ikon ve tablo içermeyen bir CV hazırlattım. Metin çıkarma testiyle okunabilirliğini kontrol ettirdim.

### 7. Projeleri görünür kılmak
- STM32 tabanlı yangın algılama ve alarm sistemini kart üzerinde test edip GitHub'a yükledim: [stm32-yangin-alarm](https://github.com/kaankrmz0/stm32-yangin-alarm)
- Bitirme projemi (2.4 GHz çip anten tasarımı) sunum ve posterden yola çıkarak bir GitHub deposuna dönüştürdüm: [cip-anten-tasarimi](https://github.com/kaankrmz0/cip-anten-tasarimi)

### 8. Kamu ve kariyer planlaması
KPSS merkezi atama tercihlerinde nitelik kodlarını (ör. 4611, askerlik/ehliyet şartları) birlikte kontrol ettik. Askerlik, yüksek lisans ve EKİPNET eğitimi gibi kararlarda artı ve eksileri karşılaştırdık.

## Neden işe yaradı?

- **Hız:** İlanı görmekle başvuruyu göndermek arasındaki süre dakikalara indi.
- **Düzen:** 60'tan fazla firmayı akılda tutmak imkânsız, panel olmadan takipler kaçıyordu.
- **Tutarlılık:** Her firmaya aynı doğru bilgiyi, aynı dürüstlükte yazıyorum.
- **Cesaret:** Kuruculara, genel müdürlere yazmak ilk başta zor geliyordu. Hazır, kısa ve saygılı bir taslak olunca daha kolay oldu.

## Kararları ben veriyorum

Claude taslak hazırlıyor, öneri sunuyor ve takip ediyor. Hangi ilana başvuracağıma, mesajın son halinin ne olacağına ve neyi göndereceğime ben karar veriyorum. Beğenmediğim metinleri düzelttiriyorum, kendi cümlelerimle değiştiriyorum. Yapay zekâ yardımıyla yazdığım kod kısımlarını da mülakatlarda açıkça söylüyorum.

## Depodaki dosyalar

```
├── README.md
├── ornekler/
│   ├── ornek-komutlar.md        Claude'a verdiğim komutlardan örnekler
│   ├── on-yazi-sablonu.md       Anonimleştirilmiş ön yazı örneği
│   └── takip-mesajlari.md       Takip, teşekkür ve LinkedIn mesajı örnekleri
└── gorseller/                   İş Paneli ve sohbet ekran görüntüleri
```

> Gizlilik: Örneklerdeki firma ve kişi isimleri, iletişim bilgileri kaldırılmıştır.

---
**Kaan Kırmızı** – Elektrik-Elektronik Mühendisi
