# Paket Bahan Laporan & PPT — Sleep Disorder Classifier

Dokumen ini disusun khusus agar **Anggota 3–5** (yang tidak mengerjakan kode teknis) dapat menyusun **Laporan Akhir** dan **Slide Presentasi (PPT)** secara akurat berdasarkan hasil kode, pengujian, dan aplikasi web yang benar-benar berjalan.

> **Aturan Penting (Wajib Dijaga di Laporan & PPT):**
> 1. **Jangan ubah angka** pada tabel hasil di bawah ini — seluruh angka diambil langsung dari `outputs/metrics_summary.json`, `dedup_sensitivity.csv`, dan `ablation_study.csv`.
> 2. Selalu tegaskan bahwa sistem ini adalah **prototipe skrining awal berbasis data**, **bukan** pengganti diagnosis dokter atau alat medis Polisomnografi (PSG).
> 3. Dataset kita adalah **Sleep Health and Lifestyle Dataset (`374` data, `13` kolom awal)** berisi data gaya hidup & fisiologis non-invasif, bukan data rekaman PSG rumah sakit seperti sebagian jurnal rujukan.

---

## 1. Kalimat Inti Proyek (Untuk Pembuka PPT & Abstrak/Kesimpulan)
> *"Proyek ini membangun aplikasi web skrining awal gangguan tidur (**None**, **Insomnia**, dan **Sleep Apnea**) berbasis Machine Learning menggunakan data gaya hidup dan kondisi fisiologis sehari-hari untuk membantu mendeteksi potensi risiko gangguan tidur secara cepat dan non-invasif sebelum pemeriksaan medis lanjutan."*

---

## 2. Daftar File Gambar Siap Pakai (Folder `outputs/`)

| File Gambar di `outputs/` | Penempatan di Laporan | Penempatan di PPT | Penjelasan Singkat Gambar |
| :--- | :--- | :--- | :--- |
| `pipeline_flowchart.png` | Bab Flowchart & Pipeline | Slide Metodologi / Alur Sistem | Diagram alur 6 tahap dari input CSV hingga web inferensi |
| `eda_class_and_features.png` | Bab Pipeline / EDA | Slide Profil Dataset | Sebaran 3 kelas (`219 / 77 / 78`), stres, durasi tidur, dan BMI |
| `eda_correlation_heatmap.png` | Bab Pipeline / EDA *(opsional)* | Slide Profil Dataset *(opsional)* | Korelasi antar 9 fitur numerik |
| `model_comparison.png` | Bab Evaluasi & Pembahasan | Slide Perbandingan Model | Perbandingan Accuracy, Macro Recall, Macro F1, & ROC-AUC 5 model |
| `confusion_matrices.png` | Bab Evaluasi & Pembahasan | Slide Analisis Kesalahan | Matriks konfusi ke-5 model pada 75 data uji |
| `feature_importance.png` | Bab Evaluasi & Pembahasan | Slide Faktor Pemicu | Top 12 fitur paling berpengaruh menurut Random Forest |
| `dedup_sensitivity.png` | Bab Pembahasan Lanjutan | Slide Uji Ketahanan / Q&A | Perbandingan 5-Fold CV pada `374` data penuh vs `132` profil unik |
| `ablation_study.png` | Bab Pembahasan Lanjutan | Slide Uji Ketahanan / Q&A | Dampak penghapusan kelompok fitur terhadap akurasi CV |

*(Untuk gambar tampilan web demo, jalankan `streamlit run app.py` lalu ambil 2–3 screenshot: Tab 1 Preset/Hasil Prediksi dan Tab 2 Model Insights.)*

---

## 3. Bahan Siap Pakai untuk Laporan Akhir

### A. Latar Belakang & Daftar Rujukan (Sudah Ada)
- Gunakan draf di `misc/latar belakang dan referensi.docx` (sudah memuat 5 jurnal internasional Q1 2024–2026: Liu et al. 2024, Dai et al. 2024, Talukder et al. 2024, Park et al. 2025, dan Thapa et al. 2026).

### B. Flowchart Model & Penjelasan Pipeline Model
Pasang gambar `outputs/pipeline_flowchart.png`, lalu jelaskan 6 tahap berikut:

