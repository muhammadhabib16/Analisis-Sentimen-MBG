# Prompt & Script Generate Video: Pembahasan Lengkap Evaluasi Model Sentimen MBG (Metrik, Confusion Matrix, Kurva Epoch & Perbandingan Baseline)

> **Cara Pakai di Claude:**  
> Lampirkan file `.md` ini ke **Claude (`claude.ai` atau Claude Code)**, lalu gunakan perintah siap *copy-paste* di bagian paling bawah dokumen untuk menghasilkan **Interactive Model Evaluation Video Player (React Artifact)** atau **Video `.mp4` 1080p (Manim Python)**.

---

## PROMPT UTAMA UNTUK CLAUDE

```markdown
Kamu adalah Data Science Educator & Motion Designer bergaya **3Blue1Brown** dipadukan dengan **StatQuest (Josh Starmer)**.
Tugasmu adalah membuat video animasi edukatif yang SANGAT JERNIH, RUNTUT, dan MUDAH DIPAHAMI untuk membedah tuntas **Evaluasi Model Pure FastText + BiLSTM** pada proyek **Analisis Sentimen Opini Publik Program Makan Bergizi Gratis (MBG)**.

### Aturan Visualisasi Evaluasi (WAJIB):
1. **Visualisasikan Angka & Rumus Evaluasi Secara Intuitif (Bukan Sekadar Tabel Kaku!):**
   - Gambar animasi pembagian kotak proporsional **80% Train : 10% Validation : 10% Blind Test** lengkap dengan ikon gembok pada Test Set.
   - Gambar **Kurva Accuracy & Loss** yang bergerak hidup dari Epoch 1 sampai Epoch 8, lengkap dengan penanda puncak **Epoch 4** dan perisai `EarlyStopping`.
   - Gambar **Grid Heatmap Confusion Matrix `3 × 3`** di mana sel diagonal utama menyala terang (`422`, `223`, `306`) dan dijumlahkan secara visual menjadi `951 / 1.154 = 82,41%`.
   - Visualisasikan konsep **Precision vs Recall** dengan ilustrasi lingkaran/titik target yang sangat mudah dipahami awam, lalu tunjukkan mengapa **Macro F1** lebih adil daripada sekadar Accuracy.
   - Gambar grafik batang perbandingan *head-to-head* terhadap **TF-IDF + Logistic Regression** dan **TF-IDF + Linear SVM**.
2. **Estetika & Tata Letak Anti-Bertumpuk:**
   - Background gelap elegan `#0B1120` (deep midnight slate).
   - Warna konsisten: Biru Terang `#38BDF8` (Model Utama & Kurva Train), Cyan/Emas `#F59E0B` (Kurva Validation & Highlight Epoch 4), Hijau Zamrud `#10B981` (Tebakan Benar / Kelas Positif), Abu Slate `#94A3B8` (Kelas Netral / Baseline), Merah Koral `#F43F5E` (Meleset / Kelas Negatif).
   - JANGAN ADA TEKS BERTUMPUK. Beri ruang napas longgar antar angka, sumbu grafik, dan keterangan.
3. **WAJIB Gunakan Angka Evaluasi Eksak Proyek Kami (0% Mengarang Angka!):**
   - **Total Data Unik:** `11.531` baris (`Negatif: 5.159` [44,74%], `Positif: 3.773` [32,72%], `Netral: 2.599` [22,54%]).
   - **Stratified Split 80:10:10:** `Train = 9.224` | `Val = 1.153` | `Test = 1.154` (`Negatif: 516`, `Netral: 260`, `Positif: 378`).
   - **Riwayat 8 Epoch Aktual:**
     - Train Acc (%): `[62.80, 73.55, 83.02, 88.81, 92.81, 95.44, 96.76, 97.19]`
     - Val Acc (%):   `[71.38, 78.40, 82.22, 82.83, 80.83, 81.27, 78.49, 81.44]` *(Puncak di Epoch 4 = `82,83%`)*
     - Train Loss:    `[0.8305, 0.6367, 0.4471, 0.3154, 0.2132, 0.1406, 0.1032, 0.0852]`
     - Val Loss:      `[0.7000, 0.5438, 0.4831, 0.4942, 0.5857, 0.6072, 0.7489, 0.7103]`
   - **Confusion Matrix Aktual (`Baris = Aktual`, `Kolom = Prediksi [Negatif, Netral, Positif]`):**
     - Aktual Negatif (`516`): `[422, 42, 52]`
     - Aktual Netral  (`260`): `[ 26, 223, 11]`
     - Aktual Positif (`378`): `[ 47, 25, 306]`
   - **Metrik Per Kelas pada Test Set (`1.154` sampel):**
     - **Negatif:** Precision `85,25%` · Recall `81,78%` · **F1-Score `83,48%`**
     - **Netral:**  Precision `76,90%` · Recall `85,77%` · **F1-Score `81,09%`**
     - **Positif:** Precision `82,93%` · Recall `80,95%` · **F1-Score `81,93%`**
     - **Test Accuracy:** **`82,41%`** (`951` benar dari `1.154`) | **Macro F1-Score:** **`82,17%`** | **Weighted F1:** `82,43%`
   - **Perbandingan Eksperimen & Baseline (di Split `1.154` yang Sama):**
     - Eksperimen *Undersampling* (`4.460` baris): `71,08%` (gagal karena membuang 60% kosakata)
     - Baseline 1 — **TF-IDF + Logistic Regression**: Test Acc `75,13%` | Macro F1 `73,96%` (F1 Netral `65,94%`)
     - Baseline 2 — **TF-IDF + Linear SVM**: Test Acc `77,04%` | Macro F1 `75,43%` (F1 Netral `66,93%`)
     - Model Utama — **Pure FastText + BiLSTM**: Test Acc **`82,41%`** | Macro F1 **`82,17%`** (F1 Netral **`81,09%`**)

