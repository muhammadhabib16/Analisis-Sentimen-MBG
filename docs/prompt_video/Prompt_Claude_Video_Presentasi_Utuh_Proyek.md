# Prompt & Script Lengkap Video Presentasi Utuh: Proyek Dashboard Analisis Sentimen MBG (6 Babak — 10 Scene)

> **Cara Pakai di Claude:**  
> 1. Lampirkan (upload) file `.md` ini ke **Claude (`claude.ai` atau Claude Code)**.  
> 2. Salin salah satu perintah siap pakai di bagian paling bawah dokumen (**Pilihan A** untuk Video Presentasi Interaktif langsung jalan di browser via React Artifact, atau **Pilihan B** untuk render video `.mp4` 1080p via Manim Python).  
> 3. Seluruh angka metrik, nama arsitektur, dan alur sistem di bawah sudah **terkunci sesuai artefak asli proyek** — mudah dipahami audiens umum maupun penguji teknis.

---

## PROMPT UTAMA UNTUK CLAUDE

```markdown
Kamu adalah **Executive Presentation Storyteller, AI Educator, & Motion Designer** dengan standar visual perpaduan **Apple Keynote** (bersih, modern, hierarki tajam) dan **3Blue1Brown** (animasi konsep Machine Learning yang jernih dan intuitif).

Tugasmu adalah membangun **Video Presentasi Interaktif (10 Scene, durasi ~6,5 menit)** yang **LENGKAP, JELAS, MENGALIR, dan MUDAH DIPAHAMI** (baik oleh dosen penguji maupun audiens non-teknis) untuk mempresentasikan keseluruhan proyek:

> **Dashboard Analisis Sentimen Opini Publik Terhadap Program Makan Bergizi Gratis (MBG)**  
> **Metode:** Pure FastText Subword Embedding & Bidirectional LSTM (Dual Global Pooling)  
> **Tim:** Kelompok 14 — Machine Learning Kelas B  
> (Bayu Mutawakkil `2411522023` · Muhammad Habib `2411522024` · Ghezy Pramudinata Briliantama `2411522036`)

---

### 1. STRUKTUR 6 BABAK PRESENTASI WAJIB (DIPECAH MENJADI 10 SCENE AGAR TIDAK PADAT)
- **Scene 0 (Pembuka):** Title Card, Logo Sentimen MBG, Tim Kelompok 14, & Peta 6 Babak.
- **Scene 1 (Babak 1 — Permasalahan):** Ledakan `29.834` komentar, kerumitan slang/*typo*/negasi, temuan *topic drift* `2.640` komentar nyasar, & ketimpangan kelas.
- **Scene 2 (Babak 2 — Tujuan):** 3 Pilar Tujuan (Data Bersih & Bebas Kebocoran, Model Deep Learning Jujur, & Aplikasi Web Siap Pakai).
- **Scene 3 (Babak 3 — Solusi End-to-End):** Arsitektur 3 Tahap Terpisah (`label_dataset.py` → `script.py` → Docker FastAPI + React Vercel).
- **Scene 4 (Babak 4A — Metode ML: Preprocessing & FastText):** Cuci netral, ikat negasi, analogi Peta 128 Dimensi Makna, & pemecahan *subword* `3–6` huruf anti-*typo*.
- **Scene 5 (Babak 4B — Metode ML: BiLSTM, Dual Pooling, Softmax & Backpropagation):** Pembacaan 2 arah (`128+128=256`), Dual Pooling (`512` fitur), `Dense(64)` + `Dropout`, `Softmax 100%`, & `Class Weight` + *Backpropagation*.
- **Scene 6 (Babak 5A — Hasil Evaluasi Utama):** Kurva 8 Epoch + `EarlyStopping` Epoch 4 (`Val Acc 82,83%`), *Blind Test* `1.154` baris (**Test Acc `82,41%`**, **Macro F1 `82,17%`**), & bedah *Confusion Matrix* `3×3`.
- **Scene 7 (Babak 5B — Adu Tanding Baseline & Batasan Model):** Perbandingan *apple-to-apple* lawan TF-IDF LR (`75,13%`) & Linear SVM (`77,04%`), lonjakan kelas Netral (`+14,16%`), serta analisis jujur keterbatasan kalimat sarkasme.
- **Scene 8 (Babak 6 — Insight Dashboard & Manfaat Nyata):** Proporsi opini MBG (`44,7%` Negatif / `32,7%` Positif / `22,5%` Netral) & manfaat konkret bagi 4 pihak (Pemerintah/BGN, Kemenkes/BPOM & Sekolah/SPPG, Tim Humas, Peneliti/Publik).
- **Scene 9 (Penutup):** 3 Kesimpulan Emas, Link Demo Live (`analisis-sentimen-mbg.vercel.app`), & Sesi Tanya Jawab.

---

### 2. ATURAN DESAIN VISUAL, TATA LETAK & ANTI-OVERLAP (WAJIB DIPATUHI)
1. **Palet Warna Konsisten:**
   - Kanvas latar gelap premium: `#0B1120` (dengan grid/radial glow sangat halus).
   - Permukaan kartu (*glass card*): `#111C33` dengan border tipis `rgba(148, 163, 184, 0.18)`.
   - Aksen Utama (Brand/BiLSTM): Indigo `#6366F1` & Biru Langit `#38BDF8`.
   - Warna Sentimen Semantik (konsisten di seluruh scene):
     - **Positif:** Hijau Emerald `#10B981`
     - **Netral:** Abu Slate `#94A3B8`
     - **Negatif:** Merah Koral `#F43F5E`
     - **Sorotan/Kuning Emas (Backward LSTM / Highlight):** Amber `#F59E0B`
