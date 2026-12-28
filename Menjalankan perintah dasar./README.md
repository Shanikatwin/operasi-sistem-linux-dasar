# Menjalankan Perintah Linux Dasar Sesuai Kebutuhan (Debian 12)

## Yang saya bangun/amati
Pada proyek `~/lab-navigasi/projek-web` di Debian 12, saya melakukan pemeriksaan rutin kapasitas penyimpanan, penyaringan peringatan log, inventaris berkas `.log`/`.js`, serta pemantauan memori dan beban sistem.

## Cara kerjanya
- `df -h /` dan `du -sh`: Memeriksa sisa ruang partisi akar (`20%` terpakai dari `29G`) dan ukuran tiap subdirektori (`assets` 4.0K, `logs` 12K, `src` 8.0K).
- `grep -nE` dan `wc -l`: Menyaring `WARN` (baris 2) dan `ERROR` (baris 3) pada `logs/archive/app-2026.log` dari total 4 baris.
- `find`: Menginventarisasi berkas `.log` dan `.js` hingga kedalaman 3 tingkat.
- `free -h` dan `uptime`: Mengecek ketersediaan memori (`2.4Gi` available, swap `0B` terpakai) serta load average (`0.39, 0.27, 0.20`).

## Artefak Perintah & Keluaran
![Cek kapasitas disk dan ukuran folder](./1.%20cek%20kapasitas%20.png)
```text
$ df -h /
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        29G  5.3G   23G  20% /

$ du -sh ~/lab-navigasi/projek-web/*
4.0K    /root/lab-navigasi/projek-web/assets
12K     /root/lab-navigasi/projek-web/logs
8.0K    /root/lab-navigasi/projek-web/src

```
![Filter warning dan error pada log proyek](./2.%20warning%20log%20proyek.png)
```
$ grep -nE "ERROR|WARN" logs/archive/app-2026.log
2:WARN disk check pending
3:ERROR timeout db

$ wc -l logs/archive/app-2026.log
4 logs/archive/app-2026.log

```
![Inventaris berkas log dan js](./3.cari%20file.png)
```
$ find . -maxdepth 3 -type f \( -name "*.log" -o -name "*.js" \) | sort
./logs/archive/app-2026.log
./src/app.js
./src/main.js
```
![Ringkasan memori dan uptime](./4.%20cek%20ringkasan.png)
```
$ free -h && uptime
Mem:  2.9Gi total, 549Mi used, 2.2Gi free, 12Mi shared, 355Mi buff/cache, 2.4Gi available
Swap: 1.0Gi total, 0B used, 1.0Gi free
01:24:02 up 3:26, 2 users, load average: 0.39, 0.27, 0.20
```



## Satu keputusan teknis
Saya memilih mengombinasikan `grep -nE "ERROR|WARN"` dengan `find` (alih-alih memeriksa log secara manual satu per satu) karena langsung menyoroti baris bermasalah (`2:WARN disk check pending` dan `3:ERROR timeout db`) sekaligus memastikan daftar berkas yang diaudit lengkap.

## Penggunaan AI
AI digunakan untuk menyusun urutan perintah diagnostik dan draf `README.md`; seluruh eksekusi, pembacaan keluaran, serta commit ke GitHub dilakukan sendiri.
