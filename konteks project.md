# Konteks Proyek — Sleep Disorder Classifier

Dokumen ini merangkum **keseluruhan konteks proyek secara utuh** (tujuan, arsitektur repo, dataset, pipeline ML, hasil evaluasi, aplikasi web, rujukan jurnal, pembagian peran tim, dan status terkini) sebagai acuan tunggal bagi tim maupun AI assistant.

---

## 1. Ringkasan Eksekutif
- **Nama Proyek:** Sleep Disorder Classifier (`SLEEP_OS`)
- **Tema:** Kesehatan (*Sleep Health & Lifestyle*)
- **Ringkasan 1 Kalimat:**
  > Kelompok kami membuat **aplikasi web skrining awal gangguan tidur (*Normal*, *Insomnia*, dan *Sleep Apnea*) berbasis Machine Learning** menggunakan data gaya hidup dan kondisi fisiologis sehari-hari **untuk membantu mendeteksi potensi risiko gangguan tidur secara cepat dan non-invasif sebelum pemeriksaan medis lanjutan**.
- **Batasan Klinis:** Sistem ini adalah prototipe **skrining awal berbasis data**, **bukan** alat diagnosis medis maupun pengganti pemeriksaan dokter/Polisomnografi (PSG).

---

## 2. Arsitektur Dual-Repository & Pengelolaan Git
Proyek menggunakan **2 repository terpisah** di folder lokal `e:\Semester 5\AI\Project UAS`:
1. **Repo 1 — Kode & Aplikasi (Publik / Gaya Profesional Portofolio):**
   - Remote: `https://github.com/NabilQastari/sleep-disorder-classifier` (`main`)
   - Isi: `data/`, `src/`, `notebooks/`, `outputs/`, `app.py`, `.streamlit/config.toml`, `requirements.txt`, `README.md`, `.gitignore`.
   - Aturan kebersihan: `.gitignore` mengecualikan `brain/`, `misc/`, `*.docx`, dan `*.zip` agar repository kode terlihat profesional layaknya proyek *healthtech* tanpa berkas tugas kuliah.
2. **Repo 2 — Brain & Manajemen Proyek:**
   - Lokasi lokal: `e:\Semester 5\AI\Project UAS\brain`
   - Remote: `https://github.com/NabilQastari/sleep-disorder-brain` (`main`)
   - Isi: `00 - Overview.md`, `konteks project.md`, `Tasks.md`, `Devlog.md`, `References.md`, `Report_and_PPT_Kit.md`, `memories/`.
- **Mode Git:** Pengelolaan `pull`, `commit`, dan `push` kedua repo dijalankan secara otonom melalui asisten AI.

---

## 3. Dataset Publik & Temuan Audit Data
- **Sumber:** *Sleep Health and Lifestyle Dataset* (`data/Sleep_health_and_lifestyle_dataset.csv`) — **tidak** menggunakan folder praktikum `Dataset/`.
- **Ukuran & Kelas Target:** **`374` baris, `13` kolom awal**:
  - `None` (Normal): **`219`** sampel (`58,56%`)
  - `Sleep Apnea`: **`78`** sampel (`20,86%`)
  - `Insomnia`: **`77`** sampel (`20,59%`)
- **12 Fitur Input (setelah cleaning):**
  - **Demografi (3):** `Gender`, `Age`, `Occupation`
  - **Kebiasaan Tidur & Gaya Hidup (5):** `Sleep Duration`, `Quality of Sleep`, `Physical Activity Level`, `Stress Level`, `Daily Steps`
  - **Fisiologis (4):** `BMI Category`, `Systolic_BP`, `Diastolic_BP`, `Heart Rate`
- **Temuan Penting Saat Audit Data (`src/preprocess.py`):**
  1. `Person ID` hanya nomor urut sehingga wajib dibuang.
  2. Nilai literal `"None"` pada `Sleep Disorder` rawan dibaca `NaN` oleh pandas jika tidak ditangani dengan `keep_default_na=False`.
  3. Pada `BMI Category`, ditemukan label ganda `"Normal"` (`195`) dan `"Normal Weight"` (`21`), sehingga disatukan menjadi `"Normal"` (`216`), `"Overweight"` (`148`), dan `"Obese"` (`10`).
  4. Kolom teks `Blood Pressure` (format `"126/83"`) dipecah menjadi dua fitur numerik: `Systolic_BP` dan `Diastolic_BP`.
  5. Tanpa `Person ID`, dari `374` baris hanya terdapat **`132` profil fitur unik** (`242` baris berulang secara nilai atribut pada individu berbeda).

---