---

## STORYBOARD RINCI 8 SCENE + NASKAH NARASI (~4 MENIT)

### SCENE 1 (0:00 – 0:30) — Syarat Evaluasi yang Jujur: Bebas Duplikat & *Blind Test Set*
- **Visualisasi:**
  - Balok besar `11.531 Komentar Unik (0% Duplikat)` terpotong presisi menjadi 3 ruang terpisah (*Stratified Split* sehingga proporsi warna merah/hijau/abu di ketiga ruang sama persis):
    1) **Ruang Latihan (`Train`: 80% = `9.224`)** — ikon buku terbuka.
    2) **Ruang Try-Out (`Validation`: 10% = `1.153`)** — ikon stopwatch pemantau tiap epoch.
    3) **Ruang Ujian Akhir (`Blind Test`: 10% = `1.154`)** — tertutup rapat dengan **ikon Gembok Emas** (*"Tidak ikut Tokenizer, tidak ikut FastText, tidak pernah dilihat saat latihan!"*).
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Angka akurasi setinggi apa pun tidak ada artinya jika ujiannya bocor. Karena itu, sebelum evaluasi dimulai, seluruh sebelas ribu lima ratus tiga puluh satu komentar dibersihkan dari duplikat dan dibagi secara proporsional: 80 persen untuk belajar, 10 persen untuk pemantau tiap putaran, dan **10 persen atau 1.154 kalimat dikunci rapat sebagai Ujian Akhir** yang sama sekali belum pernah dilihat oleh model!"

---

### SCENE 2 (0:30 – 1:10) — Membaca Kurva Epoch & Bukti Model Tidak Menghafal (*EarlyStopping*)
- **Visualisasi Grafik Dua Panel Hidup:**
  - **Panel Kiri (Kurva Akurasi):** Garis biru (`Train`) dan garis emas putus-putus (`Validation`) bergerak tumbuh dari Epoch 1 (`62,80%` & `71,38%`) naik beriringan hingga mencapai puncak di **Epoch 4 (`Train 88,81%`, `Val 82,83%`)** — titik emas berkilau!
  - Saat lanjut ke Epoch 5 sampai 8, garis biru naik ke `97,19%` sementara garis emas mendatar di `~81%` (area diarsir merah tipis bertuliskan *Gejala Mulai Menghafal / Overfitting*).
  - Seketika perisai **`EarlyStopping (patience=4, restore_best_weights=True)`** turun memotong di Epoch 8 dan memutar balik bobot model kembali ke titik puncak **Epoch 4**!
  - Tampilkan lencana bukti: `Val Accuracy Epoch 4 (82,83%) ≈ Blind Test Accuracy (82,41%) → Selisih hanya 0,42%!`
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Lihat bagaimana kurva belajar model ini tumbuh secara wajar—dimulai dari 62,8 persen di Epoch pertama karena bebas dari contekan kamus, lalu naik sehat hingga puncak **82,83 persen di Epoch ke-4**. Begitu di Epoch 5 hingga 8 terlihat tanda-tanda mulai menghafal, penjaga **EarlyStopping** langsung menghentikan latihan dan menarik kembali bobot terbaik dari Epoch ke-4. Hasilnya terbukti sangat stabil: selisih nilai validasi dan ujian akhir hanya terpaut **0,42 persen**!"

---

