# Tasks — Sleep Disorder Classifier (Rencana Terbaru)

## Track Core ML (Anggota 1 — Selesai & Siap Serah Terima)
- [x] Buat folder `Project UAS` & struktur dual-repo (`sleep-disorder-classifier` + `sleep-disorder-brain`)
- [x] Muat dataset publik *Sleep Health and Lifestyle Dataset* (hasil pencarian tim/Anggota 3) ke `data/` & bangun pipeline EDA + preprocessing + 5 model (`Logistic Regression`, `Random Forest`, `Gradient Boosting`, `SVM (RBF)`, `MLP Neural Network`)
- [x] Jalankan hyperparameter tuning (`--tune`), Repeated Stratified CV (5×5), audit sensitivitas duplikat (`374` vs `132`), studi ablasi fitur, & simpan seluruh metrik/grafik ke `outputs/`
- [x] Sediakan kontrak inferensi & skema UI web di `src/predict.py` (`predict_patient()`, `get_web_form_schema()`, `run_demo_cases()`)
- [x] Tambahkan `misc/`, `*.docx`, dan `*.zip` ke `.gitignore` Repo 1 agar repository kode tetap profesional

## Track Web Demo, Dokumen, Laporan & PPT (Anggota 2–5)
- [x] **Anggota 3:** Susun Latar Belakang, ringkasan penelitian terdahulu, dan Daftar Pustaka 5 jurnal Q1 (2024–2026) (`misc/latar belakang dan referensi.docx` + `misc/paper gangguan tidur.zip`)
- [x] **Anggota 2:** Buat tampilan Web Demo (Streamlit / Gradio) yang memanggil `src/predict.py` (`predict_patient()` & `get_web_form_schema()`), serta bantu dokumentasi alur sistem/flowchart
- [x] **Anggota 4:** Susun **Hasil Evaluasi dan Pembahasan** lengkap dari `outputs/` (5 model tuned, confusion matrix, feature importance, uji duplikat 374 vs 132, & studi ablasi fitur)
- [x] **Anggota 5:** Halaman Cover (+ NIM 5 anggota: Kelompok 4 Kelas 3B) & kelengkapan `misc/Laporan lengkap.docx` + `misc/Laporan lengkap.pdf` (24 halaman, termasuk Lampiran `Gambar 8–12`, flowchart solid `Gambar 2`, dan sinkronisasi Daftar Isi/Gambar/Tabel)
- [x] **Slide PPT Canva (`DAHeFJGhbLQ`):** Seluruh perbaikan selesai & disimpan permanen (14 slide: hapus watermark `THYNK UNLIMITED`, ganti flowchart solid tanpa border + perapihan layout Slide 6, perbaikan statistik duplikat Slide 5, tampilan ganda Tab 1 & Tab 2 `SLEEP_OS` Slide 11, perbaikan teks kesimpulan Slide 12)
- [x] **Seluruh Tim / Pengumpulan:** Seluruh berkas final Kelompok 4 telah dikumpulkan & diverifikasi di Google Drive (`Laporan/Kelompok 4/` dan `Program dan Dataset/Kelompok 4/`) serta tersimpan lokal di `misc/Pengumpulan_Kelompok_4/`
