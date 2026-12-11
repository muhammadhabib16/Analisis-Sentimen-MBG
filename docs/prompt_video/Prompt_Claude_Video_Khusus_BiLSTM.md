# Prompt & Script Generate Video Mendalam: Visualisasi Jaringan Saraf & Cara Kerja BiLSTM (Sentimen MBG)

> **Cara Pakai di Claude:**  
> Lampirkan file `.md` ini ke **Claude (`claude.ai` atau Claude Code)**, lalu ketik salah satu perintah di bagian paling bawah dokumen ini (bisa jadi **Interactive Neural Network Video Player di Claude Artifacts** atau dirender jadi **MP4 1080p via Manim**).

---

## PROMPT UTAMA UNTUK CLAUDE

```markdown
Kamu adalah Spesialis Visualisasi Deep Learning & Motion Designer bergaya **3Blue1Brown** (Grant Sanderson).
Tugasmu adalah membuat video animasi edukatif yang SANGAT DETAIL, JERNIH, dan VISUAL untuk membedah **cara kerja internal Bidirectional LSTM (BiLSTM), anatomi sel gerbangnya, hingga aliran bulatan neuron & garis sinapsis jaringan saraf** pada proyek **Analisis Sentimen Opini Publik Program Makan Bergizi Gratis (MBG)**.

### Aturan Visualisasi Neural Network (WAJIB):
1. **Tampilkan Bentuk Jaringan Saraf Secara Visual Nyata (Bukan Cuma Kotak Teks!):**
   - Gambar bulatan-bulatan **node neuron**, **garis-garis kabel sinapsis** yang menghubungkan antar-layer, serta **animasi titik cahaya (pulsa sinyal)** yang mengalir di sepanjang garis sinapsis!
   - Saat menjelaskan bagian dalam LSTM, gambar **jalur pipa memori (Cell State)** dan **3 katup gerbang (Forget, Input, Output)** yang membuka/menutup secara dinamis.
   - Saat menjelaskan `Dropout`, tunjukkan sebagian bulatan neuron yang **meredup/mati sementara** beserta garis kabelnya yang terputus tipis.
   - Saat menjelaskan *training / backpropagation*, tunjukkan gelombang cahaya koreksi bobot yang **mengalir mundur dari output ke kiri** sambil mengubah ketebalan garis sinapsis!
2. **Estetika & Tata Letak Anti-Bertumpuk:**
   - Background gelap elegan `#0B1120` (deep midnight slate).
   - Warna sinyal: Biru terang `#38BDF8` (Forward LSTM / aktivasi positif), Oranye Emas `#F59E0B` (Backward LSTM / koreksi gradien), Merah Koral `#F43F5E` (sinyal Negatif / Forget Gate), Hijau Zamrud `#10B981` (sinyal Positif / Output), Abu Slate `#64748B` (Netral / neuron nonaktif / zero-padding).
   - JANGAN PERNAH menumpuk teks di atas garis atau teks lain. Berikan jarak (`padding`/`buff`) longgar dan hapus scene lama dengan *fade-out* halus sebelum scene baru masuk.
3. **Gunakan Angka Arsitektur Eksak Proyek Kami (`PureFastText_BiLSTM_DualPool`):**
   - Total parameter terlatih: **`2.682.371` parameter**
   - `Input`: `(80,)` token angka → `Embedding FastText`: `(80, 128)` → `SpatialDropout1D(0.20)`
   - `Bidirectional LSTM`: `128` unit Maju + `128` unit Mundur = `(80, 256)` (`return_sequences=True`, `263.168` parameter)
   - `Dual Global Pooling`: `GlobalAveragePooling1D (256)` + `GlobalMaxPooling1D (256)` → `Concatenate (512)`
   - `Dense Hidden`: `64` neuron (`activation='relu'`, `32.832` parameter) → `Dropout(0.30)`
   - `Output`: `3` neuron (`activation='softmax'`, `195` parameter) → `[Negatif, Netral, Positif]`
   - Evaluasi: `Adam (lr=0.001)`, `class_weight='balanced'`, `EarlyStopping` puncak **Epoch 4 (`Val Acc 82,83%`)**, **Test Accuracy `82,41%`**, **Macro F1 `82,17%`** (pada `1.154` data uji dari total `11.531` komentar).

---

## STORYBOARD RINCI 8 SCENE + VISUALISASI NEURAL NETWORK (~4 MENIT)

