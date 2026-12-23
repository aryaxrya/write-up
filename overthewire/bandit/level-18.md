# Bandit Level 18

## Tujuan

Mencari kata sandi untuk level 19 yang tersimpan dalam file `readme` di direktori home. Masalahnya file konfigurasi `.bashrc` milik bandit18 telah dimodifikasi untuk mengeluarkan kita dari sesi saat kita masuk menggunakan SSH.

## Langkah

1. Salin password yang sudah didapatkan di level 17.
2. Jika kita mencoba menjalankan perintah berikut dan memasukkan passwordnya, terminal akan menampilkan pesan "Byebye !" dan langsung logout otomatis:

   ```bash
   ssh bandit18@bandit.labs.overthewire.org -p 2220
   ```

   Solusinya adalah kita jalankan perintah ssh sekaligus perintah `cat readme` di bagian akhir, lalu masukkan passwordnya:

   ```bash
   ssh bandit18@bandit.labs.overthewire.org -p 2220 "cat readme"
   ```

3. Password berhasil ditemukan.

## Yang kupelajari

Menambahkan perintah di akhir perintah ssh akan membuat server menjalankan mode non-interaktif (single command execution). Ini akan langsung mengeksekusi perintah yang ditambahkan secara langsung tanpa login yang memuat `.bashrc`.
