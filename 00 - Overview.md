# Sleep Disorder Classifier — Project Brain

## 1. Ringkasan Proyek
- **Nama Proyek:** Sleep Disorder Classifier
- **Tema:** Kesehatan (*Sleep Health & Lifestyle*)
- **Target Klasifikasi:** Multi-kelas (`None`, `Insomnia`, `Sleep Apnea`)
- **Dataset Publik:** *Sleep Health and Lifestyle Dataset* (Kaggle — 374 sampel, 13 kolom; tidak memakai folder `Dataset/` praktikum)
- **Repo 1 (Code):** `https://github.com/NabilQastari/sleep-disorder-classifier`
- **Repo 2 (Brain):** `https://github.com/NabilQastari/sleep-disorder-brain` (dipasang sebagai subfolder `brain/` dan di-ignore oleh Repo 1)

## 2. Arsitektur Model & Pipeline
1. **Preprocessing:** Audit duplikat & missing value (`NaN` pada `Sleep Disorder` -> `None`), pemisahan `Blood Pressure` menjadi `Systolic_BP` dan `Diastolic_BP`, normalisasi `BMI Category` (`Normal Weight` -> `Normal`), target encoding (`0, 1, 2`), stratified train-test split (80:20), dan `ColumnTransformer` (`StandardScaler` + `OneHotEncoder`).
2. **Model ML & Pembanding Neural Network:**
   - Logistic Regression (baseline linear)
   - Random Forest Classifier (ensemble + feature importance)
   - Support Vector Machine (`SVC` RBF)
   - Multi-Layer Perceptron (`MLPClassifier`) sebagai pembanding neural network
3. **Pengujian & Evaluasi:** Accuracy, Macro Precision/Recall/F1, Weighted F1, ROC-AUC (OvR), Stratified K-Fold CV, Confusion Matrix, Feature Importance, serta rencana pengujian lanjutan (tuning, studi ablasi fitur, dan audit sensitivitas profil duplikat).

## 3. Pembagian Peran Tim (5 Orang — Rencana Terbaru)
Seluruh pekerjaan teknis (kode, pemodelan, pengujian, visualisasi) ditangani terpusat oleh **Anggota 1** agar cepat dan bebas hambatan, sementara **Anggota 2–5** fokus penuh pada dokumen, laporan, rujukan, pembahasan, dan presentasi (PPT):

- **Anggota 1 *(Technical Lead — End-to-End ML & Testing)*:**
  Dataset publik, EDA & preprocessing, perancangan kode pipeline, pelatihan & hyperparameter tuning 4 model, pengujian lanjutan (ablasi fitur, sensitivitas duplikat, skenario demo), ekspor grafik evaluasi & flowchart, serta menjaga repositori GitHub.
- **Anggota 2 *(Pipeline & Flowchart Documentation)*:**
  Menyusun penjelasan tertulis **Flowchart Model** dan **Penjelasan Pipeline Model** secara terstruktur berdasarkan arsitektur kode dan visualisasi dari Anggota 1.
- **Anggota 3 *(Literature Review & Background)*:**
  Mencari & merangkum 5 paper jurnal internasional (2024–2026), menyusun **Latar Belakang**, tabel **Penelitian Terdahulu**, dan **Daftar Pustaka** *(draf terbaru ada di `misc/latar belakang dan referensi.docx`)*.
- **Anggota 4 *(Evaluation Analysis & Discussion)*:**
  Menyusun bagian **Hasil Evaluasi dan Pembahasan** (interpretasi metrik, confusion matrix, feature importance, hasil tuning/ablasi, serta perbandingan konteks terhadap 5 jurnal rujukan).
- **Anggota 5 *(Final Report & Presentation Lead)*:**
  Menggabungkan seluruh bagian menjadi **Laporan Akhir** (`.docx`/`.pdf`, termasuk rincian peran 5 anggota), menyusun **Slide Presentasi (PPT)**, serta mengoordinasikan alur presentasi & demo tim.
