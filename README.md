[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/assyifanfj/klasifikasi-breast-cancer-negoro-angin/blob/main/negoro_angin.ipynb)

# Perbandingan Algoritma Supervised Learning dalam Klasifikasi Diagnosis Kanker Payudara Menggunakan Dataset Breast Cancer Wisconsin

**Mata Kuliah:** Fundamen Sains Data  
**Universitas Islam Indonesia**  
**Kelompok:** Negoro Angin

## Anggota Kelompok dan Pembagian Tugas

| No | Nama | NIM | Model | Tanggung Jawab |
|----|------|-----|-------|----------------|
| 1 | Assyifa Nur Fauziyah Jaelani (**Ketua**) | 25523200 | Decision Tree | Ketua kelompok, identitas kelompok, rumusan masalah, README, GitHub |
| 2 | Ahmad Azzuri Pakalessy | 25523120 | Logistic Regression | Dataset, data understanding, dan preprocessing |
| 3 | Aufaa Luthfia Surya | 25523197 | Random Forest | Evaluasi model, tabel perbandingan, dan analisis hasil |
| 4 | Umami Rosana Mukhson | 25523199 | Naive Bayes | Exploratory Data Analysis (EDA) dan visualisasi |

## Deskripsi Proyek

Proyek ini membangun dan membandingkan empat algoritma klasifikasi supervised learning untuk memprediksi diagnosis tumor payudara (jinak atau ganas) berdasarkan karakteristik inti sel. Alur kerja mencakup pemahaman data, preprocessing, EDA, pemodelan, evaluasi, dan analisis hasil, lalu menentukan algoritma dengan performa terbaik.

## Dataset

| Komponen | Keterangan |
|----------|------------|
| Nama dataset | Breast Cancer Wisconsin (Diagnostic) Data Set |
| Sumber | [Kaggle - uciml/breast-cancer-wisconsin-data](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data) |
| Jumlah baris | 569 |
| Jumlah fitur | 30 fitur numerik (10 karakteristik sel x 3 ukuran: mean, standard error, worst) |
| Kolom yang tidak dipakai | `id` (identitas) dan `Unnamed: 32` (kolom kosong) |
| Target | `diagnosis` |
| Kelas target | **B** (Benign / jinak) = 357 data, **M** (Malignant / ganas) = 212 data |

## Algoritma yang Digunakan

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Naive Bayes

## Alur Pengerjaan

1. Identitas kelompok, dataset, dan rumusan masalah
2. Data understanding dan preprocessing (missing value, duplikat, encoding target, scaling, split data)
3. Exploratory Data Analysis (EDA)
4. Pemodelan dan alasan pemilihan algoritma
5. Evaluasi model (accuracy, precision, recall, F1-score) pada data uji
6. Analisis hasil dan kesimpulan

Pembagian data: 80% data latih dan 20% data uji dengan `stratify` dan `random_state = 25523200` (NIM ketua). Kelas positif adalah ganas (M = 1).

## Struktur Repository
```
.
├── dataset/
│   └── data.csv
├── README.md
└── negoro_angin.ipynb
```

## Hasil Evaluasi

Seluruh metrik dihitung pada data uji (114 sampel) dengan kelas positif ganas (M = 1).

| Model | Accuracy | Precision | Recall | F1-score |
|-------|----------|-----------|--------|----------|
| Logistic Regression | 0.9649 | 0.9524 | 0.9524 | 0.9524 |
| Decision Tree | 0.9123 | 0.9000 | 0.8571 | 0.8780 |
| Random Forest | 0.9211 | 0.8837 | 0.9048 | 0.8941 |
| Naive Bayes | 0.9386 | 0.9730 | 0.8571 | 0.9114 |

**Model terbaik:** Logistic Regression.

## Cara Menjalankan

1. Buka notebook `negoro_angin.ipynb` di Google Colab (tombol "Open In Colab" di atas).
2. Dataset dibaca langsung dari repository ini (`dataset/data.csv`) lewat URL GitHub, jadi tidak perlu mengunggah file manual. Pastikan Colab terhubung ke internet.
3. Jalankan seluruh sel dari atas ke bawah (**Runtime > Run all**).

## Teknologi

Python, Google Colab, pandas, NumPy, matplotlib, seaborn, scikit-learn.
