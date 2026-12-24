# Görev 3 - Karar Mekanizması Tasarlama

## 1. Karar Aralıklarının Belirlenmesi

- **Sistem 1 (Agresif Spam Engelleme):** Daha fazla spam mesajı engellemeyi amaçlar. Bu nedenle spam eşiği daha düşük tutulur.
  - **Spam:** `%65 - %100`
  - **İnsan Kontrolü:** `%30 - %64`
  - **Normal E-posta:** `%0 - %29`

- **Sistem 2 (Normal E-postaları Koruma / Muhafazakâr):** Normal mesajların yanlışlıkla engellenmesini (False Positive) azaltmayı amaçlar. Bu nedenle spam eşiği yüksek tutulur, belirsiz alan genişletilir.
  - **Spam:** `%90 - %100`
  - **İnsan Kontrolü:** `%40 - %89`
  - **Normal E-posta:** `%0 - %39`

## 2. Karşılaştırmalı E-posta Değerlendirme Tablosu

| E-posta | Spam Skoru | Sistem 1 Kararı | Sistem 2 Kararı |
| :---: | :---: | :--- | :--- |
| **A** | %98 | Spam | Spam |
| **B** | %85 | Spam | İnsan Kontrolü |
| **C** | %67 | Spam | İnsan Kontrolü |
| **D** | %52 | İnsan Kontrolü | İnsan Kontrolü |
| **E** | %29 | Normal | Normal |
| **F** | %8 | Normal | Normal |

## 3. Tercih Edilen Sistem ve Gerekçesi
Üniversite ortamında **Sistem 2**'yi tercih ederim. 

**Nedenleri:**
1. Veri seti analizimizde (`8-9`) sistemin yanlışlıkla spam işaretlediği normal e-posta sayısı **40**'tır (%12,5). Bir üniversitede öğrencilerin sınav, ödev, staj veya idari duyuru e-postalarını kaçırması, gelen kutusunda birkaç spam mesajı görmesinden çok daha büyük bir problemdir.
2. Sistem 2'de B (%85) ve C (%67) gibi kesin olmayan ancak şüpheli e-postalar doğrudan engellenmek yerine **İnsan Kontrolü**ne yönlendirilir. Böylece hem güvenlik korunur hem de önemli normal e-postaların kaybolması önlenir.
