# PRD — Dashboard Analisis Sentimen Opini Publik Program Makan Bergizi Gratis (MBG)

| Item | Keterangan |
| :--- | :--- |
| **Nama Produk** | Dashboard Analisis Sentimen MBG (web) |
| **Versi Dokumen** | 1.0 (Draft) |
| **Tanggal** | 16 November 2026 |
| **Tim** | Kelompok 14 — Bayu Mutawakkil (2411522023), Muhammad Habib (2411522024), Ghezy Pramudinata Briliantama (2411522036) |
| **Mata Kuliah** | Machine Learning |
| **Model Inti** | FastText Subword Embedding + Bidirectional LSTM (BiLSTM) |

---

## 1. Latar Belakang

Program Makan Bergizi Gratis (MBG) banyak dibicarakan di media sosial. Komentar warganet ditulis bebas: banyak bahasa gaul (*slang*), salah ketik, kalimat negasi, dan sindiran. Kalau dibaca satu per satu, ribuan komentar ini tidak bisa diringkas dengan cepat.

Model **FastText + BiLSTM** di `script.py` sudah bisa mengelompokkan komentar menjadi **Positif**, **Netral**, atau **Negatif** beserta tingkat keyakinannya. Dashboard web ini dibuat untuk **menampilkan hasil model dalam bentuk visual yang mudah dibaca** dan **menyediakan fitur uji komentar baru secara langsung**.

## 2. Tujuan Produk

1. Menampilkan ringkasan sentimen publik terhadap Program MBG dalam satu halaman.
2. Memperlihatkan perubahan sentimen dari waktu ke waktu.
3. Menampilkan kata-kata yang paling sering muncul di tiap kelas sentimen.
4. Menyediakan fitur prediksi sentimen untuk satu komentar atau satu file CSV.
5. Menampilkan performa model (akurasi, *precision*, *recall*, F1, *confusion matrix*) sebagai bukti hasil eksperimen Machine Learning.

### Di Luar Cakupan (*Out of Scope*)

- Sistem Pendukung Keputusan (DSS/SAW) dan perankingan prioritas — **sudah dibatalkan**.
- *Scraping* otomatis secara *real-time* dari YouTube/Twitter.
- Sistem login multi-peran yang kompleks (cukup satu akun admin, opsional).
- Melatih ulang model dari dalam dashboard.

## 3. Target Pengguna

| Persona | Kebutuhan |
| :--- | :--- |
| **Dosen / Penguji** | Melihat hasil model, metrik evaluasi, dan mencoba prediksi langsung saat presentasi. |
| **Pengamat Kebijakan / Masyarakat Umum** | Memahami kecenderungan opini publik terhadap MBG secara cepat dan visual. |
| **Tim Pengembang (Admin)** | Mengunggah data komentar baru dan memantau hasil prediksi. |

## 4. Data yang Tersedia

| Sumber | Isi | Jumlah |
| :--- | :--- | :--- |
| `komentar-mbg.csv` | `author`, `comment`, `likes`, `published_at` | 15.000 baris (11.375 unik) |
| `MBG_sentiment_analysis.csv` | `comment` + kolom hasil *preprocessing* | 11.375 baris |
| **Hasil olahan `script.py`** | Teks bersih + label sentimen | **11.060 baris unik** |

Distribusi label saat ini: **Negatif 4.193**, **Netral 3.924**, **Positif 2.943**.

> [!IMPORTANT]
> Fungsi `load_and_preprocess_datasets()` di `script.py` saat ini **membuang kolom `published_at`, `likes`, dan `author`**. Padahal kolom-kolom ini dibutuhkan untuk grafik tren waktu dan daftar komentar teratas. `script.py` perlu diubah agar tetap menyimpan kolom tersebut (bisa digabungkan lewat `comment_key`).

## 5. Kebutuhan Fungsional

### F1 — Halaman Ringkasan (Overview)
| ID | Kebutuhan | Prioritas |
| :--- | :--- | :---: |
| F1.1 | Kartu KPI: total komentar, jumlah & persentase Positif / Netral / Negatif. | Wajib |
| F1.2 | Diagram lingkaran (*donut chart*) distribusi sentimen. | Wajib |
| F1.3 | Grafik garis tren jumlah komentar per sentimen per hari/minggu (berdasarkan `published_at`). | Wajib |
| F1.4 | Filter rentang tanggal yang memengaruhi semua grafik. | Sebaiknya |

### F2 — Analisis Kata
| ID | Kebutuhan | Prioritas |
| :--- | :--- | :---: |
| F2.1 | *Word cloud* terpisah untuk komentar Positif, Netral, dan Negatif. | Wajib |
| F2.2 | Diagram batang 15 kata terbanyak per sentimen. | Wajib |

