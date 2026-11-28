# Penelitian Analisis Kebakaran Hutan dan Lahan Menggunakan NASA FIRMS

## Deskripsi Penelitian

Repository ini berisi implementasi penelitian analisis data kebakaran hutan dan lahan (Karhutla) menggunakan dataset titik panas (*hotspot*) yang diperoleh dari NASA Fire Information for Resource Management System (FIRMS).

Penelitian ini bertujuan untuk menganalisis pola persebaran hotspot berdasarkan lokasi dan waktu menggunakan metode clustering.

## Sumber Dataset

Dataset diperoleh dari NASA FIRMS:

https://firms.modaps.eosdis.nasa.gov/download/create.php

Data yang digunakan mencakup periode tahun 2022 dan 2023.

## Metode Penelitian

Metode yang digunakan dalam penelitian ini meliputi:

1. K-Means
2. DBSCAN
3. ST-DBSCAN

## Struktur Repository

```text
penelitian-karhutla-nasa-firms/
├── data/
│   └── raw/
│       ├── fire_archive_SV-C2_835450.csv
│       └── fire_archive_SV-C2_835452.csv
├── hasil/
│   ├── tabel dan file CSV hasil analisis
│   └── gambar visualisasi penelitian
├── eksperimen_karhutla.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## Kebutuhan Library

Library Python yang digunakan:

- numpy
- pandas
- matplotlib
- scikit-learn
- scipy
- jupyter

## Cara Menjalankan Penelitian

1. Clone repository ini.
2. Masuk ke folder repository.
3. Instal seluruh library yang dibutuhkan.
4. Jalankan Jupyter Notebook.
5. Buka file `eksperimen_karhutla.ipynb`.
6. Jalankan setiap sel kode secara berurutan.

Perintah instalasi:

```bash
pip install -r requirements.txt
```

Menjalankan Jupyter Notebook:

```bash
jupyter notebook
```

## Hasil Penelitian

Repository ini menyediakan hasil pengolahan data, tabel analisis, dan visualisasi yang digunakan untuk mendukung penelitian analisis pola persebaran kebakaran hutan dan lahan.

---

**Catatan:** Dataset digunakan untuk keperluan penelitian dan analisis akademik. Silakan merujuk ke NASA FIRMS untuk informasi lebih lanjut mengenai sumber dan ketentuan penggunaan data.
