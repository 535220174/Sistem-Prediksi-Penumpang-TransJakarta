# Sistem Prediksi Jumlah Penumpang Transjakarta Menggunakan XGBoost Regression

## 1. Deskripsi Program

Program ini merupakan aplikasi berbasis web yang dikembangkan menggunakan Python dan Streamlit untuk melakukan prediksi jumlah penumpang Transjakarta menggunakan metode **XGBoost Regression**.

Aplikasi mengintegrasikan beberapa tahapan pengolahan data, mulai dari pengunggahan dataset, prapemrosesan, pembagian data, pelatihan model, *hyperparameter tuning*, evaluasi model, prediksi jumlah penumpang selama 7 hari, hingga perhitungan rekomendasi penyediaan layanan bus berdasarkan parameter operasional.

Program ini dikembangkan sebagai bagian dari penelitian skripsi.

## 2. Teknologi yang Digunakan

Teknologi dan pustaka Python yang digunakan dalam program ini meliputi:

- **Python** – Bahasa pemrograman utama.
- **Streamlit** – Framework untuk membangun aplikasi berbasis web.
- **XGBoost** – Algoritma *machine learning* untuk regresi.
- **Pandas** – Pengolahan dan manipulasi dataset.
- **NumPy** – Operasi komputasi numerik.
- **Scikit-learn** – Pembagian data, *hyperparameter tuning*, dan evaluasi model.
- **Altair** – Visualisasi data.
- **OpenPyXL** – Membaca dan membuat file Excel.
- **Joblib** – Penyimpanan dan pemuatan model.

## 3. Fitur Aplikasi

Aplikasi memiliki beberapa fitur utama sebagai berikut:

| No. | Fitur | Keterangan |
|---|---|---|
| 1 | Beranda | Menampilkan halaman utama aplikasi dan informasi sistem. |
| 2 | Jalankan Training | Menjalankan tahapan prapemrosesan, pelatihan model awal, tuning, dan pembentukan model akhir. |
| 3 | Dataset Awal | Mengunggah, melihat, dan mengunduh template dataset Excel. |
| 4 | Prapemrosesan | Menampilkan tahapan pengolahan data sebelum pemodelan. |
| 5 | Pembagian Data 80:20 | Menampilkan pembagian data latih dan data uji. |
| 6 | Model Awal | Menampilkan hasil pelatihan dan evaluasi model awal. |
| 7 | Tuning 3-Fold | Menampilkan proses dan hasil *hyperparameter tuning* menggunakan 3-Fold. |
| 8 | Model Akhir | Menampilkan model terbaik, evaluasi, dan hasil prediksi 7 hari. |
| 9 | Perbandingan Model | Membandingkan performa model sebelum dan sesudah tuning. |
| 10 | Rekomendasi Layanan | Menghitung kebutuhan armada berdasarkan prediksi penumpang dan parameter operasional. |
| 11 | Analisis Kesalahan | Menampilkan analisis kesalahan hasil prediksi model. |
| 12 | File Hasil | Menampilkan dan menyediakan file hasil proses pelatihan untuk diunduh. |

## 4. Struktur Folder Program

Susunan folder program yang disarankan:

```text
Skripsi/
│
├── app_terintegrasi.py
├── requirements.txt
├── README.md
├── MANUAL_PROGRAM.md
│
├── dataset/
│   └── dataset_transjakarta.xlsx
│
└── hasil_xgboost/
    └── File hasil training akan dibuat otomatis
```

**Keterangan:**

- `app_terintegrasi.py` merupakan file utama aplikasi.
- `requirements.txt` berisi daftar pustaka Python yang diperlukan.
- `README.md` berisi informasi program dan petunjuk instalasi.
- `MANUAL_PENGGUNAAN.pdf` berisi panduan penggunaan aplikasi.
- `dataset/` merupakan folder untuk menyimpan dataset Excel contoh.
- `hasil_xgboost/` merupakan folder penyimpanan hasil prapemrosesan, pelatihan, evaluasi, dan prediksi model.

Folder `hasil_xgboost/` akan dibuat secara otomatis ketika program menyimpan hasil proses pelatihan.

## 5. Persyaratan Sistem

Sebelum menjalankan aplikasi, pastikan perangkat telah memiliki:

- Sistem operasi Windows, Linux, atau macOS.
- Python yang telah terpasang.
- Koneksi internet untuk proses instalasi pustaka apabila belum tersedia.
- Visual Studio Code atau aplikasi editor kode lainnya (opsional).

## 6. Instalasi Program

Ikuti langkah-langkah berikut untuk memasang kebutuhan program.

### Langkah 1 — Unduh Repository

Unduh repository melalui GitHub dengan memilih menu **Code → Download ZIP**, kemudian ekstrak file ZIP ke folder yang diinginkan.

Alternatif lainnya, gunakan perintah berikut melalui terminal:

```bash
git clone https://github.com/535220174/Sistem-Prediksi-Penumpang-TransJakarta.git
```

Sekarang pengguna bisa langsung menyalin perintah tersebut tanpa mengganti `USERNAME` atau `REPOSITORY`.

**Link repository:** <Link url="https://github.com/535220174/Sistem-Prediksi-Penumpang-TransJakarta" title="Sistem-Prediksi-Penumpang-TransJakarta"/>.

