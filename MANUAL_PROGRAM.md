
# MANUAL PROGRAM
# APLIKASI PREDIKSI JUMLAH PENUMPANG TRANSJAKARTA MENGGUNAKAN METODE XGBOOST REGRESSION

---

## 1. PENDAHULUAN

### 1.1 Deskripsi Program

Aplikasi Prediksi Jumlah Penumpang TransJakarta merupakan aplikasi berbasis web yang dikembangkan menggunakan bahasa pemrograman Python dan framework Streamlit. Aplikasi ini menerapkan metode XGBoost Regression untuk melakukan pemodelan dan prediksi jumlah penumpang TransJakarta berdasarkan data historis.

Aplikasi dirancang untuk membantu pengguna melakukan pengolahan dataset, prapemrosesan data, pembagian data pelatihan dan pengujian, pembangunan model awal, optimasi parameter, evaluasi model, serta prediksi jumlah penumpang.

Selain menghasilkan prediksi, aplikasi juga menyediakan informasi evaluasi model dan rekomendasi layanan sebagai bahan pendukung analisis kebutuhan armada TransJakarta.

### 1.2 Tujuan Program

Tujuan pengembangan aplikasi ini adalah:

1. Mengolah dataset jumlah penumpang TransJakarta.
2. Melakukan prapemrosesan data sebelum proses pemodelan.
3. Membangun model prediksi menggunakan metode XGBoost Regression.
4. Melakukan optimasi parameter menggunakan GridSearchCV dengan TimeSeriesSplit.
5. Mengevaluasi performa model menggunakan metrik RMSE, MAE, MSE, dan R².
6. Menghasilkan prediksi jumlah penumpang berdasarkan data historis.
7. Menyediakan informasi rekomendasi kebutuhan armada berdasarkan hasil prediksi.
8. Menyediakan file hasil pengolahan dan pemodelan yang dapat diakses pengguna.

### 1.3 Teknologi yang Digunakan

Aplikasi dikembangkan menggunakan beberapa teknologi dan library Python sebagai berikut:

| No. | Teknologi | Kegunaan |
|---|---|---|
| 1 | Python | Bahasa pemrograman utama |
| 2 | Streamlit | Framework antarmuka aplikasi |
| 3 | XGBoost | Algoritma pemodelan prediksi |
| 4 | Pandas | Pengolahan dan manipulasi dataset |
| 5 | NumPy | Operasi numerik |
| 6 | Scikit-learn | Pembagian data, tuning, dan evaluasi model |
| 7 | Altair | Visualisasi data |
| 8 | Joblib | Penyimpanan dan pemuatan model |
| 9 | OpenPyXL | Pengolahan file Excel |

---

## 2. KEBUTUHAN SISTEM

### 2.1 Kebutuhan Perangkat Keras

Perangkat keras yang digunakan untuk menjalankan aplikasi meliputi:

1. Komputer atau laptop.
2. Prosesor yang mendukung penggunaan Python.
3. Memori RAM yang memadai untuk pengolahan dataset.
4. Ruang penyimpanan untuk menyimpan program dan hasil pemodelan.
5. Koneksi internet untuk mengunduh library dan mengakses repository GitHub.

### 2.2 Kebutuhan Perangkat Lunak

Perangkat lunak yang diperlukan meliputi:

1. Python sebagai bahasa pemrograman utama.
2. Visual Studio Code sebagai editor kode program.
3. Git untuk mengelola source code.
4. Web browser untuk mengakses aplikasi.
5. Library Python yang tercantum dalam file requirements.txt.

### 2.3 Struktur Folder Program

Struktur folder program disusun untuk memisahkan source code, dataset, dan hasil pengolahan data.

```text
skripsi/
│
├── dataset/
│
├── hasil_xgboost/
│
├── app_terintegrasi.py
│
├── README.md
│
├── requirements.txt
│
└── MANUAL_PROGRAM.md
```

Keterangan:

