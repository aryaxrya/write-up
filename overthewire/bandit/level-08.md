# Bandit Level 8

## Tujuan

Mencari kata sandi untuk level 9 yang tersimpan dalam file `data.txt` dan merupakan satu-satunya baris teks yang hanya muncul sekali.

## Langkah

1. Salin password yang sudah didapatkan di level 7.
2. Jalankan perintah berikut dan masukkan passwordnya:

   ```bash
   ssh bandit8@bandit.labs.overthewire.org -p 2220
   ```

3. Masukkan perintah `ls` untuk melihat daftar file dan folder saat ini, yaitu `data.txt`.
4. Karena tujuannya adalah menemukan satu-satunya baris teks yang hanya muncul sekali di dalam file `data.txt`, kita akan menggabungkan perintah `sort` dan `uniq` menggunakan tanda pipe (`|`).
5. Masukkan perintahnya:

   ```bash
   sort data.txt | uniq -u
   ```

6. Password berhasil ditemukan.

## Yang kupelajari

Penggabungan perintah `sort` dan `uniq` menggunakan tanda pipe (`|`) untuk menemukan satu-satunya baris teks yang muncul sekali, di mana perintah `sort` untuk mengurutkan semua baris dalam file, tanda pipe (`|`) untuk meneruskan hasil urutan tersebut langsung sebagai input ke perintah berikutnya, dan perintah `uniq -u` untuk menyaring dan hanya mencetak baris yang unik dan hanya muncul satu kali.
