# Pratech Teknik Değerlendirme Vaka Çalışması

Bu depo, Pratech Veri Bilimi stajyer alım süreci için hazırlanan teknik değerlendirme çözümlerini içermektedir.

## 🚀 Çözülen Görevler

Değerlendirme havuzundan aşağıdaki 2 görev seçilmiş ve çözümleri `pratechcase.ipynb` dosyası içerisinde uçtan uca uygulanmıştır:

1. **Görev 3: Dinamik Fiyatlandırma (Dynamic Pricing) Motoru**
   - Belirlenen iş kurallarına ve stok/talep dinamiklerine uygun olarak kâr marjını koruyan bir fiyatlandırma algoritması yazılmıştır.
   - Hata ve sınır yönetimi (Exception Handling) uygulanmış, zararına satış engellenmiştir.

2. **Görev 7: Müşteri Kayıp Tahmini (Churn Prediction)**
   - E-ticaret senaryosuna uygun sentetik, çok değişkenli bir müşteri veri seti üretilmiştir.
   - Ham veriler üzerinden Feature Engineering (Özellik Mühendisliği) yapılarak modele yeni metrikler sağlanmıştır.
   - Sınıf dengesizliğini çözmek adına **SMOTE** algoritması kullanılarak veriler dengelenmiş ve **Random Forest** modeli ile tahminleme yapılmıştır.
   - Classification Report, Confusion Matrix (Seaborn Heatmap) görselleştirmeleri yapılmış ve yöneticiler için aksiyon önerileri sunulmuştur.

## ⚙️ Kurulum ve Çalıştırma
Projeyi yerel ortamınızda çalıştırmak için:
1. Repoyu klonlayın veya indirin.
2. `pratechcase.ipynb` dosyasını Jupyter Notebook veya VS Code üzerinden açın.
3. Gerekli kütüphaneleri kurun (`pip install imbalanced-learn scikit-learn pandas numpy matplotlib seaborn`).
4. Tüm hücreleri yukarıdan aşağıya çalıştırın. Görev 7 veri setini kendi içinde ürettiği için ek bir dosyaya ihtiyaç duymaz.
