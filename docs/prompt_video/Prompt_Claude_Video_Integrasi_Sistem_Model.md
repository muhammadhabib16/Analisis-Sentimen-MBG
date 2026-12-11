# Prompt & Script Generate Video: Integrasi Sistem Full-Stack & Model AI (FastAPI, Docker, SQLite, Keras & React)

> **Cara Pakai di Claude:**  
> Lampirkan file `.md` ini ke **Claude (`claude.ai` atau Claude Code)**, lalu gunakan perintah siap *copy-paste* di bagian paling bawah dokumen untuk menghasilkan **Interactive System Architecture Video Player (React Artifact)** atau **Video `.mp4` 1080p (Manim Python)**.

---

## PROMPT UTAMA UNTUK CLAUDE

```markdown
Kamu adalah System Architecture Visualizer & Motion Designer bergaya **ByteByteGo** dipadukan dengan **3Blue1Brown**.
Tugasmu adalah membuat video animasi edukatif yang SANGAT JELAS, RAPI, dan MUDAH DIPAHAMI untuk menjelaskan **bagaimana model Deep Learning (Pure FastText + BiLSTM) diintegrasikan ke dalam sistem web produksi utuh (Backend FastAPI + Docker + SQLite + Frontend React)** pada proyek **Dashboard Analisis Sentimen Opini Publik Program Makan Bergizi Gratis (MBG)**.

### Aturan Visualisasi Arsitektur Sistem (WAJIB):
1. **Visualisasikan Aliran Paket Data & Komponen Sistem Secara Nyata:**
   - Gambar blok arsitektur modern yang bersih (ikon/kotak Browser React, Cloud Vercel, Tunnel HTTPS JSON, Container Docker, FastAPI Server, blok RAM `ml_state`, Mesin Keras/TensorFlow, dan tabung Database SQLite).
   - Gunakan **animasi titik/kapsul paket data bercahaya** yang bergerak melintasi jalur panah saat menjelaskan *request* HTTP `GET`/`POST` dan *response* JSON!
   - Bedakan dengan tegas antara **Jalur Cepat Baca Analitik (FastAPI ↔ SQLite)** dan **Jalur Inferensi AI Real-Time (FastAPI ↔ Keras/TensorFlow di RAM)**.
2. **Estetika & Tata Letak Anti-Bertumpuk:**
   - Background gelap elegan `#0B1120` (deep slate).
   - Kode warna konsisten: Biru Siber `#38BDF8` (Frontend React & Request HTTP), Hijau Zamrud `#10B981` (FastAPI, Respons 200 OK & Status Normal), Ungu/Indigo `#818CF8` (Keras + TensorFlow Engine di RAM), Oranye Amber `#F59E0B` (Database SQLite & Artefak Disk), Merah Koral `#F43F5E` (Prediksi Sentimen Negatif).
   - DILARANG menumpuk teks di atas garis/kotak lain. Gunakan jarak longgar dan *fade-out* halus antar-scene.
3. **Gunakan Fakta Teknis Eksak Proyek Kami:**
   - **Artefak Penghubung (`artifacts/`):** `model_sentimen_mbg.keras` (`30,8 MB`), `tokenizer.pkl` (`736 KB`), `dashboard_mbg.db` (`4,7 MB`, `11.531` komentar berindeks), `model_metrics.json` (Test Accuracy `82,41%`, Macro F1 `82,17%`).
   - **Modul Pencuci Teks Bersama:** `ml/text_preprocessing.py` (`clean_text()`) di-import bersama saat training (`ml/script.py`) dan saat serving (`backend/app.py`) → menjamin *Zero Training-Serving Skew*.
   - **Backend Production:** `backend/app.py` (FastAPI + Pydantic + Uvicorn `--workers 1`) di dalam container **Docker (`python:3.11-slim` + `requirements-server.txt` tanpa `gensim`/`matplotlib`)**, live di **`https://mbg.habibdev.site`**.
   - **Frontend Production:** `frontend/` (**React 19 + Vite 6 + Tailwind CSS v4 + Recharts**) di-deploy terpisah (*Decoupled*) di **Vercel**, memiliki 4 menu: *Ringkasan*, *Uji Model*, *Arsip Komentar*, *Evaluasi Model*.

---

## STORYBOARD RINCI 8 SCENE + ANIMASI ALIRAN DATA (~4 MENIT)