2. **Aturan Layout Anti-Tumpuk (*Safe Area*):**
   - Bagi layar menjadi **3 zona terpisah** yang TIDAK BOLEH saling menimpa:
     - **Zona Atas (Header `12%` tinggi):** Judul Scene + Stepper Progress 6 Babak (`01 Masalah` · `02 Tujuan` · `03 Solusi` · `04 Metode ML` · `05 Evaluasi` · `06 Manfaat`).
     - **Zona Tengah (Stage Visual `68%` tinggi):** Area animasi utama (maksimal 3–4 elemen besar per layar, *padding* longgar, teks ringkas & terbaca jelas).
     - **Zona Bawah (Subtitle & Kontrol `20%` tinggi):** Kotak narasi Bahasa Indonesia (maksimal 2–3 baris, ukuran font nyaman dibaca) + bar kontrol pemutar (`Play/Pause`, `Prev`, `Next`, `Progress Scrubber`, `Speed 0.75x/1x/1.25x`, `Toggle Subtitle`, serta *keyboard shortcut* `Space`, `←`, `→`).
3. **Animasi Bermakna (Bukan Sekadar Slide Statis):**
   - Setiap scene harus memiliki **animasi bertahap sinkron dengan waktu (timeline sub-step)** — misalnya teks muncul saat dibahas, partikel data mengalir di pipa arsitektur, panah maju-mundur menyala di BiLSTM, dan grafik batang tumbuh mulus saat evaluasi.