### Langkah 2 — Buka Folder Program

Buka folder hasil ekstraksi atau hasil *clone* repository menggunakan Visual Studio Code atau terminal.

### Langkah 3 — Buat Virtual Environment (Opsional)

Jalankan perintah berikut untuk membuat lingkungan Python terpisah:

```bash
python -m venv venv
```

Aktifkan virtual environment pada Windows:

```bash
venv\Scripts\activate
```

### Langkah 4 — Instalasi Library

Jalankan perintah berikut untuk memasang seluruh pustaka yang dibutuhkan:

```bash
pip install -r requirements.txt
```

Tunggu hingga proses instalasi selesai.

## 7. Format Dataset

Dataset yang digunakan berupa file Excel dengan ekstensi `.xlsx` atau `.xls`.

Dataset harus memiliki kolom berikut:

| Nama Kolom | Keterangan |
|---|---|
| `periode_data` | Periode data yang menunjukkan periode atau bulan data. |
| `tanggal` | Tanggal data jumlah penumpang. |
| `jenis_moda` | Jenis moda transportasi yang digunakan. |
| `jumlah_penumpang_per_hari` | Jumlah penumpang Transjakarta pada tanggal tersebut. |

Pastikan nama kolom sesuai dengan ketentuan agar dataset dapat diproses oleh aplikasi.

Aplikasi juga menyediakan fitur untuk mengunduh template dataset Excel yang dapat digunakan sebagai acuan pengisian data.

## 8. Cara Menjalankan Program

Setelah seluruh kebutuhan berhasil dipasang, jalankan aplikasi menggunakan perintah berikut pada terminal:

```bash
streamlit run app_terintegrasi.py
```

Setelah perintah dijalankan, Streamlit akan membuka aplikasi melalui browser.

Apabila browser tidak terbuka secara otomatis, akses alamat lokal yang ditampilkan pada terminal, biasanya:

```text
http://localhost:8501
```

## 9. Link Akses Aplikasi

Aplikasi telah dipublikasikan menggunakan Streamlit Community Cloud dan dapat diakses secara daring melalui tautan berikut:

**Link Aplikasi:**

https://sistem-prediksi-penumpang-transjakarta.streamlit.app/

Pengguna dapat mengakses aplikasi melalui web browser tanpa perlu menjalankan program secara lokal. Untuk menjalankan aplikasi pada komputer sendiri, pengguna dapat mengikuti petunjuk instalasi dan menjalankan program yang telah dijelaskan pada bagian sebelumnya.

## 10. Tahapan Penggunaan Aplikasi

Berikut merupakan urutan penggunaan aplikasi:

1. Buka aplikasi melalui browser.
2. Unggah dataset Excel melalui halaman awal aplikasi.
3. Periksa dataset pada menu **Dataset Awal**.
4. Buka menu **Jalankan Training**.
5. Jalankan tahap prapemrosesan dan pembagian data 80:20.
6. Jalankan pelatihan model awal.
7. Jalankan *hyperparameter tuning* menggunakan 3-Fold.
8. Jalankan pembentukan model akhir.
9. Periksa hasil evaluasi model pada menu **Model Akhir** dan **Perbandingan Model**.
10. Lakukan prediksi jumlah penumpang selama 7 hari melalui menu **Model Akhir**.
11. Gunakan menu **Rekomendasi Layanan** untuk menghitung kebutuhan armada berdasarkan parameter operasional.
12. Lihat dan unduh hasil proses melalui menu **File Hasil**.

## 11. Output Program

Program menghasilkan beberapa file yang disimpan pada folder `hasil_xgboost/`.

File hasil dapat berupa:

- File CSV untuk hasil pengolahan data dan prediksi.
- File JSON untuk ringkasan evaluasi dan metadata model.
- File JOBLIB untuk penyimpanan model XGBoost.
- File Excel untuk laporan hasil tuning dan prediksi.

File tersebut dapat dilihat dan diunduh melalui menu **File Hasil** pada aplikasi.

## 12. Penanganan Kendala

Apabila aplikasi tidak dapat dijalankan, periksa beberapa hal berikut:

**1. Library belum terpasang**

Jalankan kembali perintah:

```bash
pip install -r requirements.txt
```

**2. Perintah Streamlit tidak dikenali**

Pastikan virtual environment telah aktif dan Streamlit telah terpasang.

**3. Dataset tidak dapat dibaca**

Pastikan file menggunakan format Excel dan memiliki nama kolom sesuai ketentuan pada bagian Format Dataset.

**4. File hasil training belum tersedia**

Jalankan tahapan pelatihan model melalui menu **Jalankan Training** terlebih dahulu.

## 13. Informasi Pengembang

**Nama Program:** Sistem Prediksi Jumlah Penumpang Transjakarta Menggunakan XGBoost Regression

**Bahasa Pemrograman:** Python

**Framework:** Streamlit

**Metode:** XGBoost Regression

**Jenis Aplikasi:** Aplikasi berbasis web menggunakan Streamlit yang dapat dijalankan secara lokal maupun diakses secara daring melalui Streamlit Community Cloud.

**Tujuan:** Melakukan prediksi jumlah penumpang Transjakarta dan memberikan perhitungan rekomendasi penyediaan layanan bus berdasarkan parameter operasional.
