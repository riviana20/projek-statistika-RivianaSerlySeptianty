# Modul 9 — Praktikum Statistik Deskriptif & EDA: Mall Customers

Exploratory Data Analysis (EDA) pada dataset **Mall Customers** sebagai reference walkthrough mata kuliah **Statistika & Probabilitas (TIF1501)**, Teknik Informatika, FTI, Uniska MAB Banjarmasin (Semester 5).

**Penyusun:** Riviana Serly Septianty — NPM 2410010248

---

## 📌 Deskripsi Dataset

| Item | Keterangan |
|------|------------|
| Nama | Mall Customers |
| Sumber | Kaggle (dataset klasik customer segmentation). Notebook memuat CSV dari mirror GitHub (URL ada di cell A) |
| Ukuran | 200 baris × 5 kolom |
| Missing value | 0 |
| Duplikat | 0 |

**Kolom:**

| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `CustomerID` | int | ID pelanggan (di-drop saat analisis, lihat insight) |
| `Gender` | kategorikal | Female / Male (kolom asli bernama `Genre`) |
| `Age` | numerik | Usia pelanggan |
| `Income` | numerik | Pendapatan tahunan dalam ribu dolar (kolom asli `Annual Income (k$)`) |
| `SpendingScore` | numerik | Skor belanja 1–100 (kolom asli `Spending Score (1-100)`) |

---

## 🗂️ Isi Notebook

| Bagian | Isi |
|--------|-----|
| A | Setup & load dataset |
| B | Inspeksi awal & data quality (dtypes, missing, duplikat) |
| C | Central tendency: mean, median, modus |
| D | Dispersion: range, variance, std, IQR, CV |
| E | Visualisasi univariat: histogram, boxplot, violin, countplot, deteksi outlier (IQR) |
| F | Visualisasi bivariat: scatter, correlation heatmap, pair plot, grouped boxplot |
| G | Dashboard interaktif Plotly |
| H | Insight, template Milestone 1, dan 5 pertanyaan refleksi |

---

## ▶️ Cara Menjalankan

**Opsi 1 — Google Colab (paling mudah)**
1. Buka [colab.research.google.com](https://colab.research.google.com), pilih *File → Upload notebook*.
2. Upload `Modul_9_Praktikum_EDA_Mall_Customers.ipynb`.
3. Jalankan *Runtime → Run all*. Butuh koneksi internet karena data diambil dari URL.

**Opsi 2 — Lokal**
```bash
git clone <url-repo-anda>
cd <nama-repo>
pip install numpy pandas matplotlib seaborn plotly jupyter
jupyter notebook Modul_9_Praktikum_EDA_Mall_Customers.ipynb
```

---

## 📊 Ringkasan Hasil

**Central tendency**

| Kolom | Mean | Median | Modus |
|-------|------|--------|-------|
| Age | 38.85 | 36.0 | 32 |
| Income | 60.56 | 61.5 | 54 |
| SpendingScore | 50.20 | 50.0 | 42 |

**Dispersion**

| Kolom | Std Dev | IQR | CV (%) |
|-------|---------|-----|--------|
| Age | 13.97 | 20.25 | 35.96 |
| Income | 26.26 | 36.50 | 43.37 |
| SpendingScore | 25.82 | 38.25 | 51.44 |

**Outlier (metode IQR):** Age 0, Income 2, SpendingScore 0.

---

## 💡 Insight Utama

1. **Gender:** 56% perempuan (112 orang) dan 44% laki-laki (88 orang).
2. **Usia:** sedikit right-skewed (mean 38.9 > median 36), rentang 18–70 tahun.
3. **Income vs Spending Score:** tidak ada korelasi linier (r ≈ 0.01), sehingga income saja tidak cukup untuk memprediksi perilaku belanja.
4. **Segmentasi:** scatter Income vs Spending Score memperlihatkan sekitar 5 kelompok alami, yang menjadi dasar K-Means clustering.
5. **Artifact `CustomerID`:** korelasinya dengan Income 0.978 hanya karena data terurut, bukan hubungan nyata, jadi kolom ini di-drop sebelum analisis lanjut.
6. **Perbandingan gender:** rata-rata Spending Score perempuan (51.53) sedikit lebih tinggi dari laki-laki (48.51); selisihnya kecil dan perlu diuji secara statistik di Modul 10.

---

## 🖼️ Screenshot Dashboard

> <img width="1920" height="1080" alt="dashboard" src="https://github.com/user-attachments/assets/d8e362f4-c3ff-4998-93b5-9b9d77b2d0af" />

---

## 📁 Struktur Repository

```
projek-statistika-<nama>/
├── Modul_9_Praktikum_EDA_Mall_Customers.ipynb
├── README.md
└── screenshots/
    └── dashboard.png
```

---

## 📚 Referensi

- Bruce, P. (2020). *Practical Statistics for Data Scientists*, Chapter 1.
- Tukey, J. (1977). *Exploratory Data Analysis*.
- Dokumentasi Plotly: https://plotly.com/python/
- Seaborn Gallery: https://seaborn.pydata.org/examples/