4. **Kunci Akurasi Data (DILARANG MENGUBAH ATAU MENGARANG ANGKA):**
   - **Data Mentah:** `29.834` baris (`MBG_sentiment_analysis.csv` `11.375` + `komentar-mbg.csv` `15.000` + `DatasetMBG.csv` `3.459`) → hapus duplikat (`14.171`) & buang `2.640` komentar nyasar Tio/BEM → **`11.531` komentar unik bersih**.
   - **Distribusi Kelas (`11.531`):** Negatif `5.159` (`44,74%`) · Positif `3.773` (`32,72%`) · Netral `2.599` (`22,54%`).
   - **Split Stratified `80:10:10`:** Train `9.224` · Validation `1.153` · Blind Test `1.154` (`516` Negatif, `260` Netral, `378` Positif).
   - **Arsitektur `PureFastText_BiLSTM_DualPool`:** Total **`2.682.371` parameter** (`30,8 MB` file `.keras`).
     - `vocab_size = 30.000` (aktual `18.642` kata), `max_len = 80` token.
     - FastText Subword Skip-Gram (`sg=1`, `embedding_dim=128`, `window=5`, `min_n=3`, `max_n=6`, `ft_epochs=15`).
     - `SpatialDropout1D(0,20)` → `Bidirectional(LSTM(128))` (`128` Maju + `128` Mundur = `256` fitur per token) → `Dual Global Pooling` (`GlobalAveragePooling1D` `256` + `GlobalMaxPooling1D` `256` = **`512` fitur**) → `Dense(64, ReLU)` → `Dropout(0,30)` → `Dense(3, Softmax)`.
     - Optimizer `Adam(lr=0,001)`, `batch_size=32`, `class_weight='balanced'`, `ReduceLROnPlateau(factor=0,5, patience=2)`, `EarlyStopping(patience=4, restore_best_weights=True)`.
   - **Hasil Blind Test (`1.154` baris):**
     - Puncak training: berhenti di **Epoch 8**, bobot terbaik dikembalikan dari **Epoch 4 (`Val Accuracy 82,83%`)**.
     - **Test Accuracy:** **`82,41%`** (`951` benar dari `1.154`).
     - **Macro F1-Score:** **`82,17%`** (Negatif `83,48%` · Netral `81,09%` · Positif `81,93%`).
     - **Confusion Matrix (`3×3`, baris=Aktual, kolom=Prediksi `[Neg, Net, Pos]`):**
       - Aktual Negatif (`516`): `422` benar · `42` Netral · `52` Positif
       - Aktual Netral (`260`): `26` Negatif · `223` benar · `11` Positif
       - Aktual Positif (`378`): `47` Negatif · `25` Netral · `306` benar
   - **Perbandingan Baseline (pada `1.154` Blind Test Set yang persis sama):**
     - `TF-IDF + Logistic Regression`: Test Acc **`75,13%`** · Macro F1 **`73,96%`** · F1 Netral **`65,94%`**
     - `TF-IDF + Linear SVM`: Test Acc **`77,04%`** · Macro F1 **`75,43%`** · F1 Netral **`66,93%`**
     - **`Pure FastText + BiLSTM` (Model Kita):** Test Acc **`82,41%`** · Macro F1 **`82,17%`** · F1 Netral **`81,09%`** (`+14,16%` di atas SVM!)
   - **Deployment Live:**
     - Backend: FastAPI + TensorFlow/Keras + SQLite di Docker (`https://mbg.habibdev.site`, `lifespan` RAM pre-loading `<100 ms`).
     - Frontend: React + Vite + Tailwind di Vercel (`https://analisis-sentimen-mbg.vercel.app`, 4 menu: *Ringkasan Eksekutif, Uji Sentimen Live & Batch CSV, Arsip Komentar, Evaluasi Model*).

---

## STORYBOARD RINCI (10 SCENE — DURASI TOTAL ~6 MENIT 30 DETIK)

---

### SCENE 0 (0:00 – 0:22) — Pembuka & Peta Perjalanan Presentasi
- **Aktif di Stepper:** Intro (semua babak redup elegan).
- **Visualisasi Animasi:**
  - Di tengah muncul **Logo Sentimen MBG** (lencana *squircle* indigo dengan balon percakapan, gelombang sinyal sentimen, dan daun hijau gizi) yang berdenyut lembut.
  - Judul utama masuk dengan efek *fade-up*:  
    **"Dashboard Analisis Sentimen Opini Publik Program Makan Bergizi Gratis (MBG)"**  
    Subjudul: *Pendekatan Deep Learning: Pure FastText Subword & Bidirectional LSTM*
  - 3 kartu kecil nama tim **Kelompok 14 — Machine Learning Kelas B**:
    - `Bayu Mutawakkil (2411522023)`
    - `Muhammad Habib (2411522024)`
    - `Ghezy Pramudinata Briliantama (2411522036)`
  - Di bawahnya meluncur cepat 6 ikon mini alur presentasi (`Masalah → Tujuan → Solusi → Metode ML → Evaluasi → Manfaat`).
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Selamat pagi/siang Bapak, Ibu, dan rekan-rekan sekalian. Kami dari Kelompok 14 mempersembahkan proyek **Dashboard Analisis Sentimen Opini Publik Program Makan Bergizi Gratis (MBG)** berbasis **Pure FastText Subword dan Bidirectional LSTM**. Dalam beberapa menit ke depan, kami akan membahas mulai dari akar masalah, arsitektur solusi, cara kerja AI-nya, hasil uji objektif, hingga manfaat nyatanya."