1. **Input Dataset Publik (`374` sampel, `13` kolom):**
   - Dataset *Sleep Health and Lifestyle* memiliki 3 kelas target: `None` (`219` data / `58,56%`), `Sleep Apnea` (`78` data / `20,86%`), dan `Insomnia` (`77` data / `20,59%`).
2. **Data Cleaning & Feature Engineering:**
   - Menghapus kolom `Person ID` karena hanya nomor identitas.
   - Menjaga string `"None"` agar tidak terbaca sebagai nilai kosong (`NaN`).
   - Menyatukan kategori `BMI Category` `"Normal Weight"` (`21` data) ke `"Normal"` (`195` data) sehingga menjadi 3 kategori konsisten: `Normal` (`216`), `Overweight` (`148`), dan `Obese` (`10`).
   - Memecah kolom teks `Blood Pressure` (format `"126/83"`) menjadi 2 fitur numerik terpisah: `Systolic_BP` dan `Diastolic_BP`.
   - Mengkodekan target menjadi angka: `None = 0`, `Insomnia = 1`, `Sleep Apnea = 2`.
3. **Stratified Split & Preprocessing Bebas Kebocoran Data (*Leakage-Free*):**
   - Dataset dibagi **80% data latih (`299` data)** dan **20% data uji (`75` data)** secara *stratified* agar proporsi ketiga kelas tetap seimbang.
   - Transformasi fitur dibungkus dalam `ColumnTransformer`: **9 fitur numerik** (`Age`, `Sleep Duration`, `Quality of Sleep`, `Physical Activity Level`, `Stress Level`, `Systolic_BP`, `Diastolic_BP`, `Heart Rate`, `Daily Steps`) distandarkan dengan `StandardScaler`, sedangkan **3 fitur kategorikal** (`Gender`, `Occupation`, `BMI Category`) diubah menjadi vektor biner menggunakan `OneHotEncoder`.
4. **Pelatihan, Tuning & Komparasi 5 Model:**
   - Dibandingkan 4 model Machine Learning klasik (**Logistic Regression, Random Forest, Gradient Boosting, SVM (RBF)**) serta 1 pembanding Deep Learning ringan (**Multi-Layer Perceptron / MLP Neural Network**).
   - Pencarian hyperparameter terbaik dilakukan memakai `GridSearchCV` dengan **5-Fold Stratified Cross-Validation** (metrik seleksi: `Macro F1`).
   - Parameter terbaik hasil tuning:
     - **Random Forest:** `n_estimators=400`, `max_depth=6`, `min_samples_split=5`
     - **SVM (RBF):** `C=5.0`, `gamma=0.05`, `class_weight='balanced'`
     - **Logistic Regression:** `C=5.0`
     - **Gradient Boosting:** `n_estimators=100`, `learning_rate=0.03`, `max_depth=3`, `subsample=0.8`
     - **MLP Neural Network:** `hidden_layer_sizes=(128, 64)`, `alpha=0.0001`, `learning_rate_init=0.005`
5. **Evaluasi, Audit Ketahanan & Seleksi Model:**
   - Evaluasi dilakukan menggunakan *5-Fold CV*, *Repeated Stratified CV (5×5)*, *Test Accuracy*, *Macro Precision/Recall/F1*, *Weighted F1*, *ROC-AUC (OvR)*, *Confusion Matrix*, *Feature Importance*, uji sensitivitas profil duplikat (`374` vs `132` profil unik), dan studi ablasi fitur.
6. **Penyimpanan Model & Integrasi Web Demo:**
   - Model terbaik (**Random Forest**) disimpan ke `outputs/best_model.joblib` dan dihubungkan melalui modul `src/predict.py` ke aplikasi web interaktif Streamlit (`app.py`).

---

### C. Hasil Evaluasi dan Pembahasan

#### 1. Tabel Perbandingan Performa 5 Model (Data Uji 20% = 75 Sampel)

