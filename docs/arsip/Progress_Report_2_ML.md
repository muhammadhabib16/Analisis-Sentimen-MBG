# Progress Report 2 – Machine Learning

## Identitas Kelompok

| Item | Keterangan |
| :--- | :--- |
| **Nama Project** | Dashboard Analisis Sentimen Opini Publik Terhadap Program Makan Bergizi Gratis (MBG) *(Penyesuaian dari PR1: sebelumnya SPK/DSS)* |
| **Kelompok** | 14 |
| **Mata Kuliah / Kelas** | Machine Learning / B |
| **Tanggal Laporan** | 16/11/2026 |

**Anggota Kelompok:**

| No | Nama | NIM | Peran Utama |
| :-: | :--- | :--- | :--- |
| 1 | Bayu Mutawakkil | 2411522023 | Pengembangan Model *Baseline* ML Klasik (TF-IDF + MNB & Logistic Regression), *Inference Pipeline*, Backend FastAPI, & Dokumentasi |
| 2 | Muhammad Habib | 2411522024 | *Data Engineering*, Pemisahan *Pipeline* Pelabelan (`label_dataset.py`), *Preprocessing* Netral (`text_preprocessing.py`), & Pemodelan *Pure FastText Skip-Gram* |
| 3 | Ghezy Pramudinata Briliantama | 2411522036 | Pengembangan Arsitektur *BiLSTM (Dual Pooling)*, *Hyperparameter Tuning*, Evaluasi Model, & UI Dashboard |

---

## 1. Pengembangan dan Eksperimen Model Machine Learning *(Bobot 60%)*

### 1.1 Perubahan & Penyesuaian dari Progress Report 1

Berdasarkan hasil audit teknis terhadap *pipeline* pada **Progress Report 1 (PR1)**, tim melakukan lima penyesuaian krusial agar model valid secara ilmiah dan siap diintegrasikan ke sistem web:

| Aspek | Kondisi di Progress Report 1 | Penyesuaian di Progress Report 2 | Alasan Teknis |
| :--- | :--- | :--- | :--- |
| **Ruang Lingkup Sistem** | Sistem Pengambilan Keputusan (DSS/SAW) | **Dashboard Analisis Sentimen Web** (`FastAPI` + `HTML/Chart.js` + `SQLite`) | Fokus disederhanakan agar analisis opini publik, tren waktu, *word cloud*, dan uji prediksi lebih mendalam. |
| **Jumlah & Keunikan Data** | `26.148` baris (gabungan langsung `df1` + `df2`) | **`11.202` baris unik** (+ metadata `author`, `likes`, `published_at`) | Ditemukan `3.625` duplikat internal di `komentar-mbg.csv` dan `11.357` tumpang tindih dengan `MBG_sentiment_analysis.csv` yang menyebabkan *data leakage*. |
| **Pemisahan Pipeline & Tokenizing** | Pelabelan & training menyatu; `Tokenizer.fit_on_texts()` sebelum `train_test_split` | **Pipeline dipisah menjadi [`label_dataset.py`](../label_dataset.py) $\rightarrow$ `dataset_labeled.csv` $\rightarrow$ [`script.py`](../script.py); `train_test_split` (80:10:10) sebelum fitting `Tokenizer` & `FastText`** | Mencegah kebocoran kosakata (*vocabulary leakage*) dan kebocoran aturan kamus (*shortcut learning*) ke proses pelatihan model. |
| **Kamus Leksikon & Pelabelan** | Kamus mentah GitHub (`1.178` pos, `2.389` neg), skor kata datar, tidak menangkap kata kasar/penolakan | Pembersihan kamus (**`1.117` Positif**, **`2.521` Negatif**) di [`label_dataset.py`](../label_dataset.py) untuk menghasilkan `dataset_labeled.csv` (siap diganti label AI/manual) | Mengurangi bias netral/positif pada komentar penolakan (*"hapuskan mbg"*), makian, dan kalimat pujian ironis tanpa mencampuri fitur *training*. |
| **Arsitektur & Embedding** | Keras `Embedding` dilatih dari nol + *Stacked BiLSTM* (`64 -> 32`) | **Pure Gensim FastText Skip-Gram (`sg=1`, `128` dim, tanpa *Lexicon Prior*)** + **`BiLSTM (128)` + *Dual Global Pooling*** | Memastikan BiLSTM benar-benar mempelajari konteks kalimat & pola *subword* secara organik, bukan sekadar menghafal bobot kamus. |

---

### 1.2 Dataset, Fitur, dan *Feature Engineering*

