# Prompt & Script Generate Video Edukasi Lengkap: Cara Kerja Pure FastText Subword Embedding (Sentimen MBG)

> **Cara Pakai di Claude:**  
> Salin seluruh isi dokumen `.md` ini (atau unggah file ini langsung) ke **Claude (Sonnet / Opus)**.  
> - Jika ingin **animasi video interaktif yang langsung berputar di layar Claude (Artifacts)**, gunakan **Pilihan A** di bagian bawah.  
> - Jika ingin **video `.mp4` resolusi 1080p**, gunakan **Pilihan B** (Python Manim Community `manim -pqh`).

---

## PROMPT UTAMA UNTUK CLAUDE

```markdown
Kamu adalah **Motion Designer & ML Educator** bergaya **3Blue1Brown** dipadukan dengan **Apple Keynote**.
Buatkan video animasi penjelasan edukatif yang **SANGAT LENGKAP, JELAS, VISUAL, HALUS, dan MUDAH DIPAHAMI** (bahkan untuk orang yang baru belajar Machine Learning) tentang cara kerja **Pure FastText Subword Embedding** di proyek **Dashboard Analisis Sentimen Opini Publik Program Makan Bergizi Gratis (MBG) — Kelompok 14**.

### Pilihan Output Kode (Pilih sesuai lingkungan):
1. **Claude Artifacts (Web):** Buat **Interactive Animated Video Player** satu file (React / HTML5 Canvas + SVG motion 60fps) lengkap dengan tombol Play/Pause, Next/Prev, Timeline Scrubber per Scene (Scene 1–9), Speed Control (`0.75x / 1x / 1.25x`), Toggle Subtitle Bahasa Indonesia sinkron di bagian bawah, dan keyboard shortcut (`Space`, `←`, `→`).
2. **Manim Python (1080p `.mp4`):** Buat script `manim` lengkap resolusi 1920x1080 menggunakan `Text()` standar (tanpa ketergantungan LaTeX/MiKTeX) dengan transisi `FadeOut` bersih agar bebas teks bertumpuk (`VGroup.arrange`, `buff` aman).

### Aturan Visual Wajib:
- **Palet Warna (Selaras Tema Ocean-Blue Proyek):**
  - Latar belakang: `#0B1526` (dark navy turunan `#1B365D`).
  - Kartu kaca (*glass panel*): `#12233E` dengan border tipis `rgba(160, 224, 239, 0.22)`.
  - Aksen utama FastText & Vektor: Ocean Blue `#005A9C`, Sky Cyan `#60C1E5`, Ice Aqua `#A0E0EF`.
  - Sorotan Subword / Skip-Gram: Amber `#F59E0B`.
  - Warna Semantik Peta Makna: **Positif** `#2B8A78` / `#34D399`, **Netral** `#60C1E5`, **Negatif** `#F43F5E`.
- **Layout 3 Zona Anti-Tumpuk (*Zero Overlapping Labels*):**
  - **Zona Atas (`12%`):** Judul Scene + Stepper Progress (Scene 1–9).
  - **Zona Tengah (`68%`):** Area animasi utama (teks mentah, pemecahan n-gram huruf, sliding window Skip-Gram, peta 2D scatter kata, matriks bobot `(18.642 × 128)`, dan aliran tensor `(80 × 128)` ke BiLSTM).
  - **Zona Bawah (`20%`):** Subtitle Bahasa Indonesia (maksimal 2–3 baris) + kontrol pemutar.
- **Gunakan SEMUA angka faktual proyek di bawah secara eksak (jangan mengarang angka lain).**

---

## FAKTA & ANGKA EKSAK PROYEK (WAJIB AKURAT)
- **Judul Proyek:** Dashboard Analisis Sentimen Opini Publik Program Makan Bergizi Gratis (MBG) — Kelompok 14 (Bayu Mutawakkil · Muhammad Habib · Ghezy Pramudinata Briliantama).
- **Dataset Bersih:** `11.531` komentar unik (YouTube + X/Twitter), dibagi Stratified `80:10:10`:
  - **Data Latih (`X_train`):** **`9.224` kalimat** *(HANYA ini yang dipakai melatih Tokenizer & FastText — **0% Data Leakage**!)*.
  - **Data Validasi (`X_val`):** `1.153` kalimat.
  - **Data Uji (`X_test` / Blind Test):** `1.154` kalimat.