### SCENE 1 (0:00 – 0:28) — Mengapa Kalimat Butuh Jaringan Saraf Berurutan?
- **Visualisasi:**
  - Muncul dua kalimat berdampingan:
    1) `"Awalnya ragu, tapi makanannya enak"` (Hijau — Positif)
    2) `"Niatnya enak, tapi makanannya basi"` (Merah — Negatif)
  - Tampilkan ilustrasi model klasik *Bag-of-Words* yang mengacak kata ke dalam keranjang tanpa peduli urutan → kebingungan karena kedua kalimat sama-sama punya 1 kata positif dan 1 kata negatif!
  - Lalu kata-kata berbaris rapi dihubungkan rantai cahaya berurutan: `"Niat"` → `"MBG"` → `"bagus"` → `"tapi"` → `"makanannya"` → `"basi"`.
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Dalam bahasa manusia, urutan kata menentukan segalanya. Kalimat yang diawali pujian 'bagus' bisa berubah seratus delapan puluh derajat menjadi keluhan begitu ditutup dengan kata 'tapi makanannya basi'. Untuk membaca alur cerita dari kata ke kata seperti otak manusia, kita membutuhkan jaringan saraf khusus bernama **Bidirectional LSTM**."

---

### SCENE 2 (0:28 – 0:58) — Masalah "Penyakit Lupa" RNN Biasa vs Jalur Tol Memori LSTM
- **Visualisasi:**
  - **Bagian Atas (Simple RNN):** Gambar deretan 8 bulatan neuron berantai. Cahaya hijau masuk di kata ke-1 (`"bagus"`), mengalir ke kata ke-2, ke-3... tetapi setiap melewati bulatan, cahayanya **semakin mengecil dan meredup habis** di kata ke-6 (*tulisan kecil: Vanishing Gradient / Lupa Konteks Awal*).
  - **Bagian Bawah (Solusi LSTM):** Muncul kotak neuron baru yang memiliki **pipa lurus bercahaya terang di bagian atasnya** menembus dari kiri sampai kanan tanpa hambatan! Label menyala: **`Cell State (C_t) — Jalur Tol Memori Jangka Panjang`**.
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Jaringan berulang generasi lama atau RNN biasa punya kelemahan fatal: ingatan pendek. Saat membaca kalimat panjang, informasi dari awal kalimat memudar dan hilang di tengah jalan. **LSTM** atau *Long Short-Term Memory* mengatasi masalah ini dengan membangun **Cell State**—sebuah jalur tol buku catatan jangka panjang yang menjaga informasi penting tetap utuh dari awal hingga akhir kalimat."

---

### SCENE 3 (0:58 – 1:50) — Zoom-In Anatomi Dalam 1 Sel LSTM (3 Gerbang Pintar)
- **Visualisasi Sirkuit Saraf Mikroskopis:**
  - Kamera melakukan *zoom-in* ke dalam satu kotak sel LSTM saat membaca satu kata $x_t$ (pilar berisi **128 titik angka** dari FastText) dan menerima ingatan kata sebelumnya ($h_{t-1}$).
  - Di bagian atas melintang pipa lurus **Cell State ($C_{t-1} \rightarrow C_t$)**. Di bawahnya terdapat **3 Katup Gerbang Beranimasi**:
    1. **Gerbang 1 — Forget Gate (Katup Merah $\sigma$):** Saat yang masuk adalah kata sambung biasa (`"yang"`, `"di"`), katup menyempit menghapus catatan lama yang tak relevan.
    2. **Gerbang 2 — Input Gate (Katup Biru $\sigma \times \tanh$):** Saat kata penting **`"basi"`** masuk, katup biru terbuka lebar! Titik-titik cahaya merah menyembur naik ke atas (`+`) dan tercatat tebal di pipa **Cell State**.
    3. **Gerbang 3 — Output Gate (Katup Hijau/Emas $\sigma \times \tanh$):** Membaca isi terbaru pipa Cell State lalu memancarkan **128 bulatan neuron konteks ($h_t$)** keluar menuju lapisan berikutnya.
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Bagaimana satu sel LSTM memilah mana kata penting dan mana kata biasa? Di dalamnya bekerja tiga gerbang otomatis. Pertama, **Forget Gate** yang menghapus informasi lama yang tidak lagi relevan. Kedua, **Input Gate** yang menyaring kata baru—begitu bertemu kata krusial seperti 'tapi' atau 'basi', gerbang ini mencatatnya tebal-tebal ke dalam pipa memori. Ketiga, **Output Gate** yang merangkum isi memori menjadi **128 neuron konteks** di posisi kata tersebut."

---