1. **Sumber Dataset**:
   - `sentimen mbg dataset/MBG_sentiment_analysis.csv`: `11.375` baris (`comment`, `cleaning`, `case_folding`, `normalisasi`, `tokenize`, `stopword removal`).
   - `sentimen mbg dataset/komentar-mbg.csv`: `15.000` baris (`author`, `comment`, `likes`, `published_at`).
   - Setelah deduplikasi lintas dataset dan pembersihan teks kosong di [`label_dataset.py`](../label_dataset.py), diperoleh **`11.202` baris data unik** lengkap dengan metadata untuk kebutuhan visualisasi tren harian dan daftar komentar di dashboard.

2. **Tahap 1 — Pelabelan Terpisah ([`label_dataset.py`](../label_dataset.py))**:
   - Menggabungkan kedua dataset mentah, memulihkan kata negasi & kontras dari kolom `normalisasi` untuk keperluan skoring leksikon, lalu menjalankan pelabelan otomatis berbobot (`STRONG_NEGATIVE_WORDS = 3.0`, kata negatif standar `1.2`, kata positif `1.0`, `INTENSIFIER_WORDS = 1.5x`, serta pembalikan skor pujian ironis saat muncul bersama pemicu bencana/makian).
   - Hasil disimpan ke [`sentimen mbg dataset/dataset_labeled.csv`](../sentimen%20mbg%20dataset/dataset_labeled.csv) dengan distribusi **`11.202` data unik**: **Negatif: `5.100` (45,53%)**, **Positif: `3.671` (32,77%)**, **Netral: `2.431` (21,70%)**.
   - Pemisahan ini membuat kolom `sentiment_label` pada CSV dapat dengan mudah diganti/diperbaiki menggunakan model AI kontekstual (seperti Claude) maupun anotasi manual tanpa menyentuh kode training.

3. **Tahap 2 — *Preprocessing* Netral & *Feature Engineering* Pelatihan ([`text_preprocessing.py`](../text_preprocessing.py) & [`script.py`](../script.py))**:
   - **Pembersihan Teks Netral (`clean_text_basic`)**: *case folding*, penghapusan URL, `@mention`, `#hashtag`, angka, simbol/emoji, normalisasi huruf berulang $\ge 3$ kali (misal `gobloook` $\rightarrow$ `goblok`), serta normalisasi slang (`SLANG_MAP`, seperti `g`/`ga`/`gak`/`gk` $\rightarrow$ `tidak`, `lwak` $\rightarrow$ `lawak`, `hbg` $\rightarrow$ `mbg`, `ajg` $\rightarrow$ `anjing`).
   - **Syntactic Negation Binding (`bind_negations_syntactic`)**: Mengikat kata negasi (`tidak`, `bukan`, `jangan`, `kurang`, `belum`) dengan kata tepat di depannya secara sintaktis (contoh: `"tidak suka"` $\rightarrow$ `"tidak_suka"`, `"g guna"` $\rightarrow$ `"tidak_guna"`, `"jangan takut"` $\rightarrow$ `"jangan_takut"`) **tanpa merujuk kamus sentimen**, **tanpa tag `ironi_`**, dan **tanpa duplikasi token kontras**.
   - **Pembagian Data (*Stratified Split* 80:10:10)**:
     - **Train Set**: `8.961` baris | **Validation Set**: `1.120` baris | **Test Set**: `1.121` baris.
   - **Pure Subword Vectorization (*FastText Skip-Gram*)**:
     - `Tokenizer` dan `gensim.models.FastText` (`sg=1`, `vector_size=128`, `window=5`, `min_count=1`, `min_n=3`, `max_n=6`, `epochs=15`) dilatih **murni hanya pada `X_train`** tanpa menyisipkan kosakata kamus eksternal maupun menyuntikkan *Lexicon Prior* ke dimensi vektor.
     - Menghitung *balanced class weights* untuk menyeimbangkan pelatihan antar kelas.

---

### 1.3 Algoritma yang Diimplementasikan & Alasan Pemilihan

1. **Model Baseline Klasik (Pembanding)**:
   - **TF-IDF + Multinomial Naive Bayes (PR1)**: Model probabilistik cepat sebagai pembanding awal.
   - **TF-IDF + Logistic Regression (`ngram=(1,2)`, `C=5.0`, `max_features=10.000`)**: Model linear klasik untuk mengukur batas performa representasi *bag-of-words/n-gram* pada data bersih bebas duplikat.