### SCENE 3 (1:10 – 1:55) — Bedah Visual *Confusion Matrix* `3 × 3` (`1.154` Soal Uji)
- **Visualisasi Grid Heatmap `3 × 3` Interaktif:**
  - Gambar tabel 3 baris (*Label Asli / Kunci Jawaban*) × 3 kolom (*Prediksi Model*) untuk `Negatif`, `Netral`, dan `Positif`.
  - Nyalakan **3 kotak diagonal miring dari kiri-atas ke kanan-bawah** dengan warna biru/hijau tegas:
    - Negatif ditebak Negatif: **`422`** (dari 516)
    - Netral ditebak Netral: **`223`** (dari 260)
    - Positif ditebak Positif: **`306`** (dari 378)
  - Animasi penjumlahan: `422 + 223 + 306 = 951 Tebakan Tepat` dibagi `1.154 Total Soal` = **`Test Accuracy 82,41%`**!
  - Sorot tipis sel di luar diagonal (misal `52` kalimat Negatif yang terbaca Positif karena sarkasme memuji seperti *"wah hebat banget..."*) untuk menjelaskan di mana letak tantangan tersisa secara jujur.
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Untuk melihat ketepatan model secara transparan, kita membedah **Confusion Matrix** pada 1.154 soal uji. Kotak diagonal menunjukkan tebakan yang tepat sasaran: **422** komentar Negatif, **223** Netral, dan **306** Positif berhasil ditebak dengan benar—total **951 jawaban tepat** atau setara **82,41 persen akurasi**! Kotak di luar diagonal juga memberi petunjuk jujur bahwa sebagian kecil kesalahan terjadi ketika kalimat keluhan dibungkus pujian sarkasme halus."

---

### SCENE 4 (1:55 – 2:35) — Memahami *Precision*, *Recall*, dan Mengapa *Macro F1* Wajib Dipakai
- **Visualisasi Ilustrasi Sederhana + Kartu Skor:**
  - **Ilustrasi Precision (Ketepatan Tembakan):** Dari semua komentar yang ditunjuk model sebagai *Negatif*, berapa yang benar-benar *Negatif*? (`85,25%`).
  - **Ilustrasi Recall (Daya Jaring Radar):** Dari seluruh komentar yang aslinya *Netral* di lapangan, berapa banyak yang berhasil ditangkap oleh model? (`85,77%`!).
  - **F1-Score (Penyeimbang Keduanya):** Muncul 3 pilar skor yang tingginya hampir rata dan semuanya menembus garis `80%`:
    - **Negatif F1:** `83,48%`
    - **Netral F1:** `81,09%`
    - **Positif F1:** `81,93%`
  - Ketiga pilar dirata-ratakan sama rata → keluar stempel **`Macro F1-Score = 82,17%`**!
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Karena jumlah komentar Negatif hampir dua kali lipat komentar Netral, melihat angka *Accuracy* saja bisa menipu jika model menganaktirikan kelas kecil. Karena itu kami mengukur **Precision** atau ketepatan tebakan, **Recall** atau daya tangkap model, serta **F1-Score**. Rata-rata ketiganya atau **Macro F1 mencapai 82,17 persen**, dengan ketiga kelas sama-sama kokoh di atas **81 persen**—bukti bahwa model adil dan tajam di semua kategori!"

---

### SCENE 5 (2:35 – 3:05) — Eksperimen Penting: Mengapa `class_weight='balanced'` Jauh Mengalahkan *Undersampling*?
- **Visualisasi Timbangan Dua Skenario:**
  - **Skenario Gagal — *Undersampling* (`4.460` baris):** Gunting memotong dan membuang 60% data latih demi menyamakan jumlah baris tiap kelas (`1.487`/kelas) → kosakata FastText menjadi miskin → skor anjlok merah ke **`71,08%`**!
  - **Skenario Sukses — Data Penuh (`11.531` baris) + `class_weight='balanced'`:** Seluruh data dipertahankan 100%, sementara timbangan penalti *loss* memberi bobot lebih besar pada kelas minoritas Netral → skor melesat hijau ke **`82,41%`**!
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Dalam perjalanan eksperimen, kami juga menguji teknik *undersampling* yang memangkas data menjadi 4.460 baris agar jumlah tiap kelas sama. Hasilnya justru anjlok ke **71,08 persen** karena membuang enam puluh persen kosakata berharga! Sebaliknya, mempertahankan seluruh 11.531 data sambil menyeimbangkan penalti lewat **class weight balanced** terbukti menaikkan akurasi lebih dari sebelas persen."

---