### SCENE 1 (0:00 – 0:25) — Dari Model di Laptop Menuju Aplikasi Web Siap Pakai
- **Visualisasi:**
  - Di sisi kiri tampak kode Python pelatihan model yang sudah selesai bekerja menghasilkan skor akurasi `82,41%`. Muncul tanda tanya: *"Bagaimana agar masyarakat dan instansi pemerintah bisa langsung menggunakannya lewat browser tanpa perlu mengerti coding?"*
  - Layar bertransformasi membuka peta tiga blok besar yang saling terhubung: **[Pipeline ML Offline]** → **[Backend API Docker]** ↔ **[Website Dashboard React]**.
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Melatih model AI hingga akurat barulah separuh perjalanan. Agar model **Pure FastText dan BiLSTM** benar-benar bermanfaat bagi masyarakat dan instansi pengawas program MBG, kita harus menghubungkannya ke dalam arsitektur web modern yang cepat, ringan, dan siap diakses kapan saja."

---

### SCENE 2 (0:25 – 1:00) — Jembatan Penghubung: Folder `artifacts/` & Pembagian Tugas Library
- **Visualisasi:**
  - Kotak **Tahap 2 (`ml/script.py`)** mengekspor 4 ikon berkas bercahaya masuk ke dalam brankas bernama **`artifacts/`**:
    1. `model_sentimen_mbg.keras` (`30,8 MB` — Otak Jaringan BiLSTM)
    2. `tokenizer.pkl` (`736 KB` — Kamus 30.000 Nomor Kata)
    3. `dashboard_mbg.db` (`4,7 MB` — SQLite 11.531 Komentar)
    4. `model_metrics.json` (`2,1 KB` — Rapor Evaluasi 82,41%)
  - Tampilkan lencana **Gensim** yang melambaikan tangan / berhenti di Tahap 2 (*"Tugas meracik 128 angka FastText selesai — sudah tersimpan di dalam file `.keras`!"*), sementara **Keras + TensorFlow** lanjut melangkah masuk ke server Tahap 3!
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Penghubung antara tahap pelatihan dan tahap aplikasi web adalah folder **artifacts**. Di dalamnya tersimpan otak model berekstensi `.keras`, kamus kata `tokenizer.pkl`, metrik evaluasi JSON, dan database SQLite berisi 11.531 komentar. Karena racikan vektor **Gensim** sudah tertanam permanen di dalam file `.keras`, server produksi tidak lagi memerlukan Gensim—cukup **Keras** dan mesin hitung **TensorFlow**!"

---

### SCENE 3 (1:00 – 1:40) — Kontainer Docker & Rahasia Kecepatan `lifespan` Caching di RAM
- **Visualisasi:**
  - Gambar kotak kontainer **Docker (`python:3.11-slim` + `Uvicorn --workers 1`)** di *homeserver* **`https://mbg.habibdev.site`**.
  - Saat tombol Power server menyala, animasi fungsi **`lifespan(app)`** mengangkat `model_sentimen_mbg.keras` dan `tokenizer.pkl` dari disk lalu menguncinya di dalam kotak bercahaya ungu **`RAM Memori Server (ml_state)`** bertuliskan **`Load 1x Saat Startup`**.
  - Tampilkan perbandingan speedometer berdampingan:
    - *Tanpa RAM Caching (Baca Disk Tiap Klik)*: jarum merah lambat `3.000 – 5.000 ms`.
    - *Dengan `lifespan` RAM Caching + 1 Worker*: jarum hijau melesat **`~40 – 100 ms`** & hemat RAM (tidak tergandakan)!
  - Di sudut kontainer, sinyal hijau `HEALTHCHECK /api/health` berdetak lembut setiap 30 detik.
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Di sisi server, seluruh sistem dibungkus rapi menggunakan **Docker** yang ramping. Rahasia kecepatan responsnya terletak pada mekanisme **lifespan** di **FastAPI**: saat server pertama kali dinyalakan, **Keras** memuat model BiLSTM dan Tokenizer satu kali saja ke dalam **RAM**. Dengan satu *worker* asinkron Uvicorn, pemakaian memori tetap hemat dan setiap permintaan prediksi dijawab dalam hitungan puluhan milidetik!"

---

