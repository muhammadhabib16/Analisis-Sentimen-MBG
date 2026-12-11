# Pipeline Model Sentimen MBG — Siap Copy-Paste ke Google Colab

Dokumen ini berisi script *end-to-end* **Dashboard Analisis Sentimen Program Makan Bergizi Gratis (MBG)** menggunakan **Pure FastText Subword Embedding + Bidirectional LSTM (Dual Global Pooling)** yang dibagi per sel (`Cell 1` – `Cell 11`) agar mudah disalin satu per satu ke **Google Colab**.

> **Catatan Alur:** Tahap pelabelan (`Cell 5`) dipisahkan secara tegas dari tahap pelatihan (`Cell 6` – `Cell 8`) agar model belajar murni dari teks tanpa *shortcut* kamus (*Lexicon Prior* / tag `ironi_`).

---

## Cell 1 — Install Library & Import Dependensi

```python
!pip install -q gensim

import json
import os
import pickle
import re
import sqlite3
from collections import Counter
from functools import lru_cache

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import seaborn as sns
import tensorflow as tf
from gensim.models import FastText
from keras.callbacks import EarlyStopping, ReduceLROnPlateau
from keras.layers import (
    Bidirectional,
    Concatenate,
    Dense,
    Dropout,
    Embedding,
    GlobalAveragePooling1D,
    GlobalMaxPooling1D,
    Input,
    LSTM,
    SpatialDropout1D,
)
from keras.models import Model, load_model
from keras.optimizers import Adam
from keras.src.legacy.preprocessing.text import Tokenizer
from keras.utils import pad_sequences
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, classification_report, confusion_matrix, f1_score
from sklearn.model_selection import train_test_split
from sklearn.naive_bayes import MultinomialNB
from sklearn.utils.class_weight import compute_class_weight

print("TensorFlow:", tf.__version__)
print("GPU tersedia:", tf.config.list_physical_devices("GPU"))
```

---

## Cell 2 — Konfigurasi Path & Mount Google Drive (atau Upload Manual)

Pilih salah satu: **Mount Google Drive** (direkomendasikan) atau **Upload langsung** ke `/content/`.

```python
# Opsi A: Mount Google Drive (sesuaikan BASE_DIR dengan folder Anda di Drive)
from google.colab import drive
drive.mount("/content/drive")

BASE_DIR = "/content/drive/MyDrive/TB_ML"  # <-- ubah sesuai lokasi folder di Drive Anda
DATASET_DIR = os.path.join(BASE_DIR, "sentimen mbg dataset")
KAMUS_DIR = os.path.join(BASE_DIR, "kamus")
ARTIFACTS_DIR = os.path.join(BASE_DIR, "artifacts")
os.makedirs(DATASET_DIR, exist_ok=True)
os.makedirs(ARTIFACTS_DIR, exist_ok=True)

# Opsi B: Jika tidak pakai Drive, cukup uncomment 3 baris di bawah & upload file CSV ke /content/
# DATASET_DIR = "/content"
# KAMUS_DIR = "/content/kamus"
# ARTIFACTS_DIR = "/content/artifacts"
# os.makedirs(ARTIFACTS_DIR, exist_ok=True)

FILE_DF1 = os.path.join(DATASET_DIR, "MBG_sentiment_analysis.csv")
FILE_DF2 = os.path.join(DATASET_DIR, "komentar-mbg.csv")
FILE_DF3 = os.path.join(DATASET_DIR, "DatasetMBG.csv")  # Data X/Twitter (99,5% relevan MBG)
LABELED_CSV = os.path.join(DATASET_DIR, "dataset_labeled.csv")

# Pengaturan penyaringan topik
DROP_OFFTOPIC_TIO = True   # Buang komentar Tio/BEM yang tidak menyebut MBG
STRICT_MBG = False         # Set True jika hanya ingin komentar yang 100% eksplisit menyebut MBG

# Hyperparameter Global
VOCAB_SIZE = 30000
EMBEDDING_DIM = 128
MAX_LEN = 80
BILSTM_UNITS = 128
SPATIAL_DROPOUT = 0.20
DROPOUT_RATE = 0.30
BATCH_SIZE = 32
EPOCHS = 15
LEARNING_RATE = 1e-3
RANDOM_STATE = 42

LABEL_MAPPING = {"Negatif": 0, "Netral": 1, "Positif": 2}
ID_TO_LABEL = {0: "Negatif", 1: "Netral", 2: "Positif"}
```

---

## Cell 3 — Exploratory Data Analysis (EDA) Dataset Mentah

