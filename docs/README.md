# Struktur Dokumentasi Proyek (`docs/`)

- **[`Konteks_Lengkap_Proyek_Sentimen_MBG.html`](./Konteks_Lengkap_Proyek_Sentimen_MBG.html)** — **Dokumen Master Interaktif (HTML)** berisi konteks proyek menyeluruh dari Bab 1 s.d. Bab 8 (Latar Belakang, Tujuan & Manfaat, Rekayasa Data & Aturan Pelabelan, Split Data/Tokenizer/Pure FastText, Arsitektur BiLSTM & Hyperparameter, Evaluasi & Baseline, Implementasi Full-Stack, serta 20 Q&A Sidang lengkap dengan fitur pencarian instan).

Folder ini disusun rapi menjadi **6 kategori** agar laporan Word, diagram alur, video interaktif HTML, skrip prompt, notebook Colab, dan arsip lama mudah ditemukan:

## 1. [`laporan/`](./laporan/) — Dokumen Utama (.docx)
- **[`Laporan_Komprehensif_Dashboard_Sentimen_MBG.docx`](./laporan/Laporan_Komprehensif_Dashboard_Sentimen_MBG.docx)**  
  Laporan akademik utama proyek (latar belakang, metodologi, perbandingan *baseline* LR & SVM, hasil evaluasi model **Test Accuracy 82,41% / Macro F1 82,17%**, glosarium, keterbatasan sistem, serta 14 Q&A sidang dosen).
- **[`Panduan_Lengkap_Tahapan_Pipeline_Sentimen_MBG.docx`](./laporan/Panduan_Lengkap_Tahapan_Pipeline_Sentimen_MBG.docx)**  
  Modul pembelajaran mandiri & bedah kode lengkap dari **Tahap 0** s.d. **Tahap 3** beserta diagram alur fungsi, simulasi nyata komentar, dan *cheat sheet* presentasi.
- **[`Naskah_Naratif_Presentasi_Sentimen_MBG.docx`](./laporan/Naskah_Naratif_Presentasi_Sentimen_MBG.docx)**  
  Naskah naratif mengalir khusus persiapan presentasi (6 babak: Permasalahan, Tujuan, Solusi, Metode ML, Hasil Evaluasi, serta Manfaat & Dampak Nyata, dilengkapi *Speaker Cue*).
- **[`Panduan_Hyperparameter_Model_Sentimen_MBG.docx`](./laporan/Panduan_Hyperparameter_Model_Sentimen_MBG.docx)**  
  Panduan ringkas & tabel analisis sensitivitas seluruh *hyperparameter* model (FastText Subword, Arsitektur BiLSTM + Dual Pooling, Optimizer & Callbacks) beserta dampak perubahan (*underfitting* vs *overfitting*).

## 2. [`diagram/`](./diagram/) — Visualisasi & Bagan Alur (.png)
- **[`visualisasi_pipeline_proyek_utuh.png`](./diagram/visualisasi_pipeline_proyek_utuh.png)** — Infografis gambaran besar keseluruhan proyek dari hulu ke hilir (**Tahap 0** s.d. **Tahap 3**).
- **[`visualisasi_tahapan_label_dataset.png`](./diagram/visualisasi_tahapan_label_dataset.png)** — Infografis tahapan transformasi data di `ml/label_dataset.py` (`TAHAP 1A` s.d. `TAHAP 1F`).
- **[`alur_fungsi_label_dataset.png`](./diagram/alur_fungsi_label_dataset.png)** — Diagram urutan eksekusi & korelasi pemanggilan antar-fungsi di `ml/label_dataset.py` (`STEP 1` s.d. `STEP 6`).
- **[`alur_training_script_utama.png`](./diagram/alur_training_script_utama.png)** — Diagram alur fungsi & proses training model Pure FastText + BiLSTM di `ml/script.py` (`STEP 1` s.d. `STEP 6`).
- **[`visualisasi_konsep_fasttext_embedding.png`](./diagram/visualisasi_konsep_fasttext_embedding.png)** — Perbandingan visual *Graph* vs *Clustering* vs *Word Embedding* beserta peta proyeksi PCA 2D asli dari bobot `model_sentimen_mbg.keras`.