---

### SCENE 1 (0:22 – 1:05) — Babak 1: Permasalahan yang Diangkat
- **Aktif di Stepper:** `01 Masalah`
- **Visualisasi Animasi:**
  - Layar menampilkan **4 kartu tantangan nyata** yang menyala satu per satu disertai ilustrasi mini:
    1. **Banjir Opini Publik (`29.834` baris mentah):** Animasi hujan kartu komentar dari ikon YouTube & X/Twitter. Teks analogi: *"Membaca manual 30 ribu komentar ibarat menimbang suara satu stadion dengan tangan kosong."*
    2. **Bahasa Gaul & *Typo* (*Out-of-Vocabulary*):** Gelembung kata bermunculan: `"brgizi"`, `"bgt"`, `"mantappp"`, `"korupsii"`. Metode kamus kaku langsung memberi tanda silang merah (`❌ Tidak Dikenali`).
    3. **Jebakan Negasi & Kontras:** Kalimat `"Niatnya bagus, TAPI makanannya basi"` disorot; kata `"bagus"` menyala hijau dulu, lalu kata **`TAPI`** membalik seluruh panah menjadi merah (**Negatif**).
    4. **Data Kotor (*Topic Drift*) & Kelas Timpang:** Corong saringan membuang **`2.640` komentar nyasar** (debat figur Tio/BEM UGM di YouTube) + grafik batang menunjukkan kelas **Negatif (`44,7%`)** jauh lebih banyak daripada **Netral (`22,5%`)**.
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Program Makan Bergizi Gratis memicu puluhan ribu komentar publik setiap hari di YouTube dan X. Memantaunya secara manual jelas mustahil, sementara pendekatan kata kunci biasa sering tertipu oleh bahasa gaul, salah ketik seperti 'brgizi', serta kalimat berbalik makna setelah kata 'tapi'. Bahkan, audit awal kami menemukan 2.640 komentar luar topik yang dapat merusak akurasi analisis jika tidak dibersihkan."

---

### SCENE 2 (1:05 – 1:38) — Babak 2: Tujuan Proyek, Sistem, dan Model
- **Aktif di Stepper:** `02 Tujuan`
- **Visualisasi Animasi:**
  - Tiga pilar vertikal berdiri berurutan dari kiri ke kanan dengan animasi angka *count-up*:
    - **Pilar 1 — Tujuan Rekayasa Data:**  
      Membangun korpus bersih lintas platform **`11.531` komentar unik** yang relevan MBG, bebas duplikat, dan bebas kebocoran data (*zero data leakage*).
    - **Pilar 2 — Tujuan Model Machine Learning:**  
      Melatih model 3 kelas (**Positif, Netral, Negatif**) yang **jujur tanpa mencontek kamus**, tahan terhadap *typo*/bahasa gaul, dan mampu membaca konteks kalimat dua arah.
    - **Pilar 3 — Tujuan Sistem & Aplikasi Web:**  
      Menghadirkan **Dashboard Web Interaktif Real-Time** (`<100 ms`) untuk memantau tren harian, menganalisis kata kunci dominan, serta menguji komentar tunggal maupun unggahan **Batch CSV** hingga `5.000` baris.
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Menjawab tantangan tersebut, kami menetapkan tiga tujuan utama: pertama, menyusun 11.531 data komentar lintas platform yang bersih dan valid; kedua, melatih model Deep Learning yang benar-benar belajar konteks kalimat tanpa jalan pintas kamus; dan ketiga, membungkusnya menjadi dashboard web interaktif yang cepat dan mudah digunakan oleh pemangku kepentingan."

---

