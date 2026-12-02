# Milestone 1, 2 & 3: EDA, Statistical Hypothesis Testing, Sampling Distribution & Confidence Interval

## Dataset Netflix Movies and TV Shows

### 1. Identitas
- **Nama:** Riviana Serly Septianty
- **NPM:** 2410010248
- **Program Studi:** Teknik Informatika
- **Universitas:** UNISKA MAB Banjarmasin
- **Mata Kuliah:** Statistika dan Probabilitas

### 2. Deskripsi Project
Project ini merupakan tugas praktikum Statistika dan Probabilitas yang menggunakan dataset Netflix Movies and TV Shows.

Project terdiri dari tiga tahap, yaitu:
1. **Milestone 1:** Exploratory Data Analysis (EDA).
2. **Milestone 2:** Statistical Hypothesis Testing.
3. **Milestone 3:** Sampling Distribution, Confidence Interval, dan Power Analysis.

Analisis dilakukan untuk memahami karakteristik konten Netflix, melakukan pengujian statistik, serta mengevaluasi estimasi dan kecukupan jumlah data yang digunakan.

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

### 6. Ringkasan Hasil Pengujian Milestone 2

| Pengujian | Hasil | Keputusan |
|---|---|---|
| Welch t-test | p-value = 3,71154e-95 | Tolak H0 |
| Chi-Square | p-value = 1,31585e-217 | Tolak H0 |

Kedua pengujian menunjukkan hasil yang signifikan secara statistik pada tingkat signifikansi 5%.

### 7. Milestone 3 – Sampling Distribution & Confidence Interval

Pada Milestone 3 dilakukan analisis lanjutan untuk memahami distribusi rata-rata sampel, membandingkan confidence interval, serta mengevaluasi kecukupan jumlah data menggunakan Power Analysis.

**A. Sampling Distribution**

Simulasi dilakukan sebanyak 1.000 kali dengan ukuran sampel 100.

- Jumlah simulasi: 1.000
- Ukuran sampel: 100
- Rata-rata sample means: 2014,21
- Standard Error: 0,8894
- Rata-rata keseluruhan dataset: 2014,18

**Kesimpulan:** Hasil simulasi menunjukkan bahwa rata-rata sampel mendekati rata-rata keseluruhan dataset.

**B. Confidence Interval: Formula dan Bootstrap**

Perhitungan confidence interval dilakukan menggunakan metode formula dan bootstrap dengan tingkat kepercayaan 95%.

| Metode | Batas Bawah | Batas Atas |
|---|---:|---:|
| Formula CI | 2013,9960 | 2014,3644 |
| Bootstrap CI | 2013,9902 | 2014,3637 |

- Rata-rata: 2014,1802
- Jumlah iterasi bootstrap: 5.000

**Kesimpulan:** Kedua metode menghasilkan interval yang hampir sama, sehingga estimasi rata-rata tahun rilis menunjukkan hasil yang konsisten.

**C. Confidence Interval Perbedaan Kelompok**

Analisis dilakukan untuk membandingkan rata-rata tahun rilis antara Movie dan TV Show menggunakan Welch Confidence Interval.

- Jumlah data Movie: 6.131
- Jumlah data TV Show: 2.676
- Rata-rata Movie: 2013,1215
- Rata-rata TV Show: 2016,6058
- Selisih rata-rata (Movie - TV Show): -3,4842
- Confidence Interval 95%: -3,8098 sampai -3,1586

**Kesimpulan:** Interval tidak mencakup angka nol, sehingga terdapat perbedaan rata-rata tahun rilis antara Movie dan TV Show. Rata-rata tahun rilis Movie lebih rendah sekitar 3,48 tahun dibandingkan TV Show.

**D. Power Analysis**

Power Analysis dilakukan untuk mengetahui apakah jumlah sampel yang tersedia sudah mencukupi untuk mendeteksi perbedaan sebesar 1 tahun.

Parameter yang digunakan:
- Minimum Detectable Effect (MDE): 1 tahun
- Alpha: 0,05
- Target Power: 80%
- Effect Size: 0,1153
- Kebutuhan sampel Movie: 1.944
- Kebutuhan sampel TV Show: 849
- Data Movie tersedia: 6.131
- Data TV Show tersedia: 2.676
- Achieved Power: 99,87%

**Kesimpulan:** Jumlah data yang tersedia telah melebihi kebutuhan sampel minimal. Achieved Power sebesar 99,87% menunjukkan bahwa target power 80% telah tercapai berdasarkan asumsi perhitungan yang digunakan.

**E. Rekomendasi dan Risk Notes**

Berdasarkan hasil analisis, rata-rata tahun rilis TV Show cenderung lebih baru dibandingkan Movie pada dataset Netflix yang digunakan. Hasil ini dapat menjadi bahan untuk memahami komposisi katalog berdasarkan jenis konten dan tahun rilis.

Beberapa hal yang perlu diperhatikan:
- Dataset hanya menggambarkan katalog Netflix yang dianalisis dan belum tentu mewakili seluruh industri film dan televisi.
- Perbedaan tahun rilis tidak dapat langsung diartikan sebagai hubungan sebab-akibat.
- Hasil analisis bergantung pada kualitas dan kelengkapan data.
- Power Analysis merupakan perkiraan berdasarkan asumsi perhitungan effect size dan pooled standard deviation.
- Signifikansi statistik tidak selalu menunjukkan dampak bisnis yang besar.

**Kesimpulan Milestone 3:** Seluruh tahapan analisis telah dilakukan, mulai dari simulasi sampling distribution, perhitungan confidence interval menggunakan formula dan bootstrap, perbandingan dua kelompok, hingga Power Analysis. Hasil menunjukkan estimasi yang konsisten dan jumlah data yang mencukupi berdasarkan target power yang ditentukan.

### 8. Tools dan Library
- Python
- Google Colab
- Pandas
- NumPy
- SciPy
- Matplotlib
- Seaborn
- Plotly
- Statsmodels

### 9. File Project
- `Milestone_1_EDA_Riviana.ipynb` – Notebook analisis EDA, pengujian hipotesis, sampling distribution, confidence interval, dan power analysis.
- `README.md` – Dokumentasi project.

### 10. Commit Milestone
- `Milestone 1: EDA dataset Netflix Movies and TV Shows`
- `Milestone 2: hypothesis testing`
- `Milestone 3: sampling distribution & CI`
