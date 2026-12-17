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
   - Gradient Boosting Classifier (tree boosting)
   - Support Vector Machine (`SVC` RBF)
   - Multi-Layer Perceptron (`MLPClassifier`) sebagai pembanding neural network
3. **Pengujian & Evaluasi:** Accuracy, Macro Precision/Recall/F1, Weighted F1, ROC-AUC (OvR), Stratified K-Fold CV, Repeated Stratified CV (5×5), Confusion Matrix, Feature Importance, studi ablasi fitur, dan audit sensitivitas profil duplikat (374 vs 132).

## 3. Pembagian Peran Tim (5 Orang — Rencana Terbaru)
Seluruh pekerjaan teknis inti ditangani terpusat oleh **Anggota 1** hingga matang sebelum diserahkan ke **Anggota 2** untuk pembuatan tampilan web demo (Streamlit/Gradio), sementara **Anggota 3–5** fokus pada dokumen, laporan, dan presentasi (PPT):

- **Anggota 1 *(Core ML Lead — End-to-End)*:**
  Audit & pembersihan dataset publik, EDA & preprocessing, pipeline & tuning 5 model, Repeated CV, studi ablasi fitur, audit sensitivitas duplikat, ekspor grafik & flowchart, serta menyiapkan kontrak inferensi (`src/predict.py`).
- **Anggota 2 *(Web UI & Pipeline Documentation)*:**
  Membangun tampilan web demo (Streamlit/Gradio) menggunakan `predict_patient()` & `get_web_form_schema()`, serta membantu dokumentasi alur sistem/flowchart.
- **Anggota 3 *(Dataset Sourcing, Literature Review & Background)*:**
  Mencari dan menyediakan dataset publik (*Sleep Health and Lifestyle Dataset*), mencari & merangkum 5 paper jurnal internasional Q1 (2024–2026), serta menyusun **Latar Belakang**, tabel **Penelitian Terdahulu**, dan **Daftar Pustaka** *(draf ada di `misc/latar belakang dan referensi.docx`)*.
- **Anggota 4 *(Evaluation Analysis & Discussion)*:**
  Menyusun bagian **Hasil Evaluasi dan Pembahasan** (interpretasi metrik 5 model, confusion matrix, zero false negative terhadap kelas Normal pada 4 model ML, feature importance, hasil ablasi & sensitivitas duplikat 374 vs 132, serta perbandingan konteks 5 jurnal).
- **Anggota 5 *(Final Report & Presentation Lead)*:**
  Menggabungkan seluruh bagian menjadi **Laporan Akhir** (`.docx`/`.pdf`, termasuk rincian peran 5 anggota), menyusun **Slide Presentasi (PPT)**, serta mengoordinasikan presentasi tim.