2. **Model Utama (*Proposed Model*): FastText Subword Embedding + Bidirectional LSTM (Dual Global Pooling)**:
   - **FastText Skip-Gram (`sg=1`)**: Merepresentasikan kata berbasis potongan sub-kata (*character n-gram* 3–6 huruf), sangat efektif menangani kata berimbuhan, singkatan, dan *typo* pada komentar media sosial Indonesia.
   - **Bidirectional LSTM (BiLSTM)**: Membaca urutan token dari dua arah (*forward* dan *backward*), sehingga memahami konteks kalimat kontradiktif (*"suka X tapi tidak_suka Y"*) maupun kalimat sarkasme.
   - **Dual Global Pooling (`GlobalAveragePooling1D` + `GlobalMaxPooling1D`)**: Menggabungkan rata-rata konteks kalimat dengan sinyal fitur emosi terkuat di posisi token mana pun, mengatasi penurunan sinyal akibat *zero-padding* pada `Sequential` BiLSTM biasa.

---

### 1.4 Proses Eksperimen Sistematis (Variasi Model & Hyperparameter)

Tim melakukan serangkaian eksperimen terstruktur pada data uji yang terisolasi (tanpa *data leakage*) untuk mencari arsitektur dan konfigurasi *hyperparameter* paling optimal:

| Skenario Eksperimen | Algoritma & Perubahan Konfigurasi / Hyperparameter | Jumlah Kelas | Val Accuracy | **Test Accuracy** | **Macro F1** | Catatan Analisis |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Baseline A (PR1)** | TF-IDF (`5k`) + Multinomial Naive Bayes (`alpha=0.5`) *(data PR1 sebelum deduplikasi)* | 3 | — | `66,81%` | `66,70%` | Lemah pada kelas Netral (`F1: 0,57`) karena asumsi independensi kata. |
| **Baseline B** | TF-IDF (`10k`, `ngram=(1,2)`) + Logistic Regression (`C=5.0`) *(data unik `11.060`)* | 3 | `76,76%` | `78,21%` | `78,26%` | Valid bebas duplikat, namun tidak menangkap urutan konteks panjang & *subword*. |
| **Eksperimen 1** | FastText CBOW (`sg=0`, `dim=100`, `vocab=10k`, `max_len=100`) + Stacked BiLSTM (`64 -> 32`), `dropout=0.30`, `batch=64`, `lr=1e-3` | 3 | `85,53%` | `82,93%` | `83,09%` | Hidden state ujung ke-100 terpengaruh *zero-padding*. |
| **Eksperimen 2** | Mengganti ke **BiLSTM (`64`) + Dual Global Pooling**, `spatial_dropout=0.20`, `lr=2e-3`, `ReduceLROnPlateau` | 3 | `86,35%` | `85,82%` | `86,00%` | *Dual Pooling* menaikkan akurasi, namun `vocab=10k` menyisakan `133` token opini `<OOV>` di *Test Set*. |
| **Eksperimen 3** | Uji **2 Kelas murni** + **Pure FastText Skip-Gram (`sg=1`, `dim=128`)**, `vocab=20k`, `BiLSTM=128`, `batch=32` *(tanpa Lexicon Prior)* | 2 | `92,07%` | `95,00%` | `95,00%` | Membuktikan kemampuan *unsupervised* FastText + BiLSTM sangat tinggi (`F1 Neg: 95,05%`, `F1 Pos: 94,94%`) saat kelas abu-abu Netral dihilangkan. |
| **Eksperimen 4** | Hybrid `Conv1D(64, k=3)` + `BiLSTM(128)` + Dual Pool, `vocab=25k`, `sg=1`, `dim=128`, *Lexicon Prior* | 3 | `98,10%` | `98,55%` | `98,57%` | Performa sangat tinggi, namun arsitektur lebih kompleks dengan waktu *training* per epoch lebih lama. |
| **Eksperimen 5** | FastText Skip-Gram (`sg=1`, `dim=128`, `vocab=30k`, `max_len=80`) + *Lexicon Prior* + `BiLSTM(128)` + Dual Pool, `spatial_dropout=0.15`, `dropout=0.20`, `batch=32`, `lr=2e-3`, + Kamus & Sarkasme Terbarui | 3 | `98,10%` | `98,10%` | `98,02%` | Akurasi sangat tinggi di Epoch 1, namun teraudit mengalami *shortcut learning* karena bobot polaritas kamus & tag `ironi_` disuntikkan langsung ke *embedding*. |
| **Eksperimen 6 (Terpilih)** | **Pipeline Terpisah (`label_dataset.py` + `script.py`) — Pure FastText Skip-Gram (`sg=1`, `dim=128`, `max_len=80`, tanpa *Lexicon Prior*) + `BiLSTM(128)` + Dual Pool**, `spatial_dropout=0.20`, `dropout=0.30`, `batch=32`, `lr=1e-3`, *Syntactic Negation Binding* | **3** | **`82,05%`** | **`81,27%`** | **`80,52%`** | **Konfigurasi Final Terpilih:** bebas dari kebocoran kamus & *shortcut* fitur; model belajar pola semantik dan urutan kata secara organik selama 10 epoch. |