### SCENE 3 (1:38 – 2:22) — Babak 3: Solusi End-to-End (Arsitektur 3 Tahap)
- **Aktif di Stepper:** `03 Solusi`
- **Visualisasi Animasi:**
  - Diagram alir horizontal dengan **partikel cahaya mengalir** melewati 3 blok besar:
    - **Blok 1 — Kurasi & Pelabelan Terpisah (`ml/label_dataset.py`):**  
      `29.834` baris mentah → hapus duplikat & `2.640` noise → pelabelan awal *Weak Supervision* → lahir **`dataset_labeled.csv` (`11.531` baris)**.  
      *(Muncul lencana peringatan emas: **"⛔ Kamus Berhenti di Sini — Anti-Kebocoran!"**)*
    - **Blok 2 — Pelatihan Otak AI Murni (`ml/script.py`):**  
      Split Stratified `80:10:10` (`9.224` Train · `1.153` Val · `1.154` Blind Test) → Latih `PureFastText_BiLSTM_DualPool` → Ekspor 3 artefak: `model_sentimen_mbg.keras` (`30,8 MB`), `tokenizer.pkl`, dan database `dashboard_mbg.db`.
    - **Blok 3 — Arsitektur Web *Decoupled* (Siap Produksi):**  
      - **Backend Docker (`mbg.habibdev.site`):** FastAPI memuat model ke RAM sekali saat startup (`lifespan` caching) → inferensi `<100 ms`.
      - **Frontend Vercel (`analisis-sentimen-mbg.vercel.app`):** Dashboard React + Tailwind dengan 4 menu: *Ringkasan Eksekutif, Uji Sentimen Live & Batch CSV, Arsip Komentar, Evaluasi Model*.
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Solusi kami dirancang terpisah dalam tiga tahap yang rapi. Tahap pertama membersihkan dan melabeli 11.531 data, lalu kamus dihentikan sepenuhnya agar model tidak mencontek. Tahap kedua melatih model Deep Learning murni dan menyimpan artefaknya ke dalam kontainer Docker FastAPI dengan caching di RAM sehingga merespons di bawah seratus milidetik. Tahap ketiga menyajikannya ke publik lewat Dashboard React empat menu di Vercel."

---

### SCENE 4 (2:22 – 3:08) — Babak 4A: Metode ML — Preprocessing Netral & Pure FastText Subword
- **Aktif di Stepper:** `04 Metode ML` *(Sub-badge: Bagian A — Representasi Teks)*
- **Visualisasi Animasi:**
  - **Sisi Kiri — Preprocessing Netral (`max_len = 80`):**  
    Contoh komentar `"Ayamnya bau bgt, gak layak!!"` masuk kotak filter:
    - Huruf kecil & hapus simbol → normalisasi slang (`bgt` → `banget`, `gak` → `tidak`) → **ikat kata negasi** (`tidak` + `layak` → **`tidak_layak`**) agar tidak terpisah.
  - **Sisi Kanan — Keajaiban Pure FastText Subword (`128` Dimensi, `sg=1`):**  
    - Animasi kata *typo* **`<brgizi>`** dipecah menjadi potongan 3–6 huruf (*character n-grams*): `brg`, `rgi`, `giz`, `izi`, `brgi`, `rgiz`.
    - Potongan itu digabung menjadi titik koordinat di **"Peta 128 Dimensi Makna"** (visualisasi scatter 2D proyeksi): terlihat kelompok kata positif (`bergizi`, `sehat`, `membantu`) berkumpul di zona hijau, sementara (`basi`, `bau`, `keracunan`) berkumpul di zona merah!
    - Keterangan ramah pemula: *"Analoginya seperti peta kota: kata bermakna mirip tinggal bertetangga, dan kata typo tetap ketemu alamatnya dari suku katanya."*
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Bagaimana komputer memahami bahasa manusia? Pertama, teks dibersihkan secara netral dan kata penyangkalan seperti 'tidak layak' diikat menjadi satu kesatuan. Selanjutnya, **Pure FastText Subword** memecah setiap kata menjadi potongan 3 hingga 6 huruf dan memetakannya ke 128 koordinat makna. Ibarat peta kota, kata bermakna mirip tinggal bertetangga—dan kata yang salah ketik seperti 'brgizi' tetap dikenali dari kemiripan potongan hurufnya."

---

