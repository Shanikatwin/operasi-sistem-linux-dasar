## Sudah Terpelajari 

## Ringkasan Konteks Lab
Rangkaian catatan ini merangkum bukti kompetensi terminal Linux dasar di **Debian 12** menggunakan proyek kerja `~/lab-navigasi/projek-web` (beserta subdirektori `src`, `assets`, dan `logs/archive`), dengan fokus pada dokumentasi perintah, keluaran asli, serta keputusan teknis yang dapat diverifikasi.

# Capaian Hasil Belajar & Peta Materi

## Ringkasan Konteks Lab
Rangkaian catatan ini merangkum bukti kompetensi terminal Linux dasar di **Debian 12** menggunakan proyek kerja `~/lab-navigasi/projek-web` (beserta subdirektori `src`, `assets`, dan `logs/archive`), dengan fokus pada dokumentasi perintah, keluaran asli, serta keputusan teknis yang dapat diverifikasi.

## Capaian Hasil Belajar
- **Navigasi & struktur proyek:** Mampu menelusuri lokasi kerja, daftar berkas, dan pohon direktori tanpa kehilangan konteks folder aktif.
- **Manajemen berkas & direktori:** Mampu membuat, menyalin (termasuk rekursif), memindahkan/mengganti nama, serta menghapus artefak proyek secara aman.
- **Diagnostik & audit sistem:** Mampu memilih perintah sesuai kebutuhan untuk memantau kapasitas disk, menyaring log (`WARN`/`ERROR`), mencari berkas, serta membaca memori dan beban sistem.
- **Keamanan & hak akses dasar:** Mampu membaca izin awal, menerapkan perubahan oktal/simbolik (`chmod`), dan memverifikasi ulang hasil perubahannya.
- **Interpretasi keluaran:** Mampu menguraikan arti metadata multi-informasi (`ls -la`, `stat -c`) dan merangkum fungsi perintah secara ringkas.

## Peta Materi & Tautan Bukti (C1–C5)

| Kode | Materi / Kompetensi | Perintah Utama | Artefak & Dokumentasi |
| :--- | :--- | :--- | :--- |
| **C1** | Navigasi Direktori | `pwd`, `cd`, `ls`, `tree`, `pushd`, `popd`, `dirs` | [01-Navigasi Direktori.](https://github.com/Shanikatwin/operasi-sistem-linux-dasar/tree/main/01-Navigasi%20Direktori.) |
| **C2** | Manajemen File (Buat, Salin, Pindah, Hapus) | `mkdir -p`, `touch`, `cp`, `mv`, `rm` | [02-Manajemen File.](https://github.com/Shanikatwin/operasi-sistem-linux-dasar/tree/main/02-Manajemen%20File.) |
| **C3** | Menjalankan Perintah Linux Dasar Sesuai Kebutuhan | `df -h`, `du -sh`, `grep -nE`, `wc -l`, `find`, `free -h`, `uptime` | [03-Menjalankan perintah dasar.](https://github.com/Shanikatwin/operasi-sistem-linux-dasar/tree/main/03-Menjalankan%20perintah%20dasar.) |
| **C4** | Membaca dan Mengubah Permission Dasar | `ls -l`, `stat -c`, `chmod` (oktal & simbolik) | [04-Membaca dan Mengubah permission.](https://github.com/Shanikatwin/operasi-sistem-linux-dasar/tree/main/04-Membaca%20dan%20Mengubah%20permission.) |
| **C5** | Menjelaskan Hasil Perintah yang Dijalankan | `ls -la`, `stat -c` (`%a %U:%G %s %y %n`) | [05-Hasil Perintah.](https://github.com/Shanikatwin/operasi-sistem-linux-dasar/tree/main/05-Hasil%20Perintah.) |