### SCENE 4 (1:40 – 2:15) — Arsitektur *Decoupled*: React (Vercel) ↔ FastAPI (Docker) & Jalur Cepat SQLite
- **Visualisasi:**
  - Kiri: Browser membuka **Frontend React + Vite + Tailwind** (di-host di **Vercel**).
  - Tengah: Pipa komunikasi aman **`HTTPS JSON`** dengan gerbang keamanan **`CORSMiddleware`** menuju **FastAPI (`backend/app.py`)**.
  - Saat pengguna membuka tab **Ringkasan**, 4 kapsul cahaya biru (`GET /api/summary`, `/api/trend`, `/api/top-words`, `/api/model-metrics`) meluncur paralel (`Promise.all`) dari `api.js` menuju FastAPI.
  - FastAPI mengambil data dari **`dashboard_mbg.db` (SQLite)** yang sudah dipasangi indeks `idx_sentimen` & `idx_published_at` → kapsul hijau JSON meluncur balik menggambar KPI, Grafik Tren, dan Peta Kata di layar!
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Kami menerapkan arsitektur terpisah atau *decoupled*: tampilan depan **React** berjalan super ringan di **Vercel**, sedangkan mesin belakang **FastAPI** bekerja di server Docker yang terhubung aman lewat HTTPS dan CORS. Untuk menampilkan ringkasan KPI, grafik tren harian, dan 15 kata dominan, FastAPI langsung membaca database **SQLite berindeks** secara paralel dalam sekejap."

---

### SCENE 5 (2:15 – 3:05) — Bedah *Slow-Motion* Milidetik: Alur Prediksi Kalimat Baru (`POST /api/predict`)
- **Visualisasi Jejak Paket Data 6 Titik (Highlight Utama!):**
  - Tampilkan garis waktu milidetik dari kiri ke kanan saat pengguna menguji kalimat:
    1. **`0 ms` [Browser React `LivePredictCard.jsx`]:** Pengguna mengetik `"Ayamnya bau bgt gak layak makan 😭"` → klik **Analisis Sentimen** → kapsul `POST /api/predict` meluncur.
    2. **`15 ms` [FastAPI `Pydantic PredictRequest`]:** Gerbang validasi memeriksa teks tidak kosong & `≤ 1.000` karakter.
    3. **`25 ms` [`ml/text_preprocessing.py` — `clean_text()`]:** Tampil lencana **`100% Kode Identik dengan Training (Zero Skew)`** → kalimat dicuci menjadi `"ayamnya bau banget tidak_layak makan"`.
    4. **`35 ms` [`tokenizer.pkl` + Keras `pad_sequences`]:** Diubah menjadi deretan `80` angka ID di RAM.
    5. **`65 ms` [Keras `model.predict()` → Mesin `TensorFlow`]:** Sinyal menembus jaringan FastText + BiLSTM di RAM → keluar peluang `[Negatif: 98,1%, Netral: 1,2%, Positif: 0,7%]`.
    6. **`90 ms` [Layar React]:** Kapsul JSON tiba di browser → seketika menampilkan status **Negatif**, angka `Confidence 98,1%`, hasil token bersih, dan bar peluang ketiga kelas!
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Lalu apa yang terjadi saat pengguna mengetik komentar baru dan menekan tombol Analisis? Dalam hitungan milidetik, teks dikirim lewat `POST /api/predict` dan divalidasi oleh **Pydantic**. Selanjutnya, FastAPI memanggil fungsi `clean_text` yang seratus persen sama persis dengan tahap pelatihan sehingga tidak ada perbedaan pemrosesan. Teks bersih diubah oleh Tokenizer menjadi 80 angka, lalu **Keras** memicu **TensorFlow** di RAM untuk menghitung peluang BiLSTM dan mengirim hasilnya kembali ke layar browser!"

---

### SCENE 6 (3:05 – 3:35) — Alur Prediksi Massal (*Batch CSV Inference* — `POST /api/predict-batch`)
- **Visualisasi:**
  - Ikon berkas spreadsheet `survei_sekolah.csv` (`hingga 5.000 baris, maks 5 MB`) ditarik masuk ke kotak unggah React → dikirim via `FormData` ke `POST /api/predict-batch`.
  - Di dalam FastAPI, **Pandas** mendeteksi otomatis kolom komentar (`comment` / `komentar`), lalu menyerahkan ribuan kalimat sekaligus sebagai **1 matriks besar** ke `predict_sentiment()` di BiLSTM!
  - Hasil rekapitulasi jumlah Positif, Netral, dan Negatif tampil rapi di layar lengkap dengan tombol **`Unduh Hasil CSV`**.
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Tidak hanya satu kalimat, instansi seperti sekolah atau dinas kesehatan juga dapat mengunggah ribuan baris survei sekaligus lewat fitur **Batch CSV**. FastAPI membaca tabel menggunakan Pandas, memproses seluruh baris secara serentak di dalam BiLSTM, dan menyajikan rekapitulasi hasilnya yang siap diunduh kembali."

