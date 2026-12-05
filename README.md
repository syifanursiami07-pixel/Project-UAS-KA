# Perbandingan Random Forest dan Gaussian Naive Bayes untuk Prediksi Tingkat Keparahan Kecelakaan Lalu Lintas (Dampak terhadap Arus Lalu Lintas) pada Data US Accidents

Project Akhir Kecerdasan Artifisial, Semester Gasal 2026/2027. Kelompok 5, Kelas 2025D.

## Isi repositori
- `source_code.ipynb`: seluruh analisis (data understanding, EDA, preprocessing, pemodelan, evaluasi)
- `us_accidents_sample.csv`: data sampel (77.284 baris, 46 kolom)
- `daftar_kolom.csv`, `hasil_perbandingan.csv`, `*.png`: hasil keluaran notebook
- `train_bersih_rf.csv`, `test_bersih_rf.csv`: data setelah preprocessing

## Data
Sampel dibuat satu kali dari `US_Accidents_March23.csv` (Kaggle: sobhanmoosavi/us-accidents) dengan pengambilan acak 1% per potongan 500.000 baris (`random_state = 42`). Berkas asli tidak disertakan karena ukurannya sangat besar.

## Lingkungan
Python 3.14.7, pandas 3.0.6, numpy 2.5.3, scikit-learn 1.9.1, matplotlib 3.11.2