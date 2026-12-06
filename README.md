# DamingKelompok5
# DamingKelompok5
# Klasterisasi Kabupaten/Kota Berdasarkan Fluktuasi Harga Bahan Pokok Di Indonesia Menggunakan K-Means++ Dan DBSCAN

Repositori ini berisi dataset dan notebook eksperimen clustering yang membandingkan kinerja algoritma K-Means, K-Means++, dan DBSCAN dalam mengelompokkan kabupaten/kota berdasarkan karakteristik perubahan dan fluktuasi harga lima komoditas pangan. Penelitian menggunakan data harga dari Sistem Pemantauan Pasar dan Kebutuhan Pokok (SP2KP) selama Oktober 2026. Pengelompokan dilakukan berdasarkan fitur perubahan harga dan volatilitas, bukan hanya berdasarkan tingkat harga rata-rata.

## Dataset

Dataset yang digunakan adalah **Tabulasi SP2KP** dalam format Excel. Dataset awal terdiri atas 2.326 baris dan 28 kolom, yang mencakup kode wilayah, provinsi, kabupaten/kota, komoditas, HET/HA, serta data harga pada 22 tanggal pengamatan selama Oktober 2026.

Lima komoditas yang digunakan dalam penelitian ini adalah:

- Bawang Merah
- Bawang Putih Honan
- Cabai Merah Besar
- Cabai Merah Keriting
- Cabai Rawit Merah

Berdasarkan pemeriksaan awal, dataset mencakup 514 kabupaten/kota. Sebanyak 326 wilayah memiliki data untuk kelima komoditas. Selanjutnya, proses penyaringan dan pemeriksaan kelengkapan menghasilkan 322 wilayah yang digunakan dalam pembentukan fitur. Dataset akhir hasil pembersihan terdiri atas 1.610 baris dan 28 kolom.

Ringkasan preprocessing berdasarkan keluaran notebook:

| **Keterangan** | **Jumlah** |
| --- | ---: |
| Jumlah baris awal | 2.326 |
| Jumlah wilayah awal | 514 |
| Wilayah tidak lengkap yang dihapus | 188 |
| Wilayah dengan missing value lebih dari satu yang dihapus | 4 |
| Jumlah wilayah akhir | 322 |
| Jumlah baris akhir | 1.610 |
| Missing value sebelum penanganan | 67 |
| Missing value setelah penanganan | 0 |
| Total outlier terdeteksi dan dipertahankan | 1.953 |

Nilai outlier diperiksa menggunakan metode Interquartile Range (IQR). Outlier dipertahankan dalam dataset agar variasi harga yang ekstrem tetap dapat dianalisis sebagai bagian dari karakteristik fluktuasi harga.

## Tahapan Pengolahan Data

Pengolahan data dilakukan melalui beberapa tahapan berikut:

1. **Pemeriksaan dataset:** memeriksa ukuran data, tipe data, missing value, duplikasi, nilai nol atau negatif, serta kelengkapan lima komoditas pada setiap wilayah.
2. **Exploratory Data Analysis (EDA):** menganalisis statistik harga, rata-rata, median, standar deviasi, harga minimum dan maksimum, serta tren harga berdasarkan tanggal pengamatan.
3. **Penyaringan data:** memilih lima komoditas penelitian dan mempertahankan wilayah yang memenuhi kriteria kelengkapan data.
4. **Penanganan missing value:** melakukan pemeriksaan dan penanganan nilai kosong hingga fitur yang digunakan tidak memiliki missing value.
5. **Pemeriksaan outlier:** mendeteksi outlier menggunakan IQR. Nilai outlier tetap dipertahankan.
6. **Feature engineering:** membentuk fitur karakteristik harga dan perubahan harga untuk setiap komoditas.
7. **Standardisasi:** melakukan standardisasi terhadap 20 fitur clustering menggunakan `StandardScaler`.

## Feature Engineering

Setiap wilayah direpresentasikan menggunakan 25 fitur yang dibentuk dari lima komoditas. Fitur tersebut terdiri atas:

- **MeanPrice:** rata-rata harga setiap komoditas.
- **MeanAbsChange:** rata-rata nilai absolut perubahan harga per hari.
- **MeanSignedChange:** rata-rata perubahan harga bertanda, untuk menggambarkan kecenderungan kenaikan atau penurunan.
- **StdChange:** standar deviasi perubahan harga per hari, untuk menggambarkan variasi perubahan harga.
- **CV (Coefficient of Variation):** koefisien variasi harga yang menggambarkan variasi relatif terhadap rata-rata harga.

