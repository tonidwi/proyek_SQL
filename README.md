# 📊 SQL Data Analysis Portfolio

Halo! Selamat datang di repositori portofolio SQL saya. 👋  
Di sini, saya mengumpulkan berbagai studi kasus analisis data yang saya kerjakan menggunakan SQL—mulai dari eksplorasi data mentah, pembersihan data, hingga menjawab pertanyaan bisnis yang konkret.

---

## 🛠️ Tech Stack & Tools
* **Database Engine:** PostgreSQL / MySQL *(sesuaikan dengan yang kamu pakai)*
* **SQL Concepts:** `JOIN`, `CTE (WITH)`, `Window Functions`, `Subqueries`, `Aggregations`, `Case When`
* **Visualisasi & Pendukung:** Excel / Power BI / Python *(opsional, hapus jika murni SQL)*

---

## 📂 Daftar Proyek

Berikut adalah beberapa studi kasus yang bisa kamu jelajahi di repositori ini:

### 1. [Retail Sales & Customer Behavior Analysis]
> **Konteks:** Manajemen ingin memahami kontribusi kategori dan produk terhadap pendapatan, pola pembelian ulang pelanggan, serta performa wilayah dan pembatalan pesanan selama Januari 2024 – Desember 2025.

* **Highlight Query:** Menggunakan `CTE` untuk perhitungan bertahap, `LAG()` untuk pertumbuhan *year-over-year*, `COUNT(*) FILTER (WHERE ...)` untuk *repeat rate* dan *cancellation rate*, serta `JOIN` tiga hingga empat tabel.
* **Key Insight:**
  * Kategori Elektronik (1 dari 5 kategori, sekitar 20%) menyumbang sekitar 65% total pendapatan selesai (Rp46.870.000 dari Rp72.387.000).
  * Pendapatan naik 5,81% pada 2025 dibanding 2024, dengan 90% pelanggan melakukan pembelian lebih dari sekali.
* 🔗 **[Lihat Query & Penjelasan Lengkap](https://github.com/tonidwi/Retail-Sales-Customer-Behavior-Analysis/blob/main/Retail%20Sales%20%26%20Customer%20Behavior/README.md)**

---

### 2. [Nama Proyek Kedua, misal: Deteksi Anomali & Efisiensi Operasional Pengiriman]
> **Konteks:** Mengevaluasi keterlambatan pengiriman berdasarkan wilayah dan mencari tahu bottleneck di rute tertentu.

* **Highlight Query:** `DATEDIFF`, `CASE WHEN` untuk kategorisasi SLA, dan `AVG() OVER (PARTITION BY ...)`.
* **Key Insight:**
  * Wilayah X memiliki rata-rata keterlambatan 2 hari lebih lama dibanding rata-rata nasional.
  * Pengiriman di akhir pekan memiliki tingkat ketepatan waktu 15% lebih tinggi.
* 🔗 **[Lihat Query & Penjelasan Lengkap](./folder-proyek-2)**

---

### 3. [Nama Proyek Ketiga, misal: Segmentasi Pelanggan dengan Metode RFM]
> **Konteks:** Membantu tim marketing mengelompokkan pelanggan berdasarkan *Recency, Frequency, dan Monetary* agar kampanye lebih tepat sasaran.

* **Highlight Query:** `NTILE(4)` untuk pembagian kuartil skor RFM dan `STRING_AGG`.
* **Key Insight:**
  * Ditemukan segmen *Champions* (12% dari total user) yang menghasilkan 40% total transaksi.
* 🔗 **[Lihat Query & Penjelasan Lengkap](./folder-proyek-3)**

---

## 💡 Cara Membaca Repositori Ini
Setiap folder proyek di atas sudah dilengkapi dengan:
1. **`dataset/`** — Sumber data atau skema tabel (ERD) yang digunakan.
2. **`queries.sql`** — Kumpulan query yang sudah diberi komentar penjelasan di tiap langkahnya.
3. **`README.md`** — Ringkasan masalah, pendekatan analisis, dan hasil temuan utama.

---

## 📫 Mari Terhubung!
Punya masukan soal query saya, atau ingin berdiskusi seputar data? Jangan ragu untuk menyapa!

* **LinkedIn:** [Nama Kamu](https://linkedin.com/in/username-kamu)
* **Portfolio Web:** [Link Website / GitHub Pages](https://username.github.io)
* **Email:** emailkamu@example.com
