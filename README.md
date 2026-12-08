# GeoStudy — Geografi X SMAPA

Website belajar mandiri untuk AAS semester 1 berdasarkan 8 topik kisi-kisi. 25 pilihan ganda tunggal, 9 pilihan kompleks multi-select, 6 pilihan kompleks tabel benar/salah. Soal orisinal, bukan soal resmi sekolah.

## Publikasi di GitHub Pages
1. Ekstrak ZIP. Unggah **isi ZIP** ke root repository (bukan folder pembungkus). Pastikan `index.html` berada di root.
2. Commit ke branch `main`.
3. Buka Settings → Pages → Build and deployment → Deploy from a branch. Pilih `main` dan `/ (root)`, klik Save.
4. Buka URL yang ditampilkan GitHub Pages setelah deployment selesai.

Tidak perlu npm, server, API, atau build. Untuk mencoba lokal, buka `index.html` dengan browser. Semua ilustrasi SVG tersimpan dalam `assets/`, tidak bergantung internet. Tautan referensi membutuhkan internet. Progress lokal menggunakan localStorage (jika tersedia); tidak tersinkron antarperangkat. Kunci jawaban berada pada kode klien, sehingga ini adalah media latihan, bukan ujian berkeamanan tinggi. Skor kompleks menggunakan exact match; tidak ada skor parsial. Materi mengacu pada modul Direktorat SMA 2019/2020, disusun ulang sesuai kisi-kisi; rincian tambahan merupakan pengayaan.

## Struktur
- `index.html` — halaman utama
- `style.css` — desain responsif
- `materi.js` — 8 bab dan referensi
- `soal.js` — 40 soal, kunci, pembahasan
- `app.js` — navigasi, progress, pengerjaan dan hasil
- `assets/` — ilustrasi orisinal, termasuk peta wilayah fiktif (bukan peta ukur)