```python
df1 = pd.read_csv(FILE_DF1)
df2 = pd.read_csv(FILE_DF2)
df3 = pd.read_csv(FILE_DF3) if os.path.exists(FILE_DF3) else None

print("=" * 65)
print("EXPLORATORY DATA ANALYSIS (EDA) — DATASET MENTAH MULTI-PLATFORM")
print("=" * 65)
print(f"Dataset 1 (YouTube - MBG_sentiment_analysis.csv) : {df1.shape[0]:,} baris x {df1.shape[1]} kolom")
print(f"Dataset 2 (YouTube - komentar-mbg.csv)           : {df2.shape[0]:,} baris x {df2.shape[1]} kolom")
if df3 is not None:
    print(f"Dataset 3 (X/Twitter - DatasetMBG.csv)           : {df3.shape[0]:,} baris x {df3.shape[1]} kolom")
print(f"Total mentah gabungan                            : {len(df1) + len(df2) + (len(df3) if df3 is not None else 0):,} baris")

print("\nMissing values Dataset 1:\n", df1.isna().sum())
print("\nMissing values Dataset 2:\n", df2.isna().sum())

k1 = set(df1["comment"].dropna().astype(str).str.strip())
k2_series = df2["comment"].dropna().astype(str).str.strip()
dup_internal_df2 = k2_series.duplicated().sum()
overlap_12 = len(k1.intersection(set(k2_series)))

print(f"\nDuplikat internal di Dataset 2         : {dup_internal_df2:,} baris")
print(f"Tumpang tindih komentar df1 & df2      : {overlap_12:,} komentar unik")

# Cek relevansi topik MBG vs noise Tio/BEM
MBG_TOPIC_REGEX = r"\b(?:mbg|makan|bergizi|gizi|gratis|katering|dapur|porsi|menu|keracunan|basi|siswa|sekolah|susu|anggaran|program)\b"
OFFTOPIC_TIO_REGEX = r"\b(?:tio|tyo|bem|ugm|mahasiswa|ketua)\b"
yt_txt = df1["comment"].dropna().astype(str).str.lower()
print(f"\nRelevansi MBG pada YouTube (df1)       : {yt_txt.str.contains(MBG_TOPIC_REGEX, regex=True).mean()*100:.1f}%")
print(f"Menyebut Tio/BEM pada YouTube (df1)    : {yt_txt.str.contains(OFFTOPIC_TIO_REGEX, regex=True).mean()*100:.1f}%")
if df3 is not None:
    tw_txt = df3["full_text"].dropna().astype(str).str.lower()
    print(f"Relevansi MBG pada X/Twitter (df3)     : {tw_txt.str.contains(MBG_TOPIC_REGEX, regex=True).mean()*100:.1f}%")
    print(f"Menyebut Tio/BEM pada X/Twitter (df3)  : {tw_txt.str.contains(OFFTOPIC_TIO_REGEX, regex=True).mean()*100:.1f}%")

# Distribusi panjang kata komentar
word_lens = df1["comment"].dropna().astype(str).apply(lambda x: len(x.split()))
print("\nStatistik Panjang Komentar (jumlah kata):")
print(word_lens.describe(percentiles=[0.5, 0.75, 0.9, 0.95, 0.99]))

plt.figure(figsize=(10, 4))
sns.histplot(word_lens.clip(upper=100), bins=40, kde=True, color="#4f46e5")
plt.axvline(MAX_LEN, color="#ef4444", linestyle="--", label=f"MAX_LEN = {MAX_LEN}")
plt.title("Distribusi Panjang Komentar (Dibatasi 100 Kata)")
plt.xlabel("Jumlah Kata")
plt.ylabel("Frekuensi")
plt.legend()
plt.grid(True, linestyle="--", alpha=0.4)
plt.show()

print("\nContoh 5 Komentar Mentah:")
display(df2[["author", "comment", "likes", "published_at"]].head(5))
```

---

## Cell 4 — Utilitas Preprocessing Teks Netral (Tanpa Kamus Sentimen)

