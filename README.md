# Analisis Dataset Steam — Milestone 1 & 2

Notebook ini berisi analisis data eksploratif (EDA) dan lanjutan untuk dataset platform game Steam. Dokumentasi di bawah ini menjelaskan tentang dataset, sumber, cara menjalankan program, serta ringkasan temuan utama pada setiap milestone.

---

## 1. Deskripsi Dataset & Sumber
* **Nama Dataset**: Steam Games Dataset
* **Sumber Data**: Dari Kaggle [Steam Store Games Dataset](https://www.kaggle.com/datasets/nikdavis/steam-store-games)
* **Deskripsi**: Dataset ini mencakup daftar 27.075 game yang rilis di platform Steam beserta berbagai atribut penting, seperti nama game (`name`), tanggal rilis (`release_date`), pengembang (`developer`), penerbit (`publisher`), sistem operasi yang didukung (`platforms`), batasan umur (`required_age`), jumlah prestasi (`achievements`), jumlah penilaian positif & negatif (`positive_ratings`, `negative_ratings`), rata-rata dan median waktu bermain (`average_playtime`, `median_playtime`), estimasi pemilik (`owners`), serta harga game (`price`).

---

## 2. Cara Menjalankan Notebook
1. Hubungkan Runtime dengan klik tombol **Connect** di pojok kanan atas untuk menghubungkan runtime Google Colab.
2. Jalankan setiap sel kode mulai dari atas ke bawah secara berurutan dengan menekan tombol **Play** atau pintasan `Shift + Enter`.
3. **Langkah Kerja Utama**:
   * **Milestone 1 (Eksplorasi Data Awal)**:
     * **STEP 1**: Memuat pustaka analisis & visualisasi (`numpy`, `pandas`, `matplotlib`, `seaborn`, `plotly`) dan mengimpor dataset secara langsung melalui URL raw GitHub.
     * **STEP 2**: Memeriksa keberadaan nilai kosong (*missing values*) serta data ganda (*duplicates*).
     * **STEP 3 & 4**: Menghitung ukuran pemusatan data (Mean, Median) dan penyebaran data (Standar Deviasi, IQR, CV).
     * **STEP 5**: Menampilkan visualisasi data univariat (*Boxplot* dengan skala logaritmik untuk deteksi *outlier* serta *Histogram* distribusi frekuensi dan platform teratas).
   * **Milestone 2 (Analisis Lanjutan / Pemodelan)**:
     * **STEP 1**: Menjalankan perintah fungsi menghitung Confidence Interval (CI) 95% dari dataset sebelumnya.
     * **STEP 2**: Jalankan Sel Uji Hipotesis 1, 2, dan 3 secara berurutan untuk menguji statistik inferensial ) dan langsung memunculkan nilai statistik, p-value, effect size, serta kesimpulan bisnis secara otomatis.
     * **STEP 3 **:Jalankan Sel Uji One-way ANOVA untuk mendapatkan analisis komparatif tambahan perbandingan harga di top 3 platform rilis 
     * **STEP 5**:  Menampilkan Tabel Ringkasan Hasil Akhir 

---

## 3. Ringkasan Insight Utama

### Milestone 1
* **Kualitas Data Bersih**: Dari total **27.075 baris** dan **18 kolom**, tidak ditemukan data duplikat (`0 duplicates`). Nilai kosong (*missing values*) sangat minim dan hanya terdapat pada kolom `developer` (1 data) serta `publisher` (14 data).
* **Pasar Didominasi Game Murah**: Setengah dari total game di Steam dijual dengan harga di bawah **$3.99 USD** (nilai median), dengan rata-rata harga **$6.08 USD**, menunjukkan bahwa pasar Steam sangat ramah untuk game indie atau game berharga terjangkau.
* **Dominasi Sistem Operasi Windows**: Mayoritas mutlak game di Steam dirilis secara eksklusif untuk pengguna Windows (`windows` saja mendominasi proporsi distribusi platform dibandingkan dukungan lintas platform `windows;mac;linux` maupun `windows;mac`).
* **Fenomena Keterlibatan & Penilaian Ekstrem**: Sebagian besar game di Steam memiliki keterlibatan pemain yang rendah (median waktu bermain `0` menit, median rating positif `24`), namun terdapat sekelompok kecil game populer (*extreme outliers*) dengan jutaan rating positif dan ratusan ribu menit waktu bermain.

### Milestone 2

* ### **1. Estimasi Parameter (Confidence Interval 95%)**
* **Metrik Utama (Harga Game - `price`):** Rata-rata harga game di platform Steam berada pada rentang **5.98 USD hingga 6.17 USD** dengan tingkat kepercayaan 95%.
* **Implikasi:** Rentang harga ini menegaskan bahwa mayoritas game yang didistribusikan di Steam berfokus pada pasar anggaran menengah ke bawah (ekonomis).

### **2. Pengujian Hipotesis & Temuan Utama**

#### **A. Perbedaan Keberhasilan Game Murah vs Premium (Welch's t-test)**
* **Hasil:** Ada perbedaan rata-rata rating positif yang signifikan antara game murah ($\le$ 5 USD) dan game premium (> 5 USD) ($p < 0.05$).
* **Bahasa Bisnis:** Game premium cenderung mendapatkan jumlah rata-rata rating positif yang lebih tinggi dibandingkan game murah, kemungkinan didorong oleh kualitas produksi (*production value*) yang lebih tinggi sehingga memicu kepuasan pengguna yang lebih besar.

