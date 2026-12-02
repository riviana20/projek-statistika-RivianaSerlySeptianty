# Milestone 1 & 2: EDA dan Statistical Hypothesis Testing
## Dataset Netflix Movies and TV Shows

### 1. Identitas
- **Nama:** Riviana Serly Septianty
- **NPM:** 2410010248
- **Program Studi:** Teknik Informatika
- **Universitas:** UNISKA MAB Banjarmasin
- **Mata Kuliah:** Statistika dan Probabilitas

### 2. Deskripsi Project
Project ini merupakan tugas praktikum Statistika dan Probabilitas yang menggunakan dataset Netflix Movies and TV Shows.

Project terdiri dari dua tahap, yaitu Exploratory Data Analysis (EDA) pada Milestone 1 dan Statistical Hypothesis Testing pada Milestone 2.

Analisis dilakukan untuk memahami karakteristik konten Netflix serta melakukan pengujian statistik terhadap beberapa hipotesis berdasarkan hasil EDA.

### 3. Dataset
- **Nama Dataset:** Netflix Movies and TV Shows
- **Sumber:** Kaggle
- **Format:** CSV
- **Nama File:** `netflix_titles.csv`
- **Jumlah Data:** 8.807 baris
- **Jumlah Kolom Awal:** 12 kolom
- **Jumlah Kolom Setelah Preprocessing:** 15 kolom

Dataset berisi informasi mengenai film dan serial TV yang tersedia di Netflix, seperti judul, jenis konten, sutradara, pemain, negara produksi, tahun rilis, rating usia, durasi, dan genre.

### 4. Milestone 1 – Exploratory Data Analysis (EDA)

Analisis EDA dilakukan untuk mengetahui karakteristik dan pola yang terdapat dalam dataset Netflix.

**Tujuan Analisis:**
1. Mengetahui apakah jumlah film lebih banyak dibandingkan serial TV.
2. Mengetahui genre yang paling banyak tersedia di Netflix.
3. Mengetahui perkembangan jumlah film dan serial TV berdasarkan tahun rilis.

**Tahapan Analisis:**
- Pemeriksaan struktur dan tipe data.
- Pemeriksaan missing values dan data duplikat.
- Pembersihan data.
- Perhitungan statistik deskriptif.
- Analisis univariat dan bivariat.
- Pembuatan visualisasi data.
- Pembuatan dashboard interaktif menggunakan Plotly.

### 5. Milestone 2 – Statistical Hypothesis Testing

Pada Milestone 2 dilakukan pengujian statistik berdasarkan insight dari hasil EDA Milestone 1.

**A. Confidence Interval 95%**

Metrik yang digunakan adalah rata-rata tahun rilis konten Netflix.

- Rata-rata: 2014,18
- Standar deviasi: 8,82
- Confidence Interval 95%: 2014,00 – 2014,36

**B. Hipotesis 1 – Welch t-test**

Pertanyaan: Apakah terdapat perbedaan rata-rata tahun rilis antara Movie dan TV Show?

- H0: Tidak terdapat perbedaan rata-rata tahun rilis antara Movie dan TV Show.
- H1: Terdapat perbedaan rata-rata tahun rilis antara Movie dan TV Show.
- Tingkat signifikansi: 0,05
- Rata-rata Movie: 2013,12
- Rata-rata TV Show: 2016,61
- t-statistic: -20,9763
- p-value: 3,71154e-95
- Effect Size (Cohen's d): -0,4017

**Kesimpulan:** H0 ditolak karena p-value lebih kecil dari 0,05. Terdapat perbedaan rata-rata tahun rilis antara Movie dan TV Show.

**C. Hipotesis 2 – Chi-Square Test**

Pertanyaan: Apakah terdapat hubungan antara jenis konten dengan rating usia?

- H0: Tidak terdapat hubungan antara jenis konten dan rating usia.
- H1: Terdapat hubungan antara jenis konten dan rating usia.
- Tingkat signifikansi: 0,05
- Chi-square statistic: 1047,2213
- Degrees of freedom: 11
- p-value: 1,31585e-217
- Effect Size (Cramer's V): 0,3449

**Kesimpulan:** H0 ditolak karena p-value lebih kecil dari 0,05. Terdapat hubungan antara jenis konten dan rating usia.

### 6. Ringkasan Hasil Pengujian

| Pengujian | Hasil | Keputusan |
|---|---|---|
| Welch t-test | p-value = 3,71154e-95 | Tolak H0 |
| Chi-Square | p-value = 1,31585e-217 | Tolak H0 |

Kedua pengujian menunjukkan hasil yang signifikan secara statistik pada tingkat signifikansi 5%.

### 7. Tools dan Library
- Python
- Google Colab
- Pandas
- NumPy
- SciPy
- Matplotlib
- Seaborn
- Plotly

### 8. File Project
- `Milestone_1_EDA_Riviana.ipynb` – Notebook analisis EDA dan pengujian hipotesis.
- `README.md`
