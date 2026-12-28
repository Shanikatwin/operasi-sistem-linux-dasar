# Menavigasi Direktori Menggunakan Terminal (Debian 12)

## Yang saya bangun/amati
Saya menjalankan latihan navigasi direktori di lingkungan **Debian GNU/Linux 12 (bookworm)** sebagai `root` dengan membuat struktur kerja `~/lab-navigasi/projek-web` beserta subdirektori `assets`, `logs`, dan `src` untuk menguji perpindahan path absolut/relatif, pemeriksaan metadata, serta stack direktori.

## Cara kerjanya
- **`pwd` & `/etc/os-release`:** Memastikan direktori aktif (`/root`) dan memverifikasi versi OS Debian 12.
- **`cd` (`tmp`, path absolut/relatif, `src`, `-`, `..`):** Menguji perpindahan antar-lokasi, kembali ke direktori sebelumnya (`cd -`), dan naik satu tingkat (`cd ..`).
- **`ls -la` & `ls -lh`:** Memeriksa izin, kepemilikan, ukuran blok (`4096`), timestamp (`Dec 27 22:22`), serta isi tiap subdirektori (`total 0`).
- **`tree -a`:** Menampilkan hierarki penuh `5 directories, 0 files` di bawah `/root/lab-navigasi`.
- **`pushd`, `dirs -v`, & `popd`:** Mengelola antrean direktori saat melompat dari `assets` ke `logs` lalu kembali ke `assets`.

## Artefak Perintah & Keluaran

![PWD dan OS](./1.%20pwd.png)
``` text

$ pwd
/root
$ cat /etc/os-release | grep PRETTY_NAME
PRETTY_NAME="Debian GNU/Linux 12 (bookworm)"
```
![Navigasi cd tmp dan projek-web](./2.%20cd%20tmp.png)
``` text
$ cd /tmp && pwd
/tmp
$ cd ~/lab-navigasi/projek-web && pwd
/root/lab-navigasi/projek-web
``` 
![Isi direktori ls -la dan ls -lh](./3.%20ls%20-la.png)
``` 
$ ls -la
total 20
drwxr-xr-x 5 root root 4096 Dec 27 22:22 .
drwxr-xr-x 3 root root 4096 Dec 27 22:22 ..
drwxr-xr-x 2 root root 4096 Dec 27 22:22 assets
drwxr-xr-x 2 root root 4096 Dec 27 22:22 logs
drwxr-xr-x 2 root root 4096 Dec 27 22:22 src

$ ls -lh src assets logs
assets: total 0
logs:   total 0
src:    total 0
``` 
![Struktur folder tree -a](./4.%20tree.png)
``` 
$ tree -a ~/lab-navigasi
/root/lab-navigasi
└── projek-web
    ├── assets
    ├── logs
    └── src
5 directories, 0 files
``` 
![Navigasi cd src, cd -, dan cd ..](./5.%20cd%20src.png)
``` 
$ cd src && pwd
/root/lab-navigasi/projek-web/src
$ cd -
/root/lab-navigasi/projek-web
$ cd .. && pwd
/root/lab-navigasi
``` 
![Stack direktori pushd, dirs -v, dan popd](./6.%20pushd.png)
``` 
$ pushd ~/lab-navigasi/projek-web/assets
$ pushd ~/lab-navigasi/projek-web/logs
$ dirs -v
 0  ~/lab-navigasi/projek-web/logs
 1  ~/lab-navigasi/projek-web/assets
 2  ~
$ popd && pwd
/root/lab-navigasi/projek-web/assets
```

## Satu keputusan teknis
Saya memilih `pushd`/`popd` saat berpindah antara `assets` dan `logs` dibanding `cd ..` berulang karena `dirs -v` menjaga urutan stack (`0: logs`, `1: assets`, `2: ~`), sehingga saat `popd` dijalankan posisi langsung kembali ke `~/lab-navigasi/projek-web/assets` tanpa risiko salah tingkat kedalaman.


