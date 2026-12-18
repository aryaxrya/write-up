# Bandit Level 5

## Tujuan

Mencari kata sandi untuk level 6 yang tersimpan dalam sebuah file di suatu tempat di dalam folder `inhere` dan memiliki 3 ciri sekaligus:

- Mudah dibaca manusia
- Berukuran 1033 byte
- Tidak dapat dieksekusi

## Langkah

1. Salin password yang sudah didapatkan di level 4.
2. Jalankan perintah berikut dan masukkan passwordnya:

   ```bash
   ssh bandit5@bandit.labs.overthewire.org -p 2220
   ```

3. Memasukkan perintah `ls` untuk melihat daftar file dan folder saat ini, yaitu `inhere`.
4. Masukkan perintah `cd inhere` untuk pindah ke folder `inhere`.
5. Sudah di dalam folder `inhere`, masukkan perintah `ls -la`.
6. Di sini akan muncul banyak sub-folder mulai dari `maybehere00` hingga `maybehere19`. Karena mencari satu per satu akan memakan waktu lama, gunakan perintah `find` dengan memfilter berdasarkan kriteria yang diminta soal:
   - Berukuran tepat 1033 byte → `-size 1033c`
   - Berupa file biasa → `-type f`
   - Tidak dapat dieksekusi → `! -executable`
7. Masukkan perintahnya:

   ```bash
   find . -type f -size 1033c ! -executable
   ```

8. Akan muncul 1 file yang cocok: `./maybehere07/.file2`. Lanjutkan dengan memasukkan perintah `cat ./maybehere07/.file2`.
9. Password berhasil ditemukan.

## Yang kupelajari

1. Penggunaan perintah `find` untuk mencari file atau folder secara spesifik berdasarkan berbagai kriteria seperti ukuran, tipe, eksekusi, pemilik, atau izin akses.
2. Penulisan filter ukuran dengan `c` yang menandakan byte, `-type f` untuk file biasa (bukan folder), dan tanda `!` yang berarti "bukan" pada `! -executable`.