Dari 25 fitur tersebut, lima fitur `MeanPrice` disimpan untuk membantu analisis profil cluster. Sementara itu, **20 fitur perubahan dan fluktuasi harga** digunakan sebagai masukan algoritma clustering.

Fitur yang digunakan untuk clustering adalah kombinasi `MeanAbsChange`, `MeanSignedChange`, `StdChange`, dan `CV` dari masing-masing lima komoditas. Sebelum clustering, seluruh fitur distandardisasi menggunakan `StandardScaler`.

## Konfigurasi Eksperimen

Penelitian membandingkan tiga algoritma clustering, yaitu K-Means, K-Means++, dan DBSCAN. Seluruh algoritma menggunakan data hasil standardisasi dengan 322 data wilayah dan 20 fitur.

### 1. K-Means

K-Means digunakan sebagai algoritma clustering berbasis centroid. Penentuan jumlah cluster diuji menggunakan variasi nilai K dari 2 sampai 10. Evaluasi jumlah cluster dilakukan menggunakan Elbow Method dan Silhouette Score.

Konfigurasi yang digunakan:

- Jumlah cluster: `2`
- Inisialisasi centroid: `random`
- `n_init`: `10`
- `random_state`: `42`

Jumlah cluster terbaik yang dipilih berdasarkan Silhouette Score adalah 2.

### 2. K-Means++

K-Means++ merupakan variasi inisialisasi centroid pada K-Means yang digunakan untuk menentukan titik awal centroid secara lebih terarah.

Konfigurasi yang digunakan:

- Jumlah cluster: `2`
- Inisialisasi centroid: `k-means++`
- `n_init`: `10`
- `random_state`: `42`

K-Means dan K-Means++ dibandingkan menggunakan jumlah cluster serta data masukan yang sama.

### 3. DBSCAN

DBSCAN merupakan algoritma clustering berbasis kepadatan yang dapat mengidentifikasi wilayah yang tidak masuk ke dalam cluster sebagai noise atau outlier.

Pengujian dilakukan menggunakan variasi parameter berikut:

- `eps`: 1.0, 1.5, 2.0, 2.5, 3.0, 4.0, dan 5.0.
- `min_samples`: 3, 5, 8, dan 10.

Berdasarkan hasil pengujian, konfigurasi dengan Silhouette Score tertinggi adalah:

- `eps`: `1.5`
- `min_samples`: `5`
- Jumlah cluster: `2`
- Jumlah wilayah tercluster: `72`
- Jumlah wilayah noise: `250`
- Silhouette Score: `0.3083`

Konfigurasi tersebut menghasilkan dua cluster, yaitu 65 wilayah pada cluster 0 dan 7 wilayah pada cluster 1.

## Evaluasi Model

Evaluasi clustering dilakukan menggunakan tiga metrik:

- **Silhouette Score:** mengukur kesesuaian objek dengan cluster tempat objek tersebut berada dibandingkan dengan cluster lain. Nilai yang lebih tinggi menunjukkan pemisahan cluster yang lebih baik.
- **Davies-Bouldin Index (DBI):** mengukur kemiripan antarcluster berdasarkan kekompakan dan pemisahan cluster. Nilai yang lebih rendah menunjukkan hasil yang lebih baik.
- **Calinski-Harabasz Index (CHI):** membandingkan variasi antarcluster dengan variasi di dalam cluster. Nilai yang lebih tinggi menunjukkan pemisahan cluster yang lebih baik.

Untuk DBSCAN, evaluasi metrik internal dilakukan pada data yang bukan noise. Oleh karena itu, jumlah data yang dievaluasi pada DBSCAN berbeda dari K-Means dan K-Means++.

## Ringkasan Hasil Eksperimen

### Perbandingan hasil evaluasi

| **Metode** | **Jumlah Cluster** | **Data Dievaluasi** | **Noise** | **Silhouette Score** | **DBI** | **CHI** |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| K-Means | 2 | 322 | 0 | 0,2987 | 1,9657 | 67,1627 |
| K-Means++ | 2 | 322 | 0 | 0,2987 | 1,9657 | 67,1627 |
| DBSCAN (`eps=1.5`, `min_samples=5`) | 2 | 72 | 250 | **0,3083** | **0,9581** | 17,3711 |
| DBSCAN (`eps=2.0`, `min_samples=3`) | 2 | 149 | 173 | 0,1664 | 1,1622 | 4,6862 |