- **Preprocessing Netral (`ml/text_preprocessing.py` — 0% Kamus Sentimen):**
  - Hapus URL/mention/emoji → ubah ke huruf kecil → normalisasi slang (`bgt` → `banget`, `gak` → `tidak`) → ikat negasi sintaktis (`tidak layak` → `tidak_layak`).
  - `Tokenizer(num_words=30000, oov_token="<OOV>")` di-`fit` **hanya pada `X_train`** → menghasilkan **`18.642` kata unik aktual**.
  - Panjang kalimat diseragamkan dengan `pad_sequences(maxlen=80, padding='post', truncating='post')`.
- **Konfigurasi Pure FastText Subword (`class Config` & `build_fasttext_embedding_matrix()` di `ml/script.py`):**
  - Library: **Gensim (`gensim.models.FastText`)**
  - `embedding_dim = 128` (128 sumbu koordinat makna per kata)
  - `ft_window = 5` (jendela konteks 5 kata kiri + 5 kata kanan)
  - `ft_min_count = 1` (seluruh kata di `X_train`, termasuk slang & typo yang muncul 1×, tetap dipelajari)
  - `ft_sg = 1` (**Skip-Gram**, lebih tajam untuk kata langka dibanding CBOW `0`)
  - `ft_min_n = 3`, `ft_max_n = 6` (potongan karakter *subword n-gram* sepanjang 3 sampai 6 huruf)
  - `ft_workers = 4`, `ft_epochs = 15`, `seed = 42`
- **Matriks Bobot & Estafet ke BiLSTM (`build_bilstm_model()` di `ml/script.py`):**
  - Ukuran Matriks FastText: **`(18.642 × 128)` = `2.386.176` bobot** (`~89%` dari total `2.682.371` parameter model!).
  - Disalin ke `Embedding(input_dim=18642, output_dim=128, weights=[embedding_matrix], trainable=True)`.
  - Input 1 komentar `(80,)` → Output `Embedding` **`(80, 128)`** → `SpatialDropout1D(0.20)` → `Bidirectional(LSTM(128))` `(80, 256)` → `Dual Global Pooling` `(512,)` → `Dense(64, ReLU)` → `Dropout(0.30)` → `Softmax(3)`.
  - **`trainable=True`:** Bobot awal FastText ikut diperbarui (*fine-tuning*) oleh *backpropagation* BiLSTM.
- **Bukti Keunggulan pada `1.154` Blind Test Set (Split Identik):**
  - `TF-IDF + Logistic Regression`: Test Accuracy **`75,13%`** | Macro F1 **`73,96%`** | F1 Netral **`65,94%`**
  - `TF-IDF + Linear SVM`: Test Accuracy **`77,04%`** | Macro F1 **`75,43%`** | F1 Netral **`66,93%`**
  - **`Pure FastText + BiLSTM` (Model Kita):** Test Accuracy **`82,41%`** (`951/1.154` benar) | Macro F1 **`82,17%`** | F1 Netral **`81,09%`** (**`+14,16%`** di atas SVM!).

---

## STORYBOARD & NASKAH NARASI VIDEO LENGKAP (9 SCENE — DURASI ~5 MENIT)

### SCENE 1 (0:00 – 0:25) — Masalah Dasar: Komputer Buta Huruf & Bahaya Nomor Urut Acak
- **Visual & Animasi:**
  - Muncul komentar riil dari dataset MBG: `"Ayamnya basi bau bgt, gak layak makan!"`.
  - Komputer mencoba memberi nomor ID biasa (*integer encoding*): `basi = 42`, `bau = 918`, `bergizi = 43`.
  - Muncul ikon tanda tanya besar (`❓`): secara angka, `42` malah jauh lebih dekat ke `43` (`bergizi`) daripada `918` (`bau`) — padahal maknanya berlawanan 180 derajat!
  - Judul besar muncul: **"Cara Kerja Pure FastText Subword Embedding"** — *Jembatan Cerdas dari Teks Medsos ke Jaringan Saraf BiLSTM*.