---

### 1.5 Evaluasi Model Terpilih (Eksperimen 6) & Contoh Keluaran Data

**Classification Report pada Test Set (`n = 1.121` data unik, dari [`artifacts/model_metrics.json`](../artifacts/model_metrics.json)):**

| Kelas Sentimen | Precision | Recall | F1-Score | Support |
| :--- | :---: | :---: | :---: | :---: |
| **Negatif (0)** | `0,8220` (82,20%) | `0,8510` (85,10%) | `0,8362` (83,62%) | 510 |
| **Netral (1)** | `0,7692` (76,92%) | `0,7819` (78,19%) | `0,7755` (77,55%) | 243 |
| **Positif (2)** | `0,8295` (82,95%) | `0,7799` (77,99%) | `0,8039` (80,39%) | 368 |
| **Accuracy / Macro Avg** | **`0,8069`** | **`0,8043`** | **`0,8052`** | **1.121** |
| **Weighted Avg** | **`0,8130`** | **`0,8127`** | **`0,8125`** | **1.121** |

**Confusion Matrix (`Test Set = 1.121`):**
- **Aktual Negatif (`510`)**: `434` diprediksi Negatif, `33` Netral, `43` Positif.
- **Aktual Netral (`243`)**: `37` diprediksi Negatif, `190` Netral, `16` Positif.
- **Aktual Positif (`368`)**: `57` diprediksi Negatif, `24` Netral, `287` Positif.

**Visualisasi Evaluasi:**
- Confusion Matrix: [`artifacts/confusion_matrix.png`](../artifacts/confusion_matrix.png)
- Kurva Training & Validation (10 Epoch dengan `EarlyStopping`): [`artifacts/training_history.png`](../artifacts/training_history.png)

**Konfigurasi Pelatihan Model Final & Susunan Lapisan (`model.summary()`):**
- **Optimizer**: `Adam` (`learning_rate = 0.001` awal, disertai `ReduceLROnPlateau` dengan `monitor='val_loss'`, `factor=0.5`, `patience=2`, `min_lr=1e-4`).
- **Loss Function**: `sparse_categorical_crossentropy` (dengan `class_weight='balanced'`).
- **Epoch Maksimum & Batch Size**: Maksimum `15` epoch, `batch_size = 32`.
- **EarlyStopping**: `monitor='val_accuracy'`, `mode='max'`, `patience = 4`, `restore_best_weights = True` (berhenti di Epoch 10 dan memulihkan bobot terbaik pada Epoch 6 dengan `val_accuracy = 82,05%`; *training accuracy* meningkat bertahap dari `63,02%` di Epoch 1 hingga `97,59%` di Epoch 10).

```text
Model: "PureFastText_BiLSTM_DualPool"
┌─────────────────────┬───────────────────┬────────────┬───────────────────────────────┐
│ Layer (type)        │ Output Shape      │    Param # │ Connected to                  │
├─────────────────────┼───────────────────┼────────────┼───────────────────────────────┤
│ input_tokens        │ (None, 80)        │          0 │ -                             │
│ fasttext_embedding  │ (None, 80, 128)   │  2,296,704 │ input_tokens[0][0]            │
│ spatial_dropout     │ (None, 80, 128)   │          0 │ fasttext_embedding[0][0]      │
│ bilstm_layer        │ (None, 80, 256)   │    263,168 │ spatial_dropout[0][0]         │
│ global_avg_pool     │ (None, 256)       │          0 │ bilstm_layer[0][0]            │
│ global_max_pool     │ (None, 256)       │          0 │ bilstm_layer[0][0]            │
│ dual_pool_concat    │ (None, 512)       │          0 │ global_avg_pool, global_max   │
│ dense_hidden        │ (None, 64)        │     32,832 │ dual_pool_concat[0][0]        │
│ dropout_hidden      │ (None, 64)        │          0 │ dense_hidden[0][0]            │
│ output_softmax      │ (None, 3)         │        195 │ dropout_hidden[0][0]          │
└─────────────────────┴───────────────────┴────────────┴───────────────────────────────┘
Total params: 7,778,699 (29.67 MB)
Trainable params: 2,592,899 (9.89 MB)
Non-trainable params: 0 (0.00 B)
Optimizer params: 5,185,800 (19.78 MB)
```