```python
NEGATION_WORDS = {
    "tidak", "bukan", "jangan", "kurang", "gak", "nggak", "ngga", "ga", "tak", "belum"
}

NON_NEGATION_FOLLOWERS = {
    "dan", "atau", "yang", "di", "ke", "dari", "untuk", "buat", "dengan",
    "tapi", "namun", "padahal", "tetapi", "karena", "jika", "kalau", "ini", "itu"
}

SLANG_MAP = {
    "yg": "yang", "jgn": "jangan", "jngn": "jangan", "dont": "jangan",
    "g": "tidak", "ga": "tidak", "gak": "tidak", "nggak": "tidak", "ngga": "tidak",
    "gk": "tidak", "gx": "tidak", "tdk": "tidak", "tak": "tidak", "ndak": "tidak",
    "kagak": "tidak", "kaga": "tidak", "kgk": "tidak", "ora": "tidak", "no": "tidak",
    "bkn": "bukan", "krg": "kurang", "blm": "belum", "blom": "belum",
    "bnyk": "banyak", "lbh": "lebih", "org": "orang", "sj": "saja", "aja": "saja",
    "lg": "lagi", "tsb": "tersebut", "dgn": "dengan", "utk": "untuk", "buat": "untuk",
    "krn": "karena", "kalo": "kalau", "kl": "kalau", "dr": "dari", "sdh": "sudah",
    "udh": "sudah", "udah": "sudah", "bgt": "banget", "bngt": "banget", "dlm": "dalam",
    "tp": "tapi", "tpi": "tapi", "sy": "saya", "aq": "aku", "gw": "saya", "gue": "saya",
    "lu": "kamu", "lo": "kamu",
    "ajg": "anjing", "anjg": "anjing", "anjrit": "anjing", "bgst": "bangsat", "bngst": "bangsat",
    "bjngn": "bajingan", "gblk": "goblok", "gblg": "goblok", "gblok": "goblok", "tll": "tolol",
    "bgo": "bodoh", "kntl": "kontol", "ktl": "kontol", "mmk": "memek", "ppk": "pepek",
    "jmbt": "jembut", "jmbd": "jembut", "pler": "peler", "bcd": "bacot", "bacod": "bacot",
    "lwak": "lawak", "lwk": "lawak", "hbg": "mbg", "wtf": "fuck",
    "krp": "korup", "krpsi": "korupsi", "bgs": "bagus", "mntp": "mantap",
    "mksh": "terimakasih", "thx": "terimakasih", "tq": "terimakasih",
    "prbw": "prabowo", "brgizi": "bergizi"
}


def clean_text_basic(text: str) -> str:
    """Case folding, hapus URL/mention/angka/simbol, normalisasi huruf berulang & slang."""
    if pd.isna(text):
        return ""
    text = str(text).lower()
    text = re.sub(r"http\S+|www\S+|https\S+", "", text, flags=re.MULTILINE)
    text = re.sub(r"@\w+|#\w+", "", text)
    text = re.sub(r"\d+", "", text)
    text = re.sub(r"[^\w\s]", " ", text)
    text = re.sub(r"(.)\1{2,}", r"\1", text)
    words = [SLANG_MAP.get(w, w) for w in text.split()]
    return " ".join(words).strip()


def bind_negations_syntactic(text: str) -> str:
    """Mengikat kata negasi dengan kata tepat di depannya secara sintaktis (tanpa kamus sentimen)."""
    words = str(text).split()
    out = []
    i = 0
    while i < len(words):
        w = words[i]
        if (
            w in NEGATION_WORDS
            and i + 1 < len(words)
            and words[i + 1] not in NEGATION_WORDS
            and words[i + 1] not in NON_NEGATION_FOLLOWERS
        ):
            out.append(f"{w}_{words[i + 1]}")
            i += 2
        else:
            out.append(w)
            i += 1
    return " ".join(out).strip()


def clean_text(text: str) -> str:
    return bind_negations_syntactic(clean_text_basic(text))

# Uji cepat preprocessing
contoh = "Parah sih hbg di sekolah ayamnya bau bgt gak layak makan 😭 @prabowo"
print("Asli  :", contoh)
print("Bersih:", clean_text(contoh))
```

---

## Cell 5 — Tahap 1: Deduplikasi & Pelabelan Terpisah (`dataset_labeled.csv`)

> **Lewati sel ini** jika Anda sudah memiliki file `dataset_labeled.csv` (misalnya hasil pelabelan AI/manual) di folder `DATASET_DIR`.

