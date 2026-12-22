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
- [ ] **Slide PPT Canva (`DAHeFJGhbLQ`):** Tunggu izin akses edit Canva / koneksi akun Canva di Plugins Manager (atau ekspor `.pptx` ke `misc/`), lalu sinkronkan flowchart solid terbaru dan lengkapi slide
- [ ] **Seluruh Tim:** Review kesesuaian angka kode–laporan–PPT, uji demo web, dan gladi resik presentasi