**Contoh Keluaran Model pada Data Pengujian Nyata (Live Inference via FastAPI):**

| Kalimat Masukan (*Input*) | Representasi Token Bersih (*Preprocessing* Netral) | Prediksi Sentimen | *Confidence* |
| :--- | :--- | :---: | :---: |
| `"hapuskan mbg"` | `hapuskan mbg` | **Negatif** | `93,48%` |
| `"hbg lwak g guna"` | `mbg lawak tidak_guna` | **Negatif** | `86,97%` |
| `"wah hebat banget programnya sampai banyak anak keracunan"` | `wah hebat banget programnya sampai banyak anak keracunan` | **Negatif** | `94,47%` |
| `"Parah sih mbg di sekolah adikku hari ini ayamnya bau bgt gak layak makan 😭 @prabowo"` | `parah sih mbg di sekolah adikku hari ini ayamnya bau banget tidak_layak makan` | **Negatif** | `99,91%` |
| `"aku suka mbg tapi ga suka prabowo"` | `aku suka mbg tapi tidak_suka prabowo` | **Negatif** | `83,29%` |
| `"program makan bergizi gratis sangat bagus dan membantu anak sekolah"` | `program makan bergizi gratis sangat bagus dan membantu anak sekolah` | **Positif** | `95,97%` |
| `"Teruskan berjuang...rakyat Indonesia mendukung mu"` | `teruskan berjuang rakyat indonesia mendukung mu` | **Positif** | `99,85%` |

---

### 1.6 Konfigurasi Terpilih & Alasan Pemilihan

Tim memilih **Eksperimen 6 (`Pure FastText Skip-Gram + BiLSTM Dual Global Pooling`, 3 Kelas)** yang diekspor ke [`artifacts/model_sentimen_mbg.keras`](../artifacts/model_sentimen_mbg.keras) dan [`artifacts/tokenizer.pkl`](../artifacts/tokenizer.pkl) karena:
1. **Valid Secara Metodologi ML:** Bebas *data leakage* dan bebas *shortcut* kamus; model benar-benar belajar pola bahasa secara progresif (**Test Accuracy `81,27%`**, **Macro F1 `80,52%`**, melampaui *baseline* `TF-IDF + LogReg` sebesar `78,21%`).
2. **Menangkap Konteks Tanpa Rekayasa Tag:** Kalimat sarkasme (*"wah hebat banget programnya sampai banyak anak keracunan"*) tetap terprediksi **Negatif (`94,47%`)** meskipun token `ironi_hebat` telah dihapus.
3. **Terintegrasi Penuh ke Sistem Web:** Sudah terhubung dengan **Dashboard Web Sentimen MBG** ([`app.py`](../app.py) & [`Dashboard Sentimen MBG.html`](../Dashboard%20Sentimen%20MBG.html)) beserta SQLite (`11.202` komentar: Positif `3.600`, Netral `2.376`, Negatif `5.226`), *Load Komentar Acak*, dan *Batch CSV Prediction*.

### 1.7 Bagian yang Belum Selesai & Rencana Tindak Lanjut

1. **Peningkatan Kualitas Label via AI/LLM & Anotasi Manual (*Ide 2 & Gold Standard*):** Karena [`label_dataset.py`](../label_dataset.py) kini terpisah dan menghasilkan [`dataset_labeled.csv`](../sentimen%20mbg%20dataset/dataset_labeled.csv), rencana berikutnya adalah memanfaatkan model AI kontekstual (seperti Claude) untuk melabeli ulang komentar ambigu/sarkasme halus serta melakukan anotasi manual pada ±300–500 sampel *Test Set* sebagai *human ground truth*.
2. **Evaluasi Ulang Model Pembanding (*Baseline*) pada Dataset `11.202` Terbaru:** Menjalankan ulang *Multinomial Naive Bayes* dan *Logistic Regression* pada `dataset_labeled.csv` agar seluruh tabel perbandingan di laporan akhir bersifat *apple-to-apple*.
3. **Deployment Web & User Acceptance Testing (UAT):** Memublikasikan backend FastAPI + Dashboard Web ke server *cloud/container* dan melakukan uji coba penggunaan akhir bersama pengguna.

---

## 2. Kendala & Solusi *(Bobot 20%)*