## 3. [`video_interaktif/`](./video_interaktif/) — Video & Visualisasi Interaktif (.html)
- **[`Video_FastText_dan_BiLSTM_MBG.html`](./video_interaktif/Video_FastText_dan_BiLSTM_MBG.html)** — Video interaktif alur gabungan Pure FastText & BiLSTM.
- **[`Video_Khusus_Pure_FastText_MBG.html`](./video_interaktif/Video_Khusus_Pure_FastText_MBG.html)** — Video mendalam khusus cara kerja Pure FastText Subword Embedding (`3–6` huruf, *Skip-Gram*, `128` dimensi).
- **[`Video_Jaringan_Saraf_BiLSTM_MBG.html`](./video_interaktif/Video_Jaringan_Saraf_BiLSTM_MBG.html)** — Video visualisasi jaringan saraf internal BiLSTM & Dual Pooling.
- **[`Video_Integrasi_Sistem_Model_MBG.html`](./video_interaktif/Video_Integrasi_Sistem_Model_MBG.html)** — Video arsitektur integrasi Full-Stack (`React ↔ FastAPI ↔ Keras/TensorFlow & SQLite`).
- **[`Video_Evaluasi_Rapor_Model_MBG.html`](./video_interaktif/Video_Evaluasi_Rapor_Model_MBG.html)** — Video interaktif rapor & pembahasan evaluasi model.

## 4. [`prompt_video/`](./prompt_video/) — Skrip Prompt Generator Video Claude (.md)
- **[`Prompt_Claude_Video_Presentasi_Utuh_Proyek.md`](./prompt_video/Prompt_Claude_Video_Presentasi_Utuh_Proyek.md)** — Storyboard presentasi utuh 6 babak / 10 scene (Masalah → Tujuan → Solusi → Metode ML → Evaluasi → Manfaat).
- **[`Prompt_Claude_Video_FastText_BiLSTM.md`](./prompt_video/Prompt_Claude_Video_FastText_BiLSTM.md)** — Storyboard 7 scene alur gabungan FastText + BiLSTM.
- **[`Prompt_Claude_Video_Khusus_FastText.md`](./prompt_video/Prompt_Claude_Video_Khusus_FastText.md)** — Storyboard mendalam 9 scene khusus cara kerja Pure FastText Subword Embedding.
- **[`Prompt_Claude_Video_Khusus_BiLSTM.md`](./prompt_video/Prompt_Claude_Video_Khusus_BiLSTM.md)** — Storyboard 8 scene khusus visualisasi jaringan saraf BiLSTM, Dual Pooling, Dropout, Softmax, dan Backpropagation.
- **[`Prompt_Claude_Video_Integrasi_Sistem_Model.md`](./prompt_video/Prompt_Claude_Video_Integrasi_Sistem_Model.md)** — Storyboard 8 scene integrasi sistem Full-Stack & Model AI.
- **[`Prompt_Claude_Video_Evaluasi_Model.md`](./prompt_video/Prompt_Claude_Video_Evaluasi_Model.md)** — Storyboard 8 scene pembahasan evaluasi model (*Blind Test Set*, *Confusion Matrix*, *Class Weight*, dan perbandingan *baseline*).

## 5. [`colab/`](./colab/) — Notebook & Panduan Google Colab
- **[`Pipeline_Sentimen_MBG_Colab.ipynb`](./colab/Pipeline_Sentimen_MBG_Colab.ipynb)** — Notebook Jupyter/Google Colab end-to-end (23 sel).
- **[`Colab_Pipeline_Sentimen_MBG.md`](./colab/Colab_Pipeline_Sentimen_MBG.md)** — Dokumentasi pendamping eksekusi pipeline di Google Colab.

## 6. [`arsip/`](./arsip/) — Dokumen Riwayat & Progress Report Sebelumnya
- [`Progress_Report_1_ML.pdf`](./arsip/Progress_Report_1_ML.pdf)
- [`Progress_Report_2_ML.pdf`](./arsip/Progress_Report_2_ML.pdf)
- [`Progress_Report_2_ML.md`](./arsip/Progress_Report_2_ML.md)
- [`Laporan_Progress_ML.pdf`](./arsip/Laporan_Progress_ML.pdf)
- [`PRD_Dashboard_Sentimen_MBG.md`](./arsip/PRD_Dashboard_Sentimen_MBG.md)