- **Narasi / Subtitle:**
  > "Komputer tidak bisa membaca huruf seperti manusia—ia hanya bisa menghitung angka. Masalahnya, jika kata hanya diberi nomor urut acak seperti 'basi' bernomor 42 dan 'bau' bernomor 918, komputer tidak tahu bahwa keduanya bermakna mirip. Di sinilah **Pure FastText Subword Embedding** bekerja sebagai penerjemah makna kata di proyek sentimen MBG ini."

---

### SCENE 2 (0:25 – 0:55) — Tahap Persiapan: Pencucian Netral & Kamus `X_train` (Bebas Leakage)
- **Visual & Animasi:**
  - Animasi alur preprocessing pada komentar `"Ayamnya bau bgt gak layak 😭 @prabowo"`:
    - Mention `@prabowo` & emoji `😭` terhapus → huruf kecil → `bgt` jadi `banget`, `gak` jadi `tidak` → **`tidak`** + **`layak`** diikat garis biru menjadi satu token utuh **`tidak_layak`**.
  - Kotak pemisah data `80:10:10` menyala: `Tokenizer` dan `FastText` **HANYA** terhubung ke **`X_train` (`9.224` kalimat)** — menghasilkan **`18.642` kata unik** (`vocab_size` maks `30.000`), sementara `Val (1.153)` dan `Test (1.154)` dikunci gembok agar tidak bocor.
  - Deretan token lalu diseragamkan panjangnya menjadi **`max_len = 80`** (kosong di belakang diisi *padding* `0`).
- **Narasi / Subtitle:**
  > "Sebelum masuk ke FastText, teks dicuci secara netral tanpa kamus sentimen, singkatan dibakukan, dan kata penyangkalan diikat utuh menjadi 'tidak_layak'. Penting dicatat: Tokenizer dan FastText hanya dilatih pada **9.224 kalimat data latih** agar terbebas total dari kebocoran data, membentuk kamus 18.642 kata unik dengan panjang seragam 80 token."

---

### SCENE 3 (0:55 – 1:35) — Apa Itu Word Embedding? (Analogi Peta 128 Koordinat Makna)
- **Visual & Animasi:**
  - Satu kata **`basi`** memekarkan diri menjadi baris 128 kotak angka desimal: `[-0.42, +0.78, +0.15, -0.63, ..., +0.29]` dengan label **`embedding_dim = 128`**.
  - Zoom-out berubah menjadi **"Peta Kota Makna" (proyeksi 2D dari ruang 128 dimensi)**:
    - **Zona Hijau (Positif):** `bergizi`, `sehat`, `enak`, `membantu`, `stunting` saling merapat.
    - **Zona Merah (Negatif):** `basi`, `bau`, `keracunan`, `korupsi`, `tidak_layak` saling merapat.
    - **Zona Biru (Netral/Info):** `jadwal`, `sekolah`, `porsi`, `menu`, `anggaran` berkumpul di tengah.
  - Garis ukur menyala antara `basi` ↔ `bau` bertuliskan **`Jarak Dekat = Makna Serupa (Cosine Similarity Tinggi)`**.
- **Narasi / Subtitle:**
  > "Lalu apa itu **Word Embedding**? Bayangkan sebuah peta raksasa dengan **128 sumbu koordinat**. Setiap kata diwakili oleh 128 angka koordinat makna, bukan satu nomor tunggal. Di peta ini, kata-kata yang sering dipakai dalam situasi serupa—seperti 'basi', 'bau', dan 'keracunan'—otomatis tinggal bertetangga di zona yang sama."

---