### Kendala 1: *Data Leakage* Akibat Duplikasi Lintas Dataset & Urutan Tokenisasi pada PR1
- **Masalah**: Pada PR1, penggabungan `MBG_sentiment_analysis.csv` (`11.375` baris) dan `komentar-mbg.csv` (`15.000` baris) menghasilkan `26.148` baris dengan akurasi semu `90,6%`, serta `Tokenizer` di-*fit* sebelum data di-*split*.
- **Penyebab**: Audit data menunjukkan `komentar-mbg.csv` memiliki `3.625` baris duplikat internal dan `11.357` komentarnya identik dengan `MBG_sentiment_analysis.csv`. Komentar yang sama muncul di *Train* sekaligus *Test Set*.
- **Cara Mengatasi**: Melakukan deduplikasi ketat berbasis kunci komentar dan teks bersih (`drop_duplicates`), mempertahankan metadata (`author`, `likes`, `published_at`) lewat `merge`, serta memindahkan `train_test_split` ke **sebelum** `Tokenizer.fit_on_texts()` dan `FastText()`.
- **Bukti Hasil Perbaikan**: Dataset bersih berkurang dari `26.148` menjadi **`11.202` komentar unik** yang 100% bebas duplikat antar-*split*, sehingga evaluasi model mencerminkan kemampuan generalisasi sebenarnya.

### Kendala 2: Hilangnya Kata Negasi pada Kolom `stopword removal` & Kalimat Kontradiktif
- **Masalah**: Kalimat bermakna terbalik seperti *"jangan takut dukung program..."* atau *"aku suka mbg tapi ga suka prabowo"* salah terlabeli dan salah diprediksi oleh model.
- **Penyebab**: Kolom `stopword removal` bawaan Dataset 1 menghapus 100% kata negasi (`tidak`, `bukan`, `jangan`, `kurang`), padahal kolom `normalisasi` memuat `3.575` kalimat bernegasi.
- **Cara Mengatasi**: Membuat `reconstruct_text_for_labeling()` di [`label_dataset.py`](../label_dataset.py) untuk mengembalikan kata negasi/kontras saat pelabelan, serta [`bind_negations_syntactic()`](../text_preprocessing.py) untuk mengikat token negasi secara sintaktis (`tidak_suka`, `jangan_takut`, `tidak_layak`) pada tahap pelatihan dan inferensi.
- **Bukti Hasil Perbaikan**: Pada uji *live inference* model murni, `"aku suka mbg tapi ga suka prabowo"` diprediksi **Negatif (`83,29%`)** dan `"jangan takut dukung program yang baik untuk rakyat"` diprediksi **Positif (`99,24%`)**.

### Kendala 3: Bias Kamus Leksikon, Kurangnya Kata Kasar/Penolakan, & Salah Klasifikasi *Slang/Typo*
- **Masalah**: Kalimat penolakan dan slang/typo seperti `"hapuskan mbg"` dan `"hbg lwak g guna"` awalnya diprediksi **Netral (`98,4%` & `98,5%`)**, serta ditemukan kata operator `"tidak"` (`3.242` kali) dan `"kurang"` (`124` kali) masuk ke `negative.txt`, sementara `125` kata tumpang tindih di kedua kamus.
- **Penyebab**: Kamus bawaan `ID-OpinionWords` merupakan hasil terjemahan mesin yang belum memuat kata penolakan kebijakan (*hapuskan, bubarkan*), singkatan 1–3 huruf (`g`, `lwak`, `hbg`, `ajg`, `bgst`), serta kata kasar/makian Indonesia & Inggris.
- **Cara Mengatasi**: Merombak kamus lewat [`kamus/update_kamus.py`](../kamus/update_kamus.py) hingga tersisa **`1.117` kata positif** dan **`2.521` kata negatif** murni di tahap pelabelan ([`label_dataset.py`](../label_dataset.py)); melengkapi `SLANG_MAP` dan normalisasi huruf berulang di [`text_preprocessing.py`](../text_preprocessing.py); serta menggunakan **Pure FastText Subword Skip-Gram (`sg=1`)** untuk menangani variasi imbuhan dan *typo*.
- **Bukti Hasil Perbaikan**: `"hapuskan mbg"` kini terprediksi **Negatif (`93,48%`)** dan `"hbg lwak g guna"` terprediksi **Negatif (`86,97%`)**, sedangkan kalimat dukungan `"Teruskan berjuang...rakyat Indonesia mendukung mu"` tetap akurat terprediksi **Positif (`99,85%`)**.