### SCENE 6 (3:05 – 3:40) — Adu Tanding *Apple-to-Apple*: Lawan *TF-IDF + Logistic Regression* & *SVM*
- **Visualisasi Grafik Batang Balapan (*Head-to-Head* di `1.154` Soal Uji yang Sama Persis):**
  - Tampilkan 2 ronde perbandingan:
    1. **Ronde Akurasi Total:**
       - TF-IDF + Logistic Regression: `75,13%`
       - TF-IDF + Linear SVM: `77,04%`
       - **Pure FastText + BiLSTM (Kita): `82,41%`** *(unggul `+5,37%` dari SVM & `+7,28%` dari LR!)*
    2. **Ronde Kelas Tersulit (F1 Kelas Netral):**
       - TF-IDF + Logistic Regression: `65,94%`
       - TF-IDF + Linear SVM: `66,93%`
       - **Pure FastText + BiLSTM (Kita): `81,09%`** *(melonjak **`+14,16%`**!)*
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Bagaimana jika diadu langsung melawan algoritma klasik pada 1.154 soal ujian yang sama persis? **TF-IDF Logistic Regression** berhenti di 75,13 persen, dan **Linear SVM** di 77,04 persen—keduanya kewalahan membaca kalimat Netral yang skornya hanya 66 persen. Sebaliknya, kombinasi **Pure FastText, BiLSTM, dan Dual Pooling** melesat ke **82,41 persen** dan mendongkrak F1 kelas Netral lebih dari **14 persen**!"

---

### SCENE 7 (3:40 – 4:05) — Evaluasi Ilmiah yang Jujur: Di Mana Celah & Batas Kemampuan Model?
- **Visualisasi 3 Kartu *Error Analysis* Transparan:**
  1. **Sarkasme Lelucon Percakapan:** `"mbg bagus banget deh. tapi aku boong hahaha"` → terbaca Positif karena ejaan gaul `"boong"` hanya muncul 5 kali di korpus dan pola membatalkan ucapan sendiri langka di berita kebijakan.
  2. **Kalimat Retoris Bertanda Baca:** `"Bagus? Tidak!"` → penghapusan tanda baca `?` dan `!` membuat konteks tanya-jawab hilang.
  3. **Label Latih Berbasis *Weak Supervision*:** Membuka jalan pengembangan berikutnya berupa verifikasi manusia (*Human-in-the-Loop*) atau *fine-tuning* IndoBERT.
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Evaluasi ilmiah yang matang juga wajib transparan mengakui batasannya. Model saat ini masih dapat terkecoh oleh lelucon percakapan langka seperti 'bagus tapi aku boong', serta kalimat retoris pendek seperti 'Bagus? Tidak!' akibat penghapusan tanda baca. Temuan ini menjadi peta jalan yang jelas untuk penyempurnaan berikutnya."

---

### SCENE 8 (4:05 – 4:20) — Ringkasan Rapor Akhir Model dalam 1 Layar
- **Visualisasi Kartu Rapor Eksekutif:**
  - Empat lencana menyala rapi berdampingan:
    - **Test Accuracy:** `82,41%` (`1.154` Blind Test)
    - **Macro F1-Score:** `82,17%` (Semua kelas `> 81%`)
    - **Keunggulan vs SVM:** `+5,37%` Akurasi (`+14,16%` F1 Netral)
    - **Ukuran & Kecepatan:** `30,8 MB` · `< 100 ms` di CPU Docker
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Bebas dari kebocoran data, tahan terhadap salah ketik, seimbang di ketiga kelas sentimen, dan terbukti mengungguli model baseline klasik—model **Pure FastText dan BiLSTM** ini telah teruji secara ketat dan siap diandalkan sebagai mesin analitik Dashboard Sentimen MBG."
```

---

## PERINTAH SIAP COPY-PASTE KE CLAUDE

### Pilihan A — Di Website `claude.ai` (Langsung Jadi Pemutar Video Evaluasi Interaktif):
```text
Baca file Prompt_Claude_Video_Evaluasi_Model.md yang saya lampirkan, lalu buatkan Interactive Model Evaluation Video Player dalam 1 file React Artifact (HTML5 Canvas / SVG motion 60fps) lengkap dengan tombol Play/Pause, pemilih Scene 1–8, animasi kurva epoch + EarlyStopping, heatmap Confusion Matrix 3x3 interaktif, visualisasi Precision/Recall/Macro F1, grafik adu tanding lawan baseline LR & SVM, serta subtitle Bahasa Indonesia di bagian bawah tanpa ada teks yang bertumpuk.
```

### Pilihan B — Jika Ingin Dirender Menjadi File Video `.mp4` (Manim Python):
```text
Baca file Prompt_Claude_Video_Evaluasi_Model.md yang saya lampirkan, lalu buatkan script Python Manim Community (video_evaluasi_model.py) resolusi 1080p menggunakan Text() standar (tanpa ketergantungan LaTeX/MiKTeX) yang menganimasikan seluruh angka faktual evaluasi (Stratified Split, kurva 8 epoch + EarlyStopping Epoch 4, Confusion Matrix [[422,42,52],[26,223,11],[47,25,306]], Precision/Recall/Macro F1, perbandingan Undersampling vs Class Weight, dan perbandingan lawan TF-IDF LR & SVM) dari Scene 1 sampai Scene 8 secara bersih tanpa teks bertumpuk.
```
