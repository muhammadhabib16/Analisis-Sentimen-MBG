# Prompt & Script Generate Video Edukasi: Cara Kerja Pure FastText & BiLSTM (Sentimen MBG)

> **Cara Pakai di Claude:**  
> Salin seluruh isi dokumen `.md` ini (atau unggah file ini langsung) ke **Claude (Sonnet / Opus)**.  
> - Jika ingin **video `.mp4` resolusi tinggi**, minta Claude menghasilkan kode **Python Manim Community (`manim -pqh`)** atau **Remotion**.  
> - Jika ingin **animasi video interaktif yang langsung berputar di layar Claude (Artifacts)**, biarkan opsi HTML5/React Animation Player di bawah aktif.

---

## PROMPT UTAMA UNTUK CLAUDE

```markdown
Kamu adalah Motion Designer & ML Educator bergaya 3Blue1Brown.
Buatkan video animasi penjelasan edukatif yang SANGAT JELAS, HALUS, dan MUDAH DIPAHAMI tentang cara kerja algoritma **Pure FastText Subword Embedding** dan **Bidirectional LSTM (BiLSTM) + Dual Global Pooling** pada proyek **Analisis Sentimen Opini Publik Program Makan Bergizi Gratis (MBG)**.

### Pilihan Output Kode (Pilih sesuai lingkungan):
1. Jika dijalankan di Claude Artifacts (Web): Buat **Interactive Animated Video Player** satu file (React / HTML5 Canvas + SVG motion) lengkap dengan tombol Play/Pause, Timeline Scrubber per Scene (Scene 1–7), Subtitle Bahasa Indonesia sinkron di bagian bawah, dan transisi animasi mulus 60fps.
2. Jika diminta dalam format Manim Python: Buat script `manim` lengkap (`Scene` per bagian atau satu `Scene` utuh) resolusi 1920x1080 (`#0B132B` dark slate background) yang bebas teks bertumpuk (`VGroup.arrange`, `buff` aman).

### Aturan Visual Wajib:
- Gaya visual: Clean, modern, dark academic (`#0F172A` background, `#38BDF8` sky-blue untuk alur maju/FastText, `#F59E0B` amber untuk alur mundur/highlight, `#10B981` hijau untuk Positif, `#94A3B8` slate untuk Netral, `#F43F5E` rose untuk Negatif).
- JANGAN ADA TEKS BERTUMPUK (zero overlapping labels). Gunakan transisi fade-out bersih sebelum mengganti elemen.
- Gunakan SEMUA angka faktual proyek di bawah secara akurat (jangan mengarang angka lain).

---

## FAKTA & ANGKA EKSAK PROYEK (WAJIB AKURAT)
- **Judul Proyek:** Dashboard Analisis Sentimen Opini Publik Program Makan Bergizi Gratis (MBG) — Kelompok 14.
- **Total Dataset Bersih:** `11.531` komentar unik (YouTube + X/Twitter), dibagi Stratified `80:10:10`:
  - Data Latih (`Train`): `9.224` kalimat
  - Data Validasi (`Val`): `1.153` kalimat
  - Data Uji (`Test`): `1.154` kalimat (dikunci rapat di luar training)
- **Preprocessing Netral (`ml/text_preprocessing.py` — 0% Kamus):**
  - Normalisasi slang (`bgt` → `banget`, `gak` → `tidak`) + ikat negasi sintaktis (`tidak layak` → `tidak_layak`).
  - Panjang token diseragamkan `max_len = 80` (`vocab_size = 30.000`).
- **Algoritma 1 — Pure FastText Subword Skip-Gram:**
  - `embedding_dim = 128` sumbu koordinat per kata, `ft_sg = 1` (Skip-Gram), `ft_window = 5`, `ft_min_n = 3`, `ft_max_n = 6`, `ft_epochs = 15`.
- **Algoritma 2 — Arsitektur `PureFastText_BiLSTM_DualPool` (`2.682.371` parameter):**
  1. `InputLayer` `(80,)`
  2. `Embedding FastText` `(80, 128)`, `trainable=True`
  3. `SpatialDropout1D(0.20)`
  4. `Bidirectional(LSTM(128, return_sequences=True))` → `(80, 256)` (`128` maju + `128` mundur)
  5. `Dual Global Pooling`: `GlobalAveragePooling1D` `(256)` + `GlobalMaxPooling1D` `(256)` → `Concatenate` `(512)`
  6. `Dense(64, activation='relu')` + `Dropout(0.30)`
  7. `Dense(3, activation='softmax')` → `[P(Negatif), P(Netral), P(Positif)]`
- **Training & Evaluasi:**
  - Optimizer `Adam (lr = 0.001)`, loss `sparse_categorical_crossentropy`, `class_weight = 'balanced'`.
  - `EarlyStopping (patience=4, restore_best_weights=True)`: berhenti di Epoch 8 & memulihkan bobot puncak **Epoch 4 (`Val Accuracy 82,83%`)**.
  - **Skor Ujian Akhir (`Test Set` 1.154 kalimat):** **Test Accuracy `82,41%`** | **Macro F1 `82,17%`** (mengungguli baseline TF-IDF + Logistic Regression `75,13%` dan TF-IDF + Linear SVM `77,04%`).