### Kendala 4: Kalimat Sarkasme/Ironi & Inkompatibilitas Versi Python Lokal
- **Masalah**: Kalimat sarkasme (*"wah hebat banget programnya sampai banyak anak keracunan"*) sebelumnya terdeteksi Positif (`74,81%`) karena kemunculan kata `"hebat banget"`. Di sisi lain, Python `3.14` di lingkungan lokal tidak mendukung instalasi `tensorflow`.
- **Penyebab**: Skor leksikon awal memberi bobot sama rata (`+1` vs `-1`) tanpa mengenali konteks bencana di tengah pujian. Sementara itu, TensorFlow hanya mendukung Python $\le 3.12$.
- **Cara Mengatasi**: Menerapkan pembobotan bertingkat (`STRONG_NEGATIVE_WORDS = 3.0`), `INTENSIFIER_WORDS`, serta pembalikan skor pujian ironis pada tahap pelabelan di [`label_dataset.py`](../label_dataset.py) sehingga model BiLSTM mempelajari pola konteksnya dari data latih; untuk kendala environment, tim menyiapkan `.venv` berbasis **Python 3.11** (`tensorflow-cpu 2.21.0`, `gensim 4.4.0`, `fastapi`).
- **Bukti Hasil Perbaikan**: Tanpa tag `ironi_` saat inferensi, kalimat sarkasme `"wah hebat banget programnya sampai banyak anak keracunan"` tetap diprediksi **Negatif (`94,47%`)**, dan seluruh *pipeline* berjalan lancar secara lokal di Python 3.11.

### Kendala 5: *Shortcut Learning* Akibat Injeksi Fitur Leksikon ke dalam *Training Pipeline*
- **Masalah**: Pada Eksperimen 5, model langsung mencapai `val_accuracy = 98,10%` pada Epoch 1 dan langsung berhenti di Epoch 3. Audit kode menunjukkan model mengambil jalan pintas dengan menghafal sinyal kamus.
- **Penyebab**: `script.py` sebelumnya menyatukan tahap pelabelan dan pelatihan, menyuntikkan polaritas kamus ke dimensi `vec[0]`/`vec[1]` pada matriks FastText (*Lexicon Prior*), memasukkan `lexicon_corpus` ke `Tokenizer`, dan menyisipkan token `ironi_` serta duplikasi kata kontras.
- **Cara Mengatasi**: Memisahkan *pipeline* menjadi [`label_dataset.py`](../label_dataset.py) (Tahap 1: menghasilkan `dataset_labeled.csv`), [`text_preprocessing.py`](../text_preprocessing.py) (pembersihan teks netral), dan [`script.py`](../script.py) (Tahap 2: *training* murni tanpa kamus, tanpa `Lexicon Prior`, dan tanpa `ironi_`).
- **Bukti Hasil Perbaikan**: Kurva belajar kini berlangsung alami selama 10 epoch (`63,02%` $\rightarrow$ `97,59%` *train accuracy*) dengan puncak *val accuracy* `82,05%` dan **Test Accuracy murni `81,27%`** pada `1.121` data uji.

---

## 3. Koordinasi Tim *(Bobot 20%)*

### 3.1 Pembagian Pekerjaan, Progress, dan Kontribusi Nyata

