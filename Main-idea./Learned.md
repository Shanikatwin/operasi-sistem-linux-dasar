## Sudah Terpelajari 

## Ringkasan Konteks Lab
Rangkaian catatan ini merangkum bukti kompetensi terminal Linux dasar di **Debian 12** menggunakan proyek kerja `~/lab-navigasi/projek-web` (beserta subdirektori `src`, `assets`, dan `logs/archive`), dengan fokus pada dokumentasi perintah, keluaran asli, serta keputusan teknis yang dapat diverifikasi[cite: 1, 2, 12, 14].

## Capaian Hasil Belajar
- **Navigasi & struktur proyek:** Mampu menelusuri lokasi kerja, daftar berkas, dan pohon direktori tanpa kehilangan konteks folder aktif[cite: 1, 16].
- **Manajemen berkas & direktori:** Mampu membuat, menyalin (termasuk rekursif), memindahkan/mengganti nama, serta menghapus artefak proyek secara aman[cite: 2, 12, 16].
- **Diagnostik & audit sistem:** Mampu memilih perintah sesuai kebutuhan untuk memantau kapasitas disk, menyaring log (`WARN`/`ERROR`), mencari berkas, serta membaca memori dan beban sistem[cite: 6, 7, 8, 9, 16].
- **Keamanan & hak akses dasar:** Mampu membaca izin awal, menerapkan perubahan oktal/simbolik (`chmod`), dan memverifikasi ulang hasil perubahannya[cite: 11, 12, 13, 14].
- **Interpretasi keluaran:** Mampu menguraikan arti metadata multi-informasi (`ls -la`, `stat -c`) dan merangkum fungsi perintah secara ringkas[cite: 14, 15, 16].

## Peta Materi & Tautan Bukti (C1–C5)

| Kode | Materi / Kompetensi | Perintah Utama | Artefak & Dokumentasi |
| :--- | :--- | :--- | :--- |
| **C1** | Navigasi Direktori | `pwd`, `cd`, `ls`, `tree`, `pushd`, `popd`, `dirs` | [Navigasi Direktori.](https://github.com/Shanikatwin/operasi-sistem-linux-dasar/tree/main/Navigasi%20Direktori.) |
| **C2** | Manajemen File (Buat, Salin, Pindah, Hapus) | `mkdir -p`, `touch`, `cp`, `mv`, `rm` | [Manajemen File.](https://github.com/Shanikatwin/operasi-sistem-linux-dasar/tree/main/Manajemen%20File.) |
| **C3** | Menjalankan Perintah Linux Dasar Sesuai Kebutuhan | `df -h`, `du -sh`, `grep -nE`, `wc -l`, `find`, `free -h`, `uptime` | [Menjalankan perintah dasar.](https://github.com/Shanikatwin/operasi-sistem-linux-dasar/tree/main/Menjalankan%20perintah%20dasar.) |
| **C4** | Membaca dan Mengubah Permission Dasar | `ls -l`, `stat -c`, `chmod` (oktal & simbolik) | [Membaca dan Mengubah permission.](https://github.com/Shanikatwin/operasi-sistem-linux-dasar/tree/main/Membaca%20dan%20Mengubah%20permission.) |
| **C5** | Menjelaskan Hasil Perintah yang Dijalankan | `ls -la`, `stat -c` (`%a %U:%G %s %y %n`) | [Hasil Perintah](https://github.com/Shanikatwin/operasi-sistem-linux-dasar/tree/main/Hasil%20Perintah) |

## Catatan Tautan Jika Folder Diurutkan (`01-` s.d. `05-`)
Jika commit pengurutan folder di repositori sudah masuk ke `main`, sesuaikan URL pada tabel di atas menjadi prefiks bernomor (misalnya `.../tree/main/01-Navigasi-Direktori`, `.../tree/main/02-Manajemen-File`, dst.) agar tidak ada tautan yang mengarah ke path lama[cite: 16, 17, 20].