---

## STORYBOARD & NASKAH NARASI VIDEO (7 SCENE — DURASI ~3 MENIT)

### SCENE 1 (0:00 – 0:25) — Tantangan Membaca Komentar Medsos Indonesia
- **Visual & Animasi:**
  - Muncul balon komentar riil di layar: `"Parah sih mbg ayamnya bau bgt gak layak makan 😭 @prabowo"` dan `"Niat program MBG bagus, tapi makanannya basi!"`.
  - Highlight merah berkedip pada tantangan bahasa: singkatan (`bgt`, `gak`), salah ketik (`brgizi`, `keracunann`), penyangkalan (`gak layak`), dan pembalik makna di tengah kalimat (`bagus ... TAPI ... basi`).
- **Narasi / Subtitle:**
  > "Bagaimana komputer bisa memahami ribuan komentar masyarakat tentang program Makan Bergizi Gratis yang penuh bahasa gaul, salah ketik, hingga kalimat yang berbalik arah setelah kata 'tapi'? Di proyek ini, kami menggabungkan dua senjata utama Deep Learning: **Pure FastText Subword** dan **Bidirectional LSTM**."

---

### SCENE 2 (0:25 – 0:50) — Pencucian Teks Netral & Tokenisasi (80 Token)
- **Visual & Animasi:**
  - Animasi transformasi teks kata demi kata:
    `"Parah sih mbg ayamnya bau bgt gak layak makan 😭 @prabowo"`
    → emoji `😭` & `@prabowo` menguap hilang
    → `bgt` berubah jadi `banget`, `gak` berubah jadi `tidak`
    → `tidak` dan `layak` menyatu dengan garis pengikat menjadi satu blok utuh `tidak_layak`.
  - Deretan kata berubah menjadi kotak-kotak 80 angka ID `[142, 38, 5, ..., 0, 0]`.
- **Narasi / Subtitle:**
  > "Pertama, komentar dicuci secara netral tanpa kamus sentimen. Singkatan dibakukan, dan kata negasi seperti 'tidak layak' diikat menjadi satu kesatuan 'tidak_layak' agar maknanya tidak terpotong. Kalimat lalu diubah menjadi deretan 80 angka indeks kata."

---

### SCENE 3 (0:50 – 1:35) — Cara Kerja Pure FastText: Jurus Subword & Skip-Gram (128 Dimensi)
- **Visual & Animasi (2 Tahap Jelas):**
  - **Tahap 3A (Jurus Subword 3–6 Huruf):** Kata `<bergizi>` membelah diri secara visual menjadi kepingan puzzle 3–6 huruf: `<be`, `ber`, `erg`, `rgi`, `giz`, `izi`, `zi>`. Di sebelahnya muncul kata typo `<brgizi>` — kepingan `rgi`, `giz`, `izi` menyala hijau karena cocok! Keduanya menunjuk ke vektor makna yang hampir kembar.
  - **Tahap 3B (Jurus Skip-Gram `window=5` & Ruang 128 Sumbu):**
    - Tampilkan 2 kalimat: `"ayam sekolah hari ini [BASI] tidak_layak"` dan `"ayam sekolah hari ini [BAU] tidak_layak"`.
    - Sorot panah dari kata pusat `basi` dan `bau` menebak tetangga kiri-kanannya yang sama (`ayam`, `tidak_layak`).
    - Transisi ke bidang koordinat (mewakili 128 sumbu makna): titik `basi`, `bau`, `keracunan`, `tidak_layak` bergerak saling mendekat di sisi kanan (merah), terpisah jauh dari `bergizi`, `enak`, `membantu` di sisi kiri (hijau), sementara `sekolah`, `jadwal`, `porsi` berkumpul di tengah!
    - Tampilkan vektor angka di samping titik: `basi = [-0.42, +0.78, ..., sumbu ke-128]`.
- **Narasi / Subtitle:**
  > "Komputer tidak membaca huruf, melainkan koordinat angka. Berbeda dari Word2Vec biasa, **FastText** memakai dua jurus. Pertama, **Subword 3 sampai 6 huruf**: kata dipecah menjadi potongan karakter, sehingga kata salah ketik seperti 'brgizi' tetap dikenali mirip 'bergizi'. Kedua, **Skip-Gram**: kata yang sering dikelilingi tetangga kalimat yang sama—seperti 'basi' dan 'bau'—otomatis ditarik ke titik koordinat yang berdekatan di dalam ruang **128 sumbu makna**!"

---