Catatan: nilai Silhouette Score, DBI, dan CHI DBSCAN dihitung pada data non-noise, sedangkan K-Means dan K-Means++ dievaluasi menggunakan seluruh 322 wilayah. Karena jumlah data evaluasi berbeda, nilai metrik tersebut perlu ditafsirkan secara hati-hati dan tidak dibandingkan secara langsung tanpa mempertimbangkan jumlah wilayah yang berhasil dikelompokkan.

### Distribusi anggota cluster

**K-Means dan K-Means++**

| **Cluster** | **Jumlah Wilayah** | **Persentase** |
| --- | ---: | ---: |
| Cluster 0 | 85 | 26,4% |
| Cluster 1 | 237 | 73,6% |
| **Total** | **322** | **100%** |

Kedua algoritma menghasilkan label cluster yang sama pada seluruh 322 wilayah atau memiliki kesamaan hasil sebesar 100%.

**DBSCAN (`eps=1.5`, `min_samples=5`)**

| **Kategori** | **Jumlah Wilayah** |
| --- | ---: |
| Cluster 0 | 65 |
| Cluster 1 | 7 |
| Noise | 250 |
| **Total** | **322** |

Hasil DBSCAN menunjukkan bahwa sebagian besar wilayah dikategorikan sebagai noise berdasarkan parameter yang digunakan. Dengan demikian, meskipun konfigurasi tersebut memperoleh Silhouette Score tertinggi di antara konfigurasi DBSCAN yang diuji, cakupan wilayah yang berhasil dikelompokkan masih terbatas.

## Cara Menjalankan

1. Unduh atau clone repositori:

   ```bash
   git clone https://github.com/USERNAME/REPOSITORY.git
   ```

2. Masuk ke direktori repositori:

   ```bash
   cd REPOSITORY
   ```

3. Instal Python dan pustaka yang digunakan:

   ```bash
   pip install numpy pandas matplotlib scikit-learn openpyxl jupyter
   ```

4. Pastikan file `TabulasiSP2KP.xlsx` berada pada direktori yang sama dengan notebook.

5. Jalankan Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Buka notebook `Experimen.ipynb` dan jalankan seluruh sel secara berurutan dari atas ke bawah.

Notebook akan menjalankan pemeriksaan dataset, EDA, preprocessing, feature engineering, standardisasi, penentuan jumlah cluster, pengujian K-Means dan K-Means++, pengujian parameter DBSCAN, evaluasi model, serta profiling hasil cluster.

## Keterbatasan

Beberapa keterbatasan dalam eksperimen ini meliputi:

1. Data yang digunakan hanya mencakup periode pengamatan Oktober 2026, sehingga hasil clustering belum menggambarkan pola fluktuasi harga dalam jangka panjang atau perubahan musiman.
2. Wilayah yang digunakan dibatasi pada 322 kabupaten/kota yang memenuhi kriteria kelengkapan data lima komoditas.
3. Sebanyak 20 fitur perubahan dan fluktuasi harga digunakan untuk clustering, sedangkan lima fitur rata-rata harga disimpan untuk analisis profil dan tidak menjadi masukan model.
4. Nilai outlier hasil pemeriksaan IQR dipertahankan. Keputusan ini memungkinkan variasi ekstrem tetap dianalisis, tetapi juga dapat memengaruhi jarak dan pembentukan cluster.
5. K-Means dan K-Means++ menghasilkan pembagian cluster yang identik pada eksperimen ini, sehingga perbedaan hasil kedua metode belum terlihat pada konfigurasi yang diuji.
6. DBSCAN menghasilkan jumlah noise yang besar pada konfigurasi dengan Silhouette Score tertinggi. Hal ini menunjukkan adanya trade-off antara kualitas pemisahan cluster pada data yang terkelompok dan cakupan wilayah yang berhasil dikelompokkan.
7. Ruang pencarian parameter DBSCAN dibatasi pada variasi `eps` dan `min_samples` yang telah ditentukan.

Penelitian selanjutnya dapat menggunakan periode pengamatan yang lebih panjang, menguji variasi parameter dan strategi penanganan outlier, serta mengevaluasi keseimbangan antara kualitas cluster dan jumlah wilayah yang berhasil dikelompokkan.

---
