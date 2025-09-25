# Car-Ship-Plane-Classifier
Deep learning project with CNN for multiclass image classification (Airplane, Car, Ship) — Akbank Deep Learning Bootcamp.

**Projenin amacı:** Uçak, araba ve gemi görüntülerini sınıflandırmak için CNN tabanlı bir derin öğrenme modeli geliştirmek. Model, veri çoğaltma (augmentation), hiperparametre denemeleri ve Grad-CAM görselleştirmeleri ile desteklenmiştir.  
Bu proje, **Akbank Derin Öğrenme Bootcamp** kapsamında hazırlanmıştır.  

---

## 📂 Veri Kümesi
- **Kaynak:** Kaggle – Multiclass Image Dataset (Airplane, Car, Ship)  
- **Sınıflar:** Airplane, Car, Ship  
- **Bölünme:** Train / Validation / Test  
- **Veri Çoğaltma (Data Augmentation):**  
  - Rotation  
  - Shift  
  - Zoom  
  - Horizontal flip  

---

## 🧠 Model Mimarisi
- CNN tabanlı model:  
  - Conv2D + BatchNormalization + MaxPooling blokları  
  - Flatten + Dense (256) + Dropout  
  - Çıkış katmanı: Dense(num_classes, softmax)  
- **Optimizer:** Adam (lr=0.001)  
- **Loss Function:** Categorical Crossentropy  
- **Callbacks:** EarlyStopping, ModelCheckpoint, ReduceLROnPlateau  
- **Değerlendirme Araçları:** Accuracy & Loss grafikleri, Confusion Matrix, Classification Report, Grad-CAM  

---

## 📊 Sonuçlar

### Classification Report (Test Set)
| Class     | Precision | Recall | F1-score | Support |
|-----------|-----------|--------|----------|---------|
| Airplane  | 0.66      | 0.63   | 0.65     | 189     |
| Car       | 1.00      | 0.11   | 0.20     | 193     |
| Ship      | 0.52      | 0.98   | 0.68     | 200     |

**Overall Accuracy:** %58  

**Macro Avg:** Precision = 0.73, Recall = 0.58, F1-score = 0.51  
**Weighted Avg:** Precision = 0.72, Recall = 0.58, F1-score = 0.51


- **Test Accuracy:** %63  
- **En iyi performans:** Ship sınıfı (recall=0.94, f1=0.77)  
- **Zayıf performans:** Car sınıfı (recall=0.18, f1=0.30)  

### Confusion Matrix  
Notebook içinde görselleştirilmiştir.  

### Grad-CAM  
Örnek görsellerde modelin hangi bölgelerden etkilendiği görselleştirilmiştir.  

---

## ⚙️ Hiperparametre Denemeleri
Denemeler sırasında farklı optimizer, learning rate ve batch size kombinasyonları test edilmiştir.  
En iyi doğruluk:  
- **Optimizer:** Adam  
- **Learning Rate:** 0.001  
- **Batch Size:** 32  
- **Validation Accuracy:** %57.0

Notebook içinde sonuç tablosu ve bar chart görselleştirmesi bulunmaktadır.  

---

## 🔗 Kaggle Notebook
👉 (https://www.kaggle.com/code/gokaygul/notebook-for-akbank) 

---

## 📁 Dosya Yapısı
airplane-car-ship-classifier/
│-- code/
│ └── airplane_car_ship_classifier.ipynb
│-- README.md

---

## 🚀 Gelecek Çalışmalar
- Transfer Learning (VGG16, ResNet, EfficientNet)  
- Daha gelişmiş hiperparametre optimizasyonu (Keras Tuner / Bayesian Optimization)  
- TensorBoard veya Weights & Biases ile model izleme  
- Veri setini büyüterek sınıf dengesini iyileştirme  