```python
CONTRAST_WORDS = {"tapi", "namun", "padahal", "sayangnya", "malah", "tetapi"}
INTENSIFIER_WORDS = {"sangat", "banget", "terlalu", "parah", "paling", "beneran", "sungguh", "amat"}
STRONG_NEGATIVE_WORDS = {
    "hapus", "hapuskan", "bubarkan", "bubar", "batalkan", "batal", "hentikan", "stop", "tolak", "boikot",
    "keracunan", "racun", "beracun", "basi", "berulat", "ulat", "belatung", "diare", "muntah", "busuk",
    "koruptor", "korupsi", "maling", "rampok", "garong", "tilep", "sunat",
    "anjing", "asu", "babi", "bangsat", "bajingan", "brengsek", "keparat", "biadab", "najis",
    "goblok", "tolol", "bodoh", "bego", "dungu", "idiot", "bacot", "jancok", "jancuk",
    "kontol", "memek", "pepek", "jembut", "peler", "ngentot", "perek", "lonte", "pelacur",
    "fuck", "fucking", "shit", "bullshit", "asshole", "bitch", "bastard", "cunt", "motherfucker",
    "sampah", "ampas", "hancur", "bobrok", "gagal", "lawak", "badut", "omdo", "omon", "pencitraan"
}
SARCASM_PRAISE_WORDS = {
    "bagus", "hebat", "mantap", "keren", "jenius", "sukses", "brilian", "luar", "terbaik", "pintar", "cerdas"
}
IRONY_TRIGGERS = STRONG_NEGATIVE_WORDS | {"bocor", "utang", "hutang", "sengsara", "menderita", "puskesmas", "gimik"}


def load_lexicon(kamus_dir=KAMUS_DIR):
    pos_path = os.path.join(kamus_dir, "positive.txt")
    neg_path = os.path.join(kamus_dir, "negative.txt")
    if os.path.exists(pos_path) and os.path.exists(neg_path):
        with open(pos_path, "r", encoding="utf-8") as f:
            pos_words = set(line.strip().lower() for line in f if line.strip())
        with open(neg_path, "r", encoding="utf-8") as f:
            neg_words = set(line.strip().lower() for line in f if line.strip())
    else:
        import requests
        url_pos = "https://raw.githubusercontent.com/masdevid/ID-OpinionWords/master/positive.txt"
        url_neg = "https://raw.githubusercontent.com/masdevid/ID-OpinionWords/master/negative.txt"
        pos_words = set(line.strip().lower() for line in requests.get(url_pos, timeout=15).text.splitlines() if line.strip())
        neg_words = set(line.strip().lower() for line in requests.get(url_neg, timeout=15).text.splitlines() if line.strip())
    overlap = pos_words.intersection(neg_words)
    return (pos_words - overlap) - NEGATION_WORDS, (neg_words - overlap) - NEGATION_WORDS


POSITIVE_WORDS, NEGATIVE_WORDS = load_lexicon()
print(f"Kamus Positif: {len(POSITIVE_WORDS)} kata | Kamus Negatif: {len(NEGATIVE_WORDS)} kata")


@lru_cache(maxsize=30000)
def get_word_polarity(word: str) -> int:
    if word in POSITIVE_WORDS:
        return 1
    if word in NEGATIVE_WORDS:
        return -1
    stems = [word]
    for suf in ("nya", "kan", "an", "i"):
        if word.endswith(suf) and len(word) - len(suf) >= 4:
            stems.append(word[:-len(suf)])
    for s in list(stems):
        for pref in ("meng", "meny", "mem", "men", "me", "peng", "pen", "pem", "pe", "di", "ter", "ber"):
            if s.startswith(pref) and len(s) - len(pref) >= 4:
                stems.append(s[len(pref):])
    for cand in stems[1:]:
        if cand in POSITIVE_WORDS:
            return 1
        if cand in NEGATIVE_WORDS:
            return -1
    return 0


def bind_negations_for_labeling(text: str) -> str:
    words = str(text).split()
    out, i = [], 0
    while i < len(words):
        w = words[i]
        if w in NEGATION_WORDS and i + 1 < len(words) and get_word_polarity(words[i + 1]) != 0:
            out.append(f"{w}_{words[i + 1]}")
            i += 2
        elif w in NEGATION_WORDS and i + 2 < len(words) and get_word_polarity(words[i + 2]) != 0:
            out.extend([words[i + 1], f"{w}_{words[i + 2]}"])
            i += 3
        else:
            out.append(w)
            i += 1
    return " ".join(out).strip()


def reconstruct_text_for_labeling(row: pd.Series) -> str:
    norm_text = clean_text_basic(row.get("normalisasi", ""))
    sw_text = clean_text_basic(row.get("stopword removal", ""))
    if not norm_text:
        return bind_negations_for_labeling(sw_text)
    if not sw_text:
        return bind_negations_for_labeling(norm_text)
    sw_vocab = set(sw_text.split())
    kept = [w for w in norm_text.split() if (w in sw_vocab or w in NEGATION_WORDS or w in CONTRAST_WORDS)]
    return bind_negations_for_labeling(" ".join(kept))


def score_sentiment_lexicon(text: str) -> str:
    if not isinstance(text, str):
        return "Netral"
    tokens = text.split()
    has_sarcastic_praise = any(t in IRONY_TRIGGERS for t in tokens) and any(t in SARCASM_PRAISE_WORDS for t in tokens)
    pos_score, neg_score, clause_w, boost = 0.0, 0.0, 1.0, 1.0
    for tok in tokens:
        if tok in CONTRAST_WORDS:
            clause_w, boost = 2.0, 1.0
            continue
        if tok in INTENSIFIER_WORDS:
            boost = 1.5
            continue
        cur_w, boost = clause_w * boost, 1.0
        if "_" in tok:
            p0, p1 = tok.split("_", 1)
            if p0 in NEGATION_WORDS:
                pol = get_word_polarity(p1)
                if pol == 1:
                    neg_score += cur_w * 1.5
                elif pol == -1:
                    pos_score += cur_w
                continue
        if tok in STRONG_NEGATIVE_WORDS:
            neg_score += cur_w * 3.0
            continue
        pol = get_word_polarity(tok)
        if pol == 1:
            if has_sarcastic_praise and tok in SARCASM_PRAISE_WORDS:
                neg_score += cur_w * 2.0
            else:
                pos_score += cur_w
        elif pol == -1:
            neg_score += cur_w * 1.2
    if pos_score > neg_score:
        return "Positif"
    if neg_score > pos_score:
        return "Negatif"
    return "Netral"


def parse_twitter_date(val) -> str:
    if pd.isna(val) or not str(val).strip():
        return ""
    dt = pd.to_datetime(val, format="%a %b %d %H:%M:%S %z %Y", errors="coerce")
    if pd.isna(dt):
        dt = pd.to_datetime(val, errors="coerce")
    return dt.strftime("%Y-%m-%dT%H:%M:%SZ") if not pd.isna(dt) else str(val)


# Gabung YouTube + X/Twitter, filter noise Tio/BEM, deduplikasi, & beri label
df2_u = df2.dropna(subset=["comment"]).copy()
df2_u["comment_key"] = df2_u["comment"].astype(str).str.strip()
df2_u = df2_u.drop_duplicates(subset=["comment_key"])

df1_v = df1.dropna(subset=["comment"]).copy()
df1_v["comment_key"] = df1_v["comment"].astype(str).str.strip()
df1_v["text_for_labeling"] = df1_v.apply(reconstruct_text_for_labeling, axis=1)
df1_v["text_bersih"] = df1_v["comment"].apply(clean_text)
df1_v = df1_v[(df1_v["text_for_labeling"] != "") & (df1_v["text_bersih"] != "")]
df1_m = df1_v.merge(df2_u[["comment_key", "author", "likes", "published_at"]], on="comment_key", how="left")

df2_only = df2_u[~df2_u["comment_key"].isin(set(df1_v["comment_key"]))].copy()
df2_only["text_for_labeling"] = df2_only["comment"].apply(lambda t: bind_negations_for_labeling(clean_text_basic(t)))
df2_only["text_bersih"] = df2_only["comment"].apply(clean_text)
df2_only = df2_only[(df2_only["text_for_labeling"] != "") & (df2_only["text_bersih"] != "")]

frames = [
    pd.DataFrame({
        "author": df1_m["author"].fillna("@anonim"),
        "comment_asli": df1_m["comment"],
        "text_bersih": df1_m["text_bersih"],
        "text_for_labeling": df1_m["text_for_labeling"],
        "published_at": df1_m["published_at"],
        "likes": df1_m["likes"].fillna(0).astype(int),
        "sumber": "youtube_1",
    }),
    pd.DataFrame({
        "author": df2_only["author"].fillna("@anonim"),
        "comment_asli": df2_only["comment"],
        "text_bersih": df2_only["text_bersih"],
        "text_for_labeling": df2_only["text_for_labeling"],
        "published_at": df2_only["published_at"],
        "likes": df2_only["likes"].fillna(0).astype(int),
        "sumber": "youtube_2",
    }),
]

if df3 is not None:
    df3_v = df3.dropna(subset=["full_text"]).copy()
    df3_v["text_for_labeling"] = df3_v["full_text"].apply(lambda t: bind_negations_for_labeling(clean_text_basic(t)))
    df3_v["text_bersih"] = df3_v["full_text"].apply(clean_text)
    df3_v = df3_v[(df3_v["text_for_labeling"] != "") & (df3_v["text_bersih"] != "")]
    authors_tw = df3_v["username"].fillna("anonim").astype(str).apply(lambda u: u if u.startswith("@") else f"@{u}")
    frames.append(pd.DataFrame({
        "author": authors_tw,
        "comment_asli": df3_v["full_text"],
        "text_bersih": df3_v["text_bersih"],
        "text_for_labeling": df3_v["text_for_labeling"],
        "published_at": df3_v["created_at"].apply(parse_twitter_date),
        "likes": df3_v["favorite_count"].fillna(0).astype(int),
        "sumber": "twitter_mbg",
    }))

df_all = pd.concat(frames, ignore_index=True).drop_duplicates(subset=["text_bersih"]).reset_index(drop=True)

txt_low = df_all["comment_asli"].astype(str).str.lower()
has_mbg = txt_low.str.contains(MBG_TOPIC_REGEX, regex=True)
has_tio = txt_low.str.contains(OFFTOPIC_TIO_REGEX, regex=True)
if STRICT_MBG:
    df_all = df_all[has_mbg].reset_index(drop=True)
elif DROP_OFFTOPIC_TIO:
    before = len(df_all)
    df_all = df_all[~(has_tio & ~has_mbg)].reset_index(drop=True)
    print(f"Noise Tio/BEM tanpa MBG dibuang: {before - len(df_all):,} baris -> tersisa {len(df_all):,} baris")

df_all.insert(0, "id", range(1, len(df_all) + 1))
df_all["sentiment_label"] = df_all["text_for_labeling"].apply(score_sentiment_lexicon)
df_all["label"] = df_all["sentiment_label"].map(LABEL_MAPPING)
df_all["label_source"] = "lexicon"

cols_out = ["id", "author", "comment_asli", "published_at", "likes", "sumber", "sentiment_label", "label", "label_source"]
df_all[cols_out].to_csv(LABELED_CSV, index=False, encoding="utf-8")

print(f"Dataset berlabel disimpan di: {LABELED_CSV} ({len(df_all):,} baris unik)")
print(df_all["sentiment_label"].value_counts())

plt.figure(figsize=(6, 4))
sns.countplot(x="sentiment_label", data=df_all, order=["Negatif", "Netral", "Positif"], palette=["#f43f5e", "#f59e0b", "#10b981"])
plt.title("Distribusi Kelas Sentimen (dataset_labeled.csv)")
plt.xlabel("Sentimen")
plt.ylabel("Jumlah Komentar")
plt.show()
```

