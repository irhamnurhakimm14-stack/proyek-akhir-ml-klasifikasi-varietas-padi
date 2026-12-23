# Reproducing the experiment

1. Clone repository ini.
2. Install dependensi:
   ```bash
   pip install -r requirements.txt
   ```
3. Gunakan dataset yang sudah tersedia di `data/paddy_dataset.zip`. Arsip berisi `paddydataset.csv`. Saat menjalankan notebook di Google Colab, unggah ZIP ini apabila notebook meminta file.
4. Buka `notebooks/Klasifikasi_Varietas_Padi_Topik_4.ipynb`.
5. Jalankan semua sel secara berurutan. Gunakan random seed 42 dan skema stratified split/CV yang didokumentasikan.
6. Jangan menyajikan skor diagnostik seluruh fitur atau fitur `Trash` sebagai hasil utama; kedua skenario itu digunakan untuk menunjukkan risiko outcome leakage.

Expected main results from the report:
- Decision Tree tuned CV macro-F1: 0.3456.
- Decision Tree test accuracy: 0.3504.
- Decision Tree test macro-F1: 0.3392.

Dataset source: UCI Machine Learning Repository, Paddy Dataset (ID 1186), DOI 10.24432/C55W3J, CC BY 4.0. Details and checksum are documented in `../data/DATASET.md`.