## 4. Arsitektur Pipeline Teknis (`src/` & `notebooks/`)
1. **Preprocessing Bebas Kebocoran Data (*Leakage-Free*):**
   - Target di-encode ke integer (`None = 0`, `Insomnia = 1`, `Sleep Apnea = 2`) agar kompatibel penuh dengan `MLPClassifier(early_stopping=True)` di runtime Python 3.13 (Google Colab).
   - Data dibagi **80% Latih (`299` data) : 20% Uji (`75` data)** menggunakan `Stratified Train-Test Split` (`random_state=42`).
   - Transformasi dibungkus `ColumnTransformer`: `StandardScaler` untuk 9 fitur numerik dan `OneHotEncoder(handle_unknown="ignore")` untuk 3 fitur kategorikal.
2. **5 Model yang Dibandingkan (`src/models.py`):**
   - **4 Model Machine Learning Klasik:** `Logistic Regression`, `Random Forest`, `Gradient Boosting`, dan `SVM (RBF)`.
   - **1 Pembanding Deep Learning Ringan:** `MLP Neural Network` (`MLPClassifier`).
3. **Hyperparameter Tuning & Validasi (`src/train_and_evaluate.py --tune`):**
   - `GridSearchCV` dengan `5-Fold Stratified CV` (kriteria `f1_macro`), ditambah `RepeatedStratifiedKFold (5×5)` untuk mengukur stabilitas statistik.
   - **Parameter Optimal Hasil Tuning:**
     - `Random Forest`: `n_estimators=400`, `max_depth=6`, `min_samples_split=5`
     - `SVM (RBF)`: `C=5.0`, `gamma=0.05`, `class_weight="balanced"`
     - `Logistic Regression`: `C=5.0`
     - `Gradient Boosting`: `n_estimators=100`, `learning_rate=0.03`, `max_depth=3`, `subsample=0.8`
     - `MLP Neural Network`: `hidden_layer_sizes=(128, 64)`, `alpha=0.0001`, `learning_rate_init=0.005`
4. **Notebook Colab (`notebooks/01_eda_and_modeling.ipynb`):**
   - Mendukung deteksi otomatis Google Colab (`IN_COLAB`), otomatis `git clone` / `git pull` repo, menampilkan seluruh grafik, dan menyediakan ekspor `sleep_disorder_outputs.zip`.

---

## 5. Hasil Evaluasi & Temuan Ilmiah Utama (`outputs/`)

### A. Performa 5 Model (Tuned, Data Uji 20% = 75 Sampel)
| Model | 5-Fold CV Acc | Repeated CV (5×5) Acc | Test Accuracy | Macro F1 | Weighted F1 | ROC-AUC (OvR) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Random Forest** | **0.9132 ± 0.0264** | 0.9091 ± 0.0254 | **0.9333** | **0.9009** | **0.9342** | 0.9403 |
| **SVM (RBF)** | 0.9065 ± 0.0288 | 0.9110 ± 0.0282 | 0.9200 | 0.8891 | 0.9222 | **0.9560** |
| **Logistic Regression** | 0.9097 ± 0.0136 | **0.9137 ± 0.0275** | 0.9067 | 0.8678 | 0.9088 | 0.9528 |
| **Gradient Boosting** | **0.9132 ± 0.0242** | 0.9091 ± 0.0250 | 0.9067 | 0.8588 | 0.9080 | 0.9463 |
| **MLP Neural Network** | 0.8931 ± 0.0246 | 0.8923 ± 0.0306 | 0.8667 | 0.8346 | 0.8703 | 0.9486 |

### B. Temuan Kritis untuk Pembahasan
- **Model Terpilih:** **Random Forest** disimpan ke `outputs/best_model.joblib` (Test Accuracy `93.33%`, Macro F1 `0.9009`). Performa per kelas: `None` (`F1 0.9885`), `Insomnia` (`F1 0.8571`), `Sleep Apnea` (`F1 0.8571`).
- **Keamanan Skrining Medis (Confusion Matrix):** Ke-4 model ML klasik (`Random Forest`, `SVM`, `Logistic Regression`, `Gradient Boosting`) mencatat **0 kasus pasien Insomnia/Sleep Apnea yang salah ditebak sebagai `None` (sehat)** pada test set.
- **Top Feature Importance (Random Forest):** `BMI Category_Normal` (`0.1498`), `Systolic_BP` (`0.1285`), `Diastolic_BP` (`0.1228`), `BMI Category_Overweight` (`0.0984`), `Age` (`0.0808`), `Sleep Duration` (`0.0677`), `Occupation_Nurse` (`0.0675`).
- **Audit Profil Duplikat (`374` penuh vs `132` unik):** Model linear/margin lebih tangguh saat duplikat dihapus (`Logistic Regression 0.9090 → 0.7188`, `SVM 0.9118 → 0.7031`) dibanding model pohon/MLP (`Random Forest 0.9090 → 0.6140`, `Gradient Boosting 0.9145 → 0.6142`, `MLP 0.8850 → 0.5989`).
- **Studi Ablasi Fitur (Random Forest):** Akurasi 5-Fold CV tetap di kisaran `0.9090–0.9198` ketika kelompok fitur dilepas satu per satu (`Tanpa Blood Pressure`: `0.9091`, `Tanpa BMI Category`: `0.9198`, `Tanpa Stress & Sleep`: `0.9117`), menandakan korelasi tinggi antar-fitur klinis dan gaya hidup.