| Model | 5-Fold CV Accuracy | Repeated CV (5×5) Acc | Test Accuracy | Macro Precision | Macro Recall | Macro F1 | Weighted F1 | ROC-AUC (OvR) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Random Forest** | **0,9132 ± 0,0264** | 0,9091 ± 0,0254 | **0,9333** | **0,9042** | **0,9049** | **0,9009** | **0,9342** | 0,9403 |
| **SVM (RBF)** | 0,9065 ± 0,0288 | 0,9110 ± 0,0282 | 0,9200 | 0,8910 | 0,8973 | 0,8891 | 0,9222 | **0,9560** |
| **Logistic Regression** | 0,9097 ± 0,0136 | **0,9137 ± 0,0275** | 0,9067 | 0,8591 | 0,8779 | 0,8678 | 0,9088 | 0,9528 |
| **Gradient Boosting** | **0,9132 ± 0,0242** | 0,9091 ± 0,0250 | 0,9067 | 0,8549 | 0,8633 | 0,8588 | 0,9080 | 0,9463 |
| **MLP Neural Network** | 0,8931 ± 0,0246 | 0,8923 ± 0,0306 | 0,8667 | 0,8343 | 0,8524 | 0,8346 | 0,8703 | 0,9486 |

**Poin Pembahasan Utama (pasang `outputs/model_comparison.png`):**
- **Random Forest** meraih performa terbaik pada data uji (**Test Accuracy 93,33%**, **Macro F1 0,9009**, **Weighted F1 0,9342**) sehingga dipilih sebagai model utama di aplikasi web.
- **SVM (RBF)** memperoleh **ROC-AUC tertinggi (`0,9560`)** dan Test Accuracy **92,00%**, menunjukkan pemisahan probabilitas antar-kelas yang sangat baik.
- **Logistic Regression** mencatat **Repeated CV (5×5) tertinggi (`91,37% ± 2,75%`)**, membuktikan stabilitas model linear yang tinggi pada dataset berukuran menengah (`374` sampel).
- **MLP Neural Network** memperoleh akurasi uji lebih rendah (`86,67%`) dibanding ke-4 model ML klasik, karena arsitektur jaringan saraf tiruan cenderung membutuhkan jumlah sampel latih lebih besar agar unggul atas model berbasis pohon dan margin pada data tabular kecil.

#### 2. Analisis Confusion Matrix & Keamanan Skrining (pasang `outputs/confusion_matrices.png`)
Performa per kelas pada model terbaik (**Random Forest**, `75` data uji):
- **None (`44` sampel):** Precision `1,0000`, Recall `0,9773`, F1-Score `0,9885` (`43` tepat `None`, `1` salah ke `Sleep Apnea`).
- **Insomnia (`15` sampel):** Precision `0,9231`, Recall `0,8000`, F1-Score `0,8571` (`12` tepat `Insomnia`, `3` salah ke `Sleep Apnea`, **0 salah ke `None`**).
- **Sleep Apnea (`16` sampel):** Precision `0,7895`, Recall `0,9375`, F1-Score `0,8571` (`15` tepat `Sleep Apnea`, `1` salah ke `Insomnia`, **0 salah ke `None`**).

**Insight Penting untuk Dibahas:**
- Keempat model ML klasik (**Random Forest, SVM, Logistic Regression, dan Gradient Boosting**) mencatat **0 kesalahan prediksi pasien sakit (`Insomnia` / `Sleep Apnea`) menjadi `None` (sehat)** pada data uji! Artinya, tidak ada kasus gangguan tidur yang lolos sebagai normal pada data uji. Sebagian kecil kekeliruan hanya terjadi pada batas tumpang tindih antara `Insomnia` dan `Sleep Apnea` yang sama-sama berdurasi tidur pendek dan bertekanan darah tinggi.

#### 3. Analisis Faktor Penentu (*Feature Importance* — pasang `outputs/feature_importance.png`)
Top 7 fitur terpenting pada Random Forest:
1. `BMI Category_Normal` (`0,1498`)
2. `Systolic_BP` (`0,1285`)
3. `Diastolic_BP` (`0,1228`)
4. `BMI Category_Overweight` (`0,0984`)
5. `Age` (`0,0808`)
6. `Sleep Duration` (`0,0677`)
7. `Occupation_Nurse` (`0,0675`)

Hal ini konsisten secara klinis: kategori BMI (kelebihan berat badan berkaitan erat dengan *Sleep Apnea*), tekanan darah sistolik/diastolik, usia, durasi tidur, dan profesi dengan beban kerja tinggi/shift (seperti perawat) menjadi sinyal utama pemisah gangguan tidur.

