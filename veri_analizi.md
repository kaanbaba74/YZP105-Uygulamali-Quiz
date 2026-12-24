# Görev 1 - Veri Analizi ve Olasılık

**Kullanılan Veri Seti Aralığı:** `8-9`

## 1. Verilen Değerler
- **Toplam e-posta:** 400
- **Gerçek spam e-posta:** 80
- **Sistem tarafından spam olarak işaretlenen:** 100
- **Tespit edilemeyen gerçek spam (FN):** 20

## 2. Temel Sayıların Hesaplanması
- **Doğru tespit edilen spam (TP - True Positive):**  
  `Gerçek spam - Tespit edilemeyen gerçek spam = 80 - 20 = 60`
- **Yanlışlıkla spam olarak işaretlenen normal e-posta (FP - False Positive):**  
  `Spam olarak işaretlenen - Doğru tespit edilen spam = 100 - 60 = 40`
- **Gerçekte normal olan toplam e-posta:**  
  `Toplam e-posta - Gerçek spam = 400 - 80 = 320`
- **Doğru sınıflandırılan normal e-posta (TN - True Negative):**  
  `Gerçekte normal olan toplam - Yanlışlıkla spam işaretlenen = 320 - 40 = 280`

## 3. Dört Sınıflandırma Sonucu Tablosu

| Gerçek Durum \ Sistem Tahmini | Spam Olarak İşaretlendi | Normal Olarak İşaretlendi | Toplam |
| :--- | :---: | :---: | :---: |
| **Gerçekten Spam** | 60 (TP - Doğru Tespit) | 20 (FN - Kaçırılan Spam) | 80 |
| **Gerçekten Normal** | 40 (FP - Yanlış Alarm) | 280 (TN - Doğru Normal) | 320 |
| **Toplam** | 100 | 300 | **400** |

## 4. Olasılık Hesaplamaları

### a) Bir e-postanın gerçekten spam olma olasılığı
$$P(\text{Spam}) = \frac{\text{Gerçek Spam}}{\text{Toplam E-posta}} = \frac{80}{400} = 0,20 \quad (\%20)$$

### b) Gerçek bir spam e-postanın sistem tarafından tespit edilme olasılığı (Duyarlılık / Recall)
$$P(\text{Tespit} \mid \text{Spam}) = \frac{\text{TP}}{\text{Gerçek Spam}} = \frac{60}{80} = 0,75 \quad (\%75)$$

### c) Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı (Kesinlik / Precision)
$$P(\text{Spam} \mid \text{İşaretlenen}) = \frac{\text{TP}}{\text{Spam Olarak İşaretlenen}} = \frac{60}{100} = 0,60 \quad (\%60)$$

### d) Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı (False Positive Rate)
$$P(\text{İşaretlenen} \mid \text{Normal}) = \frac{\text{FP}}{\text{Toplam Normal}} = \frac{40}{320} = 0,125 \quad (\%12,5)$$