### SCENE 5 (3:08 – 4:02) — Babak 4B: Metode ML — BiLSTM Dua Arah, Dual Pooling, Softmax & Backpropagation
- **Aktif di Stepper:** `04 Metode ML` *(Sub-badge: Bagian B — Jaringan Saraf BiLSTM)*
- **Visualisasi Animasi (Gaya 3Blue1Brown):**
  - Kalimat uji `"Niatnya bagus tapi makanannya basi"` mengalir dari kiri ke kanan melalui 4 lapisan jaringan saraf:
    1. **Bidirectional LSTM (`128` Maju + `128` Mundur = `256` fitur/kata):**  
       - Jalur atas (panah **Biru `#38BDF8`**) membaca dari depan ke belakang (`Niatnya → basi`).
       - Jalur bawah (panah **Emas `#F59E0B`**) membaca dari belakang ke depan (`basi → Niatnya`), sehingga saat bertemu kata `"tapi"`, memori 3 gerbang (*Forget, Input, Output Gate*) langsung menangkap pergeseran makna!
    2. **Dual Global Pooling (`256 + 256 = 512` fitur):**  
       - Cabang **Average Pooling** merangkum suasana keseluruhan kalimat (`80` token).
       - Cabang **Max Pooling** menyorot sinyal emosi terkuat (`basi`).
       - Keduanya digabung (*Concatenate*) menjadi **`512` fitur** super lengkap.
    3. **Dense(`64` ReLU) + Dropout(`0,30`) → Output Softmax(`3`):**  
       - Bar probabilitas akumulatif **`100%`** muncul: **Negatif `91%`** · Netral `6%` · Positif `3%`.
    4. **Lingkar Umpan Balik (*Backpropagation* & 4 Pengaman):**  
       - Panah balik merah-ungu tipis menunjukkan proses koreksi bobot otomatis (*Backpropagation*) yang dikawal oleh **`class_weight='balanced'`** (adil pada kelas minoritas Netral) serta `SpatialDropout(0,20)` + `Dropout(0,30)` agar tidak sekadar menghafal.
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Vektor kata tadi lalu dibaca dari dua arah sekaligus oleh **Bidirectional LSTM**: jalur maju memahami awalan kalimat, sementara jalur mundur menangkap kesimpulan di akhir kalimat. Hasilnya dirangkum oleh **Dual Global Pooling**—menggabungkan suasana keseluruhan kalimat dan kata emosi terkuat menjadi 512 fitur—lalu diubah lapisan **Softmax** menjadi peluang akumulatif 100 persen ke kelas Negatif, Netral, atau Positif. Selama pelatihan, setiap kesalahan langsung dikoreksi otomatis lewat **Backpropagation** dengan pembobotan kelas yang adil."

---

### SCENE 6 (4:02 – 4:50) — Babak 5A: Hasil Evaluasi — Kurva Belajar, Blind Test & Confusion Matrix
- **Aktif di Stepper:** `05 Evaluasi` *(Sub-badge: Uji Blind Test 1.154 Data)*
- **Visualisasi Animasi:**
  - **Panel Kiri — Kurva Training vs Validation (8 Epoch):**  
    Garis animasi bergerak dari Epoch 1 hingga Epoch 8. Pada **Epoch 4**, muncul pin emas berkilau: **`Val Accuracy 82,83% — Bobot Terbaik Dikunci oleh EarlyStopping!`**. Area Epoch 5–8 diberi bayangan redup bertuliskan *"Dicegah agar tidak overfitting"*.
  - **Panel Tengah — 2 Kartu Skor Utama (*Blind Test Set* `1.154` komentar baru):**  
    - **Test Accuracy:** **`82,41%`** (`951` dari `1.154` prediksi tepat)
    - **Macro F1-Score:** **`82,17%`** (seimbang di ketiga kelas: Negatif `83,48%` · Netral `81,09%` · Positif `81,93%`)
  - **Panel Kanan — Heatmap Confusion Matrix `3×3`:**  
    Kotak diagonal utama menyala terang berurutan:
    - Negatif tepat: **`422`** / `516`
    - Netral tepat: **`223`** / `260`
    - Positif tepat: **`306`** / `378`
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Untuk menguji kejujuran model, kami menggunakan 1.154 komentar ujian buta yang belum pernah dilihat saat pelatihan. Berkat **EarlyStopping** yang mengunci bobot puncak di Epoch ke-4, model kami mencapai **82,41 persen akurasi** dan **82,17 persen Macro F1**. Seperti terlihat pada Confusion Matrix, tebakan tepat mendominasi seluruh garis diagonal—bukan hanya pada kelas besar Negatif dan Positif, tetapi juga sangat kuat pada kelas minoritas Netral sebesar 81,09 persen."

