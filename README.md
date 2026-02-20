# Uyku Verimliliği Tahmini: Regresyon Ağaçları ve Doğrusal Regresyon Analizi 💤📊

Bu proje, **Dokuz Eylül Üniversitesi İstatistik Bölümü "Yönlendirilmiş Grup Çalışması II"** dersi kapsamında hazırlanmıştır. Projede, bireylerin yaşam tarzı alışkanlıkları ve uyku evrelerinin "Uyku Verimliliği" (Sleep Efficiency) üzerindeki etkisi istatistiksel ve makine öğrenmesi modelleriyle analiz edilmiştir.

## 🎯 Projenin Amacı
Geleneksel Doğrusal Regresyon (LM) modelleri ile Ağaç Tabanlı Modellerin (RT ve PRT) performanslarını karşılaştırmak; çoklu doğrusal bağlantı (multicollinearity) ve aşırı öğrenme (overfitting) gibi veri bilimi problemlerine karşı bu modellerin nasıl tepki verdiğini ve nasıl optimize edildiklerini uygulamalı olarak göstermektir.

## 📂 Veri Seti Hakkında
Kullanılan `Sleep_Efficiency.csv` veri seti 452 gözlem ve 15 değişkenden oluşmaktadır.
* **Hedef Değişken (Target):** `Sleep efficiency` (Uyku Verimliliği - 0.50 ile 0.99 arası değerler)
* **Bağımsız Değişkenler (Features):** Yaş, Cinsiyet, Uyku Süresi, REM/Derin/Hafif Uyku Yüzdeleri, Gece Uyanma Sayısı, Kafein ve Alkol Tüketimi, Sigara Kullanımı, Egzersiz Sıklığı.

## ⚙️ Uygulanan Adımlar ve Metodoloji

### 1. Keşifçi Veri Analizi (EDA) ve Veri Ön İşleme
* Gereksiz değişkenler (`ID`, `Bedtime`, `Wakeup time`) modelden çıkarıldı.
* Eksik veriler (NaN), dağılımı bozmamak adına medyan (ortanca) değerler ile dolduruldu.
* Kategorik değişkenler (Cinsiyet, Sigara durumu) One-Hot Encoding yöntemiyle (`drop_first=True`) sayısal formata dönüştürüldü.
* Veri seti **%70 Eğitim (Train)** ve **%30 Test** olarak ikiye ayrıldı.

### 2. Doğrusal Regresyon (Linear Regression - LM)
* Uyku evrelerinin (REM + Deep + Light = %100) yarattığı **Kusursuz Çoklu Doğrusal Bağlantı (Perfect Multicollinearity)** sorunu VIF (Variance Inflation Factor) testi ile tespit edildi. Sorunu çözmek için `Light sleep percentage` değişkeni modelden çıkarıldı.
* **Geriye Doğru Eleme (Backward Elimination)** yöntemiyle anlamsız (p > 0.05) değişkenler modelden atılarak sadece istatistiksel olarak anlamlı değişkenlerden oluşan *Nihai Doğrusal Regresyon Modeli* kuruldu.

### 3. Tamamen Büyümüş Regresyon Ağacı (Regression Tree - RT)
* Hiçbir hiperparametre kısıtlaması yapılmadan kurulan ağaç, 18 kat derinliğe ve 271 yaprağa ulaşarak eğitim verisini ezberledi (Eğitim R² Skoru: 1.0). 
* Bu aşama, ağaç modellerinin **Aşırı Öğrenme (Overfitting)** tuzağına ne kadar yatkın olduğunu kanıtlamak için referans olarak kullanıldı.

### 4. Budanmış Regresyon Ağacı (Pruned Regression Tree - PRT)
* Aşırı öğrenmeyi engellemek için **Maliyet-Karmaşıklık Budaması (Cost-Complexity Pruning)** uygulandı.
* Çapraz Geçerlilik (Cross-Validation) kullanılarak test hatasını minimize eden en optimum ceza parametresi (`ccp_alpha`: 0.000231) bulundu.
* Ağaç 2 derinliğe ve 4 yaprağa düşürülerek genellenebilir, sade ve açıklanabilir bir yapıya kavuşturuldu.

## 🏆 Sonuçlar ve Model Karşılaştırması
Modeller, hiç görmedikleri %30'luk Test Verisi üzerinde test edildi ve aşağıdaki metrikler elde edildi:

| Performans Metrikleri | Doğrusal Regresyon (LM) | Tam Büyümüş Ağaç (RT) | Budanmış Ağaç (PRT) |
| :--- | :--- | :--- | :--- |
| **MSE** | 0.0037 | 0.0047 | **0.0026** |
| **RMSE** | 0.0611 | 0.0682 | **0.0513** |
| **MAE** | 0.0500 | 0.0474 | **0.0400** |
| **R² Skoru** | %81.63 | %77.11 | **%87.06** |

**💡 Temel Çıkarımlar:**
1. Aşırı öğrenen Tam Büyümüş Ağaç (RT), test verisinde en kötü performansı (R²: %77.11) göstererek ezberin işe yaramadığını kanıtlamıştır.
2. Yarışmanın kazananı en düşük hata oranları ve **%87.06** açıklayıcılık oranı ile **Budanmış Regresyon Ağacı (PRT)** olmuştur.
3. Ağacın özellik önem (Feature Importance) analizine göre, uyku verimliliğini belirleyen en kritik iki faktör: **Derin Uyku Yüzdesi** ve **Gece Uyanma Sayısı**'dır.

## 💻 Kullanılan Teknolojiler
* Python 3.x
* Pandas, NumPy (Veri manipülasyonu)
* Scikit-Learn (Makine öğrenmesi modelleri ve metrikler)
* Statsmodels (İstatistiksel analiz ve p-değerleri)
* Matplotlib, Seaborn (Veri görselleştirme ve ağaç çizimleri)
