# Mini Drive UMKM

**Sistem Penyimpanan Foto Produk UMKM Berbasis Object Storage**

## Deskripsi Proyek

Mini Drive UMKM merupakan proyek implementasi sistem penyimpanan foto produk UMKM menggunakan konsep Object Storage yang kompatibel dengan Amazon S3.

Proyek ini dibuat untuk memenuhi tugas kelompok mata kuliah Sistem Terdistribusi. Implementasi dilakukan menggunakan Python, boto3, Google Colab, dan Moto sebagai simulasi layanan S3.

## Tujuan Proyek

Mempelajari konsep dan cara kerja Object Storage, khususnya dalam proses penyimpanan, pengelolaan, dan pemberian akses terhadap file menggunakan API yang kompatibel dengan Amazon S3.

## Teknologi yang Digunakan

- **Python** — Bahasa pemrograman.
- **Google Colab** — Lingkungan untuk menjalankan program.
- **boto3** — Library Python untuk berinteraksi dengan layanan S3.
- **Moto** — Library untuk simulasi layanan AWS S3.
- **S3 API** — Antarmuka untuk pengelolaan object storage.

## Fitur Utama

1. **Create Bucket** — Membuat bucket penyimpanan bernama `mini-drive-umkm`.
2. **Upload Object** — Mengunggah lima foto produk UMKM.
3. **List Objects** — Menampilkan daftar file menggunakan prefix `produk/`.
4. **Get Object** — Mengambil objek berdasarkan nama file.
5. **Presigned URL** — Membuat tautan akses sementara dengan masa berlaku 600 detik atau 10 menit.

## Struktur Repository

```text
mini-drive-umkm/
│
├── Mini_Drive_UMKM.ipynb
│
├── screenshots/
│   ├── README.md
│   ├── bucket.png
│   ├── upload-foto.png
│   ├── list-objects.png
│   ├── get-object.png
│   └── presigned-url.png
│
└── README.md
```

## Cara Menjalankan Program

1. Buka file `Mini_Drive_UMKM.ipynb` melalui Google Colab.
2. Jalankan cell instalasi library yang dibutuhkan.
3. Jalankan cell import library dan inisialisasi simulasi Moto.
4. Jalankan proses pembuatan bucket.
5. Unggah lima foto produk UMKM.
6. Jalankan pengujian List Objects dan Get Object.
7. Jalankan proses pembuatan Presigned URL.

**Catatan:** Jalankan seluruh cell secara berurutan dalam satu sesi runtime agar data simulasi tetap tersedia.

## Hasil Pengujian

Berdasarkan implementasi yang dilakukan, fitur-fitur berikut berhasil dijalankan:

- Bucket `mini-drive-umkm` berhasil dibuat.
- Lima foto produk UMKM berhasil diunggah.
- Daftar objek dengan prefix `produk/` berhasil ditampilkan.
- Pengambilan objek menggunakan Get Object berhasil dilakukan.
- Presigned URL berhasil dibuat dengan masa berlaku 600 detik.

Dokumentasi hasil pengujian dapat dilihat pada folder [screenshots](screenshots/).

## Catatan Implementasi

Proyek ini menggunakan Moto sebagai mock service untuk menyimulasikan layanan Amazon S3. Dengan demikian, proses pembuatan bucket, upload, listing, pengambilan objek, dan pembuatan Presigned URL dilakukan dalam lingkungan simulasi.

Presigned URL berhasil dihasilkan, tetapi pada konfigurasi Moto yang digunakan, URL tersebut bukan tautan publik yang dapat diakses langsung melalui browser.

Data penyimpanan juga bersifat sementara selama sesi simulasi berjalan.

## Video Demonstrasi

Tautan video demonstrasi akan ditambahkan setelah proses perekaman dan pengeditan selesai.

## Anggota Kelompok 2

1. Arafah Salsabila R.P (2403010104)
2. Rendi Aditya Saputra (2403010103)
3. Daffa Jauhar Ramdani (2403010102)
4. Noneng Rianti (2403010080)

## Pernyataan Penggunaan AI

Dalam pengerjaan proyek ini, AI digunakan sebagai alat bantu untuk memahami konsep, membantu penyusunan kode, dan menyusun dokumentasi. Seluruh implementasi dan hasil pengujian diperiksa kembali oleh anggota kelompok.
