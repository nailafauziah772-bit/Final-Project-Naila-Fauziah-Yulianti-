# 🌸 Toko N'Charm — Website E-Commerce

Prototype website e-commerce untuk **Toko N'Charm**, toko online yang menjual keycharm, strap handphone, dan resin keycharm dengan gaya *cute & aesthetic*.

---

## 📋 Daftar Isi

- [Business Overview](#-business-overview)
- [Technical Documentation](#-technical-documentation)
- [Cara Menjalankan](#-cara-menjalankan)
- [Struktur Folder](#-struktur-folder)
- [Deployment](#-deployment)
- [Kontak & Sosial Media](#-kontak--sosial-media)

---

## 💼 Business Overview

### 1. Profil Bisnis

| | |
|---|---|
| **Nama Bisnis** | Toko N'Charm |
| **Tagline** | "Temukan Keycharm & Strap Handphone Tergemas Kamu 🎀" |
| **Deskripsi** | N'Charm adalah toko aksesoris online asal Bandung yang berfokus pada keycharm, strap handphone, dan resin keycharm handmade dengan desain manis, unik, dan estetik. Setiap produk kami buat dan pilih dengan teliti, menggunakan bahan berkualitas agar tidak hanya cantik dipandang, tapi juga awet dipakai sehari-hari maupun dijadikan hadiah untuk orang tersayang. |
| **Lokasi** | Jl. Cibolerang No. 105, Kota Bandung, Jawa Barat |
| **Kontak** | hello@ncharm.id · WhatsApp 0819-1827-2127 |

**Value Proposition:**

- Produk aksesoris lucu dan aesthetic dengan harga terjangkau (mulai Rp 10.000)
- Desain unik, gemas, dan handmade (resin bunga asli, personalisasi inisial)
- Kualitas terjamin dengan rating tinggi (rata-rata di atas 4.7/5)
- Kemudahan belanja: pemesanan untuk pembayaran e-wallet dan transfer bank langsung tersedia QRIS untuk semua bank dan e-wallet
- Banyak pilihan metode pembayaran (e-wallet, transfer bank, dan COD)

### 2. Target Market & Segmentasi Pelanggan

- **Demografi:** Mulai dari remaja terutama untuk Gen Z usia 15–28 tahun & dewasa, terutama perempuan
- **Psikografis:** Menyukai produk-produk lucu, gemas, dan estetika dengan warna yang soft dan colorful
- **Perilaku belanja:** Aktif di media sosial, suka berbelanja online, dan sensitif terhadap harga namun mengutamakan tampilan produk
- **Use case:** Aksesoris pribadi, hadiah untuk teman/pasangan, self-reward

### 3. Analisis Pasar & Kompetitor

Pasar aksesoris kecil (keycharm & strap handphone) di Indonesia tumbuh seiring tren personalisasi gadget dan budaya *cute economy* di kalangan Gen Z. Kompetisi datang dari:

- Toko sejenis di marketplace yang menjual produk serupa dengan harga bersaing
- UMKM lokal dengan produk handmade resin keycharm

**Keunggulan kompetitif N'Charm:** Desain unik dan eksklusif karena desain produk hanya ada di toko N'Charm (misal "Resin Keycharm Blossom Flower" menggunakan bunga asli yang dipreservasi), pengalaman belanja langsung di website sendiri (tanpa potongan komisi marketplace), serta layanan konfirmasi pesanan personal via WhatsApp.

### 4. Strategi Manajemen Produk & Katalog

Produk dikelompokkan ke dalam 3 kategori utama:

| Kategori | Jumlah Produk | Rentang Harga |
|---|---|---|
| 🔑 Keycharm | 4 produk | Rp 10.000 – Rp 17.000 |
| 📱 Strap Handphone | 3 produk | Rp 20.000 – Rp 23.500 |
| ✨ Resin Keycharm | 3 produk | Rp 10.000 – Rp 14.000 |

Setiap produk dilengkapi:

- Foto produk
- Badge status (Terlaris, Baru, Diskon, Favorit) untuk menarik perhatian pembeli
- Deskripsi menarik & storytelling singkat (contoh: *"Gantungan kunci resin bunga asli yang dikeringkan lalu dipreservasi dalam resin bening berkualitas tinggi"*)
- Rating & jumlah ulasan sebagai social proof
- Harga coret (harga lama vs harga diskon) untuk highlight promo

**Total katalog: 10 produk**

### 5. Model Bisnis & Revenue Stream

- **Model bisnis:** Business-to-Consumer (B2C) — penjualan langsung dari toko ke pelanggan melalui website sendiri, tanpa perantara marketplace
- **Revenue stream utama:** Penjualan produk fisik (keycharm, strap handphone, resin keycharm)
- **Potensi revenue tambahan:** Custom order/personalisasi (misal inisial pada resin keycharm), bundling produk, dan kerja sama reseller di masa depan

### 6. Strategi Harga, Promosi, dan Diskon

- **Strategi harga:** Harga terjangkau (Rp 10.000 – Rp 23.500) untuk menyasar target pasar remaja/mahasiswa dengan daya beli menengah
- **Strategi diskon:** Ditampilkan melalui harga coret (*strikethrough price*) pada beberapa produk, misalnya Keycharm Dangle (Rp 15.000 → Rp 12.000) dan Resin Keycharm Blossom Flower (Rp 15.500 → Rp 12.000)
- **Badge promosi:** Label visual Diskon, Terlaris, Baru, dan Favorit digunakan sebagai *psychological trigger* agar produk lebih menarik dan mendorong keputusan beli lebih cepat
- **Promosi lanjutan (rencana):** Diskon ongkir untuk pembelian minimum, promo bundling 3 keycharm, giveaway melalui Instagram

### 7. Proses Checkout & Simulasi Payment Gateway

Alur checkout pada website:

1. Pelanggan menambahkan produk ke keranjang (*Add to Cart*)
2. Pelanggan dapat mengubah jumlah (*Update Quantity*) atau menghapus produk (*Remove*) dari keranjang
3. Total belanja dihitung otomatis
4. Pelanggan mengisi nama, nomor telepon & alamat pengiriman
5. Pelanggan memilih metode pembayaran (simulasi payment gateway):
   - 📱 E-wallet (Dana, OVO, dan GoPay)
   - 🏦 Transfer Bank (semua bank)
   - 💵 COD (Bayar di Tempat)
6. Jika pelanggan memilih pembayaran e-wallet atau transfer bank, maka setelah klik "Bayar Sekarang" akan muncul QRIS yang bisa digunakan untuk semua pembayaran online
7. Jika pelanggan memilih pembayaran COD, sistem langsung memprosesnya
8. Setelah sistem memverifikasi, sistem akan membuat ID Pesanan unik otomatis dan menampilkan halaman konfirmasi "Pembayaran Berhasil"
9. Rincian pesanan dapat diteruskan ke WhatsApp toko yang terlampir di bagian kontak

### 8. Rencana SEO, Keamanan, dan Pemeliharaan

**SEO:**
- Penggunaan judul halaman deskriptif (N'Charm Store) dan struktur heading (H1/H2) yang jelas per section
- Deskripsi produk kaya kata kunci relevan (misal "gantungan kunci", "strap handphone", "resin keycharm")
- Alt text pada setiap gambar produk untuk aksesibilitas & indexing gambar
- Rencana pengembangan: menambahkan meta description, Open Graph tag, dan sitemap.xml

**Keamanan:**
- Validasi form sederhana sebelum checkout (nama, nomor telepon & alamat wajib diisi)
- Untuk payment digital telah disediakan QRIS toko agar melindungi transaksi dari kecurangan (seperti pemalsuan struk atau QRIS fiktif) dan memastikan dana masuk ke rekening toko secara real time tanpa risiko uang hilang
- Untuk versi produksi: perlu HTTPS (otomatis tersedia di GitHub Pages), validasi input lebih ketat, serta payment gateway resmi (Midtrans/Xendit) yang sudah tersertifikasi PCI-DSS agar data pembayaran aman

**Pemeliharaan:**
- Update katalog produk secara berkala (tambah/kurangi stok, produk baru)
- Monitoring data melalui Google Analytics untuk evaluasi performa website secara rutin
- Backup kode secara berkala melalui version control (Git)

### 9. Rencana Penggunaan Data Analytics untuk Pengambilan Keputusan

Website ini dirancang untuk diintegrasikan dengan Google Analytics guna memantau metrik berikut:

| Metrik | Insight yang Diperoleh |
|---|---|
| Bounce Rate | Mengukur seberapa cepat pengunjung meninggalkan situs — indikasi apakah hero banner/UX perlu diperbaiki |
| Conversion Rate | Persentase pengunjung yang berhasil checkout — menilai efektivitas funnel belanja |
| Produk Terpopuler (via klik +Keranjang) | Menentukan produk mana yang perlu di-restock atau dipromosikan lebih |
| Sumber Trafik | Mengetahui kanal promosi paling efektif (Instagram, WhatsApp, pencarian organik) |
| Perangkat Pengunjung | Memastikan pengalaman mobile tetap optimal karena mayoritas target pasar berbelanja lewat HP |

Data ini digunakan untuk pengambilan keputusan bisnis, seperti: produk mana yang perlu diberi diskon tambahan, kategori mana yang perlu diperluas, dan waktu terbaik untuk melakukan promosi.

---

## 🛠 Technical Explanation

### Tech Stack

- **HTML5** — struktur halaman & konten
- **CSS3** — styling, tema *cute & aesthetic*, dan tampilan responsif (mobile, tablet, laptop)
- **JavaScript (Vanilla)** — logika keranjang belanja, filter & pencarian produk, manajemen akun (admin/pelanggan), dan manajemen stok

### Fitur Utama

- 🛍️ Katalog produk dengan filter kategori & pencarian
- 🛒 Keranjang belanja (tambah, ubah qty, hapus produk) dengan reservasi stok otomatis
- 👤 Sistem akun **Admin** & **Pelanggan** (login/daftar) berbasis `localStorage`
- 📦 Panel Admin untuk mengelola stok produk secara manual (tambah/kurang)
- 💳 Simulasi metode pembayaran: E-wallet, Transfer Bank (QRIS), dan COD
- 📱 Form checkout lengkap (nama, nomor telepon, alamat pengiriman)
- ✅ Halaman konfirmasi "Pembayaran Berhasil" dengan ID Pesanan otomatis
- 📖 Section "Tentang" (deskripsi toko) & "Sejarah N'Charm"
- 📐 Tampilan responsif penuh untuk HP, tablet, dan laptop

---

**Akun demo Admin** (untuk mencoba Panel Stok):
- Username: `admin`
- Password: `admin123`

---

## 📂 Struktur Folder

```
ncharm-store/
├── index.html      # Struktur halaman utama (beranda,Tentang,Sejarah,Produk,Kategori, dan Kontak.)
├── style.css        # Seluruh styling & responsive design
├── script.js         # Logika keranjang, filter, pencarian, akun, dan stok
└── README.md        # Dokumentasi proyek
```

---

---

## 📞 Kontak & Sosial Media

- **Alamat:** Jl. Cibolerang No. 105, Kota Bandung, Jawa Barat
- **Email:** hello@ncharm.id
- **WhatsApp:** 0819-1827-2127
- **Instagram:** (isi tautan Instagram toko di sini)

---

<p align="center">Dibuat dengan 💖 oleh Toko N'Charm</p>
