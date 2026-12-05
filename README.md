# Pengaruh SVD dan UMAP terhadap Kualitas Clustering Produk Marketplace Berbasis TF-IDF dan IndoBERT Menggunakan HDBSCAN

Repositori ini berisi dataset dan notebook penelitian **“Pengaruh SVD dan UMAP terhadap Kualitas Clustering Produk Marketplace Berbasis TF-IDF dan IndoBERT Menggunakan HDBSCAN”**. Penelitian membandingkan pengaruh reduksi dimensi *Singular Value Decomposition* (SVD) dan *Uniform Manifold Approximation and Projection* (UMAP) terhadap kualitas pengelompokan judul produk marketplace Indonesia pada representasi teks TF-IDF dan IndoBERT menggunakan algoritma HDBSCAN.

## Dataset

Data berasal dari **Annotated Dataset e-commerce Indonesia** yang memuat judul produk dari Elevenia, Bukalapak, dan Lazada. Setelah pemeriksaan nilai kosong dan duplikasi, terdapat **1.717 judul produk** yang digunakan pada seluruh eksperimen.

| Berkas | Isi |
|---|---|
| `annotated-dataset-ecommerce-indonesia.csv` | Dataset asli berisi 1.717 judul produk dengan anotasi ENAMEX |
| `ENAMEX_judul_bersih.csv` | 1.717 judul produk hasil prapemrosesan (tag ENAMEX dihapus, *case folding*, *cleaning*, *stemming*, dan *stopword removal*) |

Prapemrosesan dilakukan dengan menghapus tag ENAMEX menggunakan regex, *case folding*, *cleaning* karakter, tokenisasi, *stemming* Sastrawi, dan *stopword removal* Sastrawi. Hasil akhirnya menjadi masukan untuk representasi TF-IDF dan IndoBERT.

## Konfigurasi Eksperimen

Terdapat enam konfigurasi yang diuji pada notebook `Gabungan_Baseline dan Eksperimen 1-4_baruu.ipynb`:

- **B1 — TF-IDF + HDBSCAN:** baseline TF-IDF tanpa reduksi dimensi (5.499 fitur).
- **B2 — IndoBERT + HDBSCAN:** baseline embedding IndoBERT tanpa reduksi dimensi (768 dimensi).
- **E1 — TF-IDF + SVD + HDBSCAN:** TF-IDF direduksi menjadi 100 komponen SVD.
- **E2 — TF-IDF + UMAP + HDBSCAN:** TF-IDF direduksi menjadi 100 dimensi UMAP.
- **E3 — IndoBERT + SVD + HDBSCAN:** embedding IndoBERT direduksi menjadi 100 komponen SVD.
- **E4 — IndoBERT + UMAP + HDBSCAN:** embedding IndoBERT direduksi menjadi 100 dimensi UMAP.

Parameter yang digunakan konsisten pada seluruh konfigurasi:

| Tahap | Konfigurasi |
|---|---|
| SVD | `n_components=100`, `random_state=42` |
| UMAP | `n_components=100`, `n_neighbors=10`, `min_dist=0.0`, `metric="cosine"`, `random_state=42`, `n_jobs=1` |
| HDBSCAN | `min_samples=3`, `min_cluster_size=5`, `metric="euclidean"` |
| Normalisasi | L2 (`norm="l2"`, `axis=1`) |
| Model IndoBERT | `indobenchmark/indobert-base-p1`, `max_length=128` |

## Cara Menjalankan

1. Unduh repositori dan pastikan seluruh berkas CSV berada pada direktori utama.
2. Instal Python beserta pustaka yang digunakan:

   ```bash
   pip install numpy pandas matplotlib scikit-learn hdbscan umap-learn torch transformers Sastrawi tqdm jupyter
   ```

3. Buka Jupyter Notebook dari direktori utama:

   ```bash
   jupyter notebook
   ```

4. Jalankan notebook `Gabungan_Baseline dan Eksperimen 1-4_baruu.ipynb` secara berurutan dari atas ke bawah.

Notebook akan menjalankan prapemrosesan terlebih dahulu dan menghasilkan `ENAMEX_judul_bersih.csv`, kemudian menjalankan Baseline 1–2 dan Eksperimen 1–4. Model IndoBERT akan diunduh otomatis dari Hugging Face saat pertama kali dijalankan; penggunaan GPU bersifat opsional.

Seluruh hasil eksperimen disimpan ke folder `result/`:

```text
result/
├── csv/     # hasil clustering, evaluasi, dan parameter tuning
├── npy/     # embedding dan fitur hasil reduksi dimensi
└── plots/   # visualisasi distribusi cluster dan scatter 2D
```

## Ringkasan Hasil

Hasil perbandingan enam konfigurasi berdasarkan metrik evaluasi internal:

| Konfigurasi | Silhouette ↑ | DBI ↓ | Jumlah Cluster | Jumlah Noise | Noise (%) | Waktu (s) |
|---|---:|---:|---:|---:|---:|---:|
| B1 — TF-IDF | 0,0028 | 3,1237 | 2 | 724 | 42,1666 | 21,4682 |
| B2 — IndoBERT | 0,0721 | 1,5029 | 3 | 283 | 16,4822 | 39,7864 |
| E1 — TF-IDF + SVD | 0,3524 | 1,2769 | 72 | 906 | 52,7665 | 0,8227 |
| **E2 — TF-IDF + UMAP** | **0,5989** | **0,5621** | **132** | **307** | **17,8800** | **4,6227** |
| E3 — IndoBERT + SVD | 0,1117 | 1,3299 | 2 | 29 | 1,6890 | 41,4002 |
| E4 — IndoBERT + UMAP | 0,5375 | 0,5661 | 99 | 408 | 23,7624 | 44,1677 |

Keterangan: nilai Silhouette yang lebih tinggi dan DBI yang lebih rendah menunjukkan kualitas clustering yang lebih baik.

**E2 (TF-IDF + UMAP)** menghasilkan kualitas pengelompokan terbaik dengan Silhouette Score 0,5989 dan DBI 0,5621, serta membentuk 132 klaster dengan proporsi noise 17,8800%. Sementara itu, **E1 (TF-IDF + SVD)** merupakan konfigurasi dengan waktu komputasi paling singkat.

Pada konfigurasi baseline, IndoBERT mengelompokkan judul produk lebih baik daripada TF-IDF. Namun, setelah penerapan reduksi dimensi, keunggulan tersebut tidak selalu bertahan; kombinasi TF-IDF dan UMAP justru memperoleh hasil terbaik. Hal ini menunjukkan bahwa kualitas clustering dipengaruhi oleh jenis representasi fitur dan metode reduksi dimensi yang digunakan.

## Keterbatasan

- Dataset tidak memiliki label kategori produk sebagai acuan pembanding, sehingga evaluasi hanya menggunakan metrik internal (Silhouette Score dan Davies-Bouldin Index) dan evaluasi eksternal belum dapat dilakukan.
- Jumlah klaster dan proporsi noise berbeda pada setiap konfigurasi.
- Nilai waktu komputasi bergantung pada perangkat dan lingkungan pengujian; hasil pada perangkat lain dapat berbeda.
- Penelitian selanjutnya disarankan menggunakan dataset berlabel kategori serta menguji variasi parameter HDBSCAN dan metode reduksi dimensi lainnya.