### SCENE 4 (1:35 – 2:10) — Adu Kuat: Kenapa TF-IDF & Word2Vec Biasa Gagal di Bahasa Medsos?
- **Visual & Animasi:**
  - Layar terbelah 2 (*Side-by-Side*):
    - **Kiri (TF-IDF & Word2Vec Biasa — Level Kata Utuh):** Komentar medsos masuk: `"program mbg brgizi bgt, awas korupsii & keracunann"`. Kata **`brgizi`**, **`korupsii`**, dan **`keracunann`** menabrak palang merah **`❌ OOV (Out-of-Vocabulary)`** — berubah jadi angka nol kosong karena satu huruf saja meleset dari kamus!
    - **Kanan (FastText Subword — Level Potongan Huruf):** Ketiga kata *typo* itu langsung tembus masuk gerbang cahaya biru-emas dengan lencana **`✓ Tetap Dikenali!`**.
- **Narasi / Subtitle:**
  > "Komentar warganet Indonesia di YouTube dan X penuh salah ketik dan huruf dipanjangkan seperti 'brgizi', 'korupsii', atau 'keracunann'. Metode lama seperti TF-IDF dan Word2Vec melihat kata sebagai satu blok utuh, sehingga satu huruf meleset saja langsung dianggap asing atau *Out-of-Vocabulary*. FastText mengatasi kelemahan fatal ini dengan memecah struktur hurufnya."

---

### SCENE 5 (2:10 – 2:55) — Jurus 1 FastText: *Subword Character N-Gram* (`min_n=3`, `max_n=6`)
- **Visual & Animasi (Zoom-In Mekanisme Inti):**
  - Dua kata muncul sejajar: kata baku **`<bergizi>`** dan kata *typo* **`<brgizi>`** (penanda `<` dan `>` menandai batas awal & akhir kata).
  - Animasi pisau laser biru memecah keduanya menjadi kepingan *puzzle* **3 sampai 6 huruf**:
    - `<bergizi>` → `<be`, `ber`, `erg`, `rgi`, **`giz`**, **`izi`**, **`gizi`**, **`rgiz`**, **`izi>`**
    - `<brgizi>` → `<br`, `brg`, `rgi`, **`giz`**, **`izi`**, **`gizi`**, **`rgiz`**, **`izi>`**
  - Semua kepingan yang **identik** (`rgi`, `giz`, `izi`, `gizi`, `rgiz`, `izi>`) langsung menyala **Amber Emas** dan tersambung!
  - Animasi rumus visual sederhana di bawah:  
    `Vektor("<brgizi>") = Rata-rata( Vektor(rgi) + Vektor(giz) + Vektor(izi) + Vektor(gizi) + ... )`
  - Titik **`brgizi`** melesat di Peta Makna dan mendarat tepat di sebelah **`bergizi`**!
- **Narasi / Subtitle:**
  > "Inilah jurus pertama FastText: **Subword Character N-Gram sepanjang 3 hingga 6 huruf**. Setiap kata dibungkus tanda awal-akhir lalu dipecah menjadi potongan suku huruf. Karena 'bergizi' dan 'brgizi' berbagi banyak potongan huruf yang sama seperti 'rgi', 'giz', 'izi', dan 'gizi', hasil penjumlahan vektor potongan hurufnya menempatkan kata typo tersebut tepat di samping kata aslinya!"

---

### SCENE 6 (2:55 – 3:35) — Jurus 2 FastText: *Skip-Gram (`ft_sg=1`)* & *Sliding Window (`window=5`)*
- **Visual & Animasi:**
  - Tampilkan 2 kalimat nyata dari `X_train`:
    - Kalimat A: `"menu ayam sekolah kemarin [ BASI ] tidak_layak dimakan"`
    - Kalimat B: `"menu ayam sekolah kemarin [ BAU ] tidak_layak dimakan"`
  - Kotak fokus kuning menyorot kata pusat **`BASI`**, sementara jendela transparan **`ft_window = 5`** merentang 5 kata ke kiri dan 5 kata ke kanan.
  - Panah cahaya memancar dari **`BASI`** menebak tetangganya (`ayam`, `sekolah`, `tidak_layak`, `dimakan`) — label menyala: **Skip-Gram (`ft_sg = 1`)**.
  - Karena **`BAU`** juga memancarkan panah ke tetangga yang persis sama, kedua titik (`basi` & `bau`) saling tertarik mendekat di ruang 128 dimensi!
  - Indikator putaran **`ft_epochs = 15`** + **`ft_min_count = 1`** berputar mulus; kotak info kecil menjelaskan: *"Mode Skip-Gram (`sg=1`) dipilih dibanding CBOW (`sg=0`) karena jauh lebih akurat mempelajari kata langka & slang medsos."*
