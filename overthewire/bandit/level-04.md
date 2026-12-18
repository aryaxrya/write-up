# Bandit Level 4

## Tujuan

Mencari kata sandi untuk ke level 5 yang tersimpan dalam satu-satunya file yang dapat dibaca manusia di folder `inhere`.

## Langkah

1. Salin password yang sudah didapatkan di level 3.
2. Jalankan perintah berikut dan masukkan passwordnya:

   ```bash
   ssh bandit4@bandit.labs.overthewire.org -p 2220
   ```

3. Memasukkan perintah `ls` untuk melihat daftar file dan folder saat ini, yaitu `inhere`.
4. Masukkan perintah `cd inhere` untuk pindah ke folder `inhere`.
5. Sudah di dalam folder `inhere`, masukkan perintah `ls -la` untuk menampilkan semua file termasuk yang tersembunyi beserta detail izin akses dan ukurannya.
6. File yang muncul ada 10, dari `-file00` sampai `-file09`. Karena hanya ada 1 file yang bisa dibaca manusia, kita perlu mengecek tipe semua filenya terlebih dahulu dengan perintah `file ./*`.
7. File yang muncul dengan tipe ASCII text adalah file yang bisa dibaca oleh manusia, yaitu file `-file07`.
8. Masukkan perintah `cat ./-file07` untuk menampilkan isi filenya.
9. Password berhasil ditemukan.

## Yang kupelajari

1. Penggunaan perintah `file ./*` untuk mengecek semua tipe file sekaligus dalam satu folder.
2. File yang berisi teks yang bisa dibaca manusia itu mempunyai tipe file ASCII text.