---

## Cell 6 — Tahap 2: Load `dataset_labeled.csv`, Cleaning Netral, & Split 80:10:10

Mulai dari sel ini ke bawah, **tidak ada lagi penggunaan kamus/leksikon sama sekali**.

```python
df = pd.read_csv(LABELED_CSV)
if "sentiment_label" not in df.columns and "sentimen" in df.columns:
    df["sentiment_label"] = df["sentimen"]

df = df.dropna(subset=["comment_asli", "sentiment_label"]).copy()
df["sentiment_label"] = df["sentiment_label"].astype(str).str.strip().str.capitalize()
df = df[df["sentiment_label"].isin(LABEL_MAPPING)].copy()
df["text_bersih"] = df["comment_asli"].apply(clean_text)
df = df[df["text_bersih"] != ""].drop_duplicates(subset=["text_bersih"]).reset_index(drop=True)
df["label"] = df["sentiment_label"].map(LABEL_MAPPING).astype(int)

X_text = df["text_bersih"].to_numpy(dtype=object)
y = df["label"].to_numpy(dtype=np.int64)

# Stratified Split 80:10:10 SEBELUM fitting Tokenizer & FastText
X_train_text, X_temp_text, y_train, y_temp = train_test_split(
    X_text, y, test_size=0.2, random_state=RANDOM_STATE, stratify=y
)
X_val_text, X_test_text, y_val, y_test = train_test_split(
    X_temp_text, y_temp, test_size=0.5, random_state=RANDOM_STATE, stratify=y_temp
)

weights_arr = compute_class_weight("balanced", classes=np.unique(y_train), y=y_train)
class_weights = {i: float(w) for i, w in enumerate(weights_arr)}

print(f"Total data valid : {len(df):,}")
print(f"Train            : {len(X_train_text):,}")
print(f"Validation       : {len(X_val_text):,}")
print(f"Test             : {len(X_test_text):,}")
print(f"Class weights    : {class_weights}")
```

