## MINITASK HTML

Buatkan struktur web menggunakan tag table.

### MINITASK CSS
1. Mengganti layouting tabel dengan div-span dan positioning.
2. Gunakan css external

## Tag HTML yang Dipakai

- `<!doctype html>` : Menandakan dokumen HTML5.
- `<html>` : Tag utama pembungkus halaman (`lang="id"`).
- `<head>` : Bagian informasi halaman.
- `<meta>` : Pengaturan karakter (`UTF-8`) dan layar responsif (`viewport`).
- `<link>` : Menghubungkan file CSS eksternal (`style/style.css`).
- `<title>` : Judul di tab browser (`TABLE`).
- `<body>` : Isi utama halaman yang tampil.
- `<div class="container">` : Pembungkus utama seluruh kotak layout.
- `<div class="box">` : Pembungkus setiap bagian layout (`HEADER`, `NAV`, `SECTION`, `ARTICLE`, `ASIDE`, dan `FOOTER`).
- `<span>` : Pembungkus teks di dalam setiap kotak agar mudah diposisikan di tengah.

## Selektor & Properti CSS (`style/style.css`)

- `*` : Mengatur `box-sizing: border-box` serta mereset `margin` dan `padding` agar perhitungan ukuran lebih rapi.
- `body` : Mengatur latar belakang (`whitesmoke`) dan jarak tepi (`padding: 20px`).
- `.container` : Membuat bingkai utama (`position: relative`, lebar `862px`, tinggi `532px`, `border: 1px solid black`) dan memposisikannya di tengah (`margin: 0 auto`).
- `.box` : Mengatur posisi kotak (`position: absolute`), garis tepi (`border`), perataan teks di tengah, ketebalan, dan ukuran huruf.
- `.box span` : Memposisikan teks tepat di tengah kotak secara vertikal dan horizontal dengan `position: absolute` dan `margin: auto`.
- `.box:nth-child(1)` – `.box:nth-child(6)` : Mengatur warna latar belakang, posisi (`top`, `left`), lebar (`width`), dan tinggi (`height`) setiap bagian layout.

### Hasil Tampilan Struktur Web

<p align="center">
  <img src="./images/table-structur.jpeg" alt="Tampilan Struktur Web" width="500">
</p>

