# Menjelaskan Hasil Perintah yang Dijalankan (Debian 12)

## Yang saya bangun/amati
Pada proyek `~/lab-navigasi/projek-web` di Debian 12, saya menelaah keluaran `ls -la` dan `stat -c` setelah audit log (`C3`) serta perubahan izin (`C4`), lalu merangkum fungsi perintah yang dipakai sepanjang rangkaian lab agar mudah ditelusuri di GitHub.

## Ringkasan Fungsi Perintah (C1–C5)
| Perintah | Fungsi Singkat | Contoh / Konteks di Lab |
| :--- | :--- | :--- |
| `pwd`, `cd`, `ls`, `tree`, `pushd`/`popd`/`dirs` | Navigasi direktori, melihat isi folder, dan mengelola stack lokasi kerja | Menelusuri struktur `~/lab-navigasi/projek-web` |
| `mkdir -p`, `touch`, `cp`, `mv`, `rm` | Membuat, menyalin, memindahkan/mengganti nama, dan menghapus file/folder | Mengelola `src/`, `assets/`, dan `logs/archive/` |
| `df -h`, `du -sh` | Mengecek kapasitas partisi dan ukuran direktori | Audit ruang `/` (`20%` terpakai) dan subfolder |
| `grep -nE`, `wc -l`, `find` | Menyaring teks log berpola, menghitung baris, dan mencari berkas | Menemukan `WARN` (baris 2) & `ERROR` (baris 3) |
| `free -h`, `uptime` | Memantau memori/swap serta waktu aktif dan load average sistem | Cek `2.4Gi` available dan load `0.39, 0.27, 0.20` |
| `chmod`, `stat -c` | Mengubah izin akses (oktal/simbolik) dan membaca metadata detail | `750` pada `deploy-check.sh`, `600` pada `secret-note.log` |
| `ls -la` | Menampilkan daftar lengkap file (termasuk tersembunyi), izin, pemilik, ukuran, dan waktu | Verifikasi akhir `src/` dan `logs/archive/` |

## Cara kerjanya (Uraian Baris Keluaran Utama)
- `logs/archive/app-2026.log` (`-rw-r--r--`, `644`, `69` byte, `root:root`): Berkas reguler yang tetap dapat dibaca grup/others untuk keperluan pemeriksaan log, dengan timestamp `2026-12-28 01:02:58`.
- `logs/archive/secret-note.log` (`-rw-------`, `600`, `0` byte, `root:root`): Dibatasi hanya untuk baca/tulis pemilik agar catatan sensitif tidak terbaca pengguna lain.
- `src/deploy-check.sh` (`-rwxr-x---`, `750`, `61` byte, `root:root`): Skrip pengecekan dengan hak eksekusi bagi pemilik/grup dan akses tertutup untuk others.
- `src/main.js` (`-rwxr--r--`, `744`, `0` byte, `root:root`): Memiliki izin eksekusi pada pemilik (`u+x`) tanpa hak tulis untuk grup maupun others.
- Entri `.` dan `..` pada `ls -la`: Menunjukkan direktori saat ini (`drwxr-xr-x`, `4096` byte) dan induknya untuk memastikan konteks direktori kerja.

## Artefak Perintah & Keluaran
```text
$ ls -la src logs/archive
$ stat -c "%a %U:%G %s %y %n" src/deploy-check.sh src/main.js logs/archive/app-2026.log logs/archive/secret-note.log
750 root:root 61 2026-12-28 02:25:37.845780813 -0500 src/deploy-check.sh
744 root:root 0 2026-12-28 00:24:11.527595165 -0500 src/main.js
644 root:root 69 2026-12-28 01:02:58.986620133 -0500 logs/archive/app-2026.log
600 root:root 0 2026-12-28 02:25:52.901997143 -0500 logs/archive/secret-note.log
```

![Detail ls -la dan stat keluaran perintah](./1.%20hasil%20perintah.png)

## Satu keputusan teknis
Saya mempertahankan `logs/archive/secret-note.log` pada mode `600` (meski ukurannya `0` byte) dibanding `logs/archive/app-2026.log` pada `644` (`69` byte) agar berkas catatan sensitif tidak bocor ke pengguna lain sejak awal dibuat, sementara log umum tetap mudah dibaca saat audit.

## Penggunaan AI
AI digunakan untuk membantu menyusun tabel ringkasan perintah, struktur uraian keluaran, dan kerangka `README.md`; seluruh eksekusi, pembacaan hasil, serta commit ke GitHub dilakukan sendiri.