---

## Cell 7 — Tokenisasi & Pelatihan Pure FastText Skip-Gram (`sg=1`)

```python
# Tokenizer hanya di-fit pada X_train_text (bebas vocabulary leakage)
tokenizer = Tokenizer(
    num_words=VOCAB_SIZE,
    oov_token="<OOV>",
    filters='!"#$%&()*+,-./:;<=>?@[\\]^`{|}~\t\n'
)
tokenizer.fit_on_texts(list(X_train_text))

X_train = pad_sequences(tokenizer.texts_to_sequences(X_train_text), maxlen=MAX_LEN, padding="post", truncating="post")
X_val = pad_sequences(tokenizer.texts_to_sequences(X_val_text), maxlen=MAX_LEN, padding="post", truncating="post")
X_test = pad_sequences(tokenizer.texts_to_sequences(X_test_text), maxlen=MAX_LEN, padding="post", truncating="post")

actual_vocab_size = min(VOCAB_SIZE, len(tokenizer.word_index) + 1)
print(f"Actual vocab size: {actual_vocab_size:,}")

# Pure FastText Skip-Gram (tanpa Lexicon Prior)
sentences = [str(t).split() for t in X_train_text]
ft_model = FastText(
    sentences=sentences,
    vector_size=EMBEDDING_DIM,
    window=5,
    min_count=1,
    sg=1,
    min_n=3,
    max_n=6,
    workers=4,
    epochs=15,
    seed=RANDOM_STATE
)

embedding_matrix = np.zeros((actual_vocab_size, EMBEDDING_DIM), dtype=np.float32)
for word, idx in tokenizer.word_index.items():
    if idx < actual_vocab_size:
        embedding_matrix[idx] = ft_model.wv[word]

print("Embedding matrix shape:", embedding_matrix.shape)
```

---

## Cell 8 — Pembangunan Arsitektur `PureFastText_BiLSTM_DualPool` & Training

```python
tf.keras.utils.set_random_seed(RANDOM_STATE)

inp = Input(shape=(MAX_LEN,), name="input_tokens")
x = Embedding(
    input_dim=actual_vocab_size,
    output_dim=EMBEDDING_DIM,
    weights=[embedding_matrix],
    trainable=True,
    name="fasttext_embedding"
)(inp)
x = SpatialDropout1D(SPATIAL_DROPOUT, name="spatial_dropout")(x)
x = Bidirectional(LSTM(BILSTM_UNITS, return_sequences=True), name="bilstm_layer")(x)

