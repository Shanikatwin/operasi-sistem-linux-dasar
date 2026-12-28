# Membuat, Menyalin, Memindahkan, dan Menghapus File atau Direktori (Debian 12)

## Yang saya bangun/amati
Saya melanjutkan latihan pada struktur `~/lab-navigasi/projek-web` di Debian 12 untuk menata berkas proyek (`src/components`, `logs/archive`, `assets`) dengan membandingkan isi direktori sebelum dan sesudah tiap operasi file.

## Cara kerjanya
- Membuat `src/components` dan `logs/archive` dengan `mkdir -p`, lalu membuat berkas awal `index.html`, `app.js`, `logo.svg`, dan `app.log` memakai `touch`
- Menyalin `app.js` menjadi `app.backup.js` (`cp`) serta menggandakan folder `assets` ke `logs/archive/assets-copy` (`cp -r`)
- Mengubah nama `app.backup.js` menjadi `main.js` dan memindahkan `app.log` ke `logs/archive/app-2026.log` (`mv`)
- Menghapus `src/index.html` (`rm`) dan `logs/archive/assets-copy` (`rm -rf`), lalu memverifikasi hasil akhir dengan `tree -a`

## Artefak Perintah & Keluaran
![Membuat file dan direktori](./1.%20Membuat%20file%20%26%20direktori%20.png)
```text
$ mkdir -p src/components logs/archive
$ touch src/index.html src/app.js assets/logo.svg logs/app.log
$ ls -la src assets logs assets:
```
![Menyalin file dan direktori](./2.%20Menyalin%20file%20.png)
```
$ cp src/app.js src/app.backup.js
$ cp -r assets logs/archive/assets-copy
$ ls -la src logs/archive logs/archive:
```
![Memindahkan dan mengganti nama](./3.%20memindahkan%20dan%20ganti%20nama.png)
```
$ mv src/app.backup.js src/main.js
$ mv logs/app.log logs/archive/app-2026.log
$ ls -la src logs logs/archive logs:
```
![Menghapus file, direktori, dan verifikasi tree](./4.%20menghapus%20file%20direktori.png)
```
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

## Satu keputusan teknis
Saya memilih menggandakan `assets` ke `logs/archive/assets-copy` dengan `cp -r` lalu membersihkannya memakai `rm -rf` setelah pengujian (alih-alih langsung `mv` aset mentah) agar berkas asli di `assets/` tetap aman bila terjadi kesalahan jalur, dan dipastikan hilang dari keluaran `tree -a` (`6 directories, 4 files`).

## Penggunaan AI
AI membantu menyusun urutan perintah uji dan draf dokumentasi `README.md`; seluruh eksekusi, pengecekan keluaran sebelum-sesudah, serta commit ke GitHub dilakukan sendiri.
