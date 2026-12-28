# Membuat, Menyalin, Memindahkan, dan Menghapus File atau Direktori (Debian 12)

## Yang saya bangun/amati
Saya melanjutkan latihan pada struktur `~/lab-navigasi/projek-web` di Debian 12 untuk menata berkas proyek (`src/components`, `logs/archive`, `assets`) dengan membandingkan isi direktori sebelum dan sesudah tiap operasi file.

## Cara kerjanya
- Membuat `src/components` dan `logs/archive` dengan `mkdir -p`, lalu membuat berkas awal `index.html`, `app.js`, `logo.svg`, dan `app.log` memakai `touch`
- Menyalin `app.js` menjadi `app.backup.js` (`cp`) serta menggandakan folder `assets` ke `logs/archive/assets-copy` (`cp -r`)
- Mengubah nama `app.backup.js` menjadi `main.js` dan memindahkan `app.log` ke `logs/archive/app-2026.log` (`mv`)
- Menghapus `src/index.html` (`rm`) dan `logs/archive/assets-copy` (`rm -rf`), lalu memverifikasi hasil akhir dengan `tree -a`

## Artefak Perintah & Keluaran
```text
$ mkdir -p src/components logs/archive
$ touch src/index.html src/app.js assets/logo.svg logs/app.log
$ cp src/app.js src/app.backup.js
$ cp -r assets logs/archive/assets-copy
$ mv src/app.backup.js src/main.js
$ mv logs/app.log logs/archive/app-2026.log
$ rm src/index.html
$ rm -rf logs/archive/assets-copy
$ tree -a ~/lab-navigasi/projek-web
/root/lab-navigasi/projek-web
├── assets
│   └── logo.svg
├── logs
│   └── archive
│       └── app-2026.log
└── src
    ├── app.js
    ├── components
    └── main.js
6 directories, 4 files
```

![Membuat file dan direktori](./1-buat.png)

![Menyalin file dan direktori](./2-salin.png)

![Memindahkan dan mengganti nama](./3-pindah.png)

![Menghapus file, direktori, dan verifikasi tree](./4-hapus.png)

## Satu keputusan teknis
Saya memilih menggandakan `assets` ke `logs/archive/assets-copy` dengan `cp -r` lalu membersihkannya memakai `rm -rf` setelah pengujian (alih-alih langsung `mv` aset mentah) agar berkas asli di `assets/` tetap aman bila terjadi kesalahan jalur, dan dipastikan hilang dari keluaran `tree -a` (`6 directories, 4 files`).

## Penggunaan AI
AI membantu menyusun urutan perintah uji dan draf dokumentasi `README.md`; seluruh eksekusi, pengecekan keluaran sebelum-sesudah, serta commit ke GitHub dilakukan sendiri.