1. **dataset/** merupakan folder yang digunakan untuk menyimpan dataset yang diperlukan oleh aplikasi.
2. **hasil_xgboost/** merupakan folder penyimpanan hasil pengolahan data dan pemodelan.
3. **app_terintegrasi.py** merupakan file utama yang berisi source code aplikasi.
4. **README.md** berisi informasi umum mengenai repository program.
5. **requirements.txt** berisi daftar library Python yang diperlukan.
6. **MANUAL_PROGRAM.md** berisi panduan instalasi dan penggunaan aplikasi.

---

## 3. INSTALASI PROGRAM

### 3.1 Mengunduh Source Code

Sebelum melakukan instalasi, pengguna perlu memperoleh source code aplikasi melalui repository GitHub.

Langkah-langkah mengunduh program:

1. Buka halaman repository GitHub yang berisi aplikasi.
2. Pilih tombol Code.
3. Pilih Download ZIP apabila ingin mengunduh program dalam bentuk arsip.
4. Ekstrak file ZIP ke folder penyimpanan komputer.
5. Buka folder hasil ekstraksi menggunakan Visual Studio Code.

Apabila Git telah terpasang, repository juga dapat diunduh melalui terminal menggunakan perintah:

```bash
git clone URL_REPOSITORY
```

Ganti URL_REPOSITORY dengan alamat repository GitHub aplikasi.

### 3.2 Membuka Folder Program

Setelah source code berhasil diunduh, lakukan langkah berikut:

1. Jalankan Visual Studio Code.
2. Pilih menu File.
3. Pilih Open Folder.
4. Pilih folder aplikasi yang telah diunduh.
5. Pastikan file app_terintegrasi.py dan requirements.txt tersedia pada folder program.

### 3.3 Membuat Virtual Environment

Virtual environment digunakan untuk memisahkan library aplikasi dari instalasi Python lainnya.

Jalankan perintah berikut pada terminal:

```bash
python -m venv .venv
```

Untuk mengaktifkan virtual environment pada Windows PowerShell, gunakan:

```bash
.venv\Scripts\Activate.ps1
```

Apabila menggunakan Command Prompt, gunakan:

```bash
.venv\Scripts\activate.bat
```

### 3.4 Menginstal Library

Setelah virtual environment aktif, instal seluruh library yang dibutuhkan menggunakan perintah:

```bash
pip install -r requirements.txt
```

Tunggu hingga proses instalasi selesai. Pastikan tidak terdapat pesan kesalahan yang menyebabkan instalasi library gagal.

---

## 4. MENJALANKAN APLIKASI

### 4.1 Menjalankan Program

Aplikasi dijalankan melalui terminal Visual Studio Code.

Pastikan terminal berada pada folder utama aplikasi dan virtual environment telah diaktifkan.

Jalankan perintah berikut:

```bash
streamlit run app_terintegrasi.py
```

Setelah perintah dijalankan, Streamlit akan memulai server aplikasi dan menampilkan alamat akses melalui terminal.

### 4.2 Mengakses Aplikasi

Setelah server berhasil dijalankan, aplikasi dapat dibuka melalui web browser menggunakan alamat lokal yang ditampilkan oleh Streamlit.

Alamat yang umumnya digunakan adalah:

```text
http://localhost:8501
```

Apabila aplikasi berhasil dijalankan, halaman utama akan ditampilkan pada browser.

### 4.3 Menghentikan Aplikasi

Untuk menghentikan aplikasi, pengguna dapat kembali ke terminal tempat Streamlit dijalankan.

Tekan kombinasi tombol:

```text
CTRL + C
```

Server aplikasi akan dihentikan.

---

## 5. PANDUAN PENGGUNAAN APLIKASI

### 5.1 Halaman Beranda

Halaman Beranda merupakan halaman utama aplikasi yang menampilkan informasi mengenai sistem prediksi jumlah penumpang TransJakarta.

Pada halaman ini, pengguna dapat mengenali tujuan aplikasi dan informasi umum mengenai metode XGBoost Regression yang digunakan dalam proses pemodelan.

### 5.2 Mengunggah Dataset

Sebelum menggunakan fitur pemodelan, pengguna harus mengunggah dataset dalam format Excel melalui komponen unggah file yang tersedia pada aplikasi.

Tahapan penggunaan:

1. Buka aplikasi melalui browser.
2. Temukan komponen unggah dataset.
3. Klik tombol untuk memilih file.
4. Pilih dataset Excel dari komputer.
5. Tunggu hingga proses pembacaan dataset selesai.
6. Pastikan dataset berhasil dimuat sebelum melanjutkan ke proses berikutnya.

Dataset yang digunakan harus memiliki kolom utama berikut:

| No. | Nama Kolom | Keterangan |
|---|---|---|
| 1 | periode_data | Informasi periode data |
| 2 | tanggal | Tanggal pengamatan |
| 3 | jenis_moda | Jenis moda transportasi |
| 4 | jumlah_penumpang_per_hari | Jumlah penumpang setiap hari |

**Catatan:** Nama kolom harus sesuai dengan kebutuhan pemrosesan data pada aplikasi. Pengguna perlu memastikan file yang diunggah merupakan dataset yang sesuai.

### 5.3 Menu Jalankan Training

Menu Jalankan Training digunakan untuk memulai proses pelatihan model berdasarkan dataset yang telah diunggah.

Tahapan penggunaan:

1. Pastikan dataset telah berhasil diunggah.
2. Buka menu Jalankan Training.
3. Jalankan proses pelatihan melalui kontrol yang tersedia.
4. Tunggu hingga proses pengolahan dan pemodelan selesai.
5. Periksa hasil pemodelan yang ditampilkan aplikasi.

Proses pelatihan mencakup tahapan persiapan data, pembagian data, pembangunan model awal, dan optimasi parameter model.

### 5.4 Menu Dataset Awal

Menu Dataset Awal digunakan untuk melihat dataset yang telah dimuat sebelum dilakukan prapemrosesan.

Informasi yang dapat diperiksa meliputi:

1. Jumlah data yang tersedia.
2. Nama kolom dataset.
3. Isi data pengamatan.
4. Informasi awal mengenai struktur dataset.

Menu ini membantu pengguna memastikan bahwa dataset yang diunggah telah sesuai sebelum diproses lebih lanjut.

### 5.5 Menu Prapemrosesan

Menu Prapemrosesan digunakan untuk melihat hasil tahapan pengolahan data sebelum proses pemodelan.

Tahapan prapemrosesan dilakukan untuk mempersiapkan dataset agar dapat digunakan dalam proses pelatihan dan pengujian model.

Pengguna dapat melihat hasil pengolahan data dan fitur yang digunakan sebagai masukan model prediksi.

### 5.6 Menu Pembagian Data 80:20

Menu Pembagian Data 80:20 menampilkan hasil pembagian dataset menjadi dua bagian, yaitu:

1. Data pelatihan sebesar 80%.
2. Data pengujian sebesar 20%.

Data pelatihan digunakan untuk membangun model, sedangkan data pengujian digunakan untuk mengevaluasi kemampuan model dalam menghasilkan prediksi.

Pembagian data dilakukan dengan memperhatikan urutan waktu agar data pengujian berada setelah periode data pelatihan.

### 5.7 Menu Model Awal

Menu Model Awal menampilkan hasil pembangunan model XGBoost Regression menggunakan parameter awal atau default parameters.

Pada menu ini, pengguna dapat melihat hasil evaluasi model menggunakan metrik:

1. **RMSE (Root Mean Squared Error)** untuk mengukur besarnya kesalahan prediksi berdasarkan akar rata-rata kuadrat kesalahan.
2. **MAE (Mean Absolute Error)** untuk mengukur rata-rata nilai absolut kesalahan prediksi.
3. **MSE (Mean Squared Error)** untuk mengukur rata-rata kuadrat kesalahan prediksi.
4. **R² (Coefficient of Determination)** untuk mengukur kemampuan model dalam menjelaskan variasi data aktual.

Nilai metrik digunakan sebagai dasar untuk mengetahui performa model sebelum dilakukan optimasi parameter.

### 5.8 Menu Tuning 3-Fold

Menu Tuning 3-Fold digunakan untuk melakukan optimasi parameter model menggunakan GridSearchCV dan TimeSeriesSplit sebanyak tiga fold.

Proses optimasi dilakukan dengan menguji beberapa kombinasi parameter untuk memperoleh konfigurasi model yang memberikan hasil validasi terbaik.

Tahapan penggunaan:

1. Buka menu Tuning 3-Fold.
2. Periksa parameter yang digunakan dalam proses optimasi.
3. Jalankan atau lihat hasil proses tuning sesuai keluaran aplikasi.
4. Periksa kombinasi parameter terbaik.
5. Perhatikan nilai evaluasi hasil validasi.

Hasil optimasi parameter selanjutnya digunakan dalam pembangunan model akhir.

### 5.9 Menu Model Akhir

Menu Model Akhir menampilkan hasil pembangunan model XGBoost Regression menggunakan parameter terbaik yang diperoleh melalui proses tuning.

Pada menu ini, pengguna dapat melihat hasil evaluasi model akhir berdasarkan metrik RMSE, MAE, MSE, dan R².

Menu ini juga menyediakan informasi terkait hasil prediksi model sesuai dengan proses yang diterapkan dalam aplikasi.

### 5.10 Prediksi Recursive

Prediksi recursive digunakan untuk menghasilkan prediksi jumlah penumpang pada beberapa periode mendatang secara berurutan.

Pada proses ini, hasil prediksi periode sebelumnya dapat digunakan sebagai masukan untuk menghasilkan prediksi periode berikutnya.

Pengguna dapat melihat hasil prediksi untuk periode tujuh hari ke depan sesuai dengan keluaran aplikasi.

Hasil prediksi tersebut dapat digunakan sebagai salah satu dasar analisis kebutuhan layanan dan armada TransJakarta.

### 5.11 Menu Perbandingan Model

Menu Perbandingan Model digunakan untuk membandingkan performa model awal dengan model setelah proses optimasi parameter.

Perbandingan dilakukan menggunakan metrik evaluasi berikut:

1. RMSE.
2. MAE.
3. MSE.
4. R².

Melalui menu ini, pengguna dapat melihat perubahan nilai evaluasi setelah proses tuning dilakukan.

### 5.12 Menu Rekomendasi Layanan

Menu Rekomendasi Layanan digunakan untuk menampilkan informasi rekomendasi berdasarkan hasil prediksi jumlah penumpang TransJakarta.

Informasi rekomendasi dapat digunakan sebagai bahan pertimbangan dalam menganalisis kebutuhan armada berdasarkan hasil prediksi yang dihasilkan oleh model.

Pengguna dapat memperhatikan nilai prediksi dan informasi rekomendasi yang ditampilkan pada aplikasi.

### 5.13 Menu Analisis Kesalahan

Menu Analisis Kesalahan digunakan untuk melihat hasil analisis kesalahan prediksi model.

Analisis dilakukan dengan memperhatikan perbedaan antara hasil prediksi dan nilai aktual.

Informasi tersebut digunakan untuk mengetahui karakteristik kesalahan model dan memahami kemampuan model dalam menghasilkan prediksi jumlah penumpang.

### 5.14 Menu File Hasil

Menu File Hasil digunakan untuk melihat dan mengunduh file keluaran yang dihasilkan selama proses pengolahan data dan pemodelan.

File hasil disimpan sesuai dengan struktur folder keluaran aplikasi.

Pengguna dapat memeriksa file yang tersedia dan mengunduh hasil yang diperlukan melalui fitur yang disediakan.

---

## 6. PENYIMPANAN HASIL PROGRAM

### 6.1 Folder Hasil Pemodelan

Aplikasi menggunakan folder hasil_xgboost sebagai lokasi penyimpanan keluaran proses pengolahan data dan pemodelan.

File yang dihasilkan dapat mencakup:

1. Dataset hasil prapemrosesan.
2. Hasil pembagian data.
3. Hasil evaluasi model.
4. Hasil prediksi.
5. Model XGBoost yang telah disimpan.
6. Metadata model.
7. File pendukung lainnya yang dihasilkan aplikasi.

Jenis dan jumlah file keluaran mengikuti proses yang telah dijalankan oleh pengguna.

### 6.2 Mengunduh Hasil

Untuk memperoleh hasil pemodelan, pengguna dapat membuka menu File Hasil dan menggunakan fitur unduh yang tersedia.

Pastikan proses pemodelan telah selesai sebelum mengunduh file keluaran.

---

## 7. PENANGANAN KESALAHAN

Beberapa kendala yang mungkin terjadi ketika menjalankan aplikasi beserta penanganannya dijelaskan sebagai berikut.

### 7.1 Library Belum Terinstal

**Permasalahan:**

Aplikasi tidak dapat dijalankan karena terdapat library Python yang belum terinstal.

**Solusi:**

Jalankan kembali perintah berikut pada terminal:

```bash
pip install -r requirements.txt
```

### 7.2 Dataset Tidak Berhasil Dibaca

**Permasalahan:**

Dataset tidak dapat diproses oleh aplikasi.

**Solusi:**

1. Pastikan file yang diunggah menggunakan format Excel yang didukung.
2. Periksa nama kolom dataset.
3. Pastikan file tidak rusak.
4. Unggah kembali dataset yang sesuai.

### 7.3 Proses Training Mengalami Kegagalan

**Permasalahan:**

Proses pelatihan model tidak dapat diselesaikan.

**Solusi:**

1. Periksa apakah dataset telah berhasil dimuat.
2. Pastikan library yang diperlukan telah terinstal.
3. Periksa kembali format dan isi dataset.
4. Jalankan kembali aplikasi setelah memperbaiki kendala.

### 7.4 Aplikasi Tidak Dapat Dibuka

**Permasalahan:**

Browser tidak menampilkan halaman aplikasi.

**Solusi:**

1. Periksa terminal untuk mengetahui pesan kesalahan.
2. Pastikan perintah Streamlit telah dijalankan.
3. Pastikan alamat lokal yang dibuka sesuai dengan alamat yang ditampilkan pada terminal.
4. Jalankan kembali aplikasi apabila server telah berhenti.

---

## 8. PENUTUP

Manual program ini disusun sebagai panduan penggunaan aplikasi prediksi jumlah penumpang TransJakarta menggunakan metode XGBoost Regression.

Melalui panduan ini, pengguna diharapkan dapat memahami kebutuhan sistem, melakukan instalasi program, menjalankan aplikasi, mengunggah dataset, menggunakan setiap menu, serta memperoleh hasil pemodelan dan prediksi.

Aplikasi ini diharapkan dapat membantu proses analisis jumlah penumpang TransJakarta melalui penerapan metode machine learning dan penyajian informasi prediksi sebagai bahan pendukung pengambilan keputusan layanan transportasi.

---

**AKHIR MANUAL PROGRAM**