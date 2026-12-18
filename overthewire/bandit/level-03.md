# Bandit Level 3

## Tujuan

Mencari kata sandi untuk ke level 4 yang tersimpan dalam file tersembunyi di folder `inhere`.

## Langkah

1. Salin password yang sudah didapatkan di level 2.
2. Jalankan perintah berikut dan masukkan passwordnya:

   ```bash
   ssh bandit3@bandit.labs.overthewire.org -p 2220
   ```

3. Memasukkan perintah `ls` untuk melihat daftar file dan folder saat ini, yaitu `inhere`.
4. Masukkan perintah `cd inhere` untuk pindah ke folder `inhere`.
5. Sudah di dalam folder `inhere`, masukkan perintah `ls -la` untuk menampilkan semua file termasuk yang tersembunyi beserta detail izin akses dan ukurannya.
6. Jika diperhatikan ada 1 file yang mencurigakan bernama `...Hiding-From-You`, kita coba dengan memasukkan perintah `cat ...Hiding-From-You`.
7. Password berhasil ditemukan.

## Yang kupelajari

1. Penggunaan perintah `cd` untuk berpindah dari satu folder ke folder lain.
2. Perintah `ls -la` untuk menampilkan semua file termasuk yang tersembunyi beserta detail izin akses dan ukurannya.
