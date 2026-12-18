# Bandit Level 0

## Tujuan

Mencari kata sandi untuk ke level 1 yang tersimpan di dalam file `readme` dan terletak di direktori home.

## Langkah

1. Masuk ke Bandit level 0 menggunakan SSH dengan menghubungkan host `bandit.labs.overthewire.org`, pada port 2220, dengan nama dan kata sandinya `bandit0`.
2. Menjalankan perintah berikut di terminal Linux:

   ```bash
   ssh bandit0@bandit.labs.overthewire.org -p 2220
   ```

3. Memasukkan perintah `ls` untuk melihat daftar file dan direktori saat ini, yaitu `readme`.
4. Memasukkan perintah `cat readme` untuk melihat seluruh isi file.
5. Password berhasil ditemukan.

## Yang kupelajari

1. Cara untuk melihat dan menampilkan semua daftar file dan folder saat ini menggunakan perintah `ls`.
2. Cara untuk membaca dan menampilkan seluruh isi file teks langsung ke terminal menggunakan perintah `cat`.