avg_pool = GlobalAveragePooling1D(name="global_avg_pool")(x)
max_pool = GlobalMaxPooling1D(name="global_max_pool")(x)
x = Concatenate(name="dual_pool_concat")([avg_pool, max_pool])

x = Dense(64, activation="relu", name="dense_hidden")(x)
x = Dropout(DROPOUT_RATE, name="dropout_hidden")(x)
out = Dense(3, activation="softmax", name="output_softmax")(x)

model = Model(inputs=inp, outputs=out, name="PureFastText_BiLSTM_DualPool")
model.compile(
    loss="sparse_categorical_crossentropy",
    optimizer=Adam(learning_rate=LEARNING_RATE),
    metrics=["accuracy"]
)
model.summary()

early_stopping = EarlyStopping(monitor="val_accuracy", mode="max", patience=4, restore_best_weights=True)
lr_scheduler = ReduceLROnPlateau(monitor="val_loss", factor=0.5, patience=2, min_lr=1e-4, verbose=1)

history = model.fit(
    X_train, y_train,
    epochs=EPOCHS,
    batch_size=BATCH_SIZE,
    validation_data=(X_val, y_val),
    class_weight=class_weights,
    callbacks=[early_stopping, lr_scheduler],
    verbose=1
)
```

---

## Cell 9 — Evaluasi Model (Classification Report, Confusion Matrix, & Kurva Training)

```python
y_pred_probs = model.predict(X_test)
y_pred = np.argmax(y_pred_probs, axis=1)

target_names = ["Negatif (0)", "Netral (1)", "Positif (2)"]
print("=== CLASSIFICATION REPORT (TEST SET) ===")
print(classification_report(y_test, y_pred, target_names=target_names, digits=4))
print(f"Test Accuracy: {accuracy_score(y_test, y_pred):.4f}")

# 1. Kurva Training vs Validation
fig, axes = plt.subplots(1, 2, figsize=(14, 5))
axes[0].plot(history.history["accuracy"], label="Train Accuracy", marker="o")
axes[0].plot(history.history["val_accuracy"], label="Val Accuracy", marker="o")
axes[0].set_title("Kurva Akurasi Training vs Validation (Pure FastText + BiLSTM)")
axes[0].set_xlabel("Epoch")
axes[0].set_ylabel("Accuracy")
axes[0].legend()
axes[0].grid(True, linestyle="--", alpha=0.5)

axes[1].plot(history.history["loss"], label="Train Loss", marker="o")
axes[1].plot(history.history["val_loss"], label="Val Loss", marker="o")
axes[1].set_title("Kurva Loss Training vs Validation (Pure FastText + BiLSTM)")
axes[1].set_xlabel("Epoch")
axes[1].set_ylabel("Loss")
axes[1].legend()
axes[1].grid(True, linestyle="--", alpha=0.5)

plt.tight_layout()
plt.savefig(os.path.join(ARTIFACTS_DIR, "training_history.png"), dpi=150)
plt.show()

# 2. Confusion Matrix
conf_matrix = confusion_matrix(y_test, y_pred)
plt.figure(figsize=(7, 5.5))
sns.heatmap(
    conf_matrix, annot=True, fmt="d", cmap="Blues",
    xticklabels=["Negatif", "Netral", "Positif"],
    yticklabels=["Negatif", "Netral", "Positif"]
)
plt.title("Confusion Matrix - Pure FastText + BiLSTM")
plt.xlabel("Prediksi Model")
plt.ylabel("Label Aktual (True Label)")
plt.tight_layout()
plt.savefig(os.path.join(ARTIFACTS_DIR, "confusion_matrix.png"), dpi=150)
plt.show()
```

---

## Cell 10 — Evaluasi Model Baseline Pembanding (*Apple-to-Apple* pada Split yang Sama)

```python
tfidf = TfidfVectorizer(max_features=10000, ngram_range=(1, 2))
X_tr_tf = tfidf.fit_transform(X_train_text)
X_te_tf = tfidf.transform(X_test_text)

mnb = MultinomialNB(alpha=0.5).fit(X_tr_tf, y_train)
pred_mnb = mnb.predict(X_te_tf)

logreg = LogisticRegression(C=5.0, max_iter=1000, class_weight="balanced").fit(X_tr_tf, y_train)
pred_lr = logreg.predict(X_te_tf)

