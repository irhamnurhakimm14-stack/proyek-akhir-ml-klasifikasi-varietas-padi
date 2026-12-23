# Proyek Akhir Pembelajaran Mesin — Kelompok 3 P2

## Evaluasi Algoritma Pembelajaran Mesin untuk Klasifikasi Varietas Padi Berdasarkan Karakteristik Lahan dan Data Budidaya

**Program Studi Kecerdasan Buatan — IPB University, 2026/2027**

### Anggota kelompok
| Nama | NIM |
|---|---|
| Ghafara Putri Fitrian | M0405241050 |
| Javier Adya Pratama | M0405241071 |
| Jibril Alhafidz | M0405241022 |
| Muhammad Irham | M0405241036 |
| Syalwa Syaidah | M0405241019 |

## Ringkasan
Proyek ini membandingkan **Decision Tree, K-Nearest Neighbors (KNN), dan Support Vector Machine (SVM)** untuk klasifikasi target `Variety` pada Paddy Dataset dari UCI Machine Learning Repository (ID 1186).

Dataset yang dianalisis terdiri dari 2.789 baris dan 45 kolom. Audit menemukan 451 baris duplikat persis yang dihapus, sehingga tersisa 2.338 observasi. Tidak ditemukan nilai hilang.

### Rancangan eksperimen utama
- Target: `Variety` dengan kelas `ponmani`, `delux ponni`, dan `CO_43`.
- Prediktor: 14 fitur lokasi/lahan, persemaian, dan rencana input budidaya.
- 28 fitur cuaca selama musim tanam dan 2 fitur hasil panen dikeluarkan dari eksperimen utama.
- Stratified train-test split 80:20 (1.870 data latih, 468 data uji; random_state=42).
- Fitur numerik: median imputation dan StandardScaler.
- Fitur kategorikal: most-frequent imputation dan OneHotEncoder.
- Validasi dan pemilihan hyperparameter: Stratified 5-fold CV dan GridSearchCV pada data latih.
- Metrik utama: macro-F1.

### Hasil eksperimen
| Model | CV macro-F1 awal | CV macro-F1 setelah tuning |
|---|---:|---:|
| Baseline mayoritas | 0,1846 | — |
| Decision Tree | 0,3390 | **0,3456** |
| KNN | 0,3291 | 0,3439 |
| SVM (RBF) | 0,2619 | 0,3247 |

Decision Tree terpilih berdasarkan macro-F1 cross-validation setelah tuning. Pada data uji, Decision Tree memperoleh **accuracy 0,3504** dan **macro-F1 0,3392**. Hasil ini menunjukkan kemampuan pemisahan tiga varietas masih terbatas.

### Dataset tersedia di repository
Arsip dataset sudah disertakan di **[`data/paddy_dataset.zip`](data/paddy_dataset.zip)**. Arsip tersebut berisi `paddydataset.csv` sebanyak 527.912 byte. Hash SHA-256 CSV: `72d0d8bb09d8a96eace5c929b47a996c58aea8854c2fac69bf08d6b6248fd0d3`.

Sumber resmi: [UCI Paddy Dataset (ID 1186)](https://archive.ics.uci.edu/dataset/1186/paddy+dataset). DOI: https://doi.org/10.24432/C55W3J. Dataset menggunakan lisensi CC BY 4.0; cantumkan atribusi kepada UCI saat menggunakan data.

### Catatan validitas dan data leakage
Eksperimen diagnostik dengan seluruh fitur menghasilkan macro-F1 CV Decision Tree 0,9994; skenario hanya menggunakan fitur hasil panen `Trash` menghasilkan 0,9198. Nilai tersebut **bukan hasil utama**: fitur cuaca selama musim tanam dan fitur hasil panen dapat membawa informasi yang belum tersedia pada waktu pemilihan varietas. Beberapa fitur praktik budidaya pada subset utama juga masih perlu diverifikasi waktu pencatatannya.

## Struktur repository
```text
.
├── data/
│   ├── DATASET.md
│   └── paddy_dataset.zip
├── docs/
│   └── REPRODUKSI.md
├── notebooks/
│   └── Klasifikasi_Varietas_Padi_Topik_4.ipynb
├── requirements.txt
└── README.md
```

## Menjalankan notebook
1. Clone repository ini.
2. Install dependensi:
   ```bash
   pip install -r requirements.txt
   ```
3. Dataset sudah tersedia pada `data/paddy_dataset.zip`. Buka arsip tersebut atau unggah ZIP ketika notebook meminta file di Google Colab.
4. Buka `notebooks/Klasifikasi_Varietas_Padi_Topik_4.ipynb` di Google Colab atau Jupyter dan jalankan sel secara berurutan.

Notebook Colab yang dicantumkan pada laporan:
https://colab.research.google.com/drive/1cS1kiSHaejr5fAQk4vzh_iAC69nHzo6L?usp=sharing

## Batasan
Hasil eksperimen berlaku untuk dataset dan skema validasi ini. Hasil belum dapat digunakan sebagai rekomendasi varietas pratanam tanpa verifikasi waktu ketersediaan fitur dan validasi pada wilayah serta musim berbeda.