### SCENE 4 (1:35 – 2:15) — Cara Kerja Bidirectional LSTM (Membaca Maju & Mundur)
- **Visual & Animasi:**
  - Deretan kata `"Niat"` → `"MBG"` → `"bagus"` → `"tapi"` → `"makanannya"` → `"basi"` masing-masing membawa pilar 128 angka dari FastText, melewati filter `SpatialDropout1D (20%)`.
  - **Animasi Sel LSTM (Zoom-in singkat):** Tampilkan pipa memori (*Cell State*) dengan 3 gerbang sederhana berlabel jelas: **Forget Gate** (buang info tak penting), **Input Gate** (simpan kata penting), **Output Gate** (teruskan konteks).
  - **Animasi Dua Arah:**
    - Panah **Biru (Forward LSTM — 128 unit)** bergerak dari kiri ke kanan (`Niat` → `basi`).
    - Panah **Amber (Backward LSTM — 128 unit)** bergerak serentak dari kanan ke kiri (`basi` → `Niat`).
    - Di setiap kata, keduanya bergabung menjadi **256 fitur konteks** `(80 × 256)`. Saat menyentuh kata `"tapi"` dan `"basi"`, sinyal hijau di `"bagus"` teredam oleh sinyal merah kuat dari `"basi"`.
- **Narasi / Subtitle:**
  > "Setelah tiap kata punya 128 angka makna, kalimat masuk ke **Bidirectional LSTM**. Lewat tiga gerbang memori—Forget, Input, dan Output—satu jaringan LSTM membaca maju dari awal ke akhir, dan satu lagi membaca mundur dari akhir ke awal menghasilkan 256 fitur per kata. Hasilnya, model tidak tertipu oleh kata 'bagus' di awal kalimat karena ia juga melihat kata 'tapi' dan 'basi' di akhir kalimat!"

---

### SCENE 5 (2:15 – 2:45) — Dual Global Pooling (Average + Max) & Keputusan Softmax
- **Visual & Animasi:**
  - Matriks keluaran BiLSTM `(80 × 256)` bercabang menjadi dua jalur sejajar:
    1. **Jalur Atas — `GlobalAveragePooling1D` (256):** Merata-ratakan seluruh kalimat → menangkap suasana umum (penting untuk kalimat Netral).
    2. **Jalur Bawah — `GlobalMaxPooling1D` (256):** Menyambar puncak gelombang tertinggi (menyala terang pada posisi kata `"basi"`).
  - Kedua jalur menyatu (`Concatenate` → `512 fitur`) → masuk ke `Dense (64, ReLU)` + `Dropout (30%)` → berakhir di `Softmax (3 Kelas)`.
  - Muncul bar persentase bergerak mulus: **Negatif `96,4%`** (hijau/merah tegas), **Netral `2,1%`**, **Positif `1,5%`**.
- **Narasi / Subtitle:**
  > "Agar sinyal kata penting tidak tenggelam oleh angka nol padding, kami menerapkan **Dual Global Pooling**: menggabungkan rata-rata nuansa seluruh kalimat dari *Average Pooling* dengan lonjakan emosi terkuat dari *Max Pooling* menjadi 512 fitur. Lapisan Dense dan Softmax kemudian mengubahnya menjadi peluang tiga kelas yang berjumlah seratus persen."

---

### SCENE 6 (2:45 – 3:05) — Anti-Menghafal (EarlyStopping) & Bukti Skor Evaluasi
- **Visual & Animasi:**
  - Grafik kurva `Train` vs `Validation Accuracy` bergerak dari Epoch 1 (`62,8%`) naik sehat ke puncak **Epoch 4 (`Val Acc 82,83%`)**, lalu saat Epoch 5–8 mulai mendatar, muncul stempel perisai **`EarlyStopping: Restore Epoch 4`**!
  - Di sebelahnya muncul grafik batang perbandingan adil pada `1.154` soal Test Set:
    - TF-IDF + Logistic Regression: `75,13%`
    - TF-IDF + Linear SVM: `77,04%`
    - **Pure FastText + BiLSTM (Model Kita): `82,41%` (Macro F1 `82,17%`)** — menyala paling unggul!
- **Narasi / Subtitle:**
  > "Selama latihan, Dropout dan EarlyStopping menjaga agar model berhenti tepat di puncak Epoch ke-4 sebelum sempat menghafal data latih. Saat diuji pada 1.154 soal baru yang belum pernah dilihat, Pure FastText dan BiLSTM meraih akurasi **82,41%** dengan Macro F1 **82,17%**—mengungguli metode klasik TF-IDF Logistic Regression maupun SVM secara signifikan!"

---

### SCENE 7 (3:05 – 3:20) — Penutup: Ringkasan Pipeline 1 Layar
- **Visual & Animasi:**
  - Diagram alir horizontal bersih menyala berurutan:
    `Komentar Baru` → `Cuci Netral` → `FastText Subword (128d)` → `BiLSTM 2 Arah (256)` → `Dual Pooling (512)` → `Softmax (Negatif / Netral / Positif)` → `Live di Dashboard Web MBG`.
- **Narasi / Subtitle:**
  > "Mulai dari ketahanan terhadap typo lewat FastText Subword, pemahaman konteks dua arah lewat BiLSTM, hingga ringkasan tajam lewat Dual Pooling—seluruh otak AI ini kini siap melayani analisis opini publik secara real-time di Dashboard Sentimen MBG."
```