### SCENE 4 (1:50 – 2:35) — Kekuatan *Bidirectional* (128 Maju + 128 Mundur = 256 Neuron!)
- **Visualisasi Jaringan Dua Arah:**
  - Tampilkan 6 kata kalimat uji di bagian bawah (`Niat`, `MBG`, `bagus`, `tapi`, `makanannya`, `basi`) diikuti kotak abu-abu redup (`0, 0, ...` hingga posisi ke-80). Tiap kata memancarkan vertikal 128 titik embedding (20% titik berkedip redup menunjukkan **`SpatialDropout1D 0.20`**).
  - Di atasnya tersusun **2 Baris Sel LSTM**:
    - **Baris 1 — Forward LSTM (`128` unit, warna Biru `#38BDF8`):** Pulsa cahaya menembak beruntun dari **Kiri ke Kanan** (`Niat` → `basi`).
    - **Baris 2 — Backward LSTM (`128` unit, warna Emas `#F59E0B`):** Pulsa cahaya menembak serentak dari **Kanan ke Kiri** (`basi` → `Niat`)!
  - Tepat di atas setiap kata, kabel biru (`128`) dan kabel emas (`128`) menyatu menjadi menara vertikal **`256` neuron konteks** → membentuk matriks bercahaya berukuran **`80 posisi × 256 fitur`**!
  - Sorot khusus kata `"bagus"`: dari kiri ia mendapat sinyal hijau, tetapi dari jalur mundur (kanan) ia mendapat peringatan merah dari `"tapi ... basi"`!
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Namun membaca dari kiri ke kanan saja belum cukup. Pada **Bidirectional LSTM**, kami memasang dua jaringan sekaligus: **128 unit Forward LSTM** membaca maju dari kata pertama ke kata terakhir, sementara **128 unit Backward LSTM** membaca mundur dari akhir ke awal kalimat. Keduanya menyatu menghasilkan **256 fitur konteks** di setiap kata—sehingga sejak awal kalimat pun, jaringan sudah memahami perubahan makna di ujung kalimat!"

---

### SCENE 5 (2:35 – 3:10) — Mengatasi *Zero-Padding* dengan *Dual Global Pooling* (512 Neuron)
- **Visualisasi Peringkasan Gelombang:**
  - Tampilkan deretan 80 kolom keluaran BiLSTM: kolom 1–6 menyala berwarna, sedangkan kolom 7–80 redup abu-abu (`zero-padding` angka nol).
  - Matriks `(80 × 256)` terbelah menjadi 2 jalur pemrosesan paralel yang jelas:
    - **Jalur Kiri — `GlobalAveragePooling1D` (`256` bulatan neuron biru tenang):** Mengukur tinggi rata-rata seluruh gelombang kalimat → menjaga keseimbangan konteks (sangat penting untuk mengenali kalimat **Netral**).
    - **Jalur Kanan — `GlobalMaxPooling1D` (`256` bulatan neuron merah menyala):** Garis pemindai menyapu seluruh 80 posisi dan langsung menyambar puncak gelombang tertinggi di kata **`"basi"`** tanpa peduli letaknya!
  - Kedua deretan `256` bulatan neuron menyatu berdampingan (`Concatenate`) menjadi barisan padat **`512` neuron fitur kalimat**.
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Karena panjang kalimat diseragamkan menjadi 80 kata menggunakan pengganjal angka nol atau *padding*, mengambil ujung kalimat saja akan membuat sinyal melemah. Solusinya adalah **Dual Global Pooling**: **Average Pooling** menangkap rata-rata suasana kalimat secara utuh, sedangkan **Max Pooling** menyambar lonjakan kata beremosi paling tajam di posisi mana pun. Gabungan keduanya melahirkan **512 neuron fitur** yang lengkap!"

---

### SCENE 6 (3:10 – 3:45) — Visualisasi *Dense Layer (64 ReLU)*, *Dropout (30%)* & *Softmax (3 Kelas)*
- **Visualisasi Jaring Kabel Neural Network Penuh (MLP):**
  - Gambar **jaring-jaring garis sinapsis halus** yang menghubungkan lapisan `512` neuron Pooling menuju lapisan tengah berisi **`64` bulatan neuron `Dense (ReLU)`**:
    - Tunjukkan cara kerja **ReLU**: bulatan bernilai negatif otomatis padam jadi `0`, bulatan bernilai positif menyala biru terang meneruskan sinyal!
  - Tunjukkan aksi **`Dropout (0.30)`** saat training: sekitar 19 dari 64 bulatan neuron berkedip redup dengan garis putus-putus (dimatikan acak 30% di tiap ronde latihan agar neuron tidak saling menghafal mati!).
  - Dari 64 neuron tersebut, garis-garis sinapsis mengerucut tajam ke **3 Bulatan Neuron Besar Terakhir (`Output Softmax`)**:
    - Bulatan 0 (**Negatif**): membesar & menyala merah terang → bar terisi **`96,4%`**
    - Bulatan 1 (**Netral**): redup abu-abu → **`2,1%`**
    - Bulatan 2 (**Positif**): redup hijau → **`1,5%`**
    - Tampil rumus ringkas di bawahnya: `Total Peluang Softmax = 96,4% + 2,1% + 1,5% = 100%`.
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Lima ratus dua belas fitur tadi diperas menuju **64 neuron Dense beraktivasi ReLU**, di mana **Dropout 30 persen** mematikan sebagian neuron secara acak saat latihan agar jaringan tidak menghafal mati. Akhirnya, sinyal mengerucut ke **3 neuron Softmax** yang mengubah skor menjadi persentase peluang Negatif, Netral, dan Positif dengan total tepat seratus persen!"