### F3 — Penjelajah Komentar (Data Explorer)
| ID | Kebutuhan | Prioritas |
| :--- | :--- | :---: |
| F3.1 | Tabel komentar dengan kolom: teks asli, sentimen, *confidence*, tanggal, *likes*. | Wajib |
| F3.2 | Pencarian kata kunci, filter sentimen, dan pengurutan (terbaru / *likes* terbanyak / *confidence*). | Wajib |
| F3.3 | Paginasi (20–50 baris per halaman). | Wajib |
| F3.4 | Ekspor hasil filter ke CSV. | Sebaiknya |

### F4 — Uji Prediksi (Live Prediction)
| ID | Kebutuhan | Prioritas |
| :--- | :--- | :---: |
| F4.1 | Kotak teks untuk memasukkan satu komentar, lalu tampil: teks bersih, label sentimen, *confidence*, dan grafik probabilitas 3 kelas. | Wajib |
| F4.2 | Unggah file CSV (kolom `comment`) untuk prediksi massal, lalu hasilnya bisa diunduh. | Wajib |
| F4.3 | Batas unggah: maksimal 5.000 baris / 5 MB per file. | Wajib |
| F4.4 | Contoh kalimat siap klik (mis. *"aku suka mbg tapi ga suka prabowo"*) untuk demo presentasi. | Sebaiknya |

### F5 — Halaman Performa Model
| ID | Kebutuhan | Prioritas |
| :--- | :--- | :---: |
| F5.1 | Tabel *classification report* (*precision*, *recall*, F1 per kelas + *accuracy*). | Wajib |
| F5.2 | Gambar *confusion matrix* dan kurva *training/validation* (akurasi & *loss*). | Wajib |
| F5.3 | Ringkasan arsitektur model dan *hyperparameter*. | Wajib |
| F5.4 | Tabel perbandingan dengan model *baseline* (Naive Bayes, SVM, Logistic Regression) jika eksperimennya sudah dijalankan. | Opsional |

## 6. Kebutuhan Non-Fungsional

| Aspek | Target |
| :--- | :--- |
| **Kecepatan** | Prediksi 1 komentar < 1 detik; halaman ringkasan termuat < 3 detik. |
| **Prediksi massal** | 1.000 komentar selesai < 15 detik. |
| **Tampilan** | Responsif untuk desktop dan ponsel. |
| **Keamanan** | Validasi tipe & ukuran file unggahan; batasi panjang teks input (maks. 1.000 karakter). |
| **Kompatibilitas** | Chrome, Edge, dan Firefox versi terbaru. |
| **Bahasa** | Antarmuka berbahasa Indonesia. |

## 7. Arsitektur Sistem

```mermaid
flowchart LR
    A["CSV Dataset MBG"] --> B["script.py (training)"]
    B --> C["model_sentimen_mbg.keras + tokenizer.pkl"]
    B --> D["Hasil prediksi 11.060 komentar"]
    D --> E[("Database SQLite / PostgreSQL")]
    C --> F["Backend FastAPI"]
    E --> F
    F -->|"REST API (JSON)"| G["Frontend Web (React + Vite)"]
    H["Pengguna"] --> G
```

### Rekomendasi Teknologi

| Lapisan | Pilihan | Alasan |
| :--- | :--- | :--- |
| **Model** | TensorFlow/Keras, Gensim (FastText) | Sesuai `script.py`. |
| **Backend** | FastAPI (Python 3.11) | Bisa langsung `import` fungsi `predict_sentiment()` dan `clean_text()` dari `script.py`. |
| **Database** | SQLite (pengembangan), PostgreSQL (opsional saat *deploy*) | Ringan, cukup untuk ±11 ribu baris. |
| **Frontend** | React + Vite + Tailwind CSS + Recharts | Grafik interaktif dan tampilan modern. |
| **Word cloud** | `wordcloud` (Python) atau `react-wordcloud` | — |
| **Deploy** | Docker (backend) + Vercel/Netlify (frontend) | Opsional. |

> [!WARNING]
> TensorFlow **belum mendukung Python 3.14** yang terpasang sebagai Python utama di laptop tim. Backend harus dijalankan dengan **Python 3.11** (sudah tersedia di laptop) atau lewat Docker.

> [!TIP]
> Kalau waktu pengerjaan terbatas, **Streamlit** bisa jadi alternatif: semua halaman di atas dapat dibuat dalam satu file Python tanpa memisahkan backend dan frontend. Kekurangannya, tampilan dan kustomisasinya lebih terbatas.

## 8. Rancangan API

| Method | Endpoint | Fungsi |
| :--- | :--- | :--- |
| `GET` | `/api/summary?start=&end=` | Total komentar & distribusi sentimen. |
| `GET` | `/api/trend?granularity=day\|week` | Data tren sentimen per waktu. |
| `GET` | `/api/top-words?sentiment=&limit=15` | Kata terbanyak per sentimen. |
| `GET` | `/api/comments?q=&sentiment=&sort=&page=` | Daftar komentar dengan filter & paginasi. |
| `POST` | `/api/predict` | Prediksi satu komentar. |
| `POST` | `/api/predict-batch` | Prediksi massal dari file CSV. |
| `GET` | `/api/model-metrics` | *Classification report*, *confusion matrix*, info arsitektur. |