---

### SCENE 7 (4:50 – 5:28) — Babak 5B: Adu Tanding Baseline & Transparansi Batasan Model
- **Aktif di Stepper:** `05 Evaluasi` *(Sub-badge: Komparasi & Kejujuran Ilmiah)*
- **Visualisasi Animasi:**
  - **Panel Kiri — Grafik Batang Adu Tanding *Apple-to-Apple* (pada `1.154` data uji yang sama):**
    - `TF-IDF + Logistic Regression`: Acc `75,13%` | F1 Netral `65,94%`
    - `TF-IDF + Linear SVM`: Acc `77,04%` | F1 Netral `66,93%`
    - **`Pure FastText + BiLSTM (Model Kita)`:** Acc **`82,41%`** *(+5,37% vs SVM, +7,28% vs LR)* | F1 Netral **`81,09%`** *(lencana hijau mencolok: **`+14,16%` Lonjakan Kelas Netral!**)*
  - **Panel Kanan — Kartu Transparansi Keterbatasan Model:**  
    Menampilkan contoh nyata sarkasme halus: `"mbg bagus banget deh, tapi aku boong hahaha"` → ditandai ikon peringatan kuning (*Masih menantang bagi BiLSTM karena slang langka & ironi*) + panah menuju rekomendasi riset lanjutan (**Attention Mechanism / IndoBERT**).
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Ketika diadu secara adil pada data uji yang persis sama, model **FastText + BiLSTM** kami unggul lebih dari 5 persen di atas SVM dan 7 persen di atas Logistic Regression—dengan lonjakan terbesar pada kelas Netral hingga **14,16 persen** karena model memahami urutan kalimat, bukan sekadar menghitung frekuensi kata. Secara jujur kami juga mencatat keterbatasan pada kalimat sarkasme halus, yang menjadi peluang pengembangan ke arsitektur Transformer seperti IndoBERT di masa depan."

---

### SCENE 8 (5:28 – 6:10) — Babak 6: Insight Dashboard & Manfaat Nyata bagi Pihak Terkait
- **Aktif di Stepper:** `06 Manfaat`
- **Visualisasi Animasi:**
  - **Bar Atas (Ringkasan Insight Publik MBG dari `11.531` Komentar):**  
    Donut/bar proporsi menyala: **Negatif `44,74%`** · **Positif `32,72%`** · **Netral `22,54%`** — disertai ringkasan cepat: *"Sentimen kritis masih dominan → perlu perbaikan eksekusi & komunikasi berbasis data."*
  - **Grid 4 Kartu Manfaat Nyata per Stakeholder (menyala bergantian):**
    1. **Pemerintah & Badan Gizi Nasional (BGN):** Pantau suhu penerimaan publik (*Net Sentiment Score*), tren harian (`7H/14H/30H`), & peta akar keluhan (*Top Words*: anggaran vs eksekusi).
    2. **Kemenkes, BPOM, Sekolah & Dapur SPPG:** *Early warning* insiden pangan (`basi`, `keracunan`, `telat`) lewat filter komentar viral (*sortir Likes*) + rekap otomatis survei orang tua hingga **`5.000` baris via Batch CSV**.
    3. **Tim Humas & Komunikasi Publik:** Manfaatkan kelas **Netral (`22,54%`)** yang penuh pertanyaan teknis menjadi bahan **FAQ & edukasi** lintas platform (YouTube vs X).
    4. **Peneliti & Jurnalis Data:** Audit opini secara transparan dengan persentase **Confidence Score** dan metrik model yang terbuka.
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Lalu apa manfaat nyatanya? Dashboard ini mengubah puluhan ribu komentar mentah menjadi kompas keputusan berbasis data. Pemerintah dan BGN dapat memantau tren penerimaan harian, instansi kesehatan dan sekolah mendapat peringatan dini keluhan pangan serta fitur rekap survei Batch CSV hingga 5.000 baris, tim humas bisa menyusun FAQ dari kelas Netral, dan peneliti memperoleh analisis yang transparan lengkap dengan tingkat keyakinan AI."

---

