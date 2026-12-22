# Devlog

## 2026-12-16 — Inisialisasi Proyek & Arsitektur Dual-Repo
- Menetapkan tema Kesehatan: **Klasifikasi Gangguan Tidur (*Sleep Health & Lifestyle*)** dengan target 3 kelas (`None`, `Insomnia`, `Sleep Apnea`).
- Mengunci pembagian peran 5 anggota dengan pola klaster efisien (< 5 hari): Anggota 1 sebagai inti pipeline, Anggota 2 sebagai eksekutor pengujian di device kuat, dan Anggota 3–5 berkolaborasi pada riset literatur (≥ 5 paper 2024–2026), flowchart/pipeline, evaluasi/pembahasan, laporan akhir, dan PPT presentasi.
- Menginisialisasi dua repository terpisah:
  - Repo 1 (`sleep-disorder-classifier`) di root `Project UAS` dengan `brain/` masuk ke `.gitignore`.
  - Repo 2 (`sleep-disorder-brain`) di subfolder `Project UAS/brain` untuk catatan, progres, dan memori proyek.

## 2026-12-16 — Pipeline Inti & Baseline Benchmark (Tugas 1 & 2 Awal)
- Mengunduh dataset publik `Sleep_health_and_lifestyle_dataset.csv` (`374` baris, `13` kolom; `None: 219`, `Sleep Apnea: 78`, `Insomnia: 77`).
- Menemukan dan menangani poin pembersihan data penting: `Person ID` dihapus, literal `"None"` dipertahankan agar tidak terbaca `NaN`, `"Normal Weight"` disatukan ke `"Normal"` pada `BMI Category`, `Blood Pressure` dipecah menjadi `Systolic_BP` & `Diastolic_BP`, dan audit profil duplikat dicatat (`132` profil unik dari `374` baris).
- Membangun modul `src/` (`preprocess.py`, `models.py`, `train_and_evaluate.py`, `predict.py`) + `notebooks/01_eda_and_modeling.ipynb` dengan mode `--tune` siap dijalankan Anggota 2.
- Hasil baseline (80/20 stratified split): **SVM (RBF)** sempat unggul sebelum encoding numerik, namun setelah target di-encode ke integer (`0, 1, 2`) agar kompatibel dengan `MLPClassifier` pada Python 3.13 di Google Colab (menghindari `TypeError: ufunc 'isnan' not supported` pada label string), hasil baseline menjadi: **Random Forest** (`Test Accuracy 0.9333`, `Macro F1 0.9009`), **SVM (RBF)** (`0.9067`, `ROC-AUC 0.9575`), **Logistic Regression** (`0.8933`, `CV Accuracy tertinggi 0.9063`), dan **MLP Neural Network** (`0.8800`).
- Memperbarui `notebooks/01_eda_and_modeling.ipynb` agar otomatis `git clone` / `git pull` repo saat dijalankan di Google Colab (`IN_COLAB` detection), menampilkan seluruh grafik di output cell, dan menyediakan ekspor `sleep_disorder_outputs.zip` khusus Colab.
- Memverifikasi draf `latar belakang & referensi.docx` beserta 5 PDF asli dalam `papernya.zip` (terbitan 2024–2025: Khansa & Fatah, Maulidah & Hidayati, Fitriyani dkk., Misriati & Aryanti, Ni'mah & Kurniawan). Rangkuman terverifikasi (termasuk melengkapi jumlah data 374 pada paper #1 & #4 serta catatan Vol 2 No 10 pada paper #1) disimpan di `brain/References.md`.
- Menambahkan `*.docx` dan `*.zip` ke `.gitignore` Repo 1 agar repository kode tetap bersih dan profesional.

## 2026-12-17 — Pembaruan Rencana Tim, Folder `misc/`, & Upgrade Referensi Q1
- Mengubah pembagian kerja tim: seluruh pekerjaan teknis (pipeline, tuning, pengujian lanjutan, visualisasi) ditangani terpusat oleh **Anggota 1**, sementara **Anggota 2–5** fokus pada penyusunan dokumen (pipeline/flowchart, latar belakang & rujukan, pembahasan, laporan akhir, dan PPT).
- Menambahkan folder lokal `misc/` ke `.gitignore` Repo 1.
- Memverifikasi pembaruan dokumen di `misc/latar belakang dan referensi.docx` dan `misc/paper gangguan tidur.zip`: tim memperbarui rujukan utama menjadi 5 jurnal internasional Q1 (2024–2026): Liu et al. (2024), Dai et al. (2024), Talukder et al. (2024), Park et al. (2025), dan Thapa et al. (2026). Ringkasan diperbarui di `brain/References.md`.
- Menyempurnakan *core engine* Anggota 1: menambah `GradientBoostingClassifier`, Repeated Stratified CV (5×5), uji sensitivitas profil duplikat (`374` vs `132`), studi ablasi fitur, serta kontrak web UI (`get_web_form_schema`, `run_demo_cases`) di `src/predict.py`.
- Hasil `train_and_evaluate.py --tune`: **Random Forest** unggul di Test Set (`0.9333` Acc, `0.9009` Macro F1), diikuti **SVM (RBF)** (`0.9200` Acc, ROC-AUC tertinggi `0.9560`), **Logistic Regression** (`0.9067` Acc, Rep-CV tertinggi `0.9137`), **Gradient Boosting** (`0.9067`), dan **MLP Neural Network** (`0.8667`). Pada audit duplikat (`132` profil unik), model linear/margin (`LogReg 0.719`, `SVM 0.703`) lebih tahan generalisasi dibanding model berbasis pohon (`RF/GB 0.614`).
- Core sudah matang dan siap diserahkan ke Anggota 2 untuk pembuatan tampilan web demo.
- Revisi rincian peran di `00 - Overview.md` & `Tasks.md`: pencarian dataset publik dicatat pada anggota lain (Anggota 3 bersama riset literatur), sedangkan Anggota 1 fokus mulai dari audit/pembersihan data hingga pemodelan, pengujian, dan modul inferensi.

## 2026-12-17 — Implementasi Web Demo Clinical Screening (Anggota 2)
- Menambahkan `streamlit>=1.35.0` ke `requirements.txt` dan menginstal dependency tanpa menyentuh file core ML (`src/preprocess.py`, `src/models.py`, `src/train_and_evaluate.py`, `outputs/best_model.joblib`).
- Membangun aplikasi web demo `app.py` (Streamlit) bergaya *clinical screening* dengan 2 tab utama:
  - **Tab 1 — Screening Simulator:** 5 tombol *Quick Preset* dari `DEMO_PATIENTS`, form input terstruktur (Demografi, Kebiasaan Tidur & Gaya Hidup, Pengukuran Fisiologis) berbasis `get_web_form_schema()`, panel hasil prediksi kelas risiko via `predict_patient()`, bar probabilitas 3 kelas (`None`, `Insomnia`, `Sleep Apnea`), indikator faktor risiko klinis, serta *medical disclaimer*.
  - **Tab 2 — Model Insights & Evaluation:** Ringkasan KPI dan tabel metrik 5 model dari `outputs/metrics_summary.csv` serta seluruh visualisasi evaluasi (`pipeline_flowchart.png`, `model_comparison.png`, `confusion_matrices.png`, `feature_importance.png`, `dedup_sensitivity.png`, `ablation_study.png`) lengkap dengan narasi presentasi.
- Memperbarui `README.md` dengan dokumentasi `app.py` dan perintah menjalankan web app (`streamlit run app.py`).
- Lulus verifikasi otomatis `AppTest` (render awal, seluruh 5 preset pasien identik dengan `outputs/demo_predictions.json`, uji input manual, 0 warning aset hilang) serta uji startup & health check server Streamlit nyata (`/_stcore/health -> ok`).
- Review & integrasi lokal (Anggota 1): menambahkan `jinja2>=3.1.0` ke `requirements.txt` dan fallback aman pada `metrics_df.style` di `app.py` agar rendering tabel Tab 2 berjalan mulus di lingkungan instalasi bersih, lalu memverifikasi ulang `AppTest` (lulus seluruh 5 preset + input manual).
- Menyusun paket bahan siap pakai untuk Anggota 3–5 di `brain/Report_and_PPT_Kit.md` (dan salinan lokal di `misc/Bahan_Laporan_dan_PPT.md`) berisi narasi pipeline, tabel evaluasi lengkap, interpretasi confusion matrix/feature importance/duplikat/ablasi, kaitan 5 jurnal Q1, rincian peran 5 anggota, dan kerangka 11 slide PPT.
- Menyiapkan 1 paket arsip `misc/Paket_Bahan_Laporan_dan_PPT_Sleep_Disorder.zip` (17,09 MB) dan menyusun dokumen master `brain/konteks project.md` yang merangkum keseluruhan proyek dari awal hingga status terkini.

## 2026-12-21 — Finalisasi Dokumen Laporan Akhir
- Memeriksa draf tim `misc/laporan tes.docx` dan menghasilkan dokumen laporan terstruktur `misc/Laporan_Final_Sleep_Disorder_Classifier.docx` serta `misc/Laporan_Final_Sleep_Disorder_Classifier.pdf` (`14` halaman, A4, Times New Roman, nomor halaman).
- Perbaikan yang diterapkan: menghapus 2 catatan instruksi reviewer AI yang tertinggal, menambahkan **Tabel 4** berisi hasil validasi silang *5-Fold CV* & *Repeated CV 5×5 (Mean ± Std)* terverifikasi dari `outputs/metrics_summary.csv`, menyeragamkan penomoran Bab 1–8 dan Tabel 1–9, memperbaiki rujukan silang (`Subbab 4.3`) serta typo tanda baca, dan mengisi `-` sementara untuk peran Caisar Rabin Subarto (cover & NIM menyusul).
- Memperbarui desain `outputs/pipeline_flowchart.png` di `src/train_and_evaluate.py` menjadi kartu solid tanpa border, lalu menyinkronkan ulang laporan final (`.docx`/`.pdf`) dan paket ZIP tim.

## 2026-12-22 — Pelengkapan Lampiran Laporan Lengkap & Pemeriksaan PPT Canva
- Melengkapi `misc/Laporan lengkap.docx` (berisi Cover PNUP Kelompok 4 Kelas 3B + NIM, Daftar Isi/Gambar/Tabel, dan isi laporan) serta mengekspor `misc/Laporan lengkap.pdf` (`24` halaman tanpa halaman kosong):
  - Memperbaiki halaman kosong pada halaman 2 dan 6, menambahkan heading `DAFTAR GAMBAR`, mengganti `Gambar 2` menjadi `outputs/pipeline_flowchart.png` (desain kartu solid tanpa border), dan menyinkronkan ulang nomor halaman Daftar Isi (`i`), Daftar Gambar (`ii`), serta Daftar Tabel (`iii`) lewat Word COM.
  - Mengisi seluruh bagian `F. Lampiran` (`Gambar 8–12` pada halaman `18–20`) dengan screenshot terminal eksekusi autentik (`lampiran_08.png` s.d. `lampiran_10.png` dari pipeline `src.preprocess` & `outputs/`) serta tangkapan layar langsung Web Demo `SLEEP_OS` Tab 1 (`02 // Apnea Risk`, `66.75%`) dan Tab 2 (`93.33%`, `0.9009`, `0.9560`, `91.37%`), sekaligus menghapus 5 kotak placeholder instruksi.
- Menyiapkan salinan aset visual siap pakai untuk PPT di `misc/Aset_PPT_Canva/` (`pipeline_flowchart.png`, `web_tab1_screening_simulator.png`, `web_tab2_model_insights.png`).
- Memeriksa tautan PPT Canva `https://canva.link/5pgetjzh4un6mza` (ID desain `DAHeFJGhbLQ`), awalnya terblokir `permission_denied`, kemudian berhasil diakses setelah izin dibuka.
- Menyelesaikan & menyimpan permanen (`commit` transaksi `5187546899628746985`) perbaikan pada seluruh 14 slide presentasi Canva **`Sleep Disorder Classifier`** (`DAHeFJGhbLQ`):
  - Mengganti watermark template `THYNK UNLIMITED` menjadi `KELOMPOK 4 • KELAS 3B` di Slide 1–14.
  - Slide 2: `Members of our Group` → `Anggota Kelompok`; Slide 3: perataan kiri paragraf; Slide 4: perbaikan spasi ganda `Rujukan 5 Jurnal`; Slide 7: hapus titik berlebih; Slide 9: `TEKANAN DARAH` → `Tekanan Darah`.
  - Slide 5: memperbaiki duplikasi angka ke-3 menjadi `132 profil fitur unik (hasil audit duplikat)`.
  - Slide 6: mengganti flowchart lama ber-border dengan `outputs/pipeline_flowchart.png` (desain kartu solid tanpa border) dan merapikan posisi judul sejajar langkah `1–4` tanpa tumpang tindih.
  - Slide 11: menampilkan tangkapan layar penuh berdampingan Web Demo `SLEEP_OS` Tab 1 (`02 // Apnea Risk`, `66.75%`) dan Tab 2 (`MODEL_INSIGHTS.LOG` + flowchart solid).
  - Slide 12: memperbaiki kesalahan salin pada poin `Random Forest terbaik` menjadi `Akurasi uji 93,33%, Macro F1 0,9009, dan Weighted F1 0,9342 pada 75 data uji` serta melebarkan 3 kartu kesimpulan.
- Menyiapkan paket pengumpulan lokal `misc/Pengumpulan_Kelompok_4/` (verifikasi OK untuk seluruh 8 berkas) dan mengunggah seluruh berkas ke Google Drive dosen (`10rZPphawatJ78QyJdZnKrgqZeApNR7Yx`):
  - `Laporan/Kelompok 4/` (`1QvKpml3l8bltq6RvWUjMgRAzj2Vv14ep`): `Laporan_Kelompok 4.pdf`, `Laporan_Kelompok 4.docx`, `PPT_Kelompok 4.pptx`, `PPT_Kelompok 4.pdf`, `Paper_Rujukan_Kelompok 4.zip`.
  - `Program dan Dataset/Kelompok 4/` (`1yL0zE-Xx45xA0mAGhcFz3edMkd5-oDN1`): `Notebook_Kelompok 4.ipynb` (tipe Colab), `Sleep_health_and_lifestyle_dataset.csv`, `Dataset_Kelompok 4.zip`, `Source_Code_Kelompok 4.zip`.
