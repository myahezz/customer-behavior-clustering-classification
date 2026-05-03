# 📊 Machine Learning Project: Clustering & Classification Analysis

## 📌 Deskripsi Project

Project ini terdiri dari dua bagian utama:

1. **Clustering (Unsupervised Learning)** menggunakan K-Means
2. **Classification (Supervised Learning)** menggunakan Random Forest dan Support Vector Machine (SVM)

Tujuan utama project:

- Mengelompokkan data pelanggan berdasarkan pola transaksi
- Memprediksi kelas tertentu menggunakan model klasifikasi
- Mengevaluasi performa model secara komprehensif

---

# 📁 Dataset

## 🔹 Sumber Dataset

Dataset diperoleh dari sumber publik (misalnya Kaggle / Open Data) dengan karakteristik:

## 🔹 Ketentuan Dataset

- ✅ **Tanpa Label** (untuk clustering)
- ✅ Minimal **1000 baris**
- ✅ Memiliki fitur:
  - **Numerikal**: Nominal transaksi, saldo, usia, durasi
  - **Kategorikal**: Jenis transaksi, kanal, pekerjaan

## 🔹 Catatan

Dataset yang digunakan **bukan dataset umum seperti customer segmentation yang sering digunakan dalam latihan clustering**.

---

# 🔍 Clustering (K-Means)

## 🎯 Tujuan

Mengelompokkan pelanggan berdasarkan perilaku transaksi.

## ⚙️ Metode

- Algoritma: **K-Means Clustering**
- Evaluasi: **Silhouette Score**
- Jumlah cluster optimal: **6 cluster**

---

## 📊 Hasil Analisis Cluster

### 🔵 Cluster 0

- Nominal Transaksi: 238.48
- Saldo: 5292.81
- Usia: 43 tahun
- Dominan:
  - Debit
  - Cabang
  - Dokter

**Insight:**
Pelanggan stabil dengan transaksi sedang dan saldo tinggi, cenderung transaksi offline.

---

### 🔵 Cluster 1

- Nominal Transaksi: 255.68
- Saldo: 4883.64
- Usia: 43 tahun
- Dominan:
  - Debit
  - Online
  - Insinyur

**Insight:**
Pelanggan digital-savvy dengan preferensi transaksi online.

---

### 🔵 Cluster 2

- Nominal Transaksi: 256.39
- Saldo: 5133.80
- Usia: 45 tahun
- Dominan:
  - Debit
  - ATM
  - Dokter

**Insight:**
Pengguna aktif ATM dengan kondisi finansial stabil.

---

### 🔵 Cluster 3

- Nominal Transaksi: 286.73
- Saldo: 5029.69
- Usia: 46 tahun
- Dominan:
  - Kredit
  - Cabang
  - Pensiunan

**Insight:**
Kelompok konservatif yang lebih nyaman transaksi langsung.

---

### 🔵 Cluster 4

- Nominal Transaksi: 250.36
- Saldo: 5633.98
- Usia: 46 tahun
- Dominan:
  - Kredit
  - Online
  - Pensiunan

**Insight:**
Pensiunan modern yang sudah terbiasa digital banking.

---

### 🔵 Cluster 5

- Nominal Transaksi: 287.97
- Saldo: 4637.23
- Usia: 43 tahun
- Dominan:
  - Kredit
  - ATM
  - Pelajar

**Insight:**
Kelompok muda dengan kecenderungan konsumtif menggunakan kredit.

---

# 🤖 Classification

## 🎯 Tujuan

Memprediksi kelas target berdasarkan fitur yang tersedia.

## ⚙️ Model yang Digunakan

- 🌲 Random Forest
- 📈 Support Vector Machine (SVM)

---

# 📊 Evaluasi Model

## 🔹 Performa Model

| Metric           | Nilai  |
| ---------------- | ------ |
| Accuracy         | 1.0000 |
| F1-Score         | 1.0000 |
| Cross Validation | 1.0000 |

Model menunjukkan performa sempurna pada:

- Data training
- Data testing
- Cross-validation

---

## 🔍 Overfitting & Underfitting

| Metric   | Training | Testing |
| -------- | -------- | ------- |
| Accuracy | 1.0000   | 1.0000  |
| F1-Score | 1.0000   | 1.0000  |

📌 **Kesimpulan:**

- Tidak ada overfitting
- Tidak ada underfitting
- Model sangat stabil pada dataset

---

# ⚠️ Kelemahan Model

Walaupun hasil sempurna, ada beberapa potensi masalah:

- Dataset terlalu mudah dipisahkan
- Model kemungkinan **over-optimized**
- Belum diuji pada data real-world
- Risiko performa turun pada data baru

---

# ⚙️ Hyperparameter Tuning

## 🌲 Random Forest

- n_estimators: 50, 100, 200
- max_depth: 10, 20, None
- min_samples_split: 2, 5, 10
- Cross-validation: 10-fold

## 📈 SVM

- Kernel: linear, rbf, poly
- C: 0.01 – 100
- Gamma: scale, auto
- Cross-validation: 5-fold

---

# 💡 Rekomendasi

Untuk meningkatkan kualitas model:

- 🔁 Uji pada data baru (real-world)
- 📊 Tambahkan variasi dataset
- ⚖️ Cek imbalance data
- 📈 Lakukan data augmentation
- 🔍 Evaluasi ulang jika performa turun

---

# 🚀 Kesimpulan

- Clustering berhasil mengidentifikasi **6 segmen pelanggan**
- Model klasifikasi mencapai **akurasi sempurna (100%)**
- Namun perlu validasi lebih lanjut untuk memastikan robustness

---

# 📌 Teknologi yang Digunakan

- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib / Seaborn

---

## 👨‍💻 Author

**Wildan Septian**
GitHub: https://github.com/myahezz

---

## 📄 License

MIT License

---