---

## 6. Aplikasi Web Demo (`app.py` — Streamlit)
- **Tech Stack:** Python, `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, `joblib`, `streamlit>=1.35.0`, `jinja2>=3.1.0`.
- **Tema UI:** *Retro-OS Neo-Brutalism* (`.streamlit/config.toml`, warna kertas `#ECECE8`, border `#111111`, aksen `#D4FF00`).
- **Kontrak Inferensi (`src/predict.py`):** `get_web_form_schema()`, `predict_patient()`, `DEMO_PATIENTS` (5 skenario demo preset), `run_demo_cases()`.
- **Fitur Utama (`app.py`):**
  1. **Tab 1 (`01 // SCREENING_SIMULATOR.EXE`):** 5 tombol *Quick Preset*, form 12 parameter (dengan konversi jam–menit untuk durasi tidur), prediksi & confidence real-time, bar probabilitas 3 kelas, chip indikator klinis (`analyze_risk_factors()`), serta *medical disclaimer*.
  2. **Tab 2 (`02 // MODEL_INSIGHTS.LOG`):** KPI metrik, tabel benchmark (dengan fallback aman bila `jinja2` tidak tersedia), dan seluruh 8 grafik evaluasi dari `outputs/`.
- **Verifikasi:** Lulus `AppTest` lokal untuk render awal, seluruh 5 preset, dan input manual (`0 exceptions, 0 errors, 0 warnings`).

---

## 7. Daftar Rujukan Utama (5 Jurnal Internasional Q1, 2024–2026)
Ringkasan lengkap ada di `brain/References.md`, draf tim di `misc/latar belakang dan referensi.docx`, dan PDF asli di `misc/paper gangguan tidur.zip`:
1. **Liu et al. (2024)** — *Frontiers in Big Data*, Vol. 7 (`10.3389/fdata.2024.1353469`) — 439 pasien PSG; LightGBM & Random Forest.
2. **Dai et al. (2024)** — *Scientific Reports*, Vol. 14 (`10.1038/s41598-024-70647-5`) — 610 pasien PSG; ANN unggul (AUROC 80,4%).
3. **Talukder et al. (2024)** — *Computers in Biology and Medicine*, Vol. 178 (`10.1016/j.compbiomed.2024.108777`) — *OSApredictor*; XGBoost terbaik (~66%).
4. **Park et al. (2025)** — *Journal of Clinical Sleep Medicine*, Vol. 21, No. 5 (`10.5664/jcsm.11560`) — foto kraniofasial + kuesioner; Logistic Regression (AUROC 97,2%, Acc 91,9%).
5. **Thapa et al. (2026)** — *Nature Medicine*, Vol. 32 (`10.1038/s41591-025-04133-4`) — *SleepFM* (>585.000 jam PSG, ~65.000 peserta; Acc 0,87 deteksi sleep apnea).

---

## 8. Pembagian Peran 5 Anggota & Status Terkini
- **Anggota 1 (*Core ML & Validation Lead*):** Audit data, preprocessing, pelatihan & tuning 5 model, Repeated CV, audit duplikat & ablasi fitur, grafik evaluasi/flowchart, kontrak `predict.py`. **[SELESAI]**
- **Anggota 2 (*Web UI Developer*):** Membangun web demo Streamlit `app.py` + `.streamlit/config.toml` + integrasi `src/predict.py`. **[SELESAI]**
- **Anggota 3 (*Dataset Sourcing & Literature Review*):** Pencarian dataset publik, 5 jurnal Q1 2024–2026, Latar Belakang, Penelitian Terdahulu, Daftar Pustaka. **[DRAF SELESAI]**
- **Anggota 4 (*Pipeline Documentation & Result Analyst*):** Penulisan Flowchart, Penjelasan Pipeline, dan Hasil Evaluasi & Pembahasan. **[BAHAN SIAP PAKAI]**
- **Anggota 5 (*Report Compiler & Presentation Lead*):** Kompilasi Laporan Akhir (isi Nama/NIM & Rincian Peran) dan Slide Presentasi (PPT). **[BAHAN SIAP PAKAI]**

**Paket Bahan Siap Kirim untuk Anggota 3–5:** `misc/Paket_Bahan_Laporan_dan_PPT_Sleep_Disorder.zip` (17,09 MB, berisi panduan lengkap `Report_and_PPT_Kit.md`, draf latar belakang, 5 PDF Q1, 8 grafik PNG, dan tabel CSV/JSON hasil).