| Anggota (NIM) | Pekerjaan yang Ditangani | Progress (%) | Kontribusi Nyata (Bukti File & Hasil) |
| :--- | :--- | :---: | :--- |
| **Bayu Mutawakkil** (`2411522023`) | - **Pengembangan Model**: Implementasi & pengujian model *baseline* Machine Learning klasik (**TF-IDF + Multinomial Naive Bayes** & **TF-IDF + Logistic Regression**) sebagai pembanding bebas *data leakage*, serta penyusunan fungsi *inference* `predict_sentiment()`.<br>- **Integrasi & Dokumentasi**: Membangun REST API **FastAPI** + ekspor prediksi ke **SQLite** & menyusun PRD / Laporan Progress 2. | **100%** *(Model Baseline, Inference API, & Laporan)* | - Eksperimen komparasi *Baseline* (`TF-IDF + LogReg`: **78,21%**; `MNB`: **66,81%**).<br>- Fungsi `predict_sentiment()` & `export_dashboard_database()` di [`script.py`](../script.py).<br>- [`app.py`](../app.py) (`8` endpoint), [`artifacts/dashboard_mbg.db`](../artifacts/dashboard_mbg.db) (`11.202` baris), & [`docs/PRD_Dashboard_Sentimen_MBG.md`](PRD_Dashboard_Sentimen_MBG.md). |
| **Muhammad Habib** (`2411522024`) | - **Pengembangan Model**: Audit & deduplikasi dataset (`26.148` $\rightarrow$ `11.202` unik), perombakan kamus leksikon Indonesia/Inggris, pemisahan *pipeline* pelabelan ([`label_dataset.py`](../label_dataset.py)) & *preprocessing* netral ([`text_preprocessing.py`](../text_preprocessing.py)), serta pelatihan vektor **Pure FastText Skip-Gram (`sg=1`, `128` dim)** tanpa *Lexicon Prior*. | **100%** *(Data, Pipeline Separation, & FastText)* | - [`kamus/update_kamus.py`](../kamus/update_kamus.py), [`kamus/positive.txt`](../kamus/positive.txt) (`1.117` kata), [`kamus/negative.txt`](../kamus/negative.txt) (`2.521` kata).<br>- [`label_dataset.py`](../label_dataset.py), [`text_preprocessing.py`](../text_preprocessing.py), [`dataset_labeled.csv`](../sentimen%20mbg%20dataset/dataset_labeled.csv), & `build_fasttext_embedding_matrix()` di [`script.py`](../script.py). |
| **Ghezy Pramudinata Briliantama** (`2411522036`) | - **Pengembangan Model**: Perancangan arsitektur **BiLSTM (*Dual Global Pooling*)** (`build_bilstm_model()`), eksekusi 6 skenario eksperimen & *hyperparameter tuning* (`spatial_dropout`, `dropout`, `learning_rate`, `ReduceLROnPlateau`, `EarlyStopping`), serta evaluasi *Classification Report* & *Confusion Matrix*.<br>- **Antarmuka**: Desain, pembaruan metrik, & perapihan UI **Dashboard Sentimen MBG**. | **100%** *(Arsitektur BiLSTM, Tuning, Evaluasi, & UI)* | - [`artifacts/model_sentimen_mbg.keras`](../artifacts/model_sentimen_mbg.keras), [`artifacts/tokenizer.pkl`](../artifacts/tokenizer.pkl), [`artifacts/model_metrics.json`](../artifacts/model_metrics.json) (Test Acc **81,27%**).<br>- [`artifacts/confusion_matrix.png`](../artifacts/confusion_matrix.png), [`artifacts/training_history.png`](../artifacts/training_history.png).<br>- [`Dashboard Sentimen MBG.html`](../Dashboard%20Sentimen%20MBG.html). |

### 3.2 Mekanisme Koordinasi & Penanganan Pekerjaan yang Saling Berkaitan

- **Media & Jadwal Pertemuan**: Koordinasi harian via grup **WhatsApp**, sesi *screen-sharing* & *debugging* kode model bersama via **Discord**, serta pertemuan tatap muka rutin untuk peninjauan hasil eksperimen.
- **Alur Integrasi Antaranggota (*Dependency Workflow*)**:
  1. **Tahap Data, Pelabelan Terpisah, & FastText Embedding (Habib)** $\rightarrow$ Finalisasi dataset bersih `11.202` baris di [`label_dataset.py`](../label_dataset.py), *preprocessing* netral di [`text_preprocessing.py`](../text_preprocessing.py), serta pembentukan matriks vektor *Pure FastText Skip-Gram* tanpa *Lexicon Prior* di [`script.py`](../script.py).
  2. **Tahap Eksperimen Baseline vs Deep Learning (Bayu & Ghezy)** $\rightarrow$ **Bayu** menyediakan tolok ukur akurasi model klasik (*TF-IDF + MNB* & *Logistic Regression*), lalu **Ghezy** mengembangkan arsitektur *BiLSTM + Dual Pooling* murni serta melakukan *tuning* hingga melampaui model *baseline* (**81,27%** vs **78,21%**). Perlu dicatat, *baseline* dilatih pada `11.060` data (`1.106` data uji) sedangkan model utama pada `11.202` data (`1.121` data uji), sehingga perbandingan ini belum *apple-to-apple* dan akan dijalankan ulang pada *split* yang sama (lihat Bab 1.7).
  3. **Iterasi Audit & Integrasi Dashboard (Bayu, Habib, & Ghezy)** $\rightarrow$ Saat audit teknis menemukan potensi *shortcut learning* pada Eksperimen 5 (`98,10%` di Epoch 1), tim sepakat memisahkan *pipeline* pelabelan dan pelatihan, melatih ulang model murni (Eksperimen 6), lalu mengintegrasikan artefak model & metrik terbaru ke [`app.py`](../app.py) dan [`Dashboard Sentimen MBG.html`](../Dashboard%20Sentimen%20MBG.html).
