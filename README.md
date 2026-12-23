# Kelas Kosong FST

Website untuk melihat ketersediaan ruang kelas di Gedung Fakultas Sains dan Teknologi (FST) UIN Syarif Hidayatullah Jakarta, lengkap dengan denah per lantai.

**Buka website:** https://lauriekhayla.github.io/kelas-kosong-fst/

## Latar Belakang

Mahasiswa sering harus berkeliling dari lantai ke lantai untuk mencari ruang kelas yang kosong. Website ini menampilkan status setiap ruang kelas pada denah, sehingga mahasiswa dapat memeriksanya terlebih dahulu sebelum berjalan ke ruangan.

## Fitur

- Denah ruang kelas Lantai 2 sampai Lantai 7, disesuaikan dengan kondisi gedung.
- Status ruang kelas berdasarkan warna:
  - **Hijau**: kosong.
  - **Kuning**: sudah dipesan, tetapi belum memasuki jam mulai.
  - **Merah**: sedang dipakai sesuai jadwal pemesanan.
- Status berubah otomatis saat jam mulai dan jam selesai tiba, tanpa memuat ulang halaman.
- Halaman masuk dengan dua jenis akses:
  - **PJ matkul** dapat memesan, mengubah, dan menghapus jadwal.
  - **Pengguna lain** hanya dapat melihat ketersediaan dan jadwal.
- Pemesanan dengan tanggal, jam mulai, dan jam selesai, sehingga kelas dapat dipesan jauh hari.
- Jadwal hanya dapat diubah atau dihapus oleh PJ yang memesannya.
- Waiting list: jika jadwal bentrok, pemesan berikutnya masuk antrean dan otomatis mendapat kelas apabila pemesan sebelumnya membatalkan.
- Daftar kelas kosong per lantai, yang dapat diketuk untuk langsung menuju ruangannya di denah.

## Cara Penggunaan

1. Buka website, lalu pilih **Masuk** atau **Lihat tanpa masuk**.
2. Pilih lantai pada bagian atas denah.
3. Lihat warna ruang kelas. Ketuk sebuah kelas untuk melihat jadwalnya.
4. Sebagai PJ matkul, isi mata kuliah, tanggal, jam mulai, dan jam selesai, lalu pilih **Pesan kelas**.

### Akun PJ untuk Demo

| NIM | Kata sandi |
|---|---|
| 11230001 | pjkelas |
| 11230002 | pjkelas |

NIM lain dapat masuk, tetapi hanya dengan akses melihat.

## Teknologi

- HTML, CSS, dan JavaScript (satu berkas `index.html`, tanpa framework).
- Dihosting dengan GitHub Pages.

## Menjalankan Secara Lokal

1. Unduh berkas `index.html`.
2. Buka dengan browser (Chrome, Edge, atau Safari).

## Keterbatasan

- Data pemesanan disimpan di browser pada perangkat masing-masing, sehingga belum tersinkron antar pengguna.
- Daftar PJ dan kata sandi masih tertanam di dalam kode, sehingga belum aman untuk penggunaan sebenarnya.

## Rencana Pengembangan

- Database online agar pemesanan terlihat oleh semua pengguna secara langsung.
- Akun PJ matkul yang terverifikasi.
- Status awal ruang kelas dari jadwal kuliah.

## Transparansi Penggunaan AI

Website ini dikembangkan dengan bantuan AI (Claude, Anthropic) untuk menerjemahkan denah gambar tangan menjadi kode dan merancang fitur. Penentuan masalah, kebutuhan fitur, pencocokan nomor ruang dengan kondisi gedung, serta pengujian dilakukan oleh penulis.
