# Reproducing the experiment

1. Use Python and install the packages in `requirements.txt`.
2. Obtain the Paddy Dataset from the official UCI page listed in `../data/DATASET.md`.
3. Put `paddy+dataset.zip` in `data/`, or upload it when the notebook requests a ZIP file in Colab.
4. Open `../notebooks/Klasifikasi_Varietas_Padi_Topik_4.ipynb`.
5. Run all cells from top to bottom. Use the saved seed (42) and the documented stratified split/CV setup.
6. Do not present the all-feature or Trash-only diagnostic scores as the main model performance; they are included to demonstrate outcome-leakage risk.

Expected main results from the report/notebook:
- Decision Tree tuned CV macro-F1: 0.3456.
- Decision Tree test accuracy: 0.3504.
- Decision Tree test macro-F1: 0.3392.