#### **B. Hubungan Ketersediaan Bahasa Inggris dan Platform Target (Chi-Square)**
* **Hasil:** Ada hubungan ketergantungan yang signifikan antara opsi bahasa Inggris dan sistem operasi target rilis ($p < 0.05$).
* **Bahasa Bisnis:** Pengembang game yang menargetkan multi-platform (Windows, Mac, Linux) hampir selalu menyediakan opsi lokalisasi bahasa Inggris untuk memaksimalkan aksesibilitas global.

#### **C. Hubungan Popularitas Game (Korelasi Pearson)**
* **Hasil:** Hubungan korelasi positif yang sangat kuat ($r = 0.7628, p < 0.05$) antara jumlah rating positif dan negatif.
* **Bahasa Bisnis:** Game yang populer secara alami akan memicu polarisasi opini publik. Semakin tinggi keterpaparan pasar (*market exposure*), semakin tinggi pula volume interaksi baik dari pengguna yang puas maupun yang kecewa.

#### **D. Perbedaan Harga Berdasarkan Platform Rilis (One-way ANOVA + Post-hoc Tukey)**
* **Hasil:** Terdapat perbedaan harga rata-rata yang signifikan berdasarkan platform rilis ($p < 0.05$).
* **Bahasa Bisnis:** Uji lanjutan Tukey HSD mengonfirmasi bahwa game yang dirilis secara multi-platform (`windows;mac;linux`) memiliki harga rata-rata yang signifikan lebih tinggi dibanding game yang eksklusif di `windows`. Portabilitas antar-platform memberikan nilai tambah yang memungkinkan pengembang menetapkan harga premium.

### Milestone 3

#### **1. Validasi Central Limit Theorem (Sampling Distribution)**
* **Populasi Harga (`price`)**: Rata-rata populasi sebesar **$6.0782 USD** dengan standar deviasi **$7.8748 USD**.
* **Konvergensi Standard Error (SE)**: Simulasi 2.000 kali pengambilan sampel menunjukkan nilai SE empiris menyusut seiring bertambahnya ukuran sampel dan sangat mendekati nilai SE teoritis:
  * **$n = 30$**: SE Empiris = `1.4094` vs SE Teori = `1.4377`
  * **$n = 300$**: SE Empiris = `0.4519` vs SE Teori = `0.4547`
  * **$n = 3000$**: SE Empiris = `0.1447` vs SE Teori = `0.1438`
* **Implikasi**: Semakin besar ukuran sampel yang diambil, distribusi rata-rata sampel semakin mengerucut mendekati rata-rata populasi aslinya dan membentuk distribusi normal.

#### **2. Estimasi Selisih Harga: Teori vs Bootstrap (95% CI)**
* **Perbandingan Grup**: Rata-rata harga game eksklusif `windows` adalah **$6.0091 USD** ($n = 18.398$), sedangkan game multiplatform `windows;mac;linux` adalah **$6.4798 USD** ($n = 4.623$), menghasilkan selisih rata-rata aktual sebesar **$-0.4706 USD$**.
* **Konsistensi Metode**:
  * **95% CI (Bootstrap 2.000 resamples)**: **(-0.6778, -0.2620) USD**
  * **95% CI (Rumus Teori Welch t-interval)**: **(-0.6786, -0.2626) USD**
* **Implikasi**: Karena seluruh interval berada di bawah 0 (negatif), terbukti secara konsisten bahwa game multiplatform memiliki harga rata-rata yang signifikan lebih tinggi (sekitar $0.47 USD) dibandingkan game khusus Windows.

#### **3. Power Analysis & Evaluasi Ukuran Sampel**
* **Kebutuhan Sampel Ideal**: Untuk mendeteksi *Minimum Detectable Effect* (MDE) sebesar **$0.20 USD** (*Cohen's d* = `0.0258`) dengan Power 80% dan Alpha 5%, dibutuhkan minimal **23.621 sampel per grup**.
* **Evaluasi Risiko**: Jumlah sampel aktual pada grup multiplatform ($n = 4.623$) masih di bawah kebutuhan ideal tersebut sehingga secara teoretis memiliki risiko *Type II Error* jika efeknya kecil. Namun, karena selisih harga aktual ($0.4706 USD$) jauh melampaui batas MDE ($0.20 USD$), perbedaan tersebut tetap terdeteksi secara signifikan.

#### **4. Rekomendasi Keputusan Bisnis (Ship or Not)**
| Eksperimen / Perbandingan | Batas Bawah CI (95%) | Batas Atas CI (95%) | Target Praktis (MDE) | Keputusan | Justifikasi & Risiko |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Harga Game (`windows` vs `windows;mac;linux`)** | -0.6778 USD | -0.2620 USD | $\pm$ 0.20 USD | **SHIP** | Rentang CI sepenuhnya negatif dan melampaui batas MDE (-0.20 USD). Rilis multiplatform direkomendasikan karena segmen pasar lintas sistem operasi mampu menyerap harga jual rata-rata yang lebih tinggi, dengan catatan perlu mempertimbangkan biaya *porting* ke Mac dan Linux. |