df_compare = pd.DataFrame([
    {
        "Model": "TF-IDF + Multinomial NB",
        "Test Accuracy": round(accuracy_score(y_test, pred_mnb), 4),
        "Macro F1": round(f1_score(y_test, pred_mnb, average="macro"), 4),
    },
    {
        "Model": "TF-IDF + Logistic Regression",
        "Test Accuracy": round(accuracy_score(y_test, pred_lr), 4),
        "Macro F1": round(f1_score(y_test, pred_lr, average="macro"), 4),
    },
    {
        "Model": "Pure FastText + BiLSTM (Dual Pool)",
        "Test Accuracy": round(accuracy_score(y_test, y_pred), 4),
        "Macro F1": round(f1_score(y_test, y_pred, average="macro"), 4),
    },
])
display(df_compare)
```

---

## Cell 11 — Uji Kalimat Baru (*Live Inference*) & Simpan Artefak untuk Backend

```python
def predict_sentiment(texts):
    cleaned = [clean_text(t) for t in texts]
    seq = tokenizer.texts_to_sequences(cleaned)
    pad = pad_sequences(seq, maxlen=MAX_LEN, padding="post", truncating="post")
    probs = model.predict(pad, verbose=0)
    pred_ids = np.argmax(probs, axis=1)
    confs = np.max(probs, axis=1)
    return pd.DataFrame([
        {
            "teks_asli": raw,
            "teks_bersih": cln,
            "sentimen": ID_TO_LABEL[idx],
            "confidence_pct": round(float(c) * 100, 2),
        }
        for raw, cln, idx, c in zip(texts, cleaned, pred_ids, confs)
    ])

kalimat_uji = [
    "hapuskan mbg",
    "hbg lwak g guna",
    "wah hebat banget programnya sampai banyak anak keracunan",
    "Parah sih mbg di sekolah adikku hari ini ayamnya bau bgt gak layak makan 😭 @prabowo",
    "aku suka mbg tapi ga suka prabowo",
    "program makan bergizi gratis sangat bagus dan membantu anak sekolah",
    "jangan takut dukung program yang baik untuk rakyat",
]
display(predict_sentiment(kalimat_uji))

# Simpan model, tokenizer, metrik JSON, dan SQLite dashboard_mbg.db
model.save(os.path.join(ARTIFACTS_DIR, "model_sentimen_mbg.keras"))
with open(os.path.join(ARTIFACTS_DIR, "tokenizer.pkl"), "wb") as f:
    pickle.dump(tokenizer, f)

report_dict = classification_report(y_test, y_pred, target_names=["Negatif", "Netral", "Positif"], output_dict=True)
metrics_payload = {
    "model_name": "Pure FastText Subword Embedding + BiLSTM (Dual Global Pooling)",
    "test_accuracy": round(float(accuracy_score(y_test, y_pred)), 4),
    "classification_report": report_dict,
    "confusion_matrix": conf_matrix.tolist(),
    "training_history": {
        "accuracy": [round(float(x), 4) for x in history.history["accuracy"]],
        "val_accuracy": [round(float(x), 4) for x in history.history["val_accuracy"]],
        "loss": [round(float(x), 4) for x in history.history["loss"]],
        "val_loss": [round(float(x), 4) for x in history.history["val_loss"]],
    },
}
with open(os.path.join(ARTIFACTS_DIR, "model_metrics.json"), "w", encoding="utf-8") as f:
    json.dump(metrics_payload, f, indent=2, ensure_ascii=False)

# Ekspor seluruh prediksi ke SQLite untuk backend FastAPI
all_pad = pad_sequences(tokenizer.texts_to_sequences(df["text_bersih"].astype(str).tolist()), maxlen=MAX_LEN, padding="post", truncating="post")
all_probs = model.predict(all_pad, batch_size=256, verbose=0)
all_ids = np.argmax(all_probs, axis=1)

df_export = pd.DataFrame({
    "id": np.arange(1, len(df) + 1),
    "author": df["author"].fillna("@anonim") if "author" in df.columns else "@anonim",
    "comment_asli": df["comment_asli"],
    "text_bersih": df["text_bersih"],
    "published_at": df["published_at"] if "published_at" in df.columns else "",
    "likes": df["likes"].fillna(0).astype(int) if "likes" in df.columns else 0,
    "label_dataset": df["sentiment_label"],
    "sentimen_prediksi": [ID_TO_LABEL[i] for i in all_ids],
    "confidence_pct": np.round(np.max(all_probs, axis=1) * 100, 2),
    "prob_negatif": np.round(all_probs[:, 0], 4),
    "prob_netral": np.round(all_probs[:, 1], 4),
    "prob_positif": np.round(all_probs[:, 2], 4),
    "sumber": df["sumber"] if "sumber" in df.columns else "labeled_csv",
})
with sqlite3.connect(os.path.join(ARTIFACTS_DIR, "dashboard_mbg.db")) as conn:
    df_export.to_sql("comments", conn, if_exists="replace", index=False)
    conn.execute("CREATE INDEX IF NOT EXISTS idx_sentimen ON comments(sentimen_prediksi);")
    conn.execute("CREATE INDEX IF NOT EXISTS idx_published_at ON comments(published_at);")

print("Seluruh artefak berhasil disimpan di:", ARTIFACTS_DIR)
```
