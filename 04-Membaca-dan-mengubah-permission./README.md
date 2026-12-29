# Membaca dan Mengubah Permission Dasar (Debian 12)

## Yang saya bangun/amati
Pada proyek `~/lab-navigasi/projek-web` di Debian 12, saya memeriksa dan menyesuaikan hak akses berkas skrip (`src/deploy-check.sh`), berkas utama (`src/main.js`), serta log (`logs/archive/secret-note.log` dan `app-2026.log`) agar sesuai dengan kebutuhan eksekusi dan pembatasan akses.

## Cara kerjanya
- `ls -l` dan `stat -c`: Membaca izin awal, pemilik (`root:root`), serta kode oktal sebelum perubahan.
- `chmod 750`: Menjadikan `src/deploy-check.sh` dapat dieksekusi oleh pemilik/grup (`-rwxr-x---`) tanpa membuka akses ke *others*.
- `chmod 600`: Membatasi `logs/archive/secret-note.log` hanya untuk dibaca/ditulis oleh pemilik (`-rw-------`).
- `chmod u+x,go-w`: Menambah hak eksekusi pada pemilik `src/main.js` (`744`) sekaligus memastikan grup dan *others* tidak memiliki hak tulis.
- Verifikasi ulang `ls -l` dan `stat -c`: Memastikan seluruh perubahan mode dan kepemilikan sudah aktif.

## Artefak Perintah & Keluaran

![Permission awal sebelum chmod](./1.%20permission%20awal.png)

```
$ ls -l src/deploy-check.sh src/main.js logs/archive/app-2026.log logs/archive/secret-note.log
-rw-r--r-- 1 root root 69 Dec 28 01:02 logs/archive/app-2026.log
-rw-r--r-- 1 root root  0 Dec 28 02:25 logs/archive/secret-note.log
-rw-r--r-- 1 root root 61 Dec 28 02:25 src/deploy-check.sh
-rw-r--r-- 1 root root  0 Dec 28 00:24 src/main.js

```
![Perintah chmod oktal dan simbolik](./2.%20ubah%20permission.png)

```
$ chmod 750 src/deploy-check.sh
$ chmod 600 logs/archive/secret-note.log
$ chmod u+x,go-w src/main.js

```
![Verifikasi ulang permission setelah chmod](./3.%20verif%20ulang%20permission.png)
```
$ stat -c "%a %U:%G %n" src/deploy-check.sh src/main.js logs/archive/secret-note.log
750 root:root src/deploy-check.sh
744 root:root src/main.js
600 root:root logs/archive/secret-note.log
```


## Satu keputusan teknis
Saya memilih menetapkan `600` pada `logs/archive/secret-note.log` dan `750` pada `src/deploy-check.sh` (alih-alih membiarkan `644` pada log sensitif atau membuka izin berlebih) agar skrip tetap dapat dijalankan oleh konteks yang tepat sementara catatan log tidak terekspos ke pengguna lain.

## Penggunaan AI
AI membantu menyusun skenario `chmod` dan kerangka `README.md`; seluruh eksekusi, verifikasi keluaran, serta commit ke GitHub dilakukan sendiri.
