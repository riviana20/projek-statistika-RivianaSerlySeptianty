# Milestone 1 — Praktikum Statistik Deskriptif & EDA

**Mata Kuliah:** Statistika & Probabilitas (TIF1501)  
**Program Studi:** Teknik Informatika · FTI · Uniska MAB Banjarmasin  
**Repository:** `projek-statistika-RivianaSerlySeptianty`

## Deskripsi & Sumber Dataset
- **Dataset Referensi:** *Mall Customers* (200 baris, 5 kolom: `CustomerID`, `Gender`, `Age`, `Income`, `SpendingScore`) dari repositori *Machine Learning A-Z* (sumber klasik Kaggle untuk EDA & segmentasi pelanggan).
- **Catatan Milestone 1:** Notebook ini memuat latihan lengkap *reference walkthrough* Modul 9 serta kerangka kerja EDA untuk dataset pilihan lanjutan ($\ge 500$ baris dan $\ge 5$ kolom).

## Cara Menjalankan
1. Buka file `.ipynb` menggunakan **Google Colab** atau **Jupyter Notebook**.
2. Jalankan seluruh *cell* secara berurutan dari bagian **A** hingga **H** (`Runtime` > `Run all` di Colab).
3. Pastikan pustaka `numpy`, `pandas`, `matplotlib`, `seaborn`, dan `plotly` tersedia (sudah terpasang secara *default* di Google Colab).

## Ringkasan Insight Utama
1. **Komposisi Gender:** Pelanggan didominasi perempuan (sekitar 56%) dibanding laki-laki (sekitar 44%).
2. **Distribusi Usia & Pendapatan:** Usia cenderung sedikit *right-skewed* (mean 38,9 vs median 36), sedangkan *Annual Income* relatif simetris (mean 60,6 vs median 61,5).
3. **Spending Score:** Terdistribusi cukup simetris dengan nilai tengah di sekitar 50.
4. **Korelasi Income vs Spending Score:** Korelasi linier sangat lemah ($r \approx 0,01$), namun secara visual membentuk pola kelompok/klaster yang potensial untuk segmentasi pelanggan.
5. **Kualitas Data & Korelasi Semu:** Tidak ditemukan *missing values* maupun baris duplikat pada dataset *Mall Customers*, sementara korelasi tinggi antara `CustomerID` dan `Income` merupakan artefak urutan data sehingga tidak dijadikan dasar hubungan sebab-akibat.
