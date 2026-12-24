# Görev 2 - Yapay Zekânın Hatalarını Bulma

**Kullanılan Veri Seti Aralığı:** `8-9`

### 1. İfade: "Toplam e-posta sayısının tamamı doğru sınıflandırılmıştır."
- **Değerlendirme:** **Yanlış**
- **Neden ve Veri Seti Doğrulaması:** Sistemde hem kaçırılan spamlar (FN) hem de yanlışlıkla spam olarak işaretlenen normal e-postalar (FP) vardır. 400 e-postanın yalnızca `60 (TP) + 280 (TN) = 340` tanesi doğru sınıflandırılmıştır. `20 (FN) + 40 (FP) = 60` e-posta hatalı sınıflandırılmıştır.
- **Doğruluk Oranı (Accuracy):** $\frac{340}{400} = 0,85$ (%85).
- **Düzeltilmiş İfade:** Toplam 400 e-postanın 340'ı (%85) doğru, 60'ı (%15) hatalı sınıflandırılmıştır.

### 2. İfade: "Gerçek spamların tespit edilme olasılığı ile spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı her zaman aynıdır."
- **Değerlendirme:** **Yanlış**
- **Neden ve Veri Seti Doğrulaması:** İlk ifade *Recall (Duyarlılık)*, ikinci ifade *Precision (Kesinlik)* ölçütüdür ve paydaları farklıdır.
  - Tespit edilme olasılığı (Recall): $\frac{60}{80} = \%75$
  - İşaretlenenin gerçekten spam olma olasılığı (Precision): $\frac{60}{100} = \%60$
- **Düzeltilmiş İfade:** Bu iki olasılık farklı kavramları ölçer (Recall ve Precision) ve genellikle birbirine eşit değildir. Yalnızca FN ile FP sayıları birbirine eşit olduğunda aynı sonucu verirler.

### 3. İfade: "Bir model %95 güven skoru veriyorsa yanlış karar verme ihtimali bulunmaz."
- **Değerlendirme:** **Yanlış**
- **Neden:** Güven skoru bir kesinlik değil, olasılıksal bir tahmindir. %95 güven skoru, teorik olarak benzer durumlarda yaklaşık %5 oranında hata yapılabileceğini (kalibre edilmiş bir modelde) gösterir.
- **Düzeltilmiş İfade:** Bir modelin %95 güven skoru vermesi yüksek bir olasılık tahminini ifade eder ancak yanlış karar verme ihtimalini sıfırlamaz.

### 4. İfade: "Normal bir e-postanın yanlışlıkla spam klasörüne gönderilmesi önemsizdir."
- **Değerlendirme:** **Yanlış**
- **Neden ve Veri Seti Doğrulaması:** Bir üniversite ortamında normal bir e-postanın (örneğin sınav tarihi, burs onayı, resmi duyuru) spam klasörüne düşmesi ciddi mağduriyetlere yol açar. Veri setimizde **40 adet normal e-posta** (%12,5) yanlışlıkla spam olarak işaretlenmiştir.
- **Düzeltilmiş İfade:** Normal e-postaların yanlışlıkla spam olarak işaretlenmesi (False Positive), kullanıcıların kritik mesajları kaçırmasına neden olabileceği için oldukça önemlidir.

### 5. İfade: "Yapay zekâ sistemlerinde insan kontrolüne ihtiyaç yoktur."
- **Değerlendirme:** **Yanlış**
- **Neden:** Yapay zekâ sistemleri belirsiz, bağlama dayalı veya yeni tip e-postalarda hata yapabilir. Veri setimizde 60 hatalı karar (%15) olması bunun kanıtıdır.
- **Düzeltilmiş İfade:** Özellikle yüksek riskli veya belirsiz (orta seviye güven skoruna sahip) kararlarda yapay zekâ sistemleri insan kontrolü (Human-in-the-Loop) ile desteklenmelidir.
