# Web Bookshelf

Web Bookshelf menyimpan daftar bacaan pribadi langsung di browser. Pengguna menambahkan buku dengan judul, penulis, tahun terbit, dan status baca, lalu mencarinya lewat kolom judul. Buku bisa dipindahkan antara rak "Belum selesai dibaca" dan "Selesai dibaca", atau dihapus melalui kotak konfirmasi kustom di halaman.

Saya membuat proyek ini dengan HTML, CSS, dan JavaScript tanpa framework untuk menerapkan manipulasi DOM, custom event pada pembaruan tampilan, dan `localStorage` sebagai penyimpanan lokal. Daftar bacaan tetap tersimpan saat halaman dimuat ulang tanpa butuh server atau akun.

## Fitur Utama

* Menambahkan buku beserta judul, penulis, tahun terbit, dan status baca.
* Mencari buku berdasarkan judul.
* Memisahkan daftar buku ke dalam rak **Belum selesai dibaca** dan **Selesai dibaca**.
* Memindahkan buku antar rak secara langsung.
* Menghapus buku melalui dialog konfirmasi kustom.
* Menyimpan seluruh data secara lokal di browser menggunakan `localStorage`.
* Memperbarui tampilan DOM secara otomatis menggunakan custom event.

## Teknologi yang Digunakan

* HTML5
* CSS3
* JavaScript (ES6+)
* Web Storage API (`localStorage`)

## Struktur Folder

```text
My Bookshelf/
├── assets/
│   ├── check-outline.svg
│   ├── check-solid.svg
│   ├── trash-fill.svg
│   ├── trash-outline.svg
│   └── undo-ouline.svg
├── index.html
├── script.js
└── styles.css
```

## Cara Menjalankan di Lokal

1. Clone repositori ini:
   ```bash
   git clone https://github.com/athafaiq91/web-bookshelf.git
   ```
2. Masuk ke folder proyek:
   ```bash
   cd web-bookshelf/"My Bookshelf"
   ```
3. Buka file `index.html` langsung di browser, atau jalankan menggunakan ekstensi **Live Server** di VS Code.

## Lisensi

Proyek ini dibuat untuk keperluan pembelajaran dan portofolio.
