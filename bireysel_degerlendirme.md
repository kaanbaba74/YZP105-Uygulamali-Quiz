# Görev 5 - Bireysel Değerlendirme

### 1. Hesaplamalar sırasında hangi sonuca ulaşmak sizi şaşırttı?
Gerçek spamların tespit edilme oranı (Recall) **%75** gibi görece iyi bir seviyede görünürken, spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığının (Precision) **%60** çıkması beni şaşırttı. Yani sistemin "spam" dediği her 10 e-postadan 4'ü aslında normal e-posta çıkıyor (40 adet False Positive).

### 2. Yapay zekânın ürettiği hangi cevabı yetersiz buldunuz?
Görev 4'te kullandığım **Prompt 1 (basit prompt)** çıktısı oldukça yetersizdi. Özellikle belirsiz (3.) e-posta için sadece "spam olabilir" demekle yetindi; alan adı (`.edu.tr`) farkını, risk oranını ve nasıl bir aksiyon alınması gerektiğini belirtmedi.

### 3. İnsan kontrolünün gerekli olduğu bir durum belirleyiniz.
Görev 4'teki 3. e-posta gibi **kurumsal bir dil kullanan ancak resmi `.edu.tr` uzantısı taşımayan şifre/hesap güncelleme e-postaları** ile Görev 3'teki **B (%85) ve C (%67)** gibi yüksek-orta skorlu ama kesin olmayan e-postalar mutlaka insan kontrolüne (BT birimi veya sistem yöneticisi onayına) düşmelidir.

### 4. Sistemi geliştirme imkânınız olsaydı ilk olarak neyi değiştirirdiniz?
İlk olarak doğrudan "Spam / Normal" şeklinde iki uçlu karar vermek yerine **Sistem 2'deki gibi üçlü karar mekanizmasını (Spam / İnsan Kontrolü / Normal)** devreye alırdım. Ayrıca `.edu.tr` gibi güvenilir alan adları için beyaz liste (whitelist) ve şüpheli dış bağlantılar için otomatik alan adı doğrulama kuralı eklerdim.
