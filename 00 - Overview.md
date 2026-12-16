# Sleep Disorder Classifier — Project Brain

## 1. Ringkasan Proyek
- **Nama Proyek:** Sleep Disorder Classifier
- **Tema:** Kesehatan (*Sleep Health & Lifestyle*)
- **Target Klasifikasi:** Multi-kelas (`None`, `Insomnia`, `Sleep Apnea`)
- **Dataset Publik:** *Sleep Health and Lifestyle Dataset* (Kaggle — tidak memakai folder `Dataset/` praktikum)
- **Repo 1 (Code):** `https://github.com/NabilQastari/sleep-disorder-classifier`
- **Repo 2 (Brain):** `https://github.com/NabilQastari/sleep-disorder-brain` (dipasang sebagai subfolder `brain/` dan di-ignore oleh Repo 1)

## 2. Arsitektur Model & Pipeline
1. **Preprocessing:** Audit duplikat & missing value (`NaN` pada `Sleep Disorder` -> `None`), pemisahan `Blood Pressure` menjadi `Systolic` dan `Diastolic`, encoding fitur kategorikal (`Gender`, `Occupation`, `BMI Category`), stratified train-test split, dan `StandardScaler`.
2. **Model ML & Pembanding Neural Network:**
   - Logistic Regression (baseline linear)
   - Random Forest Classifier (ensemble + feature importance)
   - Support Vector Machine / SVM
   - Multi-Layer Perceptron (`MLPClassifier`) sebagai pembanding neural network
3. **Evaluasi:** Accuracy, Precision, Recall, F1-Score (Macro & Weighted), ROC-AUC, Stratified K-Fold CV, Confusion Matrix, dan Feature Importance.

## 3. Pembagian Peran Tim (5 Orang — Efisiensi < 5 Hari)
- **Klaster Inti Teknis (Tugas 1 & 2):**
  - **Anggota 1 (Inti / Core Builder):** Penentuan tema & dataset publik, EDA & preprocessing, perancangan kode pipeline & model ML utama.
  - **Anggota 2 (Pengujian / Device Kuat):** Eksekusi training berat, hyperparameter tuning, cross-validation, pengujian komparasi seluruh model, dan ekspor grafik hasil.
- **Klaster Dokumentasi, Analisis & Presentasi (3 Tugas Terakhir — Kolaborasi Anggota 3–5):**
  - **Anggota 3:** Penanggung jawab utama Latar Belakang & Daftar Rujukan (minimal 5 paper jurnal 2024–2026).
  - **Anggota 4:** Penanggung jawab utama Flowchart Model, Penjelasan Pipeline Model, serta Hasil Evaluasi & Pembahasan.
  - **Anggota 5:** Penanggung jawab utama kompilasi Laporan Akhir (termasuk rincian peran anggota) dan Slide Presentasi (PPT) + koordinasi demo.
