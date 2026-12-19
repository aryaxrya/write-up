# Bandit Level 9

## Tujuan

Mencari kata sandi untuk level 10 yang disimpan dalam file `data.txt`, dengan mengekstrak teks yang bisa dibaca manusia dan mencari baris yang diawali dengan beberapa karakter `=`.

## Langkah

1. Salin password yang sudah didapatkan di level 8.
2. Jalankan perintah berikut dan masukkan passwordnya:

   ```bash
   ssh bandit9@bandit.labs.overthewire.org -p 2220
   ```

3. Masukkan perintah `ls` untuk melihat daftar file dan folder saat ini, yaitu `data.txt`.
4. Di dalam file `data.txt` berisi banyak sekali data biner dan di antaranya ada sedikit string yang bisa dibaca manusia yang diawali dengan beberapa karakter `=`, karena itu kita perlu menggabungkan perintah `strings` dan `grep` menggunakan tanda pipe (`|`).
5. Masukkan perintahnya:

   ```bash
   strings data.txt | grep "==="
   ```

6. Password berhasil ditemukan.

## Yang kupelajari

Penggabungan perintah `strings` dan `grep` menggunakan tanda pipe (`|`) untuk mengekstrak teks yang bisa dibaca manusia dan mencari baris yang diawali dengan beberapa karakter `=`, di mana perintah `strings` digunakan untuk mengekstrak hanya potongan teks yang dapat dibaca manusia dari dalam file, tanda pipe (`|`) untuk meneruskan hasil ekstraksi tersebut langsung sebagai input ke perintah berikutnya, dan perintah `grep "==="` digunakan untuk menyaring dan hanya menampilkan baris yang mengandung beberapa tanda `=` berurutan.