- **Narasi / Subtitle:**
  > "Jurus kedua adalah **Skip-Gram** dengan jendela **5 kata kiri dan kanan**. Selama **15 putaran** membaca data latih, FastText mengambil satu kata pusat lalu berlatih menebak kata-kata tetangganya. Karena kata 'basi' dan 'bau' sering dikelilingi tetangga yang sama seperti 'ayam' dan 'tidak_layak', keduanya otomatis ditarik berdekatan di peta 128 dimensi. Mode Skip-Gram kami pilih karena jauh lebih tajam bagi kata langka dan bahasa gaul."

---

### SCENE 7 (3:35 – 4:15) — Kenapa Disebut "PURE" FastText & Estafet ke BiLSTM (`trainable=True`)
- **Visual & Animasi (2 Bagian Rapi):**
  - **Bagian Kiri (Konsep "PURE"):** Gerbang batas tegas memisahkan `ml/label_dataset.py` (Kamus berhenti di sini `⛔`) dari `ml/script.py` (**Pure FastText**). Matriks besar **`18.642 kata × 128 dimensi = 2.386.176 bobot`** menyala biru murni: *"0% Suntikan Skor Kamus — 100% Belajar Mandiri dari Pola Teks!"*
  - **Bagian Kanan (Estafet Gensim → Keras Embedding → BiLSTM):**
    - Matriks `(18.642 × 128)` dari **Gensim** meluncur masuk ke blok **`Keras Embedding Layer`**.
    - 1 kalimat input `(80 token)` langsung diubah menjadi balok matriks **`(80 × 128)`** → melewati `SpatialDropout1D (0,20)` → masuk ke **Bidirectional LSTM**.
    - Saklar **`trainable = True`** menyala hijau: panah balik *Backpropagation* dari BiLSTM terlihat menggeser titik-titik kata sedikit lebih tajam (*fine-tuning*) agar pemisahan sentimen MBG makin presisi!
- **Narasi / Subtitle:**
  > "Kami menyebutnya **Pure FastText** karena seluruh 2,38 juta bobot matriksnya dipelajari murni dari pola korpus tanpa suntikan skor kamus apa pun. Matriks dari Gensim ini lalu disalin ke lapisan **Embedding** Keras untuk mengubah tiap kalimat 80 token menjadi matriks **80 kali 128 fitur** bagi BiLSTM. Dengan **`trainable=True`**, posisi vektor kata ikut disempurnakan selama *backpropagation* agar makin peka pada sentimen MBG."

---

### SCENE 8 (4:15 – 4:45) — Bukti Dampak Nyata: FastText + BiLSTM Mengungguli Baseline TF-IDF
- **Visual & Animasi:**
  - Grafik batang perbandingan adil pada **`1.154` Blind Test Set** yang persis sama:
    - `TF-IDF + Logistic Regression`: Acc **`75,13%`** | F1 Netral **`65,94%`**
    - `TF-IDF + Linear SVM`: Acc **`77,04%`** | F1 Netral **`66,93%`**
    - **`Pure FastText + BiLSTM` (Model Kita):** Acc **`82,41%`** | Macro F1 **`82,17%`** | F1 Netral **`81,09%`** (muncul lencana sorotan hijau: **`+14,16%` di Kelas Netral!**).