---

### SCENE 7 (3:35 – 4:00) — Peta Koneksi Utuh 4 Menu Dashboard ↔ 10 Endpoint FastAPI
- **Visualisasi Diagram Pemetaan Bersih:**
  - Sisi Kiri menampilkan 4 kartu menu UI React ( plus kotak kecil `Status Layanan · Normal` di bawah sidebar), terhubung dengan garis bercahaya rapi ke daftar Endpoint di Sisi Kanan:
    - **Sidebar Status** ↔ `GET /api/health` (cek kesiapan BiLSTM, SQLite & latensi `ms`)
    - **1. Menu Ringkasan** ↔ `GET /api/summary`, `/api/trend`, `/api/top-words`
    - **2. Menu Uji Model** ↔ `GET /api/random-comments`, `POST /api/predict`, `POST /api/predict-batch`
    - **3. Menu Arsip Komentar** ↔ `GET /api/comments` (cari kata kunci, filter sentimen, urutkan, paginasi)
    - **4. Menu Evaluasi Model** ↔ `GET /api/model-metrics`
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Seluruh antarmuka empat menu pada dashboard terhubung secara presisi dengan sepuluh endpoint REST API di FastAPI—mulai dari pemantau kesehatan layanan, analitik tren harian, pencarian sebelas ribu arsip komentar, transparansi metrik evaluasi, hingga pengujian model secara langsung."

---

### SCENE 8 (4:00 – 4:15) — Panorama Ekosistem End-to-End dalam 1 Layar
- **Visualisasi:**
  - Kamera *zoom-out* memperlihatkan ekosistem utuh yang hidup dengan aliran paket cahaya mulus dari hulu ke hilir:
    `Data Medsos` → `Tahap 1 & 2 (FastText + BiLSTM)` → `Folder artifacts/` → `Docker FastAPI + RAM Keras/TF + SQLite (mbg.habibdev.site)` ↔ `React Dashboard (Vercel)` → `Pengguna & Instansi`.
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Inilah integrasi utuh dari hulu ke hilir: menggabungkan ketajaman model Deep Learning **FastText dan BiLSTM**, kecepatan **FastAPI dan Keras** di dalam kontainer **Docker**, serta antarmuka **React** yang bersih menjadi satu sistem pemantau opini publik yang siap pakai."
```

---

## PERINTAH SIAP COPY-PASTE KE CLAUDE

### Pilihan A — Di Website `claude.ai` (Langsung Jadi Pemutar Video Animasi Arsitektur Sistem Interaktif):
```text
Baca file Prompt_Claude_Video_Integrasi_Sistem_Model.md yang saya lampirkan, lalu buatkan Interactive System Architecture Video Player dalam 1 file React Artifact (HTML5 Canvas / SVG motion 60fps) lengkap dengan tombol Play/Pause, pemilih Scene 1–8, animasi pergerakan paket data HTTP/JSON antar blok (React Vercel ↔ FastAPI Docker ↔ RAM Keras/TensorFlow & SQLite) sesuai storyboard, serta subtitle Bahasa Indonesia di bagian bawah tanpa ada teks yang bertumpuk.
```

### Pilihan B — Jika Ingin Dirender Menjadi File Video `.mp4` (Manim Python):
```text
Baca file Prompt_Claude_Video_Integrasi_Sistem_Model.md yang saya lampirkan, lalu buatkan script Python Manim Community (video_integrasi_sistem.py) resolusi 1080p menggunakan Text() standar (tanpa ketergantungan LaTeX/MiKTeX) yang memvisualisasikan diagram arsitektur full-stack, aliran paket request/response, mekanisme lifespan RAM caching, hingga jejak milidetik prediksi kalimat baru dari Scene 1 sampai Scene 8 secara bersih tanpa teks bertumpuk.
```