#### 4. Uji Ketahanan Tambahan: Audit Profil Duplikat & Studi Ablasi Fitur
- **Audit Profil Duplikat (`outputs/dedup_sensitivity.png` & `dedup_sensitivity.csv`):**
  Dari `374` baris dataset, ditemukan hanya **`132` profil fitur unik** (`242` baris berulang secara nilai atribut meski `Person ID` berbeda). Ketika data dideduplikasi menjadi `132` profil unik, 5-Fold CV Accuracy turun dari kisaran `88,5%–91,5%` menjadi:
  - **Logistic Regression:** `0,9090 → 0,7188`
  - **SVM (RBF):** `0,9118 → 0,7031`
  - **Gradient Boosting:** `0,9145 → 0,6142`
  - **Random Forest:** `0,9090 → 0,6140`
  - **MLP Neural Network:** `0,8850 → 0,5989`
  *Pembahasan:* Model berbasis pohon dan MLP mengalami penurunan lebih tajam karena cenderung menghafal pola profil yang berulang, sedangkan model linear/margin (**Logistic Regression** dan **SVM**) memiliki daya generalisasi lebih tahan saat profil duplikat dihapus. Temuan ini penting sebagai keterbatasan dataset publik yang perlu diungkapkan secara jujur.
- **Studi Ablasi Fitur (`outputs/ablation_study.png` & `ablation_study.csv`):**
  Saat kelompok fitur dilepas satu per satu pada Random Forest, 5-Fold CV Accuracy tetap stabil di kisaran **`0,9090–0,9198`** (`Tanpa Blood Pressure`: `0,9091`, `Tanpa Stress & Sleep`: `0,9117`, `Tanpa Occupation`: `0,9145`, `Tanpa BMI Category`: `0,9198`, `Tanpa Aktivitas & Langkah`: `0,9198`). Hal ini menunjukkan adanya korelasi tinggi/redundansi antar-indikator gaya hidup dan fisiologis (misalnya BMI, tekanan darah, dan langkah harian saling mencerminkan satu sama lain), sehingga saat satu kelompok fitur dilepas, model masih dapat memanfaatkan sinyal dari fitur yang tersisa.

#### 5. Keterkaitan Pembahasan dengan 5 Jurnal Rujukan (2024–2026)
- Sejalan dengan **Liu et al. (2024)** dan **Talukder et al. (2024)** yang menunjukkan keunggulan model *ensemble* berbasis pohon (*Random Forest, Gradient Boosting/XGBoost*) pada skrining gangguan tidur, eksperimen kami juga menempatkan **Random Forest** sebagai model uji terbaik (`93,33%`).
- Sejalan dengan **Park et al. (2025)** di mana model klasik terkalibrasi (*Logistic Regression*) mampu bersaing kuat ketika fitur sudah informatif, pada proyek ini **Logistic Regression** dan **SVM (RBF)** unggul pada stabilitas *Repeated CV* (`91,37%`) dan generalisasi pasca-deduplikasi (`71,88%` dan `70,31%`).
- Berbeda dengan **Dai et al. (2024)** dan **Thapa et al. (2026)** (*SleepFM*) yang mengolah data klinis/rekaman PSG skala besar menggunakan *Artificial Neural Network* / *foundation model*, proyek ini membuktikan bahwa pada data skrining gaya hidup non-invasif berukuran kecil (`374` sampel), model ML klasik (`Random Forest`, `SVM`, `Logistic Regression`) lebih efektif dan akurat daripada `MLP Neural Network` (`86,67%`).

---

### D. Rincian Peran Anggota Tim (Tinggal Isi Nama & NIM)