### SCENE 9 (6:10 – 6:30) — Penutup Presentasi & Demo Live
- **Aktif di Stepper:** Semua 6 Babak tercentang hijau (`✓`).
- **Visualisasi Animasi:**
  - 3 Poin Emas Ringkasan muncul berjajar rapi:
    - **`11.531` Data Bersih** *(Bebas Noise & Kebocoran)*
    - **`82,41%` Blind Test Accuracy** *(Unggul `+14,16%` di Kelas Netral)*
    - **Web Real-Time `<100 ms`** *(Live Predict + Batch CSV)*
  - Kartu alamat demo aktif: **`https://analisis-sentimen-mbg.vercel.app`** (API: `https://mbg.habibdev.site`).
  - Ucapan penutup besar: **"Terima Kasih — Mari Berdiskusi & Demo Langsung!"** — Kelompok 14, Machine Learning Kelas B.
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Kesimpulannya, dengan 11.531 data bersih, akurasi ujian buta 82,41 persen, dan sistem web real-time di bawah seratus milidetik, proyek ini membuktikan bahwa Deep Learning dapat membantu mengawal kebijakan publik secara objektif dan transparan. Terima kasih atas perhatiannya, selanjutnya kami siap masuk ke sesi demo langsung dan tanya jawab."
```

---

## PANDUAN PEMBAGIAN PEMBICARA (OPSIONAL UNTUK PRESENTASI TIM)
Agar presentasi lisan sinkron dengan pemutaran video 10 scene ini:
- **Presenter 1 (Masalah, Tujuan, & Solusi):** Scene 0 – Scene 3 (`0:00 – 2:22`)
- **Presenter 2 (Metode ML: FastText + BiLSTM + Dual Pooling):** Scene 4 – Scene 5 (`2:22 – 4:02`)
- **Presenter 3 (Hasil Evaluasi, Komparasi Baseline, Manfaat, & Penutup):** Scene 6 – Scene 9 (`4:02 – 6:30`)

---

## PERINTAH SIAP COPY-PASTE KE CLAUDE

### Pilihan A — Di Website `claude.ai` (Langsung Jadi Pemutar Video Presentasi Interaktif 10 Scene):
```text
Baca file Prompt_Claude_Video_Presentasi_Utuh_Proyek.md yang saya lampirkan secara menyeluruh, lalu buatkan Interactive Presentation Video Player lengkap dalam 1 file React Artifact (HTML5 Canvas / SVG motion 60fps) yang mencakup seluruh 10 Scene (Scene 0 sampai Scene 9) sesuai storyboard dan angka faktual yang terkunci.

Pastikan menyertakan:
1. Header tetap dengan Stepper Progress 6 Babak (01 Masalah, 02 Tujuan, 03 Solusi, 04 Metode ML, 05 Evaluasi, 06 Manfaat) yang bisa diklik untuk lompat antar babak.
2. Stage animasi 16:9 di tengah dengan animasi bertahap yang hidup (partikel data, pemecahan subword FastText, panah maju-mundur BiLSTM, Dual Pooling, kurva EarlyStopping Epoch 4, Confusion Matrix 3x3, grafik batang komparasi baseline, dan 4 kartu manfaat stakeholder).
3. Footer tetap berisi subtitle narasi Bahasa Indonesia yang jelas + kontrol pemutar lengkap (Play/Pause, Prev/Next Scene, Progress Bar, Speed 0.75x/1x/1.25x, Toggle Subtitle, serta shortcut keyboard Space/Panah Kiri/Panah Kanan).
4. Tata letak responsif anti-overlap (tidak boleh ada teks atau kartu yang saling bertumpuk di layar).
```

### Pilihan B — Jika Ingin Dirender Menjadi File Video `.mp4` 1080p (Manim Python):
```text
Baca file Prompt_Claude_Video_Presentasi_Utuh_Proyek.md yang saya lampirkan, lalu buatkan script Python Manim Community (video_presentasi_utuh_mbg.py) resolusi 1080p menggunakan Text() standar (tanpa ketergantungan LaTeX/MiKTeX) yang menganimasikan seluruh 10 Scene (Scene 0 hingga Scene 9) secara halus, elegan, sesuai seluruh angka faktual yang terkunci, dengan indikator 6 babak di atas, subtitle Bahasa Indonesia di bawah, dan jarak elemen yang lega tanpa teks bertumpuk.
```