Contoh respons `POST /api/predict`:

```json
{
  "teks_asli": "aku suka mbg tapi ga suka prabowo",
  "teks_bersih": "aku suka mbg tapi tidak suka prabowo",
  "sentimen": "Negatif",
  "confidence_pct": 89.77,
  "probabilitas": { "negatif": 0.8977, "netral": 0.0712, "positif": 0.0311 }
}
```

## 9. Rancangan Data (Tabel `comments`)

| Kolom | Tipe | Keterangan |
| :--- | :--- | :--- |
| `id` | INTEGER (PK) | — |
| `author` | TEXT | Nama akun pengomentar. |
| `comment_asli` | TEXT | Teks komentar mentah. |
| `text_bersih` | TEXT | Hasil `clean_text()`. |
| `published_at` | DATETIME | Waktu komentar dibuat. |
| `likes` | INTEGER | Jumlah *likes*. |
| `label_leksikon` | TEXT | Label dari kamus leksikon (*ground truth* semu). |
| `sentimen_prediksi` | TEXT | Label dari model BiLSTM. |
| `prob_negatif`, `prob_netral`, `prob_positif` | REAL | Probabilitas tiap kelas. |
| `sumber` | TEXT | `dataset_1` / `dataset_2` / `upload`. |

## 10. Halaman & Alur Pengguna

```mermaid
flowchart TD
    A["Beranda / Ringkasan"] --> B["Analisis Kata"]
    A --> C["Penjelajah Komentar"]
    A --> D["Uji Prediksi"]
    A --> E["Performa Model"]
    D --> D1["Input 1 komentar"]
    D --> D2["Upload CSV"]
    D2 --> D3["Unduh hasil prediksi"]
```

## 11. Kriteria Keberhasilan

| Indikator | Target |
| :--- | :--- |
| Semua fitur berprioritas **Wajib** berjalan. | 100% |
| Akurasi model BiLSTM pada *test set*. | ≥ 80% (dilaporkan apa adanya dari hasil *training*). |
| Demo prediksi langsung lancar saat presentasi. | Tanpa *error* |
| Waktu respons prediksi satu komentar. | < 1 detik |

> [!NOTE]
> Model BiLSTM **belum pernah dilatih di laptop tim** karena masalah versi Python. Angka 78,21% yang pernah keluar berasal dari model pembanding TF-IDF + Logistic Regression, **bukan** dari BiLSTM. Angka akurasi BiLSTM untuk dashboard dan laporan harus diambil dari hasil *training* yang sebenarnya.

## 12. Risiko & Mitigasi

| Risiko | Dampak | Mitigasi |
| :--- | :--- | :--- |
| Label berasal dari kamus leksikon, bukan anotasi manusia. | Akurasi model mencerminkan kemiripan dengan kamus, bukan kebenaran mutlak. | Cantumkan keterbatasan ini di halaman Performa Model; opsional: validasi manual ±200 sampel. |
| Komentar satir/sarkasme salah klasifikasi. | Prediksi keliru pada kalimat sindiran. | Tampilkan *confidence*; beri catatan keterbatasan di UI. |
| TensorFlow tidak jalan di Python 3.14. | Backend gagal dijalankan. | Gunakan Python 3.11 / Docker. |
| Model `.keras` berukuran besar dan lambat dimuat. | Server lambat saat pertama dijalankan. | Muat model sekali saat *startup* FastAPI. |
| File CSV unggahan tidak sesuai format. | Prediksi massal gagal. | Validasi nama kolom, ukuran, dan *encoding* sebelum diproses. |

## 13. Rencana Pengerjaan & Pembagian Tugas (Usulan)

| Minggu | Kegiatan | Penanggung Jawab |
| :---: | :--- | :--- |
| 1 | Ubah `script.py` agar menyimpan `published_at`/`likes`/`author`; latih BiLSTM di Python 3.11; ekspor hasil prediksi ke database. | Muhammad Habib (Modeling) |
| 2 | Bangun backend FastAPI + seluruh endpoint. | Bayu Mutawakkil |
| 2–3 | Bangun frontend: Ringkasan, Analisis Kata, Penjelajah Komentar. | Bayu Mutawakkil / Ghezy |
| 3 | Halaman Uji Prediksi & Performa Model. | Ghezy Pramudinata (Evaluasi & Dokumentasi) |
| 4 | Pengujian, perbaikan *bug*, *deploy*, dan penyusunan laporan akhir. | Seluruh tim |

## 14. Pertanyaan Terbuka

1. Apakah dashboard cukup berjalan lokal saat presentasi, atau harus di-*deploy* online?
2. Teknologi frontend: React (lebih fleksibel) atau Streamlit (lebih cepat dibuat)?
3. Apakah perlu login admin untuk fitur unggah CSV?
4. Apakah tabel perbandingan model *baseline* akan ditampilkan di dashboard?