- **Narasi / Subtitle:**
  > "Hasilnya terbukti nyata pada 1.154 soal ujian buta: kolaborasi **Pure FastText Subword dan BiLSTM** meraih **82,41 persen akurasi** dan **82,17 persen Macro F1**—unggul lebih dari 5 persen di atas SVM dan 7 persen di atas Logistic Regression, bahkan mendongkrak F1 kelas minoritas Netral hingga **14,16 persen**!"

---

### SCENE 9 (4:45 – 5:10) — Penutup: Ringkasan 1 Layar Konfigurasi FastText
- **Visual & Animasi:**
  - Kartu ringkasan 6 *hyperparameter* FastText di `class Config` (`embedding_dim=128`, `ft_sg=1`, `ft_window=5`, `ft_min_n=3`, `ft_max_n=6`, `ft_min_count=1`, `ft_epochs=15`) + diagram alir mini:  
    `Teks Medsos (Typo/Slang)` → `Subword 3–6 Huruf` → `Skip-Gram 128D` → `Embedding (80×128, trainable=True)` → `BiLSTM + Dual Pooling` → `Dashboard Sentimen MBG`.
- **Narasi / Subtitle:**
  > "Mulai dari pemecahan subword 3 hingga 6 huruf yang tahan typo, pelatihan Skip-Gram murni pada 9.224 data latih, hingga fine-tuning di lapisan Embedding Keras—**Pure FastText** menjadi fondasi utama yang membuat Dashboard Analisis Sentimen MBG memahami suara publik Indonesia secara akurat dan objektif. Terima kasih!"
```

---

## PERINTAH SIAP COPY-PASTE KE CLAUDE

### Pilihan A — Di Website `claude.ai` (Langsung Jadi Pemutar Video Edukasi Interaktif 9 Scene):
```text
Baca file Prompt_Claude_Video_Khusus_FastText.md yang saya lampirkan secara menyeluruh, lalu buatkan Interactive Animated Video Player dalam 1 file React Artifact (HTML5 Canvas / SVG motion 60fps) bergaya 3Blue1Brown + Apple Keynote untuk seluruh 9 Scene (Scene 1 sampai Scene 9) sesuai storyboard dan angka eksak di dalamnya.

Pastikan menyertakan:
1. Header tetap dengan Stepper Progress 9 Scene yang bisa diklik untuk lompat antar bagian.
2. Animasi visual yang jernih dan mengalir di setiap scene: masalah ID acak (basi=42 vs bau=918), cuci netral & ikat negasi (tidak_layak), Peta 128 Dimensi Makna (proyeksi 2D), perbandingan TF-IDF/Word2Vec (OOV) vs FastText, pemecahan puzzle subword 3-6 huruf (<bergizi> vs <brgizi>), sliding window Skip-Gram (window=5), gerbang Pure FastText (2.386.176 bobot tanpa kamus), estafet matriks (80x128) ke BiLSTM dengan saklar trainable=True, serta grafik perbandingan akurasi 82,41% vs SVM 77,04% & LR 75,13%.
3. Footer tetap berisi subtitle Bahasa Indonesia yang jelas + tombol Play/Pause, Prev/Next, Progress Scrubber, Speed Control (0.75x/1x/1.25x), Toggle Subtitle, dan shortcut keyboard (Space, Panah Kiri, Panah Kanan).
4. Tata letak 3 zona anti-overlap (tidak boleh ada teks atau elemen yang bertumpuk).
```

### Pilihan B — Jika Ingin Dirender Menjadi File Video `.mp4` 1080p (Manim Python):
```text
Baca file Prompt_Claude_Video_Khusus_FastText.md yang saya lampirkan, lalu buatkan script Python Manim Community (video_khusus_fasttext_mbg.py) resolusi 1920x1080 menggunakan Text() standar (tanpa ketergantungan LaTeX/MiKTeX) yang menganimasikan seluruh 9 Scene cara kerja Pure FastText Subword Embedding sesuai seluruh angka faktual yang terkunci, dengan transisi FadeOut bersih dan jarak elemen yang lega tanpa teks bertumpuk.
```