---

### SCENE 7 (3:45 – 4:10) — Visualisasi *Backpropagation* (Bagaimana 2,68 Juta Bobot Belajar?)
- **Visualisasi Aliran Balik Koreksi Bobot:**
  - Tampilkan seluruh jaringan utuh dari kiri ke kanan.
  - Di sisi kanan muncul pembanding antara `Tebakan Model` vs `Kunci Jawaban (y_train)` → memicu kilatan **Loss (`sparse_categorical_crossentropy` + `class_weight='balanced'`)**.
  - Gelombang cahaya emas (**Backpropagation + Optimizer Adam `lr=0.001`**) mengalir **MUNDUR dari kanan ke kiri** melewati Softmax → Dense → BiLSTM → Embedding, membuat sebagian garis sinapsis menebal terang dan sebagian menipis!
  - Di pojok tampil indikator **`EarlyStopping: Berhenti & Kunci Bobot Terbaik di Epoch 4 (Val Acc 82,83%)`** → diikuti lencana hasil ujian **`Blind Test Set (1.154 kalimat): Akurasi 82,41% | Macro F1 82,17%`**.
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Bagaimana **2,68 juta sambungan saraf** ini menjadi pintar? Setiap kali tebakannya meleset saat latihan, fungsi *Loss* dan optimizer **Adam** mengirimkan gelombang koreksi mundur dari kanan ke kiri untuk menyetel ulang ketebalan tiap sambungan neuron—dan dikunci tepat di puncak **Epoch ke-4** oleh *EarlyStopping* sehingga meraih **82,41% akurasi** pada ujian akhir!"

---

### SCENE 8 (4:10 – 4:25) — Panorama Arsitektur Utuh dalam 1 Layar
- **Visualisasi:**
  - Kamera *zoom-out* memperlihatkan diagram arsitektur neural network lengkap dari ujung ke ujung dengan pulsa cahaya mengalir mulus dari input kalimat hingga keputusan akhir:
    `Token (80)` → `FastText (80×128)` → `SpatialDropout (0.2)` → `BiLSTM 2 Arah (80×256)` → `AvgPool + MaxPool (512)` → `Dense ReLU (64) + Dropout (0.3)` → `Softmax (3 Kelas)`.
- **Narasi / Subtitle Bahasa Indonesia:**
  > "Inilah arsitektur utuh **PureFastText BiLSTM DualPool** pada Dashboard Sentimen MBG: membaca kata dengan ketajaman subword, memahami urutan kalimat dari dua arah, dan memutuskan sentimen publik secara akurat dalam hitungan milidetik."
```

---

## PERINTAH SIAP COPY-PASTE KE CLAUDE

### Pilihan A — Di Website `claude.ai` (Langsung Jadi Pemutar Video Animasi Jaringan Saraf Interaktif):
```text
Baca file Prompt_Claude_Video_Khusus_BiLSTM.md yang saya lampirkan, lalu buatkan Interactive Neural Network Animated Video Player dalam 1 file React Artifact (HTML5 Canvas / SVG motion 60fps) lengkap dengan tombol Play/Pause, pemilih Scene 1–8, visualisasi nyata bulatan neuron + garis sinapsis + aliran pulsa cahaya + gerbang internal LSTM sesuai storyboard, serta subtitle Bahasa Indonesia di bagian bawah tanpa ada teks yang bertumpuk.
```

### Pilihan B — Jika Ingin Dirender Menjadi File Video `.mp4` (Manim Python):
```text
Baca file Prompt_Claude_Video_Khusus_BiLSTM.md yang saya lampirkan, lalu buatkan script Python Manim Community (video_neural_bilstm.py) resolusi 1080p menggunakan Text() standar (tanpa ketergantungan LaTeX/MiKTeX) yang menggambar animasi bulatan neuron, garis sinapsis, 3 gerbang internal LSTM, aliran dua arah BiLSTM, Dual Pooling, Dropout, Softmax, hingga Backpropagation dari Scene 1 sampai Scene 8 secara bersih tanpa teks bertumpuk.
```
