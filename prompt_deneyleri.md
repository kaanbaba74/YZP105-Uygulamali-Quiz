# Görev 4 - Prompt Deneyi

## 1. Kurgusal E-posta Örnekleri

1. **E-posta 1 (Açıkça Spam):**
   > *Konu:* ACİL!! 50.000 TL Nakit Ödül Kazandınız!  
   > *İçerik:* Tebrikler! Üniversitemizin şanslı öğrencisi seçildiniz. Hemen aşağıdaki linke tıklayın ve kart bilgilerinizi girerek ödülünüzü alın. 2 saat içinde onaylamazsanız hakkınız iptal olur: `http://bedava-odul-tikla.xyz`

2. **E-posta 2 (Normal):**
   > *Konu:* YZP105 Haftalık Ders Notları  
   > *İçerik:* Merhaba arkadaşlar, bu haftanın olasılık ve karar analizi sunum dosyasını Google Classroom'a yükledim. Perşembe günkü uygulamalı ders için incelemenizi rica ederim. İyi çalışmalar, Öğr. Gör. Esin Oruç.

3. **E-posta 3 (Belirsiz / Şüpheli):**
   > *Konu:* Öğrenci Portalı Şifre Güncelleme Hatırlatması  
   > *İçerik:* Sayın Öğrencimiz, sistem güvenliği kapsamında e-posta ve portal şifrelerinizin bu hafta sonuna kadar yenilenmesi gerekmektedir. İşleminizi `portal-destek-bilgi.net/guncelle` adresinden veya Öğrenci İşleri birimine başvurarak yapabilirsiniz.

---

## 2. Kullanılan Promptlar

- **Prompt 1 (Basit Prompt):**
  > "Bu e-postaların spam olup olmadığını söyle."

- **Prompt 2 (Geliştirilmiş Prompt):**
  > "Bir üniversite e-posta güvenlik uzmanı gibi davran. Aşağıdaki e-postaları analiz et ve her biri için şu yapıyı kullan: 1) Karar (Spam / Normal / Şüpheli), 2) %0-100 arası spam risk skoru, 3) Kararın kısa gerekçesi (gönderici, link yapısı, aciliyet dili ve kurumsal güvenilirlik açısından)."

---

## 3. Karşılaştırmalı Sonuç Tablosu (Prompt 1 vs. Prompt 2)

| E-posta | Prompt 1 (Basit) Çıktısı | Prompt 2 (Geliştirilmiş) Çıktısı |
| :--- | :--- | :--- |
| **1 (Açık Spam)** | "1. e-posta spamdir. Ödül vaadi ve şüpheli link var." | "**Karar:** Spam \| **Risk Skoru:** %98 \| **Gerekçe:** Gerçekçi olmayan para ödülü, aciliyet baskısı ('2 saat'), kart bilgisi talebi ve resmi olmayan `.xyz` uzantılı link." |
| **2 (Normal)** | "2. e-posta normal bir ders e-postasıdır." | "**Karar:** Normal \| **Risk Skoru:** %5 \| **Gerekçe:** Ders kodu (YZP105), öğretim elemanı adı ve resmi platform (Google Classroom) kullanımı tutarlı; tehlikeli link veya bilgi talebi yok." |
| **3 (Belirsiz)** | "3. e-posta spam olabilir, linke dikkat edilmeli." | "**Karar:** Şüpheli (İnsan Kontrolü) \| **Risk Skoru:** %68 \| **Gerekçe:** Kurumsal bir dil kullanılmış ancak verilen `portal-destek-bilgi.net` alan adı üniversitenin resmi `.edu.tr` uzantısına sahip değil. Oltalama (phishing) ihtimali var." |

### Hatalı, Tutarsız veya Yetersiz Değerlendirmeler
- **Prompt 1'de:** Sayısal bir risk skoru verilmemiştir ve karar gerekçeleri yüzeyseldir. Özellikle 3. e-postada "spam olabilir" gibi belirsiz bir ifade kullanılmış, hangi teknik ipuçlarına bakılacağı açıklanmamıştır.
- **Prompt 2'de:** Alan adı (`.edu.tr` eksikliği) yakalanarak daha tutarlı bir analiz yapılmıştır; ancak belirsiz e-posta için kullanıcıya veya sistem yöneticisine tam olarak **ne yapılması gerektiği** (karantina, BT doğrulaması vb.) adım adım belirtilmemiştir.

---

## 4. Üçüncü Prompt ve Belirsiz E-posta Üzerinde Tekrar Deneme

- **Prompt 3 (Belirsiz E-posta Odaklı İyileştirilmiş Prompt):**
  > "Bu e-postayı bir üniversite siber güvenlik analisti olarak incele. İçerikte resmi kurum taklidi (phishing) belirtilerini ara. Özellikle alan adı (.edu.tr kontrolü), yönlendirme amacı ve sosyal mühendislik unsurlarını kontrol et. Sonucu şu başlıklarla ver: Karar (Kesin Spam / Kesin Normal / İnsan Kontrolü Gerekli), Risk Skoru (%), Tespit Edilen Riskler ve Önerilen Aksiyon."

- **E-posta 3 Üzerindeki Çıktı:**
  - **Karar:** İnsan Kontrolü Gerekli
  - **Risk Skoru:** %75
  - **Tespit Edilen Riskler:**
    1. Üniversitenin resmi `.edu.tr` alan adı yerine üçüncü taraf `.net` uzantılı (`portal-destek-bilgi.net`) bir adres kullanılmış.
    2. Şifre yenileme gibi hassas bir işlem için dış bağlantıya yönlendirme yapılmış.
    3. "Öğrenci İşleri birimine başvurabilirsiniz" ifadesi mesaja güvenilirlik kazandırmak için kullanılmış olabilir.
  - **Önerilen Aksiyon:** E-posta doğrudan kullanıcıya iletilmemeli ve silinmemelidir. BT/Bilgi İşlem biriminin onayına (karantina klasörüne) gönderilmeli, gerçekliği doğrulandıktan sonra karar verilmelidir.