| Anggota | Peran Utama | Rincian Kontribusi Nyata |
| :--- | :--- | :--- |
| **Anggota 1** *(Nama / NIM)* | *Core ML & Validation Lead* | Melakukan audit data awal, pembersihan data & *preprocessing* (`StandardScaler`, `OneHotEncoder`, *Stratified Split* 80:20), membangun dan me-*tuning* 5 model (LogReg, RF, GB, SVM, MLP), menjalankan *Repeated CV* (5×5), uji duplikat (`374` vs `132`), studi ablasi fitur, mengekspor grafik/flowchart, serta menyediakan modul inferensi (`src/predict.py`). |
| **Anggota 2** *(Nama / NIM)* | *Web UI Developer & System Showcase* | Merancang dan membangun aplikasi web interaktif Streamlit (`app.py`, konfigurasi tema, 5 tombol *Quick Preset*, form skrining 12 fitur, bar probabilitas, analisis indikator klinis, *medical disclaimer*, dan tab *Model Insights*). |
| **Anggota 3** *(Nama / NIM)* | *Dataset Sourcing & Literature Review* | Mencari dan menyiapkan dataset publik (*Sleep Health and Lifestyle Dataset*), mencari serta merangkum 5 jurnal internasional Q1 (2024–2026), dan menyusun bagian **Latar Belakang**, **Penelitian Terdahulu**, serta **Daftar Pustaka**. |
| **Anggota 4** *(Nama / NIM)* | *Pipeline Documentation & Result Analyst* | Menyusun **Penjelasan Flowchart & Pipeline Model** serta mengolah metrik dan grafik hasil eksperimen (perbandingan 5 model, *confusion matrix*, *feature importance*, uji duplikat, ablasi, dan perbandingan terhadap 5 jurnal) menjadi bagian **Hasil Evaluasi dan Pembahasan**. |
| **Anggota 5** *(Nama / NIM)* | *Report Compiler & Presentation Lead* | Mengompilasi dan menyeragamkan format **Laporan Akhir** (termasuk halaman sampul, daftar isi, rincian peran anggota), menyusun **Slide Presentasi (PPT)** yang visual dan ringkas, serta mengoordinasikan alur presentasi dan demo tim. |

---

## 4. Rancangan Slide PPT Siap Buat (11 Slide — Maks 10 Menit + Demo)

| Slide | Judul Slide | Isi Poin Ringkas + Visual | Pembicara |
| :---: | :--- | :--- | :--- |
| **1** | **Judul & Tim** | Judul: *Sleep Disorder Classifier: Skrining Awal Gangguan Tidur Berbasis Machine Learning*, Nama & NIM 5 anggota, kalimat inti 1 kalimat | Anggota 5 |
| **2** | **Latar Belakang & Masalah** | Urgensi *Insomnia* & *Sleep Apnea*; kendala tes PSG rumah sakit (alat khusus & tenaga medis); solusi skrining awal berbasis data gaya hidup | Anggota 3 |
| **3** | **Rujukan 5 Jurnal Utama (2024–2026)** | Tabel ringkas 5 jurnal Q1 (Liu 2024, Dai 2024, Talukder 2024, Park 2025, Thapa 2026) + posisi proyek kita (data gaya hidup 3 kelas) | Anggota 3 |
| **4** | **Dataset & Eksplorasi (EDA)** | 374 sampel, 13 kolom → 3 kelas (`219` None, `78` Sleep Apnea, `77` Insomnia); pasang `eda_class_and_features.png` | Anggota 1 / 4 |
| **5** | **Flowchart & Pipeline Model** | Pasang `pipeline_flowchart.png` + poin cleaning (`Normal Weight→Normal`, `Systolic/Diastolic BP`), split 80:20, `StandardScaler` + `OneHotEncoder`, 5 model | Anggota 4 |
| **6** | **Perbandingan 5 Model (Tuned)** | Pasang `model_comparison.png` + highlight: **Random Forest 93,33%**, **SVM AUC 0,9560**, **LogReg Rep-CV 91,37%**, **MLP 86,67%** | Anggota 4 |
| **7** | **Confusion Matrix & Keamanan Skrining** | Pasang `confusion_matrices.png` + sorot **0 pasien sakit yang salah diprediksi `None`** pada ke-4 model ML | Anggota 4 |
| **8** | **Faktor Paling Berpengaruh** | Pasang `feature_importance.png` + highlight BMI, Tekanan Darah (Systolic/Diastolic), Usia, Durasi Tidur, & Profesi | Anggota 1 / 4 |
| **9** | **Uji Ketahanan (Duplikat & Ablasi)** | Pasang `dedup_sensitivity.png` & `ablation_study.png`: 374 vs 132 profil unik (`LogReg 71,9%` vs `RF 61,4%`) & stabilitas ablasi (`90,9%–92,0%`) | Anggota 1 |
| **10** | **Demo Aplikasi Web (`SLEEP_OS`)** | Screenshot `app.py` + **Live Demo** (`streamlit run app.py`): klik 1 preset (`Apnea Risk` / `Stress Insomnia`) & tunjukkan probabilitas + disclaimer | Anggota 2 (& 1) |
| **11** | **Kesimpulan & Pembagian Peran** | 3 poin kesimpulan + tabel ringkas kontribusi 5 anggota | Anggota 5 |
